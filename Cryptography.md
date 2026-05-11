# Cryptography

TrustGram uses the **Signal Protocol** — the same cryptography used by Signal, WhatsApp, and Wire.

All cryptographic operations happen exclusively in the user's browser via the Web Crypto API. The server is a blind relay that never sees plaintext or private keys.

---

## Algorithm Summary

| Purpose | Algorithm | Standard |
|---|---|---|
| Key exchange | ECDH P-256 | NIST SP 800-56A |
| Session setup | X3DH | Signal Protocol |
| Key derivation | HKDF-SHA-256 | RFC 5869 |
| Symmetric encryption | AES-256-GCM | NIST FIPS 197 |
| Per-message keys | Double Ratchet | Signal Protocol |
| Safety numbers | SHA-256 | FIPS 180-4 |

---

## Key Types

```mermaid
graph LR
    subgraph Bob_Keys["Bob's Key Bundle"]
        IK["Identity Key (IK)\nPermanent\nlong-term identity"]
        SPK["Signed Pre-Key (SPK)\nRotated periodically\nmedium-term"]
        OPK["One-Time Pre-Keys (OPK)\n10 keys pre-generated\nconsumed once per session"]
    end

    subgraph Alice_Keys["Alice's Session Keys"]
        EK["Ephemeral Key (EK)\nFresh per session\nAlice only"]
    end

    IK -->|"signs (proves ownership)"| SPK
    style IK fill:#1a3a5c,color:#fff
    style EK fill:#2d4a2d,color:#fff
    style OPK fill:#4a2d1a,color:#fff
```

---

## X3DH — Session Establishment

X3DH allows Alice to start an encrypted session with Bob **without Bob being online**.

```mermaid
sequenceDiagram
    participant Bob as Bob (browser)
    participant Server as trustgram-bot
    participant Alice as Alice (browser)

    Note over Bob: On first launch
    Bob->>Server: register keys (IK_B, SPK_B, OPK_B[0..9])
    Server->>Server: store in database

    Note over Alice: Starting a session
    Alice->>Server: GET /keys/{bob_id}
    Server-->>Alice: bundle (IK_B, SPK_B, OPK_B[0])
    Server->>Server: delete OPK_B[0] (consumed)

    Alice->>Alice: generate EK_A
    Note right of Alice: DH1 = ECDH(IK_A,  SPK_B)<br/>DH2 = ECDH(EK_A,  IK_B)<br/>DH3 = ECDH(EK_A,  SPK_B)<br/>DH4 = ECDH(EK_A,  OPK_B)<br/>masterSecret = HKDF(DH1‖DH2‖DH3‖DH4)

    Alice->>Server: send message (ciphertext + senderInfo)

    Note over Bob: When Bob comes online
    Bob->>Server: GET /inbox
    Server-->>Bob: ciphertext + senderInfo (IK_A, EK_A, OPK_B_id)
    Note right of Bob: DH1 = ECDH(SPK_B,  IK_A)<br/>DH2 = ECDH(IK_B,   EK_A)<br/>DH3 = ECDH(SPK_B,  EK_A)<br/>DH4 = ECDH(OPK_B,  EK_A)<br/>masterSecret = HKDF(DH1‖DH2‖DH3‖DH4) ✓ same
    Bob->>Bob: decrypt message
```

### What each ECDH operation provides

```mermaid
graph TD
    DH1["DH1 = ECDH(IK_A, SPK_B)"]
    DH2["DH2 = ECDH(EK_A, IK_B)"]
    DH3["DH3 = ECDH(EK_A, SPK_B)"]
    DH4["DH4 = ECDH(EK_A, OPK_B)"]
    HKDF["HKDF(DH1 ‖ DH2 ‖ DH3 ‖ DH4)"]
    MS["masterSecret"]

    DH1 -->|"Bob verifies Alice's identity"| HKDF
    DH2 -->|"Alice verifies Bob's identity"| HKDF
    DH3 -->|"Binds session to Bob's SPK"| HKDF
    DH4 -->|"Forward secrecy — OPK destroyed after use"| HKDF
    HKDF --> MS

    style MS fill:#1a3a5c,color:#fff
    style DH4 fill:#4a2d1a,color:#fff
```

---

## Double Ratchet — Per-Message Encryption

After X3DH both sides have a `masterSecret`. The Double Ratchet derives a unique key for every single message.

### Two ratchets running simultaneously

```mermaid
graph LR
    subgraph Symmetric["Symmetric Ratchet (every message)"]
        CK0["chainKey₀"]
        MK0["messageKey₀\nencrypt → delete"]
        CK1["chainKey₁"]
        MK1["messageKey₁\nencrypt → delete"]
        CK2["chainKey₂"]

        CK0 -->|HKDF| MK0
        CK0 -->|HKDF| CK1
        CK1 -->|HKDF| MK1
        CK1 -->|HKDF| CK2
    end

    subgraph DH["DH Ratchet (every reply)"]
        RK0["rootKey"]
        ECDH["ECDH(new DH pair)"]
        RK1["new rootKey"]
        NCK["new chainKey\n(fresh entropy)"]

        RK0 --> ECDH
        ECDH --> RK1
        ECDH --> NCK
    end

    style MK0 fill:#4a2d1a,color:#fff
    style MK1 fill:#4a2d1a,color:#fff
    style NCK fill:#2d4a2d,color:#fff
```

### Conversation flow

```mermaid
sequenceDiagram
    participant Alice
    participant Bob

    Note over Alice,Bob: Session initialized (X3DH complete)

    Alice->>Bob: msg1 (DH_A, n=0) — symmetric ratchet
    Alice->>Bob: msg2 (DH_A, n=1) — symmetric ratchet
    Alice->>Bob: msg3 (DH_A, n=2) — symmetric ratchet

    Note over Bob: Sees new DH key → DH ratchet step
    Bob->>Alice: msg4 (DH_B, n=0) — new DH key, new chains

    Note over Alice: Sees new DH key → DH ratchet step
    Alice->>Bob: msg5 (DH_C, n=0) — new DH key, new chains

    Note over Alice,Bob: Each reply = fresh entropy injected into chain keys
```

### Message wire format

```mermaid
graph LR
    subgraph MSG["EncryptedMessage"]
        DHPUB["dhPub"]
        N["n"]
        PN["pn"]
        IV["iv"]
        CT["ciphertext"]
    end

    DHPUB --> DH_NOTE["sender DH public key\nchanged? → DH ratchet step"]
    N --> N_NOTE["message index in chain\ngap? → store skipped keys"]
    PN --> PN_NOTE["previous chain length\nneeded on DH step to skip old keys"]
    IV --> IV_NOTE["AES-GCM nonce 96-bit\nrandom, unique per message"]
    CT --> CT_NOTE["AES-256-GCM ciphertext\nincludes auth tag"]
```

### Out-of-order delivery

```mermaid
flowchart TD
    RECV["Receive message (dhPub, n)"]
    CHECK_SKIP{"Key in\nskippedKeys?"}
    USE_SKIP["Decrypt with stored key\nremove from skippedKeys"]
    CHECK_DH{"New DH key?"}
    SKIP_PN["skipMessageKeys(pn)\nstore keys for previous chain"]
    DH_STEP["dhRatchetStep\nnew recv + send chains"]
    SKIP_N["skipMessageKeys(n)\nstore keys up to n"]
    DECRYPT["advanceChain → messageKey\naesDecrypt"]

    RECV --> CHECK_SKIP
    CHECK_SKIP -->|yes| USE_SKIP
    CHECK_SKIP -->|no| CHECK_DH
    CHECK_DH -->|yes| SKIP_PN
    SKIP_PN --> DH_STEP
    DH_STEP --> SKIP_N
    CHECK_DH -->|no| SKIP_N
    SKIP_N --> DECRYPT
```

---

## HKDF — Key Derivation

```mermaid
graph TD
    INPUT["Input key material\n(ECDH output or chainKey)"]
    HKDF["HKDF-SHA-256\n\nsalt: 0x00...00\ninfo: context label"]

    INPUT --> HKDF

    HKDF -->|"info: TrustGram_X3DH_v1"| MS["masterSecret"]
    HKDF -->|"info: TrustGram_Ratchet_v1 (64 bytes)"| SPLIT["split in half"]
    SPLIT --> RK["rootKey (32 bytes)"]
    SPLIT --> CK["chainKey (32 bytes)"]
    HKDF -->|"info: TrustGram_MessageKey_v1"| MK["messageKey → AES"]
    HKDF -->|"info: TrustGram_ChainKey_v1"| NCK["nextChainKey"]

    style MS fill:#1a3a5c,color:#fff
    style MK fill:#4a2d1a,color:#fff
```

Same input + different `info` → **completely different, independent output**. The `_v1` suffix enables protocol versioning — bumping to `_v2` makes old and new clients cryptographically incompatible.

---

## Safety Numbers

```mermaid
flowchart TD
    subgraph Alice
        A_MY["IK_A.pub (65 bytes)"]
        A_THEIR["IK_B.pub (65 bytes)"]
    end

    subgraph Bob
        B_MY["IK_B.pub (65 bytes)"]
        B_THEIR["IK_A.pub (65 bytes)"]
    end

    SORT["lexicographic sort\n(same result for both parties)"]
    COMBINE["combined = smaller ‖ larger"]
    HASH["SHA-256(combined)"]
    DISPLAY["display: '3a4f 1c2b 9e87 ...'"]
    COMPARE["compare out-of-band\n(voice call, in person)"]
    OK["✅ Match → no MITM"]
    FAIL["❌ Mismatch → MITM detected"]

    A_MY --> SORT
    A_THEIR --> SORT
    B_MY --> SORT
    B_THEIR --> SORT
    SORT --> COMBINE
    COMBINE --> HASH
    HASH --> DISPLAY
    DISPLAY --> COMPARE
    COMPARE --> OK
    COMPARE --> FAIL

    style OK fill:#2d4a2d,color:#fff
    style FAIL fill:#4a2d1a,color:#fff
```

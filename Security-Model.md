# Security Model

---

## Core Guarantee

All cryptographic operations happen **exclusively in the user's browser**. The server and Telegram act as blind relays — they never see plaintext, private keys, or session secrets.

```mermaid
graph TB
    subgraph Alice_Device["Alice's Browser"]
        A_PLAIN["plaintext"]
        A_ENC["encrypt\nWeb Crypto API"]
        A_KEYS["private keys\nextractable: false"]
        A_PLAIN --> A_ENC
        A_KEYS -.->|"used but never exported"| A_ENC
    end

    subgraph Bob_Device["Bob's Browser"]
        B_DEC["decrypt\nWeb Crypto API"]
        B_PLAIN["plaintext"]
        B_KEYS["private keys\nextractable: false"]
        B_DEC --> B_PLAIN
        B_KEYS -.->|"used but never exported"| B_DEC
    end

    subgraph Relay["Blind Relay"]
        BOT["trustgram-bot"]
        TG["Telegram"]
    end

    A_ENC -->|"ciphertext only"| BOT
    BOT -->|"ciphertext only"| TG
    TG -->|"ciphertext only"| B_DEC

    style Alice_Device fill:#1a3a5c,color:#fff
    style Bob_Device fill:#1a3a5c,color:#fff
    style Relay fill:#3a1a1a,color:#fff
```

---

## What Each Party Sees

```mermaid
graph TD
    subgraph Can_See["trustgram-bot CAN see"]
        PUB["✅ Public keys (IK, SPK, OPK)\nby design — they're public"]
        META["✅ User IDs (Telegram)\nwho talks to whom, when"]
        CIPHER["✅ Encrypted blobs\nopaque ciphertext"]
    end

    subgraph Cannot_See["trustgram-bot CANNOT see"]
        PRIV["❌ Private keys\nnever transmitted"]
        PLAIN["❌ Plaintext\nencrypted before sending"]
        SESSION["❌ Session secrets\nmasterSecret, chainKey"]
    end

    style Can_See fill:#2d4a2d,color:#fff
    style Cannot_See fill:#4a1a1a,color:#fff
```

**Even with full server database dump** — attacker gets user IDs, public keys, unreadable ciphertext. Nothing decryptable.

---

## Threat Model

```mermaid
graph TD
    subgraph Protected["✅ Protected"]
        T1["Passive server compromise\nDB dump → only ciphertext"]
        T2["Active server compromise\ncan delay/drop, cannot decrypt"]
        T3["Network interception\nHTTPS + E2E payload"]
        T4["Past message exposure\nforward secrecy via symmetric ratchet"]
        T5["Future message exposure\nbreak-in recovery via DH ratchet"]
        T6["Tampered ciphertext\nAES-GCM auth tag detects any change"]
        T7["Private key exfiltration\nextractable: false blocks JS access"]
    end

    subgraph UserAction["⚠️ Requires user action"]
        T8["MITM key substitution\nserver replaces Bob's public keys\n→ mitigated by Safety Numbers"]
    end

    subgraph OutOfScope["❌ Out of scope"]
        T9["Compromised device\nphysical access = game over\nfor any E2E system"]
        T10["Metadata\nserver knows who talks to whom"]
        T11["OPK exhaustion\nfallback not yet implemented"]
        T12["SPK rotation\nnot yet implemented"]
    end

    style Protected fill:#1a3a1a,color:#fff
    style UserAction fill:#3a3a1a,color:#fff
    style OutOfScope fill:#3a1a1a,color:#fff
```

---

## Forward Secrecy

```mermaid
graph LR
    M1["msg1\nkey1 ✓"]
    M2["msg2\nkey2 ✓"]
    M3["msg3\nkey3 ✓"]
    COMP["⚡ compromise\nattacker gets key3"]
    M4["msg4\nkey4 ✗"]
    M5["msg5\nkey5 ✗"]
    DH["DH ratchet step\nfresh entropy"]
    M6["msg6\nkey6 ✓"]
    M7["msg7\nkey7 ✓"]

    M1 --> M2 --> M3 --> COMP --> M4 --> M5 --> DH --> M6 --> M7

    style COMP fill:#4a1a1a,color:#fff
    style M4 fill:#3a2a1a,color:#fff
    style M5 fill:#3a2a1a,color:#fff
    style DH fill:#2d4a2d,color:#fff
    style M6 fill:#1a3a1a,color:#fff
    style M7 fill:#1a3a1a,color:#fff
```

- **key3 compromised** → can decrypt msg3, cannot recover msg1/msg2 (deleted)
- **After DH ratchet step** → key6, key7 are cryptographically fresh, attacker locked out

---

## Key Non-Extractability

```mermaid
flowchart LR
    subgraph JS["JavaScript context"]
        CODE["application code\nbrowser extensions\nDevTools"]
    end

    subgraph WEBCRYPTO["WebCrypto subsystem (browser)"]
        KEY["private key bytes\n(opaque handle)"]
        OPS["ECDH / AES / HKDF\noperations"]
    end

    CODE -->|"use key (allowed)"| OPS
    CODE -->|"read raw bytes\n(BLOCKED)"| KEY
    OPS <--> KEY

    style KEY fill:#1a3a5c,color:#fff
    style WEBCRYPTO fill:#1a2a3a,color:#fff
```

`extractable: false` — `crypto.subtle.exportKey("raw", privateKey)` throws. Raw bytes never cross the boundary into JS.

---

## Code Auditability

```mermaid
graph LR
    SRC["src/*.ts\nopen source\nGitHub"]
    BUILD["esbuild\nbundle"]
    DIST["dist/crypto.js\nsingle file\n~11kb"]
    CF["Cloudflare Pages\nCDN"]
    HASH["SHA-384 hash\ncomputed from file"]
    UI["trustgram-ui\nindex.html"]
    BROWSER["Browser\nverifies hash\nbefore executing"]

    SRC -->|"npm run build"| BUILD
    BUILD --> DIST
    DIST --> CF
    CF --> HASH
    HASH -->|"integrity=sha384-..."| UI
    UI --> BROWSER

    style BROWSER fill:#2d4a2d,color:#fff
    style HASH fill:#1a3a5c,color:#fff
```

The browser **refuses to execute** `crypto.js` if the file content doesn't match the declared hash — CDN supply chain attacks are blocked.

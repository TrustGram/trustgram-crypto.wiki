# Cryptography

TrustGram uses the **Signal Protocol** — the same cryptography used by Signal, WhatsApp, and Wire.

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

All operations use the browser's built-in **Web Crypto API** — no third-party crypto libraries.

---

## Key Types

Each user holds four types of keys:

| Key | Name | Lifetime | Purpose |
|---|---|---|---|
| IK | Identity Key | Permanent | Long-term identity |
| SPK | Signed Pre-Key | Rotated periodically | Medium-term session key |
| OPK | One-Time Pre-Key | Consumed once | Per-session forward secrecy |
| EK | Ephemeral Key | Per session (Alice only) | Fresh entropy per session |

```
Bob's key bundle (published to server):

  IK_B  ──────────────────────────────  permanent
  SPK_B ──────────────────────────────  rotated periodically
  OPK_B[0]  ──┐
  OPK_B[1]    ├── consumed one per session, server removes after delivery
  OPK_B[2]    │
  ...      ───┘  (10 keys pre-generated)
```

---

## X3DH — Session Establishment

X3DH allows Alice to start an encrypted session with Bob **without Bob being online**.

### Full protocol flow

```
  BOB (offline)                SERVER               ALICE (online)
      │                           │                      │
      │── publish keys ──────────▶│                      │
      │   IK_B.pub                │                      │
      │   SPK_B.pub               │                      │
      │   OPK_B[0..9].pub         │                      │
      │                           │                      │
      │                           │◀─ fetch Bob's keys ──│
      │                           │                      │ generate EK_A
      │                           │── return bundle ────▶│
      │                           │   IK_B, SPK_B,       │ DH1 = ECDH(IK_A,  SPK_B)
      │                           │   OPK_B[0]           │ DH2 = ECDH(EK_A,  IK_B)
      │                           │   (server removes     │ DH3 = ECDH(EK_A,  SPK_B)
      │                           │    OPK_B[0])         │ DH4 = ECDH(EK_A,  OPK_B)
      │                           │                      │
      │                           │                      │ masterSecret = HKDF(DH1||DH2||DH3||DH4)
      │                           │                      │
      │◀─ receive senderInfo ─────────────────────────────│
      │   IK_A.pub                                        │
      │   EK_A.pub                                        │
      │   OPK_B[0].pub  (which OPK was used)              │
      │                                                   │
      │ DH1 = ECDH(SPK_B,  IK_A)                         │
      │ DH2 = ECDH(IK_B,   EK_A)                         │
      │ DH3 = ECDH(SPK_B,  EK_A)                         │
      │ DH4 = ECDH(OPK_B,  EK_A)                         │
      │                                                   │
      │ masterSecret = HKDF(DH1||DH2||DH3||DH4) ◀── same result
```

ECDH is commutative: `ECDH(a, B) = ECDH(b, A)` — both sides arrive at the same bytes without transmitting private keys.

### What each ECDH operation protects

```
  DH1 = ECDH(IK_A, SPK_B)  ──── Bob verifies Alice's long-term identity
  DH2 = ECDH(EK_A, IK_B)   ──── Alice verifies Bob's long-term identity
  DH3 = ECDH(EK_A, SPK_B)  ──── binds session to Bob's current SPK
  DH4 = ECDH(EK_A, OPK_B)  ──── forward secrecy (OPK destroyed after use)
                                  even if IK+SPK leak → this session is safe
```

---

## Double Ratchet — Per-Message Encryption

After X3DH both sides have a `masterSecret`. The Double Ratchet derives a unique key for **every single message**.

### Two ratchets running simultaneously

```
  SYMMETRIC RATCHET (every message)        DH RATCHET (every reply)
  ─────────────────────────────────        ────────────────────────
  chainKey₀                                rootKey
      │                                        │
      ├──HKDF──▶ messageKey₀ (encrypt, delete) │
      │                                     ECDH(new DH pair)
      └──HKDF──▶ chainKey₁                      │
                    │                       new rootKey
                    ├──▶ messageKey₁             │
                    └──▶ chainKey₂          new chainKey
                            │
                           ...

  Forward secrecy:                         Break-in recovery:
  can't go backwards                       fresh entropy per reply
```

### Conversation flow

```
  Alice                                    Bob
    │                                        │
    │──── msg1 (DH_A, n=0) ────────────────▶│  Bob: DH ratchet step
    │──── msg2 (DH_A, n=1) ────────────────▶│  Bob: symmetric chain
    │──── msg3 (DH_A, n=2) ────────────────▶│  Bob: symmetric chain
    │                                        │
    │◀─── msg4 (DH_B, n=0) ─────────────────│  Alice: DH ratchet step
    │                                        │
    │──── msg5 (DH_C, n=0) ────────────────▶│  Bob: DH ratchet step
    │                                        │

  Each reply = new DH key pair = fresh chain keys injected
```

### Initialization asymmetry

```
                Alice                           Bob
  dhSendKey   fresh random key pair            his SPK
  dhRecvKey   Bob's SPK.pub                   null
  sendChain   derived immediately             null (set on first decrypt)
  recvChain   null                            null

  Why Bob uses SPK:
  Alice computed ECDH(aliceDH, bobSPK)
  Bob must mirror: ECDH(bobSPK, aliceDH)
  → Bob's initial dhSendKey must be SPK
```

### Message wire format

```
  ┌─────────────────────────────────────────┐
  │           EncryptedMessage              │
  ├─────────────┬───────────────────────────┤
  │ dhPub       │ sender's DH public key    │  ← base64, triggers DH ratchet on change
  │ n           │ message index in chain    │  ← for out-of-order detection
  │ pn          │ previous chain length     │  ← needed to skip keys on DH step
  │ iv          │ AES-GCM nonce (96 bits)   │  ← random, unique per message
  │ ciphertext  │ AES-256-GCM output        │  ← includes authentication tag
  └─────────────┴───────────────────────────┘
```

### Out-of-order delivery

```
  Sent order:    msg0  msg1  msg2  msg3
  Arrived order: msg0  msg2  msg1  msg3
                       ↑
                       Bob receives msg2 first (n=2, expected n=1)

  1. skipMessageKeys: derive & store keys for n=0, n=1
  2. decrypt msg2 normally
  3. msg1 arrives later → look up stored key → decrypt

  skippedKeys = [{ dhKey, n: 1, messageKey }, ...]
  MAX_SKIP = 100  (protection against DoS)
```

---

## HKDF — Key Derivation

```
  Input key material (ECDH output or chainKey)
           │
           ▼
  ┌────────────────────┐
  │   HKDF-SHA-256     │
  │                    │
  │  salt:  0x00...00  │  ← zeros (input is already high-entropy ECDH output)
  │  info:  context    │  ← namespaces the output
  └────────────────────┘
           │
           ▼
  derived key bytes

  Context labels used:
  "TrustGram_X3DH_v1"        → master secret
  "TrustGram_Ratchet_v1"     → root key + chain key (64 bytes, split in half)
  "TrustGram_MessageKey_v1"  → AES encryption key
  "TrustGram_ChainKey_v1"    → next chain key
```

Same input + different `info` → **completely different output**. Knowing the message key tells you nothing about the chain key.

The `_v1` suffix enables protocol versioning — bumping to `_v2` makes old and new clients cryptographically incompatible, preventing silent failures.

---

## Safety Numbers

```
  Alice computes:                    Bob computes:
  ───────────────                    ────────────
  myArr   = IK_A.pub (65 bytes)      myArr   = IK_B.pub
  theirArr = IK_B.pub                theirArr = IK_A.pub

       lexicographic sort (same result regardless of who goes first)
                        │
                        ▼
          combined = smaller_key || larger_key

                        │
                        ▼
               SHA-256(combined)

                        │
                        ▼
          "3a4f 1c2b 9e87 f301 ..."   ← both get identical display
                        │
                  compare out-of-band
                  (voice call, in person)
                        │
              no match → MITM detected
```

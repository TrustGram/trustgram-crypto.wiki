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

---

## X3DH — Session Establishment

X3DH allows Alice to start an encrypted session with Bob **without Bob being online**.

### Bob publishes in advance

```
IK_B.pub   — permanent identity
SPK_B.pub  — medium-term signed pre-key
OPK_B.pub  — 10 one-time pre-keys (server removes after delivery)
```

### Alice initiates (4 ECDH operations)

```
DH1 = ECDH(IK_A.priv,  SPK_B.pub)   — authenticates Alice to Bob
DH2 = ECDH(EK_A.priv,  IK_B.pub)    — authenticates Bob to Alice
DH3 = ECDH(EK_A.priv,  SPK_B.pub)   — binds ephemeral key to Bob
DH4 = ECDH(EK_A.priv,  OPK_B.pub)   — one-time forward secrecy

masterSecret = HKDF(DH1 || DH2 || DH3 || DH4)
```

Alice sends Bob: `{ IK_A.pub, EK_A.pub, OPK_B.pub }`

### Bob reproduces the same secret (mirror operations)

```
DH1 = ECDH(SPK_B.priv, IK_A.pub)
DH2 = ECDH(IK_B.priv,  EK_A.pub)
DH3 = ECDH(SPK_B.priv, EK_A.pub)
DH4 = ECDH(OPK_B.priv, EK_A.pub)

masterSecret = HKDF(DH1 || DH2 || DH3 || DH4)   — identical result
```

ECDH is commutative: `ECDH(a, B) = ECDH(b, A)` — both sides arrive at the same bytes without transmitting private keys.

### What each operation protects

| Operation | Protection |
|---|---|
| DH1: `IK_A + SPK_B` | Bob verifies Alice's long-term identity |
| DH2: `EK_A + IK_B` | Alice verifies Bob's long-term identity |
| DH3: `EK_A + SPK_B` | Binds the session to Bob's current SPK |
| DH4: `EK_A + OPK_B` | Forward secrecy — even if IK and SPK leak, this session is safe because OPK is destroyed |

---

## Double Ratchet — Per-Message Encryption

After X3DH both sides have a `masterSecret`. The Double Ratchet uses it to derive a unique key for every single message.

### Why "Double"

Two ratchets run simultaneously:

**Symmetric ratchet** — advances on every message, provides forward secrecy:

```
chainKey₀ → messageKey₀  (used to encrypt, then deleted)
          → chainKey₁ → messageKey₁  (deleted)
                      → chainKey₂ → ...
```

Knowing `chainKey₂` you cannot recover `chainKey₁` — the function is one-way.

**DH ratchet** — advances on every reply, provides break-in recovery:

```
Alice → Bob: messages 1,2,3  (same DH key, symmetric ratchet only)
Bob → Alice: message 4       (new DH key → DH ratchet step, fresh chain key)
Alice → Bob: message 5       (new DH key → DH ratchet step again)
```

On every reply, the sender includes a new DH public key in the message header. The receiver performs ECDH and injects fresh entropy into the chain — even if the current state was compromised, future messages are safe.

### Initialization asymmetry

| | Alice | Bob |
|---|---|---|
| `dhSendKey` | Fresh random key pair | His SPK |
| `dhRecvKey` | Bob's SPK pub | null |
| `sendChainKey` | Derived immediately | null (set on first decrypt) |

Bob uses his SPK as the initial `dhSendKey` because Alice computed `ECDH(aliceDH, bobSPK)` — Bob must start with SPK for the first DH output to match.

### Message header

Every encrypted message carries:

```
dhPub      — sender's current DH public key
n          — message index in current chain
pn         — message count in previous chain
iv         — AES-GCM nonce (96 bits, random)
ciphertext — AES-256-GCM output including authentication tag
```

### Out-of-order delivery

When message `n=3` arrives before `n=1`:

1. Receiver derives and stores keys for `n=1` and `n=2` in `skippedKeys`
2. Decrypts `n=3` normally
3. When `n=1` and `n=2` arrive later — looks up pre-stored keys

Maximum 100 skipped keys stored. Exceeding this throws `"Too many skipped messages"` to prevent memory exhaustion.

---

## HKDF — Key Derivation

HKDF (RFC 5869) derives cryptographically independent keys from a shared secret.

The `info` parameter namespaces each derivation — same input with different `info` produces completely different output:

```
HKDF(secret, salt, "TrustGram_X3DH_v1")        → master secret
HKDF(secret, salt, "TrustGram_Ratchet_v1")      → root/chain keys
HKDF(secret, salt, "TrustGram_MessageKey_v1")   → AES encryption key
HKDF(secret, salt, "TrustGram_ChainKey_v1")     → next chain key
```

The `_v1` suffix enables future protocol versioning — changing to `_v2` makes old and new clients cryptographically incompatible, preventing silent interoperability failures.

---

## Safety Numbers

Both users compute:

```
combined = sort_lexicographically(IK_A.pub, IK_B.pub)
fingerprint = SHA-256(combined)
display = hex grouped in 4-char blocks: "3a4f 1c2b 9e87 ..."
```

Lexicographic sort ensures both sides produce the same hash regardless of who computes first. Users compare `display` out-of-band (voice, in person) to detect MITM substitution of public keys.

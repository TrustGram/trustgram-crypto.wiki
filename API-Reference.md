# API Reference

All public functions are exported from `dist/crypto.js`. This is the only file `trustgram-ui` needs to import.

Every key pair has two distinct long-term keys: an **identity key** (ECDH P-256, for key agreement) and a **signing key** (ECDSA P-256, which signs the signed pre-key and acts as the trust anchor).

---

## Identity

### `createIdentity()`

Generate a new identity bundle: Identity Key (ECDH) + Signing Key (ECDSA) + Signed Pre-Key + 10 One-Time Pre-Keys.

Call once on first launch. Store the result in IndexedDB — private keys are non-extractable and cannot be reconstructed.

```typescript
const identity = await createIdentity()
// identity: IdentityKeyBundle
```

---

### `getPublicBundle(identity)`

Export the public halves of an identity bundle for publishing to the server.

```typescript
const bundle = await getPublicBundle(identity)
// bundle: PublicKeyBundle
// {
//   identityKey:           string   — base64 raw ECDH public key
//   signingKey:            string   — base64 SPKI ECDSA public key
//   signedPreKey:          string   — base64 raw ECDH public key
//   signedPreKeySignature: string   — base64 ECDSA(signingKey, signedPreKey)
//   oneTimePreKeys:        string[] — base64[], 10 keys
// }
```

---

### `signSPK(identity, newSignedPreKey)`

Sign a freshly-rotated signed pre-key with the identity's long-term **signing key**. Used when rotating the SPK (`PUT /keys/spk`) without regenerating the rest of the identity.

```typescript
const signature = await signSPK(identity, newSpkKeyPair)
// signature: string — base64 ECDSA over the raw public-key bytes
```

---

## Session Establishment

### `initiateSession(myIdentity, theirBundle)`

**Alice's side.** Establish a session with Bob using his public key bundle (as returned by the server, OPK already consumed). Runs X3DH to derive a shared master secret, then initialises the Double Ratchet.

```typescript
const { state, senderInfo } = await initiateSession(aliceIdentity, bobRecipientBundle)

// state      — Alice's initial RatchetState, ready to encrypt
// senderInfo — must be sent to Bob so he can reproduce the master secret
// {
//   identityKey:     string       — Alice's IK public key (base64)
//   ephemeralKey:    string       — Alice's EK public key (base64)
//   oneTimePreKeyId: string | null — the OPK *public key* used (named "Id" for wire-compat), null if none
// }
```

---

### `acceptSession(myIdentity, usedOneTimePreKey, senderIdentityKey, senderEphemeralKey, spkOverride?)`

**Bob's side.** Accept a session initiated by Alice. Reproduces Alice's master secret by mirroring the X3DH operations.

```typescript
const bobState = await acceptSession(
    bobIdentity,
    senderInfo.oneTimePreKeyId,   // OPK public key Alice used (or null)
    senderInfo.identityKey,       // Alice's IK pub
    senderInfo.ephemeralKey       // Alice's EK pub
)
```

- If `usedOneTimePreKey` is `null`, the session uses 3 DH operations (DH1–DH3, no DH4) — the **no-OTK fallback** when Bob's pool is exhausted. Security is slightly weaker but messaging continues.
- `spkOverride` (optional) uses a specific SPK pair instead of `myIdentity.signedPreKey`; used internally by `acceptSessionAndDecryptFirstMessage` to retry through retired SPKs.

**Throws** `"One-time pre-key not found"` if `usedOneTimePreKey` is a non-null key that doesn't match any stored OPK.

---

### `acceptSessionAndDecryptFirstMessage(myIdentity, senderInfo, encryptedMessage)`

**Bob's side, preferred entry point.** Bootstraps a receiver session **and** decrypts the first message in one call, transparently handling signed-pre-key rotation.

If Alice cached Bob's bundle *before* he rotated his signed pre-key, her message is bound to Bob's **old** SPK. There's no way to know which SPK was used except by trying decryption, so this helper tries the current SPK and then each retired SPK (`myIdentity.oldSignedPreKeys`) in order until the AES-GCM tag verifies.

```typescript
const { state, plaintext } = await acceptSessionAndDecryptFirstMessage(
    bobIdentity,
    senderInfo,        // { identityKey, ephemeralKey, oneTimePreKeyId }
    firstMessage       // the EncryptedMessage from the inbox
)
```

**Throws** the last decryption error if none of the candidate SPKs succeed.

---

## Messaging

### `encryptMessage(state, plaintext)`

Encrypt a UTF-8 string, advancing the ratchet state. The plaintext is **bucket-padded** (see [Cryptography](Cryptography#bucket-padding)) before encryption so ciphertext length leaks only a coarse size bucket.

```typescript
const { message, state: nextState } = await encryptMessage(state, "hello")

// message: EncryptedMessage
// { dhPub, n, pn, iv, ciphertext } — all base64 strings / numbers
```

> Always use `nextState` for the next call — states are immutable.

---

### `decryptMessage(state, message)`

Decrypt an incoming message, advancing the ratchet state. Handles out-of-order delivery automatically (stores skipped keys internally) and strips the bucket padding.

```typescript
const { plaintext, state: nextState } = await decryptMessage(state, message)
```

**Throws** if:
- The authentication tag is invalid (tampered data or wrong key).
- More than 100 messages were skipped in one step (`MAX_SKIP`, DoS protection). The persisted skipped-key array is additionally capped at 500 total (`MAX_TOTAL_SKIPPED`).

> Always use `nextState` for the next call.

---

## Safety Numbers

### `computeFingerprint(myIdentity, theirIdentityKeyB64, theirSigningKeyB64)`

Compute a safety number from **both** parties' long-term keys. It binds each side's `identityKey` **and** `signingKey` — otherwise an attacker could swap one half without changing the fingerprint.

Both users compute the same value regardless of who calls first — each side's `(identityKey ‖ signingKey)` is concatenated, then the two halves are sorted lexicographically before hashing. Compare the `display` string out-of-band to detect MITM.

```typescript
const fp = await computeFingerprint(aliceIdentity, bobPublic.identityKey, bobPublic.signingKey)

// fp.hex     — "3a4f1c..." (64-char SHA-256 hex)
// fp.display — "3a4f 1c2b 9e87 ..." (grouped for readability)
```

> The UI layer pins this fingerprint on first use (TOFU) and raises a key-change alert if it ever changes. See [Security Model](Security-Model).

---

## Types

```typescript
interface KeyPair {
    privateKey: CryptoKey  // non-extractable
    publicKey:  CryptoKey
}

interface RetiredSignedPreKey {
    keyPair:   KeyPair
    retiredAt: number      // epoch ms when this SPK was retired
}

interface IdentityKeyBundle {
    identityKey:       KeyPair                 // ECDH P-256 — X3DH key agreement
    signingKey:        KeyPair                 // ECDSA P-256 — signs SPK + trust anchor
    signedPreKey:      KeyPair
    oldSignedPreKeys?: RetiredSignedPreKey[]   // recently retired SPKs (in-flight decrypt)
    oneTimePreKeys:    KeyPair[]
}

interface PublicKeyBundle {
    identityKey:           string    // base64 raw ECDH
    signingKey:            string    // base64 SPKI ECDSA
    signedPreKey:          string    // base64 raw ECDH
    signedPreKeySignature: string    // base64 ECDSA(signingKey, signedPreKey)
    oneTimePreKeys:        string[]  // base64[]
}

interface RecipientKeyBundle {
    identityKey:           string         // base64 ECDH
    signingKey:            string         // base64 SPKI ECDSA
    signedPreKey:          string         // base64
    signedPreKeySignature: string         // base64 ECDSA signature
    oneTimePreKey:         string | null  // base64, or null if pool exhausted
}

interface RatchetState {
    dhSendKey:     KeyPair
    dhRecvKey:     CryptoKey | null
    // Symmetric material is held as non-extractable CryptoKey objects (not raw
    // bytes), so the whole state is structurally cloneable into IndexedDB while
    // its key material can never be exported to JS.
    rootKey:       CryptoKey
    sendChainKey:  CryptoKey | null
    recvChainKey:  CryptoKey | null
    sendCount:     number
    recvCount:     number
    prevSendCount: number
    skippedKeys:   SkippedKey[]
}

interface SkippedKey {
    dhKey:      string     // base64 sender DH public key (identifies the chain)
    n:          number     // message number within that chain
    messageKey: CryptoKey  // non-extractable AES-256-GCM key
}

interface EncryptedMessage {
    dhPub:      string  // base64 — sender's current DH public key
    n:          number  // message number in current chain
    pn:         number  // message count in previous chain
    iv:         string  // base64 — AES-GCM nonce
    ciphertext: string  // base64 — AES-256-GCM output incl. auth tag
}

interface Fingerprint {
    hex:     string  // full 64-char hex
    display: string  // "1234 5678 ..."
}
```

---

## Related Pages

- [Cryptography](Cryptography) — protocol internals (X3DH, Double Ratchet, bucket padding)
- [Security Model](Security-Model) — threat model and TOFU pinning
- [Getting Started](Getting-Started) — minimal end-to-end usage

# API Reference

All public functions are exported from `dist/crypto.js`. This is the only file trustgram-ui needs to import.

---

## Identity

### `createIdentity()`

Generate a new identity bundle: Identity Key + Signed Pre-Key + 10 One-Time Pre-Keys.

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
//   identityKey: string      — base64
//   signedPreKey: string     — base64
//   oneTimePreKeys: string[] — base64[], 10 keys
// }
```

---

## Session Establishment

### `initiateSession(myIdentity, theirBundle)`

**Alice's side.** Establish a session with Bob using his public key bundle.

Runs X3DH to derive a shared master secret, then initialises the Double Ratchet.

```typescript
const { state, senderInfo } = await initiateSession(aliceIdentity, {
    identityKey:   bobPublic.identityKey,
    signedPreKey:  bobPublic.signedPreKey,
    oneTimePreKey: bobPublic.oneTimePreKeys[0]
})

// state      — Alice's initial RatchetState, ready to encrypt
// senderInfo — must be sent to Bob so he can reproduce the master secret
// {
//   identityKey:      string — Alice's IK public key (base64)
//   ephemeralKey:     string — Alice's EK public key (base64)
//   oneTimePreKeyId:  string — which OPK was used
// }
```

---

### `acceptSession(myIdentity, usedOneTimePreKey, senderIdentityKey, senderEphemeralKey)`

**Bob's side.** Accept a session initiated by Alice.

Reproduces Alice's master secret by mirroring the X3DH operations.

```typescript
const bobState = await acceptSession(
    bobIdentity,
    senderInfo.oneTimePreKeyId,   // which OPK Alice used
    senderInfo.identityKey,       // Alice's IK pub
    senderInfo.ephemeralKey       // Alice's EK pub
)
```

If `usedOneTimePreKey` is `null`, the session is established with 3 DH operations (DH1–DH3, no DH4). This is the **no-OTK fallback** used when the server has no OTKs left in Bob's pool. Security is slightly weaker than the full 4-DH session, but messaging continues uninterrupted.

**Throws** `"One-time pre-key not found"` if `usedOneTimePreKey` is a non-null key ID that doesn't match any stored OPK.

---

## Messaging

### `encryptMessage(state, plaintext)`

Encrypt a UTF-8 string, advancing the ratchet state.

```typescript
const { message, state: nextState } = await encryptMessage(state, "hello")

// message: EncryptedMessage
// {
//   dhPub:      string — sender's current DH public key (base64)
//   n:          number — message index in current chain
//   pn:         number — message count in previous chain
//   iv:         string — AES-GCM nonce (base64)
//   ciphertext: string — AES-256-GCM output with auth tag (base64)
// }
```

> Always use `nextState` for the next call.

---

### `decryptMessage(state, message)`

Decrypt an incoming message, advancing the ratchet state.

Handles out-of-order delivery automatically.

```typescript
const { plaintext, state: nextState } = await decryptMessage(state, message)
```

**Throws** if:
- Authentication tag is invalid (tampered data or wrong key)
- More than 100 messages were skipped (`"Too many skipped messages"`)

> Always use `nextState` for the next call.

---

## Safety Numbers

### `computeFingerprint(myIdentity, theirIdentityKeyB64)`

Compute a safety number from both parties' identity keys.

Both users compute the same value regardless of who calls first — keys are sorted lexicographically before hashing.

Users should compare the `display` string out-of-band (voice call, in person) to detect MITM attacks.

```typescript
const fp = await computeFingerprint(aliceIdentity, bobPublic.identityKey)

// fp.hex     — "3a4f1c..." (64-char SHA-256 hex)
// fp.display — "3a4f 1c2b 9e87 ..." (grouped for readability)
```

---

## Types

```typescript
interface IdentityKeyBundle {
    identityKey:    KeyPair
    signedPreKey:   KeyPair
    oneTimePreKeys: KeyPair[]
}

interface KeyPair {
    privateKey: CryptoKey  // non-extractable
    publicKey:  CryptoKey
}

interface PublicKeyBundle {
    identityKey:    string    // base64
    signedPreKey:   string    // base64
    oneTimePreKeys: string[]  // base64[]
}

interface RecipientKeyBundle {
    identityKey:   string  // base64
    signedPreKey:  string  // base64
    oneTimePreKey: string  // base64 (one key, server removes after delivery)
}

interface RatchetState {
    dhSendKey:     KeyPair
    dhRecvKey:     CryptoKey | null
    rootKey:       ArrayBuffer
    sendChainKey:  ArrayBuffer | null
    recvChainKey:  ArrayBuffer | null
    sendCount:     number
    recvCount:     number
    prevSendCount: number
    skippedKeys:   SkippedKey[]
}

interface EncryptedMessage {
    dhPub:      string  // base64
    n:          number
    pn:         number
    iv:         string  // base64
    ciphertext: string  // base64
}

interface Fingerprint {
    hex:     string  // full 64-char hex
    display: string  // "1234 5678 ..."
}
```

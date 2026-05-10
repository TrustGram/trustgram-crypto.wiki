# Security Model

---

## Core Guarantee

All cryptographic operations happen **exclusively in the user's browser**. The server and Telegram act as blind relays — they never see plaintext, private keys, or session secrets.

```
Alice's browser                      Bob's browser
┌─────────────────┐                 ┌─────────────────┐
│  encrypt(msg)   │                 │  decrypt(msg)   │
│  Web Crypto API │                 │  Web Crypto API │
└────────┬────────┘                 └────────▲────────┘
         │ ciphertext only                   │
         ▼                                   │
   trustgram-bot  ────── Telegram ───────────┘
   (blind relay)         (blind transport)
```

---

## What the Server Sees

| Data | Server has access |
|---|---|
| User IDs (Telegram) | ✅ Yes |
| Public keys (IK, SPK, OPK) | ✅ Yes — by design, they're public |
| Encrypted message blobs | ✅ Yes — opaque ciphertext |
| Plaintext messages | ❌ No |
| Private keys | ❌ No — never leave the browser |
| Session secrets (masterSecret, chainKey) | ❌ No |

**Even with full server compromise**, an attacker gains only user IDs, public keys, and unreadable ciphertext.

---

## What Telegram Sees

Same as the server — only opaque encrypted blobs delivered as messages. Telegram acts as an untrusted transport layer.

---

## Threat Model

### ✅ Protected against

**Passive server compromise** — attacker reads the database. Gets only ciphertext.

**Active server compromise** — attacker controls the server. Can delay or drop messages but cannot decrypt them.

**Network interception** — all traffic is HTTPS + end-to-end encrypted payload.

**Past message exposure** — forward secrecy via symmetric ratchet. Compromising today's keys does not expose yesterday's messages.

**Future message exposure** — break-in recovery via DH ratchet. After the next exchange both sides generate fresh keys.

**Tampered ciphertext** — AES-256-GCM includes an authentication tag. Any modification causes decryption to throw.

**Wrong key decryption** — same authentication tag failure.

---

### ⚠️ Requires user action

**MITM during key exchange** — the server could substitute Bob's public keys with attacker's keys. Mitigated by [Safety Numbers](Cryptography#safety-numbers) — users must compare fingerprints out-of-band to confirm no substitution occurred.

---

### ❌ Out of scope

**Compromised device** — if an attacker has physical access to the device and can read IndexedDB or observe the browser, all bets are off. This is true for any client-side encryption system.

**Metadata** — the server knows who talks to whom and when. Message content is protected, not the fact of communication.

**OPK exhaustion** — if Bob's one-time pre-keys are exhausted, new sessions fall back to SPK only (DH4 omitted). Not yet implemented — current code always requires an OPK.

**SPK rotation** — signed pre-keys should be rotated periodically. Not yet implemented.

---

## Key Non-Extractability

Private keys are generated with `extractable: false`:

```typescript
crypto.subtle.generateKey(
    { name: "ECDH", namedCurve: "P-256" },
    false,  // ← extractable: false
    ["deriveKey", "deriveBits"]
)
```

JavaScript code **cannot read the raw private key bytes** even if it runs on the same page. The key lives inside the browser's WebCrypto subsystem. An attacker injecting JS into the page cannot exfiltrate private keys directly — they can only use them through the WebCrypto API (which requires knowing what operations to call).

---

## Code Auditability

The entire cryptographic implementation is:

1. **Open source** — [github.com/TrustGram/trustgram-crypto](https://github.com/TrustGram/trustgram-crypto)
2. **Single bundled file** — `dist/crypto.js`, no dynamic imports, no obfuscation
3. **Verifiable via SRI** — trustgram-ui loads the script with `integrity="sha384-..."`, the browser refuses to execute if the hash doesn't match

To verify the deployed code matches the source:

```bash
curl https://trustgram-crypto.pages.dev/dist/crypto.js | openssl dgst -sha384 -binary | base64
```

Compare with the `integrity` attribute in trustgram-ui's HTML.

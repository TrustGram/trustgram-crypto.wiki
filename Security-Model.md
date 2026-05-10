# Security Model

---

## Core Guarantee

All cryptographic operations happen **exclusively in the user's browser**. The server and Telegram act as blind relays.

```
  Alice's browser           trustgram-bot          Bob's browser
  ┌──────────────┐          ┌───────────┐          ┌──────────────┐
  │              │          │           │          │              │
  │  plaintext   │          │           │          │  plaintext   │
  │      │       │          │           │          │      ▲       │
  │   encrypt    │          │           │          │   decrypt    │
  │      │       │          │           │          │      │       │
  │  ciphertext ─┼──────────┼─ relay ───┼──────────┼─ ciphertext │
  │              │          │  (blind)  │          │              │
  └──────────────┘          └───────────┘          └──────────────┘

  Private keys: never leave browser
  Plaintext:    never leaves browser
  Server sees:  opaque bytes only
```

---

## What Each Party Sees

```
  ┌────────────────────┬──────────────────────────────────────────────┐
  │ Party              │ Can see                                      │
  ├────────────────────┼──────────────────────────────────────────────┤
  │ trustgram-bot      │ ✅ User IDs (Telegram)                       │
  │                    │ ✅ Public keys (IK, SPK, OPK) — by design    │
  │                    │ ✅ Encrypted blobs (opaque ciphertext)        │
  │                    │ ✅ Metadata: who talks to whom, when          │
  │                    │ ❌ Plaintext                                  │
  │                    │ ❌ Private keys                               │
  │                    │ ❌ Session secrets (masterSecret, chainKey)   │
  ├────────────────────┼──────────────────────────────────────────────┤
  │ Telegram           │ ✅ User accounts, phone numbers               │
  │                    │ ✅ Encrypted blobs (delivered as messages)    │
  │                    │ ❌ Plaintext                                  │
  │                    │ ❌ Any key material                           │
  ├────────────────────┼──────────────────────────────────────────────┤
  │ Network attacker   │ ✅ Encrypted HTTPS traffic (opaque)           │
  │                    │ ❌ Anything useful (TLS + E2E)                │
  └────────────────────┴──────────────────────────────────────────────┘
```

**Even with full server database dump** — attacker gets user IDs, public keys, unreadable ciphertext. Nothing else.

---

## Threat Model

### ✅ Protected

```
  Threat                          Defense
  ──────────────────────────────────────────────────────────────
  Passive server compromise       AES-256-GCM ciphertext, no plaintext stored
  Active server compromise        Can delay/drop messages, cannot decrypt
  Network interception            HTTPS + E2E encrypted payload
  Past message exposure           Symmetric ratchet — keys deleted after use
  Future message exposure         DH ratchet — fresh keys after each reply
  Tampered ciphertext             AES-GCM auth tag — any change throws error
  Wrong key decryption            Same auth tag failure
  Private key exfiltration via JS extractable: false — key bytes inaccessible to JS
```

### ⚠️ Requires user action

```
  Threat                          Mitigation
  ──────────────────────────────────────────────────────────────
  MITM key substitution           Safety Numbers — compare fingerprints
  (server replaces Bob's          out-of-band (voice, in person)
   public keys with attacker's)
```

### ❌ Out of scope

```
  Threat                          Reason
  ──────────────────────────────────────────────────────────────
  Compromised device              Physical access → game over for any E2E system
  Metadata (who talks to whom)    Server sees user IDs and timing
  OPK exhaustion                  Fallback to SPK-only not yet implemented
  SPK rotation                    Not yet implemented
```

---

## Forward Secrecy

```
  Time ──────────────────────────────────────────────────────────▶

  msg1   msg2   msg3      [compromise]      msg4   msg5   msg6
   │      │      │              │            │      │      │
  key1   key2   key3       attacker         key4   key5   key6
   ✓      ✓      ✓         gets key3         ✗      ✗      ✗
                          (key3 = current)
                                │
                         can decrypt msg3
                         cannot go back to msg1, msg2  ← forward secrecy
                         cannot go forward to msg4+    ← break-in recovery
                                                          (after next DH step)
```

---

## Key Non-Extractability

```
  JavaScript code           WebCrypto subsystem (browser)
  ┌──────────────┐          ┌──────────────────────────────┐
  │              │          │                              │
  │  use key ────┼─────────▶│  ECDH / AES / HKDF ops      │
  │              │          │                              │
  │  read key? ──┼──✗       │  private key bytes           │
  │  (blocked)   │          │  (never cross this boundary) │
  └──────────────┘          └──────────────────────────────┘

  extractable: false  →  crypto.subtle.exportKey("raw", privateKey) throws
```

An attacker injecting malicious JS into the page **cannot exfiltrate private key bytes** — they can only trigger operations through the WebCrypto API, which requires knowing the exact call sequence and parameters.

---

## Code Auditability

```
  Source code                 Build                    Deployment
  ┌──────────────┐            ┌──────────┐             ┌────────────────┐
  │ src/*.ts     │──esbuild──▶│crypto.js │──CF Pages──▶│ CDN            │
  │ (open source)│            │(single   │             │                │
  └──────────────┘            │ file)    │             │ integrity=     │
                              └──────────┘             │ "sha384-..."   │
                                   │                   └───────┬────────┘
                                   │                           │
                                   └──── SHA-384 hash ─────────┘
                                         must match

  Verify deployed code:
  curl https://trustgram-crypto.pages.dev/dist/crypto.js \
    | openssl dgst -sha384 -binary | base64
  → compare with integrity attribute in trustgram-ui HTML
```

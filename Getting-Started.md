# Getting Started

## Prerequisites

- Node.js 18+
- Git

## Install

```bash
git clone https://github.com/TrustGram/trustgram-crypto
cd trustgram-crypto
npm install
```

## Build

```bash
npm run build
```

### Build pipeline

```mermaid
graph LR
    TS["src/index.ts\nsrc/x3dh.ts\nsrc/ratchet.ts\nsrc/primitives.ts\nsrc/types.ts"]
    ESBUILD["esbuild\n--bundle\n--format=esm\n--sourcemap"]
    DIST["dist/crypto.js\n~17kb"]
    MAP["dist/crypto.js.map\nsource map"]

    TS --> ESBUILD
    ESBUILD --> DIST
    ESBUILD --> MAP

    style DIST fill:#1a3a5c,color:#fff
```

Import in trustgram-ui:

```html
<script type="module">
    import * as TrustGramCrypto from "./dist/crypto.js"
</script>
```

Or via Cloudflare Pages with SRI verification:

```html
<script type="module"
    src="https://trustgram-crypto.pages.dev/dist/crypto.js"
    integrity="sha384-...">
</script>
```

---

## Run Tests

```bash
# First time only
npx playwright install chromium --with-deps

npx playwright test
```

### Test architecture

```mermaid
graph TB
    subgraph Node["Node.js (Playwright)"]
        TEST["crypto.test.ts\npage.evaluate(async () => {\n  // test logic here\n})"]
    end

    subgraph Browser["Chromium Browser"]
        HTML["tests/test.html\nloads dist/crypto.js"]
        CRYPTO["window.TrustGramCrypto\nWeb Crypto API available"]
        HTML --> CRYPTO
    end

    TEST -->|"evaluate() — runs in browser"| CRYPTO
    CRYPTO -->|"returns JSON result"| TEST

    NOTE["Why real browser:\nWeb Crypto API is not available in Node.js"]

    style Browser fill:#1a3a5c,color:#fff
    style NOTE fill:#3a3a1a,color:#fff
```

### Expected output

```
18 passed

┌────────────┬────────────┬─────────┬───────────┬────────┐
│ Name       │ Coverage % │ Covered │ Uncovered │  Total │
├────────────┼────────────┼─────────┼───────────┼────────┤
│ Statements │   100.00 % │     163 │         0 │    163 │
│ Branches   │   100.00 % │      19 │         0 │     19 │
│ Functions  │   100.00 % │      36 │         0 │     36 │
│ Lines      │   100.00 % │     423 │         0 │    423 │
└────────────┴────────────┴─────────┴───────────┴────────┘
```

---

## Quick Usage Example

```typescript
import {
    createIdentity, getPublicBundle,
    initiateSession, acceptSessionAndDecryptFirstMessage,
    encryptMessage, decryptMessage,
    computeFingerprint
} from "./dist/crypto.js"

// 1. First launch — generate identity (store in IndexedDB)
const aliceIdentity = await createIdentity()
const bobIdentity   = await createIdentity()

// 2. Bob publishes public keys to the server
const bobPublic = await getPublicBundle(bobIdentity)

// 3. Alice fetches Bob's bundle (server consumes one OPK) and initiates.
//    A RecipientKeyBundle carries the signing key + signature so Alice can
//    verify the signed pre-key before using it.
const bobRecipientBundle = {
    identityKey:           bobPublic.identityKey,
    signingKey:            bobPublic.signingKey,
    signedPreKey:          bobPublic.signedPreKey,
    signedPreKeySignature: bobPublic.signedPreKeySignature,
    oneTimePreKey:         bobPublic.oneTimePreKeys[0] ?? null,
}
const { state: aliceState, senderInfo } = await initiateSession(aliceIdentity, bobRecipientBundle)

// 4. Alice encrypts the first message
const { message } = await encryptMessage(aliceState, "hello bob")

// 5. Bob accepts the session AND decrypts the first message in one call
//    (transparently retries through retired SPKs after a rotation)
const { state: bobState, plaintext } = await acceptSessionAndDecryptFirstMessage(
    bobIdentity,
    senderInfo,   // { identityKey, ephemeralKey, oneTimePreKeyId }
    message
)
// plaintext === "hello bob"

// 6. Subsequent messages use encrypt/decrypt directly
const { message: m2, state: aliceState2 } = await encryptMessage(aliceState, "second message")
const { plaintext: p2 }                   = await decryptMessage(bobState, m2)

// 7. Safety numbers — compare out-of-band to detect MITM (binds both long-term keys)
const fp = await computeFingerprint(aliceIdentity, bobPublic.identityKey, bobPublic.signingKey)
// fp.display === "3a4f 1c2b 9e87 ..."
```

> `acceptSession(...)` (lower-level, without the first-message decrypt) is still exported if you need to bootstrap state separately.

> **Important:** `RatchetState` is immutable. Always use the `state` returned from each call.

---

## CI Pipeline

```mermaid
graph TD
    PUSH["push to main"]
    CHECKOUT["actions/checkout"]
    NODE["actions/setup-node\nNode.js 24"]
    INSTALL["npm install"]
    BUILD["npm run build\n→ dist/crypto.js"]
    PW["playwright install chromium"]
    TEST["playwright test\n18 tests"]
    UPLOAD["upload-artifact\ncoverage/\n(always, even on failure)"]

    PUSH --> CHECKOUT --> NODE --> INSTALL --> BUILD --> PW --> TEST --> UPLOAD

    style TEST fill:#1a3a5c,color:#fff
    style UPLOAD fill:#2d4a2d,color:#fff
```

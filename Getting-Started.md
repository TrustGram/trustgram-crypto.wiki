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

### What the build does

```
  src/index.ts
  src/x3dh.ts          esbuild          dist/crypto.js
  src/ratchet.ts   ─────────────────▶   dist/crypto.js.map
  src/primitives.ts    (bundle + ESM
  src/types.ts          + sourcemap)
```

Outputs `dist/crypto.js` — a single bundled ESM file. Import it in trustgram-ui:

```html
<script type="module">
    import * as TrustGramCrypto from "./dist/crypto.js"
</script>
```

Or via Cloudflare Pages with SRI verification:

```html
<script type="module" src="https://trustgram-crypto.pages.dev/dist/crypto.js"
        integrity="sha384-..."></script>
```

## Run Tests

```bash
# First time only — install Chromium browser
npx playwright install chromium --with-deps

# Run tests
npx playwright test
```

### Test architecture

```
  Node.js (Playwright)
  ┌────────────────────────────────────────┐
  │  crypto.test.ts                        │
  │                                        │
  │  page.evaluate(async () => {           │
  │    // runs here ─────────────────────┐ │
  │  })                                  │ │
  └──────────────────────────────────────┼─┘
                                         │
                              ┌──────────▼──────────┐
                              │  Chromium browser   │
                              │                     │
                              │  test.html          │
                              │  └─ dist/crypto.js  │
                              │     (Web Crypto API)│
                              └─────────────────────┘

  Why real browser: Web Crypto API is not available in Node.js
```

Expected output:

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

## Quick Usage Example

```typescript
import {
    createIdentity, getPublicBundle,
    initiateSession, acceptSession,
    encryptMessage, decryptMessage,
    computeFingerprint
} from "./dist/crypto.js"

// 1. First launch — generate and store identity
const aliceIdentity = await createIdentity()
const bobIdentity   = await createIdentity()

// 2. Bob publishes public keys to server
const bobPublic = await getPublicBundle(bobIdentity)

// 3. Alice fetches Bob's bundle and initiates session
const { state: aliceState, senderInfo } = await initiateSession(aliceIdentity, {
    identityKey:   bobPublic.identityKey,
    signedPreKey:  bobPublic.signedPreKey,
    oneTimePreKey: bobPublic.oneTimePreKeys[0]
})

// 4. Alice sends senderInfo to Bob via Telegram
// 5. Bob accepts the session
const bobState = await acceptSession(
    bobIdentity,
    senderInfo.oneTimePreKeyId,
    senderInfo.identityKey,
    senderInfo.ephemeralKey
)

// 6. Messaging
const { message, state: aliceState2 } = await encryptMessage(aliceState, "hello bob")
const { plaintext }                    = await decryptMessage(bobState, message)
console.log(plaintext) // "hello bob"

// 7. Safety numbers — compare out-of-band to detect MITM
const fp = await computeFingerprint(aliceIdentity, bobPublic.identityKey)
console.log(fp.display) // "3a4f 1c2b 9e87 ..."
```

> **Important:** `RatchetState` is immutable. Always use the `state` returned from each call — never reuse an old state.

## CI Pipeline

```
  push to main
       │
       ▼
  ┌─────────────────────────────────────────┐
  │           GitHub Actions                │
  │                                         │
  │  1. checkout                            │
  │  2. setup Node.js 24                    │
  │  3. npm install                         │
  │  4. npm run build  ──▶ dist/crypto.js   │
  │  5. playwright install chromium         │
  │  6. playwright test  ──▶ 18 tests       │
  │  7. upload coverage/ artifact           │
  └─────────────────────────────────────────┘
```

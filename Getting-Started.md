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

Tests run in a real Chromium browser to ensure Web Crypto API compatibility.

Expected output:

```
18 passed

Statements   100.00%
Branches     100.00%
Functions    100.00%
Lines        100.00%
```

## Quick Usage Example

```typescript
import {
    createIdentity,
    getPublicBundle,
    initiateSession,
    acceptSession,
    encryptMessage,
    decryptMessage
} from "./dist/crypto.js"

// Both users generate identity on first launch, store in IndexedDB
const aliceIdentity = await createIdentity()
const bobIdentity   = await createIdentity()

// Bob publishes public keys to server
const bobPublic = await getPublicBundle(bobIdentity)

// Alice fetches Bob's bundle from server and initiates session
const recipientBundle = {
    identityKey:   bobPublic.identityKey,
    signedPreKey:  bobPublic.signedPreKey,
    oneTimePreKey: bobPublic.oneTimePreKeys[0]
}
const { state: aliceState, senderInfo } = await initiateSession(aliceIdentity, recipientBundle)

// Alice sends senderInfo to Bob via Telegram
// Bob accepts the session
const bobState = await acceptSession(
    bobIdentity,
    senderInfo.oneTimePreKeyId,
    senderInfo.identityKey,
    senderInfo.ephemeralKey
)

// Alice encrypts
const { message, state: aliceState2 } = await encryptMessage(aliceState, "hello bob")

// Bob decrypts
const { plaintext } = await decryptMessage(bobState, message)
console.log(plaintext) // "hello bob"
```

> **Important:** `RatchetState` is immutable. Always use the `state` returned from each call — never reuse an old state.

## CI

GitHub Actions runs on every push to `main`:

1. Install Node.js 24
2. `npm install` + `npm run build`
3. Install Playwright Chromium
4. Run tests
5. Upload coverage report as artifact

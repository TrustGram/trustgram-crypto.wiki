# Development Guide

---

## File Structure

```
src/
  types.ts       — all TypeScript interfaces, no runtime code
  primitives.ts  — Web Crypto API wrappers (ECDH, HKDF, AES-GCM, SHA-256)
  x3dh.ts        — X3DH protocol (session establishment)
  ratchet.ts     — Double Ratchet (per-message encryption)
  index.ts       — public API, only file trustgram-ui imports
```

### Dependency rule

```
  index.ts
  ├── x3dh.ts ──────────┐
  │                     ▼
  └── ratchet.ts ──▶ primitives.ts ──▶ Web Crypto API
  
  types.ts ──▶ imported by all, exports nothing runtime
  
  No circular imports. primitives.ts has no knowledge of X3DH or Ratchet.
```

---

## Adding a New Primitive

1. Add the function to `src/primitives.ts`
2. Keep it pure: input → output, no side effects, no state
3. Export from `primitives.ts` only
4. Add to `src/index.ts` only if it belongs to the public API

---

## Adding a Test

Tests live in `tests/crypto.test.ts`. All test logic runs inside `page.evaluate()` — the callback executes in the Chromium browser context where `window.TrustGramCrypto` is available.

```typescript
test("my new test", async ({ page }) => {
    const result = await page.evaluate(async () => {
        // window.TrustGramCrypto is available here (loaded via test.html)
        const identity = await TrustGramCrypto.createIdentity()
        return !!identity  // must return JSON-serializable value
    })
    expect(result).toBe(true)
})
```

> **Important:** Return only JSON-serializable values from `page.evaluate` — `CryptoKey` objects cannot cross the Node.js ↔ browser boundary.

After adding a test, rebuild and run:

```bash
npm run build
npx playwright test
```

---

## Coverage Pipeline

```
  Chromium browser                   Node.js (Playwright)
  ┌────────────────────┐             ┌──────────────────────────┐
  │                    │             │                          │
  │  V8 coverage       │             │  beforeEach:             │
  │  (tracks which     │◀── start ───│  page.coverage           │
  │   bytes executed)  │             │    .startJSCoverage()    │
  │                    │             │                          │
  │  [test runs]       │             │  afterEach:              │
  │                    │──── stop ──▶│  page.coverage           │
  │                    │             │    .stopJSCoverage()     │
  └────────────────────┘             │       │                  │
                                     │  MCR.addCoverageReport() │
                                     └───────┼──────────────────┘
                                             │
                                             ▼
                                     coverage/index.html
                                     (source-mapped back to src/)
```

View HTML report:

```bash
npx monocart show-report coverage/index.html
```

---

## Changing the Wire Format

If you change `EncryptedMessage` or the protocol in a breaking way:

```
  current:  "TrustGram_X3DH_v1"
            "TrustGram_Ratchet_v1"
            "TrustGram_MessageKey_v1"
            "TrustGram_ChainKey_v1"

  bump to:  "TrustGram_X3DH_v2"
            "TrustGram_Ratchet_v2"
            ...

  Result:
  old client ──▶ produces v1 keys
  new client ──▶ produces v2 keys
  v1 session ≠ v2 session  →  explicit failure, not silent corruption
```

---

## Build Pipeline

```
  src/*.ts
     │
     │  esbuild
     │  --bundle
     │  --format=esm
     │  --sourcemap
     ▼
  dist/crypto.js       ← single file, ~11kb
  dist/crypto.js.map   ← source map for coverage + debugging
```

Single-file output is required:
- Chromium blocks ES module `import` over `file://` protocol
- Coverage `entryFilter` targets exactly one URL (`dist/crypto.js`)
- Simpler to deploy and verify via SRI

---

## CI

```
  .github/workflows/test.yml

  trigger: push or PR to main
       │
       ▼
  ubuntu-latest
  ├── actions/checkout
  ├── actions/setup-node  (Node 24)
  ├── npm install
  ├── npm run build  ────────────────────▶ dist/crypto.js
  ├── npx playwright install chromium
  ├── npx playwright test  ──────────────▶ 18 tests, coverage report
  └── upload-artifact
          path: coverage/
          if:   always  (even on test failure)
```

---

## Planned Features

| Feature | Description |
|---|---|
| IndexedDB persistence | Store `IdentityKeyBundle` across page reloads |
| OPK replenishment | Detect low OPK count, upload fresh batch to server |
| SPK rotation | Rotate signed pre-key periodically, sign with IK |
| Group messaging | Sender Keys protocol for multi-party chats |

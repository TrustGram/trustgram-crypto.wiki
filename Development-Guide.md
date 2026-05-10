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

**Dependency rule:** `index.ts` → `x3dh.ts` + `ratchet.ts` → `primitives.ts` → Web Crypto API. No circular imports. `types.ts` is imported everywhere, exports nothing runtime.

---

## Adding a New Primitive

1. Add the function to `src/primitives.ts`
2. Keep it pure: input → output, no side effects, no state
3. Export from `primitives.ts` only
4. Add to `src/index.ts` only if it belongs to the public API

---

## Adding a Test

Tests live in `tests/crypto.test.ts`. All test logic runs inside `page.evaluate()` — the callback executes in the browser context where `window.TrustGramCrypto` is available.

```typescript
test("my new test", async ({ page }) => {
    const result = await page.evaluate(async () => {
        // window.TrustGramCrypto is available here
        const identity = await TrustGramCrypto.createIdentity()
        return !!identity
    })
    expect(result).toBe(true)
})
```

**Important:** Return only JSON-serializable values from `page.evaluate` — `CryptoKey` objects cannot be transferred back to Node.js.

After adding a test, rebuild and run:

```bash
npm run build
npx playwright test
```

---

## Coverage

Coverage is collected via V8 in a real Chromium browser and reported by monocart-reporter.

Each test automatically starts/stops coverage via `beforeEach` / `afterEach` hooks:

```typescript
test.beforeEach(async ({ page }) => {
    await page.coverage.startJSCoverage()
    await page.goto("http://localhost:3000/tests/test.html")
    await page.waitForFunction(() => (window as any).__cryptoReady === true)
})

test.afterEach(async ({ page }, testInfo) => {
    const coverage = await page.coverage.stopJSCoverage()
    await MCR.addCoverageReport(coverage, testInfo)
})
```

The `entryFilter` in `playwright.config.ts` limits coverage to `dist/crypto.js`. The source map maps it back to `src/`.

View the HTML report after a test run:

```bash
npx monocart show-report coverage/index.html
```

---

## Changing the Wire Format

If you change `EncryptedMessage` or the protocol in a way that breaks compatibility with existing sessions:

1. Bump the version string in all HKDF `info` labels:
   - `"TrustGram_X3DH_v1"` → `"TrustGram_X3DH_v2"`
   - `"TrustGram_Ratchet_v1"` → `"TrustGram_Ratchet_v2"`
   - `"TrustGram_MessageKey_v1"` → `"TrustGram_MessageKey_v2"`
   - `"TrustGram_ChainKey_v1"` → `"TrustGram_ChainKey_v2"`

2. Old and new clients will be cryptographically incompatible — sessions fail explicitly rather than silently producing wrong output.

---

## Build Pipeline

```
src/*.ts  ──esbuild──▶  dist/crypto.js  (ESM, bundled, sourcemapped)
```

Single-file output is required because:
- Chromium blocks ES module `import` over `file://` protocol
- Playwright tests use an HTTP dev server (`npx serve`) — a single file is easier to serve and filter in coverage

---

## CI

GitHub Actions runs on every push to `main` (`.github/workflows/test.yml`):

```
1. actions/checkout
2. actions/setup-node  (Node 24)
3. npm install
4. npm run build
5. npx playwright install chromium --with-deps
6. npx playwright test
7. Upload coverage/ as artifact (always, even on failure)
```

Coverage report is available as a downloadable artifact in the Actions run.

---

## Planned Features

- **IndexedDB persistence** — store `IdentityKeyBundle` across sessions
- **OPK replenishment** — detect low OPK count and upload new ones
- **SPK rotation** — rotate signed pre-key periodically, sign with IK
- **Group messaging** — Sender Keys protocol for group chats

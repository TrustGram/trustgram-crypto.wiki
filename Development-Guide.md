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

```mermaid
graph TD
    INDEX["index.ts\nPublic API"]
    X3DH["x3dh.ts"]
    RATCHET["ratchet.ts"]
    PRIM["primitives.ts"]
    TYPES["types.ts\n(no runtime exports)"]
    WC["Web Crypto API"]

    INDEX --> X3DH
    INDEX --> RATCHET
    X3DH --> PRIM
    RATCHET --> PRIM
    PRIM --> WC
    TYPES -.->|imported everywhere| INDEX
    TYPES -.-> X3DH
    TYPES -.-> RATCHET
    TYPES -.-> PRIM

    style WC fill:#1a3a5c,color:#fff
    style TYPES fill:#3a3a1a,color:#fff
```

No circular imports. `primitives.ts` has no knowledge of X3DH or Ratchet.

---

## Adding a New Primitive

1. Add the function to `src/primitives.ts`
2. Keep it pure: input → output, no side effects, no state
3. Export from `primitives.ts` only
4. Add to `src/index.ts` only if it belongs to the public API

---

## Adding a Test

Tests live in `tests/crypto.test.ts`. All test logic runs inside `page.evaluate()` — executes in Chromium where `window.TrustGramCrypto` is available.

```typescript
test("my new test", async ({ page }) => {
    const result = await page.evaluate(async () => {
        const identity = await TrustGramCrypto.createIdentity()
        return !!identity  // must be JSON-serializable
    })
    expect(result).toBe(true)
})
```

> `CryptoKey` objects cannot cross the Node.js ↔ browser boundary — return only plain values.

After adding a test:

```bash
npm run build
npx playwright test
```

---

## Coverage Pipeline

```mermaid
graph LR
    subgraph Browser["Chromium"]
        V8["V8 coverage\ntracks executed bytes"]
    end

    subgraph Node["Node.js"]
        START["beforeEach:\nstartJSCoverage()"]
        STOP["afterEach:\nstopJSCoverage()"]
        MCR["MCR.addCoverageReport()"]
        REPORT["coverage/index.html\nsource-mapped to src/"]
    end

    START -->|"collect during test"| V8
    V8 -->|"raw V8 data"| STOP
    STOP --> MCR
    MCR --> REPORT

    style REPORT fill:#2d4a2d,color:#fff
```

The `entryFilter` in `playwright.config.ts` limits coverage to `dist/crypto.js`. Source maps map it back to `src/`.

View HTML report:

```bash
npx monocart show-report coverage/index.html
```

---

## Changing the Wire Format

If you change `EncryptedMessage` or the protocol in a breaking way, bump all HKDF `info` labels:

```mermaid
graph LR
    OLD["v1 labels\nTrustGram_X3DH_v1\nTrustGram_Ratchet_v1\nTrustGram_MessageKey_v1\nTrustGram_ChainKey_v1"]
    NEW["v2 labels\nTrustGram_X3DH_v2\nTrustGram_Ratchet_v2\nTrustGram_MessageKey_v2\nTrustGram_ChainKey_v2"]
    RESULT["v1 client ≠ v2 client\nexplicit failure\nnot silent corruption"]

    OLD -->|"bump version"| NEW
    NEW --> RESULT

    style RESULT fill:#3a3a1a,color:#fff
```

---

## Build Pipeline

```mermaid
graph LR
    SRC["src/*.ts"]
    ESBUILD["esbuild\n--bundle --format=esm\n--sourcemap"]
    DIST["dist/crypto.js\n~17kb single file"]
    MAP["dist/crypto.js.map"]

    SRC --> ESBUILD --> DIST
    ESBUILD --> MAP
```

Single-file output is required:
- Chromium blocks ES module `import` over `file://` protocol
- Coverage `entryFilter` targets exactly one URL
- Simpler SRI verification

---

## Planned Features

```mermaid
graph TD
    NOW["Current MVP"]
    IDB["IndexedDB persistence\nstore IdentityKeyBundle\nacross page reloads"]
    OPK["OPK replenishment\ndetect low count\nupload fresh batch"]
    SPK["SPK rotation\nrotate periodically\nsign with IK"]
    GROUP["Group messaging\nSender Keys protocol\nmulti-party chats"]

    NOW --> IDB
    NOW --> OPK
    IDB --> SPK
    OPK --> SPK
    SPK --> GROUP

    style NOW fill:#1a3a5c,color:#fff
    style GROUP fill:#2d4a2d,color:#fff
```

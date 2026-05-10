# trustgram-crypto

Cryptographic engine for [TrustGram](https://github.com/TrustGram) — a zero-trust encrypted messenger built on top of Telegram.

All encryption happens **exclusively in the user's browser** using the Web Crypto API. The bot server and Telegram never see plaintext.

---

## How It Fits in TrustGram

```
┌─────────────────────────────────────────────────────────────┐
│                        User Device                          │
│                                                             │
│   ┌──────────────┐   imports   ┌──────────────────────┐    │
│   │ trustgram-ui │ ──────────▶ │ trustgram-crypto.js  │    │
│   │  (MiniApp)   │             │  (this repo, built)  │    │
│   └──────┬───────┘             └──────────┬───────────┘    │
│          │                                │                 │
│          │                        Web Crypto API            │
└──────────┼────────────────────────────────┼─────────────────┘
           │ ciphertext only                │ keys never leave
           ▼
   ┌───────────────┐       ┌───────────────┐
   │ trustgram-bot │ ────▶ │   Telegram    │
   │  (blind relay)│       │  (transport)  │
   └───────────────┘       └───────────────┘
```

---

## Quick Links

| Page | Description |
|---|---|
| [Getting Started](Getting-Started) | Install, build, run tests |
| [API Reference](API-Reference) | All public functions with examples |
| [Cryptography](Cryptography) | X3DH + Double Ratchet in detail |
| [Security Model](Security-Model) | Threat model, guarantees, limitations |
| [Development Guide](Development-Guide) | File structure, adding tests, extending the library |

---

## Module Dependency Graph

```
         trustgram-ui
               │
               │ imports
               ▼
          index.ts  ◀── Public API (only entry point)
          /       \
    x3dh.ts    ratchet.ts
          \       /
        primitives.ts
               │
        Web Crypto API
        (browser built-in)

    types.ts ──▶ imported by all modules
```

---

## Repository Map

```
src/
  types.ts       — TypeScript interfaces
  primitives.ts  — Web Crypto API wrappers (ECDH, HKDF, AES-GCM, SHA-256)
  x3dh.ts        — X3DH session establishment
  ratchet.ts     — Double Ratchet per-message encryption
  index.ts       — Public API (only file trustgram-ui imports)

tests/
  crypto.test.ts — 18 Playwright tests, 100% coverage
  test.html      — browser test harness

docs/
  TECHNICAL.md   — full technical reference

dist/            — built output (gitignored)
  crypto.js      — bundled ESM module
  crypto.js.map  — source map
```

---

## Technology Stack

| Component | Technology | Version |
|---|---|---|
| Language | TypeScript | 5.x |
| Crypto | Web Crypto API | Browser built-in |
| Bundler | esbuild | 0.21+ |
| Tests | Playwright | 1.59+ |
| Coverage | monocart-reporter | 2.x |
| CI | GitHub Actions | — |
| Hosting | Cloudflare Pages | — |

---

## Key Design Principles

- **Zero dependencies** — only Web Crypto API, no third-party crypto libraries
- **Keys never leave the device** — `extractable: false` on all private keys
- **Immutable state** — every encrypt/decrypt call returns a new state object
- **100% test coverage** — statements, branches, functions, lines
- **Auditability** — single bundled file, verifiable via SRI hash

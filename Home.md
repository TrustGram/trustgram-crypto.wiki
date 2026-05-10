# trustgram-crypto

Cryptographic engine for [TrustGram](https://github.com/TrustGram) — a zero-trust encrypted messenger built on top of Telegram.

All encryption happens **exclusively in the user's browser** using the Web Crypto API. The bot server and Telegram never see plaintext.

---

## How It Fits in TrustGram

```mermaid
graph TB
    subgraph Device["User Device (Browser)"]
        UI["trustgram-ui\nTelegram MiniApp"]
        CRYPTO["trustgram-crypto.js\nthis repo"]
        WEBCRYPTO["Web Crypto API\nbrowser built-in"]
        UI -->|imports| CRYPTO
        CRYPTO -->|uses| WEBCRYPTO
    end

    subgraph Server["trustgram-bot (Render)"]
        BOT["FastAPI + aiogram\nblind relay"]
    end

    subgraph Transport["Telegram"]
        TG["Telegram servers\nuntrusted transport"]
    end

    Device -->|ciphertext only| Server
    Server -->|ciphertext only| Transport

    style Device fill:#1a3a5c,color:#fff
    style Server fill:#2d4a2d,color:#fff
    style Transport fill:#4a2d2d,color:#fff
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

```mermaid
graph TD
    UI["trustgram-ui"]
    INDEX["index.ts\nPublic API"]
    X3DH["x3dh.ts\nSession establishment"]
    RATCHET["ratchet.ts\nPer-message encryption"]
    PRIM["primitives.ts\nWeb Crypto wrappers"]
    TYPES["types.ts\nTypeScript interfaces"]
    WEBCRYPTO["Web Crypto API"]

    UI -->|only entry point| INDEX
    INDEX --> X3DH
    INDEX --> RATCHET
    X3DH --> PRIM
    RATCHET --> PRIM
    PRIM --> WEBCRYPTO
    TYPES -.->|imported by all| INDEX
    TYPES -.-> X3DH
    TYPES -.-> RATCHET
    TYPES -.-> PRIM

    style WEBCRYPTO fill:#1a3a5c,color:#fff
    style TYPES fill:#3a3a1a,color:#fff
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

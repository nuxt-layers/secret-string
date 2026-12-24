# @nuxt-layers/secret-string

> **AI-driven development.** This repository is part of Nuxt Layers, an experimental initiative that develops software with AI under human direction. The project owner decides requirements, governance, acceptance and releases. All contributions meet the same standards; see [CONTRIBUTING.md](CONTRIBUTING.md).

Generate random passwords, passphrases, tokens, identifiers and cryptographic key material locally, without sending or keeping what is generated.

**This repository holds the target contract and declarations only, without implementation or release.**

## Is it for you?

| It is designed to | It leaves to you |
|---|---|
| Generate passwords, passphrases, PINs and recovery codes | Credential rules, verification, storage and expiry |
| Generate API-style tokens, framework secrets, environment bundles, identifiers and TOTP setup material | Issuing, activating, registering and revoking them |
| Generate symmetric keys, classical and post-quantum key pairs, SSH, WireGuard and OpenPGP keys for you to take away | Key custody, rotation and recovery |
| Format results for deliberate copying or download | Who may use it, and what happens next |
| Offer optional, accessible browser screens | Routes, branding and policy |

It needs no server, database or paid service.

## Intended use

Not yet installable. The contract defines this interface:

```ts
import { createSecretString } from '@nuxt-layers/secret-string'

const secrets = createSecretString()
const result = secrets.generate({ profile: 'password' })
```

Requirements: a current Node.js, or a browser in a secure context. Error Normalisation is required; UUID Generator is needed for UUID profiles; the optional screens need Nuxt or Vue with Theme Manager and UI. [CONTRACT.md](CONTRACT.md) gives the exact supported versions and dependencies.

## Documentation

| Document | Holds |
|---|---|
| [CONTRACT.md](CONTRACT.md) | The complete public contract and how to verify conformance |
| [CHANGELOG.md](CHANGELOG.md) | Major changes |
| [CONTRIBUTING.md](CONTRIBUTING.md) | How to contribute |
| [SECURITY.md](SECURITY.md) | How to report a vulnerability |
| [AGENTS.md](AGENTS.md) | Instructions for machine-assisted work |
| [RESOURCES.md](RESOURCES.md) | External references |

MIT licensed: see [LICENSE](LICENSE).

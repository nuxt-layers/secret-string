# Machine-assisted development instructions

Retrieve and apply the current accepted architecture instructions, development protocol and applicable accepted decisions and standards (entries *Architecture instructions*, *Development protocol* and the decision rows in [RESOURCES.md](RESOURCES.md)). Use the approved conceptual design and this repository's [CONTRACT.md](CONTRACT.md) to establish ownership, scope and interfaces. Consume other artefacts only through their published public contracts.

Work within the authorised scope; preserve unrelated work and report evidence, limitations and material decisions in the owning pull request. Do not execute tests or builds, merge protected branches, or change accepted architecture without explicit authorisation. Do not invent missing contracts or claim unverified functionality. Keep repository-specific instructions limited to genuine local requirements.

## Repository-specific requirements

### Purpose and boundaries

`@nuxt-layers/secret-string` is a stateless, framework-independent technical library that generates random passwords, passphrases, tokens, identifiers and exportable key material locally, with optional browser-only screens. It owns generation recipes, validation, unbiased selection, encoding of what it generates, entropy assessment of its own recipes and safe results. Credentials, custody, identity, policy, storage and use of results belong to the consumer or another owner.

- **Canonical records.** Build from the approved conceptual design (entry *Secret String design*) and [CONTRACT.md](CONTRACT.md). Rebuild anything that differs from them.
- **Contract first.** [CONTRACT.md](CONTRACT.md) is authoritative. Its opening status table alone records what the package lacks or does differently. A change to public behaviour, or to what is implemented, updates it, [capability.json](capability.json) and [CHANGELOG.md](CHANGELOG.md) in the same pull request.
- **Never add** network access, persistence, browser storage, logging, telemetry, events, clipboard or file writes in the core, HTTP endpoints, permissions, configuration services or a way to inject a random source.
- **Never** use a non-cryptographic or seeded random source, custom cryptographic primitive, unreviewed hybrid construction, silent downgrade or substitute profile.
- **Never expose** generated material, caller labels or raw provider errors in failures, logs, fixtures or documentation.
- **Consumed contracts.** Use UUID Generator and Error Normalisation only through their published public exports; do not copy or reimplement them. Screens use only Theme Manager's semantic vocabulary and UI's public components.
- **No infrastructure:** [infrastructure-requirements.json](infrastructure-requirements.json) stays empty. There is no storage register while nothing is stored.

### Development conventions

- Source directories follow the engineering standard: `shared/` for the browser-safe core, `server/` only for Node-only code, `app/` for presentation; no `src/` tree. `help/` and `i18n/` hold user resources; `docs/` holds maintainer documentation.
- The root export must not import Vue, Nuxt, Nitro, theme or UI code.
- Toolchain values come from the Development Tools catalogue ([toolchain.json](toolchain.json)); never edit them independently. When `package.json` is first created, run the authorised `toolchain sync` to replace the hand-recorded file.
- Cryptographic and word-list dependencies need reviewed licence, provenance, maintenance and interoperability before adoption, and an SBOM.
- Before implementing, maintain under `docs/` the test specification the engineering standard requires and the threat model for this security-critical package; write contract tests first, starting from the conformance vectors in `CONTRACT.md`.

### Verification

No scripts exist yet. When they do, prepare but do not run without authorisation: type checking, unit, contract and interoperability tests, the independent Node.js and browser consumers, and the presentation checks in `CONTRACT.md` *Acceptance*.

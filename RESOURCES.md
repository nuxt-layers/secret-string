# Resources

> **Summary:** every external document this repository relies on, one row each. Other documents name a row here instead of linking out. Software dependencies are not listed.

**Normative** entries bind the implementation; **Informative** entries explain or guide.

## Governing architecture

Normative. Links follow the latest accepted revision on each default branch.

| Entry | Governs | Reference |
|---|---|---|
| Architecture instructions | Machine-assisted development entry point | [AGENTS.md](https://github.com/nuxt-layers/architecture/blob/master/AGENTS.md) |
| Development protocol | Development method and acceptance gates | [CONTRIBUTING.md](https://github.com/nuxt-layers/architecture/blob/master/CONTRIBUTING.md) |
| Secret String design | Approved responsibilities and behaviour behind `CONTRACT.md` | [Design](https://github.com/nuxt-layers/architecture/blob/master/docs/libraries/secret-string/stateless-library-record.md) |
| Secret String descriptor | Interface identifiers and dependencies | [artefact.json](https://github.com/nuxt-layers/architecture/blob/master/docs/libraries/secret-string/artefact.json) |
| Declaration schemas | Capability, infrastructure and toolchain shapes | [README.md](https://github.com/nuxt-layers/architecture/blob/master/schemas/README.md) |
| Engineering standard | Source directories and test specification | [engineering-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/engineering-standard.md) |
| TypeScript package standard | Exports, runtimes and dependencies | [typescript-package-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/typescript-package-standard.md) |
| Capability standard | Root documents and resource directories | [capability-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/capability-standard.md) |
| Security standard | Secrets, cryptography and supply chain | [security-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/security-standard.md) |
| Privacy standard | No retention or disclosure of generated material | [privacy-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/privacy-standard.md) |
| Presentation standard | Screens, accessibility and localisation | [presentation-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/presentation-standard.md) |
| Composition standard | Public contributions and acceptance | [composition-standard.md](https://github.com/nuxt-layers/architecture/blob/master/docs/standards/composition-standard.md) |
| ADR-0009 | Headless core and optional screens | [ADR-0009](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0009-headless-capability-layers.md) |
| ADR-0010 | Documentation rules | [ADR-0010](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0010-documentation-style.md) |
| ADR-0011 | Help and message resources | [ADR-0011](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0011-content-rich-text-help-and-internationalisation.md) |
| ADR-0012 | Composition, contract and dependencies | [ADR-0012](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0012-trivial-composition.md) |
| ADR-0013 | Toolchain | [ADR-0013](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0013-development-toolchain-baseline.md) |
| ADR-0020 | Cryptographic agility | [ADR-0020](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0020-cryptographic-agility-and-long-term-security.md) |

## Consumed public contracts

Normative for the passages this repository consumes.

| Entry | Reference |
|---|---|
| Error Normalisation contract | [CONTRACT.md](https://github.com/nuxt-layers/error-normalisation/blob/master/CONTRACT.md) |
| UUID Generator contract | [CONTRACT.md](https://github.com/nuxt-layers/uuid-generator/blob/master/CONTRACT.md) |
| Theme Manager contract | [CONTRACT.md](https://github.com/nuxt-layers/theme-manager/blob/master/CONTRACT.md) |
| UI contract | [CONTRACT.md](https://github.com/nuxt-layers/ui/blob/master/CONTRACT.md) |

## Shared repository resources

| Entry | Provides | Reference |
|---|---|---|
| Shared repository resources | Common instructions, Git, editor and Node configuration and the toolchain catalogue | [docs](https://github.com/nuxt-layers-test/development-tools/tree/master/docs) |

## Technical specifications

**Unverified** means relied on but not yet reviewed for this file; verify the edition and errata before implementing against it.

| Entry | Kind; review | Relied on for | Reference |
|---|---|---|---|
| RFC 2119 | Normative, unverified | Requirement words | [RFC 2119](https://www.rfc-editor.org/info/rfc2119/) |
| Web Cryptography API | Normative, unverified | Browser randomness and key operations | [W3C](https://www.w3.org/TR/WebCryptoAPI/) |
| RFC 4648 | Normative, unverified | Hex, Base32 and Base64 | [RFC 4648](https://www.rfc-editor.org/info/rfc4648/) |
| RFC 3986 | Normative, unverified | Percent encoding | [RFC 3986](https://www.rfc-editor.org/info/rfc3986/) |
| RFC 9562 | Normative, unverified | UUID profiles | [RFC 9562](https://www.rfc-editor.org/info/rfc9562/) |
| RFC 6238 | Normative, unverified | TOTP parameters | [RFC 6238](https://www.rfc-editor.org/info/rfc6238/) |
| OTP Key URI format | Informative, unverified | `otpauth` setup URI | [Key URI Format](https://github.com/google/google-authenticator/wiki/Key-Uri-Format) |
| NIST SP 800-63B-4 | Informative, unverified | Password guidance | [SP 800-63B-4](https://csrc.nist.gov/pubs/sp/800/63/b/4/final) |
| EFF long word list | Normative, unverified | Diceware words and licence | [EFF Dice-Generated Passphrases](https://www.eff.org/dice) |
| Crockford Base32 | Normative, unverified | Backup codes and ULID alphabet | [Base32](https://www.crockford.com/base32.html) |
| ULID specification | Normative, unverified | ULID layout | [ULID](https://github.com/ulid/spec) |
| FIPS 203 | Normative, unverified | ML-KEM | [FIPS 203](https://csrc.nist.gov/pubs/fips/203/final) |
| FIPS 204 | Normative, unverified | ML-DSA | [FIPS 204](https://csrc.nist.gov/pubs/fips/204/final) |
| FIPS 205 | Normative, unverified | SLH-DSA | [FIPS 205](https://csrc.nist.gov/pubs/fips/205/final) |
| X-Wing draft | Informative until a revision is approved | Hybrid KEM | [draft-connolly-cfrg-xwing-kem](https://datatracker.ietf.org/doc/draft-connolly-cfrg-xwing-kem/) |
| RFC 8017 | Normative, unverified | RSA | [RFC 8017](https://www.rfc-editor.org/info/rfc8017/) |
| RFC 8032 | Normative, unverified | Ed25519 | [RFC 8032](https://www.rfc-editor.org/info/rfc8032/) |
| RFC 7748 | Normative, unverified | X25519 | [RFC 7748](https://www.rfc-editor.org/info/rfc7748/) |
| RFC 8292 | Normative, unverified | VAPID | [RFC 8292](https://www.rfc-editor.org/info/rfc8292/) |
| RFC 5280 | Normative, unverified | SubjectPublicKeyInfo | [RFC 5280](https://www.rfc-editor.org/info/rfc5280/) |
| RFC 5958 | Normative, unverified | PKCS#8 private keys | [RFC 5958](https://www.rfc-editor.org/info/rfc5958/) |
| RFC 7468 | Normative, unverified | PEM text | [RFC 7468](https://www.rfc-editor.org/info/rfc7468/) |
| RFC 7517 | Normative, unverified | JWK | [RFC 7517](https://www.rfc-editor.org/info/rfc7517/) |
| RFC 8037 | Normative, unverified | Edwards and Montgomery keys in JWK | [RFC 8037](https://www.rfc-editor.org/info/rfc8037/) |
| RFC 4253 | Normative, unverified | SSH public keys | [RFC 4253](https://www.rfc-editor.org/info/rfc4253/) |
| RFC 8709 | Normative, unverified | Ed25519 in SSH | [RFC 8709](https://www.rfc-editor.org/info/rfc8709/) |
| OpenSSH key format | Normative, unverified | Private key file | [PROTOCOL.key](https://github.com/openssh/openssh-portable/blob/master/PROTOCOL.key) |
| WireGuard protocol | Normative, unverified | Key and pre-shared key forms | [WireGuard](https://www.wireguard.com/protocol/) |
| RFC 9580 | Normative, unverified | OpenPGP | [RFC 9580](https://www.rfc-editor.org/info/rfc9580/) |
| RFC 4180 | Informative, unverified | CSV | [RFC 4180](https://www.rfc-editor.org/info/rfc4180/) |
| WCAG 2.2 | Normative, unverified | Accessibility of screens | [WCAG 2.2](https://www.w3.org/TR/2024/REC-WCAG22-20241212/) |

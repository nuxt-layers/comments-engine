# Resources

## Normative project resources

| Resource | Authority |
|---|---|
| [Architecture instructions](https://github.com/nuxt-layers/architecture/blob/master/AGENTS.md) | Governing instructions |
| [Development protocol](https://github.com/nuxt-layers/architecture/blob/master/CONTRIBUTING.md) | Acceptance gates and process |
| [Comments Engine design](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/comments-engine/capability-record.md) | Approved conceptual authority |
| [Artefact descriptor](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/comments-engine/artefact.json) | Conceptual capability relationships |
| [ADR-0002](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0002-composition-supplied-persistence-and-capability-owned-schemas.md) | Persistence ownership |
| [ADR-0011](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0011-content-rich-text-help-and-internationalisation.md) | Safe content, help, messages |
| [ADR-0012](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0012-trivial-composition.md) | Composition and contract |
| [ADR-0013](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0013-development-toolchain-baseline.md) | Toolchain |
| [ADR-0019](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0019-framework-independent-software-architecture.md) | Core independence |
| [ADR-0021](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0021-outcome-directed-machine-assisted-development.md) | Machine-assisted development |
| [ADR-0022](https://github.com/nuxt-layers/architecture/blob/master/docs/decisions/ADR-0022-cohesive-domain-architecture-and-shared-information.md) | Shared source boundaries |
| [Standards](https://github.com/nuxt-layers/architecture/tree/master/docs/standards) | Engineering, capability, composition, IAM, privacy, security, presentation |
| [Declaration schemas](https://github.com/nuxt-layers/architecture/tree/master/schemas) | JSON schemas |
| [Infrastructure contract](https://github.com/nuxt-layers/infrastructure/blob/master/CONTRACT.md) | PostgreSQL and UTC provider, environment acceptance |
| [Shared repository resources](https://github.com/nuxt-layers-test/development-tools/blob/master/docs/README.md) | Provisioning and drift control; CONTRIBUTING, AGENTS shared base, ignore, Node pin, npmrc, editorconfig, gitattributes |
| [Toolchain catalogue](https://github.com/nuxt-layers-test/development-tools/blob/master/toolchain-catalogue.json) | Version baseline; apply toolchain sync after manifest exists |

The dependency register in CONTRACT.md identifies provider-owned public contracts and exact target bindings. Reconciled facet design authorities: [Content Security](https://github.com/nuxt-layers/architecture/blob/master/docs/services/content-security/services-record.md), [Moderation](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/moderation/capability-record.md), [Verification](https://github.com/nuxt-layers/architecture/blob/master/docs/capabilities/verification/capability-record.md), [Federation](https://github.com/nuxt-layers/architecture/blob/master/docs/services/federation/services-record.md). Shared configuration is provisioned from accepted Development Tools source, retaining justified local exclusions; see provisioning guidance for reproducible updates.

## Informative technical references

- [Nuxt](https://nuxt.com/docs/4.x), [TypeScript](https://www.typescriptlang.org/docs/), [PostgreSQL 18](https://www.postgresql.org/docs/18/), [JSON Schema](https://json-schema.org/draft/2020-12), [RFC 9562](https://www.rfc-editor.org/rfc/rfc9562), [WCAG 2.2](https://www.w3.org/TR/WCAG22/).
- [Architecture resource register](https://github.com/nuxt-layers/architecture/blob/master/RESOURCES.md) provides applicable UK privacy, Ofcom age assurance and online safety references; qualified Legal Compliance and Privacy determinations remain mandatory where applicable.

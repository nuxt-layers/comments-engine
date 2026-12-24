# Comments Engine public contract

| Item | State |
|---|---|
| Contract | CommentsEngine, compatibility 1, `1.0.0-target` |
| Package | `@nuxt-layers/comments-engine`, proposed development package version `0.0.0` |
| Classification | Platform capability; framework-independent core with Nuxt presentation |
| Implementation, release and verification | None: master contains only documentation, licence and ignore file |
| Authority | Approved Comments Engine conceptual record in architecture, see RESOURCES.md |

The approved conceptual design and this contract are canonical for rebuilding. All section references to design §1–7 below retain the original design numbering: §1 purpose; §2 lifecycle; §3 operations; §4 permissions; §5 settings/dependencies; §6 screens; §7 acceptance. The source requirements reproduced here remain binding, without requiring the consumer to read the design.

The Platform capability owns discussions, comments, revisions, comment-specific visibility and enforcement, positive appreciation, local discussion settings, lifecycle receipts, source queries and durable source events. A discussion is attached to an explicitly registered resource class, never to an arbitrary URL. Readers navigate conversations, authenticated contributors publish and manage contributions, source administrators control discussion availability, moderators protect participants, and operators maintain service health without reading private conversations.

The headless core is independently consumable; native presentation is optional. CE-01–07 remain binding: opt-in target classes; authenticated writing with qualified age assurance; safe text only; local-only by default with explicitly authorised public federation; limited historical retention; private qualitative appreciation without numerical tallies; meaningful author deletion.

| Responsibility outside the artefact | Owner |
|---|---|
| Resource existence, publication, audience, owning group and source lifecycle | Registered target owner, including Publisher |
| Accounts, sessions, standing, membership, permissions, display identity and assurance | IAM suite; Verification for qualified claims |
| Technical safety assessment; case investigation, appeals and cross-domain decisions | Content Security; Moderation respectively |
| Legal applicability, preservation, privacy rights and consent | Legal Compliance; Privacy |
| Evidence custody, diagnostics, telemetry and aggregate reports | Audit; Logging; Observability; Reporting |
| Shared discovery, translations, notice delivery, scheduling, message transport and remote peers | Search; Localisation; Notifications; Scheduler; Message Queue; Federation |
| Rich-text syntax, shared controls and theme | Rich Text; UI; Theme Manager |

Attachments, anonymous guest posting, forum topics, direct messages, reviews, formal voting, dislikes, generic reactions, reputation, leaderboards and engagement-driven ranking are excluded. Future attachment or guest modes require separate approved design. No source resource is modified by a comment operation. Host composition registers source bindings and places the supplied presentation; it does not implement discussion rules, persistence or enforcement.

## Install


Target package `@nuxt-layers/comments-engine`, ESM, Nuxt 4 layer with independently consumable TypeScript server core and optional native presentation. Once accepted, install the compatible reviewed development revision using `github:nuxt-layers/comments-engine#master` (locked to the accepted commit). The current repository has no installable package. The future entry points are:

| Entry | Exports |
|---|---|
| `.` | `composeCommentsEngine`, `createCommentsEngine`, server/core types |
| `./contracts` | All serialisable types in this contract, `commentsEngineSchemas`, `commentsEngineOperations`, `commentsEnginePermissions`, `commentsEngineEventTypes`, `commentsEngineErrorCatalogue`, `commentsEngineSettings` |
| `./client` | `createCommentsEngineClient` |
| `./testing` | `createCommentsEngineTestDouble` (explicit test configuration only) |
| Nuxt generated `#components` | `DiscussionThread` |

`createCommentsEngine(options)` is the framework-independent composition entry; `composeCommentsEngine(options)` invokes that core once and registers the Nuxt routes, controls, resource contributions and lifecycle. Neither uses global caller state. Either is a single operation; do not call both. The host supplies vetted dependencies, scope, source registrations and its selected configuration once. For example, a future Nuxt host extends the package and calls the one composition function in its server start-up hook:

```ts
// nuxt.config.ts
export default defineNuxtConfig({ extends: ['@nuxt-layers/comments-engine'] })
// server/plugins/comments.ts (hostResources and sourceBindings are host-owned
// trusted connection/authority bindings and target owner registrations)
export default defineNitroPlugin(async () => {
  await composeCommentsEngine({
    ...hostResources, targets: sourceBindings,
    settings: { enabled: true, presentationEnabled: false },
  })
})
```

The host must not supply a comments store, business adapter, fake source eligibility or permission decisions in production. The host owns provisioning and the selected resource owner binding; Comments Engine supplies reusable projections and adapters to documented owner interfaces. The example has fewer than 50 capability-specific lines but is not measured operational composition evidence; count the actual bindings and setup at independent acceptance.

### Composition types

```ts
interface PgPool {
  connect(): Promise<{
    query(sql: string, values?: unknown[]): Promise<{ rows: Record<string, unknown>[] }>
    release(): void
  }>
}
interface TimeBinding {
  now(): Instant
  elapsedSeconds(from: Instant, to: Instant): number
  assurance(): Promise<Resolution<{ installationId: Id; observedAt: Instant; reference: Token }>>
}
interface TargetRegistration {
  owner: Token; type: Token;
  audiences: ('public'|'protected')[];
  materiallyChangedRevisionRequiresReview: boolean;
  resolve(caller: Caller, target: TargetKey, action: Action): Promise<Resolution<TargetFacts>>
}
interface AuthorityBinding<E> {
  resolveCaller(event: E): Promise<Resolution<Caller>>
  decide(caller: Caller, action: Permission, resource: ResourceRef,
    purpose: Token): Promise<Decision>
}
interface OwnerBindings<E> {
  pool: PgPool; migrationPool: PgPool; runtimeRole: string;
  authority: AuthorityBinding<E>; time: TimeBinding; targets: readonly TargetRegistration[];
  settings?: Partial<Settings>;
  // Direct, version-compatible UUID Generator and Error Normalisation libraries
  // are mandatory package dependencies; no host replacement outside tests.
  // Optional selected integrations use documented provider facets (dependency table).
  // A supplied mode is activated only after its binding and policy are qualified.
  integrations?: SelectedIntegrations
}
type ProviderId = 'configuration'|'content-security'|'rich-text'|'moderation'|
  'legal-compliance'|'privacy'|'verification'|'profile'|'audit'|'logging'|'observability'|
  'message-queue'|'scheduler'|'workflow'|'notifications'|'search'|'reporting'|'caching'|
  'federation'|'theme-manager'|'ui'
interface SelectedIntegrations {
  configuration?: {
    resolve(scope: Scope, keys: readonly (keyof Settings)[]): Promise<Resolution<{ settings: Partial<Settings>; revision: Token }>>;
    declare(settings: readonly (keyof Settings)[]): Promise<Resolution<Token>>
  };
  contentSecurity?: { assess(input: { revisionId: Id; scope: Scope; content: SafeBody;
    profile: Token; operationId: Id }): Promise<Resolution<Assessment>> };
  moderation?: { refer(input: { reportId: Id; revisionId: Id; scope: Scope; reason: ReportReason;
    operationId: Id }): Promise<Resolution<{ caseRef: Token; appealRef?: Token }>> };
  legalCompliance?: { qualify(input: { scope: Scope; action: Action; resource: ResourceRef;
    purpose: Token }): Promise<Resolution<{ permitted: boolean; holdRefs: Token[]; requirements: Token[] }>> };
  privacy?: { qualify(input: { scope: Scope; resource: ResourceRef; purpose: Token;
    action: Action }): Promise<Resolution<{ permitted: boolean; holdRefs: Token[]; dispositionDue?: Instant }>> };
  verification?: { qualify(input: { scope: Scope; subjectId: Id; requirement: Token;
    purpose: Token }): Promise<Resolution<{ satisfied: boolean; findingRef: Token }>> };
  profile?: { label(input: { scope: Scope; subjectId: Id; viewer: Caller }): Promise<Resolution<string>> };
  audit?: { submit(input: { scope: Scope; operationId: Id; action: Token; resource: ResourceRef;
    actor: Subject; authorityRef: Token; occurredAt: Instant; outcome: Outcome }): Promise<Resolution<{ evidenceId: Id }>> };
  logging?: { record(input: { code: Token; severity: 'info'|'warning'|'error'|'critical';
    correlation: Token; outcome: Outcome; durationMs?: number }): Promise<Resolution<Token>> };
  observability?: { record(input: { instrument: Token; scope: Scope; value: number;
    observedAt: Instant; unit: Token }): Promise<Resolution<Token>> };
  queue?: { handoff(event: SourceEvent): Promise<Resolution<{ custodyRef: Token }>> };
  scheduler?: { register(input: { name: Token; everySeconds: number; scope: Scope;
    handlerVersion: 1 }): Promise<Resolution<Token>> };
  workflow?: { outcome(input: { procedureRef: Token; operationId: Id; resource: ResourceRef;
    intentDigest: Token; policyRevision: Token }): Promise<Resolution<{ approved: boolean; outcomeRef: Token }>> };
  notifications?: { submit(input: { recipientId: Id; scope: Scope; purpose: Token;
    resource: ResourceRef; operationId: Id; expiresAt: Instant }): Promise<Resolution<{ custodyRef: Token }>> };
  search?: { invalidate(input: { resource: ResourceRef; version: number }): Promise<Resolution<Token>> };
  reporting?: { invalidate(input: { resource: ResourceRef; version: number }): Promise<Resolution<Token>> };
  caching?: {
    read(key: Token): Promise<Resolution<{ count: Count; expiresAt: Instant }>>;
    write(key: Token, value: { count: Count; expiresAt: Instant }): Promise<Resolution<Token>>;
    invalidate(key: Token): Promise<Resolution<Token>>
  };
  federation?: { exchange(input: { event: SourceEvent; destinationRef: Token;
    content?: SafeBody }): Promise<Resolution<DeliveryReceipt>> };
  richText?: { validate(source: string): Resolution<SafeBody> };
  presentation?: { themeAvailable: true; uiAvailable: true };
}
interface Composition<E> {
  searchSource?: import('@nuxt-layers/search/contracts').SearchSourceProvider;
  reportSource?: import('@nuxt-layers/reporting/contracts').ReportSource;
  service: CommentsEngineService<E>;
  tasks: readonly { name: string; every: number; run(): Promise<WorkReceipt[]> }[];
  relay(): Promise<DeliveryReceipt[]>;
  readiness(): Promise<Health>;
  close(): Promise<void>
}
declare function createCommentsEngine<E>(options: OwnerBindings<E>): Promise<Composition<E>>
declare function composeCommentsEngine<E>(options: OwnerBindings<E>): Promise<Composition<E>>
declare function createCommentsEngineClient(options: {
  baseUrl?: string; fetch: typeof fetch
}): CommentsEngineClient
declare function createCommentsEngineTestDouble<E>(options: OwnerBindings<E> & {
  environment: 'test'
}): Composition<E>
```

The local `AuthorityBinding`, `TimeBinding` and `TargetRegistration` are Comments Engine consumer requirements, not new provider exports; use the qualified owner projections below. The trusted clock rejects unqualified or expired time; elapsed arithmetic uses Clock's elapsed operation, not calendar arithmetic. The test double refuses operational initialisation. The named optional ports are local projections of owner semantics, not declarations that those providers publish these method names. They are invoked only via owner-supplied reusable compatibility adapters, never by fabricating missing facts or writing host business logic. The five newly published provider projections below match the corresponding owner-local types. Other selected modes use the public provider types and mappings below, subject to compatible implementation evidence. Presentation availability is validated against actual registered public theme and UI contributions; a boolean is not proof. No generic service locator or fake activation may fill those gaps. Core native mode is valid only for policy that permits it, and native presentation is disabled unless the required UI and Theme Manager can be bound. The separate migration pool is privileged only during authorised migration; runtime role must not own migration authority. Tasks are owned bounded work and recovery contributions, every in seconds; relay retains durable outbox until acknowledged, never exposes tables. Readiness exposes redacted scoped state only to authorised operators or trusted lifecycle code.


## Settings

Settings names have prefix comments-engine.; types/defaults below. Installation policy establishes safety floors; tenant/group/target overrides only where explicitly delegated and no less protective than applicable higher scope, with the most restrictive safeguard winning. Personal preference affects own notice/display only. Source owner must opt in independently. Validate complete settings atomically, record effective revision and authority, apply on next command/read and reconcile prior candidates/eligibility. Invalid change rejected; unknown required policy fails closed. No secrets in settings; governed Configuration supplies versioned values, native explicit configuration remains supported without that selected dependency. Authorised management uses Configuration's interface for governed scope and the discussion policy operation for target overrides, never duplicate governance.

| Setting | Type / default | Scope / constraints | Authority and activation |
|---|---|---|---|
| enabled, targetClasses | boolean false, registered list empty | Installation/tenant; explicit opt-in | Policy manager and source owner |
| maxLength, maxDepth, pageSize | integer 2000/4/25 | 1–8000, 0–8, 1–100 | Policy manager; stricter overrides |
| format, links, mentions | plain, boolean true, boolean false | plain/inline; safe links; explicit mention refs | Policy manager; Inline provider required |
| editWindow | duration 30 minutes | 0–24 hours after first publication | Policy manager |
| submissionRate, appreciationRate, reportRate | limits per §2 | Positive bounded limits, may tighten | Policy manager |
| preReview, safetyProfile | boolean true, qualified policy ref | No bypass of mandatory checks; preReview may be false only if qualified | Policy manager |
| ageRequirement, procedureProfile | qualified references or none | Conditional by resource/audience/legal profile | Qualified authority; missing mandatory provider denies |
| appreciationEnabled, appreciationNotice | boolean false/false | Private qualitative only; recipient opt-in | Policy manager/recipient respectively |
| federationEnabled, internalDiscovery | boolean false/false | Explicit public exchange / protected source-authorised search | Policy manager and source authority |
| revisionRetention, reportRetention, disposalDeadline | duration 7 days/30 days/24 hours | Shorter allowed; longer only qualified purpose and review; hold separate | Rights/policy authority |
| workLimits, retryPolicy | bounded limits per §2 | Protective reserved capacity; no infinite retries | Operator within approved ceilings |
| httpEnabled, presentationEnabled | boolean true/true | Deployment; headless supported | Installation composition |

Duration values in Settings are integer seconds (editWindow 1800, revisionRetention 604800, reportRetention 2592000, disposalDeadline 86400); rate entries are ordered limits independently enforced (submission 5/60s and 60/3600s, appreciation 10/60s, report 5/3600s). Work and retry defaults are the limits in lifecycle below. Missing optional policy references default null. Explicit startup settings are validated atomically; native defaults apply only when governed setting mode is not selected, and source opt-in is independent. Target overrides may not change installation-only httpEnabled/presentationEnabled, workLimits or target registration ownership.

## Host passes

Use provider-neutral host-bound public contracts. Required ports are readiness conditions, not optional fakes; selected-mode dependencies become mandatory when enabled. No reverse package imports or private data access. All public contributions are versioned, selected and activated under ADR-0011/0012/0016/0019/0022. The host binds registered target resolvers through owner contracts; no generic target database adapter. Conceptual provider gaps do not authorise invented runtime exports.

| Dependency or contribution | Public contract / resource | Required or optional / applicability | Inputs, outputs and behaviour when unavailable or failing |
|---|---|---|---|
| Identity, Authentication, Authorisation | standing-query, authentication-assertion, access-decision | Required | Current principal standing, trusted session/service assertion and action/resource decision; deny unknown |
| IAM Integration | caller-resolution, access-decision-port | Optional suite composition | Supplies the same IAM authority through composed ports; otherwise bind the member contracts directly |
| Registered target owner | resource eligibility/visibility port, e.g. Publisher publication-query | Required per target class | Current scoped facts and audience; no reads/writes on unknown |
| Clock | current-time, temporal-arithmetic | Required | Qualified UTC and elapsed deadlines; refuse new time-dependent effects if untrusted |
| UUID Generator | generate-uuid | Required | Owned stable identifiers; fail safely if unavailable |
| Error Normalisation | normalise-error | Required | Source catalogue and safe projections; generic safe failure if mapping fails |
| Configuration | effective-settings, setting-declaration | Optional governed settings mode | Validated revision; native explicit defaults only when governed mode not selected; missing mandatory settings restrict |
| Content Security | assessment-request | Conditional mandatory for applicable checks | Exact revision, verdict/version/expiry; pending or reject if required missing |
| Rich Text | validate-rich-text, safe-content-tree | Optional Inline mode | Validated safe tree; disable Inline if absent, never reinterpret as HTML |
| Moderation | case-intake, moderation-decision, appeal | Conditional case mode | Qualified action and receipts; native local review otherwise, no required case mode without provider |
| Legal Compliance / Privacy | qualified-constraint, hold-instruction / disclosure-constraint, retention-coordination | Required where applicable | Qualified safety, rights, retention and consent; deny unsafe disclosure or disposal if unknown |
| Verification | qualified-finding | Conditional age/assurance | Purpose-bound evidence status, expiry; deny action when required absent |
| Profile | disclosure-view | Optional attribution | Permitted label; neutral fallback |
| Audit | evidence-intake | Required where independent evidence mandated | Scoped custody acknowledgement; §4 |
| Logging / Observability | diagnostic-intake / signal-intake | Optional sinks | Safe diagnostics/metrics; explicit degraded state |
| Message Queue | message-handoff | Optional distributed delivery | Durable outbox and handoff; retry, no claim of receipt |
| Scheduler | schedule-registration, occurrence-dispatch | Optional external scheduling | Due job dispatch; owned bounded worker remains available otherwise |
| Workflow | approval-outcome | Conditional required procedure | Exact action/version approval; refuse bypass or unknown |
| Notifications | notice-intake | Optional | Reply, explicit mention, review/appeal outcome and bundled appreciation; recipient access, preferences and expiry rechecked; no text or private public notice |
| Search / Reporting | source-registration / report-source | Optional shared discovery/report assembly | Scoped projection and facts; native query remains; no unqualified index/aggregate disclosure |
| Caching | cache-read, cache-write, cache-invalidation | Optional | Safe derived entries only; bypass if absent |
| Federation | publication-exchange, withdrawal, synchronisation | Optional explicit public federation | Origin-qualified exchange and remote receipts; local-only default |
| Theme Manager / UI | effective-theme / component-library | Required when native presentation selected | Shared theme and controls; headless core unaffected |
| Database | scoped durable transactional connection | Required | Owner schema, isolation, transactions, recovery; fail readiness if absent |

Provider requirements apply by selected mode. The required caller port takes trusted request or workload context and returns a qualified principal (or explicitly anonymous public caller), installation, active tenant/group where applicable, standing, assurance level, authentication time and expiry; unavailable or ambiguous resolution denies protected operations. The decision port takes that assertion, permission, exact scoped resource and purpose and returns allow, deny, step-up or unknown with qualified validity; only current allow permits an action. Identity remains authoritative for standing and ownership facts, Authentication for assertions and Authorisation for decisions. Host bindings adapt public member contracts without reproducing access rules. The target resolver takes the trusted caller, TargetKey and requested action, returns TargetFacts with source revision and qualified current eligibility or explicit absent/denied/unknown; source owner decides its resource access, while Comments Engine separately enforces discussion permissions. A recheck before commit and disclosure is mandatory. UUID Generator supplies RFC 9562 UUIDv7 for ordinary internal identifiers and UUIDv4 where generation time disclosure is inappropriate; database uniqueness constraints handle collisions without overwriting records. Clock supplies authoritative times independently of identifiers. External federation uses Federation's approved protocol adapter, not a second ActivityPub or external peer registry. CE-04: opt in separately per target class and discussion, with explicit source and contributor disclosure authority. Only eligible public content, no private discussions, appreciation, history or reporter data. Remote reply is accepted only with verified origin, mapped trusted authenticated principal/authority, local target eligibility, screening and policy; if the mapping cannot establish CE-02, reject. Foreign origin ID/version and delivery IDs are unique per origin; duplicates repeat receipt, reordered changes reconcile, remote author cannot change another origin's record. Store provenance and local enforcement separately from origin truth; remote deletion suppresses locally on qualified instruction. Local withdrawal emits versioned withdrawal, tracks destination acknowledgement/unknown, retries and reports unresolved copies. No promised global erasure. Disable external mode on missing peer/authority; existing local discussion remains governed. External providers are selected through authorised Integrations where applicable; no direct external credentials or proprietary protocol in core.

Apply ADR-0012 DEP-01–08, Persistence, Installation Architecture, Capability and Composition Standards. Host supplies scoped durable transactional database and trusted time; Desktop catalogue identifies application-postgresql (PostgreSQL 18), distinct migration/runtime roles, UTC assurance. No object store, vector store, Temporal connection, SMTP or external search server required by the core. Use DB-01 and applicable UTC-01 evidence; host coordinates APP-02/03/04 and APP-01 where deployment selected. Declare infrastructure-requirements.json and storage register in implementation; provider availability is not acceptance. No private cross-owner joins, shared business schema, bootstrap credentials or runtime migration authority. Other environments require catalogued compatible contracts and evidence.

Startup validates provider/version compatibility, settings, migrations, source registrations, mandatory mode dependencies and recovery ledger before readiness. Optional failure disables only affected feature with explicit status; protected operations remain closed when facts unavailable. Local worker starts only after readiness; shutdown stops admission, drains bounded transactions, releases leases and preserves pending work. Operator health exposes scoped readiness, degraded feature, last successful reconciliation, queue age and evidence gaps. Version public contracts, events, cursors and persisted schema; additive compatible changes preserve old consumers; incompatible changes need explicit migration and owner approval. No destructive migration or mixed-version worker operation without compatibility checks. Composition contributes permission declarations, settings declarations, native resources, source projections, handlers and optional screens via one documented operation within applicable 50-line host budget. Host selects modes, owner ports and resource connections; no consumer-owned reusable logic.

### Provider binding and reconciliation register

The versions below are published target compatibility identifiers, not evidence of accepted installed dependencies. For a missing relevant facet, `unpublished` means no sufficiently specified compatibility identifier for that interaction, even if the repository publishes an unrelated facet. No consumer may invent external signatures. Local projections describe required inputs/outcomes; owner-specific adaptation and independent evidence are required for integration. The five additive provider-side bindings have been published by their respective owners before this update; the approved designs and prior surfaces are preserved.

| Owner contract | Interface IDs | Compatibility | Binding and activation condition |
|---|---|---|---|
| [iam-integration](https://github.com/nuxt-layers/iam-integration/blob/master/CONTRACT.md) | caller-resolution, access-decision-port | 1 | Use ScopedIAM.resolveScopedCaller(event), decideScoped(event, DecisionInput). Bind verified scope, source descriptor, purpose and correlation; explicit public subject only for source-authorised public read. No guest or emergency subject. Use composed suite or member bindings, not both independently deciding. |
| [clock](https://github.com/nuxt-layers/clock/blob/master/CONTRACT.md) | current-time, temporal-arithmetic | 1 | createRequiredClock and difference(a,b,'seconds'); use clock.now() and qualified infrastructure time evidence, not UUID time; fail closed if absent, stale or invalid. |
| [uuid-generator](https://github.com/nuxt-layers/uuid-generator/blob/master/CONTRACT.md) | generate-uuid | 1 | generateUuid(7) or generateUuid(4) for time-private identifiers; current existing binding preserved below. |
| [error-normalisation](https://github.com/nuxt-layers/error-normalisation/blob/master/CONTRACT.md) | normalise-error | 1 | resolveDefinition and normaliseError(request): register owner catalogue, classify and project safe errors; preserve source-established commitment, no raw exception or silent success. |
| [publisher](https://github.com/nuxt-layers/publisher/blob/master/CONTRACT.md) | publication-query | 1 | Compatibility-1 PublisherCommentTargetBinding.resolve(caller,target,action) exactly matches TargetRegistration.resolve; genuine source opt-in, scope, visibility revision and current eligibility; deny unknown, no draft/preview. [Merged binding](https://github.com/nuxt-layers/publisher/pull/42). |
| [configuration](https://github.com/nuxt-layers/configuration/blob/master/CONTRACT.md) | effective-settings, setting-declaration | 2 | effective-settings: atomic scoped requested keys and setting declaration registration; validate all values and revision, no default substitution if governed mode selected. |
| [content-security](https://github.com/nuxt-layers/content-security/blob/master/CONTRACT.md) | assessment-request | 1 | Compatibility-1 CommentAssessmentBinding.assess matches SelectedIntegrations.contentSecurity; obtain live source/revision/profile-bound assessment, recheck current eligibility before release; unknown stays pending. [Merged binding](https://github.com/nuxt-layers/content-security/pull/4). |
| [rich-text](https://github.com/nuxt-layers/rich-text/blob/master/CONTRACT.md) | validate-rich-text, safe-content-tree | 1 | validateRichText(version, source, field) with Inline profile and safe tree output; validateRichTextTree for boundary data; reject invalid/unsafe input, never interpret HTML. |
| [moderation](https://github.com/nuxt-layers/moderation/blob/master/CONTRACT.md) | case-intake, moderation-decision, appeal | 1 | Compatibility-1 CommentModerationBinding.refer and RegisteredCommentEnforcement.applyCaseInstruction match local referral and authenticated callback; source receipt is separate, appealRef only for entitled affected caller. [Merged binding](https://github.com/nuxt-layers/moderation/pull/2). |
| [legal-compliance](https://github.com/nuxt-layers/legal-compliance/blob/master/CONTRACT.md) | qualified-constraint, hold-instruction | 1 | getQualifiedConstraints and hold-instruction operations requestHold/listHolds/recordHoldReceipt; use qualified constraints and hold references for exact disposition action, never infer legal permission from absence. |
| [privacy](https://github.com/nuxt-layers/privacy/blob/master/CONTRACT.md) | disclosure-constraint, retention-coordination | 1 | disclosure-constraint and retention-coordination of Privacy v1; request scoped qualified decision, re-evaluate before each page and disposition; rights operator supplies qualified instruction, separate owner receipts. |
| [verification](https://github.com/nuxt-layers/verification/blob/master/CONTRACT.md) | qualified-finding | 1 | Compatibility-1 CommentVerificationBinding.qualify matches SelectedIntegrations.verification; exact threshold/purpose/scope/expiry; no proof data or inferred age, unknown denies. [Merged binding](https://github.com/nuxt-layers/verification/pull/2). |
| [profile](https://github.com/nuxt-layers/profile/blob/master/CONTRACT.md) | disclosure-view | 3 | lookupProfileDisplayNames({viewerId,subjectIds:[subjectId],groupId,purpose:'attribution',subject}) only for genuine signed-in viewer; map name.value or permitted qualitative pseudonym label; hidden/former member unless allowed neutral label; anonymous uses neutral label without fabricated viewer. No raw IDs or cross-scope lookup. |
| [audit](https://github.com/nuxt-layers/audit/blob/master/CONTRACT.md) | evidence-intake | 1 | submit(event, AuditAssertion), reconcileReceipt, registered source; evidence ID means custody only. Gate required access/ordinary effects and reconcile protective evidence separately. |
| [logging](https://github.com/nuxt-layers/logging/blob/master/CONTRACT.md) | diagnostic-intake | 1 | submit(DiagnosticInput): Receipt; register bounded diagnostic source and safe values only. Map registered DiagnosticInput version 1 and receipt status, with source operation, correlation, observed time and qualified policy references; a filtered or pending receipt is not durable accepted custody. |
| [observability](https://github.com/nuxt-layers/observability/blob/master/CONTRACT.md) | signal-intake | 1 | recorder(source) or submitTelemetry; register source instrument/unit/scope; no raw body or high-cardinality private labels; dropped/unavailable signals are degraded. |
| [message-queue](https://github.com/nuxt-layers/message-queue/blob/master/CONTRACT.md) | message-handoff | 1 | handoff(context, claim, source): custody receipt; source supplies immutable claim and authoritative acknowledgement, does not transfer source event ownership; custody is not downstream receipt. |
| [scheduler](https://github.com/nuxt-layers/scheduler/blob/master/CONTRACT.md) | schedule-registration, occurrence-dispatch | 1 | registerSchedule(context,{definition,command}) and registered handler/occurrence contract; bind owned tasks through source registration with exact key, scope, version and elapsed interval. Scheduler dispatch never establishes source completion. |
| [workflow](https://github.com/nuxt-layers/workflow/blob/master/CONTRACT.md) | approval-outcome | 1 | getOutcome/getTransportOutcome exact source action, version, digest, policy and operation key; require qualified completion, not a caller assertion. Map expectedBinding to exact source resource/revision, original operationKey/requestId, digest, profile and participants; use current qualified outcome and required policy/stage proofs, never status alone. |
| [notifications](https://github.com/nuxt-layers/notifications/blob/master/CONTRACT.md) | notice-intake | 1 | submitNotice(event, NoticeInstruction): CustodyReceipt; register source, qualified current recipient and purpose; no private text/count; custody not delivery. Recheck on release. |
| [search](https://github.com/nuxt-layers/search/blob/master/CONTRACT.md) | source-registration | 1 | SearchSourceProvider and registerSource; authorised current source projection and invalidation; native query remains. Source provider mapping must retain eligibility and revision before search counts. |
| [reporting](https://github.com/nuxt-layers/reporting/blob/master/CONTRACT.md) | report-source | 1 | ReportSource and declareSource; owner supplies supported scoped measure facts, current release checks and coverage, not arbitrary database query. Use the source contribution and exact watermarked aggregate contract below; never expose row-level identities. |
| [caching](https://github.com/nuxt-layers/caching/blob/master/CONTRACT.md) | cache-read, cache-write, cache-invalidation | 1 | cacheFor owner handle, lookup/store/invalidate; source-owned current access recheck, policy/visibility key, TTL ≤30s, no cached authority, bypass any failure. |
| [federation](https://github.com/nuxt-layers/federation/blob/master/CONTRACT.md) | publication-exchange, withdrawal, synchronisation | 1 | Compatibility-1 CommentFederationBinding.exchange and CommentSourceAdmission.exchangeFederated match selected exchange and callback; native verified public origin and per-destination receipt; no remote claim from local custody. [Merged binding](https://github.com/nuxt-layers/federation/pull/2). |
| [theme-manager](https://github.com/nuxt-layers/theme-manager/blob/master/CONTRACT.md) | effective-theme | unpublished | useThemeRuntime effectiveTheme and semantic tokens only. Published development contract explicitly blocks compatible public one-call provider composition; never use private provideTheme* utilities. Native presentation remains unqualified; no change to Theme Manager. |
| [ui](https://github.com/nuxt-layers/ui/blob/master/CONTRACT.md) | component-library | 1 | Nuxt #components documented generic primitives, shared theme stylesheet pipeline; target compatibility 1 for published subset only. No authority delegated to component. |
| [identity](https://github.com/nuxt-layers/identity/blob/master/CONTRACT.md) | standing-query | 2 | getIdentityStandingQuery(context).standing(principalId, scope, options); only current active permitted principal; preserve restrictions; no cached membership as authority. |
| [authentication](https://github.com/nuxt-layers/authentication/blob/master/CONTRACT.md) | authentication-assertion | 2 | getAuthenticatedPrincipal(event) plus current service assertion where applicable; map verified identity and assurance, never promote a null service AAL. Service assertion scope and expiry must match. |
| [authorisation](https://github.com/nuxt-layers/authorisation/blob/master/CONTRACT.md) | access-decision | 5 | decide(caller, action, resource); bind verified purpose/correlation and exact resource; only successful allowed=true. Preserve step-up versus unavailable where safely qualified. |

Content Security, Moderation, Verification, Federation and Publisher now publish the exact additive target binding for Comments Engine. No ownership change is required. Theme Manager's existing public-composition limitation is deliberately excluded from this reconciliation by owner instruction; do not activate native presentation until a compatible accepted public composition exists. Keep the native presentation surface and dependencies declared, do not supply fake styling or remove approved screen requirements. An explicitly selected headless deployment is a supported mode. Never treat a conditional dependency as optional if policy requires it. Native/headless mode never bypasses review, age, safety, privacy, legal, authority or evidence obligations. Published target compatibility is specification evidence only; independent acceptance must verify actual bindings and real provider behaviour.

### Exact source contributions and selected binding rules

The optional Search and Reporting contributions are owner-owned adapters published through Composition, not a host-created implementation. Type-only imports from the provider public contracts are sufficient; no reverse runtime package dependency. Source adapters are bound once to the verified workload, source-specific policy and actual scope. A provider selection may use only its published version; tokens and authority are issued or resolved by the owning provider, never manufactured.

- **Search**: Compose the registered SearchSourceProvider (public contracts entry) with sourceId/collection owner comments-engine, schemaVersion 1, contractVersion 1, canonical comment reference and locale. The description declares text as searchable/displayable only for eligible published content, no reporter, author account ID, appreciation, candidate, history or hidden count fields. Use snapshot-and-replay: snapshot returns immutable scoped generation/watermark with limit ≤100; changes returns ordered committed lifecycle notices (gap requires refresh); current returns exact current authorised projections; compareRevisions compares source numeric aggregate versions, not textual lexicographic order. disclose returns allow only on revalidated target/source eligibility, caller action and exact current revision; validUntil cannot exceed authority or policy expiry. Restricted source indexing requires explicit approved policy and current disclose checks. Withdraw/hold/detach/erase emit withdraw or restricted ChangeNotice and invalidate immediately; applyChange uses registered source, event ID, scope, collection, schemaVersion, revision and source event time. No private indexing by default. Deadline or unknown eligibility provides no result.
- **Reporting**: Supply ReportSource.declaration (projectionId comments-engine.measures.v1, contractVersion 1, schemaRevision 1, retrieval aggregates; no detailFields and no detail method). Declare fields only for approved group scope, time interval and state, current authorised source policy and the measure vocabulary in this contract. Declare count measures as distinct authorised source aggregate counts or transition counts per stable source resource/revision; duration as average seconds for eligible completed transitions. Scope kinds installation or tenant only where qualified, preserving actual group; do not aggregate across ineligible scope or expose raw identifiers. Use readSnapshot with requested period, measures/groupBy and authorised purpose; bind snapshotId, watermark, contract and schema version, cutoff/observedAt, completeness and safe omissions to one immutable generation; emit groups with eligible/known/missing and exact decimal values or null if unknown, no fabricated denominator or zero. Null and suppression remain distinct from zero. readBatch revalidates same watermark, bounded cursor and current authority. verifyCurrent returns current only on current source/policy/scope and unchanged watermark, otherwise changed/restricted/withdrawn/unknown. sourceChanged uses committed event ID, source/projection ID, exact source revision/watermark, scope, occurredAt and kind correction/restriction/withdrawal/erasure/change. Requery before release; no historical snapshot treated as current. No raw fact or detail access.
- **IAM**: Scope mapping uses Authorisation Scope domain 2 installation or domain 3 tenant with actual groupId. Person/service assertions retain proven principal, real session/service credential ref, context, observation, assurance and standing; null or unknown is not anonymous. Only trusted kind public qualifies anonymous for explicit read; guest, unsupported break-glass and non-allowed standing refuse. ResourceDescriptor includes genuine owner/type/id/scope, source observation/revision, publicEligible only from current source and public read, guestEligible false and prohibited when owner eligibility fails. DecisionInput uses registered permission, trusted purpose/correlation and actual context; project only allow with live validity. Preserve obligations and source/policy revisions; do not force a service into human AAL claim. Re-evaluate against current provider before commitment/release.
- **Configuration**: Compose catalogue of registered settings; getConfiguration/qualified effective read for exact installation/tenant/group or getConfigurationResources for registered resource-specific settings; map only complete effective entries for exact keys and revision, revalidate per governed operation. No local defaults when selected required policy is unknown.
- **Legal Compliance/Privacy**: getQualifiedConstraints with actual scoped activity/resource, operation and purpose; resolveDisclosure and resolveRetention using exact activity, category, trigger, subject and qualified authority, including active hold instruction. Unknown/expired decision never permits. Keep source outcome and hold receipts independent.
- **Workflow**: Resolve exact registered procedure case with getOutcome(c,{case,expectedBinding}); bind source/subject refs to resource/version, operation key and request ID, digest, policy profile, participants, required routes and current evidence. Require valid current disposition and qualified proof of approvals, not case existence. Unknown procedure blocks affected command.
- **Audit/Logging/Observability**: register owner declarations before admission. Audit submit(event, AuditAssertion) carries scope, source/action/resource version, actor authority, time, correlation and actual outcome; only confirmed accepted custody maps to evidenceId. Logging submit DiagnosticInput with stable diagnostic event ID, version, registered code/category/severity/operation, approved retention/preservation/disclosure and qualified time; receipt durability is independent of commit. No exception, body or secret. Observability recorder(sourceId) or submitTelemetry uses registered instrument and bounded scope/time/unit; dropped or unknown signals never affect business outcome.
- **Message Queue/Scheduler/Notifications/Caching**: use handoff(context,claim,sourceClaimPort) from durable source outbox; custody claim/acknowledgement fence and exact payload digest, not event delivery. registerSchedule with immutable registration key, source ref, occurrence handler/version and elapsed interval; result is schedule admission only and owner rechecks on dispatch. submitNotice(event,NoticeInstruction) with source operation, purpose, scoped recipient, permitted channel and expiry; only custody receipt maps positively, not delivery. cacheFor registered owner namespace, lookup/store/invalidate; keys include scope, policy and visibility revision and locale; only authorised count/render projection with ≤30s TTL; no stale permission. All optional provider failures degrade only their mode, never relax someone's authority.

The five provider projections published in their owning contracts are structural matches for this contract's selected integration and callback shapes. Provider-side binding functions consume bound trusted context; owner-side callbacks invoke the public CommentsEngineService with the verified service RequestContext, not a browser context. Source owners perform their own decisions before projecting, and Comments Engine repeats its own permission and policy checks. These are contract-level mappings, not installed or tested adapter evidence.

### Preserved UUID Generator dependency binding

Provider: `UUIDGenerator` contract version 1 (`1.0.0-target`), root package `@nuxt-layers/uuid-generator`; consult its root `CONTRACT.md`. This is a required dependency for owned record and event identifiers. The published target is sufficient for implementation and isolated contract substitutes, not proof of installed or operational compatibility.

Use the synchronous `generate-uuid` operation, `generateUuid(version)` with the owner's selected supported version (4 or 7); where no limiting version is specified, the provider default is 7. Accept only `result.ok === true` with the selected or default supported version, RFC variant 2, canonical lowercase `result.value.text` and matching 16-octet bytes; project the text to any existing owner-local ID-only binding. Do not change existing owner-local signatures or pass business context into the UUID library. No new host business service or provider API is implied.

Refuse the affected new allocation or admission using the owner's existing failure result; do not fabricate an identifier or silently fall back. Map `ok: false` or invalid provider output safely at the owner boundary without disclosing raw identifiers or provider exceptions. The record owner enforces scope and atomic uniqueness; retry a confirmed collision only within its bounded policy, never overwrite, and preserve an already allocated identifier on command replay or import. UUID validity does not grant access, prove existence, or establish trusted time. Test-only substitutes reproduce both successful and failed typed results; operational use requires independently accepted compatible revisions.

## Client and server functions


### Public value and callable declarations

These are owner-side target declarations, not claims about provider exports. All identifiers are strings unless stated; UUID is canonical lowercase RFC 9562; opaque tokens are non-empty and at most 256 UTF-8 bytes unless a narrower limit applies. Instants are UTC ISO 8601 with millisecond precision. Integers are safe JSON integers, positive for versions, non-negative for counts. All objects are closed; unknown fields, duplicate keys, invalid UTF-8, non-finite numbers and unsafe prototypes are rejected. Missing optional properties are omitted, never interpreted as authority. All public serialisable value types have matching Draft 2020-12 JSON Schemas exported in the contracts entry point, including cross-field constraints described here. No raw database record is a public response.

```ts
import type { RichTextNode } from '@nuxt-layers/rich-text'
type Id = string
type Token = string
type Instant = string
type Scope = { installationId: Id; ownership: 'installation' } |
  { installationId: Id; ownership: 'group'; tenantId: Id; groupId: Id }
type TargetKey = { owner: Token; type: Token; id: string }
type TargetFacts = {
  scope: Scope; visibilityRevision: Token; resourceRevision?: Token;
  exists: boolean; audience: 'public'|'protected'|'withdrawn';
  eligible: boolean; discussionAllowed: boolean
}
type Subject = { kind: 'person'|'service'; id: Id } | { kind: 'anonymous' }
type Caller = { subject: Subject; installationId: Id; activeScope: Scope;
  standing: 'active'|'anonymous'; assurance: 'aal1'|'aal2'|null;
  phishingResistant: boolean; authenticatedAt?: Instant; expiresAt: Instant;
  assertionRef?: Token }
type ResourceRef = { scope: Scope; kind: 'discussion'|'comment'|'revision'|'report'|
  'operation'|'disposition'|'export'|'work'|'target'; id: Id; revision?: Token }
type Decision = { status: 'allow'|'deny'|'step-up'|'unknown'; reason: Token;
  validUntil?: Instant; decisionRef?: Token }
type Resolution<T> = { status: 'qualified'; value: T; validUntil: Instant } |
  { status: 'absent'|'denied'|'unknown' }
type RequestContext<E> = { event: E; signal?: AbortSignal; deadline?: Instant }
type Body = { format: 'plain'; body: string; mentions?: Id[] } |
  { format: 'inline'; body: string; mentions?: Id[] }
type SafeBody = { format: 'plain'; body: string } |
  { format: 'inline'; body: RichTextNode[] }
type State = 'pending'|'visible'|'rejected'|'held'|'hidden'|'removed'|'withdrawn'|'erased'
type WorkState = 'queued'|'running'|'retry'|'completed'|'failed'|'cancelled'|'unknown'
type Outcome = 'committed'|'pending'|'rejected'|'conflict'|'cancelled'|'unavailable'|'uncertain'
type DispositionState = 'pending'|'completed'|'exception'|'unknown'|'not-applicable'
type Disposition = { id: Id; liveState: DispositionState; backupState: DispositionState;
  remoteState: DispositionState; due: Instant; exceptions: Token[] }
type Command = { idempotencyKey: Token }
type Versioned = Command & { expectedVersion: number }
type CommandReceipt = { operationId: Id; outcome: Outcome; resourceRef?: ResourceRef;
  version?: number; state?: State|WorkState; downstreamStatus?: DispositionState;
  revisionId?: Id; dispositionId?: Id }
type CodeSuffix = 'invalid-input'|'invalid-content'|'invalid-parent'|'limit-exceeded'|
  'unsupported'|'unauthenticated'|'forbidden'|'assurance-required'|'procedure-required'|
  'not-found'|'locked'|'stale-version'|'idempotency-conflict'|'invalid-transition'|
  'preservation-required'|'cursor-expired'|'throttled'|'capacity'|'dependency-unavailable'|
  'time-untrusted'|'policy-unavailable'|'assessment-unavailable'|'evidence-unavailable'|
  'storage-unavailable'|'outcome-unknown'|'internal'
type Failure = { code: `comments-engine.${CodeSuffix}`;
  messageKey: `comments-engine.error.${CodeSuffix}`; outcome: 'rejected'|'conflict'|
  'unavailable'|'uncertain'; operationId?: Id; retryAfterSeconds?: number;
  parameters?: { field?: Token; limit?: number } }
type Result<T> = { ok: true; value: T } | { ok: false; error: Failure }
type Action = 'read'|'own.read'|'history.read'|'contribute'|'own.edit'|'own.withdraw'|
  'appreciate'|'report'|'manage'|'policy.manage'|'moderate'|'evidence.read'|
  'operation.read'|'rights.manage'|'report.read'|'operate'|'service.enforce'|
  'service.assess'|'service.source'|'service.work'|'service.discover'|'service.federate'
type Permission = `comments-engine.${Action}`
type PageInput = { cursor?: Token; limit?: number }
type QueryMeta = { scope: Scope; sourceRevision: Token; policyRevision: Token;
  asOf: Instant; completeness: 'complete'|'partial'|'unknown'; actions: Action[] }
type Page<T> = QueryMeta & { items: T[]; nextCursor?: Token }
type Count = { status: 'exact'; value: number } | { status: 'unknown' }
type CommentView = { id: Id; parentId?: Id; visibility: 'visible';
  body: SafeBody; authorLabel?: string; createdAt: Instant; edited: boolean;
  actions: Action[]; ownCandidateStatus?: State; ownAppreciation?: boolean;
  recipientSignal?: 'appreciated' } |
  { id: Id; visibility: 'placeholder'; parentId?: Id; neutral: true }
type ThreadPage = Page<CommentView> & { count: Count }
type DiscussionSummary = QueryMeta & { discussionId?: Id; target: TargetKey;
  locked: boolean; rootCount: Count; replyCount: Count; eligibleToContribute: boolean;
  version?: number }
type OwnView = { id: Id; version: number; state: State; createdAt: Instant;
  target?: TargetKey; body?: SafeBody; candidateStatus?: State; actions: Action[] }
type RevisionView = { id: Id; commentId: Id; sequence: number; state: State;
  body?: SafeBody; createdAt: Instant; policyRevision: Token }
type ReportReason = 'spam'|'abuse'|'safety'|'privacy'|'other'
type ReportStatus = { id: Id; version: number; state: 'open'|'referred'|'resolved'|'withdrawn';
  recordedAt: Instant; referralRef?: Token; appealRef?: Token }
type Restriction = { kind: 'hold'|'hide'|'remove'|'release'|'preserve'; reason: Token;
  reviewDue?: Instant; expiry?: Instant; authorityRef?: Token; restrictionId?: Id }
type ReviewItem = { id: Id; commentId: Id; revisionId: Id; version: number;
  state: State; createdAt: Instant; reportRef?: Id; caseRef?: Token }
type EvidenceView = QueryMeta & { commentId: Id; revision: RevisionView; version: number;
  restrictions: { id: Id; kind: Restriction['kind']; reason: Token; caseRef?: Token;
    reviewDue?: Instant; expiry?: Instant }[]; reportRefs: Id[] }
type Rate = { count: number; seconds: number }
type Settings = { enabled: boolean; targetClasses: { owner: Token; type: Token }[];
  maxLength: number; maxDepth: number; pageSize: number; format: 'plain'|'inline';
  links: boolean; mentions: boolean; editWindow: number; submissionRate: Rate[];
  appreciationRate: Rate[]; reportRate: Rate[]; preReview: boolean;
  safetyProfile: Token|null; ageRequirement: Token|null; procedureProfile: Token|null;
  appreciationEnabled: boolean; appreciationNotice: boolean; federationEnabled: boolean;
  internalDiscovery: boolean; revisionRetention: number; reportRetention: number;
  disposalDeadline: number; workLimits: { tenant: number; installation: number; batch: number };
  retryPolicy: { initialSeconds: number; maxSeconds: number; attempts: number };
  httpEnabled: boolean; presentationEnabled: boolean }
type PolicyView = QueryMeta & { version: number; settings: Settings;
  provenance: Partial<Record<keyof Settings, Token>> }
type Filter = PageInput & { state?: State; target?: TargetKey;
  from?: Instant; until?: Instant }
type QualifiedInstruction = { instructionRef: Token; scope: Scope;
  subjectId: Id; purpose: Token; authorityRef: Token; validUntil: Instant }
type ExportRecord = { commentId: Id; revisionId?: Id; body?: SafeBody;
  state: State; createdAt: Instant; updatedAt?: Instant; provenance: Token;
  exceptions: Token[]; ownAppreciation?: boolean }
type ExportPage = Page<ExportRecord> & { schemaVersion: 1; exportTime: Instant;
  subjectId: Id; expiresAt: Instant }
type MeasureName = 'submitted'|'published'|'pending'|'withdrawn'|'restricted'|
  'reports-opened'|'reports-resolved'|'enforcement-outcomes'|'time-to-publication'|'review-duration'
type Measure = { name: MeasureName; value: number|null; unit: 'count'|'seconds';
  scope: Scope; targetClass?: Token; state?: State; coverage: QueryMeta['completeness'] }
type Health = { readiness: 'ready'|'degraded'|'unavailable'; asOf: Instant;
  features: { name: Token; state: 'ready'|'disabled'|'degraded'|'unavailable' }[];
  backlog: number|null; oldestDue?: Instant; lastReconciledAt?: Instant;
  evidenceGap: boolean; failedWorkRefs: Id[] }
type DiscoveryView = { source: TargetKey; id: Id; scope: Scope; version: number;
  body: SafeBody; language: Token; visibilityRevision: Token }
type SourceEventType = 'comment-created'|'revision-committed'|'candidate-rejected'|
  'visibility-changed'|'discussion-locked'|'discussion-unlocked'|'policy-changed'|
  'report-referred'|'enforcement-completed'|'enforcement-failed'|'comment-withdrawn'|
  'comment-erased'|'target-detached'|'disposition-changed'
type SourceEvent = { id: Id; type: `comments-engine.${SourceEventType}`;
  subjectRef: ResourceRef; version: number; scope: Scope; occurredAt: Instant;
  effectiveAt: Instant; recordedAt: Instant; correlation: Token; schemaVersion: 1;
  disclosure: 'protected'|'public'; state?: State }
type Assessment = { revisionId: Id; assessmentRef: Token; verdict: 'clear'|'adverse'|'unknown';
  providerVersion: Token; checkVersion: Token; expiresAt: Instant; provenance: Token }
type CaseInstruction = { caseRef: Token; actionId: Token; commentId: Id;
  revisionId: Id; expectedVersion: number; authorityRef: Token; restriction: Restriction }
type Federated = { originRef: Token; foreignId: Token; foreignVersion: Token;
  messageId: Token; target: TargetKey; action: 'create'|'revise'|'withdraw';
  content?: Body; principalRef: Token; authorityRef: Token }
type WorkReceipt = { workId: Id; state: WorkState; operationId?: Id; code?: CodeSuffix }
type DeliveryReceipt = { eventId: Id; destinationRef: Token; version: number;
  status: 'pending'|'acknowledged'|'rejected'|'unknown'; receiptRef?: Token }
interface OperationMap {
  getDiscussion: [TargetKey, DiscussionSummary]
  listRoots: [PageInput & { discussionId: Id; order?: 'oldest'|'newest' }, ThreadPage]
  listReplies: [PageInput & { parentId: Id }, ThreadPage]
  getComment: [{ id: Id }, QueryMeta & { comment: CommentView }]
  listOwn: [Filter & { scope: Scope }, Page<OwnView>]
  getHistory: [PageInput & { id: Id }, Page<RevisionView>]
  submitComment: [Command & { target: TargetKey; content: Body }, CommandReceipt]
  reply: [Command & { parentId: Id; content: Body }, CommandReceipt]
  revise: [Versioned & { id: Id; content: Body }, CommandReceipt]
  cancelCandidate: [Versioned & { id: Id; candidateId: Id }, CommandReceipt]
  withdraw: [Versioned & { id: Id }, CommandReceipt]
  setAppreciation: [Command & { id: Id; desired: boolean }, { ownState: boolean; receipt: CommandReceipt }]
  reportComment: [Command & { id: Id; revisionId: Id; category: ReportReason; explanation?: string }, CommandReceipt]
  getOwnReport: [{ id: Id }, ReportStatus]
  withdrawReport: [Versioned & { id: Id }, CommandReceipt]
  setDiscussionLock: [Versioned & { id: Id; desired: boolean; reason: Token }, CommandReceipt]
  getPolicy: [{ id: Id }, PolicyView]
  configureDiscussion: [Command & { target: TargetKey; overrides: Partial<Settings>; reason: Token;
    expectedVersion?: number; procedureRef?: Token }, CommandReceipt]
  updatePolicy: [Versioned & { id: Id; overrides: Partial<Settings>; reason: Token; procedureRef?: Token }, CommandReceipt]
  listReview: [Filter & { scope: Scope }, Page<ReviewItem>]
  getEvidence: [{ id: Id; revisionId: Id }, EvidenceView]
  resolveReport: [Versioned & { id: Id; reason: Token; enforcementReceiptId?: Id }, CommandReceipt]
  applyRestriction: [Versioned & { id: Id; restriction: Restriction }, CommandReceipt]
  reviewCandidate: [Versioned & { id: Id; candidateId: Id; decision: 'approve'|'reject'; reason: Token }, CommandReceipt]
  restrictDiscussion: [Versioned & { id: Id; restriction: Restriction }, CommandReceipt]
  getOperation: [{ id: Id }, CommandReceipt]
  requestPortability: [Command & { instruction: QualifiedInstruction }, CommandReceipt]
  applyDisposition: [Command & { instruction: QualifiedInstruction; resources: ResourceRef[];
    action: 'withdraw'|'erase'|'preserve'|'release'; holdRef?: Token }, CommandReceipt]
  getDisposition: [{ id: Id }, Disposition]
  getExportPage: [PageInput & { id: Id }, ExportPage]
  getMeasures: [{ scope: Scope; from: Instant; until: Instant;
    grouping?: 'tenant'|'group'|'target-class'|'state' }, QueryMeta & { measures: Measure[] }]
  getHealth: [{ scope: Scope }, Health]
  retryWork: [Versioned & { id: Id; reason: Token }, CommandReceipt]
  applyCaseInstruction: [Command & CaseInstruction, CommandReceipt]
  applyAssessment: [Command & Assessment, CommandReceipt]
  onSourceChange: [Command & { target: TargetKey; revision: Token; change: 'changed'|'withdrawn'|'reopened';
    eventId: Id }, CommandReceipt]
  onStandingChange: [Command & { scope: Scope; principalId: Id; eventId: Id; version: Token }, CommandReceipt]
  runDueWork: [{ scope: Scope; occurrenceId: Token; limit?: number }, WorkReceipt[]]
  getDiscoveryProjection: [PageInput & { scope: Scope; target?: TargetKey; version?: Token }, Page<DiscoveryView>]
  exchangeFederated: [Command & Federated, CommandReceipt]
  reconcileDelivery: [Command & DeliveryReceipt, DeliveryReceipt]
}
type Operation = keyof OperationMap
type ServiceOperation = 'applyCaseInstruction'|'applyAssessment'|'onSourceChange'|'onStandingChange'|
  'runDueWork'|'getDiscoveryProjection'|'exchangeFederated'|'reconcileDelivery'
type CommentsEngineService<E> = {
  [K in Operation]: (context: RequestContext<E>, input: OperationMap[K][0]) =>
    Promise<Result<OperationMap[K][1]>>
}
type CommentsEngineClient = {
  [K in Exclude<Operation, ServiceOperation>]: (input: OperationMap[K][0],
    options?: { signal?: AbortSignal }) => Promise<Result<OperationMap[K][1]>>
}
```

The public service uses trusted request/workload context only; no input supplies authority. The caller resolver returns anonymous only on explicit qualified public context; a missing caller is not public. Group scope includes genuine personal groups, not fabricated tenancy. The read-only scope selectors of queries are requested scopes, revalidated against trusted facts. The server checks every command, including callbacks, against the exact operation, permission and version. A qualified reference is never a self-authenticating token. A pending receipt means durable local commitment only, not remote delivery or publication. A definitive rejection contains no hidden state. The result wrapper is the same at the typed and HTTP boundaries; the outer error is owner-safe, normalised with the Error Normalisation definitions. Never repeat a command with a different intent after uncertainty.

### Exact wire projection

Every HTTP route below maps one-to-one to OperationMap; JSON success body is {ok:true,value} and safe failure body {ok:false,error}. GET uses named scalar query fields (target uses owner/type/id; scope uses installationId, ownership, tenantId, groupId); no GET body. For all other requests use the corresponding input object excluding path IDs (reconstituted from the path). Content uses the discriminated content object above. DELETE uses the same JSON command body; no query mutation. Commands require idempotencyKey and expectedVersion when versioned; configureDiscussion requires expectedVersion when the discussion already exists, conflicts if it appeared concurrently. A new report or appreciation applies to the exact current revision/access and has its own deduplication rules. Reject conflicting redundant identifiers. 64 KiB limit applies before decoding. No unbounded arrays: mentions ≤10, resources ≤100, page limit ≤100, report explanations ≤500 Unicode scalars. Opaque cursor may be up to 4096 bytes, signed/bound to scope, filters, order, policy, generation and viewer; expires no later than 15 minutes or earlier authority expiry. Invalid or expired cursor gives cursor-expired, not a guessed continuation. UTC half-open ranges require from < until. The typed client serialises these shapes, never sends service callbacks, and preserves transport uncertainty on abort or connection loss. Exact status mapping follows the operations table; a committed receipt is distinguishable from a 202 pending receipt and from a failure. A cancelled operation does not roll back an already committed mutation. Same origin authenticated request, CSRF protection for cookie-authenticated commands, no shared caching of protected answers.


Conceptual identifiers below define intended behaviour, not implemented exports. Apply common information definitions and source contributions under ADR-0022. UUID identifiers use UUID Generator; authoritative instants use Clock in UTC, with validated precision and separate occurred/effective/recorded times. Durations use elapsed time, not browser time.

### Logical models

All owned persistent entities carry immutable installation and genuine tenant/group or installation scope. UUIDs are unique within installation; references are scoped and validated even if globally unique. Required unless marked optional; lists are bounded. Source facts are externally authoritative and retained as versioned references, not copied membership or access policy.

| Model / field | Type | Required / cardinality | Meaning, authority and constraints |
|---|---|---|---|
| TargetKey.owner/type/id | token/token/opaque string | 1 each | Registered owner/type, stable ID ≤256 characters; source-owned |
| TargetFacts.scope, visibilityRevision, resourceRevision | scope/token/token | 1/1/optional | Current trusted ownership and revisions |
| TargetFacts.exists, audience, eligible, discussionAllowed | boolean/enum/boolean/boolean | 1 each | Audience public, protected or withdrawn; qualified for caller/action, never client supplied |
| Discussion.id, target, version | UUID/TargetKey/positive integer | 1 each | Unique target per scope; monotonic version |
| Discussion.lock, policyRevision, createdAt, updatedAt | boolean/token/instant/instant | 1 each | Effective lock and provenance; source eligibility independent |
| Comment.id, discussionId, parentId, authorId | UUID | 1/1/optional/1 until erased | Same discussion parent; trusted principal, restricted attribution |
| Comment.depth, version, state | integer/integer/enum | 1 each | Depth per §2; monotonic version; lifecycle above |
| Comment.publishedRevision, candidateRevision | UUID | optional each | Only eligible published pointer may be disclosed |
| Comment.createdAt, firstPublishedAt, updatedAt, withdrawnAt | instant | 1/optional/1/optional | Server Clock; immutable creation and first publication |
| Revision.id, commentId, sequence, format, body | UUID/UUID/integer/enum/text or safe tree | 1 each | Immutable candidate; plain or Inline; private until published |
| Revision.authorId, createdAt, policyRevision, mentions | UUID/instant/token/UUID list | 1/1/1/0–10 | Trusted author, applicable policy, resolved references |
| Revision.assessmentRefs, decisionRef, dispositionDue | opaque refs/ref/instant | 0–many/optional/optional | Exact revision, provenance and expiry; no copied provider dossier |
| Restriction.id, resourceRef, expectedRevision, kind | UUID/ref/token/enum | 1 each | Comment/discussion; hold, hide, remove, release or preserve |
| Restriction.actor, reason, caseRef, start, reviewDue, expiry, releaseRef | principal/token/ref/instant/instant/instant/ref | 1/1/optional/1/optional/optional/optional | Protected evidence; scoped active restrictions remain independent |
| LocalReport.id, reporter, commentId, revisionId, reason, explanation | UUID/UUID/UUID/UUID/token/text | 1/1/1/1/1/optional | Confidential reporter; reason spam, abuse, safety, privacy, other; bounded explanation |
| LocalReport.state, caseRef, createdAt, resolvedAt | enum/ref/instant/instant | 1/optional/1/optional | open, referred, resolved, withdrawn; case status not local enforcement |
| Appreciation.commentId, actorId, createdAt, withdrawnAt | UUID/UUID/instant/instant | 1/1/1/optional | Unique active pair; confidential; recipient derived from comment |
| Work.id, kind, resource/version, due, deadline, attempts, lease, state | UUID/token/ref/instant/instant/integer/token/enum | 1 each except lease optional | Durable job semantics §2; correlation and last safe failure code |
| Receipt.id, actor, operation, intentDigest, idempotencyKey, version, outcome, recordedAt | UUID/principal/token/digest/token/integer/enum/instant | 1 each except version optional | Protected commitment/uncertainty; never body; downstream receipts separate |
| Policy.scope, target, revision, settings, effectiveAt | scope/ref/token/settings/instant | 1/optional/1/1/1 | Validated effective configuration §5; target override restricted |
| Disposition.resource, instructionRef, holdRefs, liveState, remoteState, backupState, due | ref/ref/ref list/enum/enum/enum/instant | 1/optional/0–many/1/1/1/1 | Separate pending, completed, exception, unknown or not applicable states |
| FederationLink.origin, foreignId, foreignVersion, localCommentId, provenance, lastMessageId | token/opaque ID/token/UUID/ref/token | 1 each | Optional public federation only; unique origin/foreign ID within scope; exact origin authority and local state independent |
| FederationDelivery.eventId, destinationRef, state, lastAttemptAt, acknowledgedAt | UUID/ref/enum/instant/instant | 1/1/1/optional/optional | Per-destination pending, acknowledged, rejected or unknown; protected reference and qualified receipt |
| SourceEvent.id, type, subjectRef, version, scope, occurredAt, effectiveAt, correlation, schemaVersion | UUID/token/ref/integer/scope/instant/instant/token/integer | 1 each | Source-owned event; disclosure class and optional safe actor class, no body |

Discussion has zero or many comments; comment has zero or one parent and one or more revisions until erased. One current published and one candidate revision at most. Restrictions, reports and work reference exact resource and version; never cascade-delete third-party replies or mandatory held evidence. Receipts/outbox are owned operational records; counts, permitted actions, recipient appreciation signal and projections are derived, not independent facts. Source scope and policy revisions are not caller-editable. All temporary exports and cursors are protected, short-lived and revocable.

### Operations and transport

Permissions in the table use prefix comments-engine.; self operations also require ownership. Read permission may be granted to a trusted anonymous public caller for public eligible targets only. All other caller operations require authentication. The own-withdrawal exception in §2 does not permit reading a withdrawn or inaccessible target, including through receipt or own-history projections. A service instruction requires authenticated service identity and qualified resource authority; no public browser endpoint for privileged provider callbacks. Every command carries idempotency key and expected version where an existing resource changes; the scope comes from trusted resolution, not the request. Return CommandReceipt {operationId, outcome, resourceRef?, version?, state?, downstreamStatus?}; outcome committed, pending, rejected, conflict, cancelled, unavailable or uncertain. Pending means durable acceptance, not publication; uncertain requires status lookup. Query results include current scope, source/policy revision, asOf, completeness (complete/partial/unknown), safe permitted actions and next cursor where applicable.

ThreadPage includes authorised CommentView {id, parentId?, safe body?, permitted author label?, createdAt?, edited?, visibility, own candidate status?, actions, own appreciation?, recipient qualitative signal?}; placeholders contain only opaque structural ID and neutral marker. Author label is resolved through permitted Profile/Identity disclosure, falling back to a neutral label. No raw account identifier in public output. Administrative evidence views add exact revisions and protected action/report references only with evidence permission.

Base path /api/comments-engine. The table gives transport suffixes; typed operations are canonical. Requests use JSON for commands and bounded query parameters for reads; identifiers in path are scoped by trusted context. All payloads use the named models or the precise subsets below. Non-HTTP internal operations use the same rules.

| Typed operation | HTTP method and path | Permission | Input → Output |
|---|---|---|---|
| getDiscussion | GET /discussions | read | TargetKey → summary, lock, counts, policy eligibility |
| listRoots | GET /discussions/{id}/roots | read | ID, order, cursor, limit → ThreadPage |
| listReplies | GET /comments/{id}/replies | read | parent ID, cursor, limit → ThreadPage |
| getComment | GET /comments/{id} | read | ID → CommentView |
| listOwn | GET /me/comments | own.read | scope, state/date, cursor → own page incl pending/withdrawn status |
| getHistory | GET /comments/{id}/history | history.read | ID, cursor → authorised retained revisions; own only unless evidence grant |
| submitComment | POST /discussions/comments | contribute | TargetKey, format/body, mentions → receipt |
| reply | POST /comments/{id}/replies | contribute | parent, format/body, mentions → receipt |
| revise | PATCH /comments/{id} | own.edit | ID, version, format/body, mentions → receipt |
| cancelCandidate | POST /comments/{id}/cancel | own.edit | ID, candidate/version → receipt |
| withdraw | DELETE /comments/{id} | own.withdraw | ID/version → receipt and disposition reference |
| setAppreciation | PUT /comments/{id}/appreciation | appreciate | ID, desired boolean → own state and receipt |
| reportComment | POST /comments/{id}/reports | report | revision, category, explanation? → private report receipt |
| getOwnReport | GET /reports/{id} | report | ID → own safe status and appeal/referral information |
| withdrawReport | POST /reports/{id}/withdraw | report | ID/version → receipt; does not cancel independently required inquiry |
| setDiscussionLock | PUT /discussions/{id}/lock | manage | ID/version, desired boolean, reason → receipt |
| getPolicy | GET /discussions/{id}/policy | manage | ID → effective policy and provenance |
| configureDiscussion | PUT /discussions | policy.manage | TargetKey, permitted initial overrides, reason → receipt; resolve existing discussion or create if source permits |
| updatePolicy | PUT /discussions/{id}/policy | policy.manage | ID/version, permitted overrides, reason → receipt or required procedure status |
| listReview | GET /review | moderate | scope, state, target/date, cursor → scoped queue |
| getEvidence | GET /review/comments/{id} | evidence.read | ID, revision → minimised protected evidence |
| resolveReport | POST /review/reports/{id}/resolve | moderate | report ID/version, resolution reason and optional enforcement receipt → receipt |
| applyRestriction | POST /review/comments/{id}/restrictions | moderate | ID/version, kind, reason, reviewDue?, expiry? → receipt |
| reviewCandidate | POST /review/comments/{id}/decision | moderate | candidate/version, approve or reject, reason → receipt |
| restrictDiscussion | POST /review/discussions/{id}/restrictions | moderate | ID/version, kind, reason, reviewDue? → receipt |
| getOperation | GET /operations/{id} | operation.read | receipt ID → qualified result; own or delegated scope |
| requestPortability | POST /rights/exports | rights.manage | subject, scope, purpose, authorised instruction → work receipt |
| applyDisposition | POST /rights/dispositions | rights.manage | qualified instruction, subject/resources, action/hold reference → receipt |
| getDisposition | GET /rights/dispositions/{id} | rights.manage | ID → separate live, backup and remote states |
| getExportPage | GET /rights/exports/{id} | rights.manage | ID, cursor → bounded versioned JSON records and exceptions |
| getMeasures | GET /reports/measures | report.read | authorised scope, interval, grouping → measures/coverage |
| getHealth | GET /operations/health | operate | permitted operational scope → qualified status/backlog |
| retryWork | POST /operations/work/{id}/retry | operate | ID/version, reason → receipt; no policy bypass |
| applyCaseInstruction | — | service.enforce | case/action ID, revision, qualified authority, restriction → independent receipt |
| applyAssessment | — | service.assess | revision, verdict, provider/check version, expiry and provenance → receipt |
| onSourceChange | — | service.source | source key, revision, change and event ID → reconciliation receipt |
| onStandingChange | — | service.source | scoped principal reference, event/version → reconciliation receipt |
| runDueWork | — | service.work | bounded due scope, occurrence ID → execution receipts |
| getDiscoveryProjection | — | service.discover | source scope/query/version → authorised projection and coverage |
| exchangeFederated | — | service.federate | qualified origin identity, public target, message ID/version and safe content/action → local receipt |
| reconcileDelivery | — | service.work | destination receipt, version, event ID → qualified delivery state |

Typed operations resolve asynchronously when persistence/provider calls are needed; local transaction completion is distinct from longer work. Transport 200 for reads and committed updates, 201 for newly committed creation, 202 for durably accepted pending work, 400 invalid, 401 missing authentication, 403 denied/step-up where safe, 404 absent or undisclosable resource, 409 conflict, 429 throttled, 503 unavailable/uncertain; return normalised safe error plus explicit source outcome where disclosure permitted. Never infer commitment from HTTP alone. Direct API calls enforce identical validation, authority and required procedures; Gateway composition cannot bypass them. Disable HTTP independently of typed server operations. No unbounded bulk edits, generic data-store access, or arbitrary historical import.

### Errors

Source catalogue conforms to Error Normalisation, source comments-engine, revisioned definitions; full code prefix comments-engine., message key comments-engine.error.<suffix>. No raw provider error, detector detail or protected identifiers. Unknown failures use safe generic mapping; source independently asserts outcome, otherwise unknown. Codes below define the public vocabulary; inaccessible records collapse to not-found.

| Code suffix | Meaning / category | Outcome and retry | Message reference / disclosure |
|---|---|---|---|
| invalid-input, invalid-content, invalid-parent, limit-exceeded, unsupported | Malformed or excluded request / invalid | Rejected; correct input | Matching suffix; parent details only when authorised |
| unauthenticated | Trusted caller missing / unauthenticated | Rejected; sign in | Generic |
| forbidden, assurance-required, procedure-required | Authority or required procedure absent / forbidden | Rejected; obtain authority or complete procedure | No policy internals |
| not-found | Absent or undisclosable / not_found | Rejected; no blind retry | Indistinguishable |
| locked, stale-version, idempotency-conflict, invalid-transition, preservation-required | Current rule or version conflict / conflict | Rejected; refresh or resolve authority | Safe own state only |
| cursor-expired | Scope/generation invalid / conflict | Rejected; restart query | No hidden scope |
| throttled, capacity | Bounded request/resource limits / throttled | Rejected; conditional retry | Safe retry-after if known |
| dependency-unavailable, time-untrusted, policy-unavailable, assessment-unavailable, evidence-unavailable, storage-unavailable | Required fact/provider missing / unavailable | Not committed or uncertain as source establishes; reconcile | Generic dependency category |
| outcome-unknown | Commit/delivery cannot be established / unavailable | Uncertain; status query before retry | Operation reference if safe |
| internal | Unexpected failure / internal | Unknown unless proven; conditional recovery | Generic |

Use trusted source mapping and safe message references; never claim a failed request had no effect without proof. Error parameters are approved field token or safe limit integer only.

### Exchange, derived information and accountability

Source events use comments-engine.<type>: comment-created, revision-committed, candidate-rejected, visibility-changed, discussion-locked, discussion-unlocked, policy-changed, report-referred, enforcement-completed, enforcement-failed, comment-withdrawn, comment-erased, target-detached and disposition-changed. Trigger on committed corresponding transition, versioned event in same transaction; at-least-once relay, scoped deduplication and per-resource version ordering; consumers requery authorised source on gaps, stale versions or uncertainty. No appreciation event for general subscribers. Message Queue transports events; it does not determine local state. With no transport selected, source remains queryable; required delivery mode retains durable work until acknowledged. Source events contain IDs, versions, safe state codes and time only, not private text or reporter information.

Reporting measures: submitted, published, pending, withdrawn, restricted, reports opened/resolved, enforcement outcomes, time-to-publication and review duration; derive from authorised lifecycle facts, count unique transitions and identify period, scope, target class, state, policy revision and coverage. Time ranges are UTC half-open intervals; group by tenant/group only with explicit authority, apply small-cell suppression (default fewer than five) for sensitive reports. Source supplies bounded facts/measures to Reporting, which owns aggregate reports and format export; no popularity or appreciation metrics. Source query snapshot asOf and completeness are mandatory; no stale result presented as live.

Discovery contributes only eligible published text, safe display reference, source key, scope, version, language and current disclosure facts. Search selects authorised candidates before ranking/counts; revoke eligibility synchronously at disclosure and emit invalidation. No private indexing by default; explicitly selected internal indexing requires enforceable source scope and revocation, otherwise exclude. No published database read interface in initial scope; source queries are sufficient. Optional caching only for authorised derived counts and public safe rendering, keyed by scope, policy/visibility revision and locale; TTL ≤30 seconds and fresh access before response; invalidate on change, bypass on outage. No private bodies, decisions, appreciation or authorisation decisions cached by Comments Engine.

Portability is bounded UTF-8 JSON schema version 1: scope, export time, subject, comment/revision IDs, permitted authored text, timestamps, state, own appreciation records where lawful, provenance and disposition exceptions; no third-party reporter/actor identities or numeric appreciation totals. Author may request through Privacy; qualified rights operator executes; current access at every page, expiring export after 24 hours. No generic import or cross-tenant migration of comment ownership. Federation is the only initial external content exchange; CE-04 in §5.

## Permissions

All table permissions in §3 form the complete vocabulary. read is resource scoped; own.read/edit/withdraw are limited to trusted author; contribute, appreciate, report require current source read and relevant action grant; history.read additionally restricts authors to lawful own history; manage and policy.manage apply only to explicitly delegated target/group; moderate and evidence.read are separate, protected grants; rights.manage is limited to qualified rights instructions; report.read is scoped aggregate access; operate gives redacted health and retry only; operation.read requires own receipt or delegated resource authority. service.enforce/assess/source/work/discover/federate are workload-specific grants bound to authenticated provider and exact action. No inherited access from tenant ownership, group hierarchy or installation administration. Role assignment belongs to Authorisation; ordinary contributor, discussion administrator, moderator, rights officer and operator are illustrative, not hard-coded roles. Cross-tenant access requires explicit scoped delegated authority and separate evidence; no unrestricted all-tenant listing.

Apply IAM standing, session assurance and resource decision each time, including service callbacks and asynchronous disclosure. Elevated protected evidence, enforcement and policy changes require at least AAL2; critical disposition, cross-tenant access and privileged platform operations require phishing-resistant AAL2 and authentication within 15 minutes, or stronger governing requirement. Author withdrawal must remain practically available; require step-up only when policy demands it. No age proof stored beyond scoped verification reference and expiry; apply age assurance only where qualified audience, feature and safety/legal rules require it. Invalid/unknown authority fails closed; anonymous public read only where source and Authorisation explicitly permit. Revocation invalidates access without waiting for events. Source owner cannot grant access to another tenant's discussion.

Treat all bodies, links, identifiers and provider input as untrusted; enforce safe rendering, Unicode/URL validation, bounded parsing, origin/CSRF protection, injection and replay resistance, output encoding, secure cursors and transport protection. Do not fetch external links or expose signed attachment URLs. Protect against harassment, grooming, doxxing, spam, flooding, brigading and moderator misuse with bounded rates, local restriction, protected reporting and qualified review; do not use opaque detector scores as final legal findings. Encrypt stored data and backups under installation controls; secrets only from scoped server-side provider bindings. Keep protected reporter, child and evidence data separate from public views; minimise IP/device data and do not retain unless specifically necessary, lawful and time-limited. Apply Security, Privacy, Identity and Access and Installation Architecture; UK GDPR/Data Protection Act rights including qualified exceptions, UK Online Safety Act service-level risk and children's access assessment, not a private-group exemption. Apply Schedule 1 paragraph 7 only on qualified whole-service assessment. Legal Compliance determines applicability and measures; Verification supplies qualified assurance, never blanket adult proof. Relevant the architecture resource register (see RESOURCES.md) include Ofcom age assurance/illegal-content duties and ICO right to erasure; no deployment-specific legal clearance implied.

Audit evidence vocabulary (prefix comments-engine.): contribution.create, contribution.revise, contribution.withdraw, visibility.change, policy.change, discussion.lock, report.submit, report.refer, evidence.access, enforcement.apply, enforcement.release, rights.export, rights.disposition, preservation.change, federation.exchange, privileged.retry and access.denied (security-significant attempts). Record actor/service, authority/assurance, resource/version, scope, policy, action, safe reason, occurred/effective time, correlation, result and separate custody receipt. No body, proof document or reporter detail beyond protected reference. Mandatory independent evidence policy gates privileged disclosure and non-protective effects; if independent acknowledgement required and unavailable refuse or leave pending. Emergency protective suppression and author withdrawal must not be prevented by remote sink failure: persist local attributable evidence and reconcile, alert on gap; do not claim independent custody. Do not disclose protected evidence when mandatory access evidence cannot be recorded.

Logging vocabulary (prefix comments-engine.): command.rejected (info), rate.throttled, provider.degraded, assessment.timeout, policy.invalid, reconciliation.delayed (warning), persistence.failed, work.exhausted, delivery.failed, evidence.gap, recovery.failed (error), isolation.violation, integrity.violation (critical). Include safe source code, operation, correlation, scoped opaque IDs only as authorised, latency and outcome; never body, credentials, provider raw response or sensitive claims. Logging outage is reported via bounded non-recursive operational signal; no business rollback solely for optional diagnostics. Observability measures readiness, p95 latency, throughput, queue age/depth, throttling, failure and reconciliation lag without appreciation or private content. Operator access is redacted and scoped; Audit, Logging and Observability own their custody and workspaces.

## Screens

Native presentation is supplied but optional to activate. All screens use the same public operations and scope rules as headless clients; hide unavailable actions but enforce server-side. Host places the contextual thread and navigation, owns shell and routes outside this capability. Default administrative route /comments-engine, with subroutes below. Apply Presentation Standard, semantic theme, shared UI controls and WCAG 2.2 AA; keyboard/touch navigation, meaningful nested list semantics, accessible collapse/reply labels, focus return after edit/delete, non-colour status, live status announcements, reduced motion, narrow layouts without horizontal scrolling, safe content and accessible errors. Never show numeric appreciation anywhere. No client-side persistence of protected drafts; unsent text remains in memory until navigation/logout, with discard confirmation. Reset protected view on active scope change.

| Screen / surface | Purpose, presentation and interactions | Public operations / permissions | Help and message references |
|---|---|---|---|
| Embedded DiscussionThread | Source summary, roots, reply expansion, sorting, pagination, composer, preview, edit/cancel/withdraw confirmation, report, own appreciation toggle and recipient qualitative signal; empty, loading, locked, pending, unavailable, permission and conflict states | getDiscussion/listRoots/listReplies/getComment, submit/reply/revise/cancel/withdraw/report/setAppreciation; read, contribute and own grants | thread, contribute, appreciation, report; thread.*, composer.*, action.* |
| /comments-engine/mine | Own contributions by state/date, pending edit, status, history where retained, withdraw and disposition assistance; no other authors' private records | listOwn/getHistory/getOperation/withdraw; own.read/history.read/own.withdraw | own, deletion; own.*, state.* |
| /comments-engine/settings | Target picker scoped to permitted targets, lock, effective settings/provenance, validated allowed overrides, required procedure and conflict feedback | getDiscussion/getPolicy/configureDiscussion/updatePolicy/setDiscussionLock; manage/policy.manage | settings; policy.*, action.* |
| /comments-engine/review | Scoped queue by state/target/date; protected exact revision and reason, review/hold/hide/release, independent case/appeal link, expiry and unknown/conflict feedback; no cross-domain case management | listReview/getEvidence/resolveReport/reviewCandidate/applyRestriction/restrictDiscussion/getOperation; moderate/evidence.read | review, evidence; review.*, state.* |
| /comments-engine/rights | Qualified subject/scope/instruction, export, retention/hold and independent disposition outcomes; confirmations for irreversible erasure | requestPortability/applyDisposition/getDisposition/getExportPage; rights.manage | rights; rights.*, state.* |
| /comments-engine/operations | Redacted provider and work health, backlog/age, failed work reference and authorised retry; no comment text | getHealth/retryWork/getOperation; operate | operations; operations.*, state.* |
| /comments-engine/reports | Scoped date/group/target/state measures, coverage, asOf and unknown indicators; link to Reporting for configured exports | getMeasures; report.read | reporting; reporting.* |

Every screen includes initial/loading, empty, successful, rejected, partial, stale and unavailable states as applicable; display authoritative outcome rather than optimistic success. Confirm destructive action and explain hold/remote uncertainty. Preserve current focus and safe state after refresh; no leakage on route transition. Screen list and status filtering are bounded as in §2. No attachment, guest, popularity or external peer management UI.

Native help in help/ is source-owned, contributed under ADR-0011/0022. Stable context prefix comments-engine.: thread (public reading), contribute/own/appreciation/report/deletion (eligible users), settings (delegated administrators), review/evidence (moderators/evidence readers), rights (rights officers), operations (operators), reporting (report users), integration (developers). Explain safe text, ordering/counts, access, pending review, edit/deletion, privacy, case referral, qualitative appreciation, configuration, failure/recovery, evidence and external withdrawal limits. Supply en-GB initial resources and approved locale variants, revision-compatible, restricted topics excluded from public bundle. Essential instructions remain available without Help. Root CONTRACT.md independently explains installation, bindings, settings, permissions, operations, events, examples, errors, modes, lifecycle and recovery; consumers need no private source.

Native i18n/ namespace comments-engine, initial complete en-GB catalogue. Key families thread, composer, action, own, policy, review, rights, operations, reporting and state cover every label, field, control, confirmation, state, accessibility label and feedback in the screen inventory. error.<suffix> maps all §3 codes. Parameters only validated safe count (discussion counts, never appreciation), limit integer, duration, instant or approved state/field token; use CLDR/Intl, BCP 47 locale negotiation, approved host override then deterministic en-GB fallback, validate plural/parameter coverage and direction. Qualitative appreciation keys appreciation.none, appreciation.one, appreciation.others and appreciation.withdraw; no numeric parameter. Authored text remains in original language; no automatic translation by core. Optional host-selected Localisation may translate eligible content only with explicit provenance and disclosure authority, never alter canonical revision or assessment. No hard-coded UI wording in domain logic.

### Native component boundary

`DiscussionThread` takes `target: TargetKey` (required), `initialOrder?: 'oldest'|'newest'` (default oldest), and `locale?: string` (negotiation as above). It performs all public thread operations; it does not accept arbitrary HTML, caller/permission props or an untrusted service binding. Emits `operation: CommandReceipt`, `error: Failure` and `ready: DiscussionSummary` only after an authoritative result. Slots: default none; `empty` and `unavailable` may replace only the corresponding safe informational message, not core controls or policy. Component remounts on target or trusted scope change, discards protected state and does not leak pending content. Screens' route prefix is /comments-engine; disabled presentation registers no screens or component controls. Headless client may use typed methods or HTTP independently. Localisation is an optional external host-selected content translation mode, not a required core package dependency; without it display original authored language.

## Headless surface

All operations (including policy, moderation, rights, reports and service callbacks), events, diagnostics, source projections, contracts and work semantics are available in the core independent of native presentation. No headless dependency on Theme Manager, UI or browser. HTTP is optional and may be disabled independently. Source-owned help and i18n contribution definitions remain available for selected consumers without requiring a runtime Help service.

## You will hit this

### Discussion and publication

**CE-01.** Each registration identifies an owner and resource type, permitted audience modes and a trusted source resolver. Resolve the current installation, tenant, owning group, opaque target ID, optional content revision, source visibility revision, existence, current viewer eligibility and whether discussion is permitted. A discussion is created lazily on first successful submission or explicit policy change, with at most one discussion per immutable source key. Multiple accounts and concurrent clients share that discussion only when authorised. A personal resource uses its real personal group; organisational resources use their owning group. Installation-owned resources use genuine installation scope. Public access is a disclosure decision, not ownership or a synthetic tenant.

Current source eligibility is an upper bound for every read, write, derived output and delivery. Resource withdrawal suspends disclosure and posting immediately at source checks, even before a lifecycle event is processed. Reopening requires a fresh source decision, applicable policy and current comment restrictions; it never undoes an individual hold or erasure. Ordinary target edits retain the discussion; a registered source may require renewed screening when the target revision materially changes context. Never transfer or reparent discussions between source keys. A lock prevents new comments, replies and appreciation, but permits reading, appreciation withdrawal, lawful author deletion, reporting and enforcement. Authors may withdraw their own contribution even after losing target-read eligibility, through a minimal own-record disposition operation: verify current principal, original ownership and scoped withdrawal permission without disclosing target details or text. If standing cannot be established, use the qualified rights channel. An authorised administrator can reopen; source withdrawal and mandatory safeguards override reopening.

**CE-02–03.** A signed-in eligible contributor may submit a root or reply containing non-empty plain text or the enabled safe Inline rich-text profile. Validate canonical form, Unicode, permitted links, length, depth, source eligibility, standing, age/assurance, permissions, effective policy, rate limits and idempotency. No uploads, embedded media, HTML or arbitrary mentions/links to private identities. A parent must belong to the same discussion and be currently accessible and visible; deleted or hidden ancestors cannot receive new direct replies. Root depth is zero; parentage is immutable. Avoid cycles and unbounded expansion. Default plain text; optional Inline permits only validated formatting and safe links; no remote fetch from a URL merely because it was supplied. Optional mentions are explicit resolved subject references, never parsed as grants, with recipient access checked again before delivery. Maximum ten per revision.

A successful submission creates an immutable candidate revision and returns its ID, current state and receipt. A candidate is pending until required safety checks, human review and any procedure are satisfied for that exact revision and current policy. In native mode local validation and policy may suffice only where qualified safety policy permits; unknown required assessment never clears a candidate. Reject malformed inputs before creating records. Adverse findings restrict the candidate; only a permitted human decision or fresh satisfactory check can resolve the restriction, never a timer alone. A report or scanner finding is not itself a legal verdict.

An author may edit within the configured window from first publication (pending contributions remain editable); require the expected aggregate version. Editing produces a new candidate. Keep the last safe published revision visible only if its independent eligibility is unchanged and no hold or policy requires immediate suppression; label pending edits privately. If the replacement is rejected, retain the previous eligible revision and return the rejection to the author. Never expose a candidate through a public history, notification or count. A withdrawn candidate is discarded unless a qualified hold applies. After publication, show an edited indicator, not historical content. Authors can withdraw at any time, including after the edit window.

### States and local enforcement

| Function / state transition | Trigger and preconditions | Behaviour and invariants | Result and certainty |
|---|---|---|---|
| Pending → visible | Exact candidate clears required checks and approval; current source, authority and policy eligible | Atomically select published revision; increment version | Published locally, not delivered elsewhere |
| Pending → rejected | Definitive adverse decision or author cancels candidate | No public disclosure; retain only qualified evidence | Rejected or cancelled |
| Visible → held/hidden/removed | Authorised protective action or qualified case request | Immediately suppress affected content; record reason, scope, actor, version and case if present | Local restriction committed |
| Held/hidden/removed → visible | Explicit reinstatement; current source, policy, revision, checks and holds permit | No automatic restoration on case closure or deadline; re-evaluate expiry | Restored locally or remains restricted |
| Any non-erased state → withdrawn | Author deletion, qualified rights instruction or authorised disposition | Suppress all owned text, appreciation and pending work; evaluate independent replies | Withdrawal committed; disposal status separate |
| Withdrawn → erased | No current preservation requirement; retention work completes | Remove identifying text, revisions and associated private records; minimal non-identifying structural placeholder only if needed | Erased in live store; backup/remote disposition separately qualified |

Comment-specific restrictions coexist: an active hold, removal, source suspension or mandatory safety requirement wins over release. A local emergency hold remains available to specifically authorised moderators during Moderation outage, using current trusted scope and durable evidence. Restrictions may target a comment or whole discussion; do not treat a comment hold as automatic punishment of other contributors. Preserve eligible replies independently; a neutral placeholder is exposed only when required for a visible descendant, without text, actor, reason or restricted child count. No direct reparenting. Lock, hold, restore and disposal use compare-and-set versions, with attributable reasons. Expiry triggers review, not unconditional restoration.

Reporting a visible or own contribution requires a current authorised reference, reason category and optional bounded explanation (500 characters). Deduplicate repeated reports by reporter, comment and revision while a report is open; give a private receipt, never reporter identity to the subject. In native mode a delegated moderator resolves or refers an open report with an attributable reason and independent restriction receipt if action was taken; closing a report does not change visibility. When cross-domain case handling is selected forward minimum necessary evidence and track separate acknowledgement. Moderation owns cases, appeals and findings; Comments Engine executes bounded case instructions against exact source revision and records accepted, completed, failed or unknown receipts. A stale instruction conflicts and requires renewed authority. No automatic reinstatement on appeal. Provide author-facing status and appeal referral when enabled; maintain protected human review and complaint channels required by qualified safety policy. Do not enable a mode requiring a missing case provider.

### Appreciation and discussion views

**CE-06.** Optional appreciation is a private positive acknowledgement of an eligible published contribution by a different authenticated principal. One active record per actor and comment; setting or clearing the desired state is idempotent. Require current target and comment access; apply abuse limits; prevent self-appreciation, coercive automated requests and bulk appreciation. An actor sees only their own state; the recipient sees a subtle accessible icon and qualitative message for one or more eligible acknowledgements. No numeric appreciation total, actor list, public signal, ranking, dashboard tally, reporting measure or aggregate export. Withdrawal, actor departure, comment withdrawal and revoked eligibility suppress the signal; erase records per §4. Recipient preferences may suppress display/notices without changing the source acknowledgement. Notices default to off, may be bundled at most daily, and contain no counts or identities. No public appreciation or engagement events.

List roots and replies separately using oldest-first or newest-first roots and oldest-first replies, ordered by server creation instant then ID; default oldest-first. A bounded cursor binds source, viewer, policy and ordering to a stable high-water position; invalidate on access change, expiry or incompatible generation. New insertions beyond the high-water mark do not cause duplicate rows. Recheck access on every page; qualify omissions and restart on invalid cursor. Do not expose hidden authors, counts, parent existence or positions except the necessary neutral placeholders. Counts are exact for the same authorised query snapshot, excluding placeholders, pending, withdrawn and inaccessible items; if the bounded query cannot finish return unknown, never zero or global totals. Provide viewer-scoped root/reply counts, own pending status and permitted actions; direct links cannot bypass the resource owner. Optional internal text filtering is a Search contribution, not a separate ranking engine. Native filters are state, parent, date and own contributions; administrative queries use explicitly authorised scope.

### Integrity, lifecycle and operation

**CE-05/07.** Maintain only the current published and pending revisions plus purpose-limited history. Default superseded/rejected revision disposal after 7 days (or earlier on author withdrawal), completed local report/action content after 30 days; default withdrawal removes public access in the committing transaction and removes live text/identifying appreciation within 24 hours. A qualified preservation instruction specifies purpose, scope, authority, review deadline and expiry; restrict retained evidence, review at least every 30 days and dispose promptly after release. A scanner flag alone never authorises indefinite retention. Author departure invokes the qualified source disposition (default withdrawal and erasure); surviving third-party replies are independently eligible. No automatic reassignment to another author. Backup retention is installation policy with bounded expiry and beyond-use protection; restore must apply the current suppression/disposition ledger before serving. Confirm live, backup and remote outcomes separately. No irrevocable deletion while a required hold decision is unknown; suppress and reconcile instead. Record minimal non-identifying receipts only for justified retention; do not reconstruct erased content from audit or logs.

Use a capability-owned logical schema named comments_engine, with durable transactional storage, unique scoped keys, referential integrity and separate runtime/migration authority. Atomically commit revisions, visibility, policy changes, appreciation, mandatory local evidence intent and outbox/work records. Scope every query and mutation by installation and genuine ownership. Repeated commands use a scoped idempotency key (24-hour minimum retention) plus canonical intent digest; same key and intent returns original receipt subject to current disclosure, changed intent conflicts. Expected aggregate version prevents lost updates. Recheck eligibility and policy immediately before commit; if independent source facts cannot be established or change concurrently, keep candidate suppressed or reject. Never promise distributed atomicity; current source access is checked again before disclosure. Lost response is uncertain until authorised receipt/status query establishes commitment.

Work is durably recorded for screening, review referral, notices, event relay, source/identity changes, restriction review, rights disposal and federation reconciliation. Each item has stable key, subject/version, due time, attempts, deadline, lease/fence and status queued, running, retry, completed, failed, cancelled or unknown. Superseded work cannot publish a new revision; cancellation cannot undo an already committed effect. Retry transient failure with exponential backoff (initial 5 seconds, capped at 15 minutes, at most ten automatic attempts per work cycle); resolve uncertain effects by operation ID before repeat. Exhausted work raises an incident; required disposition remains due and protected, never silently dropped. Scan/review requests remain pending on timeout; after 24 hours alert authorised reviewers; no timed publication. Run due work at least once per minute and retention/eligibility reconciliation hourly; recover missed work at restart with bounded batches and exclusive leases, no overlapping effect for the same key. Scheduler may dispatch but does not own work outcome. Workers revalidate current authority, time, policy and revision; security restrictions and disposal take priority over notices.

Limits: default 2,000 Unicode scalar values per comment, maximum 8,000; 64 KiB encoded command body; maximum depth 8 (default 4); pages 1–100 (default 25); no unbounded tree response; maximum 100 items per work/rights batch. Default submissions 5 per minute and 60 per hour per actor/target, appreciation 10 per minute, reports 5 per hour; enforce additionally per tenant and installation capacity. Policy can tighten limits; throttle before expensive work, return retry-after only if known. Cap tenant pending work at 10,000 and installation pending work at 100,000; reserve capacity for protective withdrawal, hold and disposition. Backpressure rejects new optional work before safety obligations fail. No raw body in cache, logs or events. Horizontal workers use shared transactional state, bounded provider calls (5-second default deadline), fencing and per-tenant fair scheduling. A representative acceptance workload is 100,000 comments across 100 discussions, one with 20,000 comments, 20 concurrent readers and 10 writers, with 100 requests/s aggregate (80% reads); p95 authorised page ≤500 ms and local command ≤750 ms excluding external assessment completion, measured at service boundary with real scoped providers; no lost updates, unbounded backlog or cross-tenant leakage. Overload returns explicit throttled/unavailable. Target local suppression after committed withdrawal is immediate; due work normally begins within 2 minutes while dependencies healthy.

Restore to isolated storage, reconcile authoritative owner references, permissions, holds, deletion ledger and outbox before serving; no replay of already acknowledged effects. Migration preserves identifiers, versions, ownership and suppression; incompatible schemas fail readiness. Recovery objectives use the installation-approved database backup profile, verify actual restore and report measured loss/time; do not claim zero-loss disaster recovery. Routine service restart preserves committed records and pending work.

### Compatibility and contract substitutes

The earlier UUID dependency facet remains compatible. No earlier comment operations or installed package are asserted. Version additive compatible surfaces and event payloads; reject unknown major versions; no silent conversion or compatibility aliases for unpublished surfaces. Consumer substitutes use precisely the declarations and permission, isolation, lifecycle, time, idempotency, source and failure rules in this document. A substitute has isolated deterministic time/state, scripted current provider outcomes, atomic single effects, scoped receipt lookup, cursor invalidation and explicit partial/unknown/degraded states. It must not accept arbitrary client identity, automatically publish candidates, simulate external acknowledgement on absence, reveal counts/hidden content, or be selected outside test configuration. Independent acceptance must demonstrate the same assertions against the substitute and real provider with compatible operational evidence; no tests or builds are authorised in the document preparation exercise.

| Gate | Outcome / requirement reference | Acceptance condition |
|---|---|---|
| G2 | Complete contract and ownership | All §3 operations, source models, permission/error/event/settings catalogues, resource contributions, owner schema/migrations, storage register and infrastructure declaration agree; no private cross-owner access or unimplemented required functions |
| G3 | CE-01/02 target and IAM isolation | Independently consume from root CONTRACT.md; public, personal, tenant, group and installation contexts, revoked membership, direct link and concurrent source withdrawal demonstrate zero unauthorised disclosure or mutation; unknown mandatory facts fail closed |
| G3 | CE-03 submission and revisions | Valid plain and selected Inline text, bounded nesting, pending/visible/rejected transitions, candidate cancellation, stale edits and repeated commands demonstrate exact single committed effect; no attachment/guest paths |
| G3 | Local and case enforcement | Demonstrate mandatory scan outage, revision-bound review, emergency hold without Moderation, stale case request, appeal, lock, independent eligible replies and correct reinstate precedence; no false publication or custody claim |
| G3 | CE-05/07 lifecycle | Withdraw after edit window, account departure, preservation and release, independent replies, live erasure within configured deadline, isolated restore with suppression ledger and separately qualified backup/remote outcomes |
| G3 | CE-06 appreciation | Concurrent repeated set/clear yields one active record; self/unauthorised requests denied; no public or recipient numeric tally, actor list, ranking, report or event leakage; revocation suppresses signal |
| G3 | Queries and exchange | Stable bounded pages, exact authorised counts or explicit unknown, no hidden parent/aggregate inference, scoped history/portability and source invalidation; selected search/report/cache modes enforce scope and freshness |
| G3 | Durable operation | Real scoped database, DB-01 and applicable UTC-01 evidence; restart, lost response, duplicate/reordered messages, provider failure, retry exhaustion, worker overlap, audit gating, restore and migrations preserve ownership, commitment and suppression |
| G3 | Capacity and abuse | §2 representative workload and deadlines, limits at boundary and over-limit, fair backpressure, protected reserved work, no cross-tenant interference, injection or unbounded work; measure provider-dependent delays separately |
| G3 | CE-04 federation | Disabled mode makes no external disclosure; enabled mode verifies origin, public audience and explicit consent, duplicate/reordered remote messages, stale authority and qualified withdrawal receipts; never equate local withdrawal with global removal |
| G3 | Native presentation and resources | Complete §6 journeys on desktop/mobile with keyboard and assistive technology; WCAG 2.2 AA, en-GB and alternate locale/fallback, protected help, correct pending/conflict feedback, no numeric appreciation; same semantics in headless consumer |
| G4 | Real integrated consumption | Host uses public bindings and one documented composition within applicable 50-line budget; actual target-owner withdrawal, IAM revocation, source-authorised reporting/discovery, selected screening/cases/notice/queue and recovery demonstrated against compatible accepted revisions; direct API cannot bypass procedures |
| G4 | Operational integration | Installation acceptance records applicable infrastructure gates, backup custody, measured recovery, current time and readiness, and selected provider failures; no operational claim from declared configuration |

Guest contribution, attachments, social scoring and arbitrary import remain excluded. The five required missing owner facets have been published. Theme Manager is explicitly outside this reconciliation; native presentation activation is conditional on its future compatible public composition, with no fallback to private utilities. The required provider semantics, owner responsibilities, operating modes and failure behaviour are defined in this contract. Compatible implemented providers and real provider evidence remain conditions of independent/integrated acceptance, not requirements for preparing independent target specifications and test doubles. No implemented contract or deployment readiness is asserted.

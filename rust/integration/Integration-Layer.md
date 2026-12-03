# L6 — Integration Layer — proposed specification

**PRELIMINARY — incomplete discovery; NOT approved for implementation.** Pinned baseline `e7991547704da5b36670b69fe5a19a8769a58c9d`. No production changes, dependencies, builds, tests, or benchmarks performed. Full independent audit/skill evidence and exhaustive two-pass source inspection remain outstanding. All choices below are proposals unless explicitly identified as approved.

## Scope and dependency graph
Direct Xtream, optional TMDB and existing configured subtitle capability, local-only pairing. L6 owns HTTP, wire validation/mapping, transport security, resource references, typed errors, bounded request context, metrics. No database, catalog replacement, sync/account orchestration, UI/navigation, matching, playback decoding, platform lifecycle, backend, Redis or cloud pairing. No production changes.
```mermaid
flowchart TD
 L1 --> L2
 L2 --> L4
 L4 --> L3
 L4 --> L5
 L4 --> L6
 L5 --> L3
 L6 --> L3
 L7[Platform composition and adapters] --> L6
 L7 --> L4
 L7 --> L5
 L6 --> External[External services]
```
Arrows are consumer→dependency, except external service interaction. L7 implements injected capability contracts, not L6 imports of Android implementation. L3 remains unchanged and zero-dependency. Modules (11): config, context, errors, transport, security, validation, xtream, tmdb, pairing, observability, subtitles (conditional D06). One crate; internal DTOs belong to services/validation. Service modules import transport/context/security/validation/errors, transport imports config/context/security/errors/observability, validation imports context/errors/L3, context imports leaf config/errors/L3. Separate capability DTOs at leaf to avoid cycles. Verify actual graph independently. No unnecessary public wrappers.
 
| Responsibility | Owner |
|---|---|
| Business auth, matching, presentation precedence, typed identities, pairing acceptance, sync outcomes | L3 |
| Account/operation generation, synchronization, enrichment, retry workflow, cancellation propagation | L4 |
| Stage/promote/discard, durable isolation/removal, caches | L5 |
| External protocol, request construction, parser, validated mapping, transport retry, bounded network, secure resource reference | L6 |
| Runtime, platform TLS/Keystore/crypto, LAN binding, actual media/artwork/trailer network executor and rendering | L7 |
| Navigation, focus, setup confirmation and application lifecycle | L1/L2/L7 |
 
```mermaid
sequenceDiagram
 participant L4
 participant L6
 participant Provider
 participant Stage as L4-owned L5 staging sink
 L4->>L6: account-bound context + credential lease + sink
 L6->>Provider: validated bounded request
 Provider-->>L6: body chunks
 L6->>Stage: bounded validated batches
 Note over Stage: Invisible until promotion
 L6-->>L4: complete proof or typed failure
 L4->>Stage: atomic promote only on validated scope success
```
L6 never imports persistence. Category + catalog success both needed for scope replacement. Failed/cancelled/incomplete stage never visible, even if abort callback cannot run; L5 staging lease/transaction owns safety. A syntactically valid shorter array without authoritative count cannot prove semantic completeness. Do not fabricate assurance.

## Types and interface rules
Use approved L3 account::AccountId, CredentialRef, XtreamProfile, AuthReply, AuthError, catalog::Kind, ProviderKey, VodKey, EpisodeKey, CategoryKey, Category, Channel, ProviderVod, Episode, metadata::Candidate/Details/MatchInputs, pairing::Session and sync::Outcome. Exact final signatures must be reconciled with complete source. No new L3 business rule. RequestIdentity includes account or distinct pre-account onboarding/session identity, request ID, operation ID, typed target, optional actual L3 match-generation handle (never reconstruct from values). RequestContext owns monotonic deadline and cancellation token. MetadataContext carries actual MatchInputs or opaque L4 handle mapping to snapshot. Envelope<T> carries original immutable identity. CredentialLease binds account/ref/origin; nonclone, no serialization, redacted Debug/Display; minimal lifetime, best-effort memory cleanup, no promise of zero copies. ProviderBinding is private immutable validated account/origin/lease. Reject mismatch before I/O. L7 supplies secure capability and owns runtime; no ambient active account.
 
ProviderAuth contains L3 AuthReply plus allowed formats and provider account info as validated optional fields. Account::accept handles explicit Active despite past expiry. Malformed auth distinct from explicit false; authenticated status required. No wall-clock business acceptance in L6. CatalogCompletion private constructor: scope/kind/attempt, raw and validated counts, duplicate diagnostics, explicit-empty indicator, verified complete end; no partial-success proof. BatchSink stages only. CatalogRecord tagged L3 row. SeriesDetails typed parent, season/episodes, provider fields. If API does not echo parent, retain request identity and reject contradictory claims; no invented echoed ID. PlaybackResource is opaque redacted credential URL for narrow L7 handoff, expected origin/trust/account/operation/redirect policy; no persistence or logs. CandidatePage validated page and total_pages + bounded candidates; L3 decides ambiguity and selection. VideoCandidate site/type/key/official only, no playback/focus. Subtitle types conditional. PairingHandle owns listener, unique session, cancellation and task joins; 202 means received, not authenticated subscription.

## Wire and validation contracts
Xtream GET {base}/player_api.php username/password encoded in query (never logs), closed action enum get_live_streams/get_vod_streams/get_series and get_live_categories/get_vod_categories/get_series_categories, get_series_info with series_id. Mandatory identity per record stream_id/series_id/category_id/episode id, preserve leading zeros; strict nonblank bounded strings, exact integral JSON number only if approved, no bool/fraction/overflow or control characters. Names may use existing fallback only for optional presentation. Optional art/date/ratings/category metadata do not remove playable item; retain provider data and diagnostic field enum. Reject conflicting duplicates, default reject exact duplicates until D08 explicitly approves; detect across batches with bounded ledger or L4 staging uniqueness interface after D04. Reject duplicate known JSON keys, wrong root, HTML even on 200, malformed records, truncation, trailing JSON, unsupported variants. Unknown fields can be ignored only within byte/depth caps. Explicit [] with complete framing only yields empty. Series episodes object keyed by season; verify mandatory episode ID and noncontradictory season; no malformed-to-empty. Legacy missing optional fields and provider variants require fixture matrix; no blanket coercion. TMDB fixed HTTPS /3/search/movie or /tv, /3/{movie|tv}/{id}, /videos, actual ID and endpoint-specific response shape, reject contrary kind; missing ID must not default to request ID. Keep provider and TMDB separate; L3 supplied/fallback/attach and display decide. Artwork path fixed host, size allowlist; provider URLs separate trust class. Subtitle GET search and POST grant + GET link conditional D06. Playback path /live|movie|series/{user}/{password}/{id}.{ext}, safe segment encoding and approved extension, L7 handles network, no direct_source until D12. EPG/get_vod_info not confirmed in existing gateway; D11. See discovery table for existing details.

## Transport and concurrency
Feature-minimized async pooled client candidate; separate immutable trust policies, no ambient cookies; disable automatic redirect/retry and review proxy behavior. Global + per-origin permits, bounded queue, fair admission, body owns permit until close; retries share logical operation and total budget. Monotonic deadline covers queue/DNS/connect/TLS/reads/parser/backpressure/retries; separate idle/connect deadline; check cancellation at every await and between bounded chunks/records. Never spawn unbounded blocking parsers; join and cooperate; drop async future is not proof worker stopped. Cancellation linearized before completion means no success; after completion L4 still checks current attempt. Retry only read-only eligible transient failure before staged output, bounded attempts/backoff/jitter; honor Retry-After if fits, otherwise typed rate-limit. No retry on auth/TLS/validation/malformed/cancel or quota POST. Wire+decoded size caps, records/field length/depth and queue caps; disable transparent compression until bounded both representations. Explicit full HTTP framing and EOF after one JSON root and whitespace. Stage-only stream; no partial replay. Numeric policy D04/D05/D08 pending measured evidence. Existing limits are experimental references, not approved targets.
 
## Error taxonomy and safe handling
InvalidInput, InvalidCredentialBinding, ConfigurationMissing, UnsupportedVariant, InvalidDestination, RedirectRejected, TLSValidation, DNS, Connect, ConnectTimeout, IdleTimeout, DeadlineExceeded, NetworkDisconnected, HttpStatus(code), RateLimited(safe duration), RetryExhausted(last safe class), UnexpectedContentType, MalformedResponse(field enum), TruncatedResponse, OversizedResponse(limit enum), DuplicateConflict, IdentityMismatch, SinkFailed, Busy, Cancelled, PairingExpired, PairingReplay, PairingRejected, NotFound, UnsupportedFormat. No raw error chains, headers, body, URL, username/password, token, full hostname/IP or arbitrary provider string in safe event/Debug. Domain AuthError mapping only after exact enum verification; cancellation remains outside authentication. No match/config missing/failure distinct.
 
## Security
TLS certificate/hostname verification always on. No downgrade, no cross-origin secrets (including URL path/query and headers/cookies). Actual DNS candidate and actual peer checks, not check-then-resolve; distinguish explicit provider origin from untrusted returned URL, deny private/link-local/loopback/reserved for latter; explicit private provider requires D10. Validate each redirect, limit hops, no arbitrary CDN expansion. L7 actual media/image network executor enforces equivalent policy; Android XML does not necessarily constrain native TLS. Credential persistence Keystore L7/L5, scoped short-lived lease L6, static APK key extractable. Pairing HTTP alone cannot authenticate JS or public key; active MITM unresolved D02. Shared L3 Session atomic acceptance, secure randomness/monotonic time, bounded global and per-source attempts, strict framing and interface binding, session keys cleanup, old session cannot affect new. No custom crypto; manual fallback unchanged. Threat model and decisions linked.

## Function inventory (preliminary)
Shared contract for every function: typed validated inputs, immutable request identity, explicit resource ownership; synchronous pure functions no network or task creation; async functions honor cancellation/deadline, bounded capacity and cleanup, return typed safe errors, caller retains borrowed input, returned values owned. O(1) fixed fields, O(length) bounded strings, O(records+bytes) parsing; network elapsed bounded by configured policy. Conditional functions require approval. Public API minimized; exact types and helper inventory pending full review. Each requirement has a primary function below; links to other applicable functions in traceability. L7/L4/L5 implement platform/sink contracts, not L6.

### F001 — config::validate_config
- Proposed signature / visibility: `pub fn validate_config(config: &IntegrationConfig) -> Result<(), IntegrationError>`
- Purpose / inputs / outputs / conditions / errors / security / ownership: Validate finite limits, policy and dependency configuration; no runtime IO. Architecture graph checked independently.
- Dependencies: leaf capability/error types; L3 identities where needed. Shared cancellation/concurrency rules apply.
- Legacy equivalent: AppContainer; Gradle. Requirement INT-001; tests T043, T055.

### F002 — context::bind_provider
- Proposed signature / visibility: `pub fn bind_provider(profile: &XtreamProfile, lease: CredentialLease, policy: &DestinationPolicy) -> Result<ProviderBinding, IntegrationError>`
- Purpose / inputs / outputs / conditions / errors / security / ownership: Consume nonclone secret lease; reject mismatches before request; caller owns lease issuance, L7 vault.
- Dependencies: config, errors, L3 identities. Shared cancellation/concurrency rules apply.
- Legacy equivalent: CredentialVault.load; OhRepository.connect. Requirement INT-002; tests T022, T029, T036.

### F003 — context::new_context
- Proposed signature / visibility: `pub fn new_context(id: RequestIdentity, deadline: Instant, token: CancellationToken) -> Result<RequestContext, IntegrationError>`
- Purpose / inputs / outputs / conditions / errors / security / ownership: Validate identity/deadline; pre-account onboarding identity distinct; carry token without reconstructing L3 match generation.
- Dependencies: config, errors, L3 identities. Shared cancellation/concurrency rules apply.
- Legacy equivalent: OhViewModel.loadMovieMetadata. Requirement INT-003; tests T022, T023, T024, T036.

### F004 — transport::new_client
- Proposed signature / visibility: `pub fn new_client(config: TransportConfig, platform: PlatformCapabilities) -> Result<IntegrationClient, IntegrationError>`
- Purpose / inputs / outputs / conditions / errors / security / ownership: Reject invalid finite config; client owned by composition root; separate trust policies, no ambient cookie jar.
- Dependencies: config/context/security/errors/observability. Shared cancellation/concurrency rules apply.
- Legacy equivalent: OkHttp builders; AppContainer. Requirement INT-004; tests T014, T032, T034, T054.

### F005 — transport::execute
- Proposed signature / visibility: `pub(crate) async fn execute(&self, ctx: &RequestContext, request: SafeRequest) -> Result<BoundedBody, IntegrationError>`
- Purpose / inputs / outputs / conditions / errors / security / ownership: Acquire permit; enforce validated destination, deadlines and policy; body owns permit until dropped; errors safe.
- Dependencies: config/context/security/errors/observability. Shared cancellation/concurrency rules apply.
- Legacy equivalent: XtreamGateway.execute. Requirement INT-005; tests T014, T015, T018, T019, T020, T032.

### F006 — transport::retry_delay
- Proposed signature / visibility: `pub(crate) fn retry_delay(state: &AttemptState, error: &IntegrationError, retry_after: Option<Duration>) -> Option<Duration>`
- Purpose / inputs / outputs / conditions / errors / security / ownership: Return delay only if safe operation, no output, budget remains; bounded jitter; no quota-consuming POST retry.
- Dependencies: config/context/security/errors/observability. Shared cancellation/concurrency rules apply.
- Legacy equivalent: OkHttp retryOnConnectionFailure. Requirement INT-006; tests T016, T017, T019, T040.

### F007 — context::check_active
- Proposed signature / visibility: `pub(crate) fn check_active(ctx: &RequestContext) -> Result<(), IntegrationError>`
- Purpose / inputs / outputs / conditions / errors / security / ownership: Monotonic deadline and token checks; terminal completion linearized; consumer still validates generation.
- Dependencies: config, errors, L3 identities. Shared cancellation/concurrency rules apply.
- Legacy equivalent: StreamingArrayParser.ensureActive. Requirement INT-007; tests T020, T021, T023, T032, T051.

### F008 — security::validate_tls_policy
- Proposed signature / visibility: `pub(crate) fn validate_tls_policy(config: &TlsPolicy) -> Result<(), IntegrationError>`
- Purpose / inputs / outputs / conditions / errors / security / ownership: Only audited verifier and explicit trust policy; actual handshake delegated to selected backend; Android parity D09.
- Dependencies: config/errors/context; injected resolver. Shared cancellation/concurrency rules apply.
- Legacy equivalent: network_security_config.xml. Requirement INT-008; tests T026, T028, T042.

### F009 — security::validate_destination
- Proposed signature / visibility: `pub(crate) async fn validate_destination(url: &Url, trust: TrustClass, ctx: &RequestContext) -> Result<ValidatedDestination, IntegrationError>`
- Purpose / inputs / outputs / conditions / errors / security / ownership: Validate all resolved candidates and constrain actual connect; preserve TLS SNI; no check-then-resolve bypass.
- Dependencies: config/errors/context; injected resolver. Shared cancellation/concurrency rules apply.
- Legacy equivalent: UrlNormalizer; OpenSubtitles host check. Requirement INT-009; tests T025, T026, T028, T049.

### F010 — security::validate_redirect
- Proposed signature / visibility: `pub(crate) fn validate_redirect(from: &ValidatedDestination, location: &str, policy: &DestinationPolicy) -> Result<RedirectTarget, IntegrationError>`
- Purpose / inputs / outputs / conditions / errors / security / ownership: Default reject, allow approved same-origin finite hops only; no downgrade; revalidate peer on next connect.
- Dependencies: config/errors/context; injected resolver. Shared cancellation/concurrency rules apply.
- Legacy equivalent: OkHttp client defaults not overridden. Requirement INT-010; tests T025, T026, T027.

### F011 — observability::safe_event
- Proposed signature / visibility: `pub(crate) fn safe_event(event: IntegrationEvent)`
- Purpose / inputs / outputs / conditions / errors / security / ownership: Allowlisted enums/counters only; no raw URL, hostname, body, account/secret in labels; no IO except injected safe sink.
- Dependencies: typed leaf event schema. Shared cancellation/concurrency rules apply.
- Legacy equivalent: SensitiveRedactor.redact. Requirement INT-011; tests T029, T045.

### F012 — xtream::authenticate
- Proposed signature / visibility: `pub async fn authenticate(&self, ctx: &RequestContext, provider: &ProviderBinding) -> Result<Envelope<ProviderAuth>, IntegrationError>`
- Purpose / inputs / outputs / conditions / errors / security / ownership: GET player_api.php; explicit auth flag; authenticated status mandatory; expiry optional policy; L3 AuthReply unchanged, no expiry interpretation.
- Dependencies: context/transport/security/validation/errors and L3 as needed. Shared cancellation/concurrency rules apply.
- Legacy equivalent: XtreamGateway.authenticate. Requirement INT-012; tests T001, T002, T003, T004, T011.

### F013 — validation::read_bounded
- Proposed signature / visibility: `pub(crate) async fn read_bounded(body: BoundedBody, ctx: &RequestContext, limits: BodyLimits) -> Result<Vec<u8>, IntegrationError>`
- Purpose / inputs / outputs / conditions / errors / security / ownership: Small objects only; cap wire+decoded bytes, validate EOF/length, cancellation; O(bytes) time/memory bounded.
- Dependencies: context/errors/L3. Shared cancellation/concurrency rules apply.
- Legacy equivalent: Moshi readJsonValue; readBoundedSubtitle. Requirement INT-013; tests T006, T007, T008, T010, T035.

### F014 — xtream::fetch_catalog
- Proposed signature / visibility: `pub async fn fetch_catalog<S: BatchSink<CatalogRecord>>(&self, ctx: &RequestContext, provider: &ProviderBinding, kind: Kind, sink: &mut S) -> Result<Envelope<CatalogCompletion>, IntegrationError>`
- Purpose / inputs / outputs / conditions / errors / security / ownership: Closed action enum, stage typed batches, no DB, no retry after output, return completion only after exact EOF and sink ack.
- Dependencies: context/transport/security/validation/errors and L3 as needed. Shared cancellation/concurrency rules apply.
- Legacy equivalent: OhRepository.syncLiveChannels/syncMovies/syncSeries. Requirement INT-014; tests T005, T008, T009, T011, T013, T022, T051.

### F015 — xtream::fetch_categories
- Proposed signature / visibility: `pub async fn fetch_categories<S: BatchSink<Category>>(&self, ctx: &RequestContext, provider: &ProviderBinding, kind: Kind, sink: &mut S) -> Result<Envelope<CatalogCompletion>, IntegrationError>`
- Purpose / inputs / outputs / conditions / errors / security / ownership: Closed category action enum, preserve account+kind+category ID, same staging and completion rules.
- Dependencies: context/transport/security/validation/errors and L3 as needed. Shared cancellation/concurrency rules apply.
- Legacy equivalent: OhRepository.syncCategories. Requirement INT-015; tests T005, T011, T013, T022, T051.

### F016 — validation::stream_array
- Proposed signature / visibility: `pub(crate) async fn stream_array<T: WireRecord, S: BatchSink<T>>(body: BoundedBody, ctx: &RequestContext, sink: &mut S) -> Result<CatalogCompletion, IntegrationError>`
- Purpose / inputs / outputs / conditions / errors / security / ownership: Incremental array visitor; mandatory IDs, bounded fields/depth/records, duplicate ledger, finish framing and whitespace to EOF; cancel/abort on error. O(n) time; bounded batch + bounded identity ledger.
- Dependencies: context/errors/L3. Shared cancellation/concurrency rules apply.
- Legacy equivalent: StreamingArrayParser.forEachBatchSuspending. Requirement INT-016; tests T005, T006, T008, T009, T010, T011, T012, T013, T021, T033, T035, T051, T056.

### F017 — validation::validate_id
- Proposed signature / visibility: `pub(crate) fn validate_id(raw: &RawId) -> Result<String, IntegrationError>`
- Purpose / inputs / outputs / conditions / errors / security / ownership: Nonempty bounded string; integral numeric only approved fixture; reject bool, fraction, overflow, controls; O(length).
- Dependencies: context/errors/L3. Shared cancellation/concurrency rules apply.
- Legacy equivalent: asString/asLong; parseSeriesEpisodes. Requirement INT-017; tests T011, T012, T013, T056.

### F018 — xtream::series_details
- Proposed signature / visibility: `pub async fn series_details(&self, ctx: &RequestContext, provider: &ProviderBinding, series: &ProviderKey) -> Result<Envelope<SeriesDetails>, IntegrationError>`
- Purpose / inputs / outputs / conditions / errors / security / ownership: GET get_series_info; validate explicit episodes map, parent and season/episode identity, optional info; no persistence.
- Dependencies: context/transport/security/validation/errors and L3 as needed. Shared cancellation/concurrency rules apply.
- Legacy equivalent: XtreamGateway.seriesInfo; parseSeriesEpisodes. Requirement INT-018; tests T005, T008, T011, T012, T013.

### F019 — xtream::resolve_playback
- Proposed signature / visibility: `pub fn resolve_playback(ctx: &RequestContext, provider: &ProviderBinding, key: &PlaybackKey, format: &StreamFormat) -> Result<PlaybackResource, IntegrationError>`
- Purpose / inputs / outputs / conditions / errors / security / ownership: Reject wrong account/parent; encode path segments; approved container allowlist; opaque redacted resource for L7; no network fetch; D12 direct_source conditional.
- Dependencies: context/transport/security/validation/errors and L3 as needed. Shared cancellation/concurrency rules apply.
- Legacy equivalent: PlaybackUrlFactory.live/movie/episode. Requirement INT-019; tests T025, T027, T029, T036, T044.

### F020 — tmdb::search
- Proposed signature / visibility: `pub async fn search(&self, ctx: &MetadataContext, query: &SearchQuery) -> Result<Envelope<CandidatePage>, IntegrationError>`
- Purpose / inputs / outputs / conditions / errors / security / ownership: Fixed TMDB HTTPS endpoints; typed media kind and year; validate page/results; L3 decides match, not L6.
- Dependencies: context/transport/security/validation/errors and L3 as needed. Shared cancellation/concurrency rules apply.
- Legacy equivalent: TmdbGateway.matchMovie; no TV search observed. Requirement INT-020; tests T024, T037, T052.

### F021 — tmdb::details
- Proposed signature / visibility: `pub async fn details(&self, ctx: &MetadataContext, target: TmdbTarget) -> Result<Envelope<Details>, IntegrationError>`
- Purpose / inputs / outputs / conditions / errors / security / ownership: GET movie/tv ID; explicit positive response ID matches; reject contradictory kind; optional fields preserved for L3 precedence; NotFound distinct.
- Dependencies: context/transport/security/validation/errors and L3 as needed. Shared cancellation/concurrency rules apply.
- Legacy equivalent: TmdbGateway.movie/series/details. Requirement INT-021; tests T011, T024, T037, T052.

### F022 — tmdb::videos
- Proposed signature / visibility: `pub async fn videos(&self, ctx: &MetadataContext, target: TmdbTarget) -> Result<Envelope<Vec<VideoCandidate>>, IntegrationError>`
- Purpose / inputs / outputs / conditions / errors / security / ownership: GET /videos; verify root ID and candidate fields; site/type/key/official; no playback; no match and failure distinct.
- Dependencies: context/transport/security/validation/errors and L3 as needed. Shared cancellation/concurrency rules apply.
- Legacy equivalent: TmdbTrailerGateway.trailerKey. Requirement INT-022; tests T024, T037, T044.

### F023 — tmdb::artwork_reference
- Proposed signature / visibility: `pub fn artwork_reference(path: &str, size: ArtworkSize) -> Result<ArtworkRef, IntegrationError>`
- Purpose / inputs / outputs / conditions / errors / security / ownership: Fixed HTTPS TMDB host and approved size; strict relative path; L7 executor validates provider artwork policy D13.
- Dependencies: context/transport/security/validation/errors and L3 as needed. Shared cancellation/concurrency rules apply.
- Legacy equivalent: Coil AsyncImage callsites. Requirement INT-023; tests T025, T026, T049, T053.

### F024 — pairing::start_pairing
- Proposed signature / visibility: `pub async fn start_pairing(&self, config: PairingConfig, platform: &dyn PairingPlatform) -> Result<PairingHandle, IntegrationError>`
- Purpose / inputs / outputs / conditions / errors / security / ownership: L7 CSPRNG/clock/LAN binding/crypto; create shared L3 Session; finite listener lifetime; D02 blocks secure protocol implementation.
- Dependencies: context/transport/security/validation/errors and L3 as needed. Shared cancellation/concurrency rules apply.
- Legacy equivalent: LocalPairingServer.start; PairingCrypto.create. Requirement INT-024; tests T030, T038, T039, T050.

### F025 — pairing::serve_pairing
- Proposed signature / visibility: `pub(crate) async fn serve_pairing(state: Arc<PairingState>, listener: BoundListener) -> Result<(), IntegrationError>`
- Purpose / inputs / outputs / conditions / errors / security / ownership: Bind intended interface, bounded client tasks, rate limits, exact methods and framing, expiry cleanup; D02 authenticated protocol unresolved.
- Dependencies: context/transport/security/validation/errors and L3 as needed. Shared cancellation/concurrency rules apply.
- Legacy equivalent: LocalPairingServer.acceptLoop/handleClient. Requirement INT-025; tests T031, T038, T039, T050.

### F026 — pairing::submit_pairing
- Proposed signature / visibility: `pub(crate) async fn submit_pairing(state: &PairingState, request: PairingSubmission) -> Result<SubmissionReceipt, IntegrationError>`
- Purpose / inputs / outputs / conditions / errors / security / ownership: Validate session-bound authenticated envelope and rate limits before L3 Session.accept; atomically publish once, race cancel/expiry; 202 receipt not provider auth.
- Dependencies: context/transport/security/validation/errors and L3 as needed. Shared cancellation/concurrency rules apply.
- Legacy equivalent: LocalPairingServer.submit; PairingCrypto.decrypt. Requirement INT-026; tests T030, T031, T038, T039.

### F027 — pairing::stop_pairing
- Proposed signature / visibility: `pub async fn stop_pairing(handle: PairingHandle) -> Result<(), IntegrationError>`
- Purpose / inputs / outputs / conditions / errors / security / ownership: Consume handle; close listener and clients, cancel/join tasks, discard keys and queued secret; old session cannot stop new.
- Dependencies: context/transport/security/validation/errors and L3 as needed. Shared cancellation/concurrency rules apply.
- Legacy equivalent: LocalPairingServer.stop; OhViewModel.cancelPhonePairing. Requirement INT-027; tests T020, T030, T032, T038.

### F028 — observability::metrics_snapshot
- Proposed signature / visibility: `pub fn metrics_snapshot(&self) -> IntegrationMetrics`
- Purpose / inputs / outputs / conditions / errors / security / ownership: Read bounded counters and aggregate timing/queue/retry/bytes; no sensitive labels; export outside L6.
- Dependencies: typed leaf event schema. Shared cancellation/concurrency rules apply.
- Legacy equivalent: No dedicated integration metrics observed. Requirement INT-028; tests T010, T032, T033, T034, T045, T054.

### F029 — validation::BatchSink
- Proposed signature / visibility: `pub trait BatchSink<T> { async fn stage(&mut self, rows: Vec<T>) -> Result<(), SinkError>; async fn abort(&mut self); }`
- Purpose / inputs / outputs / conditions / errors / security / ownership: L4/L5 implement transactional stage/discard and lease expiry; L6 never commits; all scopes separate; abort not sole safety guarantee.
- Dependencies: context/errors/L3. Shared cancellation/concurrency rules apply.
- Legacy equivalent: OhRepository.forEachCatalogBatch. Requirement INT-029; tests T005, T009, T023, T048, T051, T052.

### F030 — subtitles::search_subtitles
- Proposed signature / visibility: `pub async fn search_subtitles(&self, ctx: &MetadataContext, query: SubtitleQuery) -> Result<Envelope<Vec<SubtitleCandidate>>, IntegrationError>`
- Purpose / inputs / outputs / conditions / errors / security / ownership: Conditional D06; GET subtitles with approved auth/query/languages; validated file IDs, no matching/cache.
- Dependencies: context/transport/security/validation/errors and L3 as needed. Shared cancellation/concurrency rules apply.
- Legacy equivalent: OpenSubtitlesGateway.search; MovieSubtitleMatcher. Requirement INT-030; tests T040.

### F031 — subtitles::request_download
- Proposed signature / visibility: `pub async fn request_download(&self, ctx: &MetadataContext, file: SubtitleFileId) -> Result<DownloadGrant, IntegrationError>`
- Purpose / inputs / outputs / conditions / errors / security / ownership: Conditional D06; POST download; never retry quota-consuming request by default; validate short-lived HTTPS grant.
- Dependencies: context/transport/security/validation/errors and L3 as needed. Shared cancellation/concurrency rules apply.
- Legacy equivalent: OpenSubtitlesGateway.download first request. Requirement INT-031; tests T040.

### F032 — subtitles::download_subtitle
- Proposed signature / visibility: `pub async fn download_subtitle(&self, ctx: &MetadataContext, grant: DownloadGrant) -> Result<Envelope<SubtitleBytes>, IntegrationError>`
- Purpose / inputs / outputs / conditions / errors / security / ownership: Conditional D06; validated HTTPS origin and redirect checks; bounded bytes and format; existing 2 MB cap as initial reference.
- Dependencies: context/transport/security/validation/errors and L3 as needed. Shared cancellation/concurrency rules apply.
- Legacy equivalent: OpenSubtitlesGateway.readBoundedSubtitle/cachedDownload. Requirement INT-032; tests T025, T027, T040.

### F033 — security::validate_provider_url
- Proposed signature / visibility: `pub fn validate_provider_url(raw: &str, policy: &DestinationPolicy) -> Result<ProviderOrigin, IntegrationError>`
- Purpose / inputs / outputs / conditions / errors / security / ownership: HTTPS default recommendation, explicit HTTP/private decision; reject userinfo, query, fragment and ambiguous authority; preserve safe base path.
- Dependencies: config/errors/context; injected resolver. Shared cancellation/concurrency rules apply.
- Legacy equivalent: UrlNormalizer.normalize. Requirement INT-033; tests T025, T026, T049.

### F034 — config::PairingPlatform
- Proposed signature / visibility: `pub trait PairingPlatform { /* capability contract; crypto signatures pending D02 */ }`
- Purpose / inputs / outputs / conditions / errors / security / ownership: L7 supplies secure randomness, monotonic clock, interface binding and approved authenticated envelope handling. No custom crypto or JNI now.
- Dependencies: leaf capability/error types; L3 identities where needed. Shared cancellation/concurrency rules apply.
- Legacy equivalent: PairingCrypto; localIpv4Address. Requirement INT-034; tests T030, T038, T039.

### F035 — config::CredentialSource
- Proposed signature / visibility: `pub trait CredentialSource { fn lease(&self, account: &AccountId, reference: &CredentialRef, origin: &ProviderOrigin) -> Result<CredentialLease, IntegrationError>; }`
- Purpose / inputs / outputs / conditions / errors / security / ownership: Platform capability only, never stores in L6; Android vault and TLS runtime details later. ABI/TLS review is separate gate.
- Dependencies: leaf capability/error types; L3 identities where needed. Shared cancellation/concurrency rules apply.
- Legacy equivalent: CredentialVault.load; platform configuration. Requirement INT-035; tests T036, T041, T042.

### F036 — transport::admit
- Proposed signature / visibility: `pub(crate) async fn admit(&self, ctx: &RequestContext, origin: &Origin) -> Result<Permit, IntegrationError>`
- Purpose / inputs / outputs / conditions / errors / security / ownership: Bound fair global/per-origin admission/queue; retry shares logical budget; release RAII, cancel waiter; numeric caps pending.
- Dependencies: config/context/security/errors/observability. Shared cancellation/concurrency rules apply.
- Legacy equivalent: OhRepository providerSlots. Requirement INT-036; tests T010, T012, T013, T015, T019, T033, T056.

### F037 — transport::shutdown
- Proposed signature / visibility: `pub async fn shutdown(self, deadline: Instant) -> Result<(), IntegrationError>`
- Purpose / inputs / outputs / conditions / errors / security / ownership: Cancel and join owned tasks/body handles; finite deadline; runtime owned by L7; migration itself outside L6.
- Dependencies: config/context/security/errors/observability. Shared cancellation/concurrency rules apply.
- Legacy equivalent: AppContainer; lifecycle. Requirement INT-037; tests T032, T047, T054.

### F038 — xtream::movie_details
- Proposed signature / visibility: `pub async fn movie_details(&self, ctx: &RequestContext, provider: &ProviderBinding, movie: &VodKey) -> Result<Envelope<MovieDetails>, IntegrationError>`
- Purpose / inputs / outputs / conditions / errors / security / ownership: Conditional D11 only; get_vod_info/vod_id if approved and validated; current movie detail from catalog; not a committed implementation API.
- Dependencies: context/transport/security/validation/errors and L3 as needed. Shared cancellation/concurrency rules apply.
- Legacy equivalent: No separate legacy endpoint observed. Requirement INT-038; tests T025, T044, T053, T056.

### F039 — errors::classify_error
- Proposed signature / visibility: `pub(crate) fn classify_error(stage: ErrorStage, reason: SafeReason) -> IntegrationError`
- Purpose / inputs / outputs / conditions / errors / security / ownership: Typed safe classification; cancellation not network/auth; no raw error chain; verification includes negative tests and dependency gate.
- Dependencies: safe leaf types. Shared cancellation/concurrency rules apply.
- Legacy equivalent: ProviderFailure; safeNetworkMessage. Requirement INT-039; tests T006, T014, T016, T019, T029, T041, T043, T046, T055.

### F040 — validation::map_catalog_record
- Proposed signature / visibility: `pub(crate) fn map_catalog_record(raw: CatalogDto, scope: &CatalogScope) -> Result<CatalogRecord, IntegrationError>`
- Purpose / inputs / outputs / conditions / errors / security / ownership: Map actual L3 Category/Channel/ProviderVod typed identity; preserve source metadata; optional field warnings; O(record bytes); measure allocations, parse speed.
- Dependencies: context/errors/L3. Shared cancellation/concurrency rules apply.
- Legacy equivalent: OhRepository.sync*. Requirement INT-040; tests T011, T012, T033, T034, T052, T054.

### F041 — context::correlate
- Proposed signature / visibility: `pub(crate) fn correlate<T>(ctx: &RequestContext, value: T) -> Result<Envelope<T>, IntegrationError>`
- Purpose / inputs / outputs / conditions / errors / security / ownership: Check cancel/deadline at terminal boundary; original immutable envelope; no relabel or reconstruct match token.
- Dependencies: config, errors, L3 identities. Shared cancellation/concurrency rules apply.
- Legacy equivalent: OhViewModel requestKey. Requirement INT-041; tests T020, T023, T024, T037.

### F042 — pairing::await_submission
- Proposed signature / visibility: `pub async fn await_submission(handle: &mut PairingHandle, ctx: &RequestContext) -> Result<CredentialInput, IntegrationError>`
- Purpose / inputs / outputs / conditions / errors / security / ownership: Only own session, one consumer; finite wait; cancel closes server, secret value transferred once; session-info handshake shape pending D02.
- Dependencies: context/transport/security/validation/errors and L3 as needed. Shared cancellation/concurrency rules apply.
- Legacy equivalent: LocalPairingServer.sessionInfo/awaitSubmission. Requirement INT-042; tests T020, T030, T031, T038, T039.

### F043 — validation::parse_auth
- Proposed signature / visibility: `pub(crate) fn parse_auth(bytes: &[u8]) -> Result<ProviderAuth, IntegrationError>`
- Purpose / inputs / outputs / conditions / errors / security / ownership: Require object/user_info, explicit approved auth bool, authenticated status; optional exact expiry; trailing content rejects; domain Account::accept handles business status.
- Dependencies: context/errors/L3. Shared cancellation/concurrency rules apply.
- Legacy equivalent: XtreamGateway.authenticate. Requirement INT-043; tests T001, T002, T003, T004, T006, T011, T012.

## Carry-forward and gates
R3 account-scoped credentials, secret redaction and L7 platform interfaces; R6 shared L3 Session plus D02 unresolved authenticated channel; CF-02 correlation and ID validation; CF-01 immutable account/operation, L4 cancellation and L5 durable removal; CF-03 stage-only completion; CF-04 only three current successful empty scopes trigger approved Enter hub/Retry choice, never Summary::usable alone; CF-05 playback resource only, later persistence/device verification. No L3 change authorized.
 
Requirements are authoritative in [Traceability](L6-Requirements-Traceability.md), tests in [Verification](L6-Verification-Plan.md), risk in [Threat Model](L6-Threat-Model.md), evidence in [Discovery](L6-Discovery-Report.md), [Technology](L6-Technology-Evaluation.md), [Skills](L6-Skills-Register.md), [Migration](L6-Migration-Strategy.md), [Decisions](L6-Decision-Register.md). G1 host/code/mock/cross-compile, G2 emulator, G3 actual TCL deferred not waived. No fabricated benchmarks or arbitrary final thresholds. Design is incomplete, no implementation authorization.

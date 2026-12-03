# L6 — Decision register

**PRELIMINARY — incomplete discovery; NOT approved for implementation.** Pinned baseline `e7991547704da5b36670b69fe5a19a8769a58c9d`. No production changes, dependencies, builds, tests, or benchmarks performed. Full independent audit/skill evidence and exhaustive two-pass source inspection remain outstanding. All choices below are proposals unless explicitly identified as approved.

All open. Engineering recommendations not authorization. P0 D01–05,D07–10,D12; conditional P1 D06,D11,D13. Each requires explicit approval or documented deferral; effects differ in security, performance, compatibility and complexity. No numeric measurements.

## D01 — HTTP-only IPTV
- Existing/problem: Explicit http accepted; XML globally permits cleartext
- Alternatives: HTTPS-only vs informed per-provider HTTP exception vs global cleartext
- Recommendation and implications/evidence: HTTPS default, no downgrade; explicit owner exception only; plaintext credential risk vs provider compatibility. RFC9110/Android config.
- Rejection consequence: Reject default increases interception; reject exception may exclude HTTP providers.

## D02 — Pairing protection
- Existing/problem: HTTP 8765; RSA JS/key delivered unauthenticated; README forbids mandatory HTTPS
- Alternatives: Legacy passive-only risk vs trusted independently authenticated client/channel vs manual fallback
- Recommendation and implications/evidence: Do not authorize secure pairing until independent trust established/approved. Trusted client changes UX/complexity; no cloud required. Threat Model.
- Rejection consequence: Legacy cannot resist active MITM; blocking pairing affects onboarding.

## D03 — ABI/API/NDK
- Existing/problem: min28,target/compile36; device ABI/NDK pin unknown
- Alternatives: arm64 only vs arm64+armv7 + x86_64 emulator vs all four
- Recommendation and implications/evidence: Preserve API28; evaluate arm64+armv7 and x86_64 test, confirm NDK/device; package/build cost. Android ABI/Rust targets.
- Rejection consequence: Narrow ABI may exclude TVs; extra ABI costs package/build.

## D04 — Incremental vs buffered
- Existing/problem: Legacy batch300 streaming, Room transaction
- Alternatives: Full Vec O(n) vs incremental bounded ledger vs L4 staging uniqueness
- Recommendation and implications/evidence: Incremental for large arrays, small objects bounded; measure ledger and CPU. Serde docs/verification plan.
- Rejection consequence: Buffer increases peak memory; incremental complexity and cancellation.

## D05 — Retries/timeouts/concurrency
- Existing/problem: 12/90s, total off; provider slots2; TMDB20/10s
- Alternatives: Finite endpoint-specific total/idle/admission and bounded retry vs legacy unlimited
- Recommendation and implications/evidence: Use source settings as experiment, derive limits from evidence; no POST/partial retry. RFC9110/Reqwest.
- Rejection consequence: Too tight breaks slow providers; unbounded enables exhaustion.

## D06 — Subtitles
- Existing/problem: Existing OpenSubtitles user API key, Arabic/English movie, SRT; portal inaccessible
- Alternatives: Retain after verify auth/quota/terms vs disable pending approval
- Recommendation and implications/evidence: Confirm provider scope, auth/token, licensing, attribution, limits and formats; no new provider.
- Rejection consequence: Disable loses optional feature; unverified use risks incompatibility/terms.

## D07 — Migration
- Existing/problem: Kotlin app, L3 standalone
- Alternatives: Big bang vs phased vertical slices, isolated shadow
- Recommendation and implications/evidence: Phased single-writer after L5/L4/L7, coarse calls, rollback; JNI guidance.
- Rejection consequence: Big bang raises risk; phased temporarily retains code.

## D08 — Provider variations
- Existing/problem: Coercions, skipped malformed rows
- Alternatives: Strict schema vs allowlisted exact variants from sanitized fixtures
- Recommendation and implications/evidence: Mandatory identity/full framing strict; documented safe conversions only; conflict reject; D08 dedup policy.
- Rejection consequence: Overstrict may exclude providers; unrestricted parsing risks data loss.

## D09 — TLS trust
- Existing/problem: XML system CA; native parity unknown
- Alternatives: Rustls platform verifier vs bundled roots vs platform OkHttp
- Recommendation and implications/evidence: Evaluate platform verifier with Android setup/ABI; platform fallback if evidence favors; no disabled verification.
- Rejection consequence: Bundled roots may diverge; platform JNI complexity.

## D10 — Private providers
- Existing/problem: Normalizer accepts HTTP(S), no shown private policy
- Alternatives: Explicit private origin scoped vs blanket block vs unrestricted
- Recommendation and implications/evidence: Explicit permission and actual peer checks, returned URL cannot expand scope; deny link-local/loopback default.
- Rejection consequence: Blanket block breaks local provider; broad allow SSRF.

## D11 — EPG/movie details
- Existing/problem: README EPG when available; no get_vod_info or EPG endpoint found in inspected gateway
- Alternatives: Existing fields only vs approved endpoints with fixtures
- Recommendation and implications/evidence: Confirm scope; defer unverified endpoints. Missing EPG cannot block playback.
- Rejection consequence: May retain README gap; new endpoints cost network/complexity.

## D12 — direct_source/CDNs
- Existing/problem: Constructed stream paths; no explicit redirect override
- Alternatives: Default reject foreign direct_source vs credential-free allowlisted CDN
- Recommendation and implications/evidence: Preserve existing constructed paths; allow CDN only with evidence and L7 policy.
- Rejection consequence: Strict may break some streams; broad allow leaks credentials.

## D13 — Artwork destinations
- Existing/problem: Coil provider artwork and fixed TMDB image path
- Alternatives: Fixed approved hosts vs public HTTPS with actual-peer checks
- Recommendation and implications/evidence: Typed refs and reviewed destination policy; reject untrusted private, placeholders on failure.
- Rejection consequence: Strict reduces artwork; broad allow tracking/SSRF.

Stop affected slices: D02 security conflict with approved HTTP browser architecture; D01/D10/D12/D13 destination policy; D03/D09 device and native trust; D04/D05/D08 baseline and fixtures; D06 terms/auth; D07 later-layer gates; D11 scope. No implementation authorization. Continue unaffected discovery.

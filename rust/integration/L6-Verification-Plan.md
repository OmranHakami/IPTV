# L6 — Verification plan

**PRELIMINARY — incomplete discovery; NOT approved for implementation.** Pinned baseline `e7991547704da5b36670b69fe5a19a8769a58c9d`. No production changes, dependencies, builds, tests, or benchmarks performed. Full independent audit/skill evidence and exhaustive two-pass source inspection remain outstanding. All choices below are proposals unless explicitly identified as approved.

G1 independent Rust unit/contract/mock/raw TCP tests, formatting, Clippy, all targets/doc, dependency lock/audit/license/SBOM, property/fuzz/mutation, benchmarks and selected Android cross-build. G2 Android TV emulator API28 and target-relevant images: test-only loader, native networking/TLS/cancel/runtime/cleanup. Full UI/adapter/account switching tests only after later layers. G3 real TCL ABI/API, actual LAN phone pairing, authorized provider integration, CPU/PSS/RSS, sustained operation, playback/hardware, storage and lifecycle; deferred, never waived. No live provider credentials without separate authorization. No emulator performance represented as physical.

| Test | Scenario | Owner | Gate | Oracle |
|---|---|---|---|---|
| T001 | Successful provider authentication | L6/L3 | G1 | Explicit auth=true, Active; L3 accepts |
| T002 | Invalid credentials | L6/L3 | G1 | Explicit auth=false differs from malformed |
| T003 | Expired subscription | L6/L3 | G1 | Explicit Expired reply reaches L3 and is rejected |
| T004 | Active with past expiry | L6/L3 | G1 | Accepted by L3; retain reported timestamp |
| T005 | Valid empty catalog | L6/L4 | G1 | Only verified [] yields zero completion |
| T006 | Malformed JSON | L6 | G1 | Reject; no completion |
| T007 | HTML instead of JSON | L6 | G1 | Reject even with HTTP 200 |
| T008 | Truncated response | L6 | G1 | Incomplete framing/array fails |
| T009 | Partial response | L6/L4 | G1 | Staged rows cannot promote; explicit partial fails |
| T010 | Oversized response | L6 | G1 | Wire/decoded/record limits enforced |
| T011 | Missing mandatory fields | L6 | G1 | Missing mandatory ID/auth/identity fails |
| T012 | Inconsistent provider field types | L6 | G1 | Only approved exact conversions; reject fraction/overflow/boolean ID |
| T013 | Duplicate provider records | L6/L4 | G1 | Detect across batches; conflicting duplicates fail |
| T014 | Connection timeout | L6 | G1 | Typed timeout; admission released |
| T015 | Request timeout | L6 | G1 | Slow drip cannot evade total deadline |
| T016 | HTTP 429 | L6 | G1 | Bounded Retry-After; no busy loop |
| T017 | HTTP 500/503 | L6 | G1 | Retry only safe read before output |
| T018 | Network disconnection | L6 | G1 | Midstream fails; cleanup |
| T019 | Retry budget exhaustion | L6 | G1 | Terminal failure within same deadline |
| T020 | Cancellation | L6 | G1 | Cancel queue, connect, delay, read; no false success |
| T021 | Cancellation during parsing | L6 | G1 | Cooperative bounded worker/chunk; no completion |
| T022 | Concurrent subscriptions | L6 | G1 | Different credentials/identity, no cross-account request |
| T023 | Switch account during request | L4/L2 | G1 contract; later G2 | Origin envelope retained; consumer rejects stale operation |
| T024 | Obsolete metadata response | L3/L4/L6 | G1 | A→B→A generation rejects old token |
| T025 | Invalid resource URLs | L6/L7 | G1; later G2 | Reject unsafe scheme, userinfo, host, peer |
| T026 | Unsafe redirects | L6/L7 | G1; later G2 | No downgrade, loops, unauthorized host |
| T027 | Cross-origin credentials | L6/L7 | G1 | No query/path/header/cookie secrets to foreign origin |
| T028 | Invalid TLS certificate | L6/L7 | G1/G2 | Reject invalid hostname, expiry, trust |
| T029 | Credential redaction | L6/L7 | G1 | Logs, Debug, errors, panic output secret-free |
| T030 | Pairing replay | L6/L3 | G1 | At most one accepted; old session fails |
| T031 | Pairing rate limit | L6 | G1 | Global/per-source cap and bounded state |
| T032 | Resource cleanup | L6 | G1/G2 | Sockets, permits, workers joined/released |
| T033 | Large catalog | L6 | G1 | Exact count 1k/10k/50k/100k; record perf |
| T034 | Repeated integration | L6 | G1/G2/G3 | No leaked tasks or sustained growth |
| T035 | Trailing JSON/framing | L6 | G1 | Reject second root, incomplete chunked response |
| T036 | Credential capability mismatch | L6/L7 | G1 | Reject wrong account/ref/origin before I/O |
| T037 | TMDB identity and page | L6 | G1 | Reject missing/mismatched ID, contradictory kind, invalid pages |
| T038 | Pairing lifecycle | L6/L7 | G1/G2/G3 | Close listener/clients on cancel/expiry/network change |
| T039 | Pairing MITM | L6/L7/L2 | G1/G3 | Selected authenticated channel tested; legacy cannot satisfy active-MITM claim |
| T040 | Subtitle grant/format/quota | L6/L7 | G1 | Conditional D06: bounded link/file; quota POST not auto-retried |
| T041 | ABI/library load | L6/L7 | G1/G2 | Cross-build selected ABI; test-only loader |
| T042 | Android trust parity | L6/L7 | G2/G3 | System CA policy and explicit cleartext enforcement |
| T043 | Architecture checks | L6/L3 | G1 | Acyclic imports; L3 unchanged; no DB/UI/media |
| T044 | Playback handoff | L6/L7 | G1; later G2/G3 | Account-bound transient URL; no storage or logs |
| T045 | Observability | L6 | G1/G2 | Bounded typed event fields and metrics |
| T046 | Property/fuzz/mutation | L6 | G1 | Malformed IDs/URL/JSON/session; replay seeds; critical mutants killed |
| T047 | Migration/rollback | L2/L4/L5/L7 | later G2/G3 | One writer; rollback retains usable current-install data |
| T048 | All three empty | L3/L4/L2 | G1 contract; later G2 | Current-attempt triple empty triggers approved notification; stale/cancel cannot |
| T049 | Private provider | L6/L7 | G1/G2 | Explicit scoped private origin only; actual peer validated |
| T050 | Pairing HTTP framing | L6 | G1 | Reject ambiguous TE/CL, duplicate keys, oversized, slowloris |
| T051 | Staging/backpressure | L6/L4/L5 | G1 contract; later L4/L5 | Bound batches, abort errors, no promotion without completion |
| T052 | Metadata separation | L6/L3/L4/L5 | G1; later L4/L5 | Provider fields unchanged; L3 selects presentation |
| T053 | Artwork/EPG | L6/L7 | G1 contract; later G2 | Unsafe references blocked, absent EPG nonblocking; scope pending |
| T054 | Runtime/FFI performance | L6/L7 | G1/G2/G3 | Cold start, memory, copies, CPU, binary size; adapter later |
| T055 | Dependency and quality gates | L6 | G1 | Locked approved deps, audit/license, fmt/Clippy |
| T056 | Unknown provider variant | L6 | G1 | Explicit incompatibility, no successful silent loss |
 
## Reproducibility
Mock HTTP server for statuses, headers, delay and redirects; raw TCP fixtures for malformed framing/abrupt EOF/slow drip; controlled DNS and actual-peer fixtures in isolated lab (no actual private service access); local test CA invalid/expired/mismatched certificate; no verifier bypass. Synthetic credentials/fixtures, assert no raw secret logs/Debug/panic. Pairing fake monotonic clock and crypto capability, concurrent submissions/race cancellation/expiry, active MITM only after D02. Property generate malformed IDs, URL encodings, JSON and session state. Fuzz parser and URL/pairing framing with bounded input, replay sanitized minimized seeds. Mutation force malformed-to-empty, remove identity check, skip EOF, bypass TLS/destination/cancel/replay/byte limits: kill critical mutations or independent equivalence justification. Coverage per critical branch, gaps documented, no arbitrary global score. Pin tools/versions and retain raw CI artifacts.
 
## Performance protocol
No measured Kotlin or Rust baseline. Source configuration only: Xtream connect12s/read90s/total disabled, batch300, provider semaphore2; TMDB20s/trailer10s, subtitle20s and 2MB cap; pairing 8 clients/8s idle/16KiB headers/32KiB body/5min. Compare release Kotlin OkHttp/Moshi vs Rust candidate on identical fixtures 1k/10k/50k/100k records; variable title/artwork, UTF-8 Arabic/English, optional/malformed/duplicate cases. Same loopback server and bandwidth/latency/compression profiles; isolate parse from network and storage with equivalent staging sink; later end-to-end sync. Compare buffered vs incremental incl duplicate ledger. Cold/warm connection and startup; concurrency 1/2/4/saturation; retries, cancel during header/body/parse/sink, sustained failures. Record hardware/OS/build/toolchain/hash/dataset, median/p95/p99 where sufficient, CPU/wall time, memory/allocations/native PSS, bytes copied, queue depth, connection accepts/TLS handshakes, retry amplification, cleanup and APK/native size by ABI. Propose >=30 randomized independent repeats per cell with confidence intervals, more for tails, JVM warmup and thermal conditions recorded. Separate allocation profiler overhead. FFI coarse batch vs row-by-row only after adapter exists. Acceptance: semantic/security parity mandatory; measured same-workload p95 and peak memory non-regression proposed, numerical budgets set only after baseline/noise and owner tradeoff. G3 actual device separate. L3 domain benchmarks not L6 benchmarks.

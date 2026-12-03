# L6 — Technology evaluation

**PRELIMINARY — incomplete discovery; NOT approved for implementation.** Pinned baseline `e7991547704da5b36670b69fe5a19a8769a58c9d`. No production changes, dependencies, builds, tests, or benchmarks performed. Full independent audit/skill evidence and exhaustive two-pass source inspection remain outstanding. All choices below are proposals unless explicitly identified as approved.

| Area | Candidate vs alternative | Recommendation / tradeoff | Evidence pending |
|---|---|---|---|
| HTTP | Reqwest async vs Hyper+custom connector vs platform OkHttp | Reqwest first experiment, pooled client and feature minimization; Hyper more control/engineering; platform trust but JNI and Kotlin dependency | actual Android cross-build, CPU/PSS/binary, features, redirect/DNS |
| Runtime | Tokio current-thread vs bounded multithread vs platform executor | single L7-owned runtime, evaluate worker counts; no per-request runtime | initialization, memory, cancellation |
| TLS | Rustls platform verifier vs bundled WebPKI vs platform OkHttp/Conscrypt | platform verifier candidate; bundled roots diverge from Android; platform bridge cost; never disable verification | API28/ABI/crypto build, CA behavior, setup JNI |
| JSON | Serde/serde_json visitor vs buffered Vec vs simd-json | typed DTOs, streaming large arrays; bounded small objects; no SIMD dependency without evidence | allocations, parse speed, depth/ledger |
| URL | url vs custom parser | use maintained parser plus strict policy and actual peer control | IDNA/encoding/address cases |
| Error | std enum vs thiserror | std enum first; no raw error chains; derive only if clarity warrants | footprint/redaction |
| Cancel | tokio-util CancellationToken vs watch channel | token first, cooperative worker checkpoints and join | races and cleanup |
| LAN server | Hyper HTTP/1 vs Axum vs temporary Kotlin server | compare minimal Hyper/Axum; avoid hand-rolled HTTP; D02/D07 gate | request framing, binary, lifecycle |
| Mock | Wiremock vs httpmock + raw TCP | one dev-only mock; raw fixtures for malformed frames | source/license and tests |
| Observability | typed counters vs tracing | typed redacted events first; tracing optional | overhead/cardinality |
| Property | Proptest vs deterministic generators | dev-only Proptest, retain deterministic tests | tool audit |
| Fuzz | cargo-fuzz vs AFL | cargo-fuzz host/nightly | seed/resource limits |
| Mutation | cargo-mutants vs targeted manual | both critical oracles and dev-only tool | equivalent mutants/CI |
| Benchmark | Criterion vs std harness | compare Criterion to L3-style reproducible harness | host/device repeatability |
| Auditing | cargo-audit/cargo-deny | pinned CI tooling, license/source/advisories/SBOM | resolved dependency lock |
 
Official documentary sources: [Reqwest builder](https://docs.rs/reqwest/latest/reqwest/struct.ClientBuilder.html), [CancellationToken](https://docs.rs/tokio-util/latest/tokio_util/sync/struct.CancellationToken.html), [Serde end](https://docs.rs/serde_json/latest/serde_json/struct.Deserializer.html), [Rust Android targets](https://doc.rust-lang.org/rustc/platform-support/android.html), [Android ABIs](https://developer.android.com/ndk/guides/abis), [platform verifier](https://docs.rs/rustls-platform-verifier/latest/rustls_platform_verifier/), [Android network config](https://developer.android.com/privacy-and-security/security-config), [RFC9110](https://www.rfc-editor.org/rfc/rfc9110.html), [RustSec](https://rustsec.org/). Capability docs do not establish actual Android compatibility, performance, maintenance, licensing, vulnerability history or transitive count of resolved dependencies. These require pinned experiment and audit. No production dependencies added.
 
Legacy minSdk28,target/compile36, Java17 CI; actual required ABI/NDK not verified. Candidate aarch64-linux-android (arm64-v8a), armv7-linux-androideabi (armeabi-v7a), x86_64-linux-android emulator, i686 only if justified. Preserve API28; choose pinned compatible NDK, inspect ELF dependencies and 16KiB page support where applicable. Existing system CA only XML, cleartext true; native Rust may not inherit XML. Measure and verify actual device later. No baseline measured; source limits in Verification Plan. No approved numeric performance thresholds.

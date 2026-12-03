# L6 — Skills and references register

**PRELIMINARY — incomplete discovery; NOT approved for implementation.** Pinned baseline `e7991547704da5b36670b69fe5a19a8769a58c9d`. No production changes, dependencies, builds, tests, or benchmarks performed. Full independent audit/skill evidence and exhaustive two-pass source inspection remain outstanding. All choices below are proposals unless explicitly identified as approved.

No external executable skill installed or executed. Full previously evaluated L3 register unavailable; reuse retrieved audit methodology (adversarial fixtures, allocation, mutation/fuzz, traceability), not claim prior approval. Documentary screening only; before executing skills inspect maintainer, source/revision, instructions/scripts, permissions/network/filesystem, locks, license, maintenance and security. No fabricated NVIDIA evaluation score.
 
| Reference | Maintainer/source | Screening / contribution |
|---|---|---|
| Rust API guidelines/book | Rust project | candidate architecture/API ownership; full fetch pending |
| [Reqwest](https://docs.rs/reqwest/latest/reqwest/struct.ClientBuilder.html) | Reqwest maintainers | retrieved API, pooling/timeout/redirect |
| [CancellationToken](https://docs.rs/tokio-util/latest/tokio_util/sync/struct.CancellationToken.html) | Tokio project | retrieved cancellation docs |
| [RFC9110](https://www.rfc-editor.org/rfc/rfc9110.html), [RFC9112](https://www.rfc-editor.org/rfc/rfc9112.html), [RFC8446](https://www.rfc-editor.org/info/rfc8446/) | IETF | HTTP/TLS semantics, framing, retries |
| [OWASP SSRF](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html) | OWASP | retrieved destination and redirect guidance |
| [Serde JSON](https://docs.rs/serde_json/latest/serde_json/struct.Deserializer.html) | Serde maintainers | retrieved exact JSON end |
| [TMDB movie](https://developer.themoviedb.org/reference/search-movie), [TV](https://developer.themoviedb.org/reference/search-tv), [auth](https://developer.themoviedb.org/docs/authentication-application), [limits](https://developer.themoviedb.org/docs/rate-limiting) | TMDB | retrieved provider API evidence; Xtream fixture variants needed |
| OpenSubtitles official API portal | OpenSubtitles | access failed; terms/auth/quota not verified |
| [Android NDK ABI](https://developer.android.com/ndk/guides/abis), [JNI](https://developer.android.com/ndk/guides/jni-tips), [Rust Android](https://doc.rust-lang.org/rustc/platform-support/android.html) | Google/Rust | retrieved cross-compile, ABI, copy minimization |
| [Keystore](https://developer.android.com/privacy-and-security/keystore), [network security](https://developer.android.com/privacy-and-security/security-config) | Google | retrieved platform security |
| [Platform verifier](https://docs.rs/rustls-platform-verifier/latest/rustls_platform_verifier/) | Rustls project | retrieved capability; Android build pending |
| [Proptest](https://proptest-rs.github.io/proptest/) | Proptest maintainers | retrieved docs; property tests candidate |
| [Fuzz Book](https://rust-fuzz.github.io/book/) | rust-fuzz | retrieved docs; coverage-guided fuzz candidate |
| [cargo-mutants](https://mutants.rs/) | cargo-mutants | retrieved docs; mutation candidate |
| [Criterion](https://bheisler.github.io/criterion.rs/book/) | Criterion maintainers | retrieved benchmark methods |
| [RustSec](https://rustsec.org/) | RustSec ecosystem | retrieved advisory/tool guidance |
| [L3 verification](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/rust/domain/VERIFICATION.md) / [traceability](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/rust/domain/TRACEABILITY.md) | OH repository | partial recovery; reuse approved domain rules and negative tests |
| Wiremock/httpmock/Hyper/Axum, cargo-deny | respective maintainers | candidate, executable source and pin review pending |
 
0 fully evaluated executable skills; 0 installed or run. References selected for documentary relevance, no claim approved dependency versions or security/maintenance audit. Full prior skill register, source inspection and exact tool pins are blockers to complete skill requirement.

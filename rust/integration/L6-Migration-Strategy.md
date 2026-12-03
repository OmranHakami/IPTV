# L6 — Migration strategy

**PRELIMINARY — incomplete discovery; NOT approved for implementation.** Pinned baseline `e7991547704da5b36670b69fe5a19a8769a58c9d`. No production changes, dependencies, builds, tests, or benchmarks performed. Full independent audit/skill evidence and exhaustive two-pass source inspection remain outstanding. All choices below are proposals unless explicitly identified as approved.

Preserve legacy Kotlin. No JNI/Gradle/adapters during discovery. README fresh-install-only release policy, but within current install retain account, usable catalogs, favorites/progress on refresh failures. minSdk28, target/compile36, ABIs/NDK D03. L7 owns runtime, trust/cleartext, Keystore, JNI/native handles, media/artwork network; L4 orchestration; L5 stage/promote, L2 lifecycle and navigation.
 
1. Resolve product/security decisions, finish discovery and independent approval; after explicit authorization implement host-only L6, G1 fixtures and selected ABI cross-build, no production Android changes.
2. L5 then L4 per approved sequence: account isolation/deletion, transactional staging, atomic promotion and cancellation/generation. Keep native data in Rust; no entire catalog crossing JNI.
3. L7 platform adapters: one runtime, native opaque handles, explicit cancellation/terminal envelope, bounded callbacks, no network on UI thread. Credential lease from Keystore, narrow transient media URL handoff only. Test-only emulator loader, TLS parity/cleartext/ABI; no claims before adapters exist. Coarse-grained FFI minimizes copies; measure rather than assume. [JNI guidance](https://developer.android.com/ndk/guides/jni-tips).
4. L2 then L1: one vertical slice auth + staged catalog + playback reference with legacy UI; single writer, isolated test staging. Expand independent scopes, metadata/subtitle if approved, pairing only D02. Compare semantic parity and measured resources. Keep legacy controlled fallback until gates.
5. G3 physical TCL, real LAN/authorized provider, prolonged stability and media/persistence; remove legacy only after acceptance.
 
Rollback: select whole slice before writes, never dual writers, no silent doubled provider traffic, cancel/join tasks, discard staged records, keep usable current cache. If schemas incompatible, no live rollback without approved recovery; fresh install may require manual setup per existing release policy. Record decision/gate/version. CF-01/03/04/05 later-layer verification. No authorization to begin later implementation.

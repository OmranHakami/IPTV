# Build and historical evidence

### [android-ci.yml](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/.github/workflows/android-ci.yml)

Build workflow targets main and manual dispatch. Android JVM/unit, lint and build tasks cannot establish device behavior.


### [README.md](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/README.md)

Product scope includes local pairing and current/next EPG when available. No EPG fetch implementation appears among the baseline gateway operations. Keep the endpoint decision open.

Source index (symbol@line): `with@96`, `language@101`.

### [build.gradle.kts](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/build.gradle.kts)

App targets SDK 36, min 28. OkHttp 4.12, Moshi 1.15.2, Coil 2.7, Room 2.8.3 and Media3 1.10 are separate integration surfaces. TMDB key is compiled into BuildConfig. No Android native build block.


### [proguard-rules.pro](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/proguard-rules.pro)

Keep rule covers remote classes; Conscrypt warnings suppressed. Neither statement verifies JNI symbol retention.

Source index (symbol@line): `com@1`.

### [AndroidManifest.xml](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/main/AndroidManifest.xml)

Internet and network-state permissions, leanback required, no touchscreen required; platform context for LAN access.


### [build.gradle.kts](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/build.gradle.kts)

Root plugin versions pin AGP 8.9.1 and Kotlin 2.1.20.


### [gradle.properties](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/gradle.properties)

AndroidX and JVM heap settings describe build host, not TV memory budget.


### [gradle-daemon-jvm.properties](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/gradle/gradle-daemon-jvm.properties)

Daemon JVM properties select host toolchain downloads. Host architecture entries do not define APK ABIs.


### [gradle-wrapper.properties](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/gradle/wrapper/gradle-wrapper.properties)

Wrapper pins Gradle 8.14.6. Does not pin an NDK.


### [local.properties.example](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/local.properties.example)

Template documents local SDK/configuration. Do not derive production secret values from it.


### [Cargo.lock](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/rust/domain/Cargo.lock)

Lockfile lists only oh-domain. No transport dependency graph to inherit.


### [Cargo.toml](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/rust/domain/Cargo.toml)

Rust 2021 library, no dependencies declared. Keep Android and protocol crates outside L3.


### [Domain-Layer.md](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/rust/domain/Domain-Layer.md)

L3 specification documents identity, state and policy boundaries. Bind adapters to implementation signatures in the caller inventory.

Source index (symbol@line): `calendar_date@335`, `display@336`, `from@337`, `accepts@338`, `matched@339`, `supplied@340`, `new@341`, `match_inputs@342`, `refresh@343`, `attach@344`, `record@345`, `entries@346`, `remove_account@347`, `name@353`.

### [TRACEABILITY.md](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/rust/domain/TRACEABILITY.md)

Maps domain requirements to implementation and verification. Trace L6-specific evidence separately.


### [VERIFICATION.md](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/rust/domain/VERIFICATION.md)

Historical verification record. Its outcomes apply to L3 only.

Source index (symbol@line): `or@20`.

### [PERFORMANCE.md](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/rust/domain/verification/PERFORMANCE.md)

Paired domain benchmark protocol with warmups, sample counts and percentile method. No end-to-end network latency or Android memory measurement.


### [benchmark-samples.csv](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/rust/domain/verification/benchmark-samples.csv)

CSV contains version/suite/size/metric/sample_ns domain observations. No transport experiment.


### [reviewer-fixtures.patch](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/rust/domain/verification/reviewer-fixtures.patch)

Fixture patch adapts historical reviewer assertions to corrected domain APIs. Read as a patch, not a production test target.

Source index (symbol@line): `metadata_scope_and_stale_match_inputs@5`, `recent_searches_instance_isolation@23`, `invalid_tmdb_date_must_fall_back_to_provider@59`.

### [settings.gradle.kts](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/settings.gradle.kts)

Gradle includes :app. No native integration module is declared.


### [verify.ps1](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/verify.ps1)

Windows verification invokes clean, unit tests, lint and debug assembly. No connected device validation.


## Independent review snapshot

The following reviewer blobs differ from or are absent in the production inventory. They identify historical oracles, fixtures and workflow entry points. Use the production snapshot for current domain contracts. Reviewer measurements concern L3 and cannot settle L6 technology choices.

| Pinned reviewer path | Locators in the retrieved content |
|---|---|
| [.github/workflows/l3-cycle01-advanced.yml](https://github.com/OmranHakami/IPTV/blob/5d22c8c605ce657a051e7266e240cf5e6c301c7a/.github/workflows/l3-cycle01-advanced.yml) | Assemble corrected crate@26, Crate-wide automated mutation campaign@40, Coverage-guided libFuzzer@56, Nightly branch coverage@91, Same-runner allocation and peak memory comparison@111 |
| [.github/workflows/l3-cycle01-coverage.yml](https://github.com/OmranHakami/IPTV/blob/5d22c8c605ce657a051e7266e240cf5e6c301c7a/.github/workflows/l3-cycle01-coverage.yml) | Pinned coverage and regression suite@18 |
| [.github/workflows/l3-cycle01-mutation-followup.yml](https://github.com/OmranHakami/IPTV/blob/5d22c8c605ce657a051e7266e240cf5e6c301c7a/.github/workflows/l3-cycle01-mutation-followup.yml) | Pinned coverage and regression suite@18 |
| [.github/workflows/l3-cycle01.yml](https://github.com/OmranHakami/IPTV/blob/5d22c8c605ce657a051e7266e240cf5e6c301c7a/.github/workflows/l3-cycle01.yml) | Original independent regression must fail on old implementation@78, Production gates at corrected commit@92, Same runner release comparison@101, Source coverage and uncovered lines@113, Preserve source identity@130 |
| [.github/workflows/l3-independent-review.yml](https://github.com/OmranHakami/IPTV/blob/5d22c8c605ce657a051e7266e240cf5e6c301c7a/.github/workflows/l3-independent-review.yml) | All targets including independent tests@58, Independent formatting and lint@61, Performance benchmarks@71, LLVM source coverage@76, Targeted mutation testing in disposable copies@97 |
| [review/l3-cycle01/adversarial.rs](https://github.com/OmranHakami/IPTV/blob/5d22c8c605ce657a051e7266e240cf5e6c301c7a/review/l3-cycle01/adversarial.rs) | freshness_state_machine_and_object_recreation@104, auth_authority_and_history_model@157, every_attempt_outcome_with_distinct_prior_states@192, pairing_linearization_orders_and_competing_threads@223, candidate_boundary_and_failed_attach_retains_enrichment@262 |
| [review/l3-cycle01/allocations.rs](https://github.com/OmranHakami/IPTV/blob/5d22c8c605ce657a051e7266e240cf5e6c301c7a/review/l3-cycle01/allocations.rs) | sample@15, row@16, candidate@17, details@18, main@19 |
| [review/l3-cycle01/fuzz.rs](https://github.com/OmranHakami/IPTV/blob/5d22c8c605ce657a051e7266e240cf5e6c301c7a/review/l3-cycle01/fuzz.rs) | #![no_main] |
| [review/reports/cycle01/benchmark-samples.csv](https://github.com/OmranHakami/IPTV/blob/5d22c8c605ce657a051e7266e240cf5e6c301c7a/review/reports/cycle01/benchmark-samples.csv) | version,round,suite,records,sample,search_ns,alternate_ns,recent_ns,favorite_ns,match_ns,lifecycle_ns@1 |
| [review/reports/cycle01/mutation-followup.rs](https://github.com/OmranHakami/IPTV/blob/5d22c8c605ce657a051e7266e240cf5e6c301c7a/review/reports/cycle01/mutation-followup.rs) | provider@11, candidate@19, channel_filter_rejects_wrong_account_kind_category@23, second_separator_and_year_length_rejection@37, unknown_year_and_empty_normalized_title@51 |
| [review/reports/cycle01/replay-mutations.py](https://github.com/OmranHakami/IPTV/blob/5d22c8c605ce657a051e7266e240cf5e6c301c7a/review/reports/cycle01/replay-mutations.py) | import pathlib, shutil, subprocess, tempfile |
| [review/reports/cycle01/suffix-boundaries.rs](https://github.com/OmranHakami/IPTV/blob/5d22c8c605ce657a051e7266e240cf5e6c301c7a/review/reports/cycle01/suffix-boundaries.rs) | suffix_and_year_rejection_paths@4 |
| [rust/domain/TRACEABILITY.md](https://github.com/OmranHakami/IPTV/blob/5d22c8c605ce657a051e7266e240cf5e6c301c7a/rust/domain/TRACEABILITY.md) | # L3 requirements traceability@1 |
| [rust/domain/VERIFICATION.md](https://github.com/OmranHakami/IPTV/blob/5d22c8c605ce657a051e7266e240cf5e6c301c7a/rust/domain/VERIFICATION.md) | # Rust domain implementation and verification@1 |
| [rust/domain/src/account.rs](https://github.com/OmranHakami/IPTV/blob/5d22c8c605ce657a051e7266e240cf5e6c301c7a/rust/domain/src/account.rs) | expiry@60, authenticated_at@63, latest@67, removal@77, available_id@87 |
| [rust/domain/src/catalog.rs](https://github.com/OmranHakami/IPTV/blob/5d22c8c605ce657a051e7266e240cf5e6c301c7a/rust/domain/src/catalog.rs) | identity@88, timestamp@94, vod_order@102, channel_order@107, episode_order@110 |
| [rust/domain/src/discovery.rs](https://github.com/OmranHakami/IPTV/blob/5d22c8c605ce657a051e7266e240cf5e6c301c7a/rust/domain/src/discovery.rs) | record@63, entries@72, preview@84, update@96, preview_for@101 |
| [rust/domain/src/lib.rs](https://github.com/OmranHakami/IPTV/blob/5d22c8c605ce657a051e7266e240cf5e6c301c7a/rust/domain/src/lib.rs) | #![forbid(unsafe_code)] |
| [rust/domain/src/metadata.rs](https://github.com/OmranHakami/IPTV/blob/5d22c8c605ce657a051e7266e240cf5e6c301c7a/rust/domain/src/metadata.rs) | provider@157, enrichment@160, refresh@163, attach@173, display@186 |
| [rust/domain/tests/domain.rs](https://github.com/OmranHakami/IPTV/blob/5d22c8c605ce657a051e7266e240cf5e6c301c7a/rust/domain/tests/domain.rs) | browse@353, ordering@383, focus_and_tracks@436, unique_accounts_and_opaque_ids@469, catalog_replacement_contract@476 |
| [rust/domain/tests/extended_review.rs](https://github.com/OmranHakami/IPTV/blob/5d22c8c605ce657a051e7266e240cf5e6c301c7a/rust/domain/tests/extended_review.rs) | metadata_scope_and_stale_match_inputs@133, recent_searches_instance_isolation@153, metadata_and_search_comparison@164, changed_then_restored_inputs_must_not_accept_old_match@220, invalid_tmdb_date_must_fall_back_to_provider@236 |
| [rust/domain/tests/independent_review.rs](https://github.com/OmranHakami/IPTV/blob/5d22c8c605ce657a051e7266e240cf5e6c301c7a/rust/domain/tests/independent_review.rs) | bounded_iterator_does_not_overconsume@115, account_isolation_and_large_catalog@131, matching_rejects_wrong_year_kind_and_ambiguity@154, pairing_repeated_contention@185, catalog_benchmark@210 |

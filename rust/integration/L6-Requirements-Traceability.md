# L6 — Requirements and traceability

**PRELIMINARY — incomplete discovery; NOT approved for implementation.** Pinned baseline `e7991547704da5b36670b69fe5a19a8769a58c9d`. No production changes, dependencies, builds, tests, or benchmarks performed. Full independent audit/skill evidence and exhaustive two-pass source inspection remain outstanding. All choices below are proposals unless explicitly identified as approved.

One primary function per preliminary requirement; additional shared functions are cross-cutting. Class A approved, D derived, O observed, P proposed, Q outstanding decision. P0 blocker, P1 required/conditional. Verification oracle and gate in Verification Plan. Function contracts in Integration-Layer.md. Requirement dependencies: transport/config/context/security gate all service operations; parser and staging gate catalog scope; metadata correlation gates enrichment; pairing security decision gates pairing; ABI/trust/migration gate Android; D06 gates subtitles. Later-layer tests are contract-only until adapters exist.

| ID | Classification | Priority | Owner | Source | Acceptance condition | Function | Tests |
|---|---|---|---|---|---|---|---|
| INT-001 | Previously approved | P0 | L6/L3 | Architecture §§3,6 | L6 imports L3 only; no reverse dependency or persistence/UI/player | F001 | T043, T055 |
| INT-002 | Derived | P0 | L6/L7 | R3; DOM-006/008 | Bind credentials to account, credential reference and provider origin; no ambient active account | F002 | T022, T029, T036 |
| INT-003 | Proposed engineering | P0 | L6 | §10; CF-02 | Immutable request/operation/account and correlation identity | F003 | T022, T023, T024, T036 |
| INT-004 | Proposed engineering | P0 | L6 | §7.1/10 | Reusable bounded client, pool and admission queue; no per-request runtime | F004 | T014, T032, T034, T054 |
| INT-005 | Proposed engineering | P0 | L6 | §7.1; RFC9110 | Finite connect, idle and total deadlines include queue, DNS, retries and parsing | F005 | T014, T015, T018, T019, T020, T032 |
| INT-006 | Proposed engineering | P0 | L6 | §7.1; RFC9110 | Retry only safe transient reads before staged output; bounded budget | F006 | T016, T017, T019, T040 |
| INT-007 | Derived | P0 | L6/L4 | §10; CF-03 | Cancellation through queue, I/O, parser, sink; no success if cancel wins | F007 | T020, T021, T023, T032, T051 |
| INT-008 | Derived | P0 | L6/L7 | R3; §12 | TLS verification never disabled; no downgrade or unapproved CA | F008 | T026, T028, T042 |
| INT-009 | Derived | P0 | L6/L7 | R3; §12 | Strict URL validation and actual-peer destination checks, including DNS and private classes | F009 | T025, T026, T028, T049 |
| INT-010 | Derived | P0 | L6/L7 | R3; README | No secrets forwarded on cross-origin redirects | F010 | T025, T026, T027 |
| INT-011 | Derived | P0 | L6/L7 | R3; README | Sensitive values never persisted/logged; typed event fields | F011 | T029, T045 |
| INT-012 | Previously approved | P0 | L6/L3 | DOM-003/004/057/058; R2 | Parse provider authentication and preserve expiry/status; L3 decides acceptance | F012 | T001, T002, T003, T004, T011 |
| INT-013 | Derived | P0 | L6 | §11 | Exact JSON root and complete HTTP framing; malformed/HTML/truncated/oversized distinct | F013 | T006, T007, T008, T010, T035 |
| INT-014 | Previously approved | P0 | L6/L3 | DOM-009–013; README | Three catalogs, typed scope and account-specific identities | F014 | T005, T008, T009, T011, T013, T022, T051 |
| INT-015 | Previously approved | P0 | L6/L3 | DOM-012; README | Three separate category namespaces | F015 | T005, T011, T013, T022, T051 |
| INT-016 | Proposed engineering | P0 | L6 | CF-03; §11 | Never skip malformed identity/duplicate/conflict to yield successful partial or empty | F016 | T005, T006, T008, T009, T010, T011, T012, T013, T021, T033, T035, T051, T056 |
| INT-017 | Derived | P0 | L6 | DOM-010/013; §11 | Preserve opaque IDs, leading zeros, exact type/range | F017 | T011, T012, T013, T056 |
| INT-018 | Derived | P0 | L6 | DOM-013; §7.4 | Series info and seasons/episodes preserve parent identity | F018 | T005, T008, T011, T012, T013 |
| INT-019 | Derived | P0 | L6/L7 | DOM-018; README | Resolve live/movie/episode resource without player or stored URL | F019 | T025, T027, T029, T036, T044 |
| INT-020 | Previously approved | P0 | L6/L3 | DOM-019–024/065; CF-02 | Movie and TV search candidates, no match decision | F020 | T024, T037, T052 |
| INT-021 | Derived | P0 | L6/L3 | CF-02/R5 | Exact TMDB response identity and metadata separation | F021 | T011, T024, T037, T052 |
| INT-022 | Derived | P1 | L6/L7 | DOM-068/069; README | Retrieve trailer metadata; timer/selection/playback outside L6 | F022 | T024, T037, T044 |
| INT-023 | Derived | P1 | L6/L7 | README; §7.6 | Safe artwork references, no rendering | F023 | T025, T026, T049, T053 |
| INT-024 | Previously approved | P0 | L6/L7 | DOM-059/060; README | Local port 8765, five-minute one-time session and no cloud | F024 | T030, T038, T039, T050 |
| INT-025 | Derived | P0 | L6/L7 | R6; §7.8 | Bound pairing HTTP connections/headers/body/time, strict Host/Origin/path/framing | F025 | T031, T038, T039, T050 |
| INT-026 | Derived | P0 | L6/L3 | R6; DOM-059/060 | Atomic single acceptance and replay prevention | F026 | T030, T031, T038, T039 |
| INT-027 | Derived | P0 | L6/L7 | R6; CF-05 | Session lifecycle cleanup and one consumer | F027 | T020, T030, T032, T038 |
| INT-028 | Proposed engineering | P0 | L6 | §12/14 | Bound all work and safe resource counters | F028 | T010, T032, T033, T034, T045, T054 |
| INT-029 | Derived | P0 | L6/L4/L5 | CF-01/03/04; DOM-029 | Stage-only interface and unforgeable completion; no replacement in L6 | F029 | T005, T009, T023, T048, T051, T052 |
| INT-030 | Confirmed existing behavior | P1 | L6 | OpenSubtitlesGateway; README | Existing optional subtitle search, user API key, Arabic/English movie lookup | F030 | T040 |
| INT-031 | Outstanding decision | P1 | Owner/L6/L7 | D06 | Approve actual subtitle auth/terms/quota/format before enabling | F031 | T040 |
| INT-032 | Derived | P1 | L6/L7 | §7.7; §12 | Bound subtitle retrieval; no API key to download link or file cache in L6 | F032 | T025, T027, T040 |
| INT-033 | Outstanding decision | P0 | Owner/L6/L7 | D01/D10 | Approve HTTP-only and private provider policy | F033 | T025, T026, T049 |
| INT-034 | Outstanding decision | P0 | Owner/L6/L7 | D02 | Resolve pairing authenticated-channel conflict | F034 | T030, T038, T039 |
| INT-035 | Outstanding decision | P0 | Owner/L6/L7 | D03/D09 | Approve ABI/NDK and TLS trust strategy with build evidence | F035 | T036, T041, T042 |
| INT-036 | Outstanding decision | P0 | Owner/L6/L4 | D04/D05/D08 | Approve parser strategy, measured limits, retry and supported variations | F036 | T010, T012, T013, T015, T019, T033, T056 |
| INT-037 | Outstanding decision | P0 | Owner/L2/L4/L7 | D07 | Approve staged migration with rollback | F037 | T032, T047, T054 |
| INT-038 | Outstanding decision | P1 | Owner/L6/L7 | D11/D12/D13 | Approve EPG/movie-detail/direct-source/artwork scope; no new functionality silently | F038 | T025, T044, T053, T056 |
| INT-039 | Proposed engineering | P0 | L6 | §19/20 | Independent G1/G2/G3 verification and dependency audit | F039 | T006, T014, T016, T019, T029, T041, T043, T046, T055 |
| INT-040 | Proposed engineering | P1 | L6/L7 | §14 | Measure Kotlin baseline vs Rust; establish thresholds from evidence | F040 | T011, T012, T033, T034, T052, T054 |
| INT-041 | Derived | P0 | L6/L3/L4 | CF-02/R5 | Retain exact originating metadata generation and terminal identity | F041 | T020, T023, T024, T037 |
| INT-042 | Derived | P0 | L6/L7 | R6; DOM-059 | Session lookup and bounded single submission retrieval | F042 | T020, T030, T031, T038, T039 |
| INT-043 | Derived | P0 | L6/L3 | R2; §7.2 | Separate wire validation from L3 account interpretation | F043 | T001, T002, T003, T004, T006, T011, T012 |

## Reverse mapping
| Test | Requirements (and corresponding primary functions) |
|---|---|
| T001 | INT-012 / F012, INT-043 / F043 |
| T002 | INT-012 / F012, INT-043 / F043 |
| T003 | INT-012 / F012, INT-043 / F043 |
| T004 | INT-012 / F012, INT-043 / F043 |
| T005 | INT-014 / F014, INT-015 / F015, INT-016 / F016, INT-018 / F018, INT-029 / F029 |
| T006 | INT-013 / F013, INT-016 / F016, INT-039 / F039, INT-043 / F043 |
| T007 | INT-013 / F013 |
| T008 | INT-013 / F013, INT-014 / F014, INT-016 / F016, INT-018 / F018 |
| T009 | INT-014 / F014, INT-016 / F016, INT-029 / F029 |
| T010 | INT-013 / F013, INT-016 / F016, INT-028 / F028, INT-036 / F036 |
| T011 | INT-012 / F012, INT-014 / F014, INT-015 / F015, INT-016 / F016, INT-017 / F017, INT-018 / F018, INT-021 / F021, INT-040 / F040, INT-043 / F043 |
| T012 | INT-016 / F016, INT-017 / F017, INT-018 / F018, INT-036 / F036, INT-040 / F040, INT-043 / F043 |
| T013 | INT-014 / F014, INT-015 / F015, INT-016 / F016, INT-017 / F017, INT-018 / F018, INT-036 / F036 |
| T014 | INT-004 / F004, INT-005 / F005, INT-039 / F039 |
| T015 | INT-005 / F005, INT-036 / F036 |
| T016 | INT-006 / F006, INT-039 / F039 |
| T017 | INT-006 / F006 |
| T018 | INT-005 / F005 |
| T019 | INT-005 / F005, INT-006 / F006, INT-036 / F036, INT-039 / F039 |
| T020 | INT-005 / F005, INT-007 / F007, INT-027 / F027, INT-041 / F041, INT-042 / F042 |
| T021 | INT-007 / F007, INT-016 / F016 |
| T022 | INT-002 / F002, INT-003 / F003, INT-014 / F014, INT-015 / F015 |
| T023 | INT-003 / F003, INT-007 / F007, INT-029 / F029, INT-041 / F041 |
| T024 | INT-003 / F003, INT-020 / F020, INT-021 / F021, INT-022 / F022, INT-041 / F041 |
| T025 | INT-009 / F009, INT-010 / F010, INT-019 / F019, INT-023 / F023, INT-032 / F032, INT-033 / F033, INT-038 / F038 |
| T026 | INT-008 / F008, INT-009 / F009, INT-010 / F010, INT-023 / F023, INT-033 / F033 |
| T027 | INT-010 / F010, INT-019 / F019, INT-032 / F032 |
| T028 | INT-008 / F008, INT-009 / F009 |
| T029 | INT-002 / F002, INT-011 / F011, INT-019 / F019, INT-039 / F039 |
| T030 | INT-024 / F024, INT-026 / F026, INT-027 / F027, INT-034 / F034, INT-042 / F042 |
| T031 | INT-025 / F025, INT-026 / F026, INT-042 / F042 |
| T032 | INT-004 / F004, INT-005 / F005, INT-007 / F007, INT-027 / F027, INT-028 / F028, INT-037 / F037 |
| T033 | INT-016 / F016, INT-028 / F028, INT-036 / F036, INT-040 / F040 |
| T034 | INT-004 / F004, INT-028 / F028, INT-040 / F040 |
| T035 | INT-013 / F013, INT-016 / F016 |
| T036 | INT-002 / F002, INT-003 / F003, INT-019 / F019, INT-035 / F035 |
| T037 | INT-020 / F020, INT-021 / F021, INT-022 / F022, INT-041 / F041 |
| T038 | INT-024 / F024, INT-025 / F025, INT-026 / F026, INT-027 / F027, INT-034 / F034, INT-042 / F042 |
| T039 | INT-024 / F024, INT-025 / F025, INT-026 / F026, INT-034 / F034, INT-042 / F042 |
| T040 | INT-006 / F006, INT-030 / F030, INT-031 / F031, INT-032 / F032 |
| T041 | INT-035 / F035, INT-039 / F039 |
| T042 | INT-008 / F008, INT-035 / F035 |
| T043 | INT-001 / F001, INT-039 / F039 |
| T044 | INT-019 / F019, INT-022 / F022, INT-038 / F038 |
| T045 | INT-011 / F011, INT-028 / F028 |
| T046 | INT-039 / F039 |
| T047 | INT-037 / F037 |
| T048 | INT-029 / F029 |
| T049 | INT-009 / F009, INT-023 / F023, INT-033 / F033 |
| T050 | INT-024 / F024, INT-025 / F025 |
| T051 | INT-007 / F007, INT-014 / F014, INT-015 / F015, INT-016 / F016, INT-029 / F029 |
| T052 | INT-020 / F020, INT-021 / F021, INT-029 / F029, INT-040 / F040 |
| T053 | INT-023 / F023, INT-038 / F038 |
| T054 | INT-004 / F004, INT-028 / F028, INT-037 / F037, INT-040 / F040 |
| T055 | INT-001 / F001, INT-039 / F039 |
| T056 | INT-016 / F016, INT-017 / F017, INT-036 / F036, INT-038 / F038 |
 
Counts: 43 requirements and 43 primary function/interface proposals; 56 planned tests. Previously approved 6; Derived 21; Proposed engineering 8; Confirmed existing behavior 1; Outstanding decision 7. No claim exhaustive internal function inventory; exact dependency mapping and remaining source equivalents require full review.

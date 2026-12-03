# L6 repository discovery report

**WP01 complete for the pinned production baseline. Overall L6 verdict remains HOLD.**

Production commit `e7991547704da5b36670b69fe5a19a8769a58c9d` resolves to tree `50d0803c1a776fc11c93f151b5559b278e43ac2b`. The recursive tree returned by commit and the tree returned by tree ID agree. The complete inventory lists 112 files. Both source passes covered 98 relevant files. The other 14 are explicitly classified assets, UI resource values, wrapper boilerplate or ignore files. The 98 retrieved UTF-8 bodies were independently hashed using Git's blob format and all matched their tree entries. Review-branch material is counted separately.

| Inspection evidence | Scope |
|---|---|
| [Baseline inventory](WP01-Baseline-Inventory.md) | Classification, path and blob ID for all 112 files |
| [Protocols](WP01-Protocols.md) | 19 files covering service functions, LAN assets, credentials and network policy |
| [Callers and ownership](WP01-Callers-and-Ownership.md) | 28 files covering Kotlin callers, storage, UI and Rust domain authority |
| [Test evidence](WP01-Test-Evidence.md) | 31 baseline test files covering contract examples, assertions and limits |
| [Build and prior evidence](WP01-Build-and-Prior-Evidence.md) | 20 baseline files plus 22 distinct reviewer blobs at `5d22c8c605ce657a051e7266e240cf5e6c301c7a` |

The first pass located functions, payloads, dependencies and consumers. The second traced correctness and failure semantics across those boundaries. These are static conclusions. No runtime measurements or test runs were made in WP01.

## Corrections and integration consequences

| Evidence | Conclusion | Design responsibility |
|---|---|---|
| [Scope transaction](../../app/src/main/java/com/oh/tv/data/OhRepository.kt#L116-L144), [row parser](../../app/src/main/java/com/oh/tv/data/remote/StreamingArrayParser.kt#L14-L29), [catalog rollback test](../../app/src/androidTest/java/com/oh/tv/data/CatalogSyncTest.kt#L116-L162) | Exceptions roll back the entire scope. A row skipped without an exception can still lead to a successful empty replacement. Category and item reads share the transaction. | L6 must distinguish validated empty from rejected input. L4/L5 commit only a validated scope. |
| [Movie completion](../../app/src/main/java/com/oh/tv/data/OhRepository.kt#L315-L336), [series completion](../../app/src/main/java/com/oh/tv/data/OhRepository.kt#L340-L357) | Movies re-read and check match inputs inside a transaction. Series TMDB completion falls back to the originally captured item when the row is missing, then upserts. A late response can restore a deleted row or attach metadata to changed inputs. Episode-detail rollback tests exercise a different function. | L6 validates response IDs. L3/L4/L5 verify match generation, account lifetime and current row at commit. |
| [Pairing consumer](../../app/src/main/java/com/oh/tv/ui/OhViewModel.kt#L236-L259), [server](../../app/src/main/java/com/oh/tv/data/remote/LocalPairingServer.kt#L155-L171), [L3 acceptance](../domain/src/pairing.rs#L33-L49) | Draining a queue releases capacity before the UI stops the listener. A second accepted enqueue is possible. This source path does not establish a second account connection. | Use shared L3 single-consumption state and a monotonic clock. L7 owns listener and keys. |
| [Auth mapping](../../app/src/main/java/com/oh/tv/data/remote/XtreamGateway.kt#L24-L49) | Missing or unparseable auth maps to invalid credentials. Other decoding exceptions can surface as network failures. | L6 preserves wire, transport and explicit provider rejection as separate outcomes for L3. |
| [Bounded subtitle read](../../app/src/main/java/com/oh/tv/data/remote/OpenSubtitlesGateway.kt#L67-L115), [catalog batch test](../../app/src/test/java/com/oh/tv/data/remote/StreamingArrayParserTest.kt#L10-L35) | Subtitle downloads enforce actual byte length. Catalog batching bounds accepted rows per callback, but materializes each row and has no corresponding per-row byte bound. | Size and cancellation verification must cover a single large record as well as a large record count. |

The existing endpoint matrix and preliminary audit trail follow. The historical tracker records what had been inspected at the preliminary commit. Current inspection coverage is recorded in the five documents above. Dependency selection, experiments, independent L6 review and implementation authorization remain outside this WP01 verdict.

## Evidence and scope
main equals pinned merge, zero changes since merge, approved implementation comparison zero files; merge tree 50d0803c1a776fc11c93f151b5559b278e43ac2b. [PR63](https://github.com/OmranHakami/IPTV/pull/63), [merge evidence](https://github.com/OmranHakami/IPTV/pull/63#issuecomment-7210178099), [comparison](https://github.com/OmranHakami/IPTV/compare/b660f685e21f014fe50d475fb6fe7d12f16d5cab...e7991547704da5b36670b69fe5a19a8769a58c9d). Branch search no matches; isolated branch created from baseline. Independent review SHA 5d22c8c605ce657a051e7266e240cf5e6c301c7a tree accessible, contains test sources, workflows, fuzz, allocation, benchmark/mutation artifacts. Review-branch VERIFICATION.md retrieved; full original report bundle and skill register not recovered. [L3 main verification](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/rust/domain/VERIFICATION.md), [spec](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/rust/domain/Domain-Layer.md), [review tree](https://github.com/OmranHakami/IPTV/tree/5d22c8c605ce657a051e7266e240cf5e6c301c7a). Prior CI results are historical; not rerun.
 
## Existing integrations
Source prefix app/src/main/java/com/oh/tv/. GET unless specified. Xtream schema is legacy observed, not universal standard. Default OkHttp pool/redirect behavior not overridden in shown constructors; exact defaults and cancellation require pinned tests. Blocking execute inside Dispatchers.IO, no explicit call.cancel hook observed; runCatching in some paths. No measured resource use.
 
| Service/function | Endpoint/auth/parameters | Response mapping | Limits/error/notes |
|---|---|---|---|
| XtreamGateway.authenticate | base/player_api.php?username&password; Accept JSON, UA OH-TV/0.3.1 | user_info.auth/status/exp_date/allowed_output_formats; Active accepted | 12s connect,90s read,total disabled,retryOnConnectionFailure; false default; generic errors |
| openArray + syncCategories | same + get_live_categories/get_vod_categories/get_series_categories | category_id/name, kind and account, order | batch300, invalid rows skipped; response closed by caller |
| syncLiveChannels | action=get_live_streams | stream_id,category_id,num,name,stream_icon,epg_channel_id,tv_archive | stale generation delete; optional coercions |
| syncMovies | action=get_vod_streams | stream_id/name/container_extension/stream_icon/rating/added/category_id/tmdb_id/release_date/releaseDate/year | stale delete; old enrichment retained if same inputs |
| syncSeries | action=get_series | series_id/name/cover/rating/last_modified/category_id/tmdb_id/plot/releaseDate | old metadata copied without freshness check |
| seriesInfo/parseSeriesEpisodes | get_series_info&series_id | info.plot/releaseDate/genre, episodes map per season; id/episode_num/season/title/container_extension/info.plot/duration/movie_image | buffered object; malformed episodes rejected; transaction in repository |
| PlaybackUrlFactory | /live,/movie,/series/{user}/{password}/{id}.{ext} | transient secret URL; live m3u8, movie/episode mp4 fallback | no direct_source observed, Media3 network L7 |
| TmdbGateway.matchMovie | api.themoviedb.org/3/search/movie?api_key&query&primary_release_year | results id/title/original_title/release_date,total_pages; unique match; multipage rejected | 20s; fallback after movie 404, no TV search observed |
| movie/series/details | /3/movie or tv/{id}?api_key&language=en-US | id,title/name,dates,overview,runtime,rating,count,genres,poster/backdrop,imdb_id | 20s; missing ID replaced with request; no exact ID check |
| TmdbTrailerGateway.trailerKey | /3/movie or tv/{id}/videos?api_key&language=en-US | YouTube Trailer site/type/official/key, 11 chars | 10s; failure and no match both null |
| Artwork/trailer rendering | image.tmdb.org/t/p/{size}{path}; provider artwork; youtube-nocookie.com/embed/{key} | Coil / WebView | L7 actual rendering/network, URL policy needed |
| OpenSubtitlesGateway.search | api.opensubtitles.com/api/v1/subtitles?languages=ar,en + imdb_id/tmdb_id/query/year; Api-Key, UA OH-IPTV/0.3.1 | data.attributes.files first file_id, language/release | 20s; user API key; movie fallback via matcher; cache32/5min belongs later |
| download | POST /api/v1/download JSON file_id + Api-Key; GET returned link without key | HTTPS opensubtitles.com or subdomain initial host check; bytes .srt AtomicFile cache | 20s; content length + bounded 2MB read; no explicit redirect override; quota/auth/terms unknown |
| LocalPairingServer | HTTP :8765 GET /,/brand.png,/link.css,/link.js,/session?code; POST /submit code,chunks | 6-char code, 5min, modulus/exponent, 1–16 chunks 300–400 chars, 202/400/404/409 | 8 clients,8s idle,16KiB headers,32KiB body, exact length; wildcard bind, wall clock, RSA PKCS1 v1.5 via HTTP JS |
| CredentialVault / SubtitleCredentialStore | no endpoint | AndroidKeyStore AES-GCM | L7 secure persistence; account binding review needed |
| EPG/movie detail | README current/next EPG when available; movie catalog metadata | epg ID only observed; no separate endpoint found in inspected gateways | D11 scope, no new endpoint authorization |
 
## Historical tracker from the preliminary design commit
P1 = functional excerpts or source; P2 = second full retrieval with boundary/security review where noted. Not every file reviewed twice. Paths relative to app/src/main/java/com/oh/tv/ except explicit. Links to source are pinned; tests listed but not inspected/executed.
 
| File | Functions | First pass | Second pass / dependencies | Status |
|---|---|---|---|---|
| data/remote/XtreamGateway.kt | authenticate/openArray/seriesInfo/execute/coercions | auth/catalog/details | full source, timeout, credentials, Moshi/OkHttp | P1+P2 |
| data/remote/StreamingArrayParser.kt | forEachBatchSuspending | batch300 | full, skip invalid rows/no explicit end check | P1+P2 |
| data/remote/UrlTools.kt | normalize/live/movie/episode/media/redact | URLs | full, defaults and redaction limits | P1+P2 |
| data/remote/TmdbGateway.kt | movie/series/matchMovie/details/searchTerms/uniqueMovieMatch | search/detail | full, ID fallback/matching ownership | P1+P2 |
| data/remote/TmdbTrailerGateway.kt | trailerKey | videos | full, null conflation | P1+P2 |
| data/remote/OpenSubtitlesGateway.kt | search/download/cachedDownload/readBoundedSubtitle | subtitle | full, link host/check/cache boundary | P1+P2 |
| data/remote/LocalPairingServer.kt | start/await/stop/acceptLoop/handle/sessionInfo/submit/validCode/readHeaders/readExactBody | LAN HTTP | full, wildcard/clock/replay/rate/MITM | P1+P2 |
| app/src/main/res/xml/network_security_config.xml | base-config | cleartext true | full, system CA only | P1+P2 |
| data/OhRepository.kt | connect/syncCatalog/syncLiveChannels/syncMovies/syncSeries/series details/playback/enrichment | orchestration | selected lines 89–174,222–272,340–549; stale delete and metadata | two targeted passes, incomplete |
| data/remote/NetworkModels.kt | AccountInput/AuthResult/TmdbMetadata/ProviderFailure | types | full review pending | P1 |
| data/remote/HttpContentLength.kt | parse | one length, cap32KiB | TE/CL ambiguity review pending | P1 |
| data/remote/PairingConnectionLimiter.kt | tryAcquire/release | semaphore | no attempts cap | P1 |
| data/remote/MovieSubtitleMatcher.kt | find/searchParameters | fallback/cache | L4, concurrency pending | P1 |
| security/PairingCrypto.kt | create/decrypt | RSA2048 PKCS1 | full second review pending | P1 excerpt |
| security/CredentialVault.kt | save/load/remove/key | AES-GCM | alias/AEAD review pending | P1 excerpt |
| security/SubtitleCredentialStore.kt | save/load/key | AES-GCM | full second review pending | P1 excerpt |
| data/SeriesEpisodes.kt | parseSeriesEpisodes | episode map | variant review pending | P1 |
| ui/OhViewModel.kt | connect, sync, pairing, metadata, play, remove | lifecycle/correlation | complete second pass pending | P1 excerpt |
| ui/OhApp.kt | PlayerScreen/subtitleIdentity | Media3/Coil/subtitle | full review pending | P1 excerpt |
| ui/CatalogBrowseScreens.kt | focus/preview | trailer/YouTube/art | full review pending | P1 excerpt |
| ui/SettingsScreen.kt | subtitle config | API key | full review pending | P1 excerpt |
| ui/OnboardingScreens.kt | PhonePairingScreen/manual setup | local UI | full review pending | P1 excerpt |
| ui/components/OhComponents.kt; data/PlaybackPolicy.kt; MainActivity.kt; OhApplication.kt | callsites/lifecycle | no relevant endpoint extracted | full review pending | P1 excerpt each |
| data/local/Entities.kt; Daos.kt; OhDatabase.kt | schema, generation deletion | account/kind/parent keys, Room | L5 full review pending | P1 excerpt each |
| AppContainer.kt | gateway wiring | separate clients | full review pending | P1 |
| app/src/main/assets/pairing/link.js | encryptChunk/form submit | browser RSA/fetch | full review pending | targeted excerpt |
| app/src/main/assets/pairing/index.html; link.css | static served assets | routes identified | content pending | pending |
| app/build.gradle.kts | sdk/dependencies | min28,target/compile36; OkHttp4.12/Moshi1.15.2/Media3 1.10 | full ABI/NDK/release inputs pending | P1 |
| app/src/main/AndroidManifest.xml | permissions | INTERNET/ACCESS_NETWORK_STATE | full review pending | P1 |
| README.md | requirements | local-only, pairing, subtitles, EPG, fresh install | full review pending | P1 excerpt |
| .github/workflows/android-ci.yml | checks | Java17 SDK36 build/unit/lint, not emulator | second pass pending | P1 |
| rust/domain/src/account.rs, catalog.rs, metadata.rs, pairing.rs, sync.rs | public contracts | L3 identities/auth/match/session/outcomes | full second review pending | P1 excerpt each |
| rust/domain/Domain-Layer.md, TRACEABILITY.md, VERIFICATION.md | L3 decisions and CF | main verification full, other excerpts | full independent audit pending | partial |
| other L3 source, Cargo lock/manifests, Gradle settings/properties, proguard, verify.ps1, local.properties.example | build/architecture | tree enumerated | source pending | pending |
| all relevant unit/instrumentation tests and independent reviewer files | oracles | tree enumerated | source review and execution pending | pending |
 
Relevant unit tests under app/src/test/java/com/oh/tv/data/remote/: BoundedSubtitleDownloadTest, HttpContentLengthTest, MovieSubtitleMatcherTest, PairingConnectionLimiterTest, PairingRequestBodyTest, StreamingArrayParserTest, SubtitleCacheTest, TmdbMovieMatchTest, TolerantParsingTest, UrlToolsTest, XtreamGatewayTest. Also data/MovieEnrichmentFreshnessTest, SeriesEpisodesTest, SyncSummaryTest, PlaybackPolicyTest, ChannelNumberingTest; androidTest data/CatalogSyncTest, local/OhDatabaseTest, remote/PairingChunkValidationTest, pairing/onboarding/series/UI tests. Independent review has tests/domain.rs, extended_review.rs, independent_review.rs, review/l3-cycle01/{adversarial,allocations,fuzz}.rs, workflows and benchmark artifacts. Names alone do not prove coverage.
 
## Five source-confirmed findings, runtime not reproduced
C01 high: parser discards nonobject/empty rows, repository skips absent identity then deletes stale and counts zero as empty. [Parser](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/main/java/com/oh/tv/data/remote/StreamingArrayParser.kt#L16-L29), [repository](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/main/java/com/oh/tv/data/OhRepository.kt#L382-L413). C02 high: JS and RSA public key served unauthenticated HTTP; active MITM can alter them. [Server](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/main/java/com/oh/tv/data/remote/LocalPairingServer.kt), [JS](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/main/assets/pairing/link.js). C03 high: missing TMDB response ID replaced with requested ID, no exact check. [Line 61](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/main/java/com/oh/tv/data/remote/TmdbGateway.kt#L61). C04 medium: total Xtream timeout disabled; idle timeout insufficient against indefinite progress. [Lines14–21](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/main/java/com/oh/tv/data/remote/XtreamGateway.kt#L14-L21). C05 medium: channel capacity not atomic one-time acceptance after drain; explicit attempt rate limit absent in shown code, wildcard binding, wall-clock expiry. [Server](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/main/java/com/oh/tv/data/remote/LocalPairingServer.kt#L155-L172). Risks not counted as additional confirmed runtime defects: auth false default, lossy coercions, series stale metadata, default redirects, embedded TMDB key, EPG endpoint unconfirmed. Test and independent review required.
 
## Historical self-review at 8bf7b2e
Partial completeness pass: all requested scope categories mapped; added artwork/YouTube, optional existing subtitles and EPG scope decision. Complete two-pass source inspection, full audit and previous skill register not achieved. Partial architecture pass: corrected staged completion, cancellation race, bounded ledger, no duplicate L3 decision, native trust not assumed, pairing MITM residual, no fabricated performance or implementation readiness. Exact function inventory/traceability, dependency/licensing evaluation, full file tracker and independent review still require work. Do not declare design complete. Stop affected security/feature choices pending approval, continue only unaffected discovery.

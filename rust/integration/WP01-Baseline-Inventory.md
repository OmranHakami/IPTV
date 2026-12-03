# WP01 baseline inventory

Pinned production commit `e7991547704da5b36670b69fe5a19a8769a58c9d`. The recursive tree response reported `truncated=false`. Each row identifies a tracked file. Classification records scope only. Source inspection and conclusions are recorded separately.

| Path | Git blob | Relevance |
|---|---|---|
| `.github/workflows/android-ci.yml` | `23815332322c12bbc19ec621ecd21ef83fe1a506` | Product and build context |
| `.gitignore` | `98f636d6898881706b5385f8d63820e95b605440` | Excluded — asset or tooling boilerplate |
| `README.md` | `fe4c988c34b3c3aeb7a5b49deabb187e6729282a` | Product and build context |
| `app/build.gradle.kts` | `db0a17458b17747cee1b2218a935eb38282a7622` | Product and build context |
| `app/proguard-rules.pro` | `ead14fe8b6d4e4f9d1e47e6ed29d17316a6107cb` | Product and build context |
| `app/src/androidTest/java/com/oh/tv/data/CatalogSyncTest.kt` | `3a37d53182b8b4b907a3f274e9230c7679f0b027` | Verification evidence |
| `app/src/androidTest/java/com/oh/tv/data/local/OhDatabaseTest.kt` | `63a68e7201dbd629e22512bb558a2687dc941dcb` | Verification evidence |
| `app/src/androidTest/java/com/oh/tv/data/remote/PairingChunkValidationTest.kt` | `2d705ff5ad310b73b15f8e57c6752de2a9a7f33c` | Verification evidence |
| `app/src/androidTest/java/com/oh/tv/ui/AppLoadingScreenTest.kt` | `1bba8064bcee91d9d03b063e48af9eaf999e2946` | Verification evidence |
| `app/src/androidTest/java/com/oh/tv/ui/CatalogMovieCardTest.kt` | `24ae6a3b251aed0ea2078e3fc4975b95b837db68` | Verification evidence |
| `app/src/androidTest/java/com/oh/tv/ui/ExperienceChoiceScreenTest.kt` | `3787871929cb96bdcde093744e9721a68eb8b07a` | Verification evidence |
| `app/src/androidTest/java/com/oh/tv/ui/LibraryPreparationScreenTest.kt` | `c465200e20b07809fa4ae4057b2caabdfa5c0180` | Verification evidence |
| `app/src/androidTest/java/com/oh/tv/ui/ManualSetupInputTest.kt` | `35004cd2973ad2aff05f2f1dec426a35ede68d96` | Verification evidence |
| `app/src/androidTest/java/com/oh/tv/ui/PhonePairingScreenTest.kt` | `ed034b62d73f3d816f2cb47d81b45f104a1334ff` | Verification evidence |
| `app/src/androidTest/java/com/oh/tv/ui/SeriesDetailsScreenTest.kt` | `ee62091f4f7143ab04a9267a59a4660aeb262912` | Verification evidence |
| `app/src/androidTest/java/com/oh/tv/ui/SettingsScreenTest.kt` | `183b38dc9eed1f4ac24cfa108346d41c6b4d4596` | Verification evidence |
| `app/src/main/AndroidManifest.xml` | `d3119fcb782b7f46cbd6508bb8d9ba7c605d42fb` | Product and build context |
| `app/src/main/assets/pairing/index.html` | `b6b8ba949dfaf4ff8ab13bc6529d603930241b90` | Protocol and wire boundary |
| `app/src/main/assets/pairing/link.css` | `1a25019f6f113ae792308e5aceee889396fd3b2c` | Protocol and wire boundary |
| `app/src/main/assets/pairing/link.js` | `f983c4c4215fe8bb5bcc3b62b815d5616f454bae` | Protocol and wire boundary |
| `app/src/main/java/com/oh/tv/AppContainer.kt` | `e560235c973f0df24a4eb07771973f5ef9c8b69d` | Caller, orchestration or UI ownership |
| `app/src/main/java/com/oh/tv/MainActivity.kt` | `4efbc7ac44c0d59314b706a7ea681ac5740d5416` | Caller, orchestration or UI ownership |
| `app/src/main/java/com/oh/tv/OhApplication.kt` | `c31ebb8fd55e457cf69b4a77734a43a823b67e91` | Caller, orchestration or UI ownership |
| `app/src/main/java/com/oh/tv/data/ChannelNumbering.kt` | `d45ea158ce26974868d3907ce5afe248c0cf4df3` | Caller, orchestration or UI ownership |
| `app/src/main/java/com/oh/tv/data/OhRepository.kt` | `11b2d10b8588228c7cb603bb815d1ada80a294b3` | Caller, orchestration or UI ownership |
| `app/src/main/java/com/oh/tv/data/PlaybackPolicy.kt` | `969d1c41eb375f1bc344f6eb87a2dd0efdff9d18` | Caller, orchestration or UI ownership |
| `app/src/main/java/com/oh/tv/data/SeriesEpisodes.kt` | `6c02760d61fc48261cb094a9c4072e4022084638` | Protocol and wire boundary |
| `app/src/main/java/com/oh/tv/data/local/Daos.kt` | `19e4cc89bc76f0c123e3c669217d33f547315001` | Persistence and platform boundary |
| `app/src/main/java/com/oh/tv/data/local/Entities.kt` | `57fbf0e0836e928ce2df4ee577974bea8bbf2e25` | Persistence and platform boundary |
| `app/src/main/java/com/oh/tv/data/local/OhDatabase.kt` | `8f774fcbbfc1cd0e1215931701909646a868d87f` | Persistence and platform boundary |
| `app/src/main/java/com/oh/tv/data/remote/HttpContentLength.kt` | `aa1a071f2d1f1ab19b04d9443681d72cadd3d170` | Protocol and wire boundary |
| `app/src/main/java/com/oh/tv/data/remote/LocalPairingServer.kt` | `3bcd1d08a031d538b510aa2f670d4e16e93ee848` | Protocol and wire boundary |
| `app/src/main/java/com/oh/tv/data/remote/MovieSubtitleMatcher.kt` | `71b34e05a84bc0e709264416e4a1f976be5e7ac2` | Protocol and wire boundary |
| `app/src/main/java/com/oh/tv/data/remote/NetworkModels.kt` | `371c5b155fded9c4e25170820c549d0513dc22d4` | Protocol and wire boundary |
| `app/src/main/java/com/oh/tv/data/remote/OpenSubtitlesGateway.kt` | `a5878e033a53fdafc74bd42c40333181777893f3` | Protocol and wire boundary |
| `app/src/main/java/com/oh/tv/data/remote/PairingConnectionLimiter.kt` | `cda3f2397f937990d1fc8978450c0fbe16ebfede` | Protocol and wire boundary |
| `app/src/main/java/com/oh/tv/data/remote/StreamingArrayParser.kt` | `483e589bb1aa0443dc6a2695e828df343f80aae6` | Protocol and wire boundary |
| `app/src/main/java/com/oh/tv/data/remote/TmdbGateway.kt` | `2d8fcf3322acc7082660c8cbba290416ccff5dcf` | Protocol and wire boundary |
| `app/src/main/java/com/oh/tv/data/remote/TmdbTrailerGateway.kt` | `63b8a336627424dc9e99e1b3dcb2d27bd8cf798a` | Protocol and wire boundary |
| `app/src/main/java/com/oh/tv/data/remote/UrlTools.kt` | `3c7a0d0990465e355ec0708e0a32a057145952e5` | Protocol and wire boundary |
| `app/src/main/java/com/oh/tv/data/remote/XtreamGateway.kt` | `772d49e57cae8ed3c290a2ded0c595bf6c142118` | Protocol and wire boundary |
| `app/src/main/java/com/oh/tv/security/CredentialVault.kt` | `7deb510ac624aa9f07ff9457ac45cbe987c01d02` | Persistence and platform boundary |
| `app/src/main/java/com/oh/tv/security/PairingCrypto.kt` | `7dbaffea6d09ff338e21a892d9c805625ac922de` | Persistence and platform boundary |
| `app/src/main/java/com/oh/tv/security/SubtitleCredentialStore.kt` | `fc04c2fafbe046f27c702b4509105d862a52c0e8` | Persistence and platform boundary |
| `app/src/main/java/com/oh/tv/ui/CatalogBrowseScreens.kt` | `410d5fd51e73c3312ef599e141bbbb05409ea2f8` | Caller, orchestration or UI ownership |
| `app/src/main/java/com/oh/tv/ui/LoadingScreen.kt` | `8a23019c33e306e17e7501d5dc3beb044d1953b5` | Caller, orchestration or UI ownership |
| `app/src/main/java/com/oh/tv/ui/NavigationPolicy.kt` | `56ad98f25038c189b8f5d4fb75a4ab620e38d7a9` | Caller, orchestration or UI ownership |
| `app/src/main/java/com/oh/tv/ui/OhApp.kt` | `d687b077e509c2e6e880cd10e0e031aefec4b84e` | Caller, orchestration or UI ownership |
| `app/src/main/java/com/oh/tv/ui/OhViewModel.kt` | `f8eede1c915df694176b0e0de24c979fc2639b04` | Caller, orchestration or UI ownership |
| `app/src/main/java/com/oh/tv/ui/OnboardingScreens.kt` | `0d16c96b49478f35376f2e0a193f847c14dd1d55` | Caller, orchestration or UI ownership |
| `app/src/main/java/com/oh/tv/ui/SettingsScreen.kt` | `3eef1c8e532e85fa970071af6426f376e24793a2` | Caller, orchestration or UI ownership |
| `app/src/main/java/com/oh/tv/ui/TvTextFieldNavigation.kt` | `d396d6c860843a8c68b118fb982df9fe184f3878` | Caller, orchestration or UI ownership |
| `app/src/main/java/com/oh/tv/ui/components/OhComponents.kt` | `5c4374ef133351b39c67fd7fac3bfbfed0aeb00a` | Caller, orchestration or UI ownership |
| `app/src/main/java/com/oh/tv/ui/theme/OhTheme.kt` | `0248ff545bb2df050dafe0cd965cf7bd43c28b86` | Caller, orchestration or UI ownership |
| `app/src/main/res/drawable-nodpi/pairing_brand.png` | `d25428803a84526817cf989b45b91933d2afe053` | Excluded — asset or tooling boilerplate |
| `app/src/main/res/drawable/tv_banner.png` | `76732ae56b736811d5ec1a03957160eaaf8050c5` | Excluded — asset or tooling boilerplate |
| `app/src/main/res/font/manrope_bold.ttf` | `98c1c3d5b6f7b5452964b591fc4a0411ac2b5722` | Excluded — asset or tooling boilerplate |
| `app/src/main/res/font/manrope_extrabold.ttf` | `369d71902024c84076ceaf09c955f39014b3ae44` | Excluded — asset or tooling boilerplate |
| `app/src/main/res/font/manrope_regular.ttf` | `1a072330a807ba9f247b6b51e234d8ac7c7c9ef8` | Excluded — asset or tooling boilerplate |
| `app/src/main/res/font/manrope_semibold.ttf` | `b6e9c209002016a67600b6772e386525c60417f5` | Excluded — asset or tooling boilerplate |
| `app/src/main/res/values/colors.xml` | `1fe2eae35e76a3908916561b58fc54ae4f40d021` | Excluded — asset or tooling boilerplate |
| `app/src/main/res/values/strings.xml` | `59bdc95ff2400ddf8bc8102524a9ef7484032741` | Excluded — asset or tooling boilerplate |
| `app/src/main/res/values/styles.xml` | `b4ea32adf6a37291b4b3b4bb9daff287bfca4e10` | Excluded — asset or tooling boilerplate |
| `app/src/main/res/xml/network_security_config.xml` | `a364976cb865ebdb2ec57de1da980bafb1de0864` | Protocol and wire boundary |
| `app/src/test/java/com/oh/tv/data/ChannelNumberingTest.kt` | `7338688922e0f5e3d52b39bf1a62d4f02de058f8` | Verification evidence |
| `app/src/test/java/com/oh/tv/data/MovieEnrichmentFreshnessTest.kt` | `ed5f75529a81f3e5f60c33bd722bb092dbcc8fe0` | Verification evidence |
| `app/src/test/java/com/oh/tv/data/PlaybackPolicyTest.kt` | `8fd2abb903977cd89f7461942183b657212cebe2` | Verification evidence |
| `app/src/test/java/com/oh/tv/data/SeriesEpisodesTest.kt` | `4db5f9f30b99c02f6ad347e7eace1dd9bff8a66d` | Verification evidence |
| `app/src/test/java/com/oh/tv/data/SyncSummaryTest.kt` | `66e5a7e834896a02925ec357262509ffa2f7b43c` | Verification evidence |
| `app/src/test/java/com/oh/tv/data/remote/BoundedSubtitleDownloadTest.kt` | `6906ff8b5160701ed5598006d9cbd1af1c721d8d` | Verification evidence |
| `app/src/test/java/com/oh/tv/data/remote/HttpContentLengthTest.kt` | `f2cc3d89e538bc4dfe9502db7a67bc59d0060592` | Verification evidence |
| `app/src/test/java/com/oh/tv/data/remote/MovieSubtitleMatcherTest.kt` | `2cc66603f84908d15f3415a0cca113c98ac50869` | Verification evidence |
| `app/src/test/java/com/oh/tv/data/remote/PairingConnectionLimiterTest.kt` | `9c0c7e5084ec36082412fc7dc343b59773044889` | Verification evidence |
| `app/src/test/java/com/oh/tv/data/remote/PairingRequestBodyTest.kt` | `ffa3d97b867f952e49cbd0a1fc84bf9bdc021e89` | Verification evidence |
| `app/src/test/java/com/oh/tv/data/remote/StreamingArrayParserTest.kt` | `67d9e1ad5edaa3e30d432c328b73c2b9e9cb2a31` | Verification evidence |
| `app/src/test/java/com/oh/tv/data/remote/SubtitleCacheTest.kt` | `3f7bde49c370cb384dbc57e8acb30f9a0d8dd432` | Verification evidence |
| `app/src/test/java/com/oh/tv/data/remote/TmdbMovieMatchTest.kt` | `2b1f17ddbfdffa64ee6de347ae083bdc9e7e78ee` | Verification evidence |
| `app/src/test/java/com/oh/tv/data/remote/TolerantParsingTest.kt` | `b9b4ca97fb6fc660ec53d1a0b8eeadc940228dd5` | Verification evidence |
| `app/src/test/java/com/oh/tv/data/remote/UrlToolsTest.kt` | `d2603e897725c9daf1ff370f4407f3a2a3d8526a` | Verification evidence |
| `app/src/test/java/com/oh/tv/data/remote/XtreamGatewayTest.kt` | `4df063a05edb61bb429db52f405b6f2f1593cdfd` | Verification evidence |
| `app/src/test/java/com/oh/tv/ui/NavigationPolicyTest.kt` | `777e0a905b5d544b2a1c235a34533cf9bc8300de` | Verification evidence |
| `app/src/test/java/com/oh/tv/ui/TvTextFieldNavigationTest.kt` | `821e89ab38f01f91f2af812de0798857340a1ba6` | Verification evidence |
| `app/src/test/java/com/oh/tv/ui/WatchlistFormattingTest.kt` | `14f99e3992c5f374d0f2ae62c34bb0b839c7b791` | Verification evidence |
| `build.gradle.kts` | `5941a68fcb4988c05e6af148310540fcea90c202` | Product and build context |
| `gradle.properties` | `9e59a884955528603b85f6242f643939bb0d2f65` | Product and build context |
| `gradle/gradle-daemon-jvm.properties` | `c79f51e9c2c58f39a892da337e7845b93a6838bf` | Product and build context |
| `gradle/wrapper/gradle-wrapper.jar` | `a4b76b9530d66f5e68d973ea569d8e19de379189` | Excluded — asset or tooling boilerplate |
| `gradle/wrapper/gradle-wrapper.properties` | `fd8bd2dacf03c9f26754180b0cb9f4641896c86e` | Product and build context |
| `gradlew` | `c2aa7be02b11a4fc12d627dfa1bc2e784bbcff27` | Excluded — asset or tooling boilerplate |
| `gradlew.bat` | `ff47460a3bb6641dba96a91106108a62fa83ed50` | Excluded — asset or tooling boilerplate |
| `local.properties.example` | `e410fb145d1e2109fb7a291791fd1cea181a1dec` | Product and build context |
| `rust/domain/.gitignore` | `b83d22266ac8aa2f8df2edef68082c789727841d` | Excluded — asset or tooling boilerplate |
| `rust/domain/Cargo.lock` | `a5cfe3570bb94235b9d35e6a864e846f69fd31de` | L3 contract and build |
| `rust/domain/Cargo.toml` | `5c951b8e70243643d4102ae6dfed0c81757f7837` | L3 contract and build |
| `rust/domain/Domain-Layer.md` | `3485f6199d0e6fc70b929b1ce3ffe8eebff58298` | L3 contract and build |
| `rust/domain/TRACEABILITY.md` | `4064b4d39e16d1daf0d47bed487a078f10b3dd73` | Verification evidence |
| `rust/domain/VERIFICATION.md` | `233c8c92062b4617e98c296619fa067377480646` | Verification evidence |
| `rust/domain/src/account.rs` | `45e700c5de97323aedd37e3f6b4ad7fea75be494` | L3 contract and build |
| `rust/domain/src/catalog.rs` | `3b07c6b139c7d29a245f6c20a1a91e7659ef625f` | L3 contract and build |
| `rust/domain/src/discovery.rs` | `8c9a67646496d9dcdcae41ed729de92946cf037e` | L3 contract and build |
| `rust/domain/src/lib.rs` | `f0b9197789c2f5c8035d572b8cd378c381ad7a25` | L3 contract and build |
| `rust/domain/src/metadata.rs` | `0ab5076a1f71d014b7278a87eed65acf759ca89d` | L3 contract and build |
| `rust/domain/src/pairing.rs` | `dea742c045f9a89dfd20a86102960c6722f90abc` | L3 contract and build |
| `rust/domain/src/personal.rs` | `aa2f2cb6c650214404190520ec858cedf4c388a3` | L3 contract and build |
| `rust/domain/src/presentation.rs` | `e0df152e2e1afa9c2d3e13d9632937d631d84dac` | L3 contract and build |
| `rust/domain/src/sync.rs` | `b529458297ab60fc05b95840a3ceeafdea9b8273` | L3 contract and build |
| `rust/domain/tests/domain.rs` | `6394b97e4afa2a3c08669c7d1194db199ba94e67` | Verification evidence |
| `rust/domain/verification/PERFORMANCE.md` | `2c5406495f34b7001b2e8ee966769231ff22f50d` | Verification evidence |
| `rust/domain/verification/benchmark-samples.csv` | `d49597f64853a1275c4359ed0bb0cdfbe790436a` | Verification evidence |
| `rust/domain/verification/reviewer-fixtures.patch` | `02a7e5eac6ba70f5bf0883e8984ce4956636b1b0` | Verification evidence |
| `settings.gradle.kts` | `fbaeae68239c93d00da98c6a9cca13001d8fb4b9` | Product and build context |
| `verify.ps1` | `e647efe3e44b91123321bc22d4e2af8d61eb8a7c` | Product and build context |

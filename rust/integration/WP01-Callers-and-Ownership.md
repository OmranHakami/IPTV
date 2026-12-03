# Android callers and L3 ownership

Functions and types below locate the baseline entry points. Each file note traces the current dependency and its correctness or ownership consequence. Proposed layer responsibilities follow Integration-Layer.md.

### [AppContainer.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/main/java/com/oh/tv/AppContainer.kt)

Composition creates Room, vault, HTTP gateways and a pairing server. WAL and migration fallback are persistence choices. L7 composes adapters.

Source index (symbol@line): `AppContainer@18`.

### [MainActivity.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/main/java/com/oh/tv/MainActivity.kt)

Activity creates TV content. Platform lifecycle entry, no protocol ownership.

Source index (symbol@line): `MainActivity@11`, `onCreate@17`.

### [OhApplication.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/main/java/com/oh/tv/OhApplication.kt)

Application provides the composition root. Shared dependencies must outlive UI recomposition.

Source index (symbol@line): `OhApplication@5`.

### [ChannelNumbering.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/main/java/com/oh/tv/data/ChannelNumbering.kt)

Fallback numbering uses batch offset plus row index. Preserve row position during mapping.

Source index (symbol@line): `fallbackChannelNumber@4`.

### [OhRepository.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/main/java/com/oh/tv/data/OhRepository.kt)

Repository serializes sync with a mutex and opens one Room transaction per scope, including network reads. An exception rolls back that scope; silently excluded rows still allow a successful commit and stale cleanup. Movie enrichment re-reads inside a transaction and checks match inputs. Series enrichment loads the current row with a fallback to the old item before upsert, so a concurrent deletion can be undone. L4 owns operation correlation, L5 owns commit/discard, L6 reports validated rows and terminal outcomes.

Source index (symbol@line): `SyncProgress@45`, `SyncState@56`, `SyncScopes@58`, `SyncSummary@65`, `CatalogCounts@69`, `hasSameMatchInputs@75`, `OhRepository@79`, `connect@89`, `syncAll@113`, `syncCatalog@116`, `scope@118`, `liveCategories@175`, `catalogCounts@176`, `liveChannels@181`, `movies@185`, `movieGenreCounts@189`, `vodCategories@193`, `series@195`, `favoriteMovies@199`, `favoriteSeries@200`, `continueMovies@201`, `continueEpisodes@202`, `continueWatching@203`, `searchMovies@204`, `searchSeries@205`, `deleteAccount@207`, `livePlaybackUrl@222`, `moviePlaybackUrl@227`, `episodePlaybackUrl@238`, `episodes@249`, `seriesProgress@250`, `loadSeriesDetails@252`, `toggleFavorite@273`, `databaseFavorite@281`, `saveProgress@284`, `playbackPosition@292`, `enrichMovie@297`, `enrichSeriesMetadata@340`, `syncCategories@360`, `forEachCatalogBatch@375`, `syncLiveChannels@382`, `syncMovies@415`, `syncSeries@479`, `safeFailure@536`, `catalogPagingConfig@541`.

### [PlaybackPolicy.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/main/java/com/oh/tv/data/PlaybackPolicy.kt)

Completion and resume decisions are playback policy. No transport should infer these from media URLs.

Source index (symbol@line): `PlaybackPolicy@3`, `isCompleted@4`, `resumePosition@7`.

### [Daos.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/main/java/com/oh/tv/data/local/Daos.kt)

Stale deletes predicate on account and generation; VOD category deletes also predicate on kind. Episode replacement predicates on account and series. Bind these same dimensions to validated completion.

Source index (symbol@line): `AccountDao@11`, `observeActive@13`, `active@16`, `upsert@19`, `delete@22`, `CatalogDao@26`, `upsertVodCategories@28`, `observeVodCategories@31`, `deleteStaleVodCategories@34`, `deleteAllVodCategories@37`, `upsertLiveCategories@40`, `upsertLiveChannels@43`, `upsertMovies@46`, `upsertSeries@49`, `upsertEpisodes@52`, `observeLiveCategories@55`, `liveChannels@58`, `movies@61`, `moviesByIds@64`, `series@67`, `seriesByIds@70`, `seriesItem@73`, `liveChannelCount@76`, `observeLiveChannelCount@79`, `movieCount@82`, `observeMovieCount@85`, `observeMovieGenreCount@88`, `seriesCount@91`, `observeSeriesCount@94`, `observeEpisodes@97`, `searchMovies@100`, `searchSeries@103`, `favoriteMovies@106`, `favoriteSeries@109`, `continueMovies@112`, `continueEpisodes@115`, `deleteStaleLiveCategories@118`, `deleteStaleLiveChannels@121`, `deleteStaleMovies@124`, `deleteStaleSeries@127`, `deleteEpisodes@130`, `deleteAllLiveCategories@133`, `deleteAllLiveChannels@136`, `deleteAllMovies@139`, `deleteAllSeries@142`, `deleteAllEpisodes@145`, `PersonalDao@149`, `upsertFavorite@151`, `removeFavorite@154`, `upsertProgress@157`, `progress@160`, `continueWatching@163`, `seriesProgress@166`, `observeFavorites@169`, `isFavorite@172`, `deleteAllFavorites@175`, `deleteAllProgress@178`.

### [Entities.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/main/java/com/oh/tv/data/local/Entities.kt)

Room entities combine durable provider keys, metadata and progress. Map raw replies at L6 before passing typed values to persistence.

Source index (symbol@line): `AccountEntity@9`, `LiveCategoryEntity@30`, `LiveChannelEntity@43`, `VodCategoryEntity@60`, `MovieEntity@74`, `SeriesEntity@111`, `SeriesEpisodeEntity@144`, `FavoriteEntity@163`, `PlaybackProgressEntity@175`.

### [OhDatabase.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/main/java/com/oh/tv/data/local/OhDatabase.kt)

Schema v6 migrates old provider and resolved metadata separately. 5→6 explicitly clears unverifiable enrichment. Preserve distinctions for existing accounts.

Source index (symbol@line): `OhDatabase@23`, `accountDao@24`, `catalogDao@25`, `personalDao@26`, `migrate@30`, `migrate@39`, `migrate@54`, `migrate@64`.

### [CatalogBrowseScreens.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/main/java/com/oh/tv/ui/CatalogBrowseScreens.kt)

Builds TMDB artwork references, falls back to provider artwork and embeds trailers using WebView. A gateway-only inventory would miss these network consumers. L7 executes resource loads.

Source index (symbol@line): `MediaSection@105`, `CatalogItem@107`, `DesignedMovieCatalogScreen@128`, `DesignedSeriesCatalogScreen@176`, `SearchResultType@225`, `SearchEntry@226`, `DesignedSearchScreen@229`, `DesignedWatchlistScreen@278`, `WatchlistContinueCard@399`, `WatchlistSavedCard@453`, `WatchlistEmpty@464`, `watchlistRemainingLabel@470`, `SearchExperience@476`, `SearchNavigation@512`, `SearchInput@551`, `SearchDiscover@591`, `SearchLoading@610`, `SearchFailure@623`, `SearchNoResults@636`, `SearchResults@659`, `SearchResultCard@691`, `CatalogCardMetadata@702`, `SearchFocusedPreview@716`, `SearchSuggestion@737`, `SearchChip@749`, `CatalogBrowseScreen@761`, `CatalogNavigation@829`, `CatalogNavItem@896`, `CatalogCategorySelector@913`, `CatalogCategoryOption@957`, `CatalogRows@971`, `CatalogMovieCard@1008`, `CatalogCompactCard@1065`, `CatalogSavedBadge@1084`, `CatalogDelayedPreview@1093`, `CatalogRatingBadge@1124`, `CatalogArtwork@1137`, `CatalogGenreBadge@1145`, `CatalogMetadata@1152`, `CatalogIconButton@1157`, `loadedItems@1168`, `formatRuntime@1171`.

### [LoadingScreen.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/main/java/com/oh/tv/ui/LoadingScreen.kt)

Loading composable exposes startup state. No provider request belongs here.

Source index (symbol@line): `AppLoadingScreen@49`.

### [NavigationPolicy.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/main/java/com/oh/tv/ui/NavigationPolicy.kt)

Back navigation consumes destinations. Outside transport.

Source index (symbol@line): `NavigationPolicy@3`, `back@4`.

### [OhApp.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/main/java/com/oh/tv/ui/OhApp.kt)

Player and detail screens consume artwork, playback and subtitle file references. Media3 and Coil network activity requires platform policy even when metadata transport moves to Rust.

Source index (symbol@line): `OhApp@91`, `LiveTvScreen@168`, `MenuItem@205`, `ChannelRow@211`, `MovieDetailsScreen@225`, `SeriesDetailsScreen@249`, `EpisodeCard@351`, `EpisodeProgressBar@386`, `remainingLabel@393`, `subtitleIdentity@399`, `PlayerScreen@405`, `resolve@415`, `onPlaybackStateChanged@438`, `onPlayerError@441`.

### [OhViewModel.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/main/java/com/oh/tv/ui/OhViewModel.kt)

View model launches and cancels pairing/search/details jobs and rethrows cancellation on selected paths. Job cancellation and network Call cancellation require separate evidence. L4 coordinates account state, L7 owns Android lifecycle.

Source index (symbol@line): `Destination@48`, `PlaybackType@49`, `PairingPhase@50`, `PairingUiState@52`, `OhUiState@60`, `OhViewModel@90`, `connect@178`, `startPhonePairing@212`, `cancelPhonePairing@263`, `sync@270`, `navigate@301`, `openSettings@315`, `closeSettings@319`, `selectLiveCategory@321`, `selectMovieCategory@325`, `selectSeriesCategory@327`, `playLive@329`, `openMovie@343`, `loadMovieMetadata@355`, `loadSeriesMetadata@379`, `playMovie@394`, `resumeMovie@399`, `playMovie@404`, `openSeries@417`, `matchesSeries@421`, `playEpisode@451`, `resumeEpisode@455`, `playEpisode@459`, `toggleFavorite@474`, `toggleFavorite@488`, `toggleFavorite@492`, `search@496`, `savePlaybackProgress@533`, `removeAccount@541`, `onCleared@550`, `Factory@555`, `create@560`.

### [OnboardingScreens.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/main/java/com/oh/tv/ui/OnboardingScreens.kt)

Setup screens produce account inputs and render pairing and sync state. Successful-empty handling needs explicit user choice rather than inferring readiness from a count.

Source index (symbol@line): `DesignTopBar@102`, `CompactAction@121`, `PhonePairingScreen@128`, `PairingAction@272`, `PairingIcon@291`, `ManualSetupScreen@348`, `ManualRequirement@464`, `ManualField@472`, `ManualAction@572`, `LibraryPreparationScreen@603`, `LibraryStatusRow@755`, `LibraryPrimaryAction@807`, `ExperienceChoiceScreen@831`, `ChoiceUtilityButton@917`, `ChoiceExperienceCard@940`, `pairingStatusText@1013`, `formatRemaining@1023`, `formatCount@1028`.

### [SettingsScreen.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/main/java/com/oh/tv/ui/SettingsScreen.kt)

Account removal, refresh and subtitle configuration originate here. Keep secret storage and HTTP out of the settings composable.

Source index (symbol@line): `SettingsSection@67`, `SettingsScreen@74`, `SettingsTopBar@159`, `SettingsSidebar@187`, `AccountSettings@230`, `LibrarySettings@263`, `SubtitleSettings@294`, `SettingsPanelHeader@331`, `SettingsDetail@351`, `LibraryCount@368`, `SecurityNote@382`, `SettingsButton@395`, `RemoveAccountConfirmation@434`, `Divider@473`, `SettingsFooter@476`.

### [TvTextFieldNavigation.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/main/java/com/oh/tv/ui/TvTextFieldNavigation.kt)

D-pad text navigation is presentation-only.

Source index (symbol@line): `tvTextFieldNavigation@13`, `tvFocusDirection@21`.

### [OhComponents.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/main/java/com/oh/tv/ui/components/OhComponents.kt)

Shared focus and status components consume UI state and callbacks. No adapter contract.

Source index (symbol@line): `Screen@47`, `OhTopBar@54`, `OhButton@65`, `FocusSurface@78`, `StatusPanel@115`, `MetadataLine@128`.

### [OhTheme.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/main/java/com/oh/tv/ui/theme/OhTheme.kt)

Theme provides presentation values only.

Source index (symbol@line): `OhTheme@40`.

### [account.rs](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/rust/domain/src/account.rs)

Account::accept is the domain authority for account acceptance. L6 must pass faithful auth evidence. CredentialRef is a reference across this boundary.

Source index (symbol@line): `AccountId@2`, `CredentialRef@5`, `XtreamProfile@6`, `AuthError@13`, `AuthReply@20`, `Account@25`, `accept@32`, `profile@54`, `status@57`, `expiry@60`, `authenticated_at@63`, `latest@67`, `Removal@72`, `removal@78`, `available_id@88`.

### [catalog.rs](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/rust/domain/src/catalog.rs)

Identity distinguishes account, kind, provider and episode parent. Maintain scope when two catalogs reuse provider IDs.

Source index (symbol@line): `Kind@3`, `ProviderKey@9`, `VodKey@14`, `provider@19`, `kind@24`, `EpisodeKey@32`, `CategoryKey@37`, `Category@42`, `Channel@47`, `Episode@56`, `VodType@67`, `ProviderVod@78`, `identity@88`, `timestamp@94`, `vod_order@102`, `channel_order@107`, `episode_order@110`.

### [discovery.rs](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/rust/domain/src/discovery.rs)

Browse filtering, recent searches and preview are domain behavior. Neither a search query nor a preview decision implies a remote search contract.

Source index (symbol@line): `Browse@7`, `category_key@13`, `includes@20`, `includes_channel@25`, `matches@30`, `PageRequest@41`, `Page@45`, `bounded@47`, `rows@50`, `browse@58`, `RecentSearches@61`, `record@63`, `entries@74`, `remove_account@77`, `Preview@82`, `preview@89`, `CardFocus@99`, `update@101`, `preview_for@106`.

### [lib.rs](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/rust/domain/src/lib.rs)

Module exports show a stand-alone domain crate. No L6 dependency in L3.


### [metadata.rs](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/rust/domain/src/metadata.rs)

Capture MatchInputs before async lookup; generation-bearing matches govern application of results. Validate response identity in L6 and delegate candidate selection and freshness to L3.

Source index (symbol@line): `nonblank@5`, `calendar_date@9`, `normalized@36`, `strip_quality@43`, `search_terms@67`, `MatchInputs@82`, `MatchData@84`, `from@92`, `Candidate@103`, `Provenance@111`, `Matched@115`, `accepts@121`, `matched@133`, `supplied@140`, `fallback@144`, `Details@155`, `Enrichment@161`, `Vod@165`, `new@171`, `match_inputs@179`, `provider@182`, `enrichment@185`, `refresh@188`, `attach@200`, `display@213`.

### [pairing.rs](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/rust/domain/src/pairing.rs)

Session::accept uses elapsed time from the same monotonic base and an atomic compare-exchange. Share one instance across submissions. A capacity-one Kotlin queue has different semantics.

Source index (symbol@line): `normalize@2`, `Session@8`, `Rejection@15`, `new@21`, `id@33`, `accept@37`.

### [personal.rs](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/rust/domain/src/personal.rs)

Account-scoped favorites and playback progress belong to domain/persistence. L6 returns the media reference only.

Source index (symbol@line): `OnDemand@7`, `account@12`, `Playback@19`, `save_live@28`, `Progress@30`, `record@38`, `key@52`, `completed@55`, `position_ms@58`, `duration_ms@61`, `resume_ms@64`, `resume@68`, `continue_watching@75`, `Favorites@84`, `add@86`, `remove@89`, `newest@92`, `TrackKind@103`, `Track@107`, `selectable@111`, `subtitle_lookup_enabled@114`.

### [presentation.rs](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/rust/domain/src/presentation.rs)

Presentation values are downstream data, separate from wire payloads.

Source index (symbol@line): `Presentation@2`.

### [sync.rs](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/rust/domain/src/sync.rs)

Success(0) replaces with empty; failure and cancellation retain. Refresh::finish restores the captured scope on cancellation. Summary::usable recognizes Ready/Stale. Route the approved empty-catalog user choice through L4/UI.

Source index (symbol@line): `State@3`, `Scope@13`, `Outcome@19`, `RefreshAction@25`, `catalog_action@31`, `begin@39`, `Refresh@46`, `progress@51`, `finish@59`, `Summary@80`, `get_mut@86`, `usable@93`.

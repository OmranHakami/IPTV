# Baseline test evidence

Static inspection of test sources at the pinned commit. The source index identifies setup, test and helper entry points. No tests executed for this documentation assignment.

### [CatalogSyncTest.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/androidTest/java/com/oh/tv/data/CatalogSyncTest.kt)

Exercises Room rollback after failure/cancellation, delayed details, retry, duplicate sync and serialization. The delayed-details test targets episode details; series TMDB enrichment is a separate write path.

Source index (symbol@line): `CatalogSyncTest@48`, `setUp@53`, `tearDown@61`, `repository@66`, `movieDetailsAndHeldFocusShareTheLookupAndCacheTheResult@76`, `failedOrCancelledBatchRestoresAllContentAndCategories@116`, `row@117`, `cachedRows@125`, `delayedDetailsUseTheCurrentSeriesAndDoNotRestoreRemovedRows@163`, `malformedDetailsPreserveCachedEpisodesAndLoadedFlag@197`, `seriesDetailRetrySurvivesFailedEpisodePlaybackUntilRefreshSucceeds@226`, `seriesDetailRetryCompletesInPlayerAndBackShowsRefreshedDetails@228`, `verifyDetailRetry@230`, `duplicateSyncKeepsViewModelProgress@291`, `secondSyncWaitsUntilAllScopesFinish@320`.

### [OhDatabaseTest.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/androidTest/java/com/oh/tv/data/local/OhDatabaseTest.kt)

Checks historical migrations, separation of TMDB fields and account-scoped personal data. Relevant to L5 compatibility.

Source index (symbol@line): `OhDatabaseTest@20`, `createDatabase@23`, `closeDatabase@28`, `legacyMovieMatchesAreInvalidatedFromVersionsFourAndFive@30`, `onCreate@35`, `onUpgrade@49`, `tmdbMetadataDoesNotReplaceOriginalIptvFields@71`, `favoritesAndContinueWatchingRemainAccountScoped@94`.

### [PairingChunkValidationTest.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/androidTest/java/com/oh/tv/data/remote/PairingChunkValidationTest.kt)

Verifies chunk element type, length and count at the server boundary. Session consumption is a separate contract.

Source index (symbol@line): `PairingChunkValidationTest@12`, `acceptsValidStringChunks@15`, `rejectsNonStringElementsWithoutThrowing@19`, `rejectsInvalidLengthsAndCounts@26`.

### [AppLoadingScreenTest.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/androidTest/java/com/oh/tv/ui/AppLoadingScreenTest.kt)

Loading visibility and progress are presentation oracles.

Source index (symbol@line): `AppLoadingScreenTest@11`, `loadingContentIsVisibleAndProgressMoves@14`.

### [CatalogMovieCardTest.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/androidTest/java/com/oh/tv/ui/CatalogMovieCardTest.kt)

Focus expansion at a row edge exercises UI behavior. Trailer transport needs separate evidence.

Source index (symbol@line): `CatalogMovieCardTest@29`, `focusExpandsTheMeasuredItemAndRevealsItAtTheRowEdge@32`.

### [ExperienceChoiceScreenTest.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/androidTest/java/com/oh/tv/ui/ExperienceChoiceScreenTest.kt)

Empty experience availability is a UI oracle for empty state; the full Enter hub/Retry flow needs acceptance coverage.

Source index (symbol@line): `ExperienceChoiceScreenTest@10`, `emptyExperienceIsUnavailable@14`.

### [LibraryPreparationScreenTest.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/androidTest/java/com/oh/tv/ui/LibraryPreparationScreenTest.kt)

Checks running movie preparation copy; protocol completion is upstream.

Source index (symbol@line): `LibraryPreparationScreenTest@12`, `runningMoviesDescribeArtworkIndexing@16`.

### [ManualSetupInputTest.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/androidTest/java/com/oh/tv/ui/ManualSetupInputTest.kt)

Manual credential entry and placeholder behavior cover input presentation.

Source index (symbol@line): `ManualSetupInputTest@11`, `blankCredentialsAcceptTextAndHidePlaceholders@15`.

### [PhonePairingScreenTest.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/androidTest/java/com/oh/tv/ui/PhonePairingScreenTest.kt)

Pairing waiting state exposes refresh. The test exercises UI state only.

Source index (symbol@line): `PhonePairingScreenTest@9`, `waitingStateOffersStatusRefresh@13`.

### [SeriesDetailsScreenTest.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/androidTest/java/com/oh/tv/ui/SeriesDetailsScreenTest.kt)

Cached episode and retry actions cover UI continuity after failure.

Source index (symbol@line): `SeriesDetailsScreenTest@16`, `cachedEpisodeAndDetailRetryRemainAvailableAfterPlaybackFails@29`, `cachedEpisodeCanBeSelectedAgainAfterAPlaybackError@52`, `initialFailureOffersRetryAndShowsLoading@69`.

### [SettingsScreenTest.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/androidTest/java/com/oh/tv/ui/SettingsScreenTest.kt)

Confirms account removal requires confirmation; durable cleanup belongs to L4/L5.

Source index (symbol@line): `SettingsScreenTest@15`, `onlyWorkingSectionsRemainAndAccountRemovalRequiresConfirmation@18`.

### [ChannelNumberingTest.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/test/java/com/oh/tv/data/ChannelNumberingTest.kt)

Raw row offsets determine fallback numbering across batches. Preserve offsets when counting rejected rows.

Source index (symbol@line): `ChannelNumberingTest@6`, `firstBatchUsesOriginalRowPositions@7`, `nextBatchStartsAfterAllPreviousRawRowsIncludingSkippedOnes@12`.

### [MovieEnrichmentFreshnessTest.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/test/java/com/oh/tv/data/MovieEnrichmentFreshnessTest.kt)

Covers stale movie match inputs when ID, title or year changes.

Source index (symbol@line): `MovieEnrichmentFreshnessTest@8`, `movie@9`, `cacheFieldsDoNotChangeProviderIdentity@18`, `rejectsMetadataForMovieWhoseTmdbIdChangedDuringRefresh@22`, `rejectsLateMetadataWhenTitleOrYearChanges@26`, `rejectsMetadataWhenProviderRemovedTmdbId@31`.

### [PlaybackPolicyTest.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/test/java/com/oh/tv/data/PlaybackPolicyTest.kt)

Checks completion threshold and resume behavior outside transport.

Source index (symbol@line): `PlaybackPolicyTest@8`, `marksNinetyPercentAsComplete@9`, `resumesMeaningfulIncompleteProgressOnly@14`.

### [SeriesEpisodesTest.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/test/java/com/oh/tv/data/SeriesEpisodesTest.kt)

Only explicit empty episode data may clear; checks provider IDs and season fallback.

Source index (symbol@line): `SeriesEpisodesTest@8`, `onlyAnExplicitEmptyMapClearsEpisodes@9`, `providerIdsAndSeasonFallbackSurviveParsing@25`.

### [SyncSummaryTest.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/test/java/com/oh/tv/data/SyncSummaryTest.kt)

Failed, ready and stale usability plus three visible scopes. Distinguish successful empty in the L4/UI flow.

Source index (symbol@line): `SyncSummaryTest@7`, `failedScopesDoNotMakeLibraryUsable@8`, `aCompletedContentScopeMakesLibraryUsable@14`, `retainedCacheKeepsLibraryUsableAfterRefreshFailure@18`, `exposesExactlyThreeUserFacingScopes@24`.

### [BoundedSubtitleDownloadTest.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/test/java/com/oh/tv/data/remote/BoundedSubtitleDownloadTest.kt)

Exercises exact byte cap, unknown length and early abort. Byte count does not validate subtitle format.

Source index (symbol@line): `BoundedSubtitleDownloadTest@9`, `acceptsExactlyAtLimit@10`, `rejectsOversizedBodyEvenWithoutContentLength@15`, `rejectsOversizedStreamWithoutReadingEntireResponse@21`, `read@24`, `enforcesProductionTwoMegabyteLimit@35`, `acceptsEmptyBody@44`.

### [HttpContentLengthTest.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/test/java/com/oh/tv/data/remote/HttpContentLengthTest.kt)

Checks required, duplicate, malformed and oversized lengths.

Source index (symbol@line): `HttpContentLengthTest@6`, `validBodyLength@7`, `postRequiresLength@11`, `malformedAndDuplicateLengthsAreRejected@16`, `oversizedBodyIsRejected@27`.

### [MovieSubtitleMatcherTest.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/test/java/com/oh/tv/data/remote/MovieSubtitleMatcherTest.kt)

Direct lookup and changed-identity fallback exercise ordering; adapter must distinguish failed search from empty result.

Source index (symbol@line): `MovieSubtitleMatcherTest@7`, `directSubtitleMatchDoesNotCallTmdb@8`, `search@13`, `resolve@19`, `noResultsRetriesWithResolvedImdbIdentity@33`, `search@37`, `resolve@43`, `unresolvedOrUnchangedIdentityDoesNotRepeatSearch@51`, `search@56`, `resolve@62`.

### [PairingConnectionLimiterTest.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/test/java/com/oh/tv/data/remote/PairingConnectionLimiterTest.kt)

Checks concurrent capacity and release; lifetime consumption is separate.

Source index (symbol@line): `PairingConnectionLimiterTest@7`, `rejectsClientsWhenAllSlotsAreOccupied@8`, `releasedSlotAllowsAnotherClient@15`.

### [PairingRequestBodyTest.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/test/java/com/oh/tv/data/remote/PairingRequestBodyTest.kt)

Checks partial reads and truncation as well as exact and empty bodies.

Source index (symbol@line): `PairingRequestBodyTest@9`, `exactBodyIsAccepted@10`, `truncatedBodyIsRejected@15`, `emptyBodyIsAccepted@19`, `partialReadsAreAssembled@23`, `read@26`, `read@27`.

### [StreamingArrayParserTest.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/test/java/com/oh/tv/data/remote/StreamingArrayParserTest.kt)

25,000 regular rows, max 300 per callback. No assertion on a single oversized row, trailing input or all-invalid rows.

Source index (symbol@line): `StreamingArrayParserTest@9`, `largePayloadIsConsumedInBoundedBatches@10`.

### [SubtitleCacheTest.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/test/java/com/oh/tv/data/remote/SubtitleCacheTest.kt)

Tests reuse of a nonempty cached file; does not validate that its contents match current remote data.

Source index (symbol@line): `SubtitleCacheTest@10`, `reusesDownloadedFileWithoutAnApiCall@13`.

### [TmdbMovieMatchTest.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/test/java/com/oh/tv/data/remote/TmdbMovieMatchTest.kt)

Covers suffix/year extraction, ambiguity, missing ID fallback versus outage.

Source index (symbol@line): `TmdbMovieMatchTest@13`, `stripsProviderSuffixesAndExtractsYear@14`, `onlyAcceptsAnUnambiguousTitleAndYear@19`, `fallsBackToTitleForMissingIdButNotForAnOutage@30`.

### [TolerantParsingTest.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/test/java/com/oh/tv/data/remote/TolerantParsingTest.kt)

Checks supported string/number/boolean shapes. Preserve known coercions while defining rejection of lossy identifiers.

Source index (symbol@line): `TolerantParsingTest@9`, `acceptsStringAndNumberIdentifiers@10`, `acceptsLegacyBooleanShapes@18`.

### [UrlToolsTest.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/test/java/com/oh/tv/data/remote/UrlToolsTest.kt)

Tests base paths, credentials in authority, path encoding and redaction.

Source index (symbol@line): `UrlToolsTest@9`, `normalizesServerAndRemovesPathsAndQueries@11`, `preservesProviderBasePath@16`, `normalizesMixedCaseHttpAndHttpsSchemes@21`, `acceptsAtSignsInPathQueryAndFragment@27`, `rejectsServerUrlsWithUserInfo@35`, `constructsEncodedPlaybackUrl@54`, `redactsQueryAndPathCredentials@68`.

### [XtreamGatewayTest.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/test/java/com/oh/tv/data/remote/XtreamGatewayTest.kt)

Fixtures cover legacy auth and series_id request construction. No live provider exercised.

Source index (symbol@line): `XtreamGatewayTest@11`, `authenticatesLegacyStringFieldsAndEncodesCredentials@12`, `requestsSeriesDetailsWithSeriesId@26`.

### [NavigationPolicyTest.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/test/java/com/oh/tv/ui/NavigationPolicyTest.kt)

Presentation destinations and return paths.

Source index (symbol@line): `NavigationPolicyTest@6`, `setupFlowHasNoLegacyOnboardingDestination@7`, `manualSetupBackReturnsDirectlyToPhonePairing@14`, `playerReturnsToExplicitOrigin@19`, `settingsReturnsToOpeningArea@25`, `searchAndMyListReturnToTheirCaller@29`, `browseScreensReturnThroughTheNewMediaHome@36`.

### [TvTextFieldNavigationTest.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/test/java/com/oh/tv/ui/TvTextFieldNavigationTest.kt)

Text cursor versus D-pad navigation behavior.

Source index (symbol@line): `TvTextFieldNavigationTest@11`, `verticalKeysLeaveSingleLineField@13`, `horizontalKeysLeaveOnlyAtTextBoundary@21`, `selectionAndNonDirectionalKeysStayInField@33`.

### [WatchlistFormattingTest.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/test/java/com/oh/tv/ui/WatchlistFormattingTest.kt)

Remaining-time formatting is presentation logic.

Source index (symbol@line): `WatchlistFormattingTest@7`, `remainingTimeUsesWholeMinutesAndNeverGoesNegative@8`, `progress@13`.

### [domain.rs](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/rust/domain/tests/domain.rs)

Domain assertions cover acceptance/removal, identities, matching, pairing, sync and personal policy. Reuse as semantic oracles while testing L6 mapping separately.

Source index (symbol@line): `account@5`, `key@8`, `profile@14`, `reply@22`, `auth_and_removal@30`, `provider@56`, `candidate@83`, `matching@93`, `details@123`, `enrichment_and_refresh@138`, `episode@188`, `playback_and_identity@195`, `favorites@245`, `sync_outcomes@259`, `pairing@287`, `discovery@314`, `bounded_snapshot@351`, `Cache@352`, `browse@356`, `ordering@386`, `focus_and_tracks@439`, `unique_accounts_and_opaque_ids@472`, `catalog_replacement_contract@479`, `display_date_uses_calendar_validity_without_mutating_sources@499`, `match_generation_is_owned_by_the_current_vod@535`, `active_authentication_is_authoritative_over_past_expiry@574`, `shared_search_history_is_account_scoped_and_removed_with_account@592`.

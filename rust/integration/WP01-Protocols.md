# Protocol and platform inspection

Pass 1 indexed entry points, wire representations and dependencies. Pass 2 traced validation, failure semantics and ownership against callers. Line references use the approved baseline. Ownership describes the proposed split.

### [index.html](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/main/assets/pairing/index.html)

Phone form loads local assets. Treat field collection as a browser concern and the submitted representation as the wire contract.


### [link.css](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/main/assets/pairing/link.css)

Pairing stylesheet is a served resource. Styling has no authority over session validity.


### [link.js](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/main/assets/pairing/link.js)

Phone retrieves session parameters and encrypts chunks before submission. Both the script and public key arrive through the same HTTP origin. L7 needs an independently authenticated trust path before L6 can claim peer authentication.

Source index (symbol@line): `bytesToBase64@6`, `base64ToBytes@11`, `bytesToBigInt@12`, `bigIntToBytes@13`, `modPow@17`, `randomNonZero@28`, `encryptChunk@37`, `normalizedCode@47`.

### [SeriesEpisodes.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/main/java/com/oh/tv/data/SeriesEpisodes.kt)

Converts nested season lists into account/series-scoped episode rows. Requires a scalar episode ID and rejects a nonempty outer map yielding zero episodes. Validate the complete payload before L5 replaces episodes.

Source index (symbol@line): `parseSeriesEpisodes@8`.

### [HttpContentLength.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/main/java/com/oh/tv/data/remote/HttpContentLength.kt)

Content-Length accepts exactly one decimal value and distinguishes absent, invalid and oversized values. L6 owns framing, L7 the socket.

Source index (symbol@line): `HttpContentLength@4`, `Result@5`, `Valid@6`, `Invalid@7`, `TooLarge@8`, `parse@11`.

### [LocalPairingServer.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/main/java/com/oh/tv/data/remote/LocalPairingServer.kt)

Server bounds active sockets and request sizes. The deadline uses wall time for code checks. Successful channel enqueue does not consume the active code. Preserve single-use acceptance in L3 and bind listener lifetime in L7.

Source index (symbol@line): `validatedPairingChunks@29`, `LocalPairingSession@38`, `LocalPairingServer@44`, `start@56`, `awaitSubmission@79`, `stop@84`, `acceptLoop@94`, `handleClient@111`, `sessionInfo@145`, `submit@155`, `validCode@167`, `asset@174`, `resource@179`, `respond@184`, `readHeaders@192`, `localIpv4Address@204`, `readExactBody@224`.

### [MovieSubtitleMatcher.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/main/java/com/oh/tv/data/remote/MovieSubtitleMatcher.kt)

Uses IMDb, TMDB or title/year parameters in order. A second lookup occurs after an empty result and a changed identity. The result cache keys languages and search parameters. Lookup order belongs to L4, network search to L6.

Source index (symbol@line): `SubtitleMovie@8`, `SubtitleMatch@9`, `searchParameters@11`, `SubtitleLookup@18`, `search@19`, `MovieIdentityLookup@22`, `resolve@23`, `MovieSubtitleMatcher@26`, `find@32`.

### [NetworkModels.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/main/java/com/oh/tv/data/remote/NetworkModels.kt)

Account input and provider results share a boundary with typed provider failures. Preserve invalid, expired, malformed and network distinctions when mapping to L3.

Source index (symbol@line): `AccountInput@3`, `AuthResult@10`, `TmdbMetadata@17`, `ProviderFailure@31`, `InvalidCredentials@32`, `Expired@33`, `Http@34`, `Malformed@35`, `Network@36`.

### [OpenSubtitlesGateway.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/main/java/com/oh/tv/data/remote/OpenSubtitlesGateway.kt)

Search drops entries lacking file ID. Download validates the initial HTTPS host and bounds streamed bytes even with unknown length. Disk caching is coupled to Android AtomicFile and numeric file ID. Keep storage outside L6.

Source index (symbol@line): `OpenSubtitlesGateway@18`, `search@24`, `cachedDownload@46`, `download@67`, `readBoundedSubtitle@95`.

### [PairingConnectionLimiter.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/main/java/com/oh/tv/data/remote/PairingConnectionLimiter.kt)

Semaphore acquisition caps concurrent clients. This does not measure submissions per session or per interval.

Source index (symbol@line): `PairingConnectionLimiter@6`, `tryAcquire@9`, `release@11`.

### [StreamingArrayParser.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/main/java/com/oh/tv/data/remote/StreamingArrayParser.kt)

Moshi reads one whole JSON value per row. Batch count limits row count only. Empty maps disappear before the sink can distinguish rejected data from a valid empty catalog.

Source index (symbol@line): `StreamingArrayParser@8`, `forEachBatchSuspending@9`.

### [TmdbGateway.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/main/java/com/oh/tv/data/remote/TmdbGateway.kt)

A direct movie ID precedes title/year lookup. Movie 404 permits fallback. Multipage or ambiguous searches yield no match. Details substitute the request ID for missing response ID. L6 validates wire identity, L3 owns the matching decision.

Source index (symbol@line): `TmdbGateway@12`, `movie@18`, `series@19`, `matchMovie@21`, `details@46`, `MovieNotFound@78`, `movieSearchTerms@84`, `uniqueMovieMatch@95`, `normalized@96`.

### [TmdbTrailerGateway.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/main/java/com/oh/tv/data/remote/TmdbTrailerGateway.kt)

Filters video service, type and key. Failed lookup and absent suitable trailer converge on null. Preserve those outcomes separately at the network boundary.

Source index (symbol@line): `TmdbTrailerGateway@12`, `trailerKey@16`.

### [UrlTools.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/main/java/com/oh/tv/data/remote/UrlTools.kt)

Normalizes provider bases and encodes playback path segments. Playback URLs carry credentials. L6 constructs the reference and L7 controls its use and lifetime.

Source index (symbol@line): `UrlNormalizer@6`, `normalize@7`, `PlaybackUrlFactory@28`, `live@29`, `movie@32`, `episode@35`, `media@38`, `SensitiveRedactor@49`, `redact@53`.

### [XtreamGateway.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/main/java/com/oh/tv/data/remote/XtreamGateway.kt)

Auth defaults an unparseable flag to false. Generic decode exceptions become network errors. Catalog ResponseBody transfers closure responsibility to caller. No whole-call deadline, intentionally accommodating Room work during streaming.

Source index (symbol@line): `XtreamGateway@12`, `authenticate@24`, `openArray@51`, `seriesInfo@61`, `execute@69`, `ProviderException@90`, `asMap@93`, `asList@94`, `asString@95`, `asLong@102`, `asInt@107`, `asDouble@108`, `asBoolean@113`, `safeNetworkMessage@119`.

### [CredentialVault.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/main/java/com/oh/tv/security/CredentialVault.kt)

Uses AndroidKeyStore for the encryption key. Save and remove use a caller-provided alias. L7 owns the credential capability and L4 owns account lifecycle coordination.

Source index (symbol@line): `XtreamCredentials@13`, `CredentialVault@15`, `save@19`, `load@30`, `remove@40`, `key@44`.

### [PairingCrypto.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/main/java/com/oh/tv/security/PairingCrypto.kt)

Decrypts bounded RSA ciphertext chunks and constructs account input. Crypto success alone does not bind the phone to the intended TV. L7 owns key material.

Source index (symbol@line): `PairingCrypto@11`, `decrypt@16`, `create@39`, `dropLeadingZero@46`.

### [SubtitleCredentialStore.kt](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/main/java/com/oh/tv/security/SubtitleCredentialStore.kt)

Stores a separate subtitle API key. Blank input clears the preference and load failure returns null. L6 needs only scoped access to the secret.

Source index (symbol@line): `SubtitleCredentialStore@14`, `key@18`, `save@30`, `load@42`, `isConfigured@56`.

### [network_security_config.xml](https://github.com/OmranHakami/IPTV/blob/e7991547704da5b36670b69fe5a19a8769a58c9d/app/src/main/res/xml/network_security_config.xml)

Android permits cleartext globally. An Android policy file alone supplies no transport enforcement for a future native HTTP stack.


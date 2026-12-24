# Tonight task-specific agent reference

Read the relevant sections when required by [repository guidance](../AGENTS.md)
and [project guidance](../AGENTS.project.md). These sections were relocated from
those files during the December 24, 2026 harness maintenance pass; their rule
bodies are preserved, with relative Markdown links adjusted for this location.
Plain file paths are relative to the repository root unless stated otherwise.

Current scope, safety requirements and owner direction in the guidance files
still control. A dated receipt or prior approval is evidence only and never
authorizes a new action. Verify current code and live state before new claims.

## Current product phase

Tonight is in its first recommendation milestone, built on the completed local-library foundation.

Current scope:

- Native SwiftUI app for iPad and iPhone, with iPad-first navigation and layout
- Native Apple TV presentation sharing the existing collections and engines; see `docs/APPLE_TV.md`
- Local SwiftData movie library
- Paste, parse, review, and bulk-import workflow
- Bearer-token TMDB search, matching, details, credits, and artwork enrichment
- Duplicate prevention and preserved unresolved/failed entries
- Safe automatic retry and user-confirmed TMDB matching for unresolved entries
- Local Library search, watched-state filtering, multi-field ordering, and an explicitly reshuffled order
- Local, explainable recommendation selection with controlled randomness
- Human mood profiles, optional tuning choices, rotating recommendation lanes, and persistent progress through the library before repeating movies
- Persisted recommendation responses and movie-level watched/liked/disliked taste signals
- Private CloudKit library sync through CKSyncEngine; local SwiftData storage remains usable offline, with durable outbox entries saved alongside movie edits
- A medium WidgetKit widget showing the top persisted Tonight recommendation
- A disposable, cached Apple $4.99 Deals catalog with TMDB enrichment, ownership badges, and taste-based ranking
- Functional Tonight, Library, Deals, History, and Settings screens
- TV collection and viewing sessions within Tonight/Library/History, using a Movies / TV Shows switch

Explicitly out of scope:

- AI/LLM integration
- Free-form mood interpretation, collaborative filtering, or cloud-trained personalization
- TMDB discovery outside imported titles and the explicit current Apple Deals enrichment context
- Streaming availability, custom accounts, social features, reviews, trailers, external ratings, and purchase/rental links outside the explicit Apple $4.99 deal link

## Architecture snapshot

- `TonightApp` owns the root SwiftData model container for `Movie` and `RecommendationEvent`.
- `AppRootView` uses native `.tabBarOnly` `TabView` navigation on iPad for the system's floating top tab bar, without a sidebar or sidebar toggle. Each iPad tab owns its navigation stack. Preserve the existing iPhone bottom tabs and regular-width adaptation.
- SwiftData `Movie` records represent both enriched and unresolved personal-library entries.
- `RecommendationEngine` combines a human mood profile with runtime, watch state, era, language, quality evidence, cast/director familiarity, local response history, and controlled randomness from a credible shortlist.
- Each recommendation set contains a Best Fit plus two rotating lanes such as Hidden Gem, Short & Sharp, Comfort Rewatch, Different Decade, Deep Cut, or Wildcard.
- `RecommendationEvent` records each generated pick, its selected mood, and the user’s accepted, rejected, not-tonight, or watched response.
- `LibrarySyncCoordinator` exchanges versioned movie records through CKSyncEngine in the private `TonightLibraryV1` zone. `LibrarySyncStore` saves local movie edits and pending uploads together; metadata, watched state, taste, and library membership merge independently.
- Legacy iCloud key-value watched records are read once during initial library migration, then the full library sync owns watched state.
- `LibraryArtworkCache` retains downloaded TMDB artwork locally and prefetches with bounded concurrency.
- The `TonightWidgetExtension` reads a compact App Group snapshot published by the app; it never opens SwiftData or receives the TMDB credential.
- `MovieImportParser`, `MovieTitleNormalizer`, `LibraryDuplicateDetector`, `MovieMatcher`, and `LibrarySort` are deterministic logic boundaries.
- `TMDBClient` owns URLSession requests and maps dedicated TMDB DTOs into rich local movie values.
- `TMDBMatchResolver` combines deterministic search-result matching with a narrow alternative-title confirmation from the selected movie-details response.
- `AppleMovieDealsProvider` is the only boundary that knows Apple’s public collection URL and page structure; it follows the collection’s pagination to completion, emits normalized deal records, and verifies the collection/link price context.
- `MovieDealsRepository` loads the disposable cache, reuses existing library/cached metadata, and performs bounded TMDB enrichment outside views.
- `DealsViewModel` loads cached results immediately, enforces a six-hour refresh lifetime, and preserves cached results with a visible warning when refresh fails.
- `ImportViewModel` coordinates review state, per-entry progress, partial failure handling, and SwiftData insertion.
- `UnresolvedMatchViewModel` retries only unambiguous results and coordinates editable, user-confirmed matching into existing movie records.
- Views read already-persisted details and never refetch TMDB merely because a detail screen opens.

## TV behavior invariants

- TV is an explicitly supported owned-library recommendation pool, separate from movies and Deals. `TVLibraryStore` owns a versioned local TV file and its atomic sync outbox; do not migrate or repurpose existing movie records for TV. `TVSyncCoordinator` uses the same private iCloud container in a separate `TonightTVLibraryV1` zone. TV shows, owned seasons, viewing styles, familiarity, favorites, pause state, episode progress, and viewing history sync. Planned sessions, suggestions, moods, and layouts remain local; movie CloudKit sync and the movie widget remain unchanged.
- Back up the original TV file before initial sync, merge initial libraries by TMDB identity, retain each device's existing local show IDs, and never clear a populated collection after an empty cloud fetch. Retain membership/history tombstones and resolution redirects. Keep metadata, ownership, and progress revisions independent. Pause on an account change, unsupported payload, or unexpected cloud reset rather than uploading to a different account or recreating lost cloud data.
- Preserve season limits on import and reimport. Unannotated ownership freezes to the initially matched aired regular seasons; never silently add future seasons or specials. Only fully loaded, matched, owned, aired episodes qualify for sessions.
- TV series with meaningful match ambiguity require manual selection. Preserve unresolved titles and successful season downloads when later requests fail. Use the existing device Keychain credential only.
- TV rediscovery is the default for familiar shows: short consecutive runs of up to two episodes within one owned season, or up to three standalone episodes. All suggestion slots rotate; Continue Watching lives separately and advances an explicit saved position. Shows marked new to the user stay in order. Persist show/episode browsing evidence locally without treating offers as watches. Episode-description theme links must be explainable and evidence-based. Starting a TV plan never marks it watched. Rediscovery history must not move a separate continuation point; preserve history, legacy saved plans, partial-session markers, and undo behavior across the additive upgrade.

## UX and accessibility rules

- Prioritize artwork, typography, generous regular-width spacing, and native navigation.
- Do not use sparkle, magic-wand, or decorative star symbols in the UI or widget. Prefer film, clapperboard, and playback symbols. Keep stars only when they convey an actual numeric rating.
- Explicit Final Cut and Redux entries have separate edition identities, synced metadata, runtimes and personal state even when TMDB groups them under one film. Ordinary movie record names remain unchanged.
- Use an adaptive poster grid; unresolved entries need a clear non-artwork state.
- Keep Shuffle directly available in the Library toolbar; present watched-state filtering and multi-field sorting with contextual direction labels in a native, accessible options sheet.
- Keep configured TMDB settings compact; reveal the secure token field only while adding or explicitly updating the credential.
- Keep iPad primary navigation together in the native top tab bar, without custom pill drawing, a sidebar option, or third-party navigation dependencies.
- Keep import progress textual as well as visual so status never relies only on color or an icon.
- Use semantic buttons and native controls, useful accessibility labels/hints, Dynamic Type text styles, and sufficiently large tap targets.
- Keep empty, loading, failure, and missing-configuration states plain-language and actionable.
- Preserve dark and light appearance without hard-coded backgrounds that reduce readability.

## Testing priorities

- Import parsing: whitespace, empty lines, duplicate input, year extraction, and basic comma separation
- Duplicate detection: TMDB ID first, normalized title/year fallback
- TMDB matching: exact and canonical-equivalent titles, mainstream/obscure duplicate ranking, remakes/ambiguous titles, supplied-year selection, alternative-title confirmation, and no-match behavior
- Unresolved matching: safe title cleanup, unique exact results, ambiguous-result confirmation, and in-place enrichment
- Unresolved detail recovery: a selected unmatched library movie opens its prefilled manual TMDB search and returns enriched without replacing personal history
- Library browsing: metadata search, watched-state filters, title/year/added/runtime/rating/last-watched ordering with missing values last, and stable explicit shuffle ranks
- Bulk import: one-item failure does not prevent later entries, and unresolved input is preserved
- Persistence/startup: saved library survives container recreation/relaunch
- iPad navigation: all five top tabs remain reachable in portrait and landscape, with working detail/back navigation and no sidebar toggle; iPhone retains bottom tabs
- Recommendation selection: resolved-only eligibility, distinct picks, human mood scoring, tuning filters, rotating lanes, diversity, disliked exclusion, fixed-seed reproducibility, full-library browsing without repeats, sparse-pool exhaustion, and persisted exposure exclusion
- Recommendation persistence: generated events with mood, responses, and watched/liked/disliked signals survive relaunch
- Library sync: additive migration and backups, initial union without duplicates, metadata/watch conflict independence, deletion and reimport, unresolved redirects, ambiguous-title preservation, durable outbox recovery, account isolation, offline catch-up, and physical iPad/iPhone convergence
- Widget snapshot persistence: binary property-list round trip, pick removal, empty state, artwork fallback, and app-to-widget refresh
- Apple deal parsing: expected collection identity, verified $4.99 purchase links, order, duplicate IDs, changed markup, and valid empty catalogs using local fixtures rather than the live site
- Deals behavior: disposable cache round-trip, cached fallback, missing-credential preservation, bounded TMDB handoff, In Library detection, and recommendation candidate ranking

## Version display convention

- Display the installed version only in the system Settings app under Apps > Tonight, as a read-only Version row formatted `version (build)`, matching the user's Apple-app convention. Do not add an in-app version label.
- `project.yml` owns `MARKETING_VERSION` and `CURRENT_PROJECT_VERSION` for both app and widget. Increment the build number for each changed build delivered to devices; use the same artifact/version on iPad and iPhone. Relaunching an unchanged build does not require a bump.
- The build generates `Settings.bundle/Root.plist` from the template using the processed app Info.plist. Never persist the displayed version in UserDefaults or require first launch to populate it.
- Validate that the built app, widget, and Settings Version row agree before installing or publishing.

## Build and run notes

- Project: `Tonight.xcodeproj`
- Scheme: `Tonight`
- Apple TV scheme/target: `TonightTV`, tvOS 18.0+, physical-device acceptance; iCloud library setup only, with manual additions on iPhone/iPad
- Widget target: `TonightWidgetExtension` (`systemMedium` only)
- Platforms: iPadOS and iOS (`TARGETED_DEVICE_FAMILY = 1,2`)
- Deployment target: iOS 18.0
- Toolchain baseline at project creation: Xcode 26.6 / Swift 6.3.3
- The Xcode project is generated from `project.yml`; persistent build or signing changes belong there rather than only in the generated `.xcodeproj`.
- Automatic device signing uses development team `H7LG8SK72M`; the team identifier is not a credential or private key.
- Warning policy: zero warnings caused by Tonight code
- Generic build: `xcodebuild -project Tonight.xcodeproj -scheme Tonight -destination 'generic/platform=iOS Simulator' clean build`
- Tests: `xcodebuild -project Tonight.xcodeproj -scheme Tonight -destination 'platform=iOS Simulator,id=4B92A000-EEE2-4682-B9C5-882C4178A250' test`

## Release-level milestone checks

- Launch and navigate on both iPad and iPhone simulators.
- Exercise editor-to-review import with a substantial list.
- Verify the missing-token path without a credential.
- With a Keychain-configured credential, verify an obvious match, rich details/credits, poster/backdrop loading, unresolved preservation, duplicate re-import, and relaunch persistence.
- Verify automatic retry resolves only unambiguous entries and the one-by-one queue supports editing a query, choosing a candidate, skipping, and relaunch persistence.
- Verify Library search, watched-state filters, every sort field and direction, and repeated shuffle ordering on both regular and compact widths.
- Exercise every mood and tuning option against a varied resolved library, confirm rotating lanes remain truthful, refresh through the pool without repeats, record each response type, and verify exhaustion, History, and relaunch persistence.
- Open Deals on iPad and iPhone, verify the live or cached catalog, poster enrichment, Not in Library (default)/Recommended/All filters, manual refresh, Apple link behavior, and graceful offline/format-change messaging.
- Re-check VoiceOver labels, Dynamic Type, light/dark appearance, and destructive confirmation.

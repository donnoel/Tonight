# Tonight Project Guide for Agents

## Task-specific reference

Read the matching sections of [the agent reference](docs/AGENT_REFERENCE.md)
before work in that area. Relocated contracts remain mandatory; refresh dated
state before making release or acceptance claims.

| Work | Reference sections |
| --- | --- |
| Product scope, navigation, models, import, recommendations, Deals, sync or widgets | Current product phase; Architecture snapshot |
| Any TV library, matching, ownership, sync, progress or recommendation change | TV behavior invariants |
| User-facing UI or widget changes | UX and accessibility rules |
| Validation | Testing priorities |
| Build, signing, version, installation or release | Version display convention; Build and run notes; Release-level milestone checks |

The shared Apple target guide in `AGENTS.md` owns current local compilers and
destinations; historical command examples do not override it.

## Product intent

Tonight is a personal recommendation app for owned movies and TV shows. Its defining product rule is that recommendations come from the user's own imported collections. TMDB enriches those collections with metadata and artwork; it never decides what the user owns and must not become the library source of truth.

Success for the current milestone means the established library remains reliable while Tonight produces explainable, responsive recommendations from resolved movies the user owns and can separately rank Apple’s current U.S. $4.99 purchase collection without treating deals as owned movies.

## Work tracking

- [GitHub Issues in donnoel/Tonight](https://github.com/donnoel/Tonight/issues) are the source of truth for outstanding bugs, UI polish, features, and implementation/acceptance tasks.
- Review existing issues before planning or filing work; update the relevant issue with implementation and validation evidence. Keep proposals distinct from authorized implementation and completed work distinct from pending acceptance.
- Keep setup, architecture, decisions, and dated delivery evidence in documentation, with links to the owning issues. Do not maintain competing Markdown task lists or backlog status copies.

## Behavior invariants

- TV uses a separate owned-library store and sync zone. Before any TV change, read the mandatory [TV behavior invariants](docs/AGENT_REFERENCE.md#tv-behavior-invariants); preserve owned/aired episode eligibility, account separation, tombstones and user progress.

- The local imported library is the source of truth for owned movies.
- TMDB is metadata enrichment only.
- Never silently discard an imported title because it is ambiguous, not found, unauthenticated, offline, or failed.
- Do not blindly accept the first search result when meaningful ambiguity remains.
- Automatic matching may treat leading articles, `and`, common number words/digits, and trailing Roman numerals/digits as equivalent title forms.
- When equivalent search results collide, popularity and vote evidence may reject an obscure duplicate, but established remakes must remain ambiguous without a supplied year.
- Alternative titles may resolve a no-match or scored ambiguity only when exactly one of the top relevant candidates confirms the imported title; direct same-title ambiguity must remain unresolved.
- A matched TMDB ID plus an explicitly named cut is the strongest duplicate key; normalized title plus year is the pre-resolution fallback.
- Importing the same library twice must not create duplicate movies.
- Failure for one title must not terminate the rest of a bulk import.
- Authentication and rate-limit failures are batch-level failures: stop without creating one failed library record per title.
- Automatic rematching must still reject meaningful ambiguity; manual matching requires an explicit candidate choice and confirmation.
- Resolving a match enriches the existing record in place and preserves personal history fields.
- A missing TMDB credential must not prevent app launch or local library access.
- Never print or show the TMDB credential.
- Stored rich metadata should power library/detail UI without redundant detail requests.
- Library sorting and shuffling change presentation order only; they must not rewrite movie records or personal history.
- Clearing the library requires explicit confirmation that removals propagate to other synced devices.
- Movie recommendations must select only resolved, non-disliked records already present in the local library.
- Deals are the only recommendation pool outside the owned collections: their candidates are the current Apple $4.99 catalog, while the personal movie library and recommendation history remain the taste source.
- Deal refreshes must never insert, update, or delete personal-library records.
- Apple deals without a confident TMDB match remain visible; one failed enrichment must not prevent the remaining catalog from loading.
- An In Library badge may use exact TMDB identity or a unique normalized title/year fallback, but must not guess when ownership is ambiguous.
- Mood profiles establish a credible candidate pool from local genres, overview intensity signals, and explicit favorites before taste, cooldown, and rotating lanes rank candidates. Never fill a sparse mood pool with off-mood movies; return fewer picks or a clear empty state. Anything and Surprise Me remain broad, with Surprise Me favoring discovery.
- Changing the mood immediately generates a matching set without recording the previous picks as Not Tonight. Saved picks from another mood must not remain displayed.
- Under Two Hours and Unwatched Only are hard tuning filters; Something Older and More Adventurous are ranking and lane preferences.
- Best Fit balances explicit taste, mood, watch state, quality evidence, and recency; the other two lanes must truthfully match their displayed perspective.
- Show every available movie before repeating any, then continue automatically. Persist browsing progress with recommendation events across refreshes and relaunches; never reset by day or mood/runtime filter changes. A final set may contain fewer than three movies. Legacy history and lifetime recommendation counters must not permanently exhaust the library. Keep this automatic, with no user-facing rounds, resets, or extra controls. Continue honoring watched-state and eligibility filters.
- Not Tonight immediately removes the pick from Tonight and its widget; the movie remains available in Library. Keep exposure and skipped-response records for recommendation rotation, but show only chosen/watched actions in movie History, grouped by day. Include explicit Library watched state without duplicating the same recommendation action. New responses capture an immutable action date; legacy events fall back to their recommendation date. Not Interested remains a user-controlled exclusion.
- A recommendation set should reduce repeated genres, directors, principal cast, and decades when credible alternatives exist.
- Recommendation responses and watched/liked/disliked taste signals must persist locally and remain user-controlled.
- Choosing a recommendation for tonight must immediately mark that movie watched while preserving the accepted response in History.
- The widget must show the top eligible pick from the latest successfully saved recommendation set, promote an alternate after watched or rejected movies are removed, and degrade to a useful empty state when no snapshot is available.

## TMDB boundary

- Authentication uses the TMDB API Read Access Token as a Bearer token.
- The user enters the token in Settings; store it as a generic-password Keychain item with `kSecAttrAccessibleWhenUnlockedThisDeviceOnly` accessibility.
- Never place the token in source, project configuration, Info.plist, UserDefaults, logs, or Git. Never reveal the saved value in the UI.
- Keychain access failures must leave the local library usable and produce an actionable user-facing state.
- Supported API work is imported-title search plus full details with credits and alternative titles, using append-to-response where it prevents redundant calls.
- Image URL construction stays centralized and uses context-appropriate poster/backdrop sizes.
- Treat missing credentials, 401/403 responses, transport errors, non-2xx responses, and decoding failures as explicit user-facing states without exposing request secrets.

## Persistence and concurrency rules

- Keep SwiftData access and UI-observed import state on the main actor.
- Keep TMDB request/DTO work outside views and safe to call with async/await.
- Save useful progress during a bulk import so one later failure does not roll back earlier successes.
- Preserve and update personal history fields deliberately: watched state/dates, rating, liked/disliked, recommendation count, and recommendation dates.
- Share only display-ready recommendation snapshots with the widget through `group.com.donnoel.Tonight`; the app’s SwiftData store remains authoritative.
- Sync imported movie details, artwork references, watched state, movie taste, and browsing progress through the same private iCloud account. Combine shown-movie progress across devices without allowing stale copies to rewind it. Recommendation cards/responses, mood/tuning/layout settings, and the TMDB credential remain device-local. Counts converge after iCloud sync when filters match; offline devices retain local progress until they reconnect.
- Keep SwiftData automatic CloudKit mirroring explicitly disabled (`cloudKitDatabase: .none`); the separate sync service owns CloudKit traffic.
- Back up the original local store before additive sync-model migration and export the library before seeding the sync outbox. Never replace a populated library with an empty cloud response.
- Preserve deletion tombstones and redirects for resolved titles so older offline devices cannot resurrect removed or unresolved copies. Pause on an unexpected cloud reset or iCloud account change; never upload an existing account library to another account.

## Output expectations per patch

Provide:

- Summary of change
- Major files modified
- Validation performed and exact result
- Migration or persistence considerations
- Accessibility notes for user-facing work
- Anything skipped or unverified
- Commit message suggestion when useful

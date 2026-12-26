# Badminton tournament manager — database design v1.2

## Scope

- PostgreSQL + Prisma ORM 7 
- Organizer-only accounts
- Multiple organizers per tournament
- Manual participant and result entry
- Custom singles/doubles events and scoring
- Seeded single elimination and round-based four-division Drop Flight
- Dynamic manual court assignment, ranked ready queue and shareable published pages.
- **Round robin/group knockout and automated scheduling are reserved for later work.**

## Files and setup

- Configure the Prisma 7 datasource URL separately in prisma.config.ts; reconcile the four authentication models with Better Auth's generated schema for the actual selected plugins before creating the initial migration.
- Generate the initial migration in create-only mode. Append the companion SQL after the generated table and foreign-key definitions, inspect it, and test against an empty PostgreSQL database before applying it to persistent data.
- Keep and review supplemental SQL when generating later migrations, particularly partial unique indexes, CHECK constraints and deferrable result-entry foreign keys. Reconcile the previous draft schema and supplemental SQL with the graph and operations models below before generating migrations. They are not all represented by the Prisma model.
- Store all timestamps as timezone-aware instants; use Tournament.timeZone (IANA name) for display.

## Authorization model

TournamentMembership is the authoritative join table. One OWNER is created with the tournament in the same transaction. Additional ORGANIZER members can edit operational data, publish, and enter scores. Only OWNER can manage invitations, memberships, ownership transfer, or archival. Exactly one owner must always remain; the database partial unique index enforces at most one, and the locked service transaction enforces at least one.

Invitations are addressed to verified email accounts, expire, and store a hash of an opaque high-entropy token (never plaintext). Normalize emails consistently with Better Auth. Accept an invite only by a currently authenticated user with the matching verified email, atomically inserting the membership and marking the invitation accepted. Rotate or revoke earlier invitations when reissuing, and prevent repeated acceptance.

All protected routes authorize from the server-side session and membership, including nested IDs. Public endpoints are **read-only** and expose only **published nonarchived tournaments** and **published/in-progress/completed** events, with explicitly allowlisted display fields.

## Strong integrity versus service rules

Composite foreign keys tie an Entry to its Event and Tournament, EntryMember to its Entry and Participant in that same tournament, Bracket/Match/MatchSlot to the correct Event and draw revision, and CourtAssignment to a match and court in the same Tournament. Repeated scope IDs are intentional because they enable database-enforced tenant consistency.

The database enforces unique seed numbers per event (multiple unseeded entries allowed), unique participant registration per event, unique bracket keys per event draw revision, unique match/round positions per bracket, one slot per side, slot source and resolution shapes, at most one destination per upstream outcome (winner and loser independently), unique scores per game, nonnegative scores, and one active assignment for each court and match.

Service transactions must enforce the exact one/two member count against Event.entryType; valid event/tournament lifecycles; entry limits and active status; seeds valid for the entrant count; two slots per match; acyclic dependencies across the entire event graph (local round numbers alone are insufficient); source outcomes matching resolved slots; full scoring-rule validation; event completion; and cross-match player conflict prevention. Do not identify a participant by name alone.

## Draw and scoring

The [bracket engine design](bracket-engine.md) defines format-specific graph construction, deterministic bye handling and advancement. The following is the intended relational model (documentation only; update Prisma and companion SQL during implementation).

### Draw model

| Entity | Key fields and relationships |
| --- | --- |
| Event | id, tournamentId, name, optional division (standalone label), entryType, format (SINGLE_ELIMINATION or DROP_FLIGHT), draft divisionLabels configuration, scoring rules, drawVersion, drawSeed, status. One shared registration pool per event. |
| Bracket | id, tournamentId, eventId, drawVersion, key (MAIN/A/B/C/D), displayName, status, champion resolution and nullable championEntryId. Unique (eventId, drawVersion, key). Single elimination has MAIN; Drop Flight has A/B/C/D. Empty and singleton continuation fields are valid; A/C qualification matches remain in their respective brackets. |
| Entry / EntryMember | Entry remains scoped to the event, not a bracket. Retain seed, status and member relations; an entry may occur in successive match slots but is registered only once. |
| Match | id, tournamentId, eventId, drawVersion, bracketId, roundNumber, position, status, version, resultType, nullable winnerEntryId and loserEntryId, readyAt/startedAt/completedAt timestamps. Unique (bracketId, roundNumber, position). Stable match labels include bracket key. |
| MatchSlot | matchId, side (A/B), eventId, drawVersion, sourceType (ENTRY, BYE, WINNER_OF_MATCH, LOSER_OF_MATCH), nullable sourceMatchId, nullable initialEntryId, resolution, nullable entryId. Unique (matchId, side). |
| Bracket champion slot | Immutable terminal source (a match outcome, direct entry or structural BYE), mutable resolution and entry. May be stored as a dedicated BracketTerminalSlot or equivalent columns on Bracket; it follows the same source and resolution rules. The championEntryId projection must agree with the resolved terminal slot. |
| GameScore | matchId, gameNumber, scoreA, scoreB. Unique (matchId, gameNumber); only for PLAYED results. |

Both slots and terminal champion destinations participate in the one-destination-per-outcome invariant: use an outcome feed relation with a unique (sourceMatchId, outcome) and exactly one destination, or equivalent PostgreSQL constraints spanning all destination types. An ordinary final outcome can feed a champion slot; an outcome must not simultaneously feed a champion and another match. Elimination can have no destination. The final physical representation of the terminal slot/feed relation will be chosen when implementing the Prisma schema; the logical rules here are mandatory.

### Slot and result integrity

- Immutable sources: ENTRY has initialEntryId and no sourceMatchId; BYE has neither; WINNER_OF_MATCH / LOSER_OF_MATCH have sourceMatchId and no initialEntryId. Preserve sources after publication and change only the resolution.
- PENDING implies entryId null and a not-yet-resolved feeder. RESOLVED_ENTRY implies a valid event-scoped entryId. RESOLVED_EMPTY implies entryId null and a resolved absence. An initial ENTRY resolves to its initial entry; a structural BYE resolves empty.
- Use composite foreign keys to ensure a source match, destination slot, bracket and entry all belong to the same event/tournament; feeder dependencies additionally share the same drawVersion. Enforce one winner and one loser destination independently, unique slot sides and valid source/resolution combinations.
- Match status WAITING/READY/IN_PROGRESS has no resultType or winner/loser; terminal COMPLETED requires a resultType. For PLAYED and WALKOVER, winnerEntryId/loserEntryId identify the two distinct resolved entries. For BYE, only winnerEntryId is set; for structural NO_CONTEST both are null. Where feasible, enforce winner/loser membership of match slots with deferrable composite FKs; verify two-slot cardinality, resolved outcomes, result consistency and graph acyclicity in services.
- A played result requires legal game scores. BYE, WALKOVER and NO_CONTEST have no GameScore rows. BYE and structural NO_CONTEST require engine resolution, no court or competitive start time; reject manual submissions. WALKOVER is explicit and a losing entry feeds a lower division only if still eligible.
- The winner of a bye goes along the winner path for that round; the losing destination resolves empty, never a phantom entry. BYE and NO_CONTEST do not count as played victories/matches or start an event/tournament. Derived results and slots are persisted, not inferred from null values on reads.
- Bracket terminal states distinguish PENDING from no champion (RESOLVED_EMPTY). A singleton can resolve straight from a feeder without a dummy match; an empty bracket has no champion. Event completion derives from all brackets, not only A's final.

### Draw revisions and scoring

The draw engine generates seed placement, validates seed ranges, and uses a deterministic random generator initialized from drawSeed; unseeded entrants are randomized. Store actual bracket topology and slot sources as the source of truth, so a future algorithm change cannot silently alter a published draw. drawVersion is incremented for each persisted regeneration. Entry edits, format/label changes, score-rule edits and draw regeneration are permitted only before draw publication; changes invalidate the unpublished draw. Delete old draft feed/terminal/slot/match/bracket records in dependency-safe order in a transaction before replacing them. The entire event revision is published together, including B/C/D with unresolved slots. No new Entry records are created by division drops.

The MVP supports configurable odd bestOf, pointsToWin, winBy, and optional pointCap. Event scoring is frozen after publishing the draw. A legal result is determined by server validation of the ordered game scores, never a client-selected winner. A win by score requires the target and margin unless the configured cap is reached; no games may follow the decisive game.

## Tournament metadata and match operations

| Entity | Logical fields / constraints |
| --- | --- |
| Tournament | Optional organizingClub (display text, not an organization account), venue, timeZone, publishedAt (retain after lifecycle advances). |
| Participant | Optional affiliation; nullable lastActivityEndedAt for queue ordering, updated only by accepted competitive operations, including direct PLAYED result entry and release of an active match/reset. |
| Match | readyAt = latest transition to READY on the published draw; startedAt = server-recorded court call/start (nullable for direct result); completedAt = server-recorded finalization (nullable until completed). Draft/automatic results never establish a competitive start time. |
| Court | id, tournamentId, name, active flag; unique name within tournament. |
| CourtAssignment | id, tournamentId, courtId, matchId, assignedAt, releasedAt (null while active); preserve history; partial uniqueness on current court and match. |

A new court assignment and match start are one mutation. Moving an active match closes the old assignment and opens the next; retain the original startedAt. Resetting a mistaken start releases its court and returns the match to READY with a fresh readyAt; preserve history/audit. A court with an active assignment cannot be deactivated or deleted. Historical courts remain available to completed match displays; no fabricated start time for direct READY results. Public timestamps are actual recorded times, not future timetable promises.

Queue priority is computed on read; no materialized rank or future reservation table. Under the tournament lock, derive participant availability from IN_PROGRESS matches (all EntryMembers across events), update lastActivityEndedAt for participants when active play ends or is reset, and update the clock on accepted direct PLAYED results. Direct WALKOVER without active play and automatic BYE/NO_CONTEST do not update the clock. Preserve/repair timestamps when correcting results; a correction must not manufacture later playing time. See [match operations](match-operations.md) for readiness, ranking and release semantics.

## Concurrency

Run all domain mutations touching a tournament in a short transaction coordinated by the same tournament-row lock, or a tested equivalent serializable/retry strategy. Recheck organizer membership and resource state after acquiring that lock. This is reasonable for a first collegiate pilot. Combine it with Match.version checks to reject stale score edits from multiple organizers. The result, both downstream paths (including recursively resolved automatic matches), champion slots, any court release, bracket/event/tournament statuses, affected match versions and audit entry are committed together. Use the same lock for court assignments, resets, direct result submissions and membership changes to prevent cross-event participant conflicts and check-then-write races. Increment the match version on every operational mutation; commit court history, readiness clocks and audit with it.

Only allow corrections with an audit reason before affected downstream matches have started. Recompute affected winner/loser slot resolutions, derived BYE/NO_CONTEST and ready/waiting states and champions transactionally without altering immutable graph sources. Reject corrections that would invalidate played matches rather than silently rewriting history.

## Deletion and history

Protect domain history using restrictive foreign keys and status-aware service rules. Archive rather than deleting published data; archived tournaments are hidden from public endpoints and read-only until explicitly restored. If hard deletion of a never-published draft is later required, implement explicit dependency-ordered cleanup and document audit retention. Do not silently cascade live tournament history or delete organizer accounts that own active data. Never record passwords, session tokens, invitation tokens, or raw authentication data in AuditLog.

## Future formats

The API supports SINGLE_ELIMINATION and DROP_FLIGHT in the MVP; reject future formats until implemented. Round-based qualification is fixed for Drop Flight, not a separate configurable flag yet. First-played-match qualification and custom routing may be added as distinct generation strategies. Introduce EventStage/Group/GroupMembership when adding round robin and group knockout; migrate the match order uniqueness and slot source types to support group qualifiers. Derive standings from verified results before adding materialized statistics. Future scheduled court reservations require time-range overlap rules in addition to current active assignment checks.

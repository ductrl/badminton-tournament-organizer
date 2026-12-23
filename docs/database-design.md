# Badminton tournament manager — database design v1.0

### Scope

- PostgreSQL + Prisma ORM 7 
- Organizer-only accounts
- Multiple organizers per tournament
- Manual participant and result entry
- Custom singles/doubles events and scoring
- Seeded single elimination first
- Shareable published pages.
- **Round robin/group knockout and automated scheduling are reserved for later work.**

### Files and setup
- Configure the Prisma 7 datasource URL separately in prisma.config.ts; reconcile the four authentication models with Better Auth's generated schema for the actual selected plugins before creating the initial migration.
- Generate the initial migration in create-only mode. Append the companion SQL after the generated table and foreign-key definitions, inspect it, and test against an empty PostgreSQL database before applying it to persistent data.
- Keep and review supplemental SQL when generating later migrations, particularly partial unique indexes, CHECK constraints and the deferrable match-winner foreign key. They are not all represented by the Prisma model.
- Store all timestamps as timezone-aware instants; use Tournament.timeZone (IANA name) for display.

### Authorization model

TournamentMembership is the authoritative join table. One OWNER is created with the tournament in the same transaction. Additional ORGANIZER members can edit operational data, publish, and enter scores. Only OWNER can manage invitations, memberships, ownership transfer, or archival. Exactly one owner must always remain; the database partial unique index enforces at most one, and the locked service transaction enforces at least one.

Invitations are addressed to verified email accounts, expire, and store a hash of an opaque high-entropy token (never plaintext). Normalize emails consistently with Better Auth. Accept an invite only by a currently authenticated user with the matching verified email, atomically inserting the membership and marking the invitation accepted. Rotate or revoke earlier invitations when reissuing, and prevent repeated acceptance.

All protected routes authorize from the server-side session and membership, including nested IDs. Public endpoints are **read-only** and expose only **published nonarchived tournaments** and **published/in-progress/completed** events, with explicitly allowlisted display fields.

### Strong integrity versus service rules

Composite foreign keys tie an Entry to its Event and Tournament, EntryMember to its Entry and Participant in that same tournament, Match/MatchSlot to the correct Event, and CourtAssignment to a match and court in the same Tournament. Repeated scope IDs are intentional because they enable database-enforced tenant consistency.

The database enforces unique seed numbers per event (multiple unseeded entries allowed), unique participant registration per event, unique match/round positions, one slot per side, slot source shape, one downstream winner destination, unique scores per game, nonnegative scores, and one active assignment for each court and match.

Service transactions must enforce the exact one/two member count against Event.entryType; valid event/tournament lifecycles; entry limits and active status; seeds valid for the entrant count; two slots per match; acyclic dependencies pointing to earlier rounds; source winners matching resolved slots; full scoring-rule validation; event completion; and cross-match player conflict prevention. Do not identify a participant by name alone.

### Draw and scoring

A match has exactly two A/B slots, each initially a direct ENTRY, WINNER_OF_MATCH, or BYE. A pending source with null entryId is not a bye. For a bye, automatically complete the match with resultType BYE and the known entrant as winner, without scoring games or using a court. A walkover is also a completed result without games, but distinct from a bye.

The draw engine generates seed placement, validates the seed range, and uses a deterministic random generator initialized from drawSeed; unseeded entrants are randomized. Store actual slots as the source of truth, so a future algorithm change cannot silently alter a published draw. drawVersion is incremented for each persisted regeneration. Entry edits, score-rule edits, and draw regeneration are permitted only before draw publication; changes invalidate the unpublished draw. Delete draft matches in dependency-safe order in a transaction before replacing them.

The MVP supports configurable odd bestOf, pointsToWin, winBy, and optional pointCap. Event scoring is frozen after publishing the draw. A legal result is determined by server validation of the ordered game scores, never a client-selected winner. A win by score requires the target and margin unless the configured cap is reached; no games may follow the decisive game. No game scores are recorded for BYE or WALKOVER.

### Concurrency

Run all domain mutations touching a tournament in a short transaction coordinated by the same tournament-row lock, or a tested equivalent serializable/retry strategy. Recheck organizer membership and resource state after acquiring that lock. This is reasonable for a first collegiate pilot. Combine it with Match.version checks to reject stale score edits from multiple organizers. The result, downstream slot, court release, event status and audit entry are committed together. Use the same lock for court assignments to prevent cross-event participant conflicts and membership changes to eliminate check-then-write races.

Only allow corrections with an audit reason before affected downstream matches have started. Recompute downstream derived bye/ready states transactionally. Reject corrections that would invalidate played matches rather than silently rewriting history.

### Deletion and history

Protect domain history using restrictive foreign keys and status-aware service rules. Archive rather than deleting published data; archived tournaments are hidden from public endpoints and read-only until explicitly restored. If hard deletion of a never-published draft is later required, implement explicit dependency-ordered cleanup and document audit retention. Do not silently cascade live tournament history or delete organizer accounts that own active data. Never record passwords, session tokens, invitation tokens, or raw authentication data in AuditLog.

### Future formats

EventFormat lists possible formats but the API must reject formats other than SINGLE_ELIMINATION until implemented. Introduce EventStage/Group/GroupMembership when adding round robin and group knockout; migrate the match order uniqueness and slot source types to support group qualifiers. Derive standings from verified results before adding materialized statistics. Future scheduled court reservations require time-range overlap rules in addition to current active assignment checks.
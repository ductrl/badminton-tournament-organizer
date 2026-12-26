# Bracket Engine Design

This is the authoritative MVP business-logic specification for seeded single elimination and round-based four-division Drop Flight. It implements SRS FR-09, FR-10, FR-14–20, FR-22, FR-27, FR-30–34 and NFR-03. The engine is a pure TypeScript module; the application service persists its outputs atomically.

## 1. Formats and terminology

- `SINGLE_ELIMINATION`: one MAIN bracket per event; a loss eliminates the entry.
- `DROP_FLIGHT`: one event registration pool and four linked knockout brackets, with stable keys A, B, C, D and organizer-configurable display names. Everyone begins in A. An entry represents one singles player or one doubles pair throughout the event; never create duplicate registrations when it changes divisions.
- Division qualification is **round-based**. A bye advances along the winner path for that round but is not a played win. First-played-match qualification is a future format, not an MVP toggle.
- Only the two specified qualification rounds have loser feeds. Later matches in a division are ordinary single elimination.

## 2. Drop Flight progression

| Source match | Winner destination | Eligible loser destination |
| --- | --- | --- |
| A, round 1 | A, round 2 | C, round 1 |
| A, round 2 | A continuation / champion | B opening draw |
| C, round 1 | C continuation / champion | D opening draw |
| All subsequent A/C matches and all B/D matches | Next match in same bracket / champion | Eliminated |

Winning both qualification rounds remains in A; winning then losing enters B; losing then winning remains in C; losing both enters D. Round numbers are local to a bracket. C round 1 is the second qualification opportunity for entrants fed from A round 1. B and D entrants cannot drop further.

```mermaid
flowchart TD
    Start[All event entries] --> A1[A round 1]
    A1 -->|Winner or bye| A2[A round 2]
    A1 -->|Eligible loser| C1[C round 1]
    A2 -->|Winner or bye| A[A knockout / champion]
    A2 -->|Eligible loser| B[B knockout / champion]
    C1 -->|Winner or bye| C[C knockout / champion]
    C1 -->|Eligible loser| D[D knockout / champion]
```

| First qualification outcome | Second qualification outcome | Destination |
| --- | --- | --- |
| PLAYED win | PLAYED win | A |
| PLAYED win | PLAYED loss | B |
| PLAYED loss | PLAYED win | C |
| PLAYED loss | PLAYED loss | D |
| BYE in A | PLAYED win | A |
| BYE in A | PLAYED loss | B |
| PLAYED loss | BYE in C | C |

This explicitly means that a seeded or randomly placed bye recipient can enter B after losing their first played match. An A bye never creates a C entrant; a C bye never creates a D entrant. The format does not guarantee two played matches or equally sized divisions.

## 3. Immutable graph and mutable state

Represent each draw revision as a directed acyclic graph (DAG) of match nodes with two slots (A/B sides, not division keys). Each slot has an immutable source:

- `ENTRY`: initial event entry, or a direct entrant in a singleton bracket.
- `BYE`: structural empty position.
- `WINNER_OF_MATCH`: specific upstream match's winner.
- `LOSER_OF_MATCH`: specific upstream match's eligible loser.

Each match outcome has at most one destination slot (one winner destination and one loser destination independently). Terminal bracket outcomes resolve its champion, or no champion if empty. No source may reference a different event/draw revision. Dependencies must be acyclic across brackets, not just increasing local round numbers.

Store mutable resolution separately from immutable source:

| Resolution | entryId | Meaning |
| --- | --- | --- |
| PENDING | null | A predecessor has not resolved the referenced outcome. |
| RESOLVED_ENTRY | required | An eligible entry has been assigned. |
| RESOLVED_EMPTY | null | Structural bye or predecessor resolved with no eligible entry. |

Publication freezes the format, bracket keys/labels, entries, seed placement, scoring, graph and slot sources. It does not freeze slot resolutions, match results or derived champions. Generate and publish the entire event graph in one revision, including B/C/D, never generate or redraw a lower bracket in response to a winner or loser. Publish increments no draw version; regeneration creates a new version, and prepublication configuration changes invalidate the old draft. Public readers can see all brackets immediately, including unresolved feeder descriptions such as “Loser of A-M3”.

## 4. Deterministic generation

### Initial seeded draw

1. Validate ACTIVE event entries, distinct entry IDs and seed validity. Require at least 2 entries for single elimination and 4 for Drop Flight (so A round 2 exists).
2. Calculate capacity `P = nextPowerOfTwo(n)`. Build P leaf positions with n entries and P - n structural byes. Place seeds in separated regions and prioritize byes for eligible highest seeds; randomize unseeded placement using a persisted server-generated drawSeed. Exact seed positioning pattern remains a separate preimplementation decision.
3. Avoid initial bye-vs-bye pairings. Store actual placements and sources, not merely the random seed.

### Drop Flight graph construction

For valid n >= 4, with no initial bye-vs-bye matches:

1. Build the A bracket including its full R1, R2 and remaining knockout rounds. All P/2 second-round slots are occupied by real entries after R1 resolution (assuming no subsequent withdrawals).
2. Collect the loser sources of the n - P/2 **contested** A R1 matches. Exclude known structural bye matches from C's entrant sources. Initial placements establish this set before publication; identities need not be known.
3. Build C as a compact knockout draw from those potential loser sources: use next power-of-two capacity, stable deterministic feeder ordering and structural byes if required. Distribute the byes so no opening pairing has two structural empty positions. C R1 is its qualification round. No new seeding or random draw occurs after results arrive.
4. Build B from A R2 loser sources. Build D from the potential contested C R1 loser sources, excluding structurally known C byes. Build each as its own compact knockout draw using the same deterministic strategy.
5. Prefer deterministic feeder ordering derived from the source bracket match order; placement is persisted and must not depend on the order scores are submitted. Avoid premature rematches when possible without changing the fixed qualification rule; exact feeder ordering/rematch minimization is to be finalized before implementation.
6. Resolve structural byes and already-known empty paths to a fixed point. Validate all dependency, routing, and occupancy invariants before persisting a new draft. Produce expected continuation field counts and warnings for fields with fewer than two potential entries (A/C counts are measured after their qualification rounds, B/D at their opening draws).

A division with zero potential continuation entrants is represented (so all four divisions remain visible) with no matches and no champion. A division with one potential continuation entrant uses a terminal champion slot sourced from the appropriate predecessor rather than fabricating an additional match (A/C retain any earlier qualifying matches). It becomes complete once that source resolves, with no champion if empty. A bye-only winner must be visibly distinguished from a played final. Warn about zero/singleton continuation fields in preview; the organizer must explicitly acknowledge these warnings when publishing, or regenerate by changing entries/format. Never auto-rebalance a published graph. The expected counts assume all registered entrants remain eligible; later withdrawals may reduce actual occupancy but cannot change the graph.

**24-entry example:** P = 32, 8 A R1 byes, 8 contested A R1 matches. A R2 has 16 entries (8 winners + 8 bye advances) and 8 matches; its winners and losers populate A continuation and B with 8 entries each. C receives 8 actual losers, and its first round produces 4 entries each for C continuation and D. Thus A/B/C/D continuation sizes are 8/8/4/4. These counts are known before any scores. For 17 entries, P = 32, A R1 has only one contested match, C receives one potential entrant and D is empty; A/B/C/D continuation sizes are 8/8/1/0. Display a warning.

## 5. Match state and automatic resolution

Wait until both slot resolutions are terminal (RESOLVED_ENTRY or RESOLVED_EMPTY). Never infer a bye from a null entryId: PENDING means wait, regardless of the other slot.

| Slots | Server action |
| --- | --- |
| Either PENDING | WAITING; no court or result accepted. |
| Two distinct eligible entries | READY (until assigned to a court and started atomically, or directly scored). |
| One entry + one empty | COMPLETED, resultType BYE, winnerEntryId = known entry, loserEntryId = null; no games/court. |
| Two empty slots | COMPLETED, resultType NO_CONTEST, winnerEntryId and loserEntryId null; no games/court. |

For a BYE, resolve the winner destination as RESOLVED_ENTRY and any loser destination as RESOLVED_EMPTY. For NO_CONTEST, resolve both destinations as RESOLVED_EMPTY. For a played result, resolve the winner and eligible loser to their respective destinations; a missing/ineligible loser resolves that destination empty. Store actual match participants/outcome for historical accuracy. Walkover is explicitly recorded by an organizer for a resolved match with two entries: the winner advances; an otherwise eligible losing entry follows the same round-based loser path, while a withdrawn/ineligible losing entry resolves that destination empty. No games for walkovers. Administrative withdrawal after publication (including double withdrawal) and retirement policy are outside this automatic structural NO_CONTEST rule and require separate design before the pilot.

BYE and structural NO_CONTEST are engine-only result types, never organizer/client score inputs. A bye counts as winning that round for routing, not an actual played match, player victory or scored game. It consumes no court and does not start an event/tournament. Walkovers also have no games and are distinguished from played results. Champion slots are resolved using the same entry/empty semantics; an empty bracket has no champion. Do not fabricate a participant, game score, winner, or loser.

## 6. Atomic progression and corrections

1. Service acquires the tournament lock, verifies membership, event publication, match eligibility and expected version; validates the result and derives the played winner. The [match operations design](match-operations.md) owns court availability, cross-event conflicts and queue rules; these remain outside the pure bracket engine.
2. Engine consumes a graph snapshot plus the accepted outcome. It emits changes to the match, both downstream paths, all transitively affected matches, terminal champion slots and bracket/event status. Process a deterministic topological work queue until no additional automatic resolutions are possible.
3. The service persists the result, ordered games, slot/derived result changes, versions, any court release, readiness/participant activity timestamps and audit in the same transaction. No partially updated bracket is observable. Reapplying an already-resolved outcome cannot create duplicate feeds; a duplicate client result is rejected.
4. Brackets complete when all their matches and champion slots are terminal, including empty/singleton cases; the event completes only after every included bracket is terminal. Publish first; auto-resolution while drafting must not start or complete the externally visible event/tournament lifecycle. Mark auto-resolved matches/terminal slots in the private draft preview only until publication. The tournament completes when all configured events complete under the SRS lifecycle.

P1 correction: identify transitive dependents of both outgoing paths (including cross-division matches and champions). Reject a correction that would invalidate any downstream competitive match already started or completed. Recompute affected slot resolutions, derived BYE/NO_CONTEST results, ready/waiting states and champions from the original immutable sources. Never rewrite started/played matches or manually correct automatic results. Require expectedVersion and audit reason; persist everything under the same transaction. Unaffected results remain unchanged. The graph topology and seeds never change.

## 7. Acceptance cases

| Case | Expected behavior |
| --- | --- |
| Single elimination 3, 5 or 12 entries | Correct capacity, bye advancement, no phantom loss; one champion. |
| 16-entry Drop Flight, no byes | A R1 losers enter C, A R2 losers B, C R1 losers D; four continuation fields of 4. |
| 24-entry Drop Flight | 8 A R1 byes; counts A/B/C/D = 8/8/4/4. No bye creates a C/D entry. |
| 17-entry Drop Flight | One C feeder, no D feeder; preview warning; singleton champion resolves from its sole feeder, D has no champion. |
| 4-entry Drop Flight | Two competitive A R1 matches and one each A R2/C R1; four singleton continuation fields with warning. |
| 2 or 3 entries in Drop Flight | Reject generation with minimum-entry validation; ordinary single elimination remains available. |
| A R1 bye, then A R2 played loss | Entry lands in B, not C; actual played record is 0–1. |
| Odd/non-power-of-two C feeder count | Structural C bye advances in C; no D loser; pending feeder is not a bye. |
| PENDING + RESOLVED_EMPTY | WAITING until the pending feeder resolves; then BYE or NO_CONTEST. |
| Both resolved empty | Engine-generated NO_CONTEST, no fabricated result or champion. |
| Public read before qualification results | All four brackets show fixed slots and explicit pending source labels. |
| Reverse order of score submissions | Same final resolved graph and champions for identical results. |
| Concurrent result submission / failed write | Version/transaction rejects conflict; no partial winner/loser movement. |
| Correct A R1 result before downstream starts | Recompute both A and C paths (and any B/D dependencies) atomically; reject once affected competitive match starts. |
| User attempts manual BYE/NO_CONTEST | Reject without mutation. |

Future first-played-match qualification, arbitrary loser routes, round robin and group knockout require distinct graph-generation strategies. Do not silently apply them to the MVP.

## References and decision rationale

- Special Olympics [Badminton Coaching Guide](https://media.specialolympics.org/soi/files/sports/Badminton%2BCoaching%2BGuide.pdf#page=51) describes Drop Flight and treating byes as wins for bracket progression.
- BWF [Level 1 Referees' Manual](https://badminton.org.au/wp-content/uploads/2020/10/BWF-Referees-Manual-Level-1-digital-version-compressed.pdf#page=49) describes first-played-match consolation as an alternative for tournaments using that policy.
- [ShuttleDraw consolation guide](https://www.shuttledraw.com/blog/consolation-draw-in-badminton) distinguishes first-round and first-played-match consolation. This is not a claim that ShuttleDraw implements the exact four-division format.

The agreed MVP chooses round-based routing to keep a predictable, publishable graph; first-played-match consolation is not the rule for this format.

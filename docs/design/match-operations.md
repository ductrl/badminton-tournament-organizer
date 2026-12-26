# Match Operations Design

**Scope:** P0 dynamic manual court assignment and tournament-wide ready queue (SRS FR-24–26, FR-35–37). No fixed match timetable, advance court reservations, automatic assignment or scheduling optimization. The [bracket engine](bracket-engine.md) decides whether both opponents are resolved; the operations service handles who can play now.

## 1. Match and court lifecycle

| Operation | Preconditions | Atomic effects |
| --- | --- | --- |
| Assign and start | READY match in a published event and published, nonarchived tournament; court active and free; all participants available | Create active assignment, set IN_PROGRESS and startedAt to server time, update lifecycle/version/audit. No separate start action. |
| Move court | IN_PROGRESS match with active assignment; destination active and free | Close previous assignment, create new assignment; preserve original start and participant occupancy. |
| Reset mistaken start | IN_PROGRESS, no result, authorized organizer, reason | Release court, return to READY, clear active start, set readyAt and release participant activity; preserve assignment/audit history. |
| Record result | Published, nonarchived competition; READY or IN_PROGRESS; correct version; no conflicting match involving its participants | Validate outcome; complete match; release any court; update participant activity clocks, propagate both outcome paths, resolve byes, update statuses/versions/audit together. |

The direct READY result path is supported to accommodate matches run outside the app; do not invent a court or start time. It cannot bypass active-player conflict checks. BYE and structural NO_CONTEST are automatic bracket-engine results: neither enters the operational queue nor requires a court or score.

For operational eligibility, published competition means the event draw and tournament have been published and not archived; starting or recording a new result is not allowed in a completed event/tournament. A reset recomputes lifecycle from remaining competitive activity (if the mistaken start was the only activity, return to Published).

A court is AVAILABLE when active with no open assignment, OCCUPIED when assigned, and INACTIVE otherwise. Keep names unique within a tournament. An occupied court cannot be deactivated or deleted; courts with assignment history cannot be deleted. Reassignment/reset and result submission must release the appropriate assignment in the same transaction.

## 2. Ready queue and priority

Distinguish competitive status from operational availability:

- WAITING: an upstream slot is unresolved; excluded from the ready queue.
- READY + ELIGIBLE: two distinct eligible entries are resolved and none of their participants is in another IN_PROGRESS match.
- READY + BLOCKED: opponents are resolved but at least one participant is busy; return the reason to authorized organizers. Court capacity does not by itself block the queue: a match can wait for a free court.
- IN_PROGRESS / COMPLETED: appear in their own board columns, not the ready queue.

Resolve participant identities through EntryMember, not display names, across **all** events of the tournament. Check all four people in doubles. Only published events within a published, nonarchived tournament enter the operational queue.

### Ranking rule (P0)

For each eligible match, use the latest of:

1. Match readyAt (the time it became READY in the published event draw; initialize on publication if already ready in the draft).
2. Tournament publishedAt (never count private preparation time).
3. Each resolved participant's lastActivityEndedAt, when present.

`eligibleSince = max(readyAt, publishedAt, non-null participant activity end timestamps)`

`waitingSeconds = max(0, floor((asOf - eligibleSince) / 1000))`

Rank eligible matches by ascending eligibleSince (longest waiting first); break equal timestamps by stable match ID. Include blocked matches separately or after eligible rows, without a misleading eligible wait. Missing participant history means no prior competitive activity; the ready/publication times supply the initial baseline. No fabricated previous match or future start time. The API computes a consistent asOf for each response.

Update each relevant participant clock to server time when an accepted PLAYED result is recorded, including a direct READY result, or when an IN_PROGRESS match is released by result/reset. An unstarted walkover, BYE or NO_CONTEST is not playing activity and does not update the clock. Moving a court does not release the players. These are operational timestamps, not precise rally-end times: delays in reporting results can affect the ordering. Corrections preserve known historical activity times rather than refreshing them to correction time. If correction changes the resolved opponent of a downstream unstarted READY match, refresh its readyAt; unrelated READY matches retain their original readyAt.

No hard minimum-rest threshold in P0. Organizers can select any eligible match, not just the recommendation. A P1 configurable rest interval may extend eligibility to the latest applicable rest-until timestamp based on actual played results. Do not treat automatic byes as played rest intervals. Planned tournament dates remain descriptive and are not fixed individual match reservations.

## 3. Search and board behavior

Use the API match list and queue contracts; filter by name (including any doubles member), stable match ID, event, bracket/division, round, court and match status as applicable. Preserve filter state on board/table switch. For queue queries, court and status filters that are not meaningful for READY matches belong in the general match list. The UI groups blocked/awaiting matches separately; completed auto-results do not crowd the active ready queue.

Show wait duration based on server data and refresh periodically; never authorize assignment based on a stale client timer or sort order. After an assignment/result/reset, invalidate affected court, queue, match, event, tournament and draw queries.

## 4. Integrity and acceptance cases

Acquire the tournament lock, validate membership, event/tournament publication, match version, court availability and cross-event participant conflicts, then commit changes and audit together. Recheck under lock; reject stale operations with 409. The UI remains on the originating view and refreshes rather than silently retrying or overwriting. Corrections of recorded outcomes remain P1 and governed by the bracket engine's downstream checks.

| Case | Expected result |
| --- | --- |
| Assign free court to eligible match | Court occupied; match IN_PROGRESS; actual call time set. |
| Two organizers assign same court concurrently | At most one succeeds; loser refreshes without changing match state. |
| Two matches share a singles or doubles participant across events | Second start/direct result rejected while first is active; queued candidate shown blocked. |
| Move occupied match to free court | Original released; destination occupied; original startedAt retained. |
| Reset erroneous start | Court released; READY again, new readiness timestamp; history preserved. |
| Record valid result through board, court or bracket | Same endpoint, server-derived winner/loser, atomic completion/release/progression. |
| Invalid/stale result | No court release, progress or timestamp changes. |
| Direct READY result | Completes without assignment or fabricated start time. |
| First match, bye, or no-contest | No fake prior activity; automatic results excluded from queue. |
| One participant just finished another event | Ranking uses latest activity end of all participants; no unfair use of longest individual wait. |
| Waiting feeder in lower division | Not queue-eligible until both slots resolve. |
| Equal queue timestamps | Stable match-ID tie break; organizer can choose another eligible match. |

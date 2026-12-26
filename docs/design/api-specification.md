# API Specification

This document is the concise API contract for the PRD/SRS. Detailed business rules, security mechanisms, persistence and test cases belong in their own documents.

## 1. Conventions

- Application endpoints use `/api/v1` and JSON. Better Auth manages authentication endpoints under `/api/auth/*`.
- Protected requests require a valid session and membership of the target tournament; owner-only actions are marked below. Creating tournaments and accepting invitations require authentication but not existing membership.
- IDs and resource scope are verified server-side. The server determines the actor, ownership, lifecycle state and winner of played matches.
- Successful responses use `{ "data": ... }`; paginated lists also include `meta.nextCursor`. Creates use HTTP 201, ordinary successes 200, and deletions 204 with no body.
- Paginated lists accept `limit` and `cursor`. Timestamps are ISO 8601 instants; display uses the tournament's time zone.
- Public endpoints require no account, are read-only, and expose only published nonarchived tournaments and published events. Never return administrative or authentication data.

### Route prefixes

All paths below are relative to `/api/v1`. To keep the tables readable, expand these prefixes literally:

| Prefix | Full relative path |
| --- | --- |
| T | /tournaments/:tid |
| E | /tournaments/:tid/events/:eid |
| M | /tournaments/:tid/matches/:mid |
| P | /public/tournaments/:slug |

Fields marked `?` are optional. Response names are conceptual resource types, not raw database records.

## 2. MVP endpoints (P0)

### Identity and tournaments (SRS FR-01-08)

| Method | Path | Request / query | Returns |
| --- | --- | --- | --- |
| GET | /me | — | User |
| GET | /tournaments | archived?, pagination | Tournament list |
| POST | /tournaments | name, description?, organizingClub?, venue?, timeZone, startsAt?, endsAt? | Tournament |
| GET | T | — | Tournament |
| PATCH | T | Editable tournament fields (including organizingClub and venue) | Tournament |
| POST | T/publish | — | Tournament |
| POST | T/archive | reason | Tournament (owner only) |
| POST | T/restore | — | Tournament (owner only) |

### Collaboration (FR-03-05)

| Method | Path | Request | Returns |
| --- | --- | --- | --- |
| GET | T/members | — | Members |
| GET | T/invitations | — | Invitations (owner only) |
| POST | T/invitations | email | Invitation + inviteUrl (owner only) |
| POST | T/invitations/:iid/revoke | — | Invitation (owner only) |
| POST | /invitations/accept | token | tournamentId, role |
| DELETE | T/members/:uid | — | 204 (owner only) |
| POST | T/transfer-ownership | newOwnerUserId | Members (owner only) |

Invitation acceptance requires a matching verified email and valid unused invitation; creation returns the invite link only once.

### Events and registration (FR-09-14)

| Method | Path | Request / query | Returns |
| --- | --- | --- | --- |
| GET | T/events | — | Events |
| POST | T/events | name, division?, entryType, format?, divisionLabels?, maxEntries?, scoring? | Event |
| GET | E | — | Event |
| PATCH | E | Editable event fields; complete scoring object if changed | Event |
| DELETE | E | — | 204 (unpublished only) |
| GET | T/participants | q?, pagination | Participants |
| POST | T/participants | displayName, affiliation? | Participant |
| GET | T/participants/:pid | — | Participant |
| PATCH | T/participants/:pid | displayName?, affiliation? | Participant |
| DELETE | T/participants/:pid | — | 204 (unreferenced only) |
| GET | E/entries | — | Entries |
| POST | E/entries | participantIds, seed? | Entry |
| PATCH | E/entries/:entryId | participantIds? | Entry |
| PUT | E/seeds | seeds: [{entryId, seed}] | Entries |
| DELETE | E/entries/:entryId | — | 204 (prepublication only) |
| POST | E/entries/:entryId/withdraw | reason | Entry + affected matches + statuses |

Supported format values: SINGLE_ELIMINATION (default) and DROP_FLIGHT. For DROP_FLIGHT, optional divisionLabels is an object keyed by A/B/C/D (defaults to these exact display names); keys and routing are not user-editable. The optional event-level division field is only a descriptive event label. Labels, format, scoring and entry changes invalidate the draft; all are locked after publication.

Structural event and entry writes are restricted by publication state. Administrative withdrawal after publication requires a separate policy before the pilot; do not treat a withdrawal as an implicit structural bye or mutate a published graph. Submit all active entries when replacing seed assignments; use null for unseeded entries.

### Draw and match management (FR-15-20)

| Method | Path | Request / query | Returns |
| --- | --- | --- | --- |
| GET | E/draw | — | Draw |
| POST | E/draw | — | Draw |
| POST | E/draw/publish | expectedDrawVersion, acknowledgeWarnings? | Draw |
| GET | T/matches | q?, eventId?, bracketId?, roundNumber?, courtId?, status?, pagination | Matches |
| GET | M | — | Match |
| PUT | M/result | expectedVersion, resultType (PLAYED or WALKOVER), games or walkover details | Match update |

A Draw includes drawVersion, format, publication state, warnings and an array of Bracket objects (MAIN for single elimination; A/B/C/D for Drop Flight), each with id, key, displayName, rounds/matches, expected continuation entry count, status, champion slot resolution and nullable champion entry. A Bracket with no matches is valid. All brackets are generated and published together under a single event drawVersion, never individually published or regenerated after results.

A Match includes id, bracketId, bracketKey, roundNumber, stable label, two slots, status, resultType (nullable until complete), games, nullable winnerEntryId/loserEntryId, readyAt, startedAt, completedAt, nullable current/last court summary and version. Entry summaries include seed and participant display names/affiliations. Each Slot includes side, sourceType (ENTRY/BYE/WINNER_OF_MATCH/LOSER_OF_MATCH), sourceMatchId (where applicable), sourceLabel (e.g. “Loser of A-M3”), resolution (PENDING/RESOLVED_ENTRY/RESOLVED_EMPTY), and entry summary or null. A null entry is not enough to infer a bye. Public bracket DTOs expose the same graph and safe display fields, never private identities/metadata.

A Match update includes the updated match, recursively affected downstream matches on both paths, affected bracket champions/statuses, event/tournament statuses and any assigned/released court. Return all changed match versions so organizers can invalidate stale caches. The entire mutation is atomic.

Draw preview reports potential division sizes and warnings for expected continuation fields with zero or one entrant. The publish request must set acknowledgeWarnings=true when such warnings are present on the supplied drawVersion; otherwise report 422 DRAW_WARNINGS_UNACKNOWLEDGED. Drop Flight generation requires at least four active entries; single elimination requires at least two.

The server resolves BYE and structural NO_CONTEST automatically; these values are output-only and rejected on result/correction requests. BYE has a winnerEntryId and no loserEntryId; its winning entry follows the round's winner route, while any loser destination resolves empty. NO_CONTEST has neither winner nor loser. Neither has games, court assignment or a played victory. A WALKOVER requires the eligible winnerEntryId and reason, with no games; the other entry is the losing entry and only feeds a lower bracket if still eligible. A PLAYED result must omit winnerEntryId and loserEntryId; the server derives both. Stale draw or match versions return 409. Corrections must not change the published topology or invalidate any started/played match downstream of either outcome.

See [bracket-engine.md](bracket-engine.md) for routing and auto-resolution conditions.

### Court and queue operations (FR-24–26, FR-35–37)

| Method | Path | Request / query | Returns |
| --- | --- | --- | --- |
| GET | T/courts | — | Courts with current active match summaries |
| POST | T/courts | name | Court |
| PATCH | T/courts/:cid | name?, active? | Court |
| DELETE | T/courts/:cid | — | 204 (no assignment history) |
| GET | T/match-queue | q?, eventId?, bracketId?, roundNumber?, availability?, pagination | Match queue |
| POST | M/court-assignment | courtId, expectedVersion | Match update |
| POST | M/reset-start | expectedVersion, reason | Match update |

Assignment starts a READY match (or moves an IN_PROGRESS match to another free court); no separate start endpoint. Reset is for an erroneous start before a result. The shared result endpoint accepts READY or IN_PROGRESS matches according to [match operations](match-operations.md). Successful results release any occupied court. Filters search names of resolved participants (any doubles member) and stable match labels; scope and filter before pagination. Court filter matches current assignment for active matches and most recent assignment for completed matches.

Queue returns match summaries, availability (ELIGIBLE/BLOCKED), blocked reasons, eligibleSince (nullable), waitingSeconds (nullable for blocked), and server asOf timestamp. Include published READY matches only; pending and completed matches are available through the match list. Default sort: eligible first, then oldest eligibleSince and stable ID; blocked rows follow in stable match-ID order. Cursor is scoped to filters and current ordering; refresh after writes or changes rather than reusing stale queue pages. See [match operations](match-operations.md) for exact ordering and timestamp rules.

### Public views (FR-21-23, FR-38)

| Method | Path | Returns |
| --- | --- | --- |
| GET | P | Public tournament + published event summaries |
| GET | P/events/:eid | Public event |
| GET | P/events/:eid/bracket | Published draw |
| GET | P/events/:eid/matches | Published matches |

Public matches omit administrative metadata, including private queue priority and blocked reasons. Include only safe display fields (names, affiliations, seeds, scores, actual assigned/last court and known call/start time). The bracket endpoint returns every division immediately after event publication, even before the relevant predecessor results exist; distinguish pending source labels from BYE and NO_CONTEST. No lower-division regeneration endpoint is required. The frontend polls these read endpoints for updates.

## 3. Collegiate pilot endpoints (P1)

| Method | Path | Request / query | Returns |
| --- | --- | --- | --- |
| POST | M/result/correct | Result payload + reason | Match update |
| GET | T/audit-logs | action?, targetType?, pagination | Audit records |
| GET | P/courts | — | Public courts |
| GET | P/match-queue | — | Public queue (safe display fields only) |

Dedicated public court/queue screens and configurable minimum-rest settings are deferred to P1; match-level court display is P0. CSV import is P1; its upload/preview contract is deferred until the import workflow is designed (FR-29). There are no audit edit/delete endpoints.

## 4. Example payloads

**Create an event — POST T/events**

```json
{
  "name": "Men's Doubles",
  "division": "A",
  "entryType": "DOUBLES",
  "format": "SINGLE_ELIMINATION",
  "scoring": {
    "bestOf": 3,
    "pointsToWin": 21,
    "winBy": 2,
    "pointCap": 30
  }
}
```

**Record match result — PUT M/result**

```json
{
  "expectedVersion": 3,
  "resultType": "PLAYED",
  "games": [
    { "scoreA": 21, "scoreB": 17 },
    { "scoreA": 21, "scoreB": 19 }
  ]
}
```

The server derives winner and loser and advances the appropriate paths atomically.

**Create a Drop Flight event — POST T/events**

```json
{
  "name": "Men's Singles",
  "entryType": "SINGLES",
  "format": "DROP_FLIGHT",
  "divisionLabels": {
    "A": "A",
    "B": "B",
    "C": "C",
    "D": "D"
  }
}
```

**Example of an unresolved lower-bracket slot (response fragment)**

```json
{
  "side": "A",
  "sourceType": "LOSER_OF_MATCH",
  "sourceMatchId": "match-a-3",
  "sourceLabel": "Loser of A-M3",
  "resolution": "PENDING",
  "entry": null
}
```

An automatically resolved bye (response fragment, never a submission):

```json
{
  "status": "COMPLETED",
  "resultType": "BYE",
  "winnerEntryId": "entry-001",
  "loserEntryId": null,
  "games": []
}
```

If this is A round 1, the entry advances to A round 2; it contributes no entry to C. If that entrant loses A round 2, they go to B under the round-based policy.

## 5. Error responses

All application errors use a consistent, safe envelope:

```json
{
  "error": {
    "code": "STALE_MATCH_VERSION",
    "message": "The match has changed. Refresh and try again.",
    "requestId": "example-request-id"
  }
}
```

| HTTP status | Meaning |
| --- | --- |
| 400 | Malformed request, path, query or cursor |
| 401 | Authentication required |
| 403 | Insufficient role or verified identity |
| 404 | Missing, inaccessible, unpublished or incorrectly scoped resource |
| 409 | Invalid lifecycle state, duplicate, stale version or scheduling conflict |
| 422 | Semantically invalid input, scores or unsupported format |
| 429 | Rate limit exceeded |
| 500 / 503 | Unexpected failure / temporary unavailability |

Bracket-related errors include INSUFFICIENT_ENTRIES (422), UNSUPPORTED_FORMAT (422), DRAW_WARNINGS_UNACKNOWLEDGED (422), STALE_DRAW_VERSION (409), STALE_MATCH_VERSION (409), DRAW_ALREADY_PUBLISHED (409), MATCH_NOT_READY (409), INVALID_RESULT_TYPE (422), and DOWNSTREAM_MATCH_STARTED (409). Court operations additionally use COURT_UNAVAILABLE (409), PARTICIPANT_BUSY (409). These are proposed contract codes, not implemented routes.

Use stable machine-readable error codes; never return raw database errors or sensitive details. Optional safe error details may be returned where useful.

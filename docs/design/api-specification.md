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
| POST | /tournaments | name, description?, venue?, timeZone, startsAt?, endsAt? | Tournament |
| GET | T | — | Tournament |
| PATCH | T | Editable tournament fields | Tournament |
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
| POST | T/events | name, division?, entryType, format?, maxEntries?, scoring? | Event |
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

Structural event and entry writes are restricted by publication state. Submit all active entries when replacing seed assignments; use null for unseeded entries.

### Draw and match management (FR-15-20)

| Method | Path | Request / query | Returns |
| --- | --- | --- | --- |
| GET | E/draw | — | Draw |
| POST | E/draw | — | Draw |
| POST | E/draw/publish | expectedDrawVersion | Draw |
| GET | T/matches | eventId?, status?, pagination | Matches |
| GET | M | — | Match |
| POST | M/start | expectedVersion; courtId? (P1) | Match update |
| PUT | M/result | expectedVersion, resultType, games or walkover details | Match update |

A draw includes its version, rounds and matches. A match includes its resolved or pending slots, status, scores, winner and version. Match updates include the updated match, affected downstream matches, event/tournament statuses and any released court.

The server handles byes automatically. For a walkover, provide the eligible winnerEntryId and reason, without games. A played result must omit winnerEntryId. Stale draw or match versions return 409.

### Public views (FR-21-23)

| Method | Path | Returns |
| --- | --- | --- |
| GET | P | Public tournament + published event summaries |
| GET | P/events/:eid | Public event |
| GET | P/events/:eid/bracket | Published draw |
| GET | P/events/:eid/matches | Published matches |

Public matches omit administrative metadata. The frontend polls these read endpoints for updates.

## 3. Collegiate pilot endpoints (P1)

| Method | Path | Request / query | Returns |
| --- | --- | --- | --- |
| GET | T/courts | — | Courts |
| POST | T/courts | name | Court |
| PATCH | T/courts/:cid | name?, active? | Court |
| DELETE | T/courts/:cid | — | 204 (no assignment history) |
| GET | T/match-queue | eventId?, status? | Match queue |
| POST | M/court-assignment | courtId, expectedVersion | Match update |
| POST | M/reset-start | expectedVersion, reason | Match update |
| POST | M/result/correct | Result payload + reason | Match update |
| GET | T/audit-logs | action?, targetType?, pagination | Audit records |
| GET | P/courts | — | Public courts |
| GET | P/match-queue | — | Public queue |

CSV import is P1; its upload/preview contract is deferred until the import workflow is designed (FR-29). There are no audit edit/delete endpoints.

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

The server derives the winner and advances the bracket atomically.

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

Use stable machine-readable error codes; never return raw database errors or sensitive details. Optional safe error details may be returned where useful.
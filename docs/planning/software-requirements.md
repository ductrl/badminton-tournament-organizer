# Software Requirements Specification

This document defines observable system behavior. 
- P0 denotes the MVP
- P1 denotes collegiate pilot readiness
- Future features and exclusions remain defined in the PRD.

## 1. Functional requirements - MVP (P0)

### Accounts and collaboration

| ID | The system shall... |
| --- | --- |
| FR-01 | Allow organizers to register, verify their email, sign in, sign out and recover their password. |
| FR-02 | Display tournaments the signed-in user owns or helps organize, including private drafts and accessible read-only archived tournaments. Include organizing club, venue, dates, lifecycle and role. |
| FR-03 | Assign the creator as the sole owner of a new tournament and allow additional organizers to manage operational data. |
| FR-04 | Allow only the owner to issue or revoke invitations, remove collaborators and transfer ownership to an existing organizer. |
| FR-05 | Accept invitations only once, before expiration or revocation, from an authenticated user with the matching verified email; maintain exactly one owner per tournament. |

### Tournament and event management

| ID | The system shall... |
| --- | --- |
| FR-06 | Allow organizers to create and edit tournament names, descriptions, organizing club names (optional), venues, dates and time zones, rejecting invalid date ranges. |
| FR-07 | Support the tournament lifecycle: Draft → Published → In Progress → Completed. Require at least one published event before publishing a tournament. Derive progression and completion from competitive match activity and completion of all configured events. |
| FR-08 | Allow the owner to archive tournaments outside active play and restore archived tournaments. Archived tournaments shall be read-only and hidden publicly until restored; **permanent deletion is excluded**. |
| FR-09 | Allow organizers to configure multiple events with custom names and divisions, singles or doubles entries, optional entry limits and scoring rules (best-of, target points, winning margin and optional point cap). Support SINGLE_ELIMINATION and DROP_FLIGHT; reject unimplemented competition formats. Drop Flight has A/B/C/D bracket keys with customizable display names and one shared event registration pool. |
| FR-10 | Permit structural event changes before draw publication only. Invalidate any unpublished draw affected by changes; freeze entries, seeds, scoring, format, bracket labels and immutable slot sources once the entire draw is published; continue resolving slot assignments and results. |

### Participants and registration

| ID | The system shall... |
| --- | --- |
| FR-11 | Allow organizers to manually add, edit and remove eligible tournament participants using a display name and optional affiliation, without creating player accounts or altering published competition history. |
| FR-12 | Register exactly one participant per singles entry or two distinct participants per doubles entry. |
| FR-13 | Allow a participant to enter multiple events in the same tournament, but prohibit duplicate registration within an event and cross-tournament entries. Enforce configured entry limits. |
| FR-14 | Allow manual assignment and removal of seed numbers. Reject duplicate or out-of-range seeds before draw generation. |

### Draws, matches and results

| ID | The system shall... |
| --- | --- |
| FR-15 | Generate a valid single-elimination draw from at least two active entries or a four-division Drop Flight draw from at least four active entries, respecting assigned seeds, randomizing unseeded placements and allocating byes as required. |
| FR-16 | Allow organizers to preview, regenerate and explicitly publish the latest valid draft draw; preserve the published topology, seed placements and source references thereafter. Publish all linked divisions together. |
| FR-17 | Distinguish a match awaiting upstream results from a playable match and a bye. Automatically advance a bye along the winner path without game scores, court assignment or a recorded played win. Do not create a loser; only a definitively empty slot can create a bye. |
| FR-18 | Allow organizers to record ordered final game scores for a playable match, without requiring a separate match-start action. Validate results against the published scoring configuration and determine the winner from valid scores. |
| FR-19 | Support valid walkovers without game scores. Advance the winner and only route an eligible losing entry; a withdrawn/ineligible losing entry does not advance to a lower division. Reject invalid, incomplete, conflicting or duplicate match submissions without changing tournament state. |
| FR-20 | Advance the winner and any eligible loser along the fixed downstream paths, update readiness and lifecycle states, and determine each division champion or empty outcome; complete an event when all its brackets and terminal outcomes are resolved. |

### Public tournament experience

| ID | The system shall... |
| --- | --- |
| FR-21 | Provide each published tournament with a stable shareable URL accessible without an account. Public views shall expose only published, nonarchived tournaments and published events. |
| FR-22 | Display tournament information, event draws, competitor names, match statuses, game scores and final winners. Show every published division, pending winner/loser source descriptions, and explicit BYE/NO_CONTEST states; distinguish bye advances from played wins. Display assigned court and known call/start time for published matches, plus participant affiliations where available; never fabricate a time or court. |
| FR-23 | Refresh public tournament information automatically when viewed, without requiring visitors to manually reload the page. |

### Drop Flight qualification (P0)

| ID | The system shall... |
| --- | --- |
| FR-30 | Register all Drop Flight entries into A initially; send A round 1 losers to C, A round 2 losers to B, and C round 1 losers to D. Winners advance in their current bracket. All subsequent losses eliminate the entry. |
| FR-31 | Apply round-based qualification: a bye counts as advancement for the relevant round but not as an actual match won. An A round 1 bye followed by an A round 2 loss sends the entry to B, not C. A bye in C produces no D entrant. |
| FR-32 | Generate the complete linked draw including lower divisions before publication; preserve every slot source after publishing. Show potential opponent sources while entry identities are pending. Never create a phantom participant, re-seed or redraw lower divisions after scores are entered. |
| FR-33 | Distinguish PENDING, RESOLVED_ENTRY and RESOLVED_EMPTY slots; wait for pending feeders; auto-resolve one occupied/one empty as BYE and two empty as structural NO_CONTEST. Neither is manually scored or starts competitive play. Cascade results until no further automatic resolutions exist. |
| FR-34 | Preview potential division sizes before publication and warn when fewer than two entries are expected in any division continuation field (A/C after qualification, B/D at opening). Require acknowledgement of those warnings to publish. An empty division has no champion; a singleton resolves without a fabricated match. |

### Match operations (P0)

| ID | The system shall... |
| --- | --- |
| FR-24 | Allow organizers to configure courts, view their availability and manage matches through a board (ready, in progress, completed) and a searchable table. Distinguish blocked matches from matches awaiting opponents. |
| FR-25 | Assign an eligible ready match to an available court and start it atomically, without a separate start action. Prevent overlapping assignments and simultaneous active matches involving any of the same participants, including across events and doubles pairs. |
| FR-26 | Automatically release an assigned court on successful result submission; support safe court reassignment or resetting a mistakenly started match without recording a result. |
| FR-35 | Provide a recommended ready queue ordered by longest eligible waiting time, with deterministic ties; allow manual selection of any eligible match. Search by participant/pair name or match ID and filter by event, division, round, court and match status. |
| FR-36 | Allow organizers to initiate the same score-entry and confirmation workflow from the board, an occupied court or a playable bracket match. Preview the winner before submitting; validate and derive the official result on the server. A valid result completes the match and progresses the bracket without a separate end action. |
| FR-37 | Support direct result submission for READY matches without assigning a court, subject to publication, eligibility and conflict checks. Reject stale or conflicting operations without partial effects. |
| FR-38 | Present one division bracket at a time using tabs for Drop Flight, with scrollable rounds and sticky headers; share the visualization with the public read-only view. Show meaningful match IDs, seeds, names, affiliations, scores, statuses and actual court/time where known. Do not imply future scheduled starts. |

See [match operations](../design/match-operations.md) for detailed eligibility and ordering rules.

## 2. Functional requirements - Collegiate pilot (P1)

| ID | The system shall... |
| --- | --- |
| FR-27 | Allow authorized score corrections with a mandatory reason, only before affected downstream competitive matches have started. Recalculate affected results and derived states on both winner and loser paths, including across divisions and champion outcomes, without rewriting played matches. |
| FR-28 | Provide authorized organizers with audit history for administrative changes and result corrections, identifying the actor, time, action and relevant before/after values. |
| FR-29 | Allow bulk participant import from CSV, reporting invalid rows and respecting registration constraints; do not assume identical names identify the same person. |
| FR-39 | Support configurable minimum rest intervals between played matches. Until enabled, show waiting information and allow organizer judgment rather than enforcing a rest threshold. |

## 3. Non-functional requirements

| ID | Category | Requirement |
| --- | --- | --- |
| NFR-01 | Access control | Verify identity, tournament membership and role for every protected operation, including nested resources. Reject unauthorized access without exposing private data. |
| NFR-02 | Security and privacy | Protect credentials, sessions and invitation secrets; validate untrusted inputs; use encrypted transport in deployment; exclude private account details and draft data from public views and exclude secrets from logs. |
| NFR-03 | Integrity | Keep related changes to scores, advancement, lifecycle, audit records and court occupancy all-or-nothing. Reject stale conflicting writes and preserve valid state on failure. |
| NFR-04 | Traceability | Record key administrative and match-result actions from MVP onward; expose the audit history to organizers in P1. Prevent ordinary users from altering historical audit records. |
| NFR-05 | Usability | Support desktop and mobile browsers, keyboard-accessible controls, meaningful validation feedback and readable public brackets without installation. |
| NFR-06 | Time handling | Represent the same event instant consistently across time zones and present tournament-local dates and times clearly. |
| NFR-07 | Reliability | Persist committed changes across application restarts and return actionable errors for recoverable failures without displaying internal error details. |
| NFR-08 | Maintainability | Verify core domain behavior, authorization, persistence and complete tournament workflows through automated tests. |

## 4. Proposed operating limits and unresolved requirements

- Current backend design proposes up to 128 active entries per event, consecutive seeds starting at 1, best-of 1/3/5 games, and public refresh every 10–15 seconds. These limits are provisional, not permanent product restrictions.
- Round-based bye qualification is decided; finalize exact seed positioning and deterministic feeder placement in the [bracket engine design](../design/bracket-engine.md) before implementation.
- Confirm policy for retirements, administrative withdrawals after publication (including double withdrawals) and unpublishing draws before the collegiate pilot. Engine-generated structural NO_CONTEST (two resolved-empty slots) is already defined; it does not implement administrative double withdrawal.
- Establish measurable performance, availability and recovery targets before deployment; expected concurrency and workloads have not yet been agreed.

## 5. Related documentation

- The PRD owns product goals and scope; the database and API/backend designs specify implementation
- Detailed draw algorithms and progression cases belong in the [bracket engine design](../design/bracket-engine.md); queue ordering, conflict handling and court operations belong in [match operations](../design/match-operations.md); scoring legality, endpoint contracts, security mechanisms and test cases belong in the corresponding technical documents
- Requirement IDs here should be referenced by those documents and acceptance tests.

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
| FR-02 | Display tournaments the signed-in user owns or helps organize, including private drafts. |
| FR-03 | Assign the creator as the sole owner of a new tournament and allow additional organizers to manage operational data. |
| FR-04 | Allow only the owner to issue or revoke invitations, remove collaborators and transfer ownership to an existing organizer. |
| FR-05 | Accept invitations only once, before expiration or revocation, from an authenticated user with the matching verified email; maintain exactly one owner per tournament. |

### Tournament and event management

| ID | The system shall... |
| --- | --- |
| FR-06 | Allow organizers to create and edit tournament names, descriptions, venues, dates and time zones, rejecting invalid date ranges. |
| FR-07 | Support the tournament lifecycle: Draft → Published → In Progress → Completed. Require at least one published event before publishing a tournament. Derive progression and completion from competitive match activity and completion of all configured events. |
| FR-08 | Allow the owner to archive tournaments outside active play and restore archived tournaments. Archived tournaments shall be read-only and hidden publicly until restored; **permanent deletion is excluded**. |
| FR-09 | Allow organizers to configure multiple events with custom names and divisions, singles or doubles entries, optional entry limits and scoring rules (best-of, target points, winning margin and optional point cap). Reject unimplemented competition formats. |
| FR-10 | Permit structural event changes before draw publication only. Invalidate any unpublished draw affected by changes; freeze entries, seeds and scoring once the draw is published. |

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
| FR-15 | Generate a valid single-elimination draw from at least two active entries, respecting assigned seeds, randomizing unseeded placements and allocating byes as required. |
| FR-16 | Allow organizers to preview, regenerate and explicitly publish the latest valid draft draw; preserve the published placements thereafter. |
| FR-17 | Distinguish a match awaiting upstream results from a playable match and a bye. Automatically advance a bye without game scores or court assignment. |
| FR-18 | Allow organizers to record ordered final game scores for a playable match, without requiring a separate match-start action. Validate results against the published scoring configuration and determine the winner from valid scores. |
| FR-19 | Support valid walkovers without game scores. Reject invalid, incomplete, conflicting or duplicate match submissions without changing tournament state. |
| FR-20 | Advance the winner into the correct downstream match, update readiness and lifecycle states, and determine the event champion when the final is complete. |

### Public tournament experience

| ID | The system shall... |
| --- | --- |
| FR-21 | Provide each published tournament with a stable shareable URL accessible without an account. Public views shall expose only published, nonarchived tournaments and published events. |
| FR-22 | Display tournament information, event draws, competitor names, match statuses, game scores and final winners. Display court information once the P1 court feature is available. |
| FR-23 | Refresh public tournament information automatically when viewed, without requiring visitors to manually reload the page. |

## 2. Functional requirements - Collegiate pilot (P1)

| ID | The system shall... |
| --- | --- |
| FR-24 | Allow organizers to configure courts, view ready matches and track active court assignments. |
| FR-25 | Allow assignment of an eligible match to an available court. Prevent overlapping court assignments and simultaneous active matches involving the same participant, including across events. |
| FR-26 | Release the assigned court when a match completes or when an authorized organizer changes its assignment. |
| FR-27 | Allow authorized score corrections with a mandatory reason, only before affected downstream competitive matches have started. Recalculate affected results and derived states without rewriting played matches. |
| FR-28 | Provide authorized organizers with audit history for administrative changes and result corrections, identifying the actor, time, action and relevant before/after values. |
| FR-29 | Allow bulk participant import from CSV, reporting invalid rows and respecting registration constraints; do not assume identical names identify the same person. |

## 3. Non-functional requirements

| ID | Category | Requirement |
| --- | --- | --- |
| NFR-01 | Access control | Verify identity, tournament membership and role for every protected operation, including nested resources. Reject unauthorized access without exposing private data. |
| NFR-02 | Security and privacy | Protect credentials, sessions and invitation secrets; validate untrusted inputs; use encrypted transport in deployment; exclude private account details and draft data from public views and exclude secrets from logs. |
| NFR-03 | Integrity | Keep related changes to scores, advancement, lifecycle, audit records and court occupancy (when enabled) all-or-nothing. Reject stale conflicting writes and preserve valid state on failure. |
| NFR-04 | Traceability | Record key administrative and match-result actions from MVP onward; expose the audit history to organizers in P1. Prevent ordinary users from altering historical audit records. |
| NFR-05 | Usability | Support desktop and mobile browsers, keyboard-accessible controls, meaningful validation feedback and readable public brackets without installation. |
| NFR-06 | Time handling | Represent the same event instant consistently across time zones and present tournament-local dates and times clearly. |
| NFR-07 | Reliability | Persist committed changes across application restarts and return actionable errors for recoverable failures without displaying internal error details. |
| NFR-08 | Maintainability | Verify core domain behavior, authorization, persistence and complete tournament workflows through automated tests. |

## 4. Proposed operating limits and unresolved requirements

- Current backend design proposes up to 128 active entries per event, consecutive seeds starting at 1, best-of 1/3/5 games, and public refresh every 10–15 seconds. These limits are provisional, not permanent product restrictions.
- Confirm exact seed and bye placement rules in the business-logic specification.
- Confirm policy for retirements, double withdrawals, no-contests and unpublishing draws before the collegiate pilot. These are not implicitly supported by the MVP.
- Establish measurable performance, availability and recovery targets before deployment; expected concurrency and workloads have not yet been agreed.

## 5. Related documentation

- The PRD owns product goals and scope; the database and API/backend designs specify implementation
- Detailed algorithms and scoring legality, endpoint contracts, security mechanisms and test cases belong in the corresponding technical documents
- Requirement IDs here should be referenced by those documents and acceptance tests.

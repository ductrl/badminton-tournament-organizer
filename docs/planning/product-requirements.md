# Product Requirements Document

## 1. Problem and objective

Collegiate/local badminton tournaments often rely on spreadsheets, manually updated brackets and verbal announcements. This creates administrative overhead, increases the risk of errors and makes it difficult for players to know when and where they compete.

Thus, this is a centralized web application that enables collegiate clubs to organize and run tournaments with less manual coordination, reliable bracket progression and accessible tournament information.

## 2. Target users

- Tournament owners and organizers
- Players and spectators

## 3. Product scope

| Priority | Capabilities |
| --- | --- |
| P0 - MVP | Organizer accounts and collaboration; tournament creation, editing, publication and completion; custom singles and doubles events and divisions; manual participant registration; single-elimination and round-based A/B/C/D Drop Flight draws with manual seeding, randomized unseeded placement and automatic byes; configurable scoring, manual result entry and automatic winner/eligible-loser progression; shareable, mobile-friendly public brackets and results. |
| P1 - Collegiate pilot | Manual court assignment and occupancy tracking; overlapping-player conflict prevention; controlled result corrections and audit history; CSV participant import. |
| P2 - Future | Round robin; group stage plus knockout; first-played-match consolation and arbitrary division routing; automated court scheduling; real-time push updates. |

**Out of scope:** Player accounts and self-registration, referee interfaces, player-submitted scores, online payments, rankings and social features.

## 4. Proposed success criteria

- Organizers can complete a single-elimination or Drop Flight tournament from setup to final results without maintaining a separate bracket spreadsheet.
- Seeded and unseeded singles and doubles entries progress correctly, including byes. In Drop Flight, players can see all four divisions before the qualifying matches are played; the system routes them automatically according to the round in which they win or lose.
- Byes advance the entrant without recording a played win, and cannot create a loser for a lower division. Organizers see warnings when a drop-flight division will have fewer than two potential continuation entrants.
- Authorized organizers can collaborate without unauthorized changes or conflicting results corrupting the tournament.
- Players and spectators can find published draws and current results on mobile without logging in.
- A collegiate pilot can run matches using court assignments and conflict detection, reducing manual coordination.

## 5. Documentation boundaries

- Detailed system behavior and acceptance rules belong in the SRS. The [bracket engine design](../design/bracket-engine.md) owns the exact round-based routes and automatic resolution rules.
- Technical architecture, database models, algorithms, API contracts, security controls, testing and implementation milestones belong in their respective documents.

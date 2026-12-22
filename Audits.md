# Audits

The course plan has three audits of the project. Every problem an audit finds becomes a card on the board with Item Type **Audit Finding**, assigned to a member and planned in a sprint. A finding is closed with a pull request linked to its card.

| Audit | Date |
|---|---|
| Audit 1 | October 20, 2026, during Sprint 1 |
| Audit 2 | November 10, 2026, after Sprint 2 |

For the Sprint 1 review, at least two findings had to be fixed through pull requests. Nine were fixed. Sprint 2 fixed five more before Audit 2.

## How an audit works

1. **Self-audit:** the team grades its own project from 1 to 4 in each criterion of the rubric, with one piece of evidence per criterion.
2. **Cross-audit:** another team reviews the repository with the same rubric.
3. **Validation:** the instructor reviews the criteria where the two grades do not match.
4. **To the board:** every criterion graded 1 or 2 becomes a card of the sprint.

Grades: 1 does not exist · 2 incipient · 3 acceptable · 4 solid.

| # | Criterion | Key question |
|---|---|---|
| 1 | Traceability with the design | Is what was coded what was designed? |
| 2 | Project structure | Can someone new find things in 5 minutes? |
| 3 | Clean code | Can it be understood without the author explaining it? |
| 4 | Validations and errors | What happens if I send the form empty? |
| 5 | Basic security | Can I get in or delete something without permission? |
| 6 | Database | Can the database be built again from scratch? |
| 7 | Git and teamwork | Can you see who did what? |
| 8 | Testability | Could a test be written with Jest? |
| 9 | Usability and interface | Can a new user do the main task without help? |
| 10 | Documentation and deployment | Can another person run it by following the README? |

## Findings

The "Defect" column links the finding to the defect of the [test plan](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Testing#defects) that describes it, when there is one.

### Fixed

| Card | Finding | Owner | Sprint | Fixed by | Defect |
|---|---|---|---|---|---|
| [#168](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/issues/168) | Sync `database/schema.sql` with the migrations | Michael Isaza | Sprint 1 | [PR #169](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/pull/169) | |
| [#202](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/issues/202) | Fix the date overlapping the text in the recent changes list | David León | Sprint 1 | [PR #222](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/pull/222) | DEF-017 |
| [#203](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/issues/203) | Keep the main buttons on one line on phones | Jhoan Almario | Sprint 1 | [PR #208](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/pull/208) | DEF-019 |
| [#204](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/issues/204) | Remove the horizontal scroll from the admin dashboard on phones | David León | Sprint 1 | [PR #222](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/pull/222) | DEF-018 |
| [#218](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/issues/218) | Show the home cards in one column on tablets | Michael Isaza | Sprint 1 | [PR #219](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/pull/219) | DEF-020 |
| [#228](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/issues/228) | Normalize the Git author names with a `.mailmap` file | Jhoan Marín | Sprint 1 | [PR #238](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/pull/238) | |
| [#229](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/issues/229) | Add `runProjectParkea.md` and npm scripts for the database | Jhoan Almario | Sprint 1 | [PR #246](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/pull/246) and [PR #247](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/pull/247) | |
| [#230](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/issues/230) | Keep the user status switch visible on laptops in user management | David León | Sprint 1 | [PR #243](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/pull/243) | DEF-022 |
| [#231](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/issues/231) | Add the first Jest tests and an `npm test` script | Stiven Sánchez | Sprint 1 | [PR #244](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/pull/244) | |
| [#178](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/issues/178) | End the session when an administrator loses the role | David León | Sprint 2 | [PR #250](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/pull/250) and [PR #264](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/pull/264) | DEF-010 |
| [#232](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/issues/232) | Accept zone locations only inside Colombia | Julián Quintero | Sprint 2 | [PR #285](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/pull/285) and [PR #286](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/pull/286) | |
| [#233](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/issues/233) | Decide on the parking hours shown on the admin home page | Michael Isaza | Sprint 2 | [PR #289](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/pull/289) | |
| [#239](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/issues/239) | Keep the recent payments date on one line | Jhoan Almario | Sprint 2 | [PR #256](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/pull/256) | DEF-024 |
| [#251](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/issues/251) | Update body-parser and zod to fix new audit warnings | David León | Sprint 2 | [PR #252](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/pull/252) and [PR #253](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/pull/253) | DEF-025 |
| [#234](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/issues/234) | Allow only valid characters in vehicle brand, model and color | Jhoan Almario | Sprint 3 | [PR #362](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/pull/362) and [PR #365](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/pull/365) | |

Every finding of Audit 1 is fixed: the last one, #234, was closed in Sprint 3, on November 22, 2026.

## What changed with each fix

- **#168:** `database/schema.sql`, the readable copy of the database design, now matches the tables that the migrations create. See [Data dictionary](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Data-dictionary).
- **#202:** in user management, the date of each entry of "Cambios recientes" no longer covers its text, and the time stays on one line.
- **#203:** the buttons of the home page stay on one line on phones, and the buttons of the vehicle and reservation forms are stacked.
- **#204:** the table that gives the charts a text alternative no longer widens the dashboard on phones.
- **#218:** the home page cards are shown in one column on tablets, so they are not too narrow.
- **#228:** each member appears under one name in the Git history.
- **#229:** the step-by-step guide to run PARKEA locally, and the scripts `db:create`, `db:migrate`, `db:seed` and `db:reset`. See [Getting started](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Getting-started).
- **#230:** the actions column of the user management table stays in sight when the table is wider than its card.
- **#231:** the first automated tests of the API, with Jest and Supertest. See [Testing](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Testing#automated-tests).
- **#178:** when an administrator loses the role, the web app ends the session on the next request and the sign-in screen says "Tus permisos cambiaron. Inicia sesión de nuevo.", instead of keeping the administrator menu with errors.
- **#232:** the API rejects zones outside a rectangle that covers Colombia, San Andrés and Leticia included, with `COORDINATES_OUTSIDE_COLOMBIA`; the zone form shows the message and its map stays inside Colombia. See [API reference](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/API-reference#post-zones).
- **#233:** the Product Owner chose to remove the promise of opening hours from the administrator home page, since zones have no hours. The opening hours themselves are HU-29, to be decided in the Sprint 3 planning.
- **#239:** the date of "Pagos recientes" in the administrative dashboard stays on one line; the table scrolls inside its card on phones.
- **#251:** `npm audit fix` updated body-parser in the backend, and zod and follow-redirects in the frontend, removing the new high severity warnings.
- **#234:** the brand, the model and the color of a vehicle accept only letters, numbers, spaces, hyphens and periods, with at least one letter or number, in the API and in the vehicle forms. Since #429 the brand is chosen from a list (see [User stories](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/User-stories)).
## Audit 2 findings — November 10, 2026

The audit of v0.2 produced the following cards. As of December 21, 2026, all 20 are closed: #305 and #314, the last two, were closed in Sprint 4.

| Card | Finding | Status |
|---|---|---|
| [#298](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/issues/298) | The admin dashboard used the wrong day boundary for Colombia and mislabeled its weekly and monthly ranges. | Closed |
| [#299](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/issues/299) | A user could hold spots with unlimited unpaid reservations and register unlimited vehicles. The limits are now 2 pending reservations and 5 active vehicles per user. | Closed |
| [#300](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/issues/300) | Missing request bodies, empty profile edits and simultaneous registrations needed consistent error handling. Invalid requests return 400 and duplicate registrations return 409. | Closed |
| [#301](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/issues/301) | Production logged SQL queries, and repeated attempts to change a password lacked a limit. | Closed |
| [#302](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/issues/302) | The published website needed security headers and a documented way to verify them. | Closed |
| [#303](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/issues/303) | Pull requests lacked automated lint, build and test checks. | Closed |
| [#304](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/issues/304) | Admin actions could produce inconsistent results when requests arrived together or users clicked repeatedly. | Closed |
| [#305](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/issues/305) | The reservation form should warn users before submission when a zone cannot accept the reservation or a pending balance blocks it. | Closed |
| [#306](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/issues/306) | The user home needed to show the active stay first, or the nearest upcoming reservation. | Closed |
| [#307](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/issues/307) | Vehicle screens could show stale data, tabs could show an outdated session, and signing in again could lose the requested page. | Closed |
| [#308](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/issues/308) | The zone map had zoom-limit and coordinate-entry errors. | Closed |
| [#309](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/issues/309) | Admin dashboard labels, chart entries and long zone names were hard to read at some screen widths. | Closed |
| [#310](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/issues/310) | Account forms needed larger touch targets, clearer placeholder text and appropriate autocomplete fields. | Closed |
| [#311](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/issues/311) | Several screens lost keyboard focus or had missing headings, unclear accessible names or small controls. | Closed |
| [#312](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/issues/312) | Account forms accepted invalid names and phone numbers. | Closed |
| [#313](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/issues/313) | Password rules were duplicated, and source comments and logs used inconsistent languages. | Closed |
| [#314](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/issues/314) | Repository documentation, author attribution and package versions needed corrections. | Closed |
| [#315](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/issues/315) | A rendering error could leave a blank page without a way back to the home screen. | Closed |
| [#316](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/issues/316) | Three product rules needed decisions and tests: zero rates, payment after entry and administrator access to user screens. | Closed |
| [#317](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/issues/317) | The backend needed automated reservation and payment tests and an ESLint check. | Closed |
## Audit of November 16, 2026

The table groups findings by their GitHub card. A finding can appear on two cards when the backend, frontend or documentation was tracked separately. Status is the state of each card on December 21, 2026.

| Finding IDs | Card | Work tracked | Status |
|---|---|---|---|
| AUD-001 | [#370](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/issues/370) | Configure the primary administrator through environment variables and require explicit opt-in for the local demo account. | Closed |
| AUD-002, AUD-031, AUD-032, AUD-035 | [#373](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/issues/373) | Assign parking spots for the requested time range and cover the rule with a migration, transaction locks and integration tests. | Closed |
| AUD-002 | [#375](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/issues/375) | Show whether a zone has room for the hours selected on the reservation screen. | Closed |
| AUD-003, AUD-004 | [#371](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/issues/371) | Lock the zone before the spot to avoid deadlocks when capacity changes, and preserve the underlying error in the log. | Closed |
| AUD-005, AUD-015, AUD-016, AUD-028 | [#372](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/issues/372) | Add database constraints and indexes, enforce required columns and align `schema.sql` with the migrated database. | Closed |
| AUD-006, AUD-007, AUD-018 | [#377](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/issues/377) | Correct the dashboard's active reservations, remove a payment status that never occurs and pause refreshes while the tab is hidden. | Closed |
| AUD-008 | [#383](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/issues/383) | Limit repeated sign-up attempts rejected because the email or document is already registered. | Closed |
| AUD-009, AUD-020, AUD-021, AUD-029 | [#378](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/issues/378) | Validate startup configuration, check service health, log where errors occur and standardize API responses. | Closed |
| AUD-010 | [#381](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/issues/381) | Test payments and both reservation jobs against a real MySQL database. | Closed |
| AUD-011 | [#382](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/issues/382) | Measure coverage across the frontend and test payment, reservation confirmation and session handling. | Closed |
| AUD-012 | [#384](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/issues/384) | Run the SRS load test CP-060 locally and record the result. | Closed |
| AUD-013, AUD-014, AUD-025 | [#380](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/issues/380) | Bring the release to `main`, carry the hosted connection fix back to `backend` and clean up repository files. | Closed |
| AUD-017 | [#391](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/issues/391) | Record when a reservation is created, cancelled or finished and when a payment is refunded. | Closed in Sprint 5 |
| AUD-019 | [#379](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/issues/379) | Show administrators which accounts still have an unverified email address. | Closed |
| AUD-022 | [#311](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/issues/311) | Correct accessibility issues, including the user menu's accessible name and undersized controls. | Closed |
| AUD-023, AUD-024, AUD-031, AUD-033, AUD-034 | [#386](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/issues/386) | Update the wiki and deployment notes. Document differences from the SRS, retention of tokens and unverified accounts, and the scope of the administrator change log. | Closed |
| AUD-030 | [#385](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/issues/385) | Tell users when the API is waking up and offer a retry if it fails to respond. | Closed |

### November 16 findings without a dedicated card

| Finding | Impact and current status | Recommendation |
|---|---|---|
| AUD-026 — Architecture (low) | **Partially addressed.** The SRS describes a service layer. The project has extracted shared logic into `availability.js` (#373), `accountOpenItems.js` (#348), `zoneVehicleTypes.js` (HU-31) and, in Sprint 5, `zoneAdmins.js`, `zoneCreation.js`, `zonePanel.js`, `zonePhotos.js`, `zoneReviews.js` and `accountDeletion.js`: 9 services in `backend/src/services`. The component diagram (version 7, #495) shows them inside its business components. Validation is still split between validator files, inline checks in the reservation and vehicle routes, and manual checks in `zona.controller.js`. This adds maintenance work. | Extract shared rules when changing the affected code and keep the architecture diagram current (#318). |
| AUD-027 — Code quality (low) | **Open.** User and admin sign-in still duplicate logic, and vehicle registration and editing still have separate forms with repeated code. The reservation controller and five frontend pages (AdminUsers, PayReservation, ReservationConfirmation, Reservations and ReserveSpot) exceed 700 lines; on December 20, 2026 (`v0.5`) they are still the only files over 700 lines. A rule change can require edits in two places. | Consolidate duplicated logic as each affected file is changed. |

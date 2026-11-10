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

### Pending

| Card | Finding | Owner | Sprint | Status |
|---|---|---|---|---|
| [#234](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/issues/234) | Allow only valid characters in vehicle brand, model and color | Jhoan Almario | Sprint 3 | Backlog |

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

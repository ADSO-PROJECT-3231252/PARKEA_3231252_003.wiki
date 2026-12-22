# Project management

The team works with Scrum and manages the work on a GitHub Projects board. The project has five sprints of two weeks from October 13, 2026: Sprint 5 ended on December 21 with version `v0.5`. A Sprint 6 is planned for 2027, and the final demo is in 2027 too; both dates are to be confirmed.

## Scrum roles

| Role | Who |
|---|---|
| Product Owner | Michael Isaza, for the whole project. Manages the backlog, sets priorities and accepts the stories |
| Scrum Master | Rotates every sprint. Sprint 1: Jhoan Marín. Sprint 2: David León. Sprint 3: Jhoan Almario. Sprint 4: Stiven Sánchez. Sprint 5: Julián Quintero |
| Development team | All six members: Michael Isaza, Jhoan Marín, Stiven Sánchez, David León, Jhoan Almario and Julián Quintero (who joined on November 4, 2026). The Product Owner and the Scrum Master also write code |
| Instructor | The client: approves the MVP, reviews every sprint review and audits the project |

## The board

The board is [PARKEA - Sprint Board](https://github.com/orgs/ADSO-PROJECT-3231252/projects/1), in GitHub Projects. It is private: only the team and the instructor can open it.

| View | What it shows |
|---|---|
| Sprint Board | The cards of the current sprint, by status |
| Product Backlog | Every card in a table, grouped by sprint, with the total points of each sprint |
| Roadmap | The sprints on a timeline |

Every card is a GitHub issue with these fields:

| Field | Values |
|---|---|
| Status | Backlog → To Do → In Progress → In Review (PR) → Done |
| Sprint | Sprint 1 to Sprint 5 |
| Priority | Must, Should, Could |
| Item Type | User Story, Technical Task, Audit Finding |
| Points | Estimated size of the work |

| Item type | What it is |
|---|---|
| User Story | A functionality from the user's point of view, with its acceptance criteria. See [User stories](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/User-stories) |
| Technical Task | Work that is not a story: fixes found in reviews, security, dependencies, documentation |
| Audit Finding | Something an audit asked to fix. See [Audits](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Audits) |

Each pull request is linked to its card from the **Development** panel and says `Part of #<issue>` (see [Git workflow and conventions](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Git-workflow-and-conventions#flow-of-a-change)).

## Definition of Done

A card moves to **Done** only when:

- It meets all its acceptance criteria.
- Its pull request was reviewed and approved by another member.
- It validates the input and handles the errors.
- There are no credentials in the repository.
- The README is up to date.

A story that was merged with an acceptance criterion still missing stays out of Done until that criterion is met.

## Sprints and key dates

| Period | Dates | Focus of the course plan | Milestone |
|---|---|---|---|
| Sprint 1 | October 13 – 26, 2026 | Audit the project, define the MVP and fix the findings | Sprint review on October 27, with version `v0.1` |
| Sprint 2 | October 27 – November 9, 2026 | Git as a team, validations and error handling | Audit 2 on November 10, with version `v0.2` |
| Sprint 3 | November 10 – 23, 2026 | Security, refactoring and testable code | Version `v0.3`, deployed on November 23 |
| Sprint 4 | November 24 – December 7, 2026 | Usability, README and deployment. From November 24 (feature freeze) only fixes and polish, but some new features still entered, because the instructor allowed it | Version `v0.4`, deployed on December 6 |
| Final adjustments | December 2 – 11, 2026, in the course plan | Final adjustments and upload of the evidence | |
| Sprint 5 | December 8 – 21, 2026 | Zone administrators, parking requests, reviews and PQRS. Feature freeze from December 18 | Version `v0.5`, deployed on December 20 |
| Sprint 6 | 2027, to be confirmed | | |
| Final demo | 2027, to be confirmed (it was planned for December 1, 2026) | Live demo and individual presentation | |

Every sprint ends with a sprint review (a live demo of what was finished) and a retrospective (what to start, stop and continue doing).

## Sprint 1

**Goal:** finish the reservation confirmation, the simulated payment, zone management and creation, user management and the zones map, and close the pending fixes of the stories already delivered.

36 cards, 106 points:

| Type | Cards |
|---|---|
| User stories | 13: HU-01, HU-02, HU-04, HU-08, HU-15, HU-17, HU-19, HU-20, HU-21, HU-22, HU-23, HU-25 and HU-26 |
| Technical tasks | 14, including this wiki (#245) |
| Audit findings | 9 (see [Audits](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Audits)) |

## Sprint 2

**Goal:** let users cancel a reservation, see their booking history, park without a chosen exit time and extend a stay (HU-16, HU-18, HU-27 and HU-28), and make the system more reliable with stronger validations and error handling, attempt limits, safe handling of simultaneous requests, real recovery emails and the first frontend tests.

The sprint started with 19 cards and 54 points, and new cards found during the reviews were added to it. It closed with 27 cards and 63 points, 26 of them done; the last one was this wiki update (#275).

| Type | Cards |
|---|---|
| User stories | 4: HU-16, HU-18, HU-27 and HU-28 |
| Audit findings and defects | 5: #232, #233, #178 (DEF-010), #239 (DEF-024) and #251 (DEF-025) |
| Technical tasks | 18: #177, #191, #192, #193, #194, #195, #196, #197, #198, #201, #240, #241, #258, #261, #268, #275, #288 and #295 |

Result: the goal was met. The four stories were finished with all their acceptance criteria, `backend` and `frontend` were integrated into `develop` (pull request #294) and tagged `v0.2`, and the published site was updated on November 9. At the end of the sprint there are 105 backend tests and 77 frontend tests (see [Testing](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Testing)), and the README, the API reference and the database schema of the repository were brought up to date (#295).

## Sprint 3

November 10 – 23, 2026. Focus of the course plan: security, refactoring and testable code.

It starts on November 10 with 8 cards and 20 points estimated so far:

| Type | Cards |
|---|---|
| User stories | 1: HU-30, email verification, which uses the real emails of #241 (8 points) |
| Technical tasks | 6: #182, #183, #199, #200, #280 (branded email template, not estimated yet) and #281 |
| Audit findings | 1: #234 |

The findings of Audit 2 (November 10) are added as Audit Finding cards. HU-29, the zone opening hours, is not in the sprint: it waits for a decision of the Product Owner.

During the sprint the Product Owner decided HU-29 and added it, and his audit of November 16 (35 findings) became new cards. These cards were closed in the sprint:

| Type | Cards |
|---|---|
| User stories | 2: HU-29 (zone opening hours) and HU-30 (email verification) |
| Technical tasks and audit findings | 39: #182, #183, #199, #200, #234, #280, #298, #299, #300, #301, #302, #303, #304, #306, #307, #308, #309, #310, #311, #312, #313, #315, #316, #317, #318, #330, #331, #337, #339, #347, #348, #349, #357, #361, #370, #371, #372, #373 and #375 |

Result: the goal was met. HU-29 and HU-30 were finished, so 30 of the 31 user stories of the product are done. HU-31 (vehicle types per zone, #416) was added on November 23, but there was not enough time to build it, so it moved to Sprint 4. The sprint added security headers to the website (#302), limits and safer transactions in the API (#299, #300, #301, #304, #348, #371), spots taken only for the hours of each reservation (#373, #375), the rules of the API inside the database (#372), and checks on every pull request with GitHub Actions (#303). `backend` and `frontend` were integrated into `develop` (pull request #417) and tagged `v0.3`, and the published site was updated on November 23 with 12 new migrations. At the end of the sprint there are 925 backend unit tests, 90 backend integration tests on MySQL and 915 frontend tests.

## Sprint 4

November 24 – December 7, 2026. Focus of the course plan: usability, README and deployment. From November 24 the features were frozen, but some new ones still entered, because the instructor allowed it.

28 cards, 115 points, all of them Done:

| Type | Cards |
|---|---|
| User stories | 5: HU-31 (#416, vehicle types per zone, moved from Sprint 3), and four cards of this type without an HU number: #376 (the terms and the personal data policy), #428 (bicycles and motocarros), #429 (the brand from a list) and #431 (the accessibility panel) |
| Technical tasks | 7: #281, #314, #387, #427, #430, #432 and #465 |
| Audit findings | 16: #305, #377, #378, #379, #380, #381, #382, #383, #384, #385, #386, #388, #389, #390, #395 and #412 |

Result: the goal was met. With HU-31 the 31 user stories of the product were done. The sprint added the vehicle types per zone, with their spots and rates, the terms and the personal data policy (Ley 1581 de 2012), the new vehicle types and the brand from a list, the accessibility panel, the integration tests of payments and jobs, and the local load test of the SRS (CP-060, passed). `backend` and `frontend` were integrated into `develop` (pull request #470), `develop` went to `main` for the first time (pull request #471), and `v0.4` was tagged on `main`. The published site was updated on December 6 with 8 new migrations. At the end of the sprint there are 1527 backend unit tests, 200 backend integration tests on MySQL and 1888 frontend tests.

## Sprint 5

December 8 – 21, 2026. Scrum Master: Julián Quintero. Feature freeze from December 18.

**Goal:** a third role, the zone administrator, for the owners of a parking lot: they ask to publish it, and once the super admin approves it they manage only their own zones; and the reviews of the zones and the PQRS.

48 cards, 123 points. The seven user stories have no points: their work is in the technical tasks.

| Type | Cards |
|---|---|
| User stories | 7: HU-32 (#473), HU-33 (#474), HU-34 (#475), HU-35 (#476), HU-36 (#477), HU-37 (#478) and HU-38 (#479) |
| Technical tasks | 31: #480, #481, #482, #483, #484, #485, #486, #487, #488, #489, #490, #491, #492, #493, #494, #495, #498, #505, #507, #508, #529, #530, #531, #532, #541, #544, #546, #549, #551, #557 and #565 |
| Audit findings | 10: #391, #496, #497, #499, #500, #501, #502, #503, #504 and #506 |

Result: the goal was met. The seven stories were finished, so the 38 user stories of the product are done. The sprint also added version 2.0 of the terms with the history of every acceptance (#488, #565), the deletion of the data of an account on request (#498), the dates of reservations, payments and zones (#391), the version of the release in the footer (#508), and fixes for sign-ups and password recoveries at the same time (#502, #546). `backend` and `frontend` were integrated into `develop` (pull request #577), `develop` went to `main` (pull request #579), and `v0.5` was tagged on `main`. The published site was updated on December 20 with 12 new migrations, 53 in total. At the end of the sprint there are 1918 backend unit tests, 622 backend integration tests on MySQL and 2922 frontend tests. The last card was this wiki update (#557).

## Before the sprints

The board was organized in sprints from October 13, 2026. 68 cards have no sprint: the work finished before that date, all Done. They are 11 user stories (HU-03, HU-05, HU-06, HU-07, HU-09, HU-10, HU-11, HU-12, HU-13, HU-14 and HU-24) and the pull requests of the first months, each with its own card.

HU-29 had no sprint either while it waited for a decision of the Product Owner (see card #233). He decided it during Sprint 3, where it was added and finished.

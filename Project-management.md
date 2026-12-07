# Project management

The team works with Scrum and manages the work on a GitHub Projects board. The course plan has four sprints from October 13, 2026, and on the board Sprint 4 ends on December 7. The date of the final demo is to be confirmed: it was planned for December 1.

## Scrum roles

| Role | Who |
|---|---|
| Product Owner | Michael Isaza, for the whole project. Manages the backlog, sets priorities and accepts the stories |
| Scrum Master | Rotates every sprint. Sprint 1: Jhoan Marín. Sprint 2: David León. Sprint 3: Jhoan Almario. Sprint 4: Stiven Sánchez |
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
| Sprint | Sprint 1 to Sprint 4 |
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
| Final demo | To be confirmed (it was planned for December 1, 2026) | Live demo and individual presentation | |
| Final adjustments | December 2 – 11, 2026 | Final adjustments and upload of the evidence | |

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

## Before the sprints

The board was organized in sprints from October 13, 2026. 68 cards have no sprint: the work finished before that date, all Done. They are 11 user stories (HU-03, HU-05, HU-06, HU-07, HU-09, HU-10, HU-11, HU-12, HU-13, HU-14 and HU-24) and the pull requests of the first months, each with its own card.

HU-29 had no sprint either while it waited for a decision of the Product Owner (see card #233). He decided it during Sprint 3, where it was added and finished.

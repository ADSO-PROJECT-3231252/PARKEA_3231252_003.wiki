# PARKEA (SIGMUI)

**Smart urban parking reservation system**

ADSO (Análisis y Desarrollo de Software) · SENA CDITI · Ficha 3231252 · Group 003

PARKEA is the final project of the team: a web application where people find parking zones, register their vehicles, reserve a spot for a time range and pay with a simulated payment (no real money is charged). The owners of a parking lot ask to publish it and manage their own zones as zone administrators, and the users rate the zones and send PQRS. The administrator (super admin) manages every zone and the user accounts, answers the requests and follows a dashboard with real-time metrics. Its full name in the SRS is *Sistema Integral de Gestión de Movilidad Urbana Inteligente* (SIGMUI).

This wiki describes the code of `main` on December 20, 2026: version `v0.5`, of Sprint 5.

## Try it

| | |
|---|---|
| Web app | https://parkea-web-sena-gcf8d5ggfcdncyam.chilecentral-01.azurewebsites.net |
| API health check | https://parkea-api-sena-c2bjcbhqg7f3epfz.chilecentral-01.azurewebsites.net/api/health |

The hosted version uses a free plan that sleeps after about 20 minutes without visits: the first visit after that takes 30 to 60 seconds. To run PARKEA on your computer, see [Getting started](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Getting-started).

## Team

| Name | Scrum role | GitHub |
|---|---|---|
| Michael Isaza | Product Owner · Developer | [@MichaelIsaza](https://github.com/MichaelIsaza) |
| Jhoan Marín | Scrum Master (Sprint 1) · Developer | [@jhoanmarin227](https://github.com/jhoanmarin227) |
| David León | Scrum Master (Sprint 2) · Developer | [@David-Leon1089](https://github.com/David-Leon1089) |
| Jhoan Almario | Scrum Master (Sprint 3) · Developer | [@centinel117](https://github.com/centinel117) |
| Stiven Sánchez | Scrum Master (Sprint 4) · Developer | [@Stiven5-ctrl](https://github.com/Stiven5-ctrl) |
| Julián Quintero | Scrum Master (Sprint 5) · Developer, since November 4, 2026 | [@JulianQuintero-02](https://github.com/JulianQuintero-02) |

The Product Owner is the same for the whole project; the Scrum Master changes every sprint. See [Project management](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Project-management).

## Status

| | |
|---|---|
| User stories | 38. HU-32 to HU-38 (zone administrators, parking requests, "Mi parqueadero", the photo of a zone, reviews, PQRS and invitations) are in `v0.5`, so the 38 are in the code. See [User stories](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/User-stories) |
| Sprint 1 | October 13 – 26, 2026. Review on October 27, version `v0.1` |
| Sprint 2 | October 27 – November 9, 2026. Audit 2 on November 10, version `v0.2` |
| Sprint 3 | November 10 – 23, 2026. Version `v0.3`, deployed on November 23 |
| Sprint 4 | November 24 – December 7, 2026. Feature freeze from November 24. Version `v0.4`, deployed on December 6 |
| Sprint 5 | December 8 – 21, 2026. Feature freeze from December 18. Version `v0.5`, deployed on December 20 |
| Sprint 6 | Planned for 2027. Dates to be confirmed |
| Final demo | In 2027. Date to be confirmed |

## Links

| | |
|---|---|
| Repository | https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003 |
| Sprint board (team and instructor) | [PARKEA - Sprint Board](https://github.com/orgs/ADSO-PROJECT-3231252/projects/1) |
| Mockups (Figma) | [PARKEA mockups](https://www.figma.com/design/SD51rDFRFIsGMBIgsyi4Pc/mockups?m=auto&t=9VyC7gVJMe21xsWs-6) |
| Versions | [Releases](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/releases): `v0.1` (Sprint 1), `v0.2` (Sprint 2), `v0.3` (Sprint 3), `v0.4` (Sprint 4) and `v0.5` (Sprint 5) |
| README | [README.md](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/blob/develop/README.md) on `develop` |
| Run guide | [runProjectParkea.md](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/blob/develop/runProjectParkea.md) on `develop` |

## Contents of this wiki

**The project**

- [Requirements](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Requirements): what the SRS asks for and where each requirement is met.
- [User stories](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/User-stories): the 38 stories, with a link to each issue.
- [Use cases](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Use-cases): the 14 use cases and their actors.
- [Diagrams](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Diagrams): architecture, components, deployment, classes, entity-relationship, context, sequences and use cases.

**Development**

- [Getting started](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Getting-started): run PARKEA on your computer.
- [Tech stack](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Tech-stack): technologies and versions.
- [API reference](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/API-reference): every endpoint, with its body, answer and errors.
- [Data dictionary](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Data-dictionary): every table and column of the database.
- [Design system](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Design-system): colors, type, components and accessibility.
- [Git workflow and conventions](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Git-workflow-and-conventions): branches, commits, pull requests and code rules.

**Quality and delivery**

- [Testing](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Testing): automated tests, reviews and the test plan.
- [Audits](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Audits): audit findings and the pull requests that fixed them.
- [Deployment](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Deployment): how PARKEA is published on Azure.

**Management**

- [Project management](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Project-management): Scrum roles, the board, the Definition of Done and the sprints.

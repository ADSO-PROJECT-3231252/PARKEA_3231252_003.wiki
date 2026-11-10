# Diagrams

The nine diagrams the SRS asks for (sections 3.1 to 3.7), plus the use case diagram. All of them match the code of October 24, 2026 (`backend` at `4d673fb`, `frontend` at `4f1c019`), and the deployment diagram shows the Azure setup. This is version 5 of the diagrams. Sprint 2 changed a few things that are not drawn yet; they are listed in [Changes since version 5](#changes-since-version-5).

The source is one draw.io file with one tab per diagram: [download PARKEA_diagrams.drawio](https://raw.githubusercontent.com/wiki/ADSO-PROJECT-3231252/PARKEA_3231252_003/files/PARKEA_diagrams.drawio). Open it at [app.diagrams.net](https://app.diagrams.net) or in the draw.io extension of VS Code. To see an image at full size, click it.

| # | Diagram | SRS |
|---|---|---|
| 1 | [Architecture](#1-architecture) | 3.1 |
| 2 | [Components](#2-components) | 3.2 |
| 3 | [Deployment](#3-deployment) | 3.3 |
| 4 | [Classes](#4-classes) | 3.4 |
| 5 | [Entity-relationship model](#5-entity-relationship-model) | 3.5 and 6 |
| 6 | [Context (C4 level 1)](#6-context-c4-level-1) | 3.6 |
| 7 | [Sequence: user registration](#7-sequence-user-registration) | 3.7, process 1 |
| 8 | [Sequence: JWT authentication](#8-sequence-jwt-authentication) | 3.7, process 2 |
| 9 | [Sequence: reservation and payment](#9-sequence-reservation-and-payment) | 3.7, process 3 |
| 10 | [Use cases](#10-use-cases) | Not in the SRS; it comes from the test plan |

## Changes since version 5

Sprint 2 (October 27 to November 9, 2026) changed the code in ways that the images below do not show yet. Until version 6 of the diagrams, these are the differences:

| Diagram | What changed in Sprint 2 | Where it is described |
|---|---|---|
| 4. Classes | `Reserva` has `openEnded`, and `Pago` has `type` (`initial`, `extension`, `balance`). New controller functions: `terminar` and `ampliar` (reservations) and `pagarSaldo` (payments) | [API reference](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/API-reference) |
| 5. Entity-relationship model | `reservations.open_ended`; `payments.type` and the generated column `initial_reservation_id`. A reservation now has **many payments** (only one initial), not at most one | [Data dictionary](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Data-dictionary#payments) |
| 3. Deployment and 6. Context | On the published site the API sends the emails through Resend, from `no-reply@parkeaweb.me`, instead of Mailtrap. Mailtrap is still used on each computer | [Deployment](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Deployment#email-resend) |
| 9. Sequence: reservation and payment | Two new flows: the open stay (pay the first hour, finish it, pay the balance, HU-27) and extending a stay (HU-28) | [Use cases](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Use-cases#cu-06-reserve-a-spot-and-view-the-history) |

## 1. Architecture

PARKEA is a client-server system in three logical tiers, and each tier only talks to the one next to it: the browser never reaches the database.

- **Presentation:** the React single-page application, with its pages, shared components, routes, session and API client.
- **Business logic:** the Express API, where every request goes through routes, the authentication and validation middlewares, and the controllers, plus the two background jobs.
- **Persistence:** the Sequelize models and the MySQL database.

![Architecture diagram](https://raw.githubusercontent.com/wiki/ADSO-PROJECT-3231252/PARKEA_3231252_003/images/diagrams/01-architecture.png)

## 2. Components

The modules of the web app and of the API, and what each one depends on. The web app talks to the API only through its REST interface (JSON over HTTPS, with the JWT in the `Authorization` header).

![Component diagram](https://raw.githubusercontent.com/wiki/ADSO-PROJECT-3231252/PARKEA_3231252_003/images/diagrams/02-components.png)

## 3. Deployment

Where each part runs in Microsoft Azure and how the parts connect: the browser downloads the web app from `parkea-web-sena` and calls the API on `parkea-api-sena` over HTTPS (port 443); the API reaches the MySQL server `parkea-db-sena` over TCP 3306 with TLS, and the email provider over SMTP (Mailtrap in version 5; Resend on the published site since Sprint 2). Both apps share the free App Service plan `parkea-plan`. See [Deployment](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Deployment).

![Deployment diagram](https://raw.githubusercontent.com/wiki/ADSO-PROJECT-3231252/PARKEA_3231252_003/images/diagrams/03-deployment.png)

## 4. Classes

The nine Sequelize models with their attributes, their main methods (the controller functions that work on each one) and the UML relationships between them.

![Class diagram](https://raw.githubusercontent.com/wiki/ADSO-PROJECT-3231252/PARKEA_3231252_003/images/diagrams/04-classes.png)

## 5. Entity-relationship model

The nine tables exactly as the migrations create them, with primary and foreign keys, unique keys, and crow's foot cardinalities. The [Data dictionary](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Data-dictionary) describes every column.

![Entity-relationship model](https://raw.githubusercontent.com/wiki/ADSO-PROJECT-3231252/PARKEA_3231252_003/images/diagrams/05-entity-relationship-model.png)

## 6. Context (C4 level 1)

PARKEA as one box: the people who use it (citizens and administrators) and the external systems it talks to (OpenStreetMap for the map tiles, the email provider for the password recovery email (Mailtrap in version 5; Resend on the published site since Sprint 2), and Google Maps for the "Ver en el mapa" link). The simulated payment runs inside PARKEA: there is no external payment gateway.

![Context diagram](https://raw.githubusercontent.com/wiki/ADSO-PROJECT-3231252/PARKEA_3231252_003/images/diagrams/06-context-c4-level-1.png)

## 7. Sequence: user registration

HU-01. The visitor fills in the form; the web app checks the fields; the API validates them again, checks that the email and the document are not registered, hashes the password with bcrypt and creates the account with the `user` role.

![Sequence diagram: user registration](https://raw.githubusercontent.com/wiki/ADSO-PROJECT-3231252/PARKEA_3231252_003/images/diagrams/07-sequence-user-registration.png)

## 8. Sequence: JWT authentication

HU-05 and HU-06. Signing in returns a JWT valid for 1 hour, which the web app keeps and sends with every request. On each protected request the API checks the token and reads the account again, so a deactivated account or a removed role takes effect at once.

![Sequence diagram: JWT authentication](https://raw.githubusercontent.com/wiki/ADSO-PROJECT-3231252/PARKEA_3231252_003/images/diagrams/08-sequence-jwt-authentication.png)

## 9. Sequence: reservation and payment

HU-14 and HU-17, with the confirmation screen of HU-15. The user reserves a spot (one transaction assigns the spot and creates the `Pending` reservation with a 15-minute payment deadline), sees the confirmation, and pays with the simulated payment, which turns the reservation `Active`. It also shows the declined card and the payment after the deadline.

![Sequence diagram: reservation and payment](https://raw.githubusercontent.com/wiki/ADSO-PROJECT-3231252/PARKEA_3231252_003/images/diagrams/09-sequence-reservation-and-payment.png)

## 10. Use cases

The nine use cases of the test plan, with their actors: visitor, user, administrator and the system's scheduled jobs. They are described on the [Use cases](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Use-cases) page.

![Use case diagram](https://raw.githubusercontent.com/wiki/ADSO-PROJECT-3231252/PARKEA_3231252_003/images/diagrams/10-use-cases.png)

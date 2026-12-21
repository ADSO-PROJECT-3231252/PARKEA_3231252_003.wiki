# Diagrams

Version 7 includes the nine diagrams required by the SRS (sections 3.1 to 3.7), the use case diagram and a new sequence diagram for approving a parking request. The diagrams reflect the code of `main` on December 20, 2026: release `v0.5` (Sprint 5), commit `dbfaf0b`.

The source is one draw.io file with one tab per diagram: [download PARKEA_diagrams.drawio](https://raw.githubusercontent.com/wiki/ADSO-PROJECT-3231252/PARKEA_3231252_003/files/PARKEA_diagrams.drawio). Open it at [app.diagrams.net](https://app.diagrams.net) or in the draw.io extension of VS Code. The images are SVG files with a dark background, so they stay sharp at any zoom. To see one at full size, click it.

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
| 11 | [Sequence: approve a parking request](#11-sequence-approve-a-parking-request) | 3.7, a process of Sprint 5 |

## 1. Architecture

PARKEA is a client-server system in three logical tiers, and each tier only talks to the one next to it: the browser never reaches the database.

- **Presentation:** the React single-page application, with its pages, shared components, routes, session, API client and the small web server `public/server.cjs`, which serves the build with its security headers.
- **Business logic:** the Express API, where every request goes through the routes, the middlewares (Helmet, CORS, the body limits, the JWT, the role, the kind of session and the rate limits) and the controllers, with the services they share, the two scheduled jobs and the emails.
- **Persistence:** the 53 migrations, the transactions with row locks, the rules inside the database (CHECK constraints, unique indexes and generated columns), the 22 Sequelize models and MySQL.

![Architecture diagram](https://raw.githubusercontent.com/wiki/ADSO-PROJECT-3231252/PARKEA_3231252_003/images/diagrams/01-architecture.svg)

## 2. Components

The web app has seven components: the user interface, the routing that opens each screen only to its kind of session (user, administrator or zone administrator), the session, the API client, the photos (resized in the browser before they are sent), the zone map and the web server. The API has the REST router with the rate limits, the authentication, twelve business components (users, vehicles, zones, reservations, payments, the admin dashboard, parking requests, the zone administrator panel, invitations, reviews, PQRS and personal data), the data access and the notifications. The API sends its emails through Resend on the published site and Mailtrap locally.

![Component diagram](https://raw.githubusercontent.com/wiki/ADSO-PROJECT-3231252/PARKEA_3231252_003/images/diagrams/02-components.svg)

## 3. Deployment

Where each part runs in Microsoft Azure and how the parts connect: the browser downloads the web app from `parkea-web-sena` and calls the API on `parkea-api-sena` over HTTPS (port 443); the API reaches the MySQL server `parkea-db-sena` over TCP 3306 with TLS, and Resend over SMTP with TLS. Both apps share the free App Service plan `parkea-plan`, so an app sleeps after about 20 minutes without visits. A computer of the team runs the migrations, the seeders and the scripts against the hosted database, once its IP address is added to the firewall of the database. See [Deployment](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Deployment).

![Deployment diagram](https://raw.githubusercontent.com/wiki/ADSO-PROJECT-3231252/PARKEA_3231252_003/images/diagrams/03-deployment.svg)

## 4. Classes

The diagram shows the 22 Sequelize models with their attributes and their associations. Each class also lists the controller, service and job functions that implement its behavior, with the names they have in the code. A filled diamond marks a part that is deleted with its whole (`ON DELETE CASCADE`), such as the vehicle types, hours, spots and photo of a zone, or the types, hours and photo of a parking request.

![Class diagram](https://raw.githubusercontent.com/wiki/ADSO-PROJECT-3231252/PARKEA_3231252_003/images/diagrams/04-classes.svg)

## 5. Entity-relationship model

The diagram shows the 22 tables exactly as the 53 migrations create them: every column with its type, `NOT NULL` and default value, the 40 foreign keys in crow's foot notation and the columns of the 17 unique indexes. A note lists the rules the database keeps by itself: the 34 CHECK constraints, the generated columns that make a unique index count only some rows (one plate among the vehicles not deleted, one initial payment per reservation, one Pending request per account, one open invitation per zone and account) and what each foreign key does when a row is deleted.

The [Data dictionary](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Data-dictionary) describes every column.

![Entity-relationship model](https://raw.githubusercontent.com/wiki/ADSO-PROJECT-3231252/PARKEA_3231252_003/images/diagrams/05-entity-relationship-model.svg)

## 6. Context (C4 level 1)

Four kinds of people use PARKEA: visitors, users, zone administrators and the administrator (super admin). The web app loads the map tiles from OpenStreetMap and the fonts from Google Fonts, and opens Google Maps in a new tab with “Ver en el mapa” and, for the administrator, with the location of a parking request. On the published site, the API sends its emails through Resend from `no-reply@parkeaweb.me`; Mailtrap captures them locally. PARKEA simulates the payments itself.

![Context diagram](https://raw.githubusercontent.com/wiki/ADSO-PROJECT-3231252/PARKEA_3231252_003/images/diagrams/06-context-c4-level-1.svg)

## 7. Sequence: user registration

HU-01 and HU-30, with the terms 2.0. The web app validates the form and sends the version of the terms it showed. The API applies its limits (`429 TOO_MANY_REQUESTS`), validates the data again (`400`) and refuses an old version of the terms (`409 TERMS_VERSION_OUTDATED`). An email or a document of a verified account gives `409`. In one transaction it locks the accounts it found, creates the account not verified (or takes the place of one that was never verified and whose links expired), saves the acceptance of the terms and a verification link that lasts 24 hours. The email goes out in the background, and the web app asks the person to check their inbox.

![Sequence diagram: user registration](https://raw.githubusercontent.com/wiki/ADSO-PROJECT-3231252/PARKEA_3231252_003/images/diagrams/07-sequence-user-registration.svg)

## 8. Sequence: JWT authentication

HU-05, HU-06 and HU-07. The two logins compare the password even when the email does not exist, so the answer never tells whether it is registered. The account must be active and verified, and each login opens only its own kind of session: a user session on `/login` and an administrator session on `/admin/login`. A zone administrator opens both. The JWT carries the id, the role, the kind of session and the password version.

On every protected request, the API checks the token, reads the account again (active, password version, current terms and current role), and then the role and the kind of session that the route needs. The web app ends the session on `NO_TOKEN`, `INVALID_TOKEN`, `ACCOUNT_DEACTIVATED` and `FORBIDDEN_ROLE`, opens the other login on `WRONG_SESSION` and shows the terms on `TERMS_NOT_ACCEPTED`.

![Sequence diagram: JWT authentication](https://raw.githubusercontent.com/wiki/ADSO-PROJECT-3231252/PARKEA_3231252_003/images/diagrams/08-sequence-jwt-authentication.svg)

## 9. Sequence: reservation and payment

HU-14, HU-17, HU-26, HU-27 and HU-28. In one transaction the API locks the account, the vehicle and the zone, checks the zone, the type of the vehicle, the reservations waiting for payment (at most 2), the hours of the zone, a pending balance and the reservations of the vehicle, and assigns a spot that is free for that time. The reservation starts `Pending`, with 15 minutes to pay and the rate of its type. An approved simulated payment makes it `Active`; the card ending in `0002` is always declined.

A note shows what can happen while it is active: extend it, finish a stay with no exit time and pay its balance, or cancel it. Every 60 seconds, the scheduled jobs expire the reservations not paid in time and finish the ones whose time ended.

![Sequence diagram: reservation and payment](https://raw.githubusercontent.com/wiki/ADSO-PROJECT-3231252/PARKEA_3231252_003/images/diagrams/09-sequence-reservation-and-payment.svg)

## 10. Use cases

The 14 use cases, with their actors: visitor, user, zone administrator (who is also a user), administrator and the scheduled jobs. CU-01 to CU-09 come from the test plan, and CU-10 to CU-14 cover the user stories of Sprint 5 (HU-32 to HU-38). They are described on the [Use cases](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Use-cases) page.

![Use case diagram](https://raw.githubusercontent.com/wiki/ADSO-PROJECT-3231252/PARKEA_3231252_003/images/diagrams/10-use-cases.svg)

## 11. Sequence: approve a parking request

HU-32 and HU-33. In one transaction the API locks the administrator, the account of the request and the request, and checks that the request is still `Pending` and that its account is active and is not an administrator. Then it creates the zone with its hours, vehicle types and spots, makes the account an administrator of that zone, moves the photo of the request to the zone, changes the role `user` to `zone_admin`, marks the request `Approved` and saves the change in the change log. A zone name that already exists gives `409 ZONE_NAME_TAKEN` and nothing is created. After the commit, the account gets an email with the link to `/admin/login`.

![Sequence diagram: approve a parking request](https://raw.githubusercontent.com/wiki/ADSO-PROJECT-3231252/PARKEA_3231252_003/images/diagrams/11-sequence-approve-a-parking-request.svg)

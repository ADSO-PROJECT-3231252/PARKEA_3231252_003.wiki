# Diagrams

Version 6 includes the nine diagrams required by the SRS (sections 3.1 to 3.7) and the use case diagram. The diagrams reflect the code as of November 23, 2026 (`backend` at `6818b4e`, `frontend` at `307cba2`), including the changes from Sprints 2 and 3 merged by those commits.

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

## 1. Architecture

PARKEA is a client-server system in three logical tiers, and each tier only talks to the one next to it: the browser never reaches the database.

- **Presentation:** the React single-page application, with its pages, shared components, routes, session and API client.
- **Business logic:** the Express API, where every request goes through routes, the authentication and validation middlewares, and the controllers, plus the two background jobs.
- **Persistence:** the Sequelize models and the MySQL database.

![Architecture diagram](https://raw.githubusercontent.com/wiki/ADSO-PROJECT-3231252/PARKEA_3231252_003/images/diagrams/01-architecture.png)

## 2. Components

The React web app manages the user session with `frontend/src/utils/session.js` and calls the API over HTTPS. In the API, `rateLimit.js` limits registration and sign-in attempts and returns `429 TOO_MANY_REQUESTS` when the limit is exceeded. The `availability.js` service calculates which parking spots are free for the requested time range. The reservation and payment modules handle open-ended stays, extensions and balance payments. The API sends email through Resend on the published site.

![Component diagram](https://raw.githubusercontent.com/wiki/ADSO-PROJECT-3231252/PARKEA_3231252_003/images/diagrams/02-components.png)

## 3. Deployment

Where each part runs in Microsoft Azure and how the parts connect: the browser downloads the web app from `parkea-web-sena` and calls the API on `parkea-api-sena` over HTTPS (port 443); the API reaches the MySQL server `parkea-db-sena` over TCP 3306 with TLS, and the email provider over SMTP. On the published site, the API sends email through Resend from `no-reply@parkeaweb.me`. Developers use Mailtrap for local testing. Both apps share the free App Service plan `parkea-plan`. See [Deployment](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Deployment).

![Deployment diagram](https://raw.githubusercontent.com/wiki/ADSO-PROJECT-3231252/PARKEA_3231252_003/images/diagrams/03-deployment.png)

## 4. Classes

The diagram shows eleven Sequelize models and their relationships, including `ZoneSchedule` for zone opening hours and `EmailVerificationToken` for email verification. `Reserva.openEnded` identifies open-ended stays, and `Pago.type` distinguishes initial, extension and balance payments. The reservation controller uses `terminar` to finish a stay and `ampliar` to extend it. The payment controller uses `pagarSaldo` to collect an outstanding balance. The `availability.js` service calculates spot availability for the requested time range.

![Class diagram](https://raw.githubusercontent.com/wiki/ADSO-PROJECT-3231252/PARKEA_3231252_003/images/diagrams/04-classes.png)

## 5. Entity-relationship model

The diagram shows eleven tables with their primary keys, foreign keys, unique constraints and relationships. A reservation can have multiple payments. The `payments.type` column distinguishes initial, extension and balance payments, and a unique constraint on the generated `initial_reservation_id` column allows at most one initial payment per reservation. The `reservations.open_ended` flag identifies open-ended stays.

The `zones.open_24h` flag identifies zones that are always open. For zones with opening hours, `zone_schedules` records the opening and closing times for each day of the week. A parking spot's `status` is either `Available` or `Disabled`. Availability for a requested time range is calculated from enabled spots and overlapping reservations.

The `users.email_verified_at` column records when a user verified their email, and `email_verification_tokens` stores verification tokens. The `users.password_version` column tracks password changes.

The [Data dictionary](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Data-dictionary) describes every column.

![Entity-relationship model](https://raw.githubusercontent.com/wiki/ADSO-PROJECT-3231252/PARKEA_3231252_003/images/diagrams/05-entity-relationship-model.png)

## 6. Context (C4 level 1)

Citizens and administrators use PARKEA. The web app loads map tiles from OpenStreetMap and opens Google Maps when a user selects “Ver en el mapa”. On the published site, the API sends verification and password recovery emails through Resend from `no-reply@parkeaweb.me`. Developers use Mailtrap for local email testing. PARKEA simulates payments internally.

![Context diagram](https://raw.githubusercontent.com/wiki/ADSO-PROJECT-3231252/PARKEA_3231252_003/images/diagrams/06-context-c4-level-1.png)

## 7. Sequence: user registration

HU-01 and HU-30. The visitor fills in the registration form, and the web app validates the fields before sending the request. If the registration rate limit is exceeded, the API returns `429 TOO_MANY_REQUESTS`. Otherwise, the API validates the data and checks that the email and document number are unique. For a valid registration, it hashes the password with bcrypt, creates an account with the `user` role and `email_verified_at` set to `NULL`, stores a verification token and sends a verification link by email. The web app then asks the visitor to check their inbox.

![Sequence diagram: user registration](https://raw.githubusercontent.com/wiki/ADSO-PROJECT-3231252/PARKEA_3231252_003/images/diagrams/07-sequence-user-registration.png)

## 8. Sequence: JWT authentication

HU-05 and HU-06. If too many sign-in attempts are made, the API returns `429 TOO_MANY_REQUESTS`. If the credentials are valid but the email is unverified, it returns `403 EMAIL_NOT_VERIFIED` and the web app asks the user to verify their email. On successful sign-in, the API issues a JWT that includes the user's password version and expires after one hour by default.

The web app stores the token and sends it with protected requests. The API validates the token and checks the current account status and password version. When a route requires a specific role, the API also checks the user's current role. If it returns `403 FORBIDDEN_ROLE`, the web app clears the stored token and user data and redirects the user to `/login?roleChanged=1`.

![Sequence diagram: JWT authentication](https://raw.githubusercontent.com/wiki/ADSO-PROJECT-3231252/PARKEA_3231252_003/images/diagrams/08-sequence-jwt-authentication.png)

## 9. Sequence: reservation and payment

HU-14, HU-15 and HU-17. The API assigns a spot that is free for the requested time range and creates a `Pending` reservation with a 15-minute payment deadline. The web app shows the reservation details. An approved initial payment makes the reservation `Active`. The diagram also shows what happens when a card is declined or the payment deadline expires.

For an open-ended stay (HU-27), the user pays for the first hour up front. When the user finishes the stay, the API records the end time and calculates the total charge. If a balance is due, the API creates a pending balance payment. The user then chooses a payment method and pays the balance.

For an active timed stay (HU-28), the user can choose a later end time or switch to an open-ended stay. The API checks that the same spot is available for the additional time. For a timed extension, it updates the end time and records an extension payment. For a switch to an open-ended stay, it marks the reservation as open-ended.

![Sequence diagram: reservation and payment](https://raw.githubusercontent.com/wiki/ADSO-PROJECT-3231252/PARKEA_3231252_003/images/diagrams/09-sequence-reservation-and-payment.png)

## 10. Use cases

The nine use cases of the test plan, with their actors: visitor, user, administrator and the system's scheduled jobs. They are described on the [Use cases](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Use-cases) page.

![Use case diagram](https://raw.githubusercontent.com/wiki/ADSO-PROJECT-3231252/PARKEA_3231252_003/images/diagrams/10-use-cases.png)

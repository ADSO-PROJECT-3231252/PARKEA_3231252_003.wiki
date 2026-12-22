# Requirements

The requirements of PARKEA come from the SRS of the course, *SRS Completo - Sistema Integral de Gestión de Movilidad Urbana Inteligente (SIGMUI)*, version 1.0, and are detailed in the [user stories](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/User-stories). This page lists them and shows where each one is met.

## Scope

PARKEA is a web application for regulated urban parking: people find parking zones, reserve a spot for a time range, register their vehicles and pay with a simulated payment; administrators manage the zones and the user accounts and follow a dashboard. Since Sprint 5 the owners of a parking lot ask to publish it and manage only their own zones as zone administrators (HU-32 to HU-35, HU-38), and the users rate the zones (HU-36) and send PQRS (HU-37).

PARKEA works with a **mandatory reservation model**: a vehicle needs a reservation to use a spot. Parking without a prior reservation is not supported. This is a documented limitation, not an omission.

## Functional requirements

| ID | Requirement (SRS) | User stories | Endpoints |
|---|---|---|---|
| RF-01 | User registration | HU-01 | `POST /auth/register` |
| RF-02 | JWT authentication | HU-05, HU-06, HU-07, HU-24 | `POST /auth/login`, `POST /auth/login-admin`, `POST /auth/forgot-password`, `POST /auth/reset-password` |
| RF-03 | Zone management | HU-09, HU-19, HU-20, HU-21, HU-25, HU-29, HU-31, HU-32, HU-33, HU-34, HU-35, HU-38 | `/zones`, `/zone-requests`, `/my-parking`, `/zone-invitations` |
| RF-04 | Spot reservation | HU-14, HU-15, HU-16, HU-18, HU-26, HU-27, HU-28 | `/reservations` |
| RF-05 | Simulated payment | HU-17, HU-27, HU-28 | `POST /payments/:reservationId`, `POST /payments/:reservationId/balance`, `PATCH /reservations/:id/extend` |
| RF-06 | Administrative panel | HU-04, HU-22, HU-23, HU-32, HU-33, HU-37, HU-38 | `/admin/dashboard`, `/admin/users`, `/admin/zone-requests`, `/admin/zone-invitations`, `/admin/pqrs` |

The minimum backlog of the SRS also asks for vehicle management, covered by HU-10 to HU-13 (`/vehicles`). The remaining stories support the ones above: the home pages (HU-02 and HU-03) and the user profile (HU-08, `/users/me`). The reviews of the zones (HU-36, `/zones/:id/reviews`) and the PQRS (HU-37, `/pqrs`) are not in the SRS: the team added them in Sprint 5.

The details of each endpoint are in the [API reference](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/API-reference).

## Non-functional requirements

The SRS asks for measurable non-functional requirements. This is how PARKEA meets each one.

### Security

| Requirement (SRS) | How it is met |
|---|---|
| Passwords hashed with bcrypt | bcrypt with 10 salt rounds. The hash never leaves the API |
| JWT tokens that expire in 1 hour | `JWT_EXPIRES_IN=1h`. When a token expires, the web app ends the session and asks to sign in again |
| Access control by role | Three roles: administrator (super admin), zone administrator and user (HU-32). Each route checks the role (`verificarRol`) and, since #481, the kind of session, user or administrator, that the login opened (`verificarTipoSesion`); a zone administrator only reaches the zones it administers, and a zone of someone else answers 404. The web app hides and protects the same routes (`ProtectedRoute`). The role and the account status are read from the database on every request, so a change applies at once |

Other security measures:

- Sign-in returns the same invalid-credentials error for an unknown email and an incorrect password. Password recovery gives the same response whether the email is registered or not. Sign-up returns `409` when the email or document is already registered.
- Sign-in, sign-up and password recovery have attempt limits (#191, #383), and since Sprint 5 so do, per account and per hour, the parking requests, the photos of the zones, the reviews, the PQRS (30 each) and the invitations (20). On the same network, an email can have 10 failed sign-ins or 5 password recovery requests per 15 minutes. Sign-up has two separate limits per network: 30 created accounts per hour and 20 duplicate-registration conflicts per 15 minutes. After 20 conflicts, the next sign-up request returns `429 TOO_MANY_REQUESTS`. Form validation errors, sign-ups with an old version of the terms (#376) and successful sign-ups do not count toward the conflict limit. See the [API reference](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/API-reference#attempt-limits).
- An administrator who loses the role, or an account that is deactivated, is signed out by the web app on its next request (#178).
- Recovery links are single-use and valid for 1 hour, and only a hash of their token is stored.
- The API validates every request body, and rejects lists or objects sent where text is expected.
- Helmet adds security headers, and CORS only accepts the address of the web app.
- Errors never send internal details to the browser. The server log gets the method and the path of each 5xx, never the query string or the body (#378).
- The API does not start without `DATABASE_URL`, or without a `JWT_SECRET` of at least 32 characters that is not the public example value of `.env.example`, and it only accepts session tokens signed with HS256 (#378).
- The reservation of another account answers 404, the same as one that does not exist, also when paying it, so an answer never confirms that an id exists (#378).
- Card payments only send and store the last 4 digits.
- Personal data (Ley 1581 de 2012, #376): the sign-up asks for the acceptance of the terms and the personal data policy, published on `/terminos`, and with `TI` also for the declaration that the legal representative authorized it. An account that has not accepted the current version can only read its profile and accept them, also when it calls the API directly. Requests about the data go to `contacto@parkeaweb.me` or, since #488 and with the current terms accepted, to a PQRS (see [Personal data requests](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Deployment#personal-data-requests)).
- The primary administrator seeder reads `PRIMARY_ADMIN_EMAIL` and `PRIMARY_ADMIN_PASSWORD` from the environment. For local development, setting `SEED_DEMO_ADMIN=true` explicitly enables the demo credentials included in the seeder.

### Performance

| Requirement (SRS) | Status |
|---|---|
| Response time under 3 seconds with 50 concurrent users | Passed CP-060 on 2026-12-02. All 50 users completed the local run. All 1,500 measured requests succeeded in under 3 seconds. Sign-in had the highest p95 (589 ms) and maximum (728 ms). See the [per-route results and test environment](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Testing#cp-060-local-load-test). |

### Availability

| Requirement (SRS) | How it is met |
|---|---|
| 95% in the local environment | Not measured as a percentage yet. To stay available, the API keeps running if the database stops answering: requests get a 500 error, `GET /api/health` answers 503 (#378), and the background jobs log the error and try again in the next run. The hosted version runs on Azure (see [Deployment](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Deployment)) |
| Structured HTTP errors | Every error answers with the right HTTP status and a JSON body with a `code`. See the [error list](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/API-reference#error-code-list) |

### Usability

| Requirement (SRS) | How it is met |
|---|---|
| Responsive interface | Every screen is checked from 320px to 1920px wide |
| Visual status indicators | Reservations, zones and accounts show their status with a colored badge that always includes text. See [Design system](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Design-system#status-badges) |

The user stories add accessibility: every screen must meet WCAG 2.1 level AA.

## Data model

The SRS asks for an entity-relationship model with at least the entities Usuario, Zona, Reserva, Pago and Rol. The database has them as `users`, `zones`, `reservations`, `payments` and `roles`, plus `vehicles`, `zone_schedules`, `zone_vehicle_types`, `parking_spots`, `password_reset_tokens`, `email_verification_tokens`, `admin_action_logs`, `terms_acceptances`, and the tables of Sprint 5: `zone_admins`, `zone_requests`, `zone_request_vehicle_types`, `zone_request_schedules`, `zone_photos`, `zone_request_photos`, `zone_reviews`, `pqrs` and `zone_admin_invitations`. That is 22 tables, built by the 53 migrations. See the [Data dictionary](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Data-dictionary) and the [entity-relationship model](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Diagrams#5-entity-relationship-model).

## Diagrams

The SRS asks for the architecture, component, deployment, class, entity-relationship, context and sequence diagrams, each one explained and consistent with the code. They are on the [Diagrams](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Diagrams) page.

## Assumptions and limitations

From the SRS:

- The system works in an academic environment.
- There is no real bank gateway: payments are simulated.
- There is no real-time geolocation.
- There is no native mobile app: PARKEA is a web application that adapts to phones.

From the project:

- Reservations are mandatory, as explained in the scope.
- On a computer, the emails of PARKEA (email verification, password recovery, the answer to a parking request, the invitation to administer a zone and the answer to a PQRS) go to the Mailtrap sandbox, which captures them instead of delivering them. Since Sprint 2 (card #241) the published site delivers them to real inboxes through Resend, from `no-reply@parkeaweb.me`. The free plan of Resend sends at most 100 emails a day and 3,000 a month.

## Differences with the SRS

| Topic | SRS | PARKEA implementation and reason |
|---|---|---|
| Payment gateway | A payment gateway simulator, as an external service (sections 3.3 and 3.6) | The simulated payment runs inside the API, so there is no external service to deploy or call. The card ending in `0002` is always declined, to test a rejected payment. |
| Maps | Google Maps | The zone map uses OpenStreetMap. Users can locate parking zones without the project needing a Google Maps API key. |
| Hosting | Nginx and Docker | The API runs on Azure App Service. Azure manages the web server and runs the Node.js application, so the team can deploy it without maintaining an Nginx server or a Docker image. |
| Payments per reservation | One payment per reservation | A reservation can have several payments. The initial payment, an extension and the outstanding balance of an open stay are separate transactions. |
| License plates | Each plate is unique | A plate must be unique among active vehicles. Deleting a vehicle releases its plate for registration while preserving the vehicle record linked to past reservations. A bicycle has no plate; the serial number of its frame, which is optional, is also unique among active vehicles, and deleting the bicycle releases it the same way (#428). |
| Payment statuses | The payment statuses listed in the SRS | The API stores payment statuses in English and includes `Refunded` so it can distinguish a refunded payment from one that remains paid. |
| Reservation and payment | A single booking and payment flow | Creating a reservation holds the spot for 15 minutes. A separate payment step lets the user complete payment during that hold and lets the spot become available if the hold expires. |
| Notifications | Notifications about parking activity | Email notifications cover account actions (verifying an address and recovering a password) and, since Sprint 5, the answer to a parking request (HU-33), an invitation to administer a zone (HU-38) and the answer to a PQRS (HU-37). Users check reservation and payment updates in the application. |
| Payment receipt | Downloadable receipt | Payments are simulated. Users can consult the transaction details in the application, which is how the project provides a record of the payment. |
| Available spots | A stored count of available spots | Availability is calculated for the requested time range. A single stored count cannot represent a spot that is occupied now and available later. |
| Service layer | A separate service layer for business logic | Several business rules still live in controllers. Shared rules have been extracted into `availability.js` (#373) and `accountOpenItems.js` (#348). HU-31 adds `zoneVehicleTypes.js` for vehicle types by zone, and Sprint 5 adds `zoneAdmins.js`, `zoneCreation.js`, `zonePanel.js`, `zonePhotos.js`, `zoneReviews.js` and `accountDeletion.js`, so `backend/src/services` has 9 services. The team extracts shared logic as it changes the affected code (AUD-026). |
| Roles | Two actors: the citizen and the administrator, who manages the zones and sees the metrics (section 3.6) | A third role, the zone administrator (HU-32): the owner of a parking lot manages only its own zones, so the super admin does not have to manage every parking lot of the city. It becomes one only through a parking request approved by the super admin (HU-33) or an invitation (HU-38), never through "Cambiar rol". The super admin still manages every zone. |

## Known limitations

| Finding | Limitation |
|---|---|
| AUD-034 — Administrator change log | The log records changes to account roles and account status and, since HU-32 and HU-33 (#480, #485), six more actions: a parking request approved or rejected, a zone administrator added or removed, the photo of a zone removed and a review hidden. Since HU-38 (#494) it also records the four steps of an invitation: sent, accepted, rejected and approved. A line can point to a zone and to no account. Changes to the data of a zone (its name, hours, types or status) are outside its scope. "Cambios recientes" in user management shows the 10 most recent entries. |
| #376 — Terms and personal data | Since #488 every version of the terms that an account accepts stays in `terms_acceptances`, with its date. The authorization of the legal representative of a minor is a declaration made in the sign-up, not a proof of who the representative is; a confirmation by email from the representative comes in its own card. A minor with CE or a passport cannot sign up, because the checkbox of those documents declares being of age. Since #498 the data of an account is deleted on request with `backend/scripts/delete-account-data.js` (see [Personal data requests](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Deployment#personal-data-requests)) |
| AUD-033 — Token and account retention | Used or expired password-reset and email-verification tokens cannot be reused. There is no scheduled cleanup of those records or of accounts that were never verified. A later sign-up can reclaim an unverified account's email or document once it has no valid verification link left. An invitation to administer a zone that passes its 7 days without an answer is left out of every list, but its row stays `Pending` until someone answers it or the same zone invites the same account again, when it is saved `Expired` (HU-38). |

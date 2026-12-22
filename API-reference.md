# API reference

The PARKEA backend is a REST API that receives and returns JSON. This page lists every endpoint of `main` at `v0.5` (December 20, 2026, the end of Sprint 5): the 78 routes of `backend/src/routes`, plus `GET /health`, with its body, its answer and its errors, taken from the routes, validators and controllers in `backend/src`.

## Basics

| Item | Value |
|---|---|
| Local base URL | `http://localhost:3000/api` |
| Hosted base URL | `https://parkea-api-sena-c2bjcbhqg7f3epfz.chilecentral-01.azurewebsites.net/api` |
| Format | JSON (`Content-Type: application/json`). The body can be up to 100 kB, or 700 kB in the two routes that take a photo (HU-35) |
| Authentication | Header `Authorization: Bearer <token>`, with the token returned by `POST /auth/login` or `POST /auth/login-admin`. Only tokens signed with HS256 are accepted (#378) |
| Token lifetime | 1 hour (`JWT_EXPIRES_IN`). It stops working before that when the password of the account changes, from the profile or with a recovery link: it answers `401 INVALID_TOKEN` (#199, #378) |
| Ids | UUIDs, for example `a0000000-0000-0000-0000-000000000001` |
| Dates | ISO 8601 text, for example `2026-10-27T14:00:00.000Z` |
| Money | Colombian pesos, as numbers (`2000`). The coordinates, which are `DECIMAL` columns, come back as text (`"4.8375000"`) |

Access levels used below:

| Access | Who can call it |
|---|---|
| Public | Anyone, without a token |
| User | A signed-in account with a valid token. Since #481, the routes of vehicles, reservations and payments need the role `user` or `zone_admin` and a user session |
| Owner | A signed-in account, and only for its own data. Data of another account answers as if it did not exist (404), also when paying a reservation of another account (#378) |
| Admin | Only accounts with the administrator role (the super admin), with an administrator session (#481) |
| Zone admin | Accounts with the `zone_admin` role (HU-32), with an administrator session (#481), only for the zones they manage (the table `zone_admins`). A zone of someone else answers 404 `ZONE_NOT_FOUND`, like a zone that does not exist. Every `/admin/*` route and `POST /zones` answer them 403 `FORBIDDEN_ROLE` |

On every protected request the API reads the account again from the database, so a role change or a deactivation applies at once, even with a token issued before.

### Kinds of session (#481)

Each token says which login opened it, in `session`:

| Login | Session | Roles |
|---|---|---|
| `POST /auth/login` | `user` | `user` and `zone_admin` |
| `POST /auth/login-admin` | `admin` | `admin` and `zone_admin` |

A zone administrator has both with the same account: a user session to reserve, pay and keep their vehicles, and an administrator session for their zones. The profile (`/users/me`) works with both.

A route checks the role first and then the session. A role that cannot use it answers 403 `FORBIDDEN_ROLE`. An allowed role with the session of the other login answers 403 `WRONG_SESSION`: the session is still valid, so the web app opens the other login instead of signing out.

A token from before #481 has no `session`: it counts as an administrator session for an account with the role `admin` now, and as a user session for the others, so the deploy signs nobody out.

Since #376 the account must also have accepted the current version of the terms and the personal data policy (Ley 1581 de 2012). Until it does, every protected endpoint answers 403 `TERMS_NOT_ACCEPTED`, except [`GET /users/me`](#get-usersme) and [`POST /users/me/terms`](#post-usersmeterms). The current version is `TERMS_VERSION` in `backend/src/constants/terms.js` (`2.0`, #488), and the web app shows the same one on `/terminos`. Every version that an account accepts stays in `terms_acceptances` (#488), with its date and, with `TI`, the date of the declaration of the legal representative; `users` and `GET /users/me` keep the last one.

## Errors

Every error answer has a short `code` in English uppercase. The frontend shows each code in Spanish with `translateError(code)` from `frontend/src/utils/errorMessages.js`, and never shows the English `message`. All the codes are in `backend/src/constants/errorCodes.js`.

Business errors:

```json
{ "code": "PLATE_ALREADY_REGISTERED", "message": "This plate is already registered" }
```

Validation errors list each field (`path`) with its message (`msg`), and have no `message`:

```json
{
  "code": "VALIDATION_ERROR",
  "errors": [
    { "type": "field", "value": "", "msg": "Email is required", "path": "email", "location": "body" }
  ]
}
```

Errors that any endpoint can return:

| HTTP | Code | When |
|---|---|---|
| 400 | `INVALID_JSON` | The body is not valid JSON, or a gzip, deflate or br body is damaged |
| 404 | `ROUTE_NOT_FOUND` | The route does not exist |
| 413 | `PAYLOAD_TOO_LARGE` | The body is larger than 100 kB (700 kB in [PUT /zones/:id/photo](#put-zonesidphoto) and [POST /zone-requests](#post-zone-requests), HU-35), or a form has more than 1000 fields |
| 415 | `UNSUPPORTED_MEDIA_TYPE` | The body uses a `Content-Encoding` other than gzip, deflate or br, or an unknown charset |
| 429 | `TOO_MANY_REQUESTS` | Only the routes of [Attempt limits](#attempt-limits): too many attempts |
| 500 | `INTERNAL_ERROR` | Unexpected error, with the message "Internal server error" on every route. The details stay in the server log and never reach the browser: the log gets the method, the path and the stack, never the query string or the body (#378) |

Errors of every protected endpoint:

| HTTP | Code | When |
|---|---|---|
| 401 | `NO_TOKEN` | There is no `Authorization` header |
| 401 | `INVALID_TOKEN` | The token is not valid, has expired, is not signed with HS256, or was issued before a password change (#378) |
| 403 | `ACCOUNT_DEACTIVATED` | The account was deactivated |
| 403 | `TERMS_NOT_ACCEPTED` | The account has not accepted the current version of the terms (#376). Never on `GET /users/me` and `POST /users/me/terms`. A deactivated account or a token from before a password change gets its own answer first, and the role is checked after it |
| 403 | `FORBIDDEN_ROLE` | The account does not have the role of the endpoint: a user on the admin endpoints, or an administrator on the endpoints of vehicles, reservations and payments (#316) |

When the frontend receives `NO_TOKEN`, `INVALID_TOKEN`, `ACCOUNT_DEACTIVATED` or `FORBIDDEN_ROLE` during a session, it ends the session and opens the sign-in screen with the reason. For `FORBIDDEN_ROLE` (an administrator who lost the role, #178) the screen says "Tus permisos cambiaron. Inicia sesión de nuevo."

For `TERMS_NOT_ACCEPTED` it keeps the session: it shows the terms in place of the page, with "Aceptar" and "Cerrar sesión" (#376).

### Attempt limits

Sign-in, sign-up, password recovery, the verification email, the password change, the parking requests, the photos of the zones, the reviews, the PQRS and the invitations to administer a zone have attempt limits (#191, HU-30, #301, HU-33, HU-35, HU-36, HU-37, HU-38), so nobody can try passwords or send emails without end. The counts are kept per network (the IP address of the visitor) and, where it says so, per email on that network or per account, so on a shared Wi-Fi (for example the SENA network during the demo) each person has their own tries. The port that some Azure proxies add to the address is ignored.

| Route | Limit | What counts |
|---|---|---|
| `POST /auth/login` and `POST /auth/login-admin` | 10 every 15 minutes per email, and 100 every 15 minutes per network | Only failed sign-ins. A sign-in that works is not counted, and neither is a server error (for example, the database is down). The user and admin sign-ins share the counts |
| `POST /auth/forgot-password` | 5 every 15 minutes per email, and 20 every hour per network | Every request, because each one can send an email |
| `POST /auth/resend-verification` | 5 every 15 minutes per email, and 20 every hour per network, not shared with `POST /auth/forgot-password` | Every request, because each one can send an email (HU-30) |
| `POST /auth/register` | 30 every hour per network, and 20 every 15 minutes per network | The 30: only the accounts that are created. The 20: only the sign-ups rejected because the email or the document is already registered (409), counted once they are answered; not form errors, not an old version of the terms (#376), not created accounts, not server errors (#383) |
| `POST /auth/reset-password` | 10 every 15 minutes per network | Only failed tries: a link that is not valid, used or expired, or a new password that breaks a rule or is the same as the current one. Not the ones that work, not server errors (#301) |
| `PUT /users/me/password` | 5 every 15 minutes per account, from any network | Only failed changes: a wrong current password, or a new password that breaks a rule or is the same. Not the ones that work, not server errors (#301) |
| `POST /zone-requests` | 30 every hour per account, from any network | Every try, also the ones refused: a name that is taken or a word that is not allowed is found only by the API, so 30 leave room to fix the form and still stop a script (HU-33) |
| `PUT /zones/:id/photo` | 30 every hour per account, from any network | Every try, also the ones refused: each photo is up to 440 kB that the database writes, and the browser makes the files, so a refused try is not a mistake of the person (HU-35) |
| `POST /reservations/:reservationId/review` | 30 every hour per account, from any network | Every attempt to publish a review after authentication and session checks, including invalid ratings, offensive comments and duplicate reviews (HU-36, #490) |
| `POST /pqrs` | 30 every hour per account, from any network | Every attempt after authentication and session checks, including invalid fields and an unknown zone (HU-37, #492) |
| `POST /my-parking/zones/:id/invitations` and `POST /admin/zones/:id/invitations` | 20 every hour per account, from any network, shared by the two routes | Every request after the session checks, also the ones to an email without an account, which get the same answer: an invitation sends an email, so nobody can use it to send emails without end (HU-38) |

The limit per email is checked first: a request it rejects never reaches the limit per network, so a person who keeps trying after being blocked does not use up the tries of everyone else on the same network.

Over a limit the answer is `429`:

```json
{ "code": "TOO_MANY_REQUESTS", "message": "Too many attempts. Please try again later" }
```

Every answer of these routes has the `RateLimit` and `RateLimit-Policy` headers, which say how many tries are left and when the count starts again, for example `RateLimit: "10-in-15min"; r=0; t=900`. A `429` also has `Retry-After` with the seconds to wait.

## Endpoints

| Method | Route | Access | Story |
|---|---|---|---|
| GET | [`/health`](#get-health) | Public | |
| POST | [`/auth/register`](#post-authregister) | Public | HU-01, HU-30 |
| POST | [`/auth/login`](#post-authlogin) | Public | HU-05, HU-30 |
| POST | [`/auth/login-admin`](#post-authlogin-admin) | Public | HU-06, HU-30 |
| POST | [`/auth/forgot-password`](#post-authforgot-password) | Public | HU-07 |
| POST | [`/auth/reset-password`](#post-authreset-password) | Public | HU-07, HU-30 |
| POST | [`/auth/verify-email`](#post-authverify-email) | Public | HU-30 |
| POST | [`/auth/resend-verification`](#post-authresend-verification) | Public | HU-30 |
| GET | [`/users/me`](#get-usersme) | User | HU-08 |
| PUT | [`/users/me`](#put-usersme) | User | HU-08 |
| PUT | [`/users/me/password`](#put-usersmepassword) | User | HU-08 |
| POST | [`/users/me/terms`](#post-usersmeterms) | User | #376 |
| POST | [`/vehicles`](#post-vehicles) | User | HU-10 |
| GET | [`/vehicles/brands`](#get-vehiclesbrands) | User | HU-10, #429 |
| GET | [`/vehicles`](#get-vehicles) | User | HU-11 |
| GET | [`/vehicles/:id`](#get-vehiclesid) | Owner | HU-12 |
| PUT | [`/vehicles/:id`](#put-vehiclesid) | Owner | HU-12, HU-31 |
| PATCH | [`/vehicles/:id/default`](#patch-vehiclesiddefault) | Owner | HU-11 |
| DELETE | [`/vehicles/:id`](#delete-vehiclesid) | Owner | HU-13 |
| GET | [`/zones`](#get-zones) | Public | HU-09, HU-25, HU-29 |
| GET | [`/zones/all`](#get-zonesall) | Admin, zone admin | HU-19, HU-32 |
| GET | [`/zones/:id`](#get-zonesid) | Public | HU-14, HU-21 |
| GET | [`/zones/:id/availability`](#get-zonesidavailability) | Public | HU-14, HU-29, HU-31 |
| POST | [`/zones`](#post-zones) | Admin | HU-20, HU-29, HU-31 |
| PUT | [`/zones/:id`](#put-zonesid) | Admin, zone admin | HU-21, HU-29, HU-31, HU-32 |
| PATCH | [`/zones/:id/toggle`](#patch-zonesidtoggle) | Admin, zone admin | HU-19, HU-32 |
| GET | [`/zones/:id/photo`](#get-zonesidphoto) | Public | HU-35 |
| GET | [`/zones/:id/photo/thumbnail`](#get-zonesidphotothumbnail) | Public | HU-35 |
| PUT | [`/zones/:id/photo`](#put-zonesidphoto) | Zone admin | HU-35 |
| DELETE | [`/zones/:id/photo`](#delete-zonesidphoto) | Admin, zone admin | HU-35 |
| GET | [`/my-parking/zones/:id/summary`](#get-my-parkingzonesidsummary) | Zone admin | HU-34 |
| GET | [`/my-parking/zones/:id/reservations`](#get-my-parkingzonesidreservations) | Zone admin | HU-34 |
| POST | [`/reservations/:reservationId/review`](#post-reservationsreservationidreview) | Owner | HU-36 |
| GET | [`/zones/:id/reviews`](#get-zonesidreviews) | Public | HU-36 |
| POST | [`/my-parking/reviews/:reviewId/reply`](#post-my-parkingreviewsreviewidreply) | Zone admin | HU-36 |
| PATCH | [`/admin/reviews/:reviewId/hide`](#patch-adminreviewsreviewidhide) | Admin | HU-36 |
| POST | [`/reservations`](#post-reservations) | User | HU-14, HU-27, HU-29, HU-31 |
| GET | [`/reservations`](#get-reservations) | User | HU-18, HU-29 |
| GET | [`/reservations/:id`](#get-reservationsid) | Owner | HU-15, HU-29 |
| PATCH | [`/reservations/:id/cancel`](#patch-reservationsidcancel) | Owner | HU-16 |
| PATCH | [`/reservations/:id/finish`](#patch-reservationsidfinish) | Owner | HU-27, HU-29 |
| PATCH | [`/reservations/:id/extend`](#patch-reservationsidextend) | Owner | HU-28, HU-29 |
| POST | [`/payments/:reservationId`](#post-paymentsreservationid) | Owner | HU-17, HU-26, HU-27 |
| POST | [`/payments/:reservationId/balance`](#post-paymentsreservationidbalance) | Owner | HU-27 |
| GET | [`/admin/dashboard`](#get-admindashboard) | Admin | HU-22 |
| GET | [`/admin/dashboard/reservations-by-zone`](#get-admindashboardreservations-by-zone) | Admin | HU-22 |
| GET | [`/admin/dashboard/occupancy`](#get-admindashboardoccupancy) | Admin | HU-22 |
| GET | [`/admin/dashboard/payments-status`](#get-admindashboardpayments-status) | Admin | HU-22 |
| GET | [`/admin/dashboard/recent-payments`](#get-admindashboardrecent-payments) | Admin | HU-22 |
| GET | [`/admin/dashboard/alerts`](#get-admindashboardalerts) | Admin | HU-22 |
| GET | [`/admin/users`](#get-adminusers) | Admin | HU-23 |
| GET | [`/admin/users/logs`](#get-adminuserslogs) | Admin | HU-23 |
| PATCH | [`/admin/users/:id/role`](#patch-adminusersidrole) | Admin | HU-23 |
| PATCH | [`/admin/users/:id/status`](#patch-adminusersidstatus) | Admin | HU-23 |
| POST | [`/zone-requests`](#post-zone-requests) | User | HU-33 |
| GET | [`/zone-requests/mine`](#get-zone-requestsmine) | User | HU-33 |
| GET | [`/zone-requests/:id/photo`](#get-zone-requestsidphoto) | Owner | HU-35 |
| GET | [`/zone-requests/:id/photo/thumbnail`](#get-zone-requestsidphoto) | Owner | HU-35 |
| GET | [`/admin/zone-requests`](#get-adminzone-requests) | Admin | HU-33 |
| GET | [`/admin/zone-requests/:id/photo`](#get-adminzone-requestsidphoto) | Admin | HU-35 |
| GET | [`/admin/zone-requests/:id/photo/thumbnail`](#get-adminzone-requestsidphoto) | Admin | HU-35 |
| POST | [`/admin/zone-requests/:id/approve`](#post-adminzone-requestsidapprove) | Admin | HU-33 |
| POST | [`/admin/zone-requests/:id/reject`](#post-adminzone-requestsidreject) | Admin | HU-33 |
| POST | [`/my-parking/zones/:id/invitations`](#post-my-parkingzonesidinvitations) | Zone admin | HU-38 |
| POST | [`/admin/zones/:id/invitations`](#post-adminzonesidinvitations) | Admin | HU-38 |
| GET | [`/zone-invitations`](#get-zone-invitations) | User | HU-38 |
| POST | [`/zone-invitations/:id/accept`](#post-zone-invitationsidaccept) | Invited account | HU-38 |
| POST | [`/zone-invitations/:id/reject`](#post-zone-invitationsidreject) | Invited account | HU-38 |
| GET | [`/admin/zone-invitations`](#get-adminzone-invitations) | Admin | HU-38 |
| POST | [`/admin/zone-invitations/:id/approve`](#post-adminzone-invitationsidapprove) | Admin | HU-38 |
| POST | [`/admin/zone-invitations/:id/reject`](#post-adminzone-invitationsidreject) | Admin | HU-38 |
| GET | [`/my-parking/zones/:id/admins`](#get-my-parkingzonesidadmins) | Zone admin | HU-38 |
| GET | [`/admin/zones/:id/admins`](#get-adminzonesidadmins) | Admin | HU-38 |
| DELETE | [`/admin/zones/:zoneId/admins/:userId`](#delete-adminzoneszoneidadminsuserid) | Admin | HU-38 |
| POST | [`/pqrs`](#pqrs-hu-37-492) | User | HU-37 |
| GET | [`/pqrs/mine`](#pqrs-hu-37-492) | User | HU-37 |
| GET | [`/admin/pqrs`](#pqrs-hu-37-492) | Admin | HU-37 |
| PATCH | [`/admin/pqrs/:id/review`](#pqrs-hu-37-492) | Admin | HU-37 |
| PATCH | [`/admin/pqrs/:id/answer`](#pqrs-hu-37-492) | Admin | HU-37 |

## Health

### GET /health

Confirms that the API is running and that the database answers: it runs a minimal query (#378).

Answer `200`:

```json
{ "status": "ok", "service": "PARKEA API" }
```

Answer `503`, while the database does not answer. The server log gets `GET /api/health` and the error:

```json
{ "status": "error", "service": "PARKEA API" }
```

## Authentication

### POST /auth/register

Creates a user account with the `user` role. The account is created as not verified, and it cannot sign in until the user opens the link of the email that confirms it (HU-30).

| Field | Rule |
|---|---|
| `fullName` | Required text, at most 70 characters |
| `email` | Required, valid email, at most 100 characters |
| `password` | 8 to 20 characters, with an uppercase letter, a number and a special character |
| `confirmPassword` | Equal to `password` |
| `phone` | Required, exactly 10 digits (the frontend removes spaces, dashes, dots and parentheses before sending) |
| `documentType` | `CC`, `TI`, `CE` or `PASSPORT` |
| `documentNumber` | Required, letters and numbers only, at most 15 characters |
| `acceptTerms` | Required, only the value `true`: the checkbox "Leí y acepto los términos y la política de tratamiento de datos", which also declares that the person is of age, except with `TI` (#376) |
| `termsVersion` | Required text: the version of the terms the web app showed. It must be the current one (`2.0`) |
| `guardianConsent` | Only with `TI`, and then required, only the value `true`: the person declares that their mother, father or legal representative heard them and authorized the processing of their data (Ley 1581, article 7; Decreto 1377 de 2013, article 12). With another document it is ignored |

Answer `201`:

```json
{
  "message": "Registration complete. Check your email to verify your account.",
  "user": { "id": "…", "fullName": "Ana Prueba", "email": "ana.prueba@correo.test" }
}
```

In one transaction, the API creates the account without `emailVerifiedAt` and a verification link valid for 24 hours. Then it emails the link `<FRONTEND_URL>/verify-email?token=<token>`, with the subject "Confirma tu correo de PARKEA". Like the recovery link, only the SHA-256 hash of the token is stored. The email goes out in the background: the answer does not wait for the email provider, and a failure only goes to the server log. The user can ask for another link with [POST /auth/resend-verification](#post-authresend-verification).

The email and the document of an account that is not verified stay taken while one of its links is valid. After that, a new sign-up takes their place, so nobody can keep the email or the document of another person for good (HU-30):

- The account that has that email gets the data of the new sign-up and a new link. Its acceptances of the terms are deleted, because they were of another person (#488).
- An account that only has that document is deleted, with its links and its acceptances of the terms: it never signed in, so it has no vehicles or reservations. If it is in the change log of user management, it stays there and only loses its document.

The account saves the version of the terms and the moment of the sign-up as `termsAcceptedAt` (#376). With `TI` it also saves that same moment as `guardianConsentAt`. Since #488 the same acceptance is also the first row of its history in `terms_acceptances`, in the same transaction.

| HTTP | Code | When |
|---|---|---|
| 400 | `NAME_NOT_ALLOWED` | The submitted full name contains a blocked whole word, including disguised spellings (#281) |
| 400 | `VALIDATION_ERROR` | A field breaks its rule, also `acceptTerms` or, with `TI`, `guardianConsent` when they are not `true` (#376) |
| 409 | `TERMS_VERSION_OUTDATED` | Every field is right but `termsVersion` is not the current version: the person read an old version of the terms. Nothing is created, and it does not count for the limit of conflicts (#376) |
| 409 | `EMAIL_ALREADY_REGISTERED` | The email belongs to a verified account, or to one that is not verified and still has a valid link (HU-30). Two sign-ups with the same email at the same moment: one gets 201 and the other 409 |
| 409 | `DOCUMENT_ALREADY_REGISTERED` | The document number belongs to a verified account, or to one that is not verified and still has a valid link (HU-30). The same with two sign-ups at the same moment |
| 429 | `TOO_MANY_REQUESTS` | The network already created 30 accounts in the last hour, or had 20 sign-ups rejected because the email or the document is already registered in the last 15 minutes (#383) |
| 500 | `ROLE_NOT_CONFIGURED` | The `user` role does not exist: the seeders were not run |

### POST /auth/login

Signs in a user or a zone administrator, with a user session (#481). The super admin signs in only on [`POST /auth/login-admin`](#post-authlogin-admin).

| Field | Rule |
|---|---|
| `email` | Required, valid email |
| `password` | Required |

Answer `200`:

```json
{
  "message": "Login successful",
  "token": "eyJhbGciOi…",
  "user": { "id": "…", "fullName": "Ana Prueba", "email": "ana.prueba@correo.test", "role": "user", "session": "user", "termsAccepted": true }
}
```

The token carries the account id, the email, the role, the kind of session (`session`, #481) and the version of the password (#199), and expires in 1 hour. `user.session` is the same kind of session, so the web app does not read the token.

`termsAccepted` says whether the account accepted the current version of the terms (#376). If it is `false`, the web app shows the terms before anything else, and the API answers 403 `TERMS_NOT_ACCEPTED` to the rest until the account accepts them.

| HTTP | Code | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | A field is empty or the email has no valid format |
| 401 | `INVALID_CREDENTIALS` | The email does not exist or the password is wrong. The same answer for both, so nobody can find out which emails are registered |
| 403 | `ACCOUNT_DEACTIVATED` | The account is deactivated. It is only checked after a correct password |
| 403 | `EMAIL_NOT_VERIFIED` | The account has not confirmed its email yet (HU-30). It is also checked only after a correct password, so it never tells whether an email is registered. The sign-in screen then offers "Reenviar correo" |
| 403 | `USE_ADMIN_LOGIN` | The credentials are correct but the account is the super admin (#481, HU-32 AC-03). Checked at the end, after the deactivated account and the verified email |
| 429 | `TOO_MANY_REQUESTS` | 10 failed sign-ins with this email, or 100 from this network, in the last 15 minutes. Shared with `POST /auth/login-admin` |

### POST /auth/login-admin

Same body and answer as `POST /auth/login`, for the super admin and the zone administrators, with an administrator session: `user.session` is `"admin"` (#481).

| HTTP | Code | When |
|---|---|---|
| 400, 401, 403, 429 | | The same errors as `POST /auth/login`, `EMAIL_NOT_VERIFIED` included (HU-30), with the same attempt count. A wrong password answers only `INVALID_CREDENTIALS` in both logins, so nobody learns which accounts are administrators |
| 403 | `NOT_ADMIN_ACCOUNT` | The credentials are correct but the account has the role `user` |

### POST /auth/forgot-password

Sends the password recovery email.

| Field | Rule |
|---|---|
| `email` | Required, valid email |

Answer `200`, the same whether the email has an account or not:

```json
{ "message": "If an account exists for that email, we've sent a recovery link" }
```

The answer goes out before the link is created, so it takes the same time whether the account exists or not (#199). When the account exists, the API then creates a random token valid for 1 hour, stores only its SHA-256 hash, and emails the link `<FRONTEND_URL>/reset-password?token=<token>`. The email comes from `MAIL_FROM` with the name PARKEA: on the published site that is `no-reply@parkeaweb.me`, sent through Resend (#241); on a computer the emails go to the Mailtrap sandbox. The previous links of the account stop working, so only the newest one can be used (#199). If the email provider fails, the answer is still the same `200`, so the answer never reveals whether the account exists; the error stays in the server log.

| HTTP | Code | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | The email is empty or has no valid format |
| 429 | `TOO_MANY_REQUESTS` | 5 requests for this email in the last 15 minutes, or 20 from this network in the last hour |

### POST /auth/reset-password

Sets a new password with the token of the email.

| Field | Rule |
|---|---|
| `token` | Required |
| `newPassword` | 8 to 20 characters, with an uppercase letter, a number and a special character |
| `confirmNewPassword` | Equal to `newPassword` |

Answer `200`:

```json
{ "message": "Your password has been updated. Please sign in." }
```

The token is marked as used, so the link works only once. It also verifies an account that was not verified yet, because the link proves that the email belongs to the user, and the verification links of the account stop working (HU-30).

The sessions of the account end: every token issued before answers `401 INVALID_TOKEN`. Its other recovery links stop working too (#199).

| HTTP | Code | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | A field breaks its rule |
| 400 | `RESET_TOKEN_INVALID` | The token does not exist, was already used or expired |
| 400 | `PASSWORD_UNCHANGED` | The new password is the same as the current one. The link is not used, so the user can try again with another password (#199) |
| 404 | `USER_NOT_FOUND` | The account of the link no longer exists |
| 429 | `TOO_MANY_REQUESTS` | 10 failed tries from this network in the last 15 minutes (#301) |

### POST /auth/verify-email

Confirms the email of an account with the token of the verification link (HU-30). The link opens the screen `/verify-email` of the web app, which sends the token once.

| Field | Rule |
|---|---|
| `token` | Required text |

Answer `200`:

```json
{ "message": "Your email has been verified. Please sign in." }
```

The link works only once, for 24 hours. In one transaction that locks the account, the API marks the link as used and saves `emailVerifiedAt`; from then the account can sign in. The same link opened twice at the same moment verifies the account once, and the other request gets `VERIFICATION_TOKEN_INVALID`.

| HTTP | Code | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | `token` is missing or is not text |
| 400 | `VERIFICATION_TOKEN_INVALID` | The token does not exist, was already used, was replaced by a newer link, or expired |

### POST /auth/resend-verification

Sends a new verification link (HU-30). The previous links of the account stop working, so only the newest one can be used.

| Field | Rule |
|---|---|
| `email` | Required, valid email |

Answer `200`, the same whether the email has an account or not, and whether it is verified or not:

```json
{ "message": "If that account still needs to be verified, we've sent a new link" }
```

Only an account that exists and is not verified gets the email. It goes out in the background, like after the sign-up.

| HTTP | Code | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | The email is empty or has no valid format |
| 429 | `TOO_MANY_REQUESTS` | 5 requests for this email in the last 15 minutes, or 20 from this network in the last hour. These counts are not shared with `POST /auth/forgot-password` |

## Profile

### GET /users/me

Returns the profile of the signed-in account.

Answer `200`:

```json
{
  "user": {
    "id": "…",
    "fullName": "Ana Prueba",
    "email": "ana.prueba@correo.test",
    "phone": "3001234567",
    "documentType": "CC",
    "documentNumber": "1234567890",
    "role": "user",
    "session": "user",
    "createdAt": "2026-10-20T15:04:05.000Z",
    "termsAccepted": true,
    "termsVersion": "2.0",
    "termsAcceptedAt": "2026-12-06T15:00:00.000Z",
    "guardianConsentAt": null
  }
}
```

`role` is the role of the account now (`admin`, `zone_admin` or `user`), so the web app sees a new role without signing in again, and `session` is the kind of session of this token (#481).

Since #376 it also says what the account accepted: `termsAccepted` (whether `termsVersion` is the current version), the version, when it was accepted, and, for an account with `TI`, when the person declared the authorization of their legal representative (`null` otherwise). It works before accepting the terms, so the web app can read the document type to know which checkboxes to show.

### PUT /users/me

Changes the name and the phone. Send only the fields that change, at least one of the two; the email and the document cannot be changed.

| Field | Rule |
|---|---|
| `fullName` | Optional. If sent: not empty, at most 70 characters |
| `phone` | Optional. If sent: exactly 10 digits |

Answer `200`:

```json
{
  "message": "Profile updated successfully",
  "user": { "id": "…", "fullName": "Ana Prueba", "email": "ana.prueba@correo.test", "phone": "3001234567" }
}
```

| HTTP | Code | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | A field breaks its rule |
| 400 | `NAME_NOT_ALLOWED` | The submitted full name contains a blocked whole word, including disguised spellings (#281) |
| 400 | `MISSING_REQUIRED_FIELDS` | Neither `fullName` nor `phone` is sent, or there is no body (#300) |

### PUT /users/me/password

Changes the password.

| Field | Rule |
|---|---|
| `currentPassword` | Required |
| `newPassword` | 8 to 20 characters, with an uppercase letter, a number and a special character |
| `confirmNewPassword` | Equal to `newPassword` |

Answer `200`:

```json
{ "message": "Password updated successfully", "token": "eyJhbGciOi…" }
```

The sessions of the account end: every token issued before answers `401 INVALID_TOKEN`, the one of this request too. That is why the answer brings a new token, so this session goes on, with the same kind of session (#481). The recovery links of the account stop working too (#199).

| HTTP | Code | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | A field breaks its rule |
| 401 | `CURRENT_PASSWORD_INCORRECT` | The current password is wrong |
| 400 | `PASSWORD_UNCHANGED` | The new password is the same as the current one |
| 429 | `TOO_MANY_REQUESTS` | 5 failed changes of this account in the last 15 minutes, from any network (#301) |

### POST /users/me/terms

Accepts the current version of the terms and the personal data policy (#376). It works before accepting them, like `GET /users/me`, and can answer the errors of every protected endpoint except `TERMS_NOT_ACCEPTED`.

| Field | Rule |
|---|---|
| `termsVersion` | Required text: the version of the terms the web app showed. It must be the current one (`2.0`) |
| `guardianConsent` | Only for an account with `TI`, and then required, only the value `true`, like in the sign-up. For any other account it is ignored |

Answer `200`:

```json
{
  "termsAccepted": true,
  "termsVersion": "2.0",
  "termsAcceptedAt": "2026-12-06T15:00:00.000Z",
  "guardianConsentAt": null
}
```

The API locks the account and reads it again before it saves the version and the date, so accepting again, or twice at the same moment, keeps the date of the first time. With `TI` it saves the same date as `guardianConsentAt`. Since #488 each acceptance also writes a row in `terms_acceptances`, in the same transaction, and accepting again writes none; if the version accepted before is not there yet (saved by the API of `v0.4` while the migration ran), it is copied first.

| HTTP | Code | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | `termsVersion` is missing, empty or not text, or the account has `TI` and `guardianConsent` is not `true` |
| 409 | `TERMS_VERSION_OUTDATED` | `termsVersion` is not the current version. Nothing is saved |

## Vehicles

A vehicle object, as `GET /vehicles` returns it, looks like this:

```json
{
  "id": "…",
  "plate": "ABC123",
  "frameSerial": null,
  "vehicleType": "car",
  "brand": "Mazda",
  "model": "2",
  "color": "Gris",
  "visualDescription": null,
  "isDefault": true,
  "userId": "…",
  "created_at": "2026-10-20T15:04:05.000Z",
  "deleted_at": null
}
```

Every vehicle has `frameSerial`: the serial of the frame of a bicycle, or `null` (always `null` for the other types). A bicycle has `"plate": null` (#428).

### Bicycles and motocarros (#428)

The vehicle types, in the order of every screen, are `car` (Carro), `motorcycle` (Moto), `bicycle` (Bicicleta), `tricycle` (Motocarro) and `truck` (Vehículo pesado: trucks, buses, busetas and dump trucks).

- A bicycle has no plate. Sent with one, it answers 400 `VALIDATION_ERROR` on `plate`; an empty or `null` plate is no plate. It is saved and sent as `plate: null`. Every other type still needs its plate.
- Without a plate, the `visualDescription` is how the attendant recognises a bicycle: without one (missing, `null`, empty or only spaces) it answers 400 `VALIDATION_ERROR` on `visualDescription`, when registering and when editing.
- `frameSerial` is the optional serial number of the frame of a bicycle. It is saved without spaces and in capital letters, and keeps its hyphens (" wtu 123-x " is `WTU123-X`): letters, numbers and hyphens, with at least one letter or number, up to 30 characters. Otherwise it answers 400 `VALIDATION_ERROR` on `frameSerial`, and so does a serial sent for another type. Empty or `null` is no serial.
- A serial is unique among the vehicles that are not deleted, like the plate: a repeated one answers 409 `FRAME_SERIAL_ALREADY_REGISTERED`, also when two requests send it at the same moment. It can be used again once its bicycle is deleted.
- The database keeps these rules even for a row written by hand, with two checks: see [Data dictionary](Data-dictionary#vehicles).

### Brands (#429)

Each vehicle type has its list of brands, in `backend/src/constants/vehicleBrands.js`: the brands of the FENALCO-ANDI bulletins made with RUNT data (2026), the ones of the importers, and older brands still on the road. Each brand keeps the spelling of its maker (BMW, KTM, AKT, BYD, Mercedes-Benz) and may have aliases, the other names people use for it ("VW" for Volkswagen). The list of bicycles also has "Ensamblada (sin marca)", for a bicycle built from parts. [`GET /vehicles/brands`](#get-vehiclesbrands) gives the list of a type.

- [`POST /vehicles`](#post-vehicles) takes the `brand` only as one name of the list of its `vehicleType`, written as the list writes it. Spaces at the ends, repeated spaces and full-width letters do not count. Any other brand, an alias included, answers 400 `VALIDATION_ERROR` on `brand`, and its message has the closest names of the list when there are some (a brand found by its name comes before one found only by an alias). "Suzuqui" for a car: `Brand must be one of the list of this vehicle type (GET /api/vehicles/brands?type=car). Did you mean Suzuki?`. A brand of more than 50 characters answers `Brand must be at most 50 characters` instead, without looking for close names: every name of the lists has 50 or less.
- [`PUT /vehicles/:id`](#put-vehiclesid) never changes the `vehicleType` or the `brand`: the plate, or the serial and the description of a bicycle, say it is the same vehicle. If they are wrong, the vehicle is deleted and registered again.
- A vehicle saved before #429 keeps its brand. The migration `20261205100000-write-vehicle-brands-as-the-list` wrote a brand that is a name of the list of its type, written in another way, as the list writes it ("MERCEDES BENZ" of a car became "Mercedes-Benz"), deleted vehicles included. An alias or a misspelling stayed as it was, and that vehicle can still be edited (see [Data dictionary](Data-dictionary#vehicles)).

### POST /vehicles

Registers a vehicle for the signed-in account. The first vehicle of an account becomes its default vehicle. An account can have at most 5 active vehicles; a deleted one does not count (#299). The account is locked while the vehicle is saved, so two vehicles registered at the same moment never leave the account with two default vehicles or none (#192), nor with more than 5 (#299).

| Field | Rule |
|---|---|
| `plate` | Required, except for a bicycle, which has none (#428). Cars and trucks: 3 letters and 3 digits (`ABC123`). Motorcycles: 3 letters, 2 digits and a letter (`ABC12D`), or no final letter in the old plates (`ABC12`, #427). Motocarros: 3 digits and 3 letters (`123ABC`, #428). Spaces, hyphens and periods are removed and the letters are saved in uppercase, so "nrj 95" is saved as `NRJ95` and typing it again with a space answers 409 `PLATE_ALREADY_REGISTERED` |
| `vehicleType` | `car`, `motorcycle`, `bicycle`, `tricycle` or `truck` (#428) |
| `brand` | Required. One name of the list of its `vehicleType`, written as the list writes it (see [Brands](#brands-429), #429) |
| `model` | Required, at most 50 characters |
| `color` | Required, at most 30 characters |
| `visualDescription` | Optional, at most 255 characters. Required for a bicycle (#428) |
| `frameSerial` | Optional, only for a bicycle: letters, numbers and hyphens, up to 30 characters (#428) |

For both `POST /vehicles` and `PUT /vehicles/:id`, `model` and `color` accept letters, numbers, spaces, hyphens and periods. Each field must contain at least one letter or number. The API validates the text as entered before normalizing it for storage. Invalid text returns `400 VALIDATION_ERROR`. When editing an older vehicle with an invalid value, correct that field before saving.

Answer `201`: `{ "message": "Vehicle registered successfully", "vehicle": { … } }`

| HTTP | Code | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | A field breaks its rule, or the brand is not a name of the list of its type (#429) |
| 400 | `INVALID_PLATE_FORMAT` | The plate does not match the format of the vehicle type |
| 409 | `PLATE_ALREADY_REGISTERED` | Another vehicle that is not deleted already has the plate, in any account. The answer does not say which account |
| 409 | `FRAME_SERIAL_ALREADY_REGISTERED` | Another vehicle that is not deleted already has the serial of the frame, in any account (#428) |
| 409 | `VEHICLE_LIMIT_REACHED` | The account already has 5 active vehicles. A deleted vehicle does not count (#299) |

### GET /vehicles/brands

The brands of a vehicle type, for the brand field of "Agregar vehículo" (#429, see [Brands](#brands-429)). Any signed-in account can ask for it, an administrator too. `?type=` is one of `car`, `motorcycle`, `bicycle`, `tricycle` and `truck`.

Answer `200`, the brands in alphabetical order, each with its aliases. Two of the brands of `GET /vehicles/brands?type=car`:

```json
{
  "vehicleType": "car",
  "brands": [
    { "name": "Audi", "aliases": [] },
    { "name": "Volkswagen", "aliases": ["VW"] }
  ]
}
```

| HTTP | Code | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | `type` is missing, is not text or is not a vehicle type (on `type`) |

### GET /vehicles

Lists the vehicles of the signed-in account that are not deleted: the default one first, then the newest first.

Answer `200`: `{ "vehicles": [ { … } ] }`

### GET /vehicles/:id

Returns one vehicle of the signed-in account. Used to fill the edit form.

Answer `200`: `{ "vehicle": { … } }`

| HTTP | Code | When |
|---|---|---|
| 404 | `VEHICLE_NOT_FOUND` | The vehicle does not exist, is deleted or belongs to another account |

### PUT /vehicles/:id

Edits the model, the color and the `visualDescription` of a vehicle, and the `frameSerial` of a bicycle (HU-12). The plate, the type and the brand cannot be changed (#429): to change them, delete the vehicle and register it again.

Body: `model`, `color`, `visualDescription` and, for a bicycle, `frameSerial`, with the same rules as `POST /vehicles`. A vehicle saved with other characters in its model or color answers 400 until that field is corrected. A `frameSerial` that is not sent is kept, and an empty one removes it (#428).

The body can also have `vehicleType` and `brand`, as the edit form sends them, but they must be the saved ones. A field that is not sent or is `null` is kept. The `brand` is compared without capitals, accents, spaces, hyphens or periods ("MERCEDES BENZ" is still "Mercedes-Benz"), and the saved spelling stays. A different type or brand answers 400 `VEHICLE_FIELD_LOCKED` with the fields that changed, and nothing is saved:

```json
{ "code": "VEHICLE_FIELD_LOCKED", "message": "The vehicle type and the brand cannot be changed. If they are wrong, delete the vehicle and register it again", "fields": ["vehicleType", "brand"] }
```

The rules of a bicycle go by the saved type, so the body does not need the `vehicleType`: the `visualDescription` of a bicycle is required, and a serial sent for another type answers 400 `VALIDATION_ERROR` on `frameSerial`. Since the type never changes, a vehicle with a `Pending` or `Active` reservation can be edited too, and its reservation keeps a spot of its type (HU-31 AC-13).

Answer `200`: `{ "message": "Vehicle updated successfully", "vehicle": { … } }`

| HTTP | Code | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | A field breaks its rule. `vehicleType` and `brand` only need to be text: this is checked before the vehicle is searched |
| 400 | `VEHICLE_FIELD_LOCKED` | The `vehicleType` or the `brand` is not the saved one (#429). `fields` says which. Nothing is saved |
| 404 | `VEHICLE_NOT_FOUND` | The vehicle does not exist, is deleted or belongs to another account |
| 409 | `FRAME_SERIAL_ALREADY_REGISTERED` | Another vehicle that is not deleted already has the serial of the frame (#428) |

### PATCH /vehicles/:id/default

Makes this vehicle the default one and removes the mark from the previous default, in one transaction that first locks the account, like registering and deleting a vehicle (#288). Setting the vehicle that is already the default (from another tab, or a second click) keeps it as the default. No body.

Answer `200`: `{ "message": "Default vehicle updated successfully", "vehicle": { … } }`

| HTTP | Code | When |
|---|---|---|
| 404 | `VEHICLE_NOT_FOUND` | The vehicle does not exist, is deleted or belongs to another account. Also when another request deleted it while this one was waiting |

### DELETE /vehicles/:id

Deletes a vehicle with a soft delete: it disappears from the list, but its reservations keep showing it in the history. If it was the default vehicle, the newest remaining vehicle becomes the default.

Everything happens in one transaction that first locks the account (#268, #288): the vehicle is read again, its reservations are checked, it is deleted and the default is passed on. With requests at the same moment (deleting two vehicles, deleting while setting the default, deleting while booking with the vehicle), the account always keeps exactly one default vehicle and no reservation is left on a deleted vehicle.

Answer `200`: `{ "message": "Vehicle deleted successfully" }`

| HTTP | Code | When |
|---|---|---|
| 404 | `VEHICLE_NOT_FOUND` | The vehicle does not exist, is deleted or belongs to another account. Also when another request deleted it while this one was waiting |
| 409 | `VEHICLE_HAS_ACTIVE_RESERVATION` | The vehicle has a `Pending` or `Active` reservation |

## Zones

A zone object looks like this:

```json
{
  "id": "…",
  "name": "Centro",
  "address": "Cra. 16 con Calle 32, Dosquebradas",
  "latitude": "4.8375000",
  "longitude": "-75.6689000",
  "contactPhone": "3001234567",
  "photoVersion": 3,
  "isActive": true,
  "open24h": true,
  "vehicleTypes": [
    { "vehicleType": "car", "totalSlots": 30, "availableSlots": 28, "hourlyRate": 2000 },
    { "vehicleType": "motorcycle", "totalSlots": 12, "availableSlots": 12, "hourlyRate": 1000 }
  ],
  "totalSlots": 42,
  "availableSlots": 40,
  "schedule": []
}
```

`contactPhone` is the phone of the parking lot (HU-33), or `null` without one. It is public, and it is never the personal phone of the owner.

`photoVersion` is the version of the photo of the zone (HU-35), or `null` without one: see [Photo of a zone](#photo-of-a-zone-hu-35).

`availableSlots` is not stored (#373): it is the number of spots free now for the shortest stay, the next 30 minutes. A spot is taken only for the hours of its reservations (see [Spots by time range](#spots-by-time-range)), so a zone with 0 now can still have room for later hours. With the 10 minutes kept between two stays, a spot is not free now when one of its reservations is in progress, starts in the next 40 minutes (the 30 of the shortest stay and the 10 between two stays) or ended less than 10 minutes ago. Those reservations are the `Active` ones, the `Pending` ones while their 15 minutes to pay run (#347) and, in the 10 minutes after their exit time, the `Finished` ones; a `Cancelled` or `Expired` one never counts. So a reservation that starts in 39 minutes takes its spot now, paid or not, and one that starts in 41 minutes does not. The status of a spot only says whether it can be reserved: `Available`, or `Disabled` when a lower capacity left it out.

### Opening hours (HU-29)

A zone is either open 24 hours (`open24h: true`, `schedule: []`) or has its own hours (`open24h: false`). `schedule` has one item for each day the zone opens, from Monday (1) to Sunday (7), in Colombia time. A day that is not in the list is closed:

```json
{
  "open24h": false,
  "schedule": [
    { "day": 1, "opensAt": "06:00", "closesAt": "20:00" },
    { "day": 6, "opensAt": "08:00", "closesAt": "14:00" }
  ]
}
```

- `GET /zones`, `GET /zones/all`, `GET /zones/:id` and the answers of `POST /zones` and `PUT /zones/:id` have both fields, with the days in order.
- Colombia is always UTC-5 (it has no daylight saving time), so the day and the time do not depend on the time zone of the server or of the browser.
- The hours of a day never cross midnight. A zone that is open at night is open 24 hours.
- A reservation must fit the hours of the day of its entry (see [Reservations and opening hours](#reservations-and-opening-hours)).
- Zones created before HU-29 are open 24 hours.

The rules are in `backend/src/utils/zoneHours.js`, shared by the zones and the reservations.

### Vehicle types (HU-31)

A zone accepts one or more vehicle types (`car`, `motorcycle`, `bicycle`, `tricycle`, `truck`; the last two came with #428), each with its own spots and its own hourly rate. The zone has no spots or rate of its own:

- `vehicleTypes` has the types the zone accepts, always in the order car, motorcycle, bicycle, tricycle, truck, each with its `totalSlots`, its `availableSlots` (free now) and its `hourlyRate`.
- The `totalSlots` and `availableSlots` of the zone are the sums of those types.
- The spots of each type are numbered from 1 (cars 1 to 30, motorcycles 1 to 12). A spot is always of one type, and a reservation gets a spot of the type of its vehicle (see [Reservations and vehicle types](#reservations-and-vehicle-types)).
- A type can be turned off ([PUT /zones/:id](#put-zonesid)): it takes no new reservations, and keeps its spots, its rate and the reservations it already has. The public answers leave it out, and so do the sums of the zone.
- Zones created before HU-31 accept cars, with the spots and the rate they had (migration `20261124100000-create-zone-vehicle-types`).

### GET /zones

Lists the active zones, the ones with the most free spots now (in proportion to their capacity) first, and then by name. The free spots of all the zones are counted in one query (#373).

Answer `200`: `{ "zones": [ { … } ] }`

Since HU-36 (#490), each zone also includes:

| Field | Type | Description |
|---|---|---|
| `averageRating` | Number or null | Average rating of visible reviews, with up to four decimal places. The frontend handles display rounding. Returns `null` when there are no visible reviews |
| `reviewCount` | Number | Number of visible reviews. `0` when there are none |

Both values are calculated in a single grouped query for all requested zones. Hidden reviews are excluded from both calculations.

### GET /zones/all

Lists all the zones, active and inactive, sorted by name. A zone admin gets only their zones, or an empty list (HU-32). Each zone also has `activeReservations`: how many `Pending` or `Active` reservations it has, so the screen can warn before deactivating it; and `spotsInUse`: how many different spots have a `Pending` or `Active` reservation from now on (#373). A spot with several reservations counts once.

`vehicleTypes` has every type of the zone, also the ones turned off, because this is where the edit screen gets them (HU-31). Each one also has:

| Field | Meaning |
|---|---|
| `isAccepting` | `false` when the type is turned off |
| `spotsInUse` | The spots of the type with a `Pending` or `Active` reservation from now on: the fewest spots the type can have |
| `openReservations` | How many reservations hold those spots from now on, so the screen can say how many there are before turning the type off |

Answer `200`:

```json
{
  "zones": [
    {
      "id": "…",
      "name": "Centro",
      "isActive": true,
      "activeReservations": 2,
      "spotsInUse": 1,
      "vehicleTypes": [
        { "vehicleType": "car", "totalSlots": 30, "availableSlots": 29, "hourlyRate": 2000, "isAccepting": true, "spotsInUse": 1, "openReservations": 2 },
        { "vehicleType": "truck", "totalSlots": 4, "availableSlots": 4, "hourlyRate": 5000, "isAccepting": false, "spotsInUse": 0, "openReservations": 0 }
      ]
    }
  ]
}
```

The sums of the zone (`totalSlots`, `availableSlots`) leave out the types turned off.

### GET /zones/:id

Since HU-36 (#490), the zone also includes `averageRating` and `reviewCount`, calculated from visible reviews using the same rules as [GET /zones](#get-zones).

Returns one zone, active or not, so an administrator can open a deactivated zone to edit it or activate it again. It has the types the zone accepts, like `GET /zones`.

Answer `200`: `{ "zone": { … } }`

| HTTP | Code | When |
|---|---|---|
| 404 | `ZONE_NOT_FOUND` | The zone does not exist |

### GET /zones/:id/availability

How many spots of one vehicle type of the zone are free for some hours (#375, HU-31), so the reserve screen can say whether there is room before sending. It needs no session, and it takes the same values as [POST /reservations](#post-reservations), as text in the query:

| Query parameter | Rule |
|---|---|
| `vehicleType` | Required: `car`, `motorcycle`, `bicycle`, `tricycle` or `truck`, the type of the chosen vehicle (HU-31, #428) |
| `startTime` | Required date, in the future and at most 48 hours ahead |
| `endTime` | Required date, after `startTime`. The stay lasts from 30 minutes to 24 hours. Not needed when `openEnded` is `true`, and ignored then, as in the reservation |
| `openEnded` | Optional, `true` or `false`. `true` asks for an open stay |

The times, the zone, the type and the hours of the zone are checked like in `POST /reservations` for a vehicle of that type, in the same order and with the same answers. Then it counts the enabled spots of the type that no reservation holds in those hours, with the 10 minutes before and after (see [Spots by time range](#spots-by-time-range)): the spots the reservation could get. An open stay needs its spot until its provisional exit, which is the `endTime` of the answer: 24 hours after the entry, or the closing time of the zone that day. The zone and its free spots are read in one transaction.

Answer `200`:

```json
{
  "zoneId": "…",
  "vehicleType": "motorcycle",
  "startTime": "2026-11-23T15:00:00.000Z",
  "endTime": "2026-11-23T17:00:00.000Z",
  "openEnded": false,
  "availableSlots": 3,
  "totalSlots": 10,
  "hourlyRate": 1000
}
```

`totalSlots` and `hourlyRate` are the ones of the type. It only informs: it holds nothing, so the reservation still decides when it is sent, and answers `NO_SPOTS_AVAILABLE` if the room was taken meanwhile.

| HTTP | Code | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | `vehicleType` is missing or is not a type, a value is repeated (`?startTime=a&startTime=b`), or `openEnded` is not `true` or `false` |
| 400 | `MISSING_REQUIRED_FIELDS` | `startTime` is missing, or `endTime` for a stay with an exit time |
| 400 | `INVALID_DATE` | A date is not valid |
| 400 | `START_TIME_IN_PAST` | The start is not in the future |
| 400 | `RESERVATION_TOO_FAR_AHEAD` | The start is more than 48 hours ahead |
| 400 | `END_BEFORE_START` | The end is not after the start |
| 400 | `INVALID_DURATION` | The stay is shorter than 30 minutes or longer than 24 hours |
| 404 | `ZONE_NOT_FOUND` | The zone does not exist |
| 409 | `ZONE_INACTIVE` | The zone is deactivated |
| 409 | `VEHICLE_TYPE_NOT_ACCEPTED` | The zone does not accept that type, or it is turned off (HU-31). The answer also has `vehicleType` and `acceptedTypes` (see [Reservations and vehicle types](#reservations-and-vehicle-types)) |
| 400 | `OUTSIDE_ZONE_HOURS`, `ZONE_CLOSED_THAT_DAY` | The stay does not fit the hours of the zone on the day of the entry, or the zone does not open that day (HU-29). The answer also has `hours`, the hours of that day |

The checks of the times are in `backend/src/utils/stayRequest.js`, shared with `POST /reservations`.

### POST /zones

Creates an active zone with its opening hours (HU-29) and its vehicle types (HU-31), and the numbered spots of each type, from 1, in one transaction.

| Field | Rule |
|---|---|
| `name` | Required text, at most 100 characters, not used by another zone |
| `address` | Required text, at most 255 characters |
| `latitude` | Required number from -90 to 90, and inside Colombia: from -4.3 to 13.5 |
| `longitude` | Required number from -180 to 180, and inside Colombia: from -82 to -66.8 |
| `open24h` | Required, `true` or `false` (a real boolean, not text): open 24 hours, or with its own hours (HU-29) |
| `schedule` | Required when `open24h` is `false`, and ignored when it is `true`: one item for each day the zone opens, at least one (see [Opening hours](#opening-hours-hu-29)) |
| `schedule[].day` | Whole number from 1 (Monday) to 7 (Sunday), each day at most once |
| `schedule[].opensAt`, `schedule[].closesAt` | `HH:MM` from `00:00` to `23:59`, with the opening at least 30 minutes before the closing |
| `vehicleTypes` | Required list with one item for each type the zone accepts, at least one, each type at most once (HU-31) |
| `vehicleTypes[].vehicleType` | `car`, `motorcycle`, `bicycle`, `tricycle` or `truck` (#428) |
| `vehicleTypes[].totalSlots` | Whole number from 1 to 500. All the types of the list together have at most 500 spots; the spots of a type turned off do not count |
| `vehicleTypes[].hourlyRate` | Number greater than 0 (#316) and up to 99,999,999.99, with at most 2 decimals (#198) |
| `contactPhone` | Optional (HU-33): a mobile of 10 digits starting with 3, like the phone of an account, or `null` or empty. A landline like `601…` answers 400 `VALIDATION_ERROR` with the field |

```json
{
  "name": "Centro",
  "address": "Cra. 16 con Calle 32, Dosquebradas",
  "latitude": 4.8375,
  "longitude": -75.6689,
  "open24h": true,
  "vehicleTypes": [
    { "vehicleType": "car", "totalSlots": 30, "hourlyRate": 2000 },
    { "vehicleType": "motorcycle", "totalSlots": 12, "hourlyRate": 1000 }
  ]
}
```

The zone has no `totalSlots` or `hourlyRate` of its own anymore: a body with them and without `vehicleTypes` answers `MISSING_REQUIRED_FIELDS`.

Answer `201`: `{ "message": "Zone created successfully", "zone": { … } }`. The zone comes with its types as [GET /zones/all](#get-zonesall) sends them.

| HTTP | Code | When |
|---|---|---|
| 400 | `MISSING_REQUIRED_FIELDS` | A field is missing or a text is empty |
| 400 | `VALIDATION_ERROR` | `name` or `address` is too long, or `vehicleTypes` breaks a rule. Every problem of `vehicleTypes` comes at once, each one on its path, so the screen can show it next to its field: `vehicleTypes` (an empty list, more than 500 spots in all), `vehicleTypes[1].vehicleType` (not a type, or repeated), `vehicleTypes[0].totalSlots`, `vehicleTypes[0].hourlyRate` |
| 400 | `VALIDATION_ERROR` | The hours break a rule (HU-29). They are checked after the other fields. `open24h` that is missing or is not `true` or `false` comes on the path `open24h`. The problems of the schedule all come at once, each one on the path `schedule`, and the ones about one day also have its `day`: `{ "path": "schedule", "day": 3, "msg": "On day 3, the opening time must be at least 30 minutes before the closing time" }` |
| 400 | `INVALID_COORDINATES` | `latitude` or `longitude` is out of range or not a number |
| 400 | `COORDINATES_OUTSIDE_COLOMBIA` | The location is valid but outside Colombia (#232). The rectangle covers the whole country, San Andrés and Leticia included |
| 409 | `ZONE_NAME_TAKEN` | Another zone has the same name, without telling capitals or accents apart. Also when two admins save that name at the same time: the unique index `zones_name_unique` keeps only the first one (#304) |

### PUT /zones/:id

Edits a zone. Send all the fields, with the same rules as `POST /zones`, and in `vehicleTypes` every type the zone will accept (HU-31).

`contactPhone` (HU-33) changes only when it comes in the body (`null` removes it), also from a zone admin; an edit without it keeps the saved one.

A zone admin edits only their zones, and only the types, the hours and the phone (HU-32): the body is `vehicleTypes`, `open24h`, `schedule` and `contactPhone`. The name, the address and the location are changed only by the super admin. If the body has `name`, `address`, `latitude` or `longitude`, even with the saved value or `null`, it answers 400 before reading anything, with the fields sent, and nothing changes:

```json
{ "code": "ZONE_FIELD_LOCKED", "message": "Only the administrator changes the name, the address and the location of a zone", "fields": ["name"] }
```

When the spots of a type change, only the spots of that type change:

- Reducing them disables the spots of the type with the highest numbers that have no `Pending` or `Active` reservation from now on. They cannot go below the spots of the type in use: the spots that do have one (#373).
- Increasing them enables the disabled spots of the type first (lowest numbers first) and then creates new spots after its highest number.
- The zone comes back with its `availableSlots` calculated again.

The types (HU-31):

- A type that the zone accepted and is left out of the list is turned off: it takes no new reservations, and keeps its spots, its rate and the reservations it already has, which go on as they were.
- Sending a type that is turned off turns it on again, with the spots it kept (and the change of spots, if any).
- A new type gets its spots from 1.
- No type is ever removed, so the history of its spots and reservations stays.

A new hourly rate only applies to new reservations: each reservation keeps the rate it was created with.

The new hours replace the old ones (HU-29). They apply to new reservations and to extensions; the reservations that already exist keep their times, and an open stay keeps its provisional exit.

Answer `200`: `{ "message": "Zone updated successfully", "zone": { … } }`, with its types as [GET /zones/all](#get-zonesall) sends them.

| HTTP | Code | When |
|---|---|---|
| 400 | | The same validation errors as `POST /zones` |
| 400 | `CAPACITY_BELOW_IN_USE` | The new spots of a type are fewer than its spots in use. The answer also has `vehicleType` and `spotsInUse` with that number. Nothing changes |
| 400 | `INSUFFICIENT_AVAILABLE_SPOTS` | There are not enough spots without reservations to disable. It is only a safety check: since #373 `CAPACITY_BELOW_IN_USE` already covers this case |
| 400 | `ZONE_FIELD_LOCKED` | A zone admin sent the name, the address or the location (HU-32). `fields` says which |
| 400 | `MISSING_REQUIRED_FIELDS` | A zone admin did not send `vehicleTypes` |
| 404 | `ZONE_NOT_FOUND` | The zone does not exist, or a zone admin does not manage it (HU-32) |
| 409 | `ZONE_NAME_TAKEN` | Another zone has the same name, without telling capitals or accents apart. Also when two admins save that name at the same time: the unique index `zones_name_unique` keeps only the first one (#304) |

### PATCH /zones/:id/toggle

Activates or deactivates a zone; a zone admin, only their zones (HU-32). Zones are never deleted. A deactivated zone leaves the public list and accepts no new reservations; its existing reservations stay valid.

| Field | Rule |
|---|---|
| `isActive` | The state wanted: `true` or `false`, as a real boolean (#304) |

The zone gets the state sent, it does not switch to the other one: two admins who deactivate it at the same time both leave it inactive, and sending the state it already has changes nothing.

Answer `200`: `{ "message": "Zone deactivated successfully", "zone": { … } }` (or `activated`)

| HTTP | Code | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | `isActive` is missing or is not true or false |
| 404 | `ZONE_NOT_FOUND` | The zone does not exist, or a zone admin does not manage it (HU-32) |

`GET /zones/:id/spots` was removed in #373: no screen used it, and the `Occupied` status it counted no longer exists. It answers 404 `ROUTE_NOT_FOUND`.

### Photo of a zone (HU-35)

Each zone can have one photo, which is optional, with a small version for the lists: the card of the zone list, the window of the map and "Reservar cupo" show the small version, and clicking it opens the photo. Both are kept in the database (`zone_photos`, see the [Data dictionary](Data-dictionary)), not on the disk of the App Service, which a deploy can empty. The zone admin adds, changes or removes it in "Mi parqueadero", a parking request can carry one (see [POST /zone-requests](#post-zone-requests)), and the super admin can remove it.

`photoVersion` is the version of the photo: [GET /zones](#get-zones), [GET /zones/all](#get-zonesall), [GET /zones/:id](#get-zonesid) and the answers of `POST /zones`, `PUT /zones/:id` and `PATCH /zones/:id/toggle` send it with each zone, or `null` without a photo. With it the web builds the address of the photo, for example `/api/zones/<id>/photo/thumbnail?v=3`, without asking for the photo first. Each upload and each removal adds one, so the same zone never uses a version twice, also after removing its photo, and a changed photo never shows old (AC-05).

### GET /zones/:id/photo

Public. The photo of the zone, as a file, also of a zone that is turned off, like `GET /zones/:id`. Query: `v`, the version of the photo (`photoVersion`).

The answer `200` has the bytes of the photo and these headers:

| Header | Value |
|---|---|
| `Content-Type` | `image/jpeg` or `image/webp`, the type found in its first bytes |
| `Cache-Control` | With `v` equal to the current version: `public, max-age=31536000, immutable`, because a new photo has a new address. Without `v`, with another version or with `v` sent twice: `no-cache`, with the current photo, so the browser asks again each time (304 while the `ETag` is the same) |
| `X-Content-Type-Options` | `nosniff` (helmet), so the browser never reads it as another type |
| `Cross-Origin-Resource-Policy` | `cross-origin`: the web runs on another address, and its `<img>` must be able to load it. The other answers of the API keep `same-origin` |
| `ETag` | The one Express makes |

For the web to show it, the `img-src` of its CSP (`frontend/public/server.cjs`) must allow the address of the API.

| HTTP | Code | When |
|---|---|---|
| 404 | `PHOTO_NOT_FOUND` | The zone has no photo, or does not exist (`This zone has no photo`) |

### GET /zones/:id/photo/thumbnail

The small version of the photo, with the same rules and headers as [GET /zones/:id/photo](#get-zonesidphoto).

### PUT /zones/:id/photo

Zone admin, only for their zones (HU-32), with an administrator session. Adds the photo or replaces the one before. The browser makes the two files before sending them: the photo of at most 1280 px and its small version, both JPEG or both WebP, and while choosing it the screen says "Que no se vean personas ni placas".

```json
{ "photo": "<the photo in base64>", "thumbnail": "<the small version in base64>" }
```

| Field | Rule |
|---|---|
| `photo` | Required: the file in base64, without `data:image/jpeg;base64,`, line breaks or spaces. JPEG or WebP, at most 400 KB (409 600 bytes) |
| `thumbnail` | Required: the small version, in base64 like the photo, of the same type, at most 40 KB (40 960 bytes) |

- The type is the one of the first bytes of the file (JPEG: `FF D8 FF`; WebP: `RIFF` at byte 0, `WEBP` at byte 8 and a `VP8 `, `VP8L` or `VP8X` chunk after it), never a name or a type that the browser says. A PNG, an HTML page or any other file is refused, also if its name says `.jpg`.
- This route and `POST /zone-requests` read a body of up to 700 kB: the two files at their limit in base64 and the rest of a request. The other routes keep the 100 kB.
- The database checks the sizes too (CHECK constraints).
- The account is locked first and read again (#348), and then the zone, so two changes of its photo at the same moment wait for each other and each one gets its own version.
- `zone_photos.updated_by` keeps the account.

Answer `200`: `{ "message": "Photo saved successfully", "zoneId": "…", "photoVersion": 4 }`

| HTTP | Code | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | `photo is required`, `photo must be the file in base64`, `photo must be a JPEG or WebP image`, `photo must be at most 400 KB`, the same ones for `thumbnail` (40 KB), or `thumbnail must be the same type as photo`. They come together, each with its field. Nothing is saved |
| 403 | `FORBIDDEN_ROLE` | The super admin or a user: only the zone admin uploads it |
| 403 | `WRONG_SESSION` | A zone admin with a user session (#481) |
| 403 | `ACCOUNT_DEACTIVATED`, `FORBIDDEN_ROLE` | The account was deactivated or changed its role while the upload waited (#348) |
| 404 | `ZONE_NOT_FOUND` | The zone does not exist, the zone admin does not manage it, or left it while the upload waited |
| 413 | `PAYLOAD_TOO_LARGE` | The body is larger than 700 kB |
| 429 | `TOO_MANY_REQUESTS` | 30 tries in the last hour (see [Attempt limits](#attempt-limits)) |

### DELETE /zones/:id/photo

The zone admin of the zone or the super admin, with an administrator session, and with the same locks as the upload. The row stays without the photo and with the next version.

A removal by the super admin goes to the change log (AC-01) as `zone_photo_removed`, with `targetZoneId`, without an account (`targetUserId` and `targetUser` are `null`) and with `details` like `Photo removed: zone "Centro"` (see [GET /admin/users/logs](#get-adminuserslogs)). The one of a zone admin is not logged: `updated_by` keeps it.

Answer `200`: `{ "message": "Photo removed successfully", "zoneId": "…", "photoVersion": null }`

| HTTP | Code | When |
|---|---|---|
| 403 | `FORBIDDEN_ROLE` | A user |
| 403 | `WRONG_SESSION` | A zone admin with a user session (#481) |
| 403 | `ACCOUNT_DEACTIVATED`, `FORBIDDEN_ROLE` | The account was deactivated or changed its role while the removal waited (#348) |
| 404 | `ZONE_NOT_FOUND` | The zone does not exist, or the zone admin does not manage it |
| 404 | `PHOTO_NOT_FOUND` | The zone has no photo, also when it was removed before |

## Zone administrator panel (HU-34)

"Mi parqueadero" shows a zone admin their zones, and of each one the occupied spots, the reservations and the income of today, and "Reservas de hoy", to receive the people who arrive. The list of their zones is [GET /zones/all](#get-zonesall): a zone admin gets only their zones, each with `isActive` and its free spots now (`availableSlots`).

- The routes of `/my-parking` are only for the role `zone_admin` with an administrator session. The super admin and a user get 403 `FORBIDDEN_ROLE`, and a zone admin with a user session 403 `WRONG_SESSION` (see [Kinds of session](#kinds-of-session-481)).
- A zone of someone else answers 404 `ZONE_NOT_FOUND`, like a zone that does not exist, and a zone they leave answers it at once. A deactivated zone of their own still answers.
- "Today" is the day in Colombia (UTC-5), from midnight to midnight, whatever the time zone of the server: at 11 p.m. it is still that day, and at 1 a.m. it is already the next one. `date` says which day it is. The rules are in `backend/src/services/zonePanel.js`.

### GET /my-parking/zones/:id/summary

The occupied spots of each vehicle type, the reservations of today and the income of today of one of their zones (HU-34 AC-02). Everything is read in one transaction, so the counts are of the same moment.

Answer `200`:

```json
{
  "zone": { "id": "…", "name": "Centro", "isActive": true },
  "date": "2026-12-14",
  "spots": {
    "totalSlots": 7,
    "availableSlots": 3,
    "occupiedSlots": 4,
    "vehicleTypes": [
      { "vehicleType": "car", "isAccepting": true, "totalSlots": 3, "availableSlots": 1, "occupiedSlots": 2 },
      { "vehicleType": "motorcycle", "isAccepting": true, "totalSlots": 2, "availableSlots": 1, "occupiedSlots": 1 },
      { "vehicleType": "bicycle", "isAccepting": true, "totalSlots": 2, "availableSlots": 1, "occupiedSlots": 1 }
    ]
  },
  "reservationsToday": { "inProgress": 2, "upcoming": 2, "finished": 2, "total": 6 },
  "incomeToday": 28950
}
```

| Field | Meaning |
|---|---|
| `spots` | The types of the zone in the order of the vehicle types, the same ones as [GET /zones/all](#get-zonesall). A type it no longer accepts (HU-31) still shows with `isAccepting: false`, because it keeps its stays, but the totals are only of the types it accepts, as in `GET /zones/all` and the dashboard. `availableSlots` is the one of `GET /zones` (see [Zones](#zones)), and `occupiedSlots` is `totalSlots` minus `availableSlots`, the rule of [GET /admin/dashboard/occupancy](#get-admindashboardoccupancy), so the panel of the super admin gives the same number. A spot counts as occupied when one of its reservations is in progress, starts in the next 40 minutes (the 30 of the shortest stay and the 10 kept between two stays) or ended less than 10 minutes ago: an `Active` one, a `Pending` one while its 15 minutes to pay run, or a `Finished` one in the 10 minutes after its exit time |
| `reservationsToday` | The paid reservations of the zone whose stay is today: `inProgress` are `Active` and in the spot now, `upcoming` are `Active` and start later today, and `finished` ended today before now (`Finished`, or `Active` with its exit time passed before the job marked it). `total` is the sum. `Pending`, `Cancelled` and `Expired` never count |
| `incomeToday` | The sum of the payments `Paid` of the reservations of the zone whose `paidAt` is today: the initial one, the extensions and the balances. A refunded payment is no longer `Paid`. The payments are simulated (HU-17), and the screen says so |

| HTTP | Code | When |
|---|---|---|
| 403 | `FORBIDDEN_ROLE` | The account is not a zone admin |
| 403 | `WRONG_SESSION` | A zone admin with a user session |
| 404 | `ZONE_NOT_FOUND` | The zone does not exist, or the zone admin does not manage it |

### GET /my-parking/zones/:id/reservations

"Reservas de hoy" of one of their zones (HU-34 AC-03 to AC-05): the paid reservations (`Active`) whose stay is today, the ones in the spot now (`inProgress: true`) and the ones that start later today, the earliest first. Never a `Pending` one, which is only the hold of 15 minutes waiting for its payment (HU-26), one that starts tomorrow, or one that already ended.

| Query | Rule |
|---|---|
| `search` | Optional. The reservations whose plate, or whose serial without its hyphens, contains it. It can be written with or without spaces, hyphens or periods, in small letters or capitals: `ght 421`, `GHT-421` and `421` find `GHT421`. A character that no plate or serial has (like `ñ` or `%`) finds nothing. At most 30 characters |

Answer `200`:

```json
{
  "zone": { "id": "…", "name": "Centro" },
  "date": "2026-12-14",
  "search": "GHT421",
  "reservations": [
    {
      "id": "…",
      "startTime": "2026-12-15T03:00:00.000Z",
      "endTime": "2026-12-15T05:00:00.000Z",
      "openEnded": false,
      "inProgress": true,
      "vehicle": { "vehicleType": "car", "plate": "GHT421", "frameSerial": null },
      "spot": { "number": 1, "vehicleType": "car" },
      "client": { "name": "Laura G.", "phone": "3001234567" }
    }
  ]
}
```

- `search` comes back as it was looked for, or `null` without a search.
- An open stay (HU-27) has `endTime: null` and `openEnded: true`: the screen shows "Estadía abierta".
- A bicycle has `plate: null`, and its `frameSerial` or `null` (#428). A vehicle deleted after reserving still shows (HU-13).
- `client` has only the name already shortened and the phone (`null` without one), never the full name, the document or the email. The name is the first word and the initial of a surname (`backend/src/utils/shortName.js`): of the second word with two or three words, and of the third one with four or more ("Laura Marcela Gómez Ruiz" is "Laura G."). The particles "de", "del", "la", "las", "los" and "y" are not counted after the first word ("Juan de la Cruz" is "Juan C."). The reviews of #490 use the same rule.

| HTTP | Code | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | `search` has more than 30 characters or is sent twice (field `search`) |
| 403 | `FORBIDDEN_ROLE` | The account is not a zone admin |
| 403 | `WRONG_SESSION` | A zone admin with a user session |
| 404 | `ZONE_NOT_FOUND` | The zone does not exist, or the zone admin does not manage it |

## Zone reviews (HU-36)

Users can rate a zone after a finished reservation, read other reviews and see the answers of zone administrators. The super administrator can hide offensive reviews (#490).

When creating, replying to or hiding a review, the API locks the account and reads it again (#348, #490). If an administrator deactivated the account while the request waited, the API returns 403 `ACCOUNT_DEACTIVATED`. If the role changed, it returns 403 `FORBIDDEN_ROLE`. In both cases, nothing is saved.

### POST /reservations/:reservationId/review

Requires a user session. Only the owner of a finished reservation can publish a review. Zone administrators cannot review zones they manage.

Request body:

```json
{
    "rating": 5,
    "comment": "Excellent service"
}
```

| Field | Required | Rules |
|---|---|---|
| `rating` | Yes | Integer between 1 and 5 |
| `comment` | No | Up to 500 characters after trimming. Comments containing only whitespace or invisible characters are stored as `null`. Offensive words are rejected, including those disguised with invisible characters (#281) |

Only one review per reservation is allowed, including simultaneous requests.

| HTTP | Code | Description |
|---|---|---|
| 201 | — | Review created |
| 400 | `VALIDATION_ERROR` | Invalid rating or comment |
| 401 | `NO_TOKEN` | Authentication required |
| 403 | `ACCOUNT_DEACTIVATED` | The account has been deactivated |
| 403 | `FORBIDDEN_ROLE` | The account does not have a role allowed to publish reviews |
| 403 | `WRONG_SESSION` | A user session is required |
| 403 | `REVIEW_OWN_ZONE` | The author manages this zone |
| 404 | `RESERVATION_NOT_FOUND` | The reservation does not exist or belongs to another user |
| 409 | `RESERVATION_NOT_FINISHED` | The reservation has not finished |
| 409 | `REVIEW_ALREADY_EXISTS` | The reservation already has a review |
| 429 | `TOO_MANY_REQUESTS` | 30 attempts in the last hour per account. Includes `Retry-After` (see [Attempt limits](#attempt-limits)) |

### GET /zones/:id/reviews

Public endpoint. Returns visible reviews and administrator replies, newest first.

The author's name is shortened using the same rule as the zone administrator panel (`backend/src/utils/shortName.js`). For example, "Laura Martínez" appears as "Laura M.". Private account information is excluded.

Example response:

```json
{
    "reviews": [
        {
            "id": "33333333-3333-4333-8333-333333333333",
            "rating": 5,
            "comment": "Excellent service",
            "author": "Laura M.",
            "ownerReply": "Thank you for your review",
            "repliedAt": "2026-12-13T15:00:00.000Z",
            "createdAt": "2026-12-13T14:00:00.000Z"
        }
    ]
}
```

A review without an administrator reply has `ownerReply` and `repliedAt` set to `null`.

| HTTP | Code | Description |
|---|---|---|
| 200 | — | Visible reviews or an empty `reviews` array |
| 404 | `ZONE_NOT_FOUND` | The zone does not exist |

### POST /my-parking/reviews/:reviewId/reply

Requires a zone administrator with an administrator session. Only an administrator of the reviewed zone can reply.

Request body:

```json
{
    "reply": "Thank you for your review"
}
```

The reply is required and accepts up to 500 characters after trimming.
Offensive words are rejected, including those disguised with invisible
characters (#281). Each review can receive only one reply.

A reply containing only whitespace or invisible characters returns
400 `VALIDATION_ERROR` with `reply is required`. The rejected attempt
does not consume the administrator's only opportunity to reply.

| HTTP | Code | Description |
|---|---|---|
| 200 | — | Reply saved with its date |
| 400 | `VALIDATION_ERROR` | Missing, invalid or offensive reply |
| 401 | `NO_TOKEN` | Authentication required |
| 403 | `ACCOUNT_DEACTIVATED` | The account has been deactivated |
| 403 | `FORBIDDEN_ROLE` | The account is not a zone administrator |
| 403 | `WRONG_SESSION` | An administrator session is required |
| 404 | `REVIEW_NOT_FOUND` | The review does not exist, is hidden or belongs to an unmanaged zone |
| 409 | `REVIEW_ALREADY_ANSWERED` | The review already has a reply |

### PATCH /admin/reviews/:reviewId/hide

Requires a super administrator with an administrator session. No request body is required.

The review remains in the database with `isHidden`, `hiddenBy` and `hiddenAt` updated. Hidden reviews are excluded from the public list, the average rating and the review count.

The action is recorded as `review_hidden` in `admin_action_logs`, including the administrator, the author, the zone and the review identifier.

The review update and the audit entry share the same transaction. If the audit entry fails, the review remains visible.

| HTTP | Code | Description |
|---|---|---|
| 200 | — | Review hidden |
| 401 | `NO_TOKEN` | Authentication required |
| 403 | `ACCOUNT_DEACTIVATED` | The account has been deactivated |
| 403 | `FORBIDDEN_ROLE` | Only the super administrator can hide reviews |
| 403 | `WRONG_SESSION` | An administrator session is required |
| 404 | `REVIEW_NOT_FOUND` | The review does not exist |
| 409 | `REVIEW_ALREADY_HIDDEN` | The review is already hidden |

## PQRS (HU-37, #492)

A user or a zone administrator signed in through the user login can submit a petition, complaint, claim or suggestion and follow its answer. Only the super administrator in an administrator session can read the inbox or change a request's status.

| Method | Path (after `/api`) | Request | Success |
|---|---|---|---|
| POST | `/pqrs` | `type` (`Petition`, `Complaint`, `Claim` or `Suggestion`), `subject` (1–100 characters), `message` (1–2000), and optional `zoneId` (UUID or null) | 201 `{ pqrs }` with status `New` |
| GET | `/pqrs/mine` | User session | 200 `{ pqrs: [...] }`, newest first, for the signed-in account |
| GET | `/admin/pqrs` | Optional `?status=New`, `InReview` or `Answered` | 200 `{ pqrs: [...] }`, newest first |
| PATCH | `/admin/pqrs/:id/review` | No body required | 200 `{ pqrs }` with status `InReview` |
| PATCH | `/admin/pqrs/:id/answer` | `{ "answer": "Your answer" }`, 1–2000 Unicode code points | 200 `{ pqrs }` with the answer, `answeredBy`, `answeredAt` and status `Answered` |

Each entry identifies its owner (`userId`), optional zone (`zoneId`), type, subject, message, status and dates (`createdAt`, `updatedAt`). The server assigns ownership and the initial status. The subject (100), message (2000) and answer (2000) limits count Unicode code points, including variation selectors. Control characters other than tabs and line breaks are removed before trimming and counting. Each field must contain visible text. Invisible-only input returns 400 before anything is saved or emailed. A submission counts towards a separate limit of 30 attempts per hour per account (429 `TOO_MANY_REQUESTS`).

Both lists include `zone` with `id` and `name`, or null. The administrator inbox also includes `user` with `fullName` and `email`. The user's list omits `answeredBy`. Before creating, reviewing or answering a PQRS, the API locks the account performing the action and checks its current status and role again. A deactivated account gets 403 `ACCOUNT_DEACTIVATED`. If the role changed while the request was waiting, the API returns 403 `FORBIDDEN_ROLE`. In both cases, nothing is saved.

A field error returns 400 `VALIDATION_ERROR` with the field path in `errors`. An unknown zone returns 404 `ZONE_NOT_FOUND`; an unknown PQRS returns 404 `PQRS_NOT_FOUND`. The administrator may answer a new request directly or review it first. Once answered, either action returns 409 `PQRS_ALREADY_ANSWERED`. PARKEA submits the answer to the owner's registered email using its shared email layout. If the mail submission fails, the API returns 500 and rolls back the answer so the administrator can retry.

## Reservations

### Spots by time range

Since #373 a spot is taken only for the hours of its reservations, not from the moment a reservation is made. A reservation for tomorrow leaves its spot free for today.

- A reservation holds its spot while it is `Active`, or `Pending` with its 15 minutes to pay still running. A `Pending` one whose 15 minutes ended no longer holds it, even before the background job marks it `Expired` (#347).
- Two reservations of the same spot keep 10 minutes between them: a spot reserved until 10:00 can be reserved again from 10:10. A stay that ended keeps those 10 minutes after its exit time too, before and after the job marks it `Finished`.
- The check of the vehicle (`VEHICLE_RESERVATION_OVERLAP`) follows the same rule: a `Pending` reservation whose 15 minutes ended does not block its car.
- An open stay holds its spot until its provisional exit time.
- Cancelling, expiring or finishing a reservation only changes its status. From then its hours are free again (for a finished one, 10 minutes after its exit time); no spot or counter of the zone changes.
- Every reservation, extension and payment of a zone locks the zone (the payment after its reservation), so two requests at the same moment never get the same spot for hours that overlap. A payment checks the 15 minutes after that lock: if they ended while it waited, it answers `RESERVATION_EXPIRED`, because a new reservation may already have the spot.

The rules are in `backend/src/services/availability.js`.

### POST /reservations

Reserves a spot. The API assigns the spot of the type of the vehicle with the lowest number that is free for the hours of the stay (see [Spots by time range](#spots-by-time-range) and [Reservations and vehicle types](#reservations-and-vehicle-types)); the user does not choose it.

| Field | Rule |
|---|---|
| `zoneId` | Required, an active zone that accepts the type of the vehicle |
| `vehicleId` | Required, a vehicle of the signed-in account |
| `startTime` | Required date, in the future and at most 48 hours ahead |
| `endTime` | Required date, after `startTime`. The stay lasts from 30 minutes to 24 hours. Not needed when `openEnded` is `true` |
| `openEnded` | Optional, `true` or `false` (a real boolean, not text). `true` books an **open stay**, without an exit time (HU-27) |

The whole stay must fit the opening hours of the zone on the day of the entry (HU-29, see [Reservations and opening hours](#reservations-and-opening-hours)).

In one transaction, the API creates the reservation as `Pending` on that spot, with a payment deadline (`holdExpiresAt`) 15 minutes from now and the current rate of the type of the vehicle in the zone (`appliedHourlyRate`, HU-31). Nothing else changes: the spot is taken only for the hours of the reservation (#373).

An account can have at most 2 reservations waiting for payment at the same time (#299). A `Pending` one whose 15 minutes ended does not count, even before the job marks it `Expired`. The account is locked first, so two reservations sent at the same moment never go over the limit.

The transaction first locks the account and then the vehicle (#288). Every request that changes the vehicles of an account takes the locks in that same order, so two requests at the same moment wait for each other instead of failing. Then it locks the zone (#371, #373), the same lock that every reservation and extension of the zone takes. These locks keep two requests from taking the same spot for overlapping hours, booking the same vehicle twice, or booking a vehicle that is being deleted.

An open stay keeps a provisional `endTime` in the database: `startTime` + 24 hours, or the closing time of the zone that day (HU-29), so the overlap check and the background jobs treat it like any other reservation, but the API answers `endTime: null` until the stay ends. It is confirmed by paying only its first hour (see [POST /payments/:reservationId](#post-paymentsreservationid)), and it is charged when it ends (see [PATCH /reservations/:id/finish](#patch-reservationsidfinish)).

Answer `201`: `{ "message": "Reservation created successfully", "reservation": { …, "spotVehicleType": "car", "openEnded": true, "zone": { … }, "vehicle": { … } } }`. Here `endTime` is the stored value, so for an open stay it is the provisional one. The saved reservation comes as it is, so the moment it was made is `created_at` here (#391), and `createdAt` in [GET /reservations](#get-reservations) and [GET /reservations/:id](#get-reservationsid).

| HTTP | Code | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | A field is not text, or `openEnded` is not `true` or `false` |
| 400 | `MISSING_REQUIRED_FIELDS` | A field is missing (`endTime` is not required for an open stay) |
| 400 | `INVALID_DATE` | A date is not valid |
| 400 | `START_TIME_IN_PAST` | The start is not in the future |
| 400 | `RESERVATION_TOO_FAR_AHEAD` | The start is more than 48 hours ahead |
| 400 | `END_BEFORE_START` | The end is not after the start |
| 400 | `INVALID_DURATION` | The stay is shorter than 30 minutes or longer than 24 hours |
| 404 | `USER_NOT_FOUND` | The account no longer exists |
| 403 | `ACCOUNT_DEACTIVATED` | An administrator deactivated the account while the request waited for it. It is read again after its lock, and nothing is saved (#348) |
| 403 | `FORBIDDEN_ROLE` | An administrator made the account an administrator while the request waited for it (#348) |
| 404 | `VEHICLE_NOT_FOUND` | The vehicle does not exist, is deleted or belongs to another account |
| 409 | `PENDING_BALANCE` | The account still owes the balance of a finished open stay (HU-27). It must be paid first (see [POST /payments/:reservationId/balance](#post-paymentsreservationidbalance)) |
| 409 | `TOO_MANY_PENDING_RESERVATIONS` | The account already has 2 reservations waiting for payment. One must be paid, cancelled or expire first (#299) |
| 409 | `VEHICLE_RESERVATION_OVERLAP` | The vehicle already has a `Pending` or `Active` reservation that overlaps that time. A `Pending` one whose 15 minutes ended does not count (#373) |
| 404 | `ZONE_NOT_FOUND` | The zone does not exist |
| 409 | `ZONE_INACTIVE` | The zone is deactivated |
| 409 | `VEHICLE_TYPE_NOT_ACCEPTED` | The zone does not accept the type of the vehicle, or that type is turned off (HU-31). The answer also has `vehicleType` and `acceptedTypes` |
| 400 | `OUTSIDE_ZONE_HOURS`, `ZONE_CLOSED_THAT_DAY` | The stay does not fit the hours of the zone on the day of the entry, or the zone does not open that day (HU-29). The answer also has `hours`, the hours of that day (see [Reservations and opening hours](#reservations-and-opening-hours)) |
| 409 | `NO_SPOTS_AVAILABLE` | No spot of the type of the vehicle is free for those hours, with the 10 minutes before and after, even if the zone has free spots of other types. Another time can still have one (#373). An open stay needs a spot free until its provisional exit time |

#### Reservations and vehicle types

Since HU-31 a reservation gets a spot of the type of its vehicle, and pays the rate of that type:

- The zone must accept the type, and the type must be turned on. Otherwise it answers 409 `VEHICLE_TYPE_NOT_ACCEPTED`, with the types the zone accepts, in the order car, motorcycle, bicycle, tricycle, truck, so the screen can say which:

```json
{ "code": "VEHICLE_TYPE_NOT_ACCEPTED", "message": "This zone does not accept this type of vehicle", "vehicleType": "truck", "acceptedTypes": ["car", "motorcycle"] }
```

- It is checked after `ZONE_NOT_FOUND` and `ZONE_INACTIVE`, and before the limit of `Pending` reservations, the hours of the zone and the spots.
- `appliedHourlyRate` is the rate of the type at that moment. It is what the payment, the extensions and the finish of an open stay charge, so a later change of the rate does not affect the reservation.
- The answer, the list and the details have `spotVehicleType`: the type of the spot, which is the type of the vehicle it was made for (`null` for a reservation without a spot). The spots are numbered per type, so the screens show the spot with its type: "Cupo 3 · Moto".
- A stay keeps its spot when it is extended, so it keeps its type too.

#### Reservations and opening hours

In a zone that is not open 24 hours, the stay must fit the hours of the day of its entry, in Colombia time (HU-29):

- The entry can be from the opening time until 30 minutes before the closing time, and the exit at the closing time at the latest. So the stay ends on the same day.
- Otherwise it answers 400 `OUTSIDE_ZONE_HOURS`, or `ZONE_CLOSED_THAT_DAY` when the zone does not open that day. Both have `hours`, the hours of that day, so the screen can show them. On a closed day it is `{ "day": 7, "closed": true }`:

```json
{ "code": "OUTSIDE_ZONE_HOURS", "message": "On that day this zone opens from 06:00 to 20:00, and the entry must be at least 30 minutes before closing", "hours": { "day": 3, "opensAt": "06:00", "closesAt": "20:00" } }
```

- It is checked after the limit of `Pending` reservations, and before the balance owed, the reservations of the vehicle and the spots.
- An open stay ends at the closing time of the day of its entry: that is its provisional exit, and the finalization job closes it there if the user has not finished it (see [Background jobs](#background-jobs)). In a zone open 24 hours it is 24 hours after the entry.
- An extension cannot go past that closing time either (see [PATCH /reservations/:id/extend](#patch-reservationsidextend)).
- The hours an administrator saves later apply to new reservations and extensions only: a reservation keeps its times.

### GET /reservations

Since HU-36 (#490), each reservation includes `hasReview` (boolean). It is `true` when the reservation already has a review, including a hidden one, and `false` otherwise. The frontend shows "Calificar" only for a `Finished` reservation with `hasReview: false` (#491).

Lists the reservations of the signed-in account, newest start first, 10 per page.

| Query parameter | Meaning |
|---|---|
| `status` | Optional: `Pending`, `Active`, `Finished`, `Cancelled`, `Expired`, or `All` (the default). Another value, also in small letters, empty or repeated, answers 400 `VALIDATION_ERROR` with the error on `status` (#378) |
| `page` | Page number, from 1 (default 1) |
| `limit` | Reservations per page (default 10, at most 100: a larger value is treated as 100) |

Answer `200`:

```json
{
  "reservations": [
    {
      "id": "…",
      "status": "Active",
      "spotNumber": 3,
      "spotVehicleType": "car",
      "startTime": "2026-10-27T14:00:00.000Z",
      "endTime": "2026-10-27T16:00:00.000Z",
      "holdExpiresAt": null,
      "createdAt": "2026-10-26T23:00:00.000Z",
      "cancelledAt": null,
      "finishedAt": null,
      "openEnded": false,
      "latestEndTime": "2026-10-28T14:00:00.000Z",
      "openStay": null,
      "zone": { "id": "…", "name": "Centro", "address": "Cra. 16 con Calle 32, Dosquebradas" },
      "vehicle": { "id": "…", "plate": "ABC123", "vehicleType": "car", "frameSerial": null, "brand": "Mazda", "model": "2", "color": "Gris" },
      "amount": 4000,
      "amountType": "paid",
      "extensions": 0,
      "appliedHourlyRate": 2000,
      "paymentStatus": "Paid"
    }
  ],
  "pagination": { "page": 1, "limit": 10, "total": 1, "totalPages": 1 }
}
```

- `amount` and `amountType`:
  - `paid`: the reservation has a `Paid` or `Refunded` initial payment, and `amount` is what it paid, extensions included (HU-28). For a finished open stay it is the final charge.
  - `estimated`: nothing paid yet, and `amount` is hours × rate (one hour for an open stay).
  - `so_far`: an open stay that is running, and `amount` is what it costs up to now: every started hour, never the price of 24 hours (HU-27).
- `extensions`: how many paid extensions the reservation has (HU-28).
- `vehicle`: its `plate` (`null` for a bicycle), `vehicleType` and `frameSerial` (`null` except for a bicycle that has one), with its brand, model and color (#428). The vehicle is read even if it was deleted.
- `paymentStatus`: the status of the initial payment, or `Pending` when there is none.
- `holdExpiresAt`: until when a `Pending` reservation can be paid or cancelled (15 minutes after it was made, #347). It is `null` once the reservation is paid; an `Expired` one keeps its date.
- `createdAt`, `cancelledAt` and `finishedAt`: when the reservation was made, cancelled and finished (#391). See [Dates of a reservation](#dates-of-a-reservation).
- `latestEndTime` (HU-29), while the reservation is `Pending` or `Active`: for an open stay, when it ends by itself (its provisional exit: the closing time of the zone, or 24 hours after the entry). For a stay with an exit time, the latest exit an extension can give it now: 24 hours after the entry, or the closing time of the zone that day with the hours it has now, and never earlier than its exit time. It is `null` once the reservation is over.
- `spotFreeUntil` (#375): for a stay that can still be extended (`Active`, with an exit time that has not passed), until when its spot is free after that exit time: 10 minutes before the next reservation that holds it. It is looked for up to the furthest exit the stay can have (24 hours after the entry, or the closing time of the zone), with the same rule as [PATCH /reservations/:id/extend](#patch-reservationsidextend), so the extension accepts every exit time up to it. When it equals the exit time, the stay cannot be extended. It is `null` when no reservation holds the spot until then, and for every other reservation. The extend dialog offers only the exit times up to it.
- `openEnded` is `true` for an open stay. While it has not ended, `endTime` is `null`, and `openStay` has its amounts:

```json
"openStay": { "started": true, "usedMinutes": 75, "chargedHours": 2, "total": 4000, "paid": 2000, "pendingBalance": 0 }
```

| Field of `openStay` | Meaning |
|---|---|
| `started` | The entry time has passed |
| `usedMinutes` | Minutes since the entry, or of the whole stay once it ended |
| `chargedHours` | Hours charged: every started hour counts, with a minimum of 1 and a maximum of 24 |
| `total` | What the stay costs: `chargedHours` × rate, and never less than what was already paid |
| `paid` | What the approved payments add up to |
| `pendingBalance` | The balance still owed after the stay ended, or 0 |

`openStay` is `null` for a reservation with an exit time.

### GET /reservations/:id

Since HU-36 (#490), the reservation includes `hasReview` (boolean), following the same rules as [GET /reservations](#get-reservations). A hidden review still counts because the user cannot publish another review for the same reservation.

Returns the details of one reservation for the confirmation screen.

Answer `200`:

```json
{
  "reservation": {
    "id": "…",
    "status": "Pending",
    "spotNumber": 3,
    "spotVehicleType": "car",
    "startTime": "2026-10-27T14:00:00.000Z",
    "endTime": "2026-10-27T16:00:00.000Z",
    "durationHours": 2,
    "holdExpiresAt": "2026-10-26T23:15:00.000Z",
    "createdAt": "2026-10-26T23:00:00.000Z",
    "cancelledAt": null,
    "finishedAt": null,
    "openEnded": false,
    "latestEndTime": "2026-10-28T14:00:00.000Z",
    "openStay": null,
    "zone": { "id": "…", "name": "Centro", "address": "…", "latitude": "4.8375000", "longitude": "-75.6689000" },
    "vehicle": { "id": "…", "plate": "ABC123", "vehicleType": "car", "frameSerial": null, "brand": "Mazda", "model": "2", "color": "Gris" },
    "paymentSummary": { "zoneName": "Centro", "spotNumber": 3, "hourlyRate": 2000, "durationHours": 2, "estimatedTotal": 4000, "paidTotal": 0, "extensions": 0 }
  }
}
```

- The rate is the one the reservation keeps, `paymentSummary.hourlyRate`: the zone has no rate of its own (HU-31).
- `paymentSummary.paidTotal` is what was paid: the initial payment and its extensions, also when they were refunded by a cancellation. `extensions` counts the paid extensions (HU-28). `estimatedTotal` is hours × rate.
- For an open stay that has not ended, `endTime` and `durationHours` are `null`, `openStay` has its amounts (the same fields as in [GET /reservations](#get-reservations)), and `paymentSummary` shows the first hour: `durationHours: 1` and `estimatedTotal` = the rate.
- `latestEndTime`: the same as in [GET /reservations](#get-reservations) (HU-29).
- `spotFreeUntil`: the same as in [GET /reservations](#get-reservations) (#375).
- `vehicle`: the same fields as in [GET /reservations](#get-reservations): `plate` (`null` for a bicycle), `vehicleType` and `frameSerial` (#428).
- `createdAt`, `cancelledAt` and `finishedAt`: the same as in [GET /reservations](#get-reservations) (#391).

| HTTP | Code | When |
|---|---|---|
| 404 | `RESERVATION_NOT_FOUND` | The reservation does not exist or belongs to another account |

#### Dates of a reservation

Since #391 a reservation saves when it was made, cancelled and finished, in UTC:

- `createdAt`: when the reservation was made. The answer of [POST /reservations](#post-reservations), which sends the saved reservation as it is, has it as `created_at`.
- `cancelledAt`: when it was cancelled, and `null` until then. A payment refunded by that cancellation saves the same moment as `refunded_at`, which the API does not send yet.
- `finishedAt`: when it became `Finished`, and `null` until then: the moment its user finished an open stay, or the run of the job that finishes the stays whose exit time passed, at most a minute after that exit time.
- The reservations made before #391 got a `createdAt`: for one that was never paid, the end of its 15 minutes to pay minus those 15 minutes, which is exact; for a paid one (paying clears `holdExpiresAt`), the moment of its first payment, at most 15 minutes after it was made. A reservation that had already finished got its exit time as `finishedAt`. The moment of an old cancellation or refund is not known, so it stays `null`.
- The zones also save when they were created and last changed, but the API does not send it; the zones created before #391 have no dates.

See the columns in the [Data dictionary](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Data-dictionary#reservations).

### PATCH /reservations/:id/cancel

Cancels a reservation. A `Pending` one (not paid) can be cancelled while its 15 minutes to pay last, even after its start time (#316); an `Active` one (paid) only before its start time. In one transaction that locks the reservation (so two cancellations at the same moment never refund twice), the reservation becomes `Cancelled` and what was paid becomes `Refunded`: the initial payment and any extension paid in advance (simulated: no money moves). The reservation saves that moment, which the list and the details send as `cancelledAt`, and each refunded payment saves the same moment as `refunded_at` (#391). From then its hours are free for other reservations (#373). No body.

Answer `200`: `{ "message": "Reservation cancelled successfully" }`

| HTTP | Code | When |
|---|---|---|
| 400 | `RESERVATION_EXPIRED` | The 15 minutes to pay have passed, or the reservation is `Expired`. Nothing changes. Like in the payment, this is checked against the deadline itself, so it also applies during the minute before the background job marks the reservation as `Expired` (#347) |
| 404 | `RESERVATION_NOT_FOUND` | The reservation does not exist or belongs to another account |
| 409 | `RESERVATION_ALREADY_STARTED` | The reservation is paid (`Active`) and its start time has passed |
| 409 | `RESERVATION_NOT_CANCELLABLE` | The reservation is `Finished` or `Cancelled` |

The web app cancels from the reservation confirmation and from the booking history, after a confirmation dialog (HU-16).

### PATCH /reservations/:id/finish

Finishes an open stay when the user leaves (HU-27). The stay is charged every started hour from the entry until now (61 minutes are 2 hours), with a minimum of 1 hour and a maximum of 24, and never past its provisional exit: in a zone that is not open 24 hours, the closing time (HU-29). What was already paid is subtracted: the first hour, or more for a reservation that was extended and then switched to an open stay (HU-28). What was paid is never refunded.

| Field | Rule |
|---|---|
| `expectedHours` | Optional whole number from 1 to 24: the hours the confirmation dialog showed to the user. If another hour started in the meantime, nothing is charged and the answer is `409 STAY_AMOUNT_CHANGED` with the new amount, so the user confirms again |

In one transaction that locks the reservation (two finish requests at the same moment never create two balances), the API sets the real exit time and changes the reservation to `Finished`, and saves that moment, which the list and the details send as `finishedAt` (#391); from that time its spot is free (#373). If something is still owed, it creates a `balance` payment as `Pending`.

Answer `200`:

```json
{
  "message": "Stay finished successfully",
  "charge": { "endTime": "2026-11-10T01:00:04.290Z", "usedMinutes": 75, "chargedHours": 2, "total": 4000, "paid": 2000, "balance": 2000 }
}
```

With a balance, the account cannot make new reservations until it is paid (`409 PENDING_BALANCE`, see [POST /payments/:reservationId/balance](#post-paymentsreservationidbalance)). Under one hour nothing more is owed.

| HTTP | Code | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | `expectedHours` is not a whole number from 1 to 24 |
| 404 | `RESERVATION_NOT_FOUND` | The reservation does not exist or belongs to another account |
| 409 | `NOT_AN_OPEN_STAY` | The reservation has an exit time |
| 409 | `STAY_NOT_ACTIVE` | The reservation is not `Active` (not paid yet, or already finished, cancelled or expired) |
| 409 | `STAY_NOT_STARTED` | The entry time has not arrived yet |
| 409 | `STAY_AMOUNT_CHANGED` | `expectedHours` does not match the hours charged now. The answer also has `charge` with `usedMinutes`, `chargedHours`, `total`, `paid` and `balance` |

An open stay that is not finished by its provisional exit (24 hours after the entry, or the closing time of the zone, HU-29) is closed by the finalization job, which charges the hours up to then (see [Background jobs](#background-jobs)).

### PATCH /reservations/:id/extend

Extends a paid stay that has not ended (HU-28), in one of two ways:

| Body | What it does |
|---|---|
| `{ "fromEndTime": "…", "newEndTime": "…", "paymentMethod": "card", "cardLastFour": "4242" }` | A later exit time, paid at that moment with the simulated payment. Every started hour of the extra time is charged at the rate of the reservation (20 minutes are 1 hour) |
| `{ "fromEndTime": "…", "openEnded": true }` | Switches the reservation to an open stay, paid when it ends (see [PATCH /reservations/:id/finish](#patch-reservationsidfinish)). In a zone that is not open 24 hours, it ends at the closing time (HU-29) |

| Field | Rule |
|---|---|
| `fromEndTime` | Required date: the exit time the user saw. If it changed in the meantime (for example, another tab extended it), nothing is charged and the answer is `409 RESERVATION_CHANGED` with the current values |
| `newEndTime` | Required unless `openEnded` is sent: a date and time later than the current exit time, at most 24 hours after the entry. In a zone that is not open 24 hours, at most the closing time of the day of the entry, with the hours the zone has now (HU-29) |
| `openEnded` | Optional, only `true`. Send `newEndTime` or `openEnded`, not both |
| `paymentMethod`, `cardLastFour` | Required with `newEndTime`, with the same rules as [POST /payments/:reservationId](#post-paymentsreservationid). The card ending in `0002` is declined |

In one transaction that locks the reservation, the vehicle and the zone (#373), the API checks that the same vehicle has no other reservation in the added time and that no other reservation holds the spot in the added time, with the 10 minutes after it (for an open stay, until its provisional exit time). Then it creates the `extension` payment as `Paid` and saves the new exit time. The reservation keeps the same spot. If the payment is declined, nothing changes.

Answer `200` with a new exit time:

```json
{
  "message": "Stay extended successfully",
  "reservation": { "id": "…", "endTime": "2026-11-10T07:20:00.000Z", "openEnded": false },
  "charge": { "hours": 2, "amount": 4000 }
}
```

Answer `200` when switching to an open stay: `{ "message": "The reservation is now an open stay", "reservation": { "id": "…", "endTime": null, "openEnded": true }, "charge": null }`

| HTTP | Code | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | `fromEndTime` or `newEndTime` is missing or is not a date, `openEnded` is not `true`, or both `newEndTime` and `openEnded` were sent |
| 400 | `EXTENSION_NOT_LATER` | `newEndTime` is not later than the current exit time |
| 400 | `EXTENSION_TOO_LONG` | The stay would last more than 24 hours from the entry |
| 400 | `OUTSIDE_ZONE_HOURS`, `ZONE_CLOSED_THAT_DAY` | In a zone that is not open 24 hours, `newEndTime` is after the closing time of the day of the entry, or the zone no longer opens that day, with the hours it has now (HU-29). Switching to an open stay answers the same when that closing time is not later than the current exit time. The answer also has `hours`. Nothing is charged |
| 400 | `INVALID_PAYMENT_METHOD`, `CARD_DIGITS_REQUIRED` | The payment fields break their rules |
| 402 | `PAYMENT_DECLINED` | The card ends in `0002`. The exit time does not change |
| 404 | `RESERVATION_NOT_FOUND` | The reservation does not exist or belongs to another account |
| 409 | `STAY_NOT_ACTIVE` | The reservation is not `Active` (not paid, or already finished, cancelled or expired) |
| 409 | `ALREADY_OPEN_STAY` | The reservation is already an open stay: it is finished when the user leaves |
| 409 | `EXIT_TIME_PASSED` | The exit time has already passed |
| 409 | `RESERVATION_CHANGED` | `fromEndTime` is not the current exit time. The answer also has `reservation` with the current `endTime` and `openEnded` |
| 409 | `VEHICLE_RESERVATION_OVERLAP` | The vehicle has another reservation in the added time |
| 409 | `SPOT_RESERVED_LATER` | Another reservation holds the spot of the stay in the added time (#373). Nothing is charged. The answer also has `freeUntil`: until when the spot is free, 10 minutes before that reservation starts. It is the `spotFreeUntil` that the list and the detail of the reservations send (#375) |

## Payments

### POST /payments/:reservationId

Pays a `Pending` reservation with the simulated payment. No real transaction is made.

| Field | Rule |
|---|---|
| `paymentMethod` | `card` or `pse` |
| `cardLastFour` | Only for `card`: the last 4 digits, as text. The full card number is never sent |

A card ending in `0002` is always declined, to test the declined payment.

In one transaction, the API creates the initial payment (`type: "initial"`) as `Paid`, changes the reservation to `Active` and removes its payment deadline. The transaction locks the account first and reads it again (#348), then the reservation and then its zone, like an extension, and checks the 15 minutes after that (#373): a new reservation of the zone waits for the payment, and a payment that waited past the 15 minutes is rejected, so two reservations never end up paid on the same spot at the same time. The amount is hours × the rate of the reservation, rounded to 2 decimals. For an open stay it is only the first hour (HU-27): the rest is charged when it ends.

Answer `201`:

```json
{
  "message": "Payment approved",
  "payment": {
    "id": "…",
    "reservationId": "…",
    "amount": 4000,
    "paymentStatus": "Paid",
    "paymentMethod": "card",
    "cardLastFour": "4242",
    "paidAt": "2026-10-26T23:05:00.000Z",
    "type": "initial",
    "created_at": "2026-10-26T23:05:00.000Z"
  }
}
```

| HTTP | Code | When |
|---|---|---|
| 400 | `INVALID_PAYMENT_METHOD` | `paymentMethod` is not `card` or `pse` |
| 400 | `CARD_DIGITS_REQUIRED` | The method is `card` and `cardLastFour` is not 4 digits as text |
| 404 | `RESERVATION_NOT_FOUND` | The reservation does not exist or belongs to another account (#378) |
| 403 | `ACCOUNT_DEACTIVATED` | An administrator deactivated the account while the payment waited for it. Nothing is paid (#348) |
| 403 | `FORBIDDEN_ROLE` | An administrator made the account an administrator while the payment waited for it (#348) |
| 400 | `RESERVATION_EXPIRED` | The 15 minutes to pay have passed. This is checked against the deadline itself, so it also applies during the minute before the background job marks the reservation as `Expired`, and after the zone is locked (#373) |
| 400 | `RESERVATION_NOT_PENDING` | The reservation is not `Pending` (for example, it is already paid) |
| 400 | `PAYMENT_ALREADY_EXISTS` | The reservation already has its initial payment |
| 402 | `PAYMENT_DECLINED` | The card ends in `0002`. The reservation stays `Pending` and can be paid again |

### POST /payments/:reservationId/balance

Pays the balance that a finished open stay still owes (HU-27), with the same simulated payment. While it is not paid, the account cannot make new reservations.

Body: `paymentMethod` and `cardLastFour`, with the same rules as [POST /payments/:reservationId](#post-paymentsreservationid). The card ending in `0002` is declined.

The reservation is locked while it is paid, so two payments of the same balance at the same moment cannot both be approved. The `balance` payment created when the stay ended changes from `Pending` to `Paid`.

Answer `200`:

```json
{
  "message": "Balance paid",
  "payment": { "id": "…", "reservationId": "…", "type": "balance", "amount": "2000.00", "paymentStatus": "Paid", "paymentMethod": "card", "cardLastFour": "4242", "paidAt": "…", "created_at": "…" }
}
```

Here `amount` comes back as text, because it is read from the database.

| HTTP | Code | When |
|---|---|---|
| 400 | `INVALID_PAYMENT_METHOD`, `CARD_DIGITS_REQUIRED` | The payment fields break their rules |
| 404 | `RESERVATION_NOT_FOUND` | The reservation does not exist or belongs to another account (#378) |
| 400 | `NO_PENDING_BALANCE` | The reservation owes nothing, or the balance is already paid |
| 402 | `PAYMENT_DECLINED` | The card ends in `0002`. The balance stays `Pending` |

## Administration

### Time ranges

Some dashboard endpoints accept `?range=`:

| Value | Period |
|---|---|
| `today` (default) | From midnight of today, in Colombia time, until now |
| `week` | From midnight 6 days ago (today and the 6 days before), until now |
| `month` | From midnight 29 days ago (today and the 29 days before), until now |

The ranges do not depend on the time zone of the server.

Any other value answers `400 INVALID_RANGE`.

### GET /admin/dashboard

Summary metrics. Accepts `range`.

Answer `200`:

```json
{
  "metrics": { "activeReservations": 3, "revenue": 12000, "activeZones": 4, "registeredUsers": 12 },
  "range": "today"
}
```

| Metric | Meaning |
|---|---|
| `activeReservations` | `Active` and `Finished` reservations whose time overlaps the range: the ones running and the ones already used, so a stay of 3 days ago counts in `week` and `month` like its payment does in `revenue` (#377). `Pending`, `Cancelled` and `Expired` never count |
| `revenue` | Sum of the `Paid` payments made in the range (0 when there are none) |
| `activeZones` | Active zones right now |
| `registeredUsers` | All the accounts, including deactivated ones |

### GET /admin/dashboard/reservations-by-zone

Reservations of each active zone, including zones with none: the same ones as `activeReservations` of the dashboard, `Active` and `Finished` whose time crosses the range (they start at or before its end and end at or after its start). A `Pending`, `Cancelled` or `Expired` reservation never counts, so with every zone active the counts add up to that metric (#501). Accepts `range`.

Answer `200`: `{ "reservationsByZone": [ { "zoneId": "…", "zoneName": "Centro", "reservationCount": 5 } ], "range": "week" }`

### GET /admin/dashboard/occupancy

Occupied spots of each active zone right now: the ones that are not free now, that is, `totalSlots` minus `availableSlots` (#373), of the types the zone accepts: a spot with a reservation in progress, one that starts in the next 40 minutes or one that ended less than 10 minutes ago (see [Zones](#zones)). `vehicleTypes` has the same count for each type (HU-31). The zones and their free spots are read in one transaction, so they see the same moment.

Answer `200`:

```json
{
  "occupancy": [
    {
      "zoneId": "…",
      "zoneName": "Centro",
      "totalSlots": 42,
      "occupiedSlots": 12,
      "vehicleTypes": [
        { "vehicleType": "car", "totalSlots": 30, "occupiedSlots": 2 },
        { "vehicleType": "motorcycle", "totalSlots": 12, "occupiedSlots": 10 }
      ]
    }
  ]
}
```

### GET /admin/dashboard/payments-status

Payments created in the range, counted by status. Accepts `range`. No payment is ever saved as `Cancelled` (cancelling a paid reservation marks its payments `Refunded`), so `Cancelled` is always 0; the admin panel shows only the other three, with percentages that add up to 100 (#377).

Answer `200`: `{ "paymentStatus": { "Pending": 0, "Paid": 5, "Cancelled": 0, "Refunded": 1 }, "range": "month" }`

### GET /admin/dashboard/recent-payments

The 5 newest payments, each with its reservation, the zone name and the name of the user.

Answer `200`: `{ "recentPayments": [ { …payment, "reservation": { …, "zone": { "name": "Centro" }, "user": { "fullName": "Ana Prueba" } } } ] }`

### GET /admin/dashboard/alerts

Situations that need attention. Today it reports the types of the active zones with no spot free now (#373: the same count as `availableSlots`), one alert for each full type (HU-31): a zone with its motorcycles and its trucks full has two. Each alert brings the zone and the type, not a sentence: the frontend writes the text (#313), for example "La zona "Centro" no tiene cupos libres para motos."

Answer `200`:

```json
{
  "alerts": [
    { "type": "zone_full", "severity": "warning", "zoneId": "…", "zoneName": "Centro", "vehicleType": "motorcycle" }
  ]
}
```

### GET /admin/users

Lists the accounts, newest first, 10 per page, without the password hash.

| Query parameter | Meaning |
|---|---|
| `search` | Optional. Part of the name, email or document number. `%`, `_` and `\` are searched as written (#304) |
| `role` | Optional: `admin`, `zone_admin` or `user` (HU-32). Another value is left out, like another `status` |
| `status` | Optional: `active` or `inactive` |
| `page`, `limit` | Page number (default 1) and accounts per page (default 10, at most 100: a larger value is treated as 100, #194) |

Answer `200`:

```json
{
  "users": [
    {
      "id": "…",
      "fullName": "Ana Prueba",
      "email": "ana.prueba@correo.test",
      "documentNumber": "1234567890",
      "role": "user",
      "isActive": true,
      "isPrimaryAdmin": false,
      "createdAt": "2026-10-20T15:04:05.000Z",
      "reservationCount": 4
    }
  ],
  "summary": { "total": 12, "active": 11, "inactive": 1, "admins": 2 },
  "pagination": { "page": 1, "limit": 10, "total": 12, "totalPages": 2 }
}
```

`summary` always counts all the accounts, whatever the filters.

### GET /admin/users/logs

The 10 latest changes, with the name of the administrator, of the account changed and, since HU-32, of the zone. `action` is `role_changed`, `status_changed`, `request_approved`, `request_rejected`, `zone_admin_added`, `zone_admin_removed`, `zone_photo_removed`, `review_hidden`, or one of the invitations of HU-38 (`zone_admin_invited`, `zone_admin_invitation_accepted`, `zone_admin_invitation_rejected`, `zone_admin_invitation_approved`). In the lines of an invitation that the account accepted or rejected, `admin` is that account. When accepting an invitation of the super admin adds the account, `zone_admin_added` has that super admin as `admin` (the account itself if that super admin was deleted). A line can point only to a zone: then `targetUserId` and `targetUser` are `null`.

Answer `200`:

```json
{
  "logs": [
    {
      "id": "…",
      "adminId": "…",
      "targetUserId": "…",
      "targetZoneId": null,
      "action": "role_changed",
      "details": "Role changed from \"user\" to \"admin\"",
      "created_at": "2026-10-26T23:49:54.000Z",
      "admin": { "fullName": "PARKEA Administrator" },
      "targetUser": { "fullName": "Ana Prueba" },
      "targetZone": null
    }
  ]
}
```

### PATCH /admin/users/:id/role

Grants or removes the administrator role. The change is saved in the log in the same transaction. The role the account already has answers `200` and writes nothing in the log (#304).

An account that still has something open cannot change its role (#348): an `Active` reservation, a `Pending` one whose 15 minutes to pay are still running, or the balance of an open stay waiting for its payment (the same balance that blocks new reservations, HU-27). Otherwise nobody could pay, cancel or finish them: an administrator cannot use the reservations and payments, and a deactivated account cannot sign in. A `Pending` reservation whose 15 minutes ended does not count, even before the job marks it `Expired` (#347).

The request first locks the account of the administrator and the account it changes, in the order of their id, so two administrators who change each other at the same moment wait for each other instead of failing. If the other one deactivated this administrator or removed its role meanwhile, it answers 403 and changes nothing. A reservation or a payment of the account at the same moment waits too, and then the change sees it: a payment that passed its deadline check before the 15 minutes ended is saved first, and the change gets 409.

A zone admin (HU-32) only goes back to `user`: they leave all their zones, which stay as they are (a zone without administrators left belongs to the platform again), and keep their reservations and their balance as a user, so the 409 of #348 does not apply. The log gets one `role_changed` and one `zone_admin_removed` for each zone they leave, with its `targetZoneId`. Nobody becomes a zone admin here: only through an approved request (HU-33) or an accepted invitation (HU-38). To remove a zone admin from one zone only, see [`DELETE /admin/zones/:zoneId/admins/:userId`](#delete-adminzoneszoneidadminsuserid).

| Field | Rule |
|---|---|
| `role` | `admin` or `user` |

Answer `200`: `{ "message": "Role updated successfully" }`

| HTTP | Code | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | `role` is missing or is not `admin` or `user` (`zone_admin` too) |
| 400 | `ZONE_ADMIN_ONLY_TO_USER` | The account is a zone admin and `role` is `admin` (HU-32) |
| 403 | `CANNOT_MODIFY_SELF` | The administrator tries to change their own role |
| 404 | `USER_NOT_FOUND` | The account does not exist |
| 403 | `PRIMARY_ADMIN_PROTECTED` | The account is the primary administrator |
| 409 | `USER_HAS_OPEN_RESERVATIONS` | The account has an `Active` reservation, a `Pending` one whose 15 minutes are still running, or a balance to pay (#348) |
| 400 | `MIN_ONE_ADMIN_REQUIRED` | The change would leave no active administrator |
| 403 | `ACCOUNT_DEACTIVATED` | Another administrator deactivated this one while the request waited (#348) |
| 403 | `FORBIDDEN_ROLE` | Another administrator removed the role of this one while the request waited (#348) |

### PATCH /admin/users/:id/status

Activates or deactivates an account. The change is saved in the log in the same transaction. The status the account already has answers `200` and writes nothing in the log (#304). A deactivated account cannot sign in, and its open session ends on its next request. Its reservations are not touched.

An account cannot be deactivated while it has something open, with the same rule and the same locks as the role change (#348). Activating an account is never blocked.

| Field | Rule |
|---|---|
| `isActive` | `true` or `false`, as a real boolean. Text such as `"true"` and numbers such as `1` are rejected (#194) |

Answer `200`: `{ "message": "Status updated successfully" }`

| HTTP | Code | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | `isActive` is missing or is not true or false |
| 403 | `CANNOT_MODIFY_SELF` | The administrator tries to deactivate their own account |
| 404 | `USER_NOT_FOUND` | The account does not exist |
| 403 | `PRIMARY_ADMIN_PROTECTED` | The account is the primary administrator |
| 409 | `USER_HAS_OPEN_RESERVATIONS` | Deactivating an account with an `Active` reservation, a `Pending` one whose 15 minutes are still running, or a balance to pay (#348) |
| 400 | `MIN_ONE_ADMIN_REQUIRED` | The change would leave no active administrator |
| 403 | `ACCOUNT_DEACTIVATED` | Another administrator deactivated this one while the request waited (#348) |
| 403 | `FORBIDDEN_ROLE` | Another administrator removed the role of this one while the request waited (#348) |

## Parking requests

HU-33: a user asks to register a parking lot, and the super admin approves or rejects it. A zone admin can ask for one more zone. A request object:

```json
{
  "id": "…",
  "userId": "…",
  "name": "Parqueadero La 30",
  "address": "Calle 30 # 8-12, Pereira",
  "latitude": "4.8133000",
  "longitude": "-75.6961000",
  "open24h": false,
  "contactPhone": "3001234567",
  "nit": "900123456-8",
  "description": "Parqueadero cubierto con vigilancia.",
  "status": "Pending",
  "rejectionReason": null,
  "reviewedAt": null,
  "zoneId": null,
  "vehicleTypes": [{ "vehicleType": "car", "totalSlots": 20, "hourlyRate": 3000 }],
  "schedule": [{ "day": 1, "opensAt": "06:00", "closesAt": "20:00" }],
  "hasPhoto": true,
  "created_at": "…",
  "updated_at": "…"
}
```

Like a zone, `vehicleTypes` comes in the order car, motorcycle, bicycle, tricycle, truck, and `schedule` by day (empty when it opens 24 hours).

`hasPhoto` says whether the request carries a photo (HU-35); the photo itself comes only from its own routes, as a file (see [GET /zone-requests/:id/photo](#get-zone-requestsidphoto)). A request keeps its photo only while it is `Pending`: approving moves it to the zone and rejecting removes it, so an answered request has `hasPhoto: false`.

### POST /zone-requests

User session, role `user` or `zone_admin` (#481). The body is the one of [`POST /zones`](#post-zones) (`name`, `address`, `latitude`, `longitude`, `open24h`, `schedule`, `vehicleTypes`, with the same rules and errors), plus:

| Field | Rule |
|---|---|
| `contactPhone` | Optional: the phone of the parking lot, a mobile of 10 digits starting with 3, or `null` or empty |
| `nit` | Optional: the NIT or RUT with its check digit (DIAN), with or without dots, spaces and the hyphen before the check digit. Kept as `900123456-8` |
| `description` | Required, at most 500 characters |
| `photo`, `thumbnail` | Optional, together: the photo of the parking lot and its small version, with the rules of [PUT /zones/:id/photo](#put-zonesidphoto). Missing or `null` is no photo. They are checked after the other fields (HU-35) |

Answer `201`: `{ "message": "Request sent successfully", "request": { … } }`

The account is locked first, so two requests sent at the same moment give one, and it is read again: an account deactivated or with another role while it waited gets 403 and nothing is saved (#348).

| HTTP | Code | When |
|---|---|---|
| 400 | The ones of [`POST /zones`](#post-zones) | A rule of a zone. These are checked first, and their error answers alone, with its own code |
| 400 | `VALIDATION_ERROR` | A wrong `contactPhone` or `nit`, a missing or long `description`, or a word that is not allowed in the name or the description (#281). They come together, with every field in `errors` |
| 400 | `VALIDATION_ERROR` | Then, a wrong `photo` or `thumbnail`, or one without the other, with the errors of [PUT /zones/:id/photo](#put-zonesidphoto) (HU-35) |
| 403 | `ACCOUNT_DEACTIVATED`, `FORBIDDEN_ROLE` | The account was deactivated or changed its role while the request waited |
| 409 | `ZONE_REQUEST_PENDING` | The account already has a `Pending` request, also when two are sent at the same moment (a unique index keeps it) |
| 409 | `ZONE_NAME_TAKEN` | A zone already has that name |
| 413 | `PAYLOAD_TOO_LARGE` | The body is larger than 700 kB (HU-35) |
| 429 | `TOO_MANY_REQUESTS` | 30 tries in the last hour (see [Attempt limits](#attempt-limits)) |

### GET /zone-requests/mine

The requests of the account, newest first, each with its `status` (`Pending`, `Approved` or `Rejected`) and its `rejectionReason`. After a rejection a new one can be sent.

Answer `200`: `{ "requests": [ … ] }`

### GET /zone-requests/:id/photo

User session, role `user` or `zone_admin`, only for the requests of the account (HU-35). The photo of the request, as a file, with its `Content-Type`; `/zone-requests/:id/photo/thumbnail` sends its small version. It is private: it needs the token and answers `Cache-Control: no-store`, so the browser never keeps it, and `Cross-Origin-Resource-Policy: same-origin`. The web asks for it with axios (`responseType: 'blob'`) and shows it as a `data:` address (`FileReader`), which the CSP of the web already allows in `img-src`.

| HTTP | Code | When |
|---|---|---|
| 404 | `PHOTO_NOT_FOUND` | The request has no photo, is of another account, or does not exist (`This request has no photo`) |

### GET /admin/zone-requests

The requests, newest first, each with `reviewedBy` (the super admin who answered it, or `null`) and `user` (`{ id, fullName, email, phone }`). Query: `status` (`Pending`, `Approved` or `Rejected`; another value is left out), `page` and `limit` (at most 100).

Answer `200`: `{ "requests": [ … ], "total": 3, "page": 1, "limit": 20, "pendingCount": 2 }`

### GET /admin/zone-requests/:id/photo

Admin. The photo of a request, and `/admin/zone-requests/:id/photo/thumbnail` its small version (HU-35), like [GET /zone-requests/:id/photo](#get-zone-requestsidphoto) but for any request. A request without a photo answers 404 `PHOTO_NOT_FOUND`.

### POST /admin/zone-requests/:id/approve

In one transaction: the zone with its vehicle types, spots, opening hours and phone; the account as its administrator (`zone_admins`, with the super admin in `added_by`); the role `user` becomes `zone_admin` (a zone admin keeps it and gets one more zone); the request `Approved` with its `zoneId`; and `request_approved` in the change log. HU-35: the photo of the request moves to the zone, as its version 1 with the account of the request in `updated_by`. The vehicles, reservations and sessions of the person are not touched. If one step fails, nothing changes, and the request keeps its photo. Then an email tells the person, with a link to the administrator login.

Answer `200`: `{ "message": "Request approved", "request": { "id": "…", "status": "Approved", "zoneId": "…" } }`

### POST /admin/zone-requests/:id/reject

Body: `{ "reason": "…" }`, 20 to 500 characters without the spaces around, and at least 20 that show something: zero width and control characters (line breaks too) and blank braille do not count for the 20, like in the form (#544). Saves the reason, logs `request_rejected`, removes the photo of the request (HU-35: it is no longer needed, and it can be the reason, because people or plates can be seen in it), and an email sends the reason with a link to "Mi solicitud" (`/parking-request`).

Answer `200`: `{ "message": "Request rejected", "request": { "id": "…", "status": "Rejected", "rejectionReason": "…" } }`

Approving and rejecting lock the two accounts (the super admin and the one who sent the request, in the order of their id, like [`PATCH /admin/users/:id/role`](#patch-adminusersidrole)) and then the request, so two answers at the same moment give one.

| HTTP | Code | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | Reject: no `reason`, not 20 to 500 characters, or fewer than 20 that show something (#544) |
| 403 | `ACCOUNT_DEACTIVATED`, `FORBIDDEN_ROLE` | Another super admin deactivated this one or removed its role while the answer waited (#348) |
| 404 | `ZONE_REQUEST_NOT_FOUND` | The request does not exist |
| 409 | `ZONE_REQUEST_ALREADY_REVIEWED` | The request was already approved or rejected |
| 409 | `ZONE_REQUEST_ACCOUNT_DEACTIVATED` | Approve: the account of the request is deactivated |
| 409 | `ZONE_REQUEST_ACCOUNT_IS_ADMIN` | Approve: the account was made super admin after sending it. Only a user or a zone admin is in `zone_admins`; it can still be rejected |
| 409 | `ZONE_NAME_TAKEN` | Approve: a zone took the name after the request was sent (#304) |

An email that fails only goes to the server log.

## Zone administrator invitations (HU-38)

HU-38 (#494): a zone admin (for their zones) or the super admin invites a registered account by its email, so a person who helps the owner of a parking lot uses their own account instead of the owner's password. The account answers in a user session within 7 days. The invitation of a zone admin then waits for the super admin ("Unirse a {zona}" in "Solicitudes"); the one of the super admin only needs the acceptance. Only invitations to registered accounts are saved, in `zone_admin_invitations`: an email without an account leaves no row (see the [Data dictionary](Data-dictionary#zone_admin_invitations)).

An invitation goes through these statuses:

| Status | Meaning |
|---|---|
| `Pending` | Sent, waiting for the answer of the account. After `expiresAt` (7 days after `createdAt`) it counts as expired |
| `Accepted` | The account accepted the invitation of a zone admin, and it waits for the super admin. It does not expire |
| `Approved` | The account administers the zone: it accepted the invitation of the super admin, or the super admin approved it |
| `Rejected` | The account rejected it, or the super admin rejected joining the zone (then `reviewedBy` and `reviewedAt` say who and when) |
| `Expired` | Saved only when someone tries to answer a `Pending` one past its date, or invites the same account again |

There is no job for the expiry: a `Pending` invitation past its date is left out of every list when it is read, and the row says `Expired` only after a request that changes it. While the API sleeps on the free plan the jobs do not run (see [Deployment](Deployment)).

### POST /my-parking/zones/:id/invitations

Zone admin with an administrator session, only for their zones. Invites an account; the super admin approves it after the account accepts.

| Field | Rule |
|---|---|
| `email` | Required text, a valid email of at most 100 characters, like the sign-up. Spaces around it are removed |

Answer `202`, the same for any email (AC-01):

```json
{ "message": "If the email belongs to an account that can administer this zone, it gets an invitation" }
```

The answer goes out before the invitation is saved, so the answer takes the same time whether the email has an account or not. Then, only for an active account with the role `user` or `zone_admin` that does not administer the zone and has no open invitation (`Pending` or `Accepted`) to it, the invitation is saved with `expires_at` 7 days later, the log gets `zone_admin_invited`, and an email tells the person who invited (the short name of the zone admin, "Laura M.", or "El administrador de PARKEA"), the zone and the day and hour it expires in Colombia time, with a button to "Mis invitaciones" (`/zone-invitations`). An email without an account, a deactivated account, a super admin, an administrator of the zone, or an account with an open invitation to the zone get the same answer, and nothing is saved or sent. A `Pending` invitation past its date gives way to the new one and is then saved as `Expired`. What fails after the answer only goes to the server log.

The work after the answer locks the two accounts in the order of their id and reads them again (#348): an inviter deactivated, without the role, or no longer an administrator of the zone saves nothing. A unique index keeps one open invitation for each zone and account, also with two sent at the same moment.

| HTTP | Code | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | `email` is missing, is not text, is not an email or has more than 100 characters |
| 400 | `ZONE_INVITATION_SELF` | The email is the one of the account that invites (with capitals or spaces too) |
| 403 | `FORBIDDEN_ROLE`, `WRONG_SESSION` | Not a zone admin, or a zone admin with a user session (#481) |
| 404 | `ZONE_NOT_FOUND` | The zone does not exist, or the zone admin does not manage it (HU-32) |
| 429 | `TOO_MANY_REQUESTS` | More than 20 invitations in one hour by the same account (see [Attempt limits](#attempt-limits)) |

### POST /admin/zones/:id/invitations

The super admin, for any zone. The same body, answer, rules and errors as [`POST /my-parking/zones/:id/invitations`](#post-my-parkingzonesidinvitations), but the invitation needs only the acceptance of the account, and a zone that does not exist answers 404 `ZONE_NOT_FOUND`. The 20 invitations of an hour are shared by both routes.

### GET /zone-invitations

User session, role `user` or `zone_admin` (#481). "Mis invitaciones": the invitations of the account that it can still answer (`Pending` before their date) and the ones it accepted that wait for the super admin (`Accepted`), newest first.

Answer `200`:

```json
{
  "invitations": [
    {
      "id": "…",
      "status": "Pending",
      "requiresApproval": true,
      "zone": { "id": "…", "name": "Centro", "address": "Cra. 16 con Calle 32, Dosquebradas" },
      "inviterName": "Laura M.",
      "createdAt": "2026-12-19T01:40:00.000Z",
      "expiresAt": "2026-12-26T01:40:00.000Z",
      "respondedAt": null
    }
  ]
}
```

`requiresApproval` is `false` when the super admin invited. `inviterName` is the short name of the zone admin who invited, or `null` when the super admin invited or that account was deleted. Reading the list never saves `Expired`.

### POST /zone-invitations/:id/accept

User session, role `user` or `zone_admin`. Only the invited account sees its invitation: any other one, or one that does not exist, answers 404.

- The invitation of a zone admin becomes `Accepted` and gives no access yet (AC-03): it goes to "Unirse a una zona".
- The invitation of the super admin is enough (AC-04): in one transaction, a row in `zone_admins` with that super admin in `added_by`, the role `user` becomes `zone_admin` (a zone admin keeps it and gets one more zone), the invitation `Approved`, and `zone_admin_added` in the log. The vehicles, reservations and sessions of the person are not touched.

The log gets `zone_admin_invitation_accepted` with the account that answered as `admin`. The account (and, when it accepts an invitation of the super admin, that super admin) is locked first and read again: if it was deactivated meanwhile it answers 403 `ACCOUNT_DEACTIVATED`, and if it was made super admin, 403 `FORBIDDEN_ROLE`. An account that became a zone admin by accepting another invitation at the same moment keeps going: the answer that waited finds this one answered (409).

Answer `200`: `{ "message": "Invitation accepted", "invitation": { "id": "…", "status": "Accepted" } }` (`"Approved"` when it was of the super admin)

| HTTP | Code | When |
|---|---|---|
| 403 | `ACCOUNT_DEACTIVATED` | The account was deactivated while the answer waited (#348) |
| 403 | `FORBIDDEN_ROLE`, `WRONG_SESSION` | A super admin, or an administrator session (#481) |
| 404 | `ZONE_INVITATION_NOT_FOUND` | It does not exist, or it is of another account |
| 409 | `ZONE_INVITATION_EXPIRED` | It is `Pending` and its date passed: it is saved as `Expired` now. Also an invitation already `Expired` |
| 409 | `ZONE_INVITATION_ALREADY_ANSWERED` | It was already accepted, rejected or approved |

### POST /zone-invitations/:id/reject

The same access, locks and errors as [`POST /zone-invitations/:id/accept`](#post-zone-invitationsidaccept). Saves `Rejected` with `respondedAt`, and the log gets `zone_admin_invitation_rejected` with the account that answered as `admin`. The zone can invite the account again.

Answer `200`: `{ "message": "Invitation rejected", "invitation": { "id": "…", "status": "Rejected" } }`

### GET /admin/zone-invitations

The super admin. "Unirse a una zona" in "Solicitudes": the invitations of zone admins that the account accepted, and the ones a super admin already answered, newest accepted first. The ones of the super admin, the `Pending` ones and the ones the account rejected or let expire never come here.

| Query | Rule |
|---|---|
| `status` | Optional: `Accepted`, `Approved` or `Rejected`. Another value is left out, like in [`GET /admin/zone-requests`](#get-adminzone-requests) |
| `page`, `limit` | Page from 1, and 20 per page by default, at most 100 |

Answer `200`:

```json
{
  "invitations": [
    {
      "id": "…",
      "status": "Accepted",
      "zone": { "id": "…", "name": "Centro" },
      "invitedUser": { "id": "…", "fullName": "Andrés Pérez", "email": "andres@correo.co" },
      "inviter": { "id": "…", "fullName": "Laura Martínez" },
      "reviewer": null,
      "createdAt": "…",
      "respondedAt": "…",
      "reviewedAt": null
    }
  ],
  "total": 1,
  "page": 1,
  "limit": 20,
  "pendingCount": 1
}
```

`pendingCount` counts the `Accepted` ones, whatever the filter. `inviter` and `reviewer` are `null` when that account was deleted.

### POST /admin/zone-invitations/:id/approve

The super admin. Adds the account like accepting an invitation of the super admin does, with this super admin in `added_by`: a row in `zone_admins`, the role `user` becomes `zone_admin`, the invitation `Approved` with `reviewedBy` and `reviewedAt`, and `zone_admin_invitation_approved` and `zone_admin_added` in the log. An account that already administers the zone gets no second row and no second `zone_admin_added`. The invitation goes on if the zone admin who sent it left the zone. No email is sent: the web app shows "Mi parqueadero" once it reads the new role (#482).

Answer `200`: `{ "message": "Invitation approved", "invitation": { "id": "…", "status": "Approved" } }`

### POST /admin/zone-invitations/:id/reject

The super admin. Saves `Rejected` with `reviewedBy` and `reviewedAt` and logs `zone_admin_invitation_rejected`, without a reason. The zone can invite the account again.

Answer `200`: `{ "message": "Invitation rejected", "invitation": { "id": "…", "status": "Rejected" } }`

Approving and rejecting lock the two accounts (the super admin and the invited one, in the order of their id, like [`PATCH /admin/users/:id/role`](#patch-adminusersidrole)) and then the invitation, so two answers at the same moment give one.

| HTTP | Code | When |
|---|---|---|
| 403 | `ACCOUNT_DEACTIVATED`, `FORBIDDEN_ROLE` | Another super admin deactivated this one or removed its role while the answer waited (#348) |
| 404 | `ZONE_INVITATION_NOT_FOUND` | It does not exist, it is of the super admin, or it is not `Accepted` (`Pending`, expired, or rejected by the account) |
| 409 | `ZONE_INVITATION_ALREADY_REVIEWED` | A super admin already approved or rejected it |
| 409 | `ZONE_INVITATION_ACCOUNT_DEACTIVATED` | Approve: the invited account is deactivated. It can still be rejected |
| 409 | `ZONE_INVITATION_ACCOUNT_IS_ADMIN` | Approve: the invited account was made super admin. Only a user or a zone admin is in `zone_admins`; it can still be rejected |

### GET /my-parking/zones/:id/admins

Zone admin with an administrator session, only for their zones. "Administradores" in "Mi parqueadero": the administrators of the zone, oldest first, and the invitations that the account accepted and wait for the super admin, by short name and never with an email (HU-34 AC-05). The `Pending` invitations are seen only by the super admin, so the list never tells a zone admin whether an email has an account.

Answer `200`:

```json
{
  "admins": [{ "id": "…", "name": "Laura M.", "you": true, "since": "2026-12-12T15:00:00.000Z" }],
  "awaitingApproval": [{ "id": "…", "name": "Andrés P.", "acceptedAt": "2026-12-18T15:00:00.000Z" }]
}
```

| HTTP | Code | When |
|---|---|---|
| 403 | `FORBIDDEN_ROLE`, `WRONG_SESSION` | Not a zone admin, or a zone admin with a user session (#481) |
| 404 | `ZONE_NOT_FOUND` | The zone does not exist, or the zone admin does not manage it (HU-32) |

### GET /admin/zones/:id/admins

The super admin, for any zone: the `zone`, its `admins` with their full name and email, and its open invitations (`Pending` before their date and `Accepted`).

Answer `200`:

```json
{
  "zone": { "id": "…", "name": "Centro" },
  "admins": [{ "id": "…", "fullName": "Laura Martínez", "email": "laura@correo.co", "since": "…" }],
  "invitations": [
    {
      "id": "…",
      "status": "Pending",
      "requiresApproval": false,
      "invitedUser": { "id": "…", "fullName": "Sofía Gómez", "email": "sofia@correo.co" },
      "inviter": { "id": "…", "fullName": "PARKEA Administrator" },
      "createdAt": "…",
      "expiresAt": "…",
      "respondedAt": null
    }
  ]
}
```

A zone that does not exist answers 404 `ZONE_NOT_FOUND`.

### DELETE /admin/zones/:zoneId/admins/:userId

The super admin. Removes the account from that zone only (AC-05) and logs `zone_admin_removed`. Its other zones and its role stay, also with no zones left ("Mi parqueadero" then says "No administras ninguna zona en este momento"); [`PATCH /admin/users/:id/role`](#patch-adminusersidrole) is the way back to `user`. A zone without administrators left belongs to the platform again. Both accounts are locked first, in the order of their id, like there.

Answer `200`: `{ "message": "Zone administrator removed" }`

| HTTP | Code | When |
|---|---|---|
| 403 | `ACCOUNT_DEACTIVATED`, `FORBIDDEN_ROLE` | Another super admin deactivated this one or removed its role while the request waited (#348). A zone admin gets `FORBIDDEN_ROLE` too |
| 404 | `ZONE_NOT_FOUND` | The zone does not exist |
| 404 | `ZONE_ADMIN_NOT_FOUND` | The account does not administer that zone |

## Background jobs

They start with the API and run every 60 seconds (the first run is 60 seconds after the API starts):

| Job | File | What it does |
|---|---|---|
| Expiration (HU-26) | `src/jobs/expirar-reservas.job.js` | `Pending` reservations past their payment deadline become `Expired`. Only the status changes: the reservation stopped holding its spot when its 15 minutes ended (#347, #373) |
| Finalization | `src/jobs/finalizar-reservas.job.js` | `Active` reservations past their end time become `Finished`, and save the moment of the run as their `finishedAt` (#391), at most a minute after the end time. Only the status and that date change: the spot is free 10 minutes after the end time, before and after the job runs (#373). A stay that an extension moved while the job waited is left `Active`. An open stay that was not finished by its provisional exit (24 hours after the entry, or the closing time of its zone, HU-29) closes here: the hours up to then are charged, what was already paid is subtracted, and the rest stays as a `Pending` balance (HU-27) |

Each reservation is processed in its own transaction. If the database does not answer, the error is logged and the next run tries again; the API keeps running.

## Error code list

| Code | HTTP | Endpoints |
|---|---|---|
| `EMAIL_ALREADY_REGISTERED` | 409 | Register |
| `DOCUMENT_ALREADY_REGISTERED` | 409 | Register |
| `ROLE_NOT_CONFIGURED` | 500 | Register |
| `INVALID_CREDENTIALS` | 401 | Login, admin login |
| `NOT_ADMIN_ACCOUNT` | 403 | Admin login: an account with the role `user` |
| `USE_ADMIN_LOGIN` | 403 | User login: the super admin (#481) |
| `WRONG_SESSION` | 403 | A route that needs the session of the other login (#481) |
| `EMAIL_NOT_VERIFIED` | 403 | Login, admin login (HU-30) |
| `ACCOUNT_DEACTIVATED` | 403 | Login, admin login, every protected endpoint |
| `TERMS_NOT_ACCEPTED` | 403 | Every protected endpoint, except `GET /users/me` and `POST /users/me/terms` (#376) |
| `TERMS_VERSION_OUTDATED` | 409 | Register, accept the terms (#376) |
| `NO_TOKEN` | 401 | Every protected endpoint |
| `INVALID_TOKEN` | 401 | Every protected endpoint (#378) |
| `FORBIDDEN_ROLE` | 403 | Admin endpoints; vehicles, reservations and payments for an administrator (#316); the panel of a zone admin for any other role (HU-34) |
| `RESET_TOKEN_INVALID` | 400 | Reset password |
| `VERIFICATION_TOKEN_INVALID` | 400 | Verify email (HU-30) |
| `USER_NOT_FOUND` | 404 | Reset password, profile, user management, create reservation |
| `CURRENT_PASSWORD_INCORRECT` | 401 | Change password |
| `PASSWORD_UNCHANGED` | 400 | Change password, reset password (#199) |
| `CANNOT_MODIFY_SELF` | 403 | Change role or status |
| `PRIMARY_ADMIN_PROTECTED` | 403 | Change role or status |
| `MIN_ONE_ADMIN_REQUIRED` | 400 | Change role or status |
| `USER_HAS_OPEN_RESERVATIONS` | 409 | Change role or status (#348) |
| `INVALID_ROLE` | 400 | Change role (the role does not exist in the database) |
| `NAME_NOT_ALLOWED` | 400 | Register, edit profile: the full name has a word that is not allowed (#281) |
| `ZONE_ADMIN_ONLY_TO_USER` | 400 | Change role: a zone admin only goes back to user (HU-32) |
| `INVALID_RANGE` | 400 | Dashboard |
| `VEHICLE_NOT_FOUND` | 404 | Vehicles, create reservation |
| `PLATE_ALREADY_REGISTERED` | 409 | Register vehicle |
| `VEHICLE_LIMIT_REACHED` | 409 | Register vehicle |
| `VEHICLE_HAS_ACTIVE_RESERVATION` | 409 | Delete vehicle |
| `VEHICLE_FIELD_LOCKED` | 400 | Edit vehicle: the type or the brand is not the saved one (#429) |
| `FRAME_SERIAL_ALREADY_REGISTERED` | 409 | Register and edit vehicle (#428) |
| `INVALID_PLATE_FORMAT` | 400 | Register vehicle |
| `ZONE_NOT_FOUND` | 404 | Zones, free spots for some hours, create reservation, the panel of a zone admin (HU-34), upload and remove the photo of a zone (HU-35), invite to a zone, the administrators of a zone and remove one (HU-38) |
| `ZONE_NAME_TAKEN` | 409 | Create and edit zone, send and approve a parking request (HU-33) |
| `ZONE_FIELD_LOCKED` | 400 | Edit zone: a zone admin sent the name, the address or the location (HU-32) |
| `PHOTO_NOT_FOUND` | 404 | See and remove the photo of a zone, see the photo of a parking request: there is none (HU-35) |
| `ZONE_REQUEST_PENDING` | 409 | Send a parking request: the account already has a Pending one (HU-33) |
| `ZONE_REQUEST_NOT_FOUND` | 404 | Approve and reject a parking request (HU-33) |
| `ZONE_REQUEST_ALREADY_REVIEWED` | 409 | Approve and reject a parking request: it was already answered (HU-33) |
| `RESERVATION_NOT_FINISHED` | 409 | Publish a review before the reservation has finished (HU-36) |
| `REVIEW_ALREADY_EXISTS` | 409 | The reservation already has a review (HU-36) |
| `REVIEW_OWN_ZONE` | 403 | A zone administrator tries to review a zone they manage (HU-36) |
| `REVIEW_NOT_FOUND` | 404 | The review does not exist or is unavailable to the administrator (HU-36) |
| `REVIEW_ALREADY_ANSWERED` | 409 | The review already has an administrator reply (HU-36) |
| `REVIEW_ALREADY_HIDDEN` | 409 | The review has already been hidden (HU-36) |
| `ZONE_REQUEST_ACCOUNT_DEACTIVATED` | 409 | Approve a parking request: its account is deactivated (HU-33) |
| `ZONE_REQUEST_ACCOUNT_IS_ADMIN` | 409 | Approve a parking request: its account is a super admin now (HU-33) |
| `ZONE_INVITATION_SELF` | 400 | Invite to a zone: the email is the one of the account that invites (HU-38) |
| `ZONE_INVITATION_NOT_FOUND` | 404 | Accept, reject, approve or reject joining a zone: the invitation does not exist, is of another account, or is not in "Unirse a una zona" (HU-38) |
| `ZONE_INVITATION_EXPIRED` | 409 | Accept or reject an invitation past its 7 days (HU-38) |
| `ZONE_INVITATION_ALREADY_ANSWERED` | 409 | Accept or reject an invitation already answered (HU-38) |
| `ZONE_INVITATION_ALREADY_REVIEWED` | 409 | Approve or reject joining a zone: a super admin already answered it (HU-38) |
| `ZONE_INVITATION_ACCOUNT_DEACTIVATED` | 409 | Approve joining a zone: the invited account is deactivated (HU-38) |
| `ZONE_INVITATION_ACCOUNT_IS_ADMIN` | 409 | Approve joining a zone: the invited account is a super admin now (HU-38) |
| `ZONE_ADMIN_NOT_FOUND` | 404 | Remove an administrator from a zone: the account does not administer it (HU-38) |
| `PQRS_NOT_FOUND` | 404 | Mark a PQRS in review or answer it: it does not exist (HU-37) |
| `PQRS_ALREADY_ANSWERED` | 409 | Mark a PQRS in review or answer it: it was already answered (HU-37) |
| `MISSING_REQUIRED_FIELDS` | 400 | Create and edit zone, free spots for some hours, create reservation, edit profile, reset password |
| `NEGATIVE_VALUE` | 400 | Not used since HU-31: a rate of a type that is not greater than 0 answers `VALIDATION_ERROR` |
| `CAPACITY_BELOW_IN_USE` | 400 | Edit zone |
| `INSUFFICIENT_AVAILABLE_SPOTS` | 400 | Edit zone |
| `INVALID_CAPACITY` | 400 | Not used since HU-31: the spots of a type out of range answer `VALIDATION_ERROR` |
| `INVALID_COORDINATES` | 400 | Create and edit zone |
| `COORDINATES_OUTSIDE_COLOMBIA` | 400 | Create and edit zone |
| `ZONE_INACTIVE` | 409 | Free spots for some hours, create reservation |
| `VEHICLE_TYPE_NOT_ACCEPTED` | 409 | Free spots for some hours, create reservation (HU-31) |
| `INVALID_DATE` | 400 | Free spots for some hours, create reservation |
| `START_TIME_IN_PAST` | 400 | Free spots for some hours, create reservation |
| `END_BEFORE_START` | 400 | Free spots for some hours, create reservation |
| `INVALID_DURATION` | 400 | Free spots for some hours, create reservation |
| `RESERVATION_TOO_FAR_AHEAD` | 400 | Free spots for some hours, create reservation |
| `VEHICLE_RESERVATION_OVERLAP` | 409 | Create reservation, extend stay |
| `NO_SPOTS_AVAILABLE` | 409 | Create reservation |
| `PENDING_BALANCE` | 409 | Create reservation |
| `TOO_MANY_PENDING_RESERVATIONS` | 409 | Create reservation |
| `RESERVATION_NOT_FOUND` | 404 | Reservation details, cancel, finish, extend, pay, pay balance |
| `RESERVATION_ALREADY_STARTED` | 409 | Cancel |
| `RESERVATION_NOT_CANCELLABLE` | 409 | Cancel |
| `NOT_AN_OPEN_STAY` | 409 | Finish stay |
| `STAY_NOT_ACTIVE` | 409 | Finish stay, extend stay |
| `STAY_NOT_STARTED` | 409 | Finish stay |
| `STAY_AMOUNT_CHANGED` | 409 | Finish stay |
| `ALREADY_OPEN_STAY` | 409 | Extend stay |
| `EXIT_TIME_PASSED` | 409 | Extend stay |
| `EXTENSION_NOT_LATER` | 400 | Extend stay |
| `EXTENSION_TOO_LONG` | 400 | Extend stay |
| `RESERVATION_CHANGED` | 409 | Extend stay |
| `SPOT_RESERVED_LATER` | 409 | Extend stay |
| `OUTSIDE_ZONE_HOURS` | 400 | Free spots for some hours, create reservation, extend stay (HU-29) |
| `ZONE_CLOSED_THAT_DAY` | 400 | Free spots for some hours, create reservation, extend stay (HU-29) |
| `RESERVATION_EXPIRED` | 400 | Pay, cancel |
| `INVALID_PAYMENT_METHOD` | 400 | Pay, pay balance, extend stay |
| `CARD_DIGITS_REQUIRED` | 400 | Pay, pay balance, extend stay |
| `RESERVATION_NOT_PENDING` | 400 | Pay |
| `PAYMENT_ALREADY_EXISTS` | 400 | Pay |
| `PAYMENT_DECLINED` | 402 | Pay, pay balance, extend stay |
| `NO_PENDING_BALANCE` | 400 | Pay balance |
| `VALIDATION_ERROR` | 400 | Any endpoint with a body, free spots for some hours, the status filter of my reservations (#378), the search of "Reservas de hoy" (HU-34) |
| `INVALID_JSON` | 400 | Any endpoint |
| `PAYLOAD_TOO_LARGE` | 413 | Any endpoint |
| `UNSUPPORTED_MEDIA_TYPE` | 415 | Any endpoint |
| `TOO_MANY_REQUESTS` | 429 | Register, login, admin login, forgot password, reset password, resend verification, change password, send a parking request (HU-33), upload the photo of a zone (HU-35), publish a review (HU-36), send a PQRS (HU-37), invite to a zone (HU-38) |
| `ROUTE_NOT_FOUND` | 404 | Unknown routes |
| `INTERNAL_ERROR` | 500 | Any endpoint |

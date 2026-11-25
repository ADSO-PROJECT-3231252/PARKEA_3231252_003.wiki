# API reference

The PARKEA backend is a REST API that receives and returns JSON. This page lists every endpoint of the `backend` branch at the end of Sprint 2 (November 9, 2026, version `v0.2`), with its body, its answer and its errors, taken from the routes, validators and controllers in `backend/src`.

## Basics

| Item | Value |
|---|---|
| Local base URL | `http://localhost:3000/api` |
| Hosted base URL | `https://parkea-api-sena-c2bjcbhqg7f3epfz.chilecentral-01.azurewebsites.net/api` |
| Format | JSON (`Content-Type: application/json`). The body can be up to 100 kB |
| Authentication | Header `Authorization: Bearer <token>`, with the token returned by `POST /auth/login` or `POST /auth/login-admin` |
| Token lifetime | 1 hour (`JWT_EXPIRES_IN`) |
| Ids | UUIDs, for example `a0000000-0000-0000-0000-000000000001` |
| Dates | ISO 8601 text, for example `2026-10-27T14:00:00.000Z` |
| Money | Colombian pesos. Values from `DECIMAL` columns, such as `hourlyRate`, come back as text (`"2000.00"`) |

Access levels used below:

| Access | Who can call it |
|---|---|
| Public | Anyone, without a token |
| User | Any signed-in account, with a valid token |
| Owner | A signed-in account, and only for its own data. Data of another account answers as if it did not exist (404), except payments (403) |
| Admin | Only accounts with the administrator role |

On every protected request the API reads the account again from the database, so a role change or a deactivation applies at once, even with a token issued before.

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
| 413 | `PAYLOAD_TOO_LARGE` | The body is larger than 100 kB, or a form has more than 1000 fields |
| 415 | `UNSUPPORTED_MEDIA_TYPE` | The body uses a `Content-Encoding` other than gzip, deflate or br, or an unknown charset |
| 429 | `TOO_MANY_REQUESTS` | Only sign-in, sign-up and password recovery: too many attempts (see [Attempt limits](#attempt-limits)) |
| 500 | `INTERNAL_ERROR` | Unexpected error. The details stay in the server log and never reach the browser |

Errors of every protected endpoint:

| HTTP | Code | When |
|---|---|---|
| 401 | `NO_TOKEN` | There is no `Authorization` header |
| 403 | `INVALID_TOKEN` | The token is not valid or has expired |
| 403 | `ACCOUNT_DEACTIVATED` | The account was deactivated |
| 403 | `FORBIDDEN_ROLE` | The account does not have the role of the endpoint: a user on the admin endpoints, or an administrator on the endpoints of vehicles, reservations and payments (#316) |

When the frontend receives `NO_TOKEN`, `INVALID_TOKEN`, `ACCOUNT_DEACTIVATED` or `FORBIDDEN_ROLE` during a session, it ends the session and opens the sign-in screen with the reason. For `FORBIDDEN_ROLE` (an administrator who lost the role, #178) the screen says "Tus permisos cambiaron. Inicia sesión de nuevo."

### Attempt limits

Sign-in, sign-up and password recovery have attempt limits (#191), so nobody can try passwords or send emails without end. The counts are kept per network (the IP address of the visitor) and, where it says so, per email on that network, so on a shared Wi-Fi (for example the SENA network during the demo) each person has their own tries. The port that some Azure proxies add to the address is ignored.

| Route | Limit | What counts |
|---|---|---|
| `POST /auth/login` and `POST /auth/login-admin` | 10 every 15 minutes per email, and 100 every 15 minutes per network | Only failed sign-ins. A sign-in that works is not counted, and neither is a server error (for example, the database is down). The user and admin sign-ins share the counts |
| `POST /auth/forgot-password` | 5 every 15 minutes per email, and 20 every hour per network | Every request, because each one can send an email |
| `POST /auth/register` | 30 every hour per network | Only the accounts that are created |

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
| POST | [`/auth/register`](#post-authregister) | Public | HU-01 |
| POST | [`/auth/login`](#post-authlogin) | Public | HU-05 |
| POST | [`/auth/login-admin`](#post-authlogin-admin) | Public | HU-06 |
| POST | [`/auth/forgot-password`](#post-authforgot-password) | Public | HU-07 |
| POST | [`/auth/reset-password`](#post-authreset-password) | Public | HU-07 |
| GET | [`/users/me`](#get-usersme) | User | HU-08 |
| PUT | [`/users/me`](#put-usersme) | User | HU-08 |
| PUT | [`/users/me/password`](#put-usersmepassword) | User | HU-08 |
| POST | [`/vehicles`](#post-vehicles) | User | HU-10 |
| GET | [`/vehicles`](#get-vehicles) | User | HU-11 |
| GET | [`/vehicles/:id`](#get-vehiclesid) | Owner | HU-12 |
| PUT | [`/vehicles/:id`](#put-vehiclesid) | Owner | HU-12 |
| PATCH | [`/vehicles/:id/default`](#patch-vehiclesiddefault) | Owner | HU-11 |
| DELETE | [`/vehicles/:id`](#delete-vehiclesid) | Owner | HU-13 |
| GET | [`/zones`](#get-zones) | Public | HU-09, HU-25 |
| GET | [`/zones/all`](#get-zonesall) | Admin | HU-19 |
| GET | [`/zones/:id`](#get-zonesid) | Public | HU-14, HU-21 |
| GET | [`/zones/:id/availability`](#get-zonesidavailability) | Public | HU-14 |
| POST | [`/zones`](#post-zones) | Admin | HU-20 |
| PUT | [`/zones/:id`](#put-zonesid) | Admin | HU-21 |
| PATCH | [`/zones/:id/toggle`](#patch-zonesidtoggle) | Admin | HU-19 |
| POST | [`/reservations`](#post-reservations) | User | HU-14, HU-27 |
| GET | [`/reservations`](#get-reservations) | User | HU-18 |
| GET | [`/reservations/:id`](#get-reservationsid) | Owner | HU-15 |
| PATCH | [`/reservations/:id/cancel`](#patch-reservationsidcancel) | Owner | HU-16 |
| PATCH | [`/reservations/:id/finish`](#patch-reservationsidfinish) | Owner | HU-27 |
| PATCH | [`/reservations/:id/extend`](#patch-reservationsidextend) | Owner | HU-28 |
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

## Health

### GET /health

Confirms that the API is running. It does not check the database.

Answer `200`:

```json
{ "status": "ok", "service": "PARKEA API" }
```

## Authentication

### POST /auth/register

Creates a user account with the `user` role.

| Field | Rule |
|---|---|
| `fullName` | Required text, at most 70 characters |
| `email` | Required, valid email, at most 100 characters |
| `password` | 8 to 20 characters, with an uppercase letter, a number and a special character |
| `confirmPassword` | Equal to `password` |
| `phone` | Required, exactly 10 digits (the frontend removes spaces, dashes, dots and parentheses before sending) |
| `documentType` | `CC`, `TI`, `CE` or `PASSPORT` |
| `documentNumber` | Required, letters and numbers only, at most 15 characters |

Answer `201`:

```json
{
  "message": "Registration complete. Please sign in.",
  "user": { "id": "…", "fullName": "Ana Prueba", "email": "ana.prueba@correo.test" }
}
```

| HTTP | Code | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | A field breaks its rule |
| 409 | `EMAIL_ALREADY_REGISTERED` | The email already has an account |
| 409 | `DOCUMENT_ALREADY_REGISTERED` | The document number already has an account |
| 429 | `TOO_MANY_REQUESTS` | The network already created 30 accounts in the last hour |
| 500 | `ROLE_NOT_CONFIGURED` | The `user` role does not exist: the seeders were not run |

### POST /auth/login

Signs in a user or an administrator.

| Field | Rule |
|---|---|
| `email` | Required, valid email |
| `password` | Required |

Answer `200`:

```json
{
  "message": "Login successful",
  "token": "eyJhbGciOi…",
  "user": { "id": "…", "fullName": "Ana Prueba", "email": "ana.prueba@correo.test", "role": "user" }
}
```

The token carries the account id, the email and the role, and expires in 1 hour.

| HTTP | Code | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | A field is empty or the email has no valid format |
| 401 | `INVALID_CREDENTIALS` | The email does not exist or the password is wrong. The same answer for both, so nobody can find out which emails are registered |
| 403 | `ACCOUNT_DEACTIVATED` | The account is deactivated. It is only checked after a correct password |
| 429 | `TOO_MANY_REQUESTS` | 10 failed sign-ins with this email, or 100 from this network, in the last 15 minutes. Shared with `POST /auth/login-admin` |

### POST /auth/login-admin

Same body and answer as `POST /auth/login`, but only for administrators.

| HTTP | Code | When |
|---|---|---|
| 400, 401, 403, 429 | | The same errors as `POST /auth/login`, with the same attempt count |
| 403 | `NOT_ADMIN_ACCOUNT` | The credentials are correct but the account is not an administrator |

### POST /auth/forgot-password

Sends the password recovery email.

| Field | Rule |
|---|---|
| `email` | Required, valid email |

Answer `200`, the same whether the email has an account or not:

```json
{ "message": "If an account exists for that email, we've sent a recovery link" }
```

When the account exists, the API creates a random token valid for 1 hour, stores only its SHA-256 hash, and emails the link `<FRONTEND_URL>/reset-password?token=<token>`. The email comes from `MAIL_FROM` with the name PARKEA: on the published site that is `no-reply@parkeaweb.me`, sent through Resend (#241); on a computer the emails go to the Mailtrap sandbox. If the email provider fails, the answer is still the same `200`, so the answer never reveals whether the account exists; the error stays in the server log.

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

The token is marked as used, so the link works only once.

| HTTP | Code | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | A field breaks its rule |
| 400 | `RESET_TOKEN_INVALID` | The token does not exist, was already used or expired |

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
    "createdAt": "2026-10-20T15:04:05.000Z"
  }
}
```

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
| 400 | `MISSING_REQUIRED_FIELDS` | Neither `fullName` nor `phone` is sent, or there is no body (#300) |

### PUT /users/me/password

Changes the password.

| Field | Rule |
|---|---|
| `currentPassword` | Required |
| `newPassword` | 8 to 20 characters, with an uppercase letter, a number and a special character |
| `confirmNewPassword` | Equal to `newPassword` |

Answer `200`: `{ "message": "Password updated successfully" }`

| HTTP | Code | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | A field breaks its rule |
| 401 | `CURRENT_PASSWORD_INCORRECT` | The current password is wrong |
| 400 | `PASSWORD_UNCHANGED` | The new password is the same as the current one |

## Vehicles

A vehicle object, as `GET /vehicles` returns it, looks like this:

```json
{
  "id": "…",
  "plate": "ABC123",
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

### POST /vehicles

Registers a vehicle for the signed-in account. The first vehicle of an account becomes its default vehicle. An account can have at most 5 active vehicles; a deleted one does not count (#299). The account is locked while the vehicle is saved, so two vehicles registered at the same moment never leave the account with two default vehicles or none (#192), nor with more than 5 (#299).

| Field | Rule |
|---|---|
| `plate` | Required. Cars and trucks: 3 letters and 3 digits (`ABC123`). Motorcycles: 3 letters, 2 digits and a letter (`ABC12D`). Upper or lower case; it is stored in uppercase |
| `vehicleType` | `car`, `motorcycle` or `truck` |
| `brand` | Required, at most 50 characters |
| `model` | Required, at most 50 characters |
| `color` | Required, at most 30 characters |
| `visualDescription` | Optional, at most 255 characters |

Answer `201`: `{ "message": "Vehicle registered successfully", "vehicle": { … } }`

| HTTP | Code | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | A field breaks its rule |
| 400 | `INVALID_PLATE_FORMAT` | The plate does not match the format of the vehicle type |
| 409 | `PLATE_ALREADY_REGISTERED` | Another vehicle that is not deleted already has the plate, in any account. The answer does not say which account |
| 409 | `VEHICLE_LIMIT_REACHED` | The account already has 5 active vehicles. A deleted vehicle does not count (#299) |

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

Edits a vehicle. The plate cannot be changed: to change it, delete the vehicle and register it again.

Body: `vehicleType`, `brand`, `model`, `color` and `visualDescription`, with the same rules as `POST /vehicles`.

Answer `200`: `{ "message": "Vehicle updated successfully", "vehicle": { … } }`

| HTTP | Code | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | A field breaks its rule |
| 400 | `INVALID_PLATE_FORMAT` | The current plate does not match the format of the new vehicle type |
| 404 | `VEHICLE_NOT_FOUND` | The vehicle does not exist, is deleted or belongs to another account |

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
  "totalSlots": 30,
  "availableSlots": 28,
  "hourlyRate": "2000.00",
  "latitude": "4.8375000",
  "longitude": "-75.6689000",
  "isActive": true
}
```

`availableSlots` is not stored (#373): it is the number of spots free now for the shortest stay, the next 30 minutes. A spot is taken only for the hours of its reservations (see [Spots by time range](#spots-by-time-range)), so a zone with 0 now can still have room for later hours. The status of a spot only says whether it can be reserved: `Available`, or `Disabled` when a lower capacity left it out.

### GET /zones

Lists the active zones, the ones with the most free spots now (in proportion to their capacity) first, and then by name. The free spots of all the zones are counted in one query (#373).

Answer `200`: `{ "zones": [ { … } ] }`

### GET /zones/all

Lists all the zones, active and inactive, sorted by name. Each zone also has `activeReservations`: how many `Pending` or `Active` reservations it has, so the screen can warn before deactivating it; and `spotsInUse`: how many different spots have a `Pending` or `Active` reservation from now on, which is the lowest capacity the zone can have (#373). A spot with several reservations counts once.

Answer `200`: `{ "zones": [ { …, "activeReservations": 2, "spotsInUse": 1 } ] }`

### GET /zones/:id

Returns one zone, active or not, so an administrator can open a deactivated zone to edit it or activate it again.

Answer `200`: `{ "zone": { … } }`

| HTTP | Code | When |
|---|---|---|
| 404 | `ZONE_NOT_FOUND` | The zone does not exist |

### GET /zones/:id/availability

How many spots of the zone are free for some hours (#375), so the reserve screen can say whether there is room before sending. It needs no session, and it takes the same values as [POST /reservations](#post-reservations), as text in the query:

| Query parameter | Rule |
|---|---|
| `startTime` | Required date, in the future and at most 48 hours ahead |
| `endTime` | Required date, after `startTime`. The stay lasts from 30 minutes to 24 hours. Not needed when `openEnded` is `true`, and ignored then, as in the reservation |
| `openEnded` | Optional, `true` or `false`. `true` asks for an open stay |

The times, the zone and its hours are checked like in `POST /reservations`, in the same order and with the same answers. Then it counts the enabled spots that no reservation holds in those hours, with the 10 minutes before and after (see [Spots by time range](#spots-by-time-range)): the spots the reservation could get. An open stay needs its spot until its provisional exit, which is the `endTime` of the answer: 24 hours after the entry, or the closing time of the zone that day. The zone and its free spots are read in one transaction.

Answer `200`:

```json
{
  "zoneId": "…",
  "startTime": "2026-11-23T15:00:00.000Z",
  "endTime": "2026-11-23T17:00:00.000Z",
  "openEnded": false,
  "availableSlots": 3,
  "totalSlots": 10
}
```

It only informs: it holds nothing, so the reservation still decides when it is sent, and answers `NO_SPOTS_AVAILABLE` if the room was taken meanwhile.

| HTTP | Code | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | A value is repeated (`?startTime=a&startTime=b`), or `openEnded` is not `true` or `false` |
| 400 | `MISSING_REQUIRED_FIELDS` | `startTime` is missing, or `endTime` for a stay with an exit time |
| 400 | `INVALID_DATE` | A date is not valid |
| 400 | `START_TIME_IN_PAST` | The start is not in the future |
| 400 | `RESERVATION_TOO_FAR_AHEAD` | The start is more than 48 hours ahead |
| 400 | `END_BEFORE_START` | The end is not after the start |
| 400 | `INVALID_DURATION` | The stay is shorter than 30 minutes or longer than 24 hours |
| 404 | `ZONE_NOT_FOUND` | The zone does not exist |
| 409 | `ZONE_INACTIVE` | The zone is deactivated |
| 400 | `OUTSIDE_ZONE_HOURS`, `ZONE_CLOSED_THAT_DAY` | The stay does not fit the hours of the zone on the day of the entry, or the zone does not open that day (HU-29). The answer also has `hours`, the hours of that day |

The checks of the times are in `backend/src/utils/stayRequest.js`, shared with `POST /reservations`.

### POST /zones

Creates an active zone and one numbered spot for each unit of capacity, in one transaction.

| Field | Rule |
|---|---|
| `name` | Required text, at most 100 characters, not used by another zone |
| `address` | Required text, at most 255 characters |
| `latitude` | Required number from -90 to 90, and inside Colombia: from -4.3 to 13.5 |
| `longitude` | Required number from -180 to 180, and inside Colombia: from -82 to -66.8 |
| `totalSlots` | Required whole number from 1 to 500 |
| `hourlyRate` | Required number from 0 to 99,999,999.99, with at most 2 decimals |

Answer `201`: `{ "message": "Zone created successfully", "zone": { … } }`

| HTTP | Code | When |
|---|---|---|
| 400 | `MISSING_REQUIRED_FIELDS` | A field is missing or a text is empty |
| 400 | `VALIDATION_ERROR` | `name` or `address` is too long, or `hourlyRate` is not a number or has more than 2 decimals (#198) |
| 400 | `INVALID_CAPACITY` | `totalSlots` is not a whole number from 1 to 500 |
| 400 | `NEGATIVE_VALUE` | `hourlyRate` is negative |
| 400 | `INVALID_COORDINATES` | `latitude` or `longitude` is out of range or not a number |
| 400 | `COORDINATES_OUTSIDE_COLOMBIA` | The location is valid but outside Colombia (#232). The rectangle covers the whole country, San Andrés and Leticia included |
| 409 | `ZONE_NAME_TAKEN` | Another zone has the same name, without telling capitals or accents apart. Also when two admins save that name at the same time: the unique index `zones_name_unique` keeps only the first one (#304) |

### PUT /zones/:id

Edits a zone. Send all the fields, with the same rules as `POST /zones`.

When the capacity changes:

- Reducing it disables the spots with the highest numbers that have no `Pending` or `Active` reservation from now on. It cannot go below the spots in use: the spots that do have one (#373).
- Increasing it enables the disabled spots first (lowest numbers first) and then creates new spots after the highest number.
- The zone comes back with its `availableSlots` calculated again, with the new capacity.

A new hourly rate only applies to new reservations: each reservation keeps the rate it was created with.

Answer `200`: `{ "message": "Zone updated successfully", "zone": { … } }`

| HTTP | Code | When |
|---|---|---|
| 400 | | The same validation errors as `POST /zones` |
| 400 | `CAPACITY_BELOW_IN_USE` | The new capacity is lower than the spots in use. The answer also has `spotsInUse` with that number. Nothing changes |
| 400 | `INSUFFICIENT_AVAILABLE_SPOTS` | There are not enough spots without reservations to disable. It is only a safety check: since #373 `CAPACITY_BELOW_IN_USE` already covers this case |
| 404 | `ZONE_NOT_FOUND` | The zone does not exist |
| 409 | `ZONE_NAME_TAKEN` | Another zone has the same name, without telling capitals or accents apart. Also when two admins save that name at the same time: the unique index `zones_name_unique` keeps only the first one (#304) |

### PATCH /zones/:id/toggle

Activates or deactivates a zone. Zones are never deleted. A deactivated zone leaves the public list and accepts no new reservations; its existing reservations stay valid.

| Field | Rule |
|---|---|
| `isActive` | The state wanted: `true` or `false`, as a real boolean (#304) |

The zone gets the state sent, it does not switch to the other one: two admins who deactivate it at the same time both leave it inactive, and sending the state it already has changes nothing.

Answer `200`: `{ "message": "Zone deactivated successfully", "zone": { … } }` (or `activated`)

| HTTP | Code | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | `isActive` is missing or is not true or false |
| 404 | `ZONE_NOT_FOUND` | The zone does not exist |

`GET /zones/:id/spots` was removed in #373: no screen used it, and the `Occupied` status it counted no longer exists. It answers 404 `ROUTE_NOT_FOUND`.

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

Reserves a spot. The API assigns the spot with the lowest number that is free for the hours of the stay (see [Spots by time range](#spots-by-time-range)); the user does not choose it.

| Field | Rule |
|---|---|
| `zoneId` | Required, an active zone |
| `vehicleId` | Required, a vehicle of the signed-in account |
| `startTime` | Required date, in the future and at most 48 hours ahead |
| `endTime` | Required date, after `startTime`. The stay lasts from 30 minutes to 24 hours. Not needed when `openEnded` is `true` |
| `openEnded` | Optional, `true` or `false` (a real boolean, not text). `true` books an **open stay**, without an exit time (HU-27) |

In one transaction, the API creates the reservation as `Pending` on that spot, with a payment deadline (`holdExpiresAt`) 15 minutes from now and the current rate of the zone. Nothing else changes: the spot is taken only for the hours of the reservation (#373).

An account can have at most 2 reservations waiting for payment at the same time (#299). A `Pending` one whose 15 minutes ended does not count, even before the job marks it `Expired`. The account is locked first, so two reservations sent at the same moment never go over the limit.

The transaction first locks the account and then the vehicle (#288). Every request that changes the vehicles of an account takes the locks in that same order, so two requests at the same moment wait for each other instead of failing. Then it locks the zone (#371, #373), the same lock that every reservation and extension of the zone takes. These locks keep two requests from taking the same spot for overlapping hours, booking the same vehicle twice, or booking a vehicle that is being deleted.

An open stay keeps a provisional `endTime` of `startTime` + 24 hours in the database, so the overlap check and the background jobs treat it like any other reservation, but the API answers `endTime: null` until the stay ends. It is confirmed by paying only its first hour (see [POST /payments/:reservationId](#post-paymentsreservationid)), and it is charged when it ends (see [PATCH /reservations/:id/finish](#patch-reservationsidfinish)).

Answer `201`: `{ "message": "Reservation created successfully", "reservation": { …, "openEnded": true, "zone": { … }, "vehicle": { … } } }`. Here `endTime` is the stored value, so for an open stay it is the provisional one.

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
| 409 | `NO_SPOTS_AVAILABLE` | No spot of the zone is free for those hours, with the 10 minutes before and after. Another time can still have one (#373). An open stay needs a spot free until its provisional exit time |

### GET /reservations

Lists the reservations of the signed-in account, newest start first, 10 per page.

| Query parameter | Meaning |
|---|---|
| `status` | Optional: `Pending`, `Active`, `Finished`, `Cancelled`, `Expired`, or `All` (the default) |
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
      "startTime": "2026-10-27T14:00:00.000Z",
      "endTime": "2026-10-27T16:00:00.000Z",
      "holdExpiresAt": null,
      "openEnded": false,
      "openStay": null,
      "zone": { "id": "…", "name": "Centro", "address": "Cra. 16 con Calle 32, Dosquebradas" },
      "vehicle": { "id": "…", "plate": "ABC123", "brand": "Mazda", "model": "2", "color": "Gris" },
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
- `paymentStatus`: the status of the initial payment, or `Pending` when there is none.
- `holdExpiresAt`: until when a `Pending` reservation can be paid or cancelled (15 minutes after it was made, #347). It is `null` once the reservation is paid; an `Expired` one keeps its date.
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

Returns the details of one reservation for the confirmation screen.

Answer `200`:

```json
{
  "reservation": {
    "id": "…",
    "status": "Pending",
    "spotNumber": 3,
    "startTime": "2026-10-27T14:00:00.000Z",
    "endTime": "2026-10-27T16:00:00.000Z",
    "durationHours": 2,
    "holdExpiresAt": "2026-10-26T23:15:00.000Z",
    "openEnded": false,
    "openStay": null,
    "zone": { "id": "…", "name": "Centro", "address": "…", "hourlyRate": "2000.00", "latitude": "4.8375000", "longitude": "-75.6689000" },
    "vehicle": { "id": "…", "plate": "ABC123", "brand": "Mazda", "model": "2", "color": "Gris" },
    "paymentSummary": { "zoneName": "Centro", "spotNumber": 3, "hourlyRate": 2000, "durationHours": 2, "estimatedTotal": 4000, "paidTotal": 0, "extensions": 0 }
  }
}
```

- `paymentSummary.paidTotal` is what was paid: the initial payment and its extensions, also when they were refunded by a cancellation. `extensions` counts the paid extensions (HU-28). `estimatedTotal` is hours × rate.
- For an open stay that has not ended, `endTime` and `durationHours` are `null`, `openStay` has its amounts (the same fields as in [GET /reservations](#get-reservations)), and `paymentSummary` shows the first hour: `durationHours: 1` and `estimatedTotal` = the rate.
- `spotFreeUntil`: the same as in [GET /reservations](#get-reservations) (#375).

| HTTP | Code | When |
|---|---|---|
| 404 | `RESERVATION_NOT_FOUND` | The reservation does not exist or belongs to another account |

### PATCH /reservations/:id/cancel

Cancels a reservation. A `Pending` one (not paid) can be cancelled while its 15 minutes to pay last, even after its start time (#316); an `Active` one (paid) only before its start time. In one transaction that locks the reservation (so two cancellations at the same moment never refund twice), the reservation becomes `Cancelled` and what was paid becomes `Refunded`: the initial payment and any extension paid in advance (simulated: no money moves). From then its hours are free for other reservations (#373). No body.

Answer `200`: `{ "message": "Reservation cancelled successfully" }`

| HTTP | Code | When |
|---|---|---|
| 400 | `RESERVATION_EXPIRED` | The 15 minutes to pay have passed, or the reservation is `Expired`. Nothing changes. Like in the payment, this is checked against the deadline itself, so it also applies during the minute before the background job marks the reservation as `Expired` (#347) |
| 404 | `RESERVATION_NOT_FOUND` | The reservation does not exist or belongs to another account |
| 409 | `RESERVATION_ALREADY_STARTED` | The reservation is paid (`Active`) and its start time has passed |
| 409 | `RESERVATION_NOT_CANCELLABLE` | The reservation is `Finished` or `Cancelled` |

The web app cancels from the reservation confirmation and from the booking history, after a confirmation dialog (HU-16).

### PATCH /reservations/:id/finish

Finishes an open stay when the user leaves (HU-27). The stay is charged every started hour from the entry until now (61 minutes are 2 hours), with a minimum of 1 hour and a maximum of 24. What was already paid is subtracted: the first hour, or more for a reservation that was extended and then switched to an open stay (HU-28). What was paid is never refunded.

| Field | Rule |
|---|---|
| `expectedHours` | Optional whole number from 1 to 24: the hours the confirmation dialog showed to the user. If another hour started in the meantime, nothing is charged and the answer is `409 STAY_AMOUNT_CHANGED` with the new amount, so the user confirms again |

In one transaction that locks the reservation (two finish requests at the same moment never create two balances), the API sets the real exit time and changes the reservation to `Finished`; from that time its spot is free (#373). If something is still owed, it creates a `balance` payment as `Pending`.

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

An open stay that is not finished within 24 hours is closed by the finalization job, which charges 24 hours (see [Background jobs](#background-jobs)).

### PATCH /reservations/:id/extend

Extends a paid stay that has not ended (HU-28), in one of two ways:

| Body | What it does |
|---|---|
| `{ "fromEndTime": "…", "newEndTime": "…", "paymentMethod": "card", "cardLastFour": "4242" }` | A later exit time, paid at that moment with the simulated payment. Every started hour of the extra time is charged at the rate of the reservation (20 minutes are 1 hour) |
| `{ "fromEndTime": "…", "openEnded": true }` | Switches the reservation to an open stay, paid when it ends (see [PATCH /reservations/:id/finish](#patch-reservationsidfinish)) |

| Field | Rule |
|---|---|
| `fromEndTime` | Required date: the exit time the user saw. If it changed in the meantime (for example, another tab extended it), nothing is charged and the answer is `409 RESERVATION_CHANGED` with the current values |
| `newEndTime` | Required unless `openEnded` is sent: a date and time later than the current exit time, at most 24 hours after the entry |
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
| 404 | `RESERVATION_NOT_FOUND` | The reservation does not exist |
| 403 | `RESERVATION_NOT_OWNED` | The reservation belongs to another account |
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
| 404 | `RESERVATION_NOT_FOUND` | The reservation does not exist |
| 403 | `RESERVATION_NOT_OWNED` | The reservation belongs to another account |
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
| `activeReservations` | `Active` reservations whose time overlaps the range |
| `revenue` | Sum of the `Paid` payments made in the range (0 when there are none) |
| `activeZones` | Active zones right now |
| `registeredUsers` | All the accounts, including deactivated ones |

### GET /admin/dashboard/reservations-by-zone

Reservations of each active zone that start inside the range, any status. Accepts `range`.

Answer `200`: `{ "reservationsByZone": [ { "zoneId": "…", "zoneName": "Centro", "reservationCount": 5 } ], "range": "week" }`

### GET /admin/dashboard/occupancy

Occupied spots of each active zone right now: the ones that are not free for the next 30 minutes, that is, `totalSlots` minus `availableSlots` (#373). The zones and their free spots are read in one transaction, so they see the same moment.

Answer `200`: `{ "occupancy": [ { "zoneId": "…", "zoneName": "Centro", "totalSlots": 30, "occupiedSlots": 2 } ] }`

### GET /admin/dashboard/payments-status

Payments created in the range, counted by status. Accepts `range`.

Answer `200`: `{ "paymentStatus": { "Pending": 0, "Paid": 5, "Cancelled": 0, "Refunded": 1 }, "range": "month" }`

### GET /admin/dashboard/recent-payments

The 5 newest payments, each with its reservation, the zone name and the name of the user.

Answer `200`: `{ "recentPayments": [ { …payment, "reservation": { …, "zone": { "name": "Centro" }, "user": { "fullName": "Ana Prueba" } } } ] }`

### GET /admin/dashboard/alerts

Situations that need attention. Today it reports active zones with no spot free now (#373: the same count as `availableSlots`). Each alert brings the zone, not a sentence: the frontend writes the text (#313).

Answer `200`:

```json
{
  "alerts": [
    { "type": "zone_full", "severity": "warning", "zoneId": "…", "zoneName": "Centro" }
  ]
}
```

### GET /admin/users

Lists the accounts, newest first, 10 per page, without the password hash.

| Query parameter | Meaning |
|---|---|
| `search` | Optional. Part of the name, email or document number. `%`, `_` and `\` are searched as written (#304) |
| `role` | Optional: `admin` or `user` |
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

The 10 latest role and status changes, with the name of the administrator and of the account changed.

Answer `200`:

```json
{
  "logs": [
    {
      "id": "…",
      "adminId": "…",
      "targetUserId": "…",
      "action": "role_changed",
      "details": "Role changed from \"user\" to \"admin\"",
      "created_at": "2026-10-26T23:49:54.000Z",
      "admin": { "fullName": "PARKEA Administrator" },
      "targetUser": { "fullName": "Ana Prueba" }
    }
  ]
}
```

### PATCH /admin/users/:id/role

Grants or removes the administrator role. The change is saved in the log in the same transaction. The role the account already has answers `200` and writes nothing in the log (#304).

An account that still has something open cannot change its role (#348): an `Active` reservation, a `Pending` one whose 15 minutes to pay are still running, or the balance of an open stay waiting for its payment (the same balance that blocks new reservations, HU-27). Otherwise nobody could pay, cancel or finish them: an administrator cannot use the reservations and payments, and a deactivated account cannot sign in. A `Pending` reservation whose 15 minutes ended does not count, even before the job marks it `Expired` (#347).

The request first locks the account of the administrator and the account it changes, in the order of their id, so two administrators who change each other at the same moment wait for each other instead of failing. If the other one deactivated this administrator or removed its role meanwhile, it answers 403 and changes nothing. A reservation or a payment of the account at the same moment waits too, and then the change sees it: a payment that passed its deadline check before the 15 minutes ended is saved first, and the change gets 409.

| Field | Rule |
|---|---|
| `role` | `admin` or `user` |

Answer `200`: `{ "message": "Role updated successfully" }`

| HTTP | Code | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | `role` is missing or is not `admin` or `user` |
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

## Background jobs

They start with the API and run every 60 seconds (the first run is 60 seconds after the API starts):

| Job | File | What it does |
|---|---|---|
| Expiration (HU-26) | `src/jobs/expirar-reservas.job.js` | `Pending` reservations past their payment deadline become `Expired`. Only the status changes: the reservation stopped holding its spot when its 15 minutes ended (#347, #373) |
| Finalization | `src/jobs/finalizar-reservas.job.js` | `Active` reservations past their end time become `Finished`. Only the status changes: the spot is free 10 minutes after the end time, before and after the job runs (#373). A stay that an extension moved while the job waited is left `Active`. An open stay that was not finished within 24 hours closes here: 24 hours are charged, what was already paid is subtracted, and the rest stays as a `Pending` balance (HU-27) |

Each reservation is processed in its own transaction. If the database does not answer, the error is logged and the next run tries again; the API keeps running.

## Error code list

| Code | HTTP | Endpoints |
|---|---|---|
| `EMAIL_ALREADY_REGISTERED` | 409 | Register |
| `DOCUMENT_ALREADY_REGISTERED` | 409 | Register |
| `ROLE_NOT_CONFIGURED` | 500 | Register |
| `INVALID_CREDENTIALS` | 401 | Login, admin login |
| `NOT_ADMIN_ACCOUNT` | 403 | Admin login |
| `ACCOUNT_DEACTIVATED` | 403 | Login, admin login, every protected endpoint |
| `NO_TOKEN` | 401 | Every protected endpoint |
| `INVALID_TOKEN` | 403 | Every protected endpoint |
| `FORBIDDEN_ROLE` | 403 | Admin endpoints; vehicles, reservations and payments for an administrator (#316) |
| `RESET_TOKEN_INVALID` | 400 | Reset password |
| `USER_NOT_FOUND` | 404 | Reset password, profile, user management, create reservation |
| `CURRENT_PASSWORD_INCORRECT` | 401 | Change password |
| `PASSWORD_UNCHANGED` | 400 | Change password |
| `CANNOT_MODIFY_SELF` | 403 | Change role or status |
| `PRIMARY_ADMIN_PROTECTED` | 403 | Change role or status |
| `MIN_ONE_ADMIN_REQUIRED` | 400 | Change role or status |
| `USER_HAS_OPEN_RESERVATIONS` | 409 | Change role or status (#348) |
| `INVALID_ROLE` | 400 | Change role (the role does not exist in the database) |
| `INVALID_RANGE` | 400 | Dashboard |
| `VEHICLE_NOT_FOUND` | 404 | Vehicles, create reservation |
| `PLATE_ALREADY_REGISTERED` | 409 | Register vehicle |
| `VEHICLE_LIMIT_REACHED` | 409 | Register vehicle |
| `VEHICLE_HAS_ACTIVE_RESERVATION` | 409 | Delete vehicle |
| `INVALID_PLATE_FORMAT` | 400 | Register and edit vehicle |
| `ZONE_NOT_FOUND` | 404 | Zones, free spots for some hours, create reservation |
| `ZONE_NAME_TAKEN` | 409 | Create and edit zone |
| `MISSING_REQUIRED_FIELDS` | 400 | Create and edit zone, free spots for some hours, create reservation, edit profile, reset password |
| `NEGATIVE_VALUE` | 400 | Create and edit zone |
| `CAPACITY_BELOW_IN_USE` | 400 | Edit zone |
| `INSUFFICIENT_AVAILABLE_SPOTS` | 400 | Edit zone |
| `INVALID_CAPACITY` | 400 | Create and edit zone |
| `INVALID_COORDINATES` | 400 | Create and edit zone |
| `COORDINATES_OUTSIDE_COLOMBIA` | 400 | Create and edit zone |
| `ZONE_INACTIVE` | 409 | Free spots for some hours, create reservation |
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
| `RESERVATION_NOT_OWNED` | 403 | Pay, pay balance |
| `RESERVATION_NOT_PENDING` | 400 | Pay |
| `PAYMENT_ALREADY_EXISTS` | 400 | Pay |
| `PAYMENT_DECLINED` | 402 | Pay, pay balance, extend stay |
| `NO_PENDING_BALANCE` | 400 | Pay balance |
| `VALIDATION_ERROR` | 400 | Any endpoint with a body, free spots for some hours |
| `INVALID_JSON` | 400 | Any endpoint |
| `PAYLOAD_TOO_LARGE` | 413 | Any endpoint |
| `UNSUPPORTED_MEDIA_TYPE` | 415 | Any endpoint |
| `TOO_MANY_REQUESTS` | 429 | Register, login, admin login, forgot password |
| `ROUTE_NOT_FOUND` | 404 | Unknown routes |
| `INTERNAL_ERROR` | 500 | Any endpoint |

# Testing

PARKEA is tested in three ways: automated tests of the API and of the web app, the review of every pull request, and the formal test plan with 70 test cases.

## Automated tests

The backend uses **Jest** and **Supertest**, and the frontend uses **Jest** and **React Testing Library**. Neither needs anything running:

- Backend: `backend/tests/setup.js` points `DATABASE_URL` at a database that is never used and sets its own `JWT_SECRET`, so the tests cannot touch a real database even if `backend/.env` has one. Sequelize only connects on the first query, and no test makes one.
- Frontend: the tests run in `jsdom`, a browser simulated by Jest. `frontend/tests/setup.js` replaces `src/config.js` with a fixed API address, CSS and images are replaced by the files in `tests/mocks/`, and the screen tests replace the calls to the API with fake answers.

Run them inside `backend/` or `frontend/`:

```bash
npm test
```

Each test is listed with ✓ when it passes. On `main` at `v0.5` (December 20, 2026, the end of Sprint 5) there are **5462 tests in 303 files**, and all of them pass:

| Suite | Folder | Command | Tests | Files |
|---|---|---|---|---|
| Backend unit tests | `backend/tests/` | `npm test` | 1918 | 82 |
| Backend integration tests, on MySQL | `backend/tests/integration/` | `npm run test:integration` | 622 | 47 |
| Frontend tests | `frontend/tests/` | `npm test` | 2922 | 174 |

These counts were taken on December 21, 2026 by running the three commands on commit `dbfaf0b`, the one of `v0.5` (#557). At the end of Sprint 3 (`v0.3`) there were 1930 tests in 119 files: 925 backend unit tests in 42 files, 90 integration tests in 13 files and 915 frontend tests in 64 files.

On a slower computer, run `npm test -- --maxWorkers=2` from the `frontend` directory to limit Jest to two workers.

HU-31 (vehicle types per zone, pull requests #418 and #420, merged on November 27) takes them to 1073, 143 and 1069. The tables below are the ones of `v0.3`; the files that each later card adds, up to `v0.5`, are listed under each table.

On December 4, 2026, with the terms and the personal data policy (#376) and the other cards of Sprint 4 merged into `backend` and `frontend`, there are 1184 backend unit tests in 51 files, 163 integration tests in 21 files and 1479 frontend tests in 97 files, and all of them pass.

On December 5, 2026, with the bicycles and motocarros (#428, pull request #458), #378 (pull request #456) and #380 (pull requests #459 and #460) merged, there are 1342 backend unit tests in 58 files, 198 integration tests in 26 files and 1479 frontend tests in 97 files, and all of them pass.

On December 6, 2026, `develop` has `v0.4` (pull request #470), with the offensive words in the name (#281, pull request #454), the brand from a list (#429, pull requests #466 and #468) and the long data with a bigger text (#465, pull request #469). There are 1527 backend unit tests in 62 files, 200 integration tests in 27 files and 1888 frontend tests in 109 files, and all of them pass.

### Backend: 925 unit tests in 42 files in `v0.3`, and the cards after it

#### The server and the database

| File | Tests | What it checks |
|---|---|---|
| `app.test.js` | 16 | `GET /api/health`; an unknown route, a body that is not valid JSON and a body larger than 100 kB; damaged or unsupported request bodies (#258); the validation of the sign-in; protected routes without a valid token |
| `requestErrors.test.js` | 10 | Requests without a body, and an empty update of the profile (#300) |
| `validation.test.js` | 10 | `isTextOrMissing` |
| `transaction.test.js` | 34 | `safeRollback`; a deadlock or another database error inside a transaction, the log of an unexpected error and an error after the commit (#371); the two background jobs go on when one reservation fails (#371) |
| `sqlLogging.test.js` | 2 | In production Sequelize does not write the queries to the log; in development it does (#301) |
| `schemaMigrations.test.js` | 13 | The migrations of the checks, the indexes and the required columns (#372) |
| `primaryAdminSeeder.test.js` | 44 | The seeder of the primary administrator: the credentials it needs, the demo mode and the databases where the demo administrator is never created (#370) |

#### Accounts and sessions

| File | Tests | What it checks |
|---|---|---|
| `emailVerification.test.js` | 30 | HU-30: a new account is not verified and cannot sign in; opening the link of the email; asking for the email again; a recovery link also verifies the account |
| `sessionSecurity.test.js` | 14 | #199: a session stops working when the password changes, in the profile or with the email link; signing in takes the same time whether the email exists or not |
| `passwordReset.test.js` | 6 | Asking for a recovery link (HU-07, #241, #280) |
| `expireLinks.test.js` | 3 | `expireUnusedLinks`: the unused links of an account are found in the transaction and expired by their id, and an account without unused links updates nothing (#502, #546) |
| `mailer.test.js` | 13 | The recovery email (#241) and its PARKEA layout (#280), and the verification email (HU-30) |
| `rateLimit.test.js` | 15 | The limits of the sign-in, the password recovery and the sign-up (#191) |
| `resetPasswordLimit.test.js` | 3 | The limit of the recovery link: 10 failed tries per network every 15 minutes (#301) |
| `changePasswordLimit.test.js` | 5 | The limit of the password change: 5 failed changes per account every 15 minutes (#301) |
| `personRules.test.js` | 70 | `isValidName`, `normalizeName` and `isValidPhone` |
| `personValidation.test.js` | 18 | The full name and the phone of the sign-up and of "Mi perfil" (#312) |
| `userOnlyRoutes.test.js` | 16 | An administrator cannot use the routes of users (#316) |

#### Vehicles

| File | Tests | What it checks |
|---|---|---|
| `vehicles.test.js` | 77 | Registering (HU-10), choosing the default (HU-11), editing (HU-12) and deleting (HU-13) a vehicle |
| `vehicleRules.test.js` | 56 | `isValidVehicleText` and `normalizeVehicleText`: the brand, the model and the color |

#### Zones

| File | Tests | What it checks |
|---|---|---|
| `zona.validation.test.js` | 42 | `validarZona`: the hourly rate and the location inside Colombia; `validarHorario`: the opening hours (HU-29) |
| `zoneHours.test.js` | 42 | HU-29: the day of the week in Colombia, a stay inside the hours of its day, an open stay that ends at the closing time, how far a stay can be extended, and the hours an administrator saves |
| `zoneHoursRoutes.test.js` | 18 | Creating and editing a zone with its opening hours (HU-29), and setting the state of a zone (#304) |
| `zoneAvailability.test.js` | 10 | The free spots of `GET /api/zones`, `GET /api/zones/:id` and the zones of the administrator, and the removed `GET /api/zones/:id/spots` (#373) |
| `zoneAvailabilityByHours.test.js` | 30 | `GET /api/zones/:id/availability`: the free spots for some hours, the times checked like in `POST /api/reservations`, and the zone (#375) |
| `zoneCapacity.test.js` | 7 | Lowering the capacity of a zone, and the free spots of a saved zone (HU-21, #373) |
| `availability.test.js` | 21 | The rules of `services/availability.js` (#373) |

#### Reservations and payments

| File | Tests | What it checks |
|---|---|---|
| `reservationCreate.test.js` | 36 | The data and the times of a new reservation, what it needs and how it is saved (HU-14); an account that an administrator changed while the request waited (#348) |
| `reservationHours.test.js` | 12 | Creating and extending a reservation inside the hours of the zone, and the latest exit time of a stay (HU-29) |
| `stayRequest.test.js` | 23 | `checkStayTimes` (HU-14, #375) and `outsideHoursError` (HU-29) |
| `reservationHold.test.js` | 12 | When a reservation counts as expired, and the deadline to pay in the list (#347) |
| `reservationCancel.test.js` | 19 | When a reservation can be cancelled and cancelling it (HU-16), and the end of the 15 minutes to pay (#347) |
| `reservationFinish.test.js` | 16 | Finishing an open stay: when it can be finished, the amount the user confirmed and the charge (HU-27) |
| `reservationExtend.test.js` | 31 | Extending a stay: when it can be extended, the new exit time, its payment, the spot in the added time and switching to an open stay (HU-28, #373) |
| `reservationSpotFreeUntil.test.js` | 10 | `spotFreeUntil` in the detail and in the list of reservations (#375) |
| `reservationJobs.test.js` | 6 | The expiration job and the finish job, also at the same time as an extension (#373) |
| `reservationModelRate.test.js` | 1 | A reservation must receive its rate instead of being saved with 0 |
| `stayPricing.test.js` | 31 | The charges: every started hour, an open stay (HU-27) up to its closing time (HU-29), what was already paid (HU-28), the first payment (HU-17, #373) and the extensions (HU-28) |
| `payments.test.js` | 35 | The payment method, when a reservation can be paid and paying it (HU-17, HU-26); an account that an administrator changed while the payment waited (#348); the balance of an open stay (HU-27) |

#### Administration

| File | Tests | What it checks |
|---|---|---|
| `adminUsers.test.js` | 44 | Changing the role and the status of an account (HU-23); repeated actions and the search (#304); accounts with open reservations, and two administrators at the same moment (#348) |
| `dashboardRanges.test.js` | 11 | `getRangoFecha`: "Hoy", "Últimos 7 días" and "Últimos 30 días" start at midnight in Colombia |
| `dashboardRoute.test.js` | 16 | The dashboard, its reservations by zone and its payment status use the range of the request (#298); the reservations by zone are the active zones with the `Active` and `Finished` reservations that cross the range (#501); the active reservations are the `Active` and `Finished` ones that cross each range (#377) |
| `dashboardOccupancy.test.js` | 4 | The occupancy and the alerts of the dashboard (HU-22, #373) |

HU-31 adds `zoneVehicleTypeModel.test.js`, `zoneVehicleTypesBody.test.js`, `zoneVehicleTypesSave.test.js`, `zoneVehicleTypesService.test.js`, `vehicleTypeMigrations.test.js`, `reservationSpotVehicleType.test.js` and `demoZonesSeeder.test.js`, and tests of the vehicle types in other files.

#376 (the terms and the personal data policy, pull request #447 and its fix of the limit of conflicts) adds `terms.test.js` (47: the sign-up without the checkbox, with a version that is not the current one, which does not use the limit of conflicts of the network, and with `TI` with and without the authorization of the legal representative; `termsAccepted` of both sign-ins; 403 `TERMS_NOT_ACCEPTED` on routes of users and of administrators, and the answers that come before it; `GET /users/me` and `POST /users/me/terms`). The fake accounts and the sign-ups of 25 other files now have the current version of the terms, so they test what they tested before.

#378 (the startup check, the health check, the log of the errors and the same answers across the API, pull request #456) adds `serverConfig.test.js` (15: `configErrors` with a `JWT_SECRET` that is missing, empty, of 31 characters, made of spaces, the example value, or 16 emojis, which are 32 UTF-16 units but 16 characters; 32 characters that are not ASCII are valid; without `DATABASE_URL`; the example value is still the one of `.env.example`; and `npm start` ending with a message that names the variable), `errorLog.test.js` (8: the sign-up, both sign-ins, both payments and the check of the session answer the same 500 as every route, and the log starts with the method and the path, without the query string or the body; the 500 `ROLE_NOT_CONFIGURED` of the sign-up is logged the same way) and `reservationHistoryFilter.test.js` (11: `GET /reservations` without a status, with `All` and with each of the five statuses, and 400 `VALIDATION_ERROR` without reading the database for an unknown status, one in small letters, an empty one and two statuses). `app.test.js` goes from 16 to 20 tests: the health check answers 503 and logs why when the database does not answer, and an expired token, a token signed with HS512 and one without signature answer 401. `payments.test.js`, `sessionSecurity.test.js`, `terms.test.js` and `transaction.test.js` now expect 401 for a token that is not valid, 404 for the reservation of another account and the method and the path in the log.

#428 (bicycles and motocarros, pull request #458) adds `vehicleBicycles.test.js` (66: the rules of the frame serial; a bicycle registered without a plate and with its visual description, and a second one, since no plate is looked for; a bicycle sent with a plate or without a description, and a serial sent for another type, answer 400 on their field; a repeated serial answers 409 `FRAME_SERIAL_ALREADY_REGISTERED`, also when the unique index stops it; a vehicle cannot become a bicycle or stop being one, checked before the plate; the serial of a bicycle is kept when it is not sent and removed when it is empty), `newVehicleTypesMigration.test.js` (12: the migration that adds `bicycle` and `tricycle` drops the foreign key of the spots, changes the three columns and adds it back; its `down` refuses while a row uses a new type; both can run again after stopping halfway), `vehiclesWithoutPlateMigration.test.js` (10: the plate that can be NULL, the serial with its unique active copy and its two checks; the guards of `up` and `down`, and a run after stopping halfway) and `reservationVehicleWithoutPlate.test.js` (3: the detail and the list of the reservations send the vehicle with its type and its serial, and a bicycle with no plate). `vehicles.test.js` tests the motocarro plate `123ABC`, `plateRules.test.js` its format, `zoneVehicleTypeModel.test.js` the five types, and 6 files that used `bicycle` as a type that does not exist now use `quadricycle`.

#281 (the offensive words in the name, pull request #454) adds `offensiveWords.test.js` (43: a blocked whole word is found in capitals, with accents, in full width, with repeated letters or with numbers for letters, and so are its plurals and feminine forms, while surnames such as Vergara, Rojas, Torres and Reyes are allowed; the sign-up and "Mi perfil" answer 400 `NAME_NOT_ALLOWED` before saving anything; an account whose name is now blocked can still change only its phone).

#429 (the brand from a list, and the type and the brand fixed on an edit, pull request #466) adds `brandRules.test.js` (64: `brandKey`, `findBrand`, `brandByName`, `editDistance` and `suggestBrands`: a brand is compared without capitals, accents, spaces, hyphens or periods; an alias or a misspelling is not its name; the closest names, at most three, a brand one of whose words starts with the text first), `vehicleBrandList.test.js` (42: one list for each type and nothing else, in alphabetical order, without a brand written twice, each name normalized and of 50 characters or less, the spelling of each maker, "Ensamblada (sin marca)" for bicycles, no list for a type that does not exist, and lists that the code cannot change) and `vehicleBrandsApi.test.js` (15: `GET /vehicles/brands` gives the list of each type with its aliases, to a user and to an administrator; 401 without a session, 403 without the terms and 400 on `type`; "brands" is never taken as the id of a vehicle). `vehicles.test.js` now has 125 tests: a brand of each list is registered; a brand in small letters, without its accent, with an alias, misspelled, of another type or of no list answers 400 on `brand` with the closest names, and the limit of 50 characters goes first; an edit saves the model, the color and the description, a different type or brand answers 400 `VEHICLE_FIELD_LOCKED` with its fields, the brand written another way keeps the saved spelling, a brand saved before the list can still be edited, and a vehicle with a reservation is edited without looking for its reservations (HU-31 AC-13), so the 6 tests of a type change with a reservation are gone. `vehicleBicycles.test.js` now has 69: a vehicle cannot become a bicycle or stop being one (`VEHICLE_FIELD_LOCKED`), and the rules of a bicycle follow the saved type.

#489 (the photo of a zone, HU-35) adds `photoUpload.test.js` (46: the type of a file by its first bytes, for a JPEG and the three kinds of WebP, while a PNG, a GIF, an HTML page named `foto.jpg`, an SVG, a WAV and other RIFF files, a WebP cut before its chunk and a JPEG that does not start at the first byte are not photos; exact base64, so a data URL, a line break, spaces, base64url, another character, no padding or padding where it does not go are refused; 400 KB and 40 KB exactly are allowed and one byte more of each is refused with its field; a text much longer than the limit is refused without decoding it; a JPEG photo with a WebP small version; a photo sent as a number, a list, an object or an empty text; the two files always together, also in a parking request, where they are optional), `zonePhotosService.test.js` (2: the version of the photo of each zone, or `null`, with one query that reads no photo, and no query without zones) and `zonePhotoModels.test.js` (2: the photo of a zone and of a request never go into a JSON answer). `app.test.js` now has 28 tests: `PUT /zones/:id/photo` and `POST /zone-requests` read a body of up to 700 kB and then check the session, a larger one answers 413, and the other routes keep the 100 kB. `zoneAvailability.test.js` now has 21: `photoVersion` in `GET /zones`, `GET /zones/all`, `GET /zones/:id` and the toggle of a zone, read with one query after the counts, and no query for a zone that does not exist. `zoneCapacity.test.js`, `zoneHoursRoutes.test.js` and `zoneVehicleTypesSave.test.js` give their zones no photo, so they test what they tested before.

#508 (the version of each release, pull request #539) adds `packageVersion.test.js` (2: the version of `package.json` has the form of a release, such as `0.5.0`, and both places of `package-lock.json` say the same).

#490 (zone reviews, pull request #528) adds 128 unit tests and 21 integration tests with MySQL. The unit tests cover review creation (`zoneReviewCreate.test.js`, 44), administrator replies (`zoneReviewReply.test.js`, 45), moderation (`zoneReviewHide.test.js`, 13), public reviews and author privacy (`zoneReviewList.test.js`, 10), attempt limits (`zoneReviewRateLimit.test.js`, 4), rating statistics (`zoneAvailability.test.js`, 6 more) and the review status in reservation details and history (`reservationSpotVehicleType.test.js`, 6 more).

The 21 tests in `integration/zoneReviews.test.js` cover permissions, concurrent submissions, offensive words disguised with individual or combined invisible characters, Hangul fillers, combining grapheme joiners, variation selectors, control character removal, blank Braille characters, compound emojis, flags, skin tones, administrator replies, hidden reviews, audit log rollback, rating precision and `hasReview`. Rejected replies leave the administrator's only opportunity to reply available.

With #490, the backend passed 1851 unit tests in 78 suites and 443 integration tests in 39 suites.

#502 (sign-ups at the same time, pull request #543) adds `integration/signUps.test.js` (7: 10 new sign-ups held until all of them reach the insert of their verification link, the order that ended in a deadlock (500), answer 201 with one unused link each; 3 rounds of 10 sign-ups at the same time; a sign-up that takes the place of an expired account still expires its old link (HU-30); 10 new sign-ups at the same time as that sign-up, and as a "Reenviar correo"; and 10 "Reenviar correo", and 10 sign-ups that take the place of expired accounts, of accounts next to each other in the `user_id` index of `email_verification_tokens`, with their old links placed so that every new link goes into the gap between two neighbors). `emailVerification.test.js` now has 30 tests: a new account looks for no links, also when it takes the document of another account; a sign-up that takes the place of another account and "Reenviar correo" find the unused links first and expire them by their id; an account whose links were all used gets a new link without expiring anything. With #502, the backend passes 1852 unit tests in 78 files and 450 integration tests in 40 files.

#546 ("¿Olvidaste tu contraseña?" at the same time, pull request #555) adds `integration/passwordRecovery.test.js` (3: 10 accounts next to each other in the `user_id` index of `password_reset_tokens` ask for a link at the same time, each request held until all of them reach the insert of its link: all 10 emails go out, nothing goes to the log, and each account has its old link used and one new unused link with the token of its email; the old link answers 400 `RESET_TOKEN_INVALID` and the new one changes the password; a link that was already used keeps the date it was used) and `expireLinks.test.js` (3: `expireUnusedLinks` finds the unused links of the account in the transaction and expires them by their id, and an account without unused links updates nothing). `passwordReset.test.js` now has 6 tests: the account is locked, then its unused links are found and expired by their id, and then the new one is saved; an account without unused links expires nothing. `holdCreatesUntil` and `neighborIds` move from `signUps.test.js` to `integration/helpers.js`, so both files use them. With #546, the backend passes 1856 unit tests in 79 files and 453 integration tests in 41 files.

#544 (rejection reasons made only of invisible characters, pull request #556) adds `visibleText.test.js` (26: `visibleLength` counts letters, digits, punctuation and the spaces between words, not the ones around; an emoji is one character, and so is each part of a compound emoji without its joiners; 22 characters that show nothing do not count, from the zero width space and the joiners to the control characters, the line break, the tab, the Hangul fillers and the blank braille; a braille cell with a dot and a space without break between words do count) and 12 cases to `integration/zoneRequests.test.js`: 7 reasons that answer 400 `VALIDATION_ERROR` (20 zero width spaces, 20 blank braille characters, 20 Hangul fillers, 19 letters with a control character, joined by zero width joiners or on two lines, and 501 characters received) leave the request `Pending`, with no reason, reviewer, change-log entry or email, and 5 reasons are accepted and saved as they came (letters with zero width spaces between them, on two lines, 500 letters, 500 emojis, and 480 letters with 20 zero width spaces).

#501 ("Reservas por zona", pull request #559) changes the test of `reservations-by-zone` in `dashboardRoute.test.js`, which now checks the `Active` and `Finished` reservations that cross the range, and adds one test to `integration/dashboardActiveReservations.test.js`. With #501, the backend passes 1910 unit tests in 82 files and 500 integration tests in 43 files.

#488 (the history of the acceptances of the terms and version 2.0, pull request #560) adds `integration/termsAcceptances.test.js` (19: the migration on a database of its own with an adult, a person with `TI`, a person who turned 18 and an account without terms copies one row for each account with terms, with the declaration only when it is the same moment; undoing it leaves `users` as it was and doing it again copies the same rows; an existing table stops it; a step that fails halfway and a staging table left by a run that stopped leave nothing behind; the check, the foreign key with Cascade and the index; and, through the API, the sign-up of an adult and of a person with `TI`, a new version that keeps the old one, the copy of an old acceptance that is not in the history, a person who turned 18, accepting again, three acceptances at the same moment that write one row, and an old version that changes nothing). `terms.test.js` now has 53 tests: the account is locked and read again before anything changes, its acceptance goes to the history in the same transaction, an account that already accepted writes nothing, and the last acceptance is copied only when it is missing. `integration/signUps.test.js` (8) checks that a sign-up that takes the place of an expired account deletes its acceptances, and 10 of those sign-ups of accounts next to each other in the index of `terms_acceptances` at the same time answer 201 (with a delete by `user_id` they end in a deadlock), and `schemaRules.test.js` lists the check of the history. With #488, the backend passes 1916 unit tests in 82 files and 520 integration tests in 44 files.

#494 (HU-38, invitations to administer a zone, pull request #568) adds two integration files and 2 unit tests to `mailer.test.js` (16 in total: the invitation email says who invited, the zone and the date it ends in Colombia time, with one period after it). `integration/zoneAdminInvitations.test.js` (70) covers, through the API: the same 202 answer for an email with an account, without one, deactivated, a super admin or already an administrator of the zone; inviting oneself; the limit of 20 every hour per account; one open invitation per zone and account; "Mis invitaciones", accept and reject, an invitation of another account, an expired one that is saved `Expired` only when someone answers it, and one already answered; the approval of the super admin and its rejection, with a deactivated account or a super admin by then; the lists of the zone administrator and of the super admin, with the short name and the full email; removing an administrator from one zone; the change log of each step; the inviter that loses the zone; and answers at the same time (accept and reject, two approvals, an approval and "Cambiar rol"), with the accounts locked in the order of their id (#348, #483). `integration/zoneAdminInvitationsMigration.test.js` (14) runs the two migrations on a database of their own: up, down and up again with the same `SHOW CREATE TABLE`, the checks, the unique index of the open invitations, a step that fails halfway, a staging table left by a run that stopped, and the `down` of the actions that refuses while a log line uses them. With #494, the backend passes 1918 unit tests in 82 files and 604 integration tests in 46 files.

#498 (deleting the data of an account on request, pull request #573) adds `integration/accountDeletion.test.js` (18): after the deletion, the data of the person (email, name, document, phone, plates, serial, review, PQRS and parking request) appear in no text column of the database, while the reservations, the payments without the last digits of the card, the terms in `terms_acceptances` and the change log stay; the line of a rejected parking request keeps only `Request rejected`; an invitation the account sent stays without `invited_by`; the dashboard keeps its numbers; the account can no longer sign in or use its session; running it twice changes nothing; without `--confirm` nothing is saved; an administrator, a zone administrator, a user that still has a row of a zone, an open reservation, a balance to pay, the primary administrator and an email without an account are refused and nothing changes; and the script itself (its usage, a run without `--confirm`, one with it, and a refusal that ends with code 1). With #498, the backend passes 1918 unit tests in 82 files and 622 integration tests in 47 files.

### Frontend: 915 tests in 64 files in `v0.3`, and the cards after it

#### Accounts, sessions and errors

| File | Tests | What it checks |
|---|---|---|
| `Login.test.js` | 5 | The sign-in screen: wrong credentials, empty fields, and an account that is not verified, with "Reenviar correo" (HU-30) |
| `emailVerification.test.js` | 12 | HU-30: opening the link of the email, "Revisa tu correo" after signing up, and asking for a new link |
| `accountForms.test.js` | 7 | Autocomplete and required fields of the account forms (#310) |
| `personForms.test.js` | 13 | The full name and the phone of the sign-up and of "Mi perfil" (#312) |
| `personRules.test.js` | 71 | `isValidName`, `normalizeName`, `isValidPhone` and the messages of the forms |
| `validators.test.js` | 46 | `isValidEmail`, `isValidPlate` for each vehicle type, `normalizePhone`, `isNotEmpty` and `isValidPassword` |
| `Profile.test.js` | 3 | Changing the password keeps the session with the new token of the answer (#199) |
| `ResetPassword.test.js` | 1 | The same password as the current one shows the error on the field and keeps the form (#199) |
| `guestRoutes.test.js` | 12 | Sign-in, sign-up, administrator sign-in and password recovery: a visitor opens them, and a signed-in account goes to its home |
| `roleRoutes.test.js` | 21 | The screens of users, the list of zones and the screens of administrators, for each role (#316) |
| `expiredSessionReturn.test.js` | 22 | After signing in again, the person goes back to the screen it was on (#307) |
| `crossTabLogout.test.js` | 5 | A sign-out or a sign-in in another tab |
| `errorMessages.test.js` | 19 | `translateError` gives the Spanish message of each code, and the generic one for unknown, empty and null codes |
| `errorBoundary.test.js` | 9 | The error screen (#315) |
| `pageLoad.test.js` | 2 | A page whose file cannot be downloaded (#200) |
| `server.test.js` | 16 | The server of the website and its Content-Security-Policy (#302) |

#### The homes

| File | Tests | What it checks |
|---|---|---|
| `Home.test.js` | 27 | The reservation card of the home (#306), which updates itself while the page is open (#347), and the motion of the three homes (#330) |
| `homeReservation.test.js` | 24 | The reservation shown on the home (#306), and a `Pending` one whose 15 minutes to pay ended (#347) |
| `homeStayDates.test.js` | 6 | The dates of a stay that ends on another day, in Colombia time (#357) |
| `HomeZoneNames.test.js` | 5 | Long zone names on the home (#309) |
| `homeMotion.test.js` | 3 | The motion of the home (#330) |
| `Reveal.test.js` | 7 | `Reveal` (#330) |
| `DecorativeImage.test.js` | 7 | The decorative images that phones do not download (#337) |

#### Vehicles

| File | Tests | What it checks |
|---|---|---|
| `vehicleForms.test.js` | 49 | The brand, the model and the color when a vehicle is registered and edited (#234) |
| `vehicleRules.test.js` | 58 | `isValidVehicleText`, `normalizeVehicleText` and the message of the rule |
| `VehicleList.test.js` | 7 | A vehicle that no longer exists, and the focus after deleting one (#361) |
| `vehicleLimit.test.js` | 1 | A sixth vehicle shows the message of the limit and the form stays open (#299) |

#### Zones

| File | Tests | What it checks |
|---|---|---|
| `zoneForm.test.js` | 58 | The rules of the zone form, `buildZonePayload`, `mapZoneApiError`, `parseCoordinatePair` and `zoneToForm`; the coordinate errors after editing a zone (#308); the opening hours (HU-29) |
| `zoneSchedule.test.js` | 11 | Choosing the hours of a zone, and the custom schedule (HU-29) |
| `zoneHours.test.js` | 30 | The helpers of `zoneHours.js` (HU-29) |
| `editZoneSpotsInUse.test.js` | 5 | "Editar zona" counts the spots in use, not the reservations (#375) |
| `zoneStatusRequest.test.js` | 8 | Setting the state of a zone from "Gestión de zonas" and from "Editar zona" (#304) |
| `zoneSearch.test.js` | 24 | Searching zones without accents (#182), and the result of the search announced to screen readers (#331) |
| `normalizeText.test.js` | 10 | `normalizeText`: a search for "simon" finds "Av. Simón Bolívar" |
| `clearSearch.test.js` | 4 | Clearing the searches and the filters of "Zonas", "Gestión de zonas" and "Gestión de usuarios" (#311) |
| `zonePin.test.js` | 23 | `escapeHtml` and `buildPinHtml`: the pins of the map |
| `zoneFullNow.test.js` | 9 | A zone with no room now can still be reserved, from the list, from the map and on the reserve screen (#375) |
| `LocationPicker.test.js` | 1 | The minimum zoom of the map to choose where a zone is |

#### Reservations and payments

| File | Tests | What it checks |
|---|---|---|
| `reserveHours.test.js` | 11 | The reserve screen and the hours of the zone (HU-29), and the link of the banner to "Mis reservas" (HU-27, #299) |
| `reserveSpotsForHours.test.js` | 19 | The free spots for the chosen hours on the reserve screen (#375) |
| `spotsForHoursRequest.test.js` | 3 | The request of the free spots for some hours (#375) |
| `stayLimits.test.js` | 24 | Extending a stay up to the closing time, an open stay that is never counted past it (HU-29), and extending a stay until the next reservation of its spot (#373, #375) |
| `stayDates.test.js` | 16 | A stay that ends on another day, in Colombia time (#357) |
| `extendSpotFreeUntil.test.js` | 7 | The extend dialog with `spotFreeUntil` (#375) |
| `extendSpotReserved.test.js` | 11 | An extension or a switch to an open stay when the spot has a later reservation (#375) |
| `CancelReservationDialog.test.js` | 6 | Cancelling a reservation whose 15 minutes to pay ended (#347) |
| `ReservationConfirmation.test.js` | 9 | The reservation screen when the 15 minutes to pay end (#347), and the focus when the countdown ends (#361) |
| `Reservations.test.js` | 22 | "Mis reservas" when the 15 minutes to pay end (#347), the focus (#361) and the status filter in the URL (#307) |
| `reservationStatus.test.js` | 32 | `canCancelReservation` (HU-16, #316) and `nextReservationChange`, with the end of the 15 minutes to pay (#347) |
| `paymentStatus.test.js` | 9 | `paymentLabelOf` and the payment status in "Mis reservas" (HU-18, #349) |

#### Administration

| File | Tests | What it checks |
|---|---|---|
| `AdminPanel.test.js` | 21 | "Reservas por zona", "Pagos recientes", "Estado de pagos" and "Ocupación por zona" (#309), and the alerts of the panel (#313); the range under "Reservas activas" and the three bars of "Estado de pagos", whose percentages add up to 100 (#377) |
| `zoneChart.test.js` | 48 | The height of the chart, and the zone names cut to fit, never in the middle of a letter, with their tooltip |
| `ZoneAxisTick.test.js` | 9 | The zone names of the axis of the chart, measured in the browser so they fit |
| `adminUsersOpenReservations.test.js` | 2 | An account with open reservations in "Usuarios" (#348) |

#### Accessibility and shared parts

| File | Tests | What it checks |
|---|---|---|
| `skipLink.test.js` | 4 | The "Saltar al contenido" link (#311) |
| `bodyScrollLock.test.js` | 5 | The page behind a dialog does not scroll (#311) |
| `focusKept.test.js` | 3 | The focus stays while a form waits for the API (#311) |
| `formErrorFocus.test.js` | 4 | The focus when a form gets an error from the API (#311) |
| `listFocus.test.js` | 5 | The focus when the page of a list changes (#311) |
| `errorStateHeading.test.js` | 3 | The heading of the screens that fail to load (#311) |
| `switchSize.test.js` | 2 | The size of the on and off switches (#311) |
| `userMenu.test.js` | 4 | The name of the user menu button (#311) |
| `ConfirmDialog.test.js` | 3 | `ConfirmDialog` while it confirms (#361) |
| `tailwindClasses.test.js` | 1 | No Tailwind variant is glued to the class before it (#310) |

HU-31 adds `zoneTypesHelpers.test.js`, `vehicleTypes.test.js`, `vehicleTypeFields.test.js`, `zoneFormTypesCreate.test.js`, `zoneFormTypesEdit.test.js`, `zoneFormTypesHook.test.js`, `adminZonesTypes.test.js`, `zoneTypeSpots.test.js`, `zonesTypeFilter.test.js`, `homeZoneTypes.test.js`, `reserveVehicleTypes.test.js`, `paySpotType.test.js` and `editVehicleType.test.js`, and tests of the vehicle types in other files.

#385 (the server that does not answer, pull request #425) adds `slowServer.test.js` (13: the 60-second timeout and the notice after 10 seconds), `slowServerApp.test.js` (2: the whole app shows the notice, and opening it wakes the API up), `noResponse.test.js` (10: the three screens that send an email and the confirmation link) and `loadErrors.test.js` (56: the 13 screens that load data, with no connection, a 503 page of the hosting and an error of the API). It also changes tests in `errorMessages.test.js`, `zoneForm.test.js`, `reserveHours.test.js`, `reserveSpotsForHours.test.js`, `zoneFormTypesEdit.test.js` and `reserveVehicleTypes.test.js`.

#377 (the dashboard, pull request #439) adds `percentages.test.js` (8: whole percentages that always add up to 100) and `adminPanelRefresh.test.js` (10: the refresh every 5 seconds skips a round while the tab is hidden or a request has not answered, asks at once when the tab is shown again, the numbers or the error of a range left behind never show under the selected one, a new range shows its sections loading, and nothing more is asked after leaving the panel).

#431 (the accessibility panel) adds `a11yStyles.test.js` (11: the rules of `index.css`, read with PostCSS because jsdom does not apply the CSS), `a11yInit.test.js` (17: `public/a11y-init.js` gives the same classes as `applyA11yPrefs`), `a11yPrefs.test.js` (35: reading, saving and applying the options, also when another tab changes them), `accessibilityPanel.test.js` (22: the button on every page and the panel with the keyboard), `a11yMotion.test.js` (6: the chart and the map stop moving) and `a11yLayout.test.js` (5: the header and the boxes that grow with a bigger text).

#376 (the terms and the personal data policy, pull request #448) adds `terms.test.js` (31: the page `/terminos` and the link of the footer; the sign-up with and without the checkboxes, with `TI`, changing the document, the errors of the API on each checkbox and an old version; the screen to accept the terms for an account that did not accept them, for a session saved before the terms and when the API does not answer; accepting, with `TI`, with errors and with a late answer after another account signed in; signing out; `api.js` with `TERMS_NOT_ACCEPTED`, with and without a session). `guestRoutes.test.js` and `roleRoutes.test.js` save their accounts with `termsAccepted: true`, as accounts that already accepted.

#412 (the buttons that wait for the API) adds `busyButtonFocus.test.js` (11: "Registrar vehículo", "Guardar cambios" of a vehicle, "Guardar zona", "Guardar cambios" of a zone with its status button, "Reservar cupo", "Mi perfil", "Enviar nuevo enlace", "Reenviar correo" and "Marcar como predeterminado": while the request waits, the button is `aria-disabled` and not `disabled`, keeps the focus and a second Enter sends nothing; afterwards the focus is on the button, the error, the message or the badge "Predeterminado", or on the heading when the vehicle is not on screen or the list fails to load). `paySpotType.test.js` and `extendSpotReserved.test.js` check `aria-disabled` on "Confirmar pago", and the test of the time that runs out checks that the button keeps the focus.

#428 (bicycles and motocarros, pull request #462) adds `frameSerialRules.test.js` (24: the plate of a motocarro and the rules of the frame serial, the same as the backend), `registerBicycle.test.js` (21: the select with each type and its help; a bicycle without a plate field, with its serial and its required description; what is sent, with and without a serial; a wrong serial and the focus; the 409 of a repeated serial; changing the type clears the plate or the serial; a motocarro with `123ABC`), `editBicycle.test.js` (18: a bicycle can only stay a bicycle and the other types are never offered it; "Sin placa" without the note of the plate; the serial changed, kept and removed; the required description; the 409), `vehicleListBicycle.test.js` (13: the frame reference in a box without the Colombian stripe, or "Sin referencia", inside its box with a bigger text; the names of the buttons and the delete dialog) and `plateText.test.js` (9: "Sin placa" in normal text and the plate in the font of the plates). `vehicleTypes.test.js` now has 25 tests (the five types, their help, the select and the motocarro icon). The reserve screen, the confirmation, the payment and My reservations test a bicycle with no plate and its icon, and the zone filter, a new zone and the dashboard test bicycles and motocarros. 15 files that expected "Camión" now expect "Vehículo pesado", and lists of three types now have five.

#429 (the brand from a list, pull request #468) adds `brandRules.test.js` (94: the same cases as the backend, so the form and the API take and suggest the same brands, and `matchBrands`, the brands the field shows while typing), `brandMessages.test.js` (44: the example, the help and the message of a brand not found for each type, the names joined with "o", or "u" before a name that starts with the sound "o", the closest names, and `checkBrand` when a form is sent), `brandCombobox.test.js` (60: the combobox of ARIA 1.2, not a `<datalist>`, disabled until a type is chosen; the list of the type, its help and its example; typing filters by the start of a word or of an alias, ignoring capitals and accents; the arrows, Enter, Escape and Tab; the mouse and the arrow button; the error read instead of the help; the message for screen readers; the closest names when none starts like the text; "Reintentar" when the list does not arrive), `useVehicleBrands.test.js` (15: each list is asked once, a request is cancelled when the type changes, and a failed list is asked again only with the retry) and `vehicleBrandsRequest.test.js` (2: the request of `GET /vehicles/brands`). `vehicleForms.test.js` now has 79 tests: the brand typed or chosen is sent as the list writes it, a text that was not chosen gets the closest names, the errors of a list that is loading or failed, another type empties the brand, and a vehicle is registered with the keyboard alone; "Editar vehículo" checks only the model and the color, and the example of the model is its description. `editVehicleType.test.js` shows the type and the brand as data, like the plate, with the note under the brand, and the answer `VEHICLE_FIELD_LOCKED`; `editBicycle.test.js` (14), `vehicleFormFocus.test.js` (21), `VehicleList.test.js` (the data of a card one under the other below 360 px), `errorMessages.test.js` (20) and `vehicleRules.test.js` (59, the example of the model) changed with it.

#465 (the icon of the accessibility button and the long data with a bigger text, pull request #469) adds `vehicleCardLargeText.test.js` (4: the hooks of the rules of large text on a card of "Mis vehículos" and on its tag, its circle and its buttons below 360 px, and the brand and the model kept whole in the delete dialog), and tests in `accessibilityPanel.test.js` (the figure of a person), `a11yStyles.test.js` (6: the columns of the cards of "Mis vehículos" and "Mis reservas", the words kept whole, the buttons and the tag of a vehicle card and the types of a zone below 15rem; and the rule of 26rem is now of 32rem), `Reservations.test.js`, `ReservationConfirmation.test.js` (2), `paySpotType.test.js` (2), `editVehicleType.test.js`, `Profile.test.js`, `adminZonesTypes.test.js` (2), `zoneTypeSpots.test.js` (2) and `adminUsersOpenReservations.test.js`. `vehicleListBicycle.test.js` now checks the sentence of the delete dialog as a screen reader hears it.

#484 ("Registrar mi parqueadero", HU-33) adds `zoneRequestRules.test.js` (48: the check digit of a NIT with the same cases as the backend; the phone of a parking lot in the zone form, optional and of 10 digits starting with 3, and never checked or sent by a form without it; a name with a word that is not allowed told apart from a long name; a new request with the phone of the account, or with the data of the rejected one; the rules and the body of a request; each error of the API under its field, or one message on top; the three statuses), `zoneFormPhoneField.test.js` (2: a form without the phone does not show it, and a form with it shows it, optional, after the address), `parkingRequest.test.js` (22: the first request opens the form, and the NIT keeps the full keyboard for its dots and hyphen; the phone starts with the one of the account and can be changed or deleted, also a phone saved before the rule of 10 digits; a request is sent once and "Mi solicitud" shows it Pending, with the focus on its title; the day it was sent is the day of Colombia, also when the dates of the computer read as UTC; the errors of the form and of the API under their fields, with the focus on the first; a taken name, too many tries and a request sent from another tab; the list that cannot be read, also right after sending, when the screen still says that the request was sent; each status, the reason of a rejection, sending again with its data, "Cancelar", and the link to "Mi parqueadero" only while the account is a zone administrator), `parkingRequestMenu.test.js` (4: the link in the account menu of a user session, after "Mis vehículos", and not in an administrator session) and `reserveSpotPhone.test.js` (11: the phone of the parking lot in "Reservar cupo" with its link to call it, its label and number wrapping together beside the icon, nothing without a phone, a phone that is not of 10 digits without a link, and `formatPhone` and `phoneHref`). `sessionRoutes.test.js` opens `/parking-request` like the other screens of a user.

#500 (the limit of 5 vehicles in "Reservar cupo", pull request #514) adds 4 tests to `reserveVehicleTypes.test.js`: when none of the vehicles fits the zone, with 4 vehicles it still offers "Registrar un vehículo"; with 5 and with 6 it shows "Tienes el máximo de 5 vehículos. Elimina uno para registrar otro." and a link to "Mis vehículos", described by that notice, instead of the link to the form; and with 5, "Mis vehículos" opens the list and not the vehicle form.

#507 (only the header logo that is shown is downloaded, pull request #519) adds `headerLogo.test.js` (6: for a visitor, the super admin and a zone administrator in an administrator session, one logo inside a `<picture>` whose `<source>` has `media="(min-width: 400px)"`, so below 400 px only `logo-mark.webp` is downloaded and from 400 px only `logo.webp`; the classes of the `<img>` change at that same width; no logo while the saved session is read, so a user session does not first ask for the logo of a visitor; a user session keeps its single full logo, without a `<picture>`).

#487 ("Mi parqueadero", HU-34, pull request #525) adds `myParkingList.test.js` (6: the zones of the zone administrator, each a link to its page with its status, its address, its hours and its free spots now; the types in the order of every screen and the ones turned off; one zone opens directly; no zones; a failed reading and its retry), `myParkingZone.test.js` (21: the zone with its status, its hours and the phone of the parking lot as a link to call it, "Sin teléfono del parqueadero", and a phone that is not of 10 digits without a link; the summary of today and the spots of each type with their state in words; "Editar zona"; the link back to the list only with several zones; the confirmation of the zone just saved; an inactive zone; "Actualizar", also when it fails; turning the zone on or off with the dialog of "Gestión de zonas"; a zone of someone else or that is not in their list is not found), `todayReservations.test.js` (13: each reservation with its state, its hours, the vehicle, its spot and the client, never a document or an email; the phone of the client as a link to call it, without a phone, and not of 10 digits; the search when the person stops typing, of up to 30 characters, with what it found or that it found nothing; the answer of an older search is cancelled; clearing the search keeps the focus in it; a failed reading and its retry), `myParkingEditZone.test.js` (11: "Editar zona" of a zone administrator shows the name, the address and the location without fields, and sends the hours, the types and the phone, or null to remove it, never the name, the address or the location; a phone that is not a mobile and the error of the API next to the field; a zone saved outside Colombia can still be saved; after saving and "Cancelar" it goes back to the zone; and a zone that is not in their list is not found), `myParking.test.js` (17: the paths of a zone, the hours and the vehicle of a reservation of today, the counts of the panel, the types of a zone and the texts of the search) and `myParkingService.test.js` (4: the requests of the summary and of "Reservas de hoy", with and without a search). `zoneForm.test.js` now has 78 tests (the form of a zone administrator: its body without the name, the address or the location, its phone, and the rules it checks), `sessionRoutes.test.js` 68 (the page of a zone and its edit form open only in a zone administrator session, and the other sessions go to their home or to the login of administrators, like "Mi parqueadero"; the edit form of the super admin opens with its own form), `LocationPicker.test.js` 4 (the map that only shows) and `errorMessages.test.js` 24 (`ZONE_FIELD_LOCKED`).

#499 (accessible button names, pull request #533) checks both the table and the cards in `Reservations.test.js`, which now has 31 tests: the names of "Ampliar estadía", "Terminar estadía" and "Pagar saldo" start with the visible action and identify the reservation and zone. `extendSpotFreeUntil.test.js` uses the updated extend action name. In "Mis vehículos", `VehicleList.test.js`, `busyButtonFocus.test.js` and `vehicleCardLargeText.test.js` use the updated names for the default-vehicle action, including its busy state.

#505 (keyboard focus when an open stay finishes automatically, pull request #527) adds 2 tests to `ReservationConfirmation.test.js` (21 in total): when the focused "Terminar estadía" button disappears after a refresh, focus moves to "Finalizada"; when the finish dialog is open during that refresh, focus stays inside the dialog and moves to "Finalizada" when the dialog closes.

#508 (the release in the footer, pull request #538) adds `footerVersion.test.js` (15: a visitor, a user and an administrator see "PARKEA © YEAR · RELEASE" as one item, with the release read from `package.json`, and a screen reader hears "PARKEA © YEAR versión RELEASE"; the dot before the release is hidden from screen readers, and the word "versión" is only for them, with a space on each side; below 360 px the sides of the footer are narrower, so a release such as `v0.5.1` fits with a bigger text; `releaseName` with 7 versions, where `0.5.0` is `v0.5` and `0.5.1` is `v0.5.1`; the version has the form `X.Y.Z` and `package-lock.json` says the same) and `footerVersionSource.test.js` (1: when `package.json` says `9.8.0`, the footer shows `v9.8`, so it never uses a copy written by hand).

#485 ("Solicitudes" and the three roles in "Gestión de usuarios", HU-32 and HU-33, pull request #526) adds `adminUsersRoles.test.js` (14: the filter and the badge of the three roles; "Cambiar rol" takes a zone administrator only to "Usuario", with its own message, and nobody becomes one there; an old list that answers `ZONE_ADMIN_ONLY_TO_USER` keeps the message in the dialog, reads the list again and turns off "Confirmar cambio", and the next action works as usual), `adminLogActions.test.js` (17: the sentence and the "Tipo de acción" of the six new actions, the name of a rejected request taken from its details, the row "Zona" of "Detalle del cambio", and a line without a user that shows its zone), `zoneRequestReview.test.js` (25: the calls of `/admin/zone-requests`, the texts of its errors, the filter, the count that says no number until the API gives it, the empty lists, the dates of a request in Colombia time also on a computer in UTC, and a reason of characters that show nothing, which does not reach the minimum), `adminParkingRequests.test.js` (20: the screen starts in "Pendientes" with 20 a page and the name of its tab; the filter as a group of buttons; the cards with the badge of "Mi solicitud" and the dates in the same letter; loading, an error with "Reintentar", a server that does not answer, a first list that cannot be read without a zero, and an empty text for each filter; the pages and the focus on the range), `zoneRequestDetail.test.js` (11: "Ver detalle de …" opens the detail in its card; the NIT, the phones with `formatPhone`, the hours of "Reservar cupo" or "Abierta 24 horas", a request without NIT nor phone, a description of 500 characters; the vehicle types as a table from 640 px and as blocks on a phone; two columns only from 1024 px; the coordinates and "Ver en Google Maps" in a new tab; the reason of a rejected one), `zoneRequestApprove.test.js` (11: "Aprobar" only for a Pending request, its message with and without the phone of the parking lot, "Cancelar", the card that leaves "Pendientes" or changes its badge in "Todas", the last request of the last page, and `ZONE_NAME_TAKEN`, an answered request and a deactivated account in the dialog), `zoneRequestReject.test.js` (17: the reason with its help and its counter joined to the field, counted with `lengthOf`, 19, 20, 500 and 501 characters, spaces at the ends, an emoji, and 20 zero width spaces or blanks of braille, which are not sent; the error under the field and its focus; the reason read-only while it is sent; the card in "Pendientes" and in "Todas"; the errors of the API), `zoneRequestFocus.test.js` (11: the heading takes the focus when a dialog closes after its request is gone, also when it closes before the list comes back, after "Reintentar" when the list comes back empty, and when a page cannot be read; a dialog cancelled as usual gives it back to its button, a change of filter forgets the focus that a change of page or "Reintentar" asked for, and after a request that is gone, the next dialog cancelled as usual gives the focus back to its button), `zoneRequestListUpdates.test.js` (3: the card leaves and the count goes down before the page is read again, after approving and after rejecting; a late answer of the filter before never replaces the list nor the count), `zoneRequestMap.test.js` (1: the read-only map of #525 is drawn only when a detail opens, below the coordinates) and `zoneRequestMapUnavailable.test.js` (1: a map that cannot be downloaded says so, and the coordinates and Google Maps stay). `sessionRoutes.test.js` opens `/admin/parking-requests` only for the super admin, `sessionScreens.test.js` checks the fifth item of the menu of the super admin, its `data-admin-header` and its 12 px, and that the headers of a user and of a zone administrator keep their 16 px, and `a11yStyles.test.js` checks that the menu of a phone up to 1103 px and the menu without icons up to 1279 px apply only to the header of the super admin.

#489 (the photo of a zone, HU-35) adds `zonePhotoUtils.test.js` (25: the addresses of the photo and of its small version carry `?v=` and the version, and there is no photo without a version, with `null`, a text, 0, without an id or without a zone; "Foto de `<zona>`" and the hint of AC-02; the size that fits in a square, which never makes a small image bigger; a phone photo becomes a WebP of 1280 px and a small version of 480 px under 400 KB and 40 KB; a browser that cannot make a WebP sends two JPEG on a white background; a heavy photo is made with less quality and then smaller; a GIF, a PDF, a file of more than 20 MB and no file are refused before opening them, and so are a file that cannot be opened and a photo that does not fit even at 800 px), `photoViewer.test.js` (19: the small photo is a button named "Foto de `<zona>`" that opens a dialog; nothing without a photo, and the fallback when it cannot be loaded; a new version shows again after the old one failed; the large photo over a dark background, asked for only when it opens, with the focus on the X, where Tab and Shift+Tab stay; the X, Escape and a click outside close it, a click on the photo does not, and the focus goes back to the small photo; Escape does not reach the window of the map; a large photo that cannot be loaded; a private photo read once when it opens, or its error; opened again before it loads, a late failure of one reading never hides the photo of the other, and a photo that arrives late is shown; a late answer for the request before never replaces the photo shown), `zonePhotoScreens.test.js` (6: the small version first in the cards of the zone list and in the window of the map, the large one only when it opens, Escape in the photo keeps the window of the map open, and in "Reservar cupo" the small version takes the place of the icon of the zone, which stays when there is no photo), `myParkingZonePhoto.test.js` (25: in "Mi parqueadero" a zone without a photo says so; the photo chosen is seen first, with the focus on "Guardar foto", which says how it will look; it is saved once and shown at once with its version, or cancelled, with the focus on the field; `VALIDATION_ERROR`, `TOO_MANY_REQUESTS` and `ZONE_NOT_FOUND` say why and keep the photo; a file the browser cannot make a photo of says why next to the field; while the photo is prepared the field says so and ignores a second file, and it is emptied after each choice; on a phone the section goes after "Reservas de hoy", and on a wide screen under "Cupos por tipo"; without the list of zones it does not show; a zone with a photo has "Cambiar foto" and "Quitar foto", which asks first, waits while it removes and gives the focus to the field, and does nothing while a new photo is prepared; a photo removed meanwhile leaves the zone without one too; a removal that fails says why; a new photo has the next version; a list of zones asked by "Actualizar" or "Desactivar zona" before a photo was saved or removed keeps the photo shown, and one asked after brings the new version), `editZonePhoto.test.js` (6: the super admin sees the photo after the form of "Editar zona", who uploads it, and "Quitar foto"; nothing without a photo nor in the form of a zone administrator; the removal asks first, the message takes the focus and the form keeps what was typed; a photo removed meanwhile; a removal that fails), `parkingRequestPhoto.test.js` (17: the optional photo of a parking request and its hint; it is seen before sending and goes with the request, without its preview; "Enviar solicitud" waits while the photo is made; without a photo the request is sent as before; "Quitar foto", which does nothing while a new photo is prepared; a photo, a small version or a body refused by the API say so next to the photo, with the focus on its field, and the form keeps everything; an error of another field still goes to its field; another photo clears the error; in "Mi solicitud" the photo of a Pending request is read with the token and opens large, and nothing is asked for a request without a photo, approved, rejected or not Pending; a photo that cannot be read), `zoneRequestPhoto.test.js` (10: in "Solicitudes" the photo of a Pending request comes first in its detail, with what to check, and opens large; while it is read; when it cannot be read the request can still be answered; nothing is asked for a request without a photo or not Pending; the photo leaves the detail after approving or rejecting) and `photoServices.test.js` (9: `PUT` and `DELETE /zones/:id/photo`, and the photos of a request read with the token as a file and given as a `data:` address, the small version by default). `server.test.js` checks that the CSP lets images come from the API too, and from no new origin when `API_URL` is missing, not an address or not http or https.

#549 (the state of a zone in "Mi parqueadero" after an older "Actualizar", pull request #550) adds 6 tests to `myParkingZone.test.js` (28 in total, with the one of #491): with "Actualizar" still waiting, deactivating the zone keeps it inactive, with its badge, its notice and "Activar zona", and the rest of the late answer (the income of today) is used; activating it keeps it active; when the list fails and the page takes the zone of the summary, its older state does not come back either; when the dialog finds the zone deactivated by someone else, the older answer does not bring it back, and a dialog that finds the same state does not stop it; an "Actualizar" asked after the change shows the state as it comes. It also adds 3 tests to `myParking.test.js` (20 in total): `keepShownState` keeps the state shown in the zone and in the summary for a reading asked before the change, and uses as it comes a reading asked after it or one without data on screen.

#551 ("Cupo asignado" in line with "Salida" in the details of a reservation, pull request #552) adds 4 tests to `ReservationConfirmation.test.js` (25 in total): the zone and the spot, and the entry and the exit, share the two columns of the box (a subgrid inside a container) from 27rem, with the spot and the exit in the second column and the code, the vehicle and the duration on the whole row; the icon of "Cupo asignado" is at the top, as the one of "Salida", and a long spot ("Vehículo pesado") breaks between its words; the latest end of an open stay wraps inside the column of the exit; the state wraps inside the card instead of being cut. The test of #465 in the same file now checks that the spot never goes out of its column, `a11yLayout.test.js` checks the exit as the second column of its row, with and without an exit time, and `a11yStyles.test.js` (25 in total) checks that with a bigger text or more spacing these rows use one column below 40rem.

#492 (HU-37, pull request #542) covers PQRS in six backend files:

| File | Tests in file | PQRS coverage |
|---|---:|---|
| `tests/pqrsValidator.test.js` | 18 | Visible content, control removal and Unicode code-point limits in subject, message and answer |
| `tests/pqrsController.test.js` | 7 | Account locks, permission changes, creation in one transaction, first name extraction and the link to the PQRS list |
| `tests/mailer.test.js` | 16 | HTML and plain text preserve the subject and paragraph breaks, greet the recipient with or without a name and link to `/pqrs`. HTML escapes user input and includes the shared logo |
| `tests/integration/pqrs.test.js` | 26 | MySQL permissions, newest-first lists (including opposite UUID order within one second), user and zone fields, text validation, account changes after authentication during creation, review and answer, rate limit, concurrent answers and retry after simulated SMTP failure |
| `tests/integration/pqrsMigration.test.js` | 4 | Up, down and reapply on MySQL, comparing the table definition, indexes, foreign keys and check. An existing table is rejected and its data is preserved. A failure on the second index leaves no partial table and the next attempt succeeds. The table gets the name `pqrs` only after its indexes and check are in place. |
| `tests/integration/schemaRules.test.js` | 46 | Check inventory and four SQL cases rejected by `pqrs_status_fields` |

Compared with `backend` at `6f3087e`, #492 adds 28 unit tests and 34 integration tests. With these changes, #546 and #544 in `backend`, the backend passed 1,910 unit tests in 82 suites and 499 integration tests in 43 suites on MySQL 8.

#493 (HU-37, pull request #545) covers the PQRS frontend in four dedicated test files and three shared test files:

| File | Tests in file | PQRS coverage |
| --- | ---: | --- |
| `tests/pqrs.test.js` | 22 | Form submission, optional zones, Unicode character limits, visible text validation, accessible counters, Spanish field errors, network errors, duplicate submissions, keyboard focus, retry, Colombian dates, required field markers and field error borders |
| `tests/adminPqrs.test.js` | 19 | Status filters, stale responses, review actions, answer confirmation, keyboard navigation, long answers, duplicate actions, API errors, Colombian dates, the filter while loading or sending and the answer error border |
| `tests/pqrsHelpers.test.js` | 6 | Text normalization, preservation of line breaks and tabs, discarded responses after reset, status badge icons, colors, borders and shape |
| `tests/pqrsMenu.test.js` | 4 | PQRS navigation according to the role and active session |
| `tests/sessionRoutes.test.js` | 82 | Protected routes for users, super administrators and zone administrators according to their session |
| `tests/sessionScreens.test.js` | 34 | Super administrator navigation with six items and role-specific header attributes |
| `tests/a11yStyles.test.js` | 24 | Responsive super administrator header rules at 768–1023 px and 1024–1359 px with larger text or extra spacing |

The four dedicated PQRS files contain 51 tests. The seven related files contain 191 tests, including tests for other features in the shared files. Colombian date and time formatting is tested in UTC. The answer confirmation supports keyboard scrolling for long answers of up to 2000 characters.

The complete frontend test run passed with 2506 tests across 145 suites.

#491 (HU-36, zone reviews, pull request #553) covers the review screens in ten dedicated test files and two shared test files:

| File | Tests in file | Review coverage |
| --- | ---: | --- |
| `tests/rateReservation.test.js` | 22 | "Calificar" only for a Finished reservation without a review, the stars as radios with the focus, the counter that counts an emoji as one, the required stars, 501 characters, the dialog "¿Publicar tu reseña?" with the review as it will look, Escape, publishing, a word that is not allowed under the comment, an answer that cannot be fixed ("Cerrar" and the focus on "Mis reservas"), too many tries, "Cancelar", "Calificar" that starts empty when it opens again, and one draft, one set of errors and one dialog for the table and the cards, with the focus on the "Revisar reseña" that is shown, also when the dialog opened from the other form, and the focus and the place of the cursor kept on the same field when the width changes |
| `tests/myParkingReviews.test.js` | 14 | "Mi parqueadero": the average of the visible reviews beside the title only with reviews, "Responder" only for a review without a reply, the empty reply, a reply of invisible characters only, control characters taken out before sending, "Cancelar", the dialog "¿Publicar tu respuesta?", a word that is not allowed, a reply of another administrator, the focus on "Reseñas" after an answer that cannot be fixed, and a server that does not answer |
| `tests/adminZoneReviews.test.js` | 12 | "Editar zona" of the super admin: the section only for the super admin, "Ocultar reseña de `<autor>`" starting with its visible text, the average only with reviews, the dialog, one request for a double click, a review that another super admin hid, the focus on "Reseñas" also when the dialog closes before the list is read again, too many tries and "Cancelar" |
| `tests/zoneReviews.test.js` | 13 | The section "Reseñas": loading, no reviews, a review with its stars, author, date and comment, the dates of Colombia on a computer in UTC, the reply under its review, "Ver más reseñas" 5 at a time with the focus on the first new one, a failed load, a server that does not answer, "Reintentar" and the buttons of each screen |
| `tests/zoneRating.test.js` | 15 | `formatAverage` ("4,3", "5,0"), "(1 reseña)" and "(7 reseñas)", the texts for a screen reader, `hasReviews`, `StarRating` as one picture with 1, 4 and 5 full stars and their colors, and `ZoneRating` with and without reviews |
| `tests/reviewRules.test.js` | 40 | The six error codes of #490, the counter, the stars from 1 to 5, 500 and 501 characters with emojis, invisible and control characters as the API treats them (501 invisible characters alone count as none), the errors under each field, and which errors can be tried again |
| `tests/reserveSpotReviews.test.js` | 5 | "Reservar cupo": the average under the address, the section under the form, without vehicles, without a vehicle that fits, and the form still there when the reviews fail |
| `tests/zonesRating.test.js` | 4 | The average in the cards of "Zonas", with one review and without reviews |
| `tests/useZoneReviews.test.js` | 4 | `useZoneReviews`: reading, an old answer or an old failure that arrives late changes nothing, and `retry` |
| `tests/reviewService.test.js` | 4 | The requests of `GET /zones/:id/reviews`, the review, the reply and hiding |
| `tests/myParkingZone.test.js` | 28 | One more test: the section "Reseñas" under "Reservas de hoy" (28 in the file with the 6 of #549) |
| `tests/reserveSpotPhone.test.js` | 11 | The average goes between the address and the phone |

The ten dedicated files contain 133 tests. Fourteen other files that open a screen with reviews mock `reviewService`, so they test what they tested before. The stars are checked as one picture, "Calificación: 4 de 5 estrellas", and the dates in Colombia time also on a computer in UTC.

The complete frontend test run passed with 2640 tests across 155 suites on December 16, 2026, measured on the branch of pull request #553 (`dfd9552`).

With #548, #552 and #550 (#489, #551 and #549) also in `frontend`, the complete frontend test run passed with 2773 tests across 163 suites on December 17, 2026, also with the computer in UTC.

#531 (the parking phone in "Crear zona" and "Editar zona" of the super admin, pull request #554) adds `adminZonePhone.test.js` (13: in "Crear zona", the phone is optional, empty, after the address and with its hint; without a phone the body has `contactPhone: null`; a phone typed with spaces, dashes and parentheses is sent with its digits only; a landline is not sent and its message goes next to it with the focus; an error of the API goes next to it. In "Editar zona" of the super admin, the phone starts with the saved one; saving without touching it sends it with the rest of the zone; a zone without a phone opens empty and stays without one; a new phone, an emptied field (`null`), a phone that is not a mobile, an empty name together with a wrong phone (the focus goes to the name) and an error of the API). `myParkingEditZone.test.js` loses the test that said the edit of the super admin had no phone (11 in total).

The complete frontend test run passed with 2785 tests across 164 suites on December 17, 2026, also with the computer in UTC.

#488 (version 2.0 of the terms, pull request #561) adds 5 tests to `terms.test.js` (36 in total): the kinds of data of Sprint 5 and what they are for; who sees them (the super admin, the zone administrator, anyone and the development team) and the commitment of the zone administrator; how long each new kind of data is kept, the PQRS as a channel only with the current terms accepted, and the proof of the accepted versions that stays when the data are deleted; and in the screen that asks to accept them, the notice "Los actualizamos…" for an account that had accepted another version, and none for one that never accepted them. The complete frontend test run passed with 2794 tests across 164 suites on December 18, 2026.

#565 (the invitations to administer a parking lot in the terms 2.0, pull requests #571 and #572) adds 3 tests to `terms.test.js` (39 in total): what is saved of an invitation, and that only invitations to registered accounts are saved without telling the inviter whether the email has an account; who sees an invitation (the super admin, also the answers in the change log, and the other administrators, who see the short name and the day, never the email) and what the invited person sees of the inviter; and how long an invitation stays, the last of the changes of 2.0. The tests of #488 now also check the new kind of data, the invitation email, that deleting the data deletes the invitations and the 8 changes of 2.0.

#574 and #575 (part of #476) give the two waits of the map in `zonePhotoScreens.test.js` and the one in `zoneRequestMap.test.js` up to 5 seconds: the map is downloaded apart (lazy), and with the whole suite on a slow computer it took more than the default second, so those tests failed now and then. With the map delayed 2 seconds, the old tests fail and the new ones pass. They add no tests.

#497 (home illustrations and long zone names, pull request #558) adds 4 tests to `Home.test.js` (42 in total). Three check that the visitor, user and administrator homes each give the illustration its own column and center it vertically with `transform`. The fourth checks that the "Reservas" row can wrap "Confirmada" below a long zone name and align it with the name while keeping words together.

In Chromium, the team checked all three homes at nine widths from 1024 to 1920 px with six combinations of text size and spacing and with animations enabled. No text overlapped the illustrations. At 1366 px with 150% text and extra spacing, "Parque Olaya" and "Confirmada" still fit on one line.

#506 (admin home title and header with fallback fonts, pull request #566) adds 17 frontend tests. `displayFont.test.js` (14 tests) checks font loading, delayed weights, missing font faces, rejected requests and browsers without the Font Loading API. `Home.test.js` (43 tests in total) checks that the administrator title can break words only while Barlow Condensed is unavailable. `a11yStyles.test.js` (29 tests in total) checks the mobile navigation rules for the super administrator between 1024 and 1087 px while Barlow is unavailable, and up to 1407 px with 150% text and extra spacing.

Manual verification in Chromium covered every width from 320 to 1920 px with system fallback fonts, Arial, Roboto, DejaVu Sans, Calibri and the loaded Barlow fonts. All 9606 width checks passed without horizontal overflow. A simulated three-second delay of weight 600 at 330 px also kept the title inside the viewport.

With Google Fonts blocked, 150% text and extra spacing, all 460 additional checks passed across every width from 1359 to 1450 px using the system fallback, Arial, Calibri, DejaVu Sans and Open Sans. No horizontal overflow was detected in the page or header. The super administrator's mobile navigation remained available through 1407 px, and desktop navigation returned at 1408 px.

With #494, #532, #529 and #565 in the branch, the frontend passes 2922 tests in 174 suites.

#532 (zone forms with large text, pull request #567) adds 3 frontend tests. `a11yStyles.test.js` (27 tests in total) checks the extra room for vehicle types and opening hours below 480 px, the wrapping of days and their selectors, and the wrapping of edit actions from 640 to 1023 px with larger text or extra spacing. `zoneFormTypesEdit.test.js` (12 tests in total) checks the attributes used by these rules in the shared zone fields, the custom schedule and the edit actions. The complete frontend test run passed with 2797 tests across 164 suites on commit `fe45bac`.

#494 (HU-38, invitations to administer a zone, pull request #569) adds four frontend files and tests in four others:

| File | Tests | What it covers |
|---|---|---|
| `tests/zoneInvitations.test.js` | 14 | "Mis invitaciones": the open invitations with the zone, who invited and the date they end in Colombia time; accept, with the new role and session when the super admin invited, and the wait for approval when a zone administrator invited; reject with its confirmation; an expired or already answered invitation; the empty state |
| `tests/myParkingAdmins.test.js` | 11 | "Administradores" in "Mi parqueadero": the co-administrators by their short name and the accepted invitations that wait; the email checked before sending (empty, invalid, longer than 100 characters); the same message for every email; the attempt limit |
| `tests/joinZoneRequests.test.js` | 19 | The "Unirse a una zona" tab of "Solicitudes": the filters, the cards, approve and reject with their dialogs, an account that is deactivated or a super admin by then, a request that no longer exists, and the last page left empty |
| `tests/zoneAdminsDialog.test.js` | 16 | "Administradores" of a zone in "Gestión de zonas": the dialog keeps the focus inside, invites, shows the full email, and removes an administrator after an inline confirmation |

`adminLogActions.test.js` covers the four new actions of the change log, `parkingRequestMenu.test.js` the "Mis invitaciones" item and the two tabs with the count of the requests that wait, `sessionRoutes.test.js` the route `/zone-invitations`, and `myParkingList.test.js` the new empty state of "Mi parqueadero". With #494 and #532 in the branch, the frontend passes 2873 tests in 168 suites.

#529 (the motion of the screens, the dialogs, the menus, the messages and the primary buttons) adds five frontend files. `motionStyles.test.js` (7) reads `index.css` with PostCSS: the three new tokens play once, in their time, and end in the normal state; a screen rises with `top` and not `translate`; and the press feedback only applies to a button that can be pressed, never with reduced motion or "Detener las animaciones". `motionScreens.test.js` (6) checks that a screen rises when it opens and when another one opens, but not when its data reload, a field changes, a filter goes in the query or a message is cleared, and that the homes keep only their own motion. `motionDialogs.test.js` (7), `motionButtons.test.js` (6) and `motionMessages.test.js` (3) check the classes on the dialogs, the menus, the buttons and the messages, that the focus still goes where it went, and read the source so that a new modal dialog, a new button that sends a form or a new colored message announced to screen readers fails without them, and so that no element with an animation of its own gets the press feedback. The frontend passes 2902 tests in 173 suites.

In Chromium, on the production build with the API, 20 screens were checked at 320, 360, 768, 1024, 1366 and 1920 px, with the normal text and with 150 % and more spacing: the motion added no sideways scroll, nothing loops, and after the motion each screen is the same picture as on `frontend`. A fixed element opened while a screen rises stays on the window. With "Detener las animaciones" the content shows at the same moment as without the motion.

### How they grew

| Sprint | Backend | Frontend |
|---|---|---|
| Sprint 1 | 19 tests in 2 files. Added after the first audit asked for automated tests (card #231, pull request #244) | None |
| Sprint 2 | 105 tests in 7 files: the attempt limits (#191), the request body errors (#258), the hourly rate decimals (#198), the Colombia rectangle (#232), the recovery email (#241) and the charges of HU-27 and HU-28 | 77 tests in 4 files, with Jest and React Testing Library (card #240, pull request #291) |
| Sprint 3 | 925 unit tests in 42 files, and the integration tests on MySQL (#373): 90 in 13 files. HU-29, HU-30, the sessions and limits of the passwords (#199, #301), the transactions (#371), the rules inside the database (#372), the spots by time range (#373, #375) and the accounts with open reservations (#348) | 915 tests in 64 files: HU-29, HU-30, the homes (#306, #330), the 15 minutes to pay (#347), the focus and the accessibility (#311, #361), the free spots for some hours (#375) and the server of the website (#302) |
| Sprint 4 (HU-31) | 1073 unit tests in 49 files, and 143 integration tests in 16 files | 1069 tests in 77 files |
| Sprint 4 (December 4, with #376) | 1184 unit tests in 51 files, and 163 integration tests in 21 files | 1479 tests in 97 files |
| Sprint 4 (December 5, with #428, #378 and #380) | 1342 unit tests in 58 files, and 198 integration tests in 26 files | 1628 tests in 103 files (with #462) |
| Sprint 4 (December 6, `v0.4`, with #281, #429 and #465) | 1527 unit tests in 62 files, and 200 integration tests in 27 files | 1888 tests in 109 files |
| Sprint 5 (December 20, `v0.5`) | 1918 unit tests in 82 files, and 622 integration tests in 47 files: the zone administrators, the parking requests, "Mi parqueadero", the photos, the reviews, the PQRS, the invitations (HU-32 to HU-38), the history of the terms (#488), the deletion of the data of an account (#498) and the sign-ups and recoveries at the same time (#502, #546) | 2922 tests in 174 files: the screens of HU-32 to HU-38, the terms 2.0 (#488, #565), the version in the footer (#508), the illustrations of the homes (#497), the motion of the screens (#529) and the texts with a bigger size (#506, #532) |

### Integration tests with MySQL (#373)

Some rules can only be proven against a real database: that two reservations never share a spot for overlapping hours when many requests arrive at the same moment, the 10 minutes between two reservations of a spot, or a `Pending` reservation that stops holding its spot when its 15 minutes end. For them the backend has integration tests in `backend/tests/integration/`, which call the API with Supertest against MySQL 8. They are not part of `npm test`, which keeps working without MySQL. Since #381 they also run on every pull request to `backend` and `develop`, in the job "Backend integration (MySQL)" of GitHub Actions, against a MySQL 8 service that only exists while the job runs.

Run them inside `backend/`:

```bash
npm run test:integration
```

They need `TEST_DATABASE_URL` in `backend/.env` (see `.env.example`): a MySQL database only for them, whose name must end in `_test`, for example `mysql://USER:PASSWORD@localhost:3306/parkea_test`. Before the tests, `tests/integration/globalSetup.js` deletes that database and builds it again with the migrations and the seeders; with a name that does not end in `_test`, or without the variable, it stops without touching any database. The files run one at a time (`--runInBand`), and each test creates its own zones and accounts.

At the end of Sprint 3 (`v0.3`) there are 90 tests in 13 files. HU-31 adds the three files after `schemaRules.test.js` and tests in three others: 143 tests in 16 files. #427 and #377 add the next two: 145 tests in 18 files. #381 adds the next two: 154 tests in 20 files. #376 adds the next one: 163 tests in 21 files. #428 adds the next five: 198 tests in 26 files. #429 adds the last one: 200 tests in 27 files. The accounts that `helpers.js` creates have the current version of the terms, so the other files test what they tested before. #489 (the photo of a zone, HU-35) adds the three files of the photos, at the end of the table, and `schemaRules.test.js` lists the six checks of the photos: with it there are 422 tests in 38 files. #490 (zone reviews) adds `zoneReviews.test.js` (21, see the backend section): 443 tests in 39 files. #502 (sign-ups at the same time) adds `signUps.test.js`, at the end of the table: 450 tests in 40 files. #546 ("¿Olvidaste tu contraseña?" at the same time) adds `passwordRecovery.test.js`, at the end of the table: 453 tests in 41 files. #544 (invisible rejection reasons) adds 12 tests to `zoneRequests.test.js`: 465 tests in 41 files. #492 (PQRS) adds `pqrs.test.js` (26) and `pqrsMigration.test.js` (4), and 4 tests to `schemaRules.test.js`: 499 tests in 43 files. #501 adds one test to `dashboardActiveReservations.test.js`: 500 tests in 43 files. #488 (the history of the terms) adds `termsAcceptances.test.js` (19), at the end of the table, and one test to `signUps.test.js`: 520 tests in 44 files. #494 (HU-38) adds `zoneAdminInvitations.test.js` (70) and `zoneAdminInvitationsMigration.test.js` (14), at the end of the table, and `schemaRules.test.js` lists the two checks of the invitations: 604 tests in 46 files. #498 (deleting the data of an account) adds `accountDeletion.test.js` (18), at the end of the table: 622 tests in 47 files.

| File | Tests | What it checks |
|---|---|---|
| `reservationSpots.test.js` | 7 | 10 requests at the same moment in a zone of 3 spots get 3 different spots; in a zone of 2 spots with two reservations for tomorrow, a third person can reserve for today; a reservation can start 10 minutes after the one before it on the same spot, not 9; 20 requests at the same moment for hours that cross each other never share a spot; an expired `Pending` reservation does not hold its spot before the job runs, and its car can reserve those hours again; an open stay needs a spot free until its provisional exit |
| `availability.test.js` | 13 (17 with HU-31) | The rules of `services/availability.js`: the margin of 10 minutes on both sides, which statuses hold a spot, a `Disabled` spot, the lowest free number, the free spots of several zones in one query, `availableSlots` for the next 30 minutes, the next reservation of a spot and the spots in use. HU-31: a reservation only gets a spot of its type, and the free spots are counted for each type of each zone |
| `availabilityByHours.test.js` | 3 (5 with HU-31) | `GET /zones/:id/availability` (#375) counts the spots free for some hours with the 10 minutes on both sides and without a `Disabled` spot; the number it gives is how many reservations `POST /reservations` still takes for those hours; an open stay needs the spot for its 24 hours. HU-31: the number of a type is how many reservations of vehicles of that type can still be made, and the cars do not use those spots; a type the zone does not accept answers 409 `VEHICLE_TYPE_NOT_ACCEPTED`, like the reservation |
| `extension.test.js` | 5 | An extension that would reach the next reservation of its spot answers 409 `SPOT_RESERVED_LATER` with `freeUntil`; switching to an open stay is rejected the same way; an extension and a new reservation for the same hours at the same moment: only one succeeds; a stay can be extended over an expired `Pending` reservation of the same car before the job runs; an extension that ends after the old exit time passed keeps the stay `Active`, even if the finish job ran meanwhile |
| `releasingSpots.test.js` | 3 | The hours of a reservation are free again when it is cancelled, when the expiration job marks it `Expired`, and when its exit time passes, with or without the finish job |
| `spotFreeUntil.test.js` | 4 | `spotFreeUntil` of the list and the detail of the reservations (#375): with the spot reserved later, an extension is accepted up to it and not one minute later; with the spot free there is no limit; a reservation of the spot waiting for its payment counts only until its 15 minutes end; with the next reservation 10 minutes after the exit, there is no time to extend |
| `payment.test.js` | 1 | A payment that starts before its 15 minutes end and finishes after them never leaves its spot to another reservation too (HU-17, #373) |
| `pendingLimits.test.js` | 3 | #299: five requests at the same moment from one account create only two `Pending` reservations; a reservation whose 15 minutes end while another request waits for the zone frees its place, its car and its spot for the same hours |
| `vehicleLimit.test.js` | 1 | Six registrations at the same moment for one account leave five active vehicles (#299) |
| `adminOpenReservations.test.js` | 15 | #348: an `Active` reservation, a `Pending` one whose 15 minutes are running, or a balance to pay blocks the change of role and of status, and activating an account is never blocked; a reservation or a payment at the same moment as the change is either seen by it or answers 403 and saves nothing; two administrators who change each other at the same moment get 200 and 403, never 500 |
| `zones.test.js` | 5 | `GET /zones` gives each zone its spots free now and orders them by them, with no 500; `GET /zones/:id` and the dashboard show the same number; `GET /zones/all` sends `spotsInUse`; lowering the capacity disables only spots with no reservation from now on |
| `zoneNames.test.js` | 3 | #304: a name that another zone takes while a zone is created or renamed answers 409 and leaves no zone, spots or new name behind; four creations of one name at the same moment give one 201 and three 409 |
| `schemaRules.test.js` | 27 (42 with HU-31) | #372: the checks of the database refuse an `UPDATE` by SQL with a negative payment, a zone that charges nothing, a negative rate or a wrong schedule, and allow their limits; the required columns cannot be `NULL`, and every model says the same as the database; a reservation saved without its rate fails; the queries of the two jobs and of the recovery link use their indexes. HU-31: the checks, keys and cascades of `zone_vehicle_types` and of the type of each spot |
| `zonesByVehicleType.test.js` | 13 | HU-31: a zone created with several types saves each one with its spots numbered from 1, and answers with its types and their sums, without a rate of the zone; a body with errors answers all of them at once and creates nothing; a type left out of the list is turned off and keeps its spots, its rate and its reservations, the user stops seeing it and the administrator sees it turned off; sending it again turns it on with the spots it kept; below the spots of a type in use it answers 400 with that type; fewer spots disable the free ones of that type, the highest first; a new type starts from 1; the list cannot be empty; the type of a vehicle cannot change while it has a `Pending` reservation, and its other data can |
| `zoneVehicleTypes.test.js` | 9 | HU-31: the types of the 4 demo zones and their sums (AC-16); a zone with cars only keeps its car type when it is created and edited, also when a reduction is refused; a zone written by hand without types gets them when it is edited |
| `vehicleTypeMigrations.test.js` | 10 | The 4 migrations of HU-31 on a database of their own, with data (AC-15): every zone gets the car type with its spots and its rate and every spot becomes a car spot; undoing them leaves the schema and the data exactly as before, and doing them again gives the same; each `down` and `up` refuses, changing nothing, when the data would break (a zone with another type, a zone with no type, a spot of a type its zone does not have); the migration of the cascade can run again after a failure halfway |
| `vehiclePlates.test.js` | 1 | #427: a plate typed with a space is saved clean, and typed again with a hyphen is already registered |
| `dashboardActiveReservations.test.js` | 2 | #377: "Reservas activas" of the dashboard counts the reservations running and the ones used in each range, never a pending, cancelled or expired one, and the payment of 3 days ago is in the revenue of the same ranges; #501: for today, the week and the month, the counts of three new zones add up to the increase of "Reservas activas", with a stay that ended exactly at midnight in Colombia counting today and a pending, a cancelled and an expired one never counting |
| `paymentFlows.test.js` | 3 | #381: a reservation reserved, paid and cancelled ends `Cancelled` with its payment `Refunded`, and its hours are free again; five first payments of one reservation at the same time: one 201, four 400 `RESERVATION_NOT_PENDING`, and one payment row; the balance of a finished open stay paid five times at the same time is charged once |
| `jobs.test.js` | 6 | #381: the expiration job marks an unpaid reservation `Expired`, and one whose payment is running while the job runs stays `Active`; the finish job marks a reservation `Finished` when its exit time passes and leaves a running one `Active`; an open stay that reached 24 hours ends with a pending balance of 46000, and one that reached the closing time of its zone ends at it with 4000; running the job again charges no second balance |
| `newVehicleTypesMigration.test.js` | 7 | #428: the migration of the bicycles and motocarros on a database of its own, with data: the three columns get the five types in their order, every row keeps its type and the foreign key of the spots is as it was; a zone can take bicycles and motocarros, and the foreign key still refuses a spot of a type its zone does not have; undoing it refuses while a bicycle or a motocarro is used, a deleted one too, and changes nothing; without them it leaves the schema and the data exactly as before; doing it again gives the same; it finishes after stopping halfway |
| `vehiclesWithoutPlateMigration.test.js` | 8 | #428: on a database of its own, the plate can be NULL only for a bicycle, the serial only exists for a bicycle and is unique among the vehicles that are not deleted, and the serial of a deleted bicycle can be used again; undoing it refuses while a vehicle has no plate or has a serial and changes nothing; without them it leaves the schema as before; doing it again gives the same; it finishes after stopping halfway |
| `vehicleBicycles.test.js` | 5 | #428, through the API: two bicycles of one account without a plate; a repeated serial answers 409, also when only the unique index of MySQL stops it; the serial of a deleted bicycle can be used again; a bicycle is edited (its serial changed, kept and removed) and cannot become a car; a car cannot become a bicycle, and a motocarro is registered with its plate |
| `zonesWithNewTypes.test.js` | 11 | #428: a zone with the five types gets the spots of each one numbered from 1; the user sees them in the order of the screens; the free spots of bicycles and motocarros for some hours; the dashboard shows the occupancy of the five types and a full type of motocarros as an alert; a type left out is turned off; the rules of the spots and the rate, and their limits |
| `reserveAndPayNewTypes.test.js` | 4 | #428: a bicycle and a motocarro reserve a spot of their type at its rate and pay; the bicycle is shown with no plate in the detail and the list; with the only bicycle spot taken there is no spot for another bicycle, while the car spot is free; a zone without motocarros answers 409 `VEHICLE_TYPE_NOT_ACCEPTED` |
| `terms.test.js` | 9 | #376: the migration of the terms on a database of its own with an account: that account has no terms, so it must accept them; the database refuses a version without its date and a date without its version; undoing it leaves the table as before, and doing it again gives the same; its `up` and its `down` can run again after stopping halfway. Through the API: an account without the terms gets 403 until it accepts them, then it gets through; an account with `TI` saves the authorization of the legal representative with the same date; an old version changes nothing; two acceptances at the same moment both answer 200 and keep the same date; accepting again keeps the date of the first time |
| `vehicleBrandsMigration.test.js` | 2 | #429: on a database of its own, with vehicles of the five types and a deleted one, the migration writes a brand that is a name of the list of its type written another way as the list writes it ("MERCEDES BENZ" of a car is Mercedes-Benz), leaves an alias, a misspelling and a brand of another type as they were, and changes no other column; running it again and undoing it change nothing |
| `zonePhotoMigrations.test.js` | 7 | #489: on a database of its own, migrated up to the migration before it, the migration of the photos adds `zone_photos` and `zone_request_photos` with their columns, keys and cascades; running it again only reads; the database keeps one photo per zone and per request, with its small version and its type or none of the three, refuses a PNG, an empty file, one byte over 400 KB or 40 KB, a version 0 and a photo of a zone or a request that does not exist; a photo goes with its zone and its request, and keeps when the account that uploaded it is deleted; undoing it refuses while there are photos, also only the row of a removed photo, and changes nothing; it finishes after stopping halfway |
| `zonePhotos.test.js` | 30 | #489: the zone admin uploads a JPEG or a WebP with its small version, and anyone sees both as they were sent, with their type, `nosniff`, `cross-origin` and a cache of a year for the current version; changing it adds one to the version, and the old address gets the new photo with `no-cache`; 400 KB and 40 KB exactly are saved and one byte more is refused; a PNG, an HTML page named `.jpg`, a data URL, two types, a missing file and a body of more than 700 kB save nothing; a zone of someone else answers 404, and the super admin, a user, a user session and no token cannot upload; 30 uploads every hour, the 31st answers 429; five uploads, two first uploads of two zone admins, and a removal with an upload at the same moment wait for each other and each one gets its own version; an account deactivated, with another role or out of the zone while its upload waits gets its answer and saves nothing; removing keeps the version, nobody sees the photo, and only the removal of the super admin is logged as `zone_photo_removed`; a new photo after a removal gets the next version; `ETag` and 304; a zone turned off keeps its photo; `photoVersion` in the lists, the detail, the zones of the administrators and the answers of creating, editing and turning off a zone |
| `zoneRequestPhotos.test.js` | 16 | #489: a parking request with a photo keeps it and says `hasPhoto` in the three lists, which never read the photo; without a photo it is sent as before; the account that sent it and the super admin see it with `no-store` and `same-origin`, another account does not, and the routes of the super admin refuse a user; the longest request with the photo at its limits goes in 700 kB; the errors of the photo save no request, and the fields of the request are checked before it; approving moves the photo to the new zone as its version 1, uploaded by the account of the request, and its new zone admin then changes it; a request without a photo gives a zone without one; if moving it fails nothing changes and the request keeps it; rejecting removes it |
| `signUps.test.js` | 8 | #502: sign-ups, "Reenviar correo" and sign-ups that take the place of an expired account, at the same time, never end in a deadlock (500). Most tests hold every request until all of them reach the insert of their verification link, the order that ended in a deadlock: 10 new sign-ups; 10 new sign-ups with one that takes the place of an expired account, and with one "Reenviar correo"; and 10 "Reenviar correo", and 10 sign-ups that take the place of expired accounts, of accounts next to each other in the `user_id` index of `email_verification_tokens`. Also 3 rounds of 10 sign-ups at the same time, and a sign-up that takes the place of an expired account still expires its old link (HU-30). Each account ends with one unused link, and the old links are expired. #488: a sign-up that takes the place of an expired account deletes its acceptances of the terms, also 10 at the same time of accounts next to each other in the index of `terms_acceptances` |
| `passwordRecovery.test.js` | 3 | #546: "¿Olvidaste tu contraseña?" of 10 accounts next to each other in the `user_id` index of `password_reset_tokens`, at the same time and held until all of them reach the insert of their link, sends the 10 emails with nothing in the log, and each account ends with its old link used and one new unused link; the old link answers 400 `RESET_TOKEN_INVALID` and the new one changes the password; a link that was already used keeps the date it was used |
| `termsAcceptances.test.js` | 19 | #488: on a database of its own, the migration copies the acceptances of `users`, with the declaration only when it is the same moment; undo, redo, an existing table, a step that fails and a staging table left behind; the check, the foreign key and the index. Through the API: sign-ups, a new version that keeps the old one, the copy of a missing acceptance, a person who turned 18, accepting again and three acceptances at the same moment, which write one row |
| `zoneReviews.test.js` | 21 | #490 (HU-36): creating and reading reviews of finished reservations, ownership checks, unfinished reservations, simultaneous submissions, restrictions for zone administrators, one reply per review, offensive word filtering, invisible characters and control characters, blank Braille, combined invisible characters, Hangul fillers, combining grapheme joiners, variation selectors, compound emojis, flags and skin tones, rating averages with four decimal places, review moderation, audit log rollback and `hasReview` in reservation history and details. Rejected replies preserve the administrator's opportunity to reply. |
| `zoneAdminInvitations.test.js` | 70 | #494 (HU-38): invitations through the API, from the zone administrator and the super admin: the same answer whether the email has an account or not, the attempt limit, one open invitation per zone and account, accept, reject, expiry saved only when someone answers, the approval of the super admin, the lists, removing an administrator from one zone, the change log and the answers at the same time |
| `zoneAdminInvitationsMigration.test.js` | 14 | #494: on a database of its own, the table of the invitations and the four new actions of the change log go up, down and up again with the same tables; a failure halfway and a leftover staging table leave nothing behind; `down` refuses while a log line uses a new action |
| `accountDeletion.test.js` | 18 | #498: the script that deletes the data of an account on request: nothing of the person stays in any text column; the reservations, the payments without the card digits, `terms_acceptances` and the change log stay, with the line of a rejected request as `Request rejected` and the invitations it sent without `invited_by`; the dashboard keeps its numbers; the account cannot sign in; running it twice or without `--confirm` changes nothing; every refusal changes nothing; and the script with its codes |

## Review of every pull request

Every pull request is reviewed and approved by another member before it is merged (see [Git workflow and conventions](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Git-workflow-and-conventions)). The review includes:

- The checks of GitHub Actions (`.github/workflows/ci.yml`, #303), which run on every pull request to `frontend`, `backend` and `develop`: ESLint, the tests and the build of the frontend, and ESLint and the unit tests of the backend. A pull request to `frontend` only runs the frontend job, and one to `backend` only the two backend jobs. Since #381 the third job, "Backend integration (MySQL)", runs the integration tests against a MySQL 8 service on every pull request to `backend` and `develop`.
- Lint and build of every commit of the pull request.
- Each acceptance criterion of the user story, checked one by one.
- The screens tested in the browser against the real backend, in all their states (data, empty, errors, loading), with the keyboard, and at widths from 320px to 1920px.
- Backend changes tested against MySQL built from scratch with the migrations and seeders.
- Changes that lock rows (reservations, payments, vehicles) tested with simultaneous requests, 15 to 20 rounds per case, in MySQL 8 and MariaDB: no double bookings, no inconsistent data and no 500 answers.
- Database changes tested by updating a database created with the previous version (`v0.1`) with the new migrations, and by undoing and applying them again.
- When a defect is fixed, its case is repeated to confirm it (regression).

## Test plan

The test plan follows the instructor's guide: the 10 types of tests, test case design techniques, the traceability matrix and the defect log. It is written in Spanish.

- [Download the test plan (PDF)](https://raw.githubusercontent.com/wiki/ADSO-PROJECT-3231252/PARKEA_3231252_003/files/PARKEA_Test_plan.pdf)
- [Download the workbook (Excel)](https://raw.githubusercontent.com/wiki/ADSO-PROJECT-3231252/PARKEA_3231252_003/files/PARKEA_Test_plan.xlsx), with the sheets Resumen, Casos de prueba, Trazabilidad, Ejecución and Defectos. The result of each case is written in the Ejecución sheet, and the totals are calculated from it

Version 1.1, October 23, 2026.

### In numbers

| Item | Value |
|---|---|
| Test cases | 70: 59 derived from the use cases and 11 general ones for the non-functional requirements |
| High priority cases | 51 |
| Use cases | 9, CU-01 to CU-09 (see [Use cases](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Use-cases)). CU-10 to CU-14, of Sprint 5, came after version 1.1 and are not in the plan yet |
| User stories with test cases | 26 |
| Defects registered | 24 |

### Types of tests

| Type | Cases | How it applies to PARKEA |
|---|---|---|
| Unit | 1 | One function on its own, such as the plate or zone validations |
| Integration | 4 | The web app, the API and the database working together |
| System | 3 | Complete flows from start to end, like a real user |
| Functional | 44 | Every acceptance criterion and business rule |
| Acceptance | 1 | The Product Owner confirms the story does what the user needs |
| Regression | 2 | A new change does not break what already worked |
| Usability | 2 | The system is easy to use and accessible |
| Performance | 1 | Response time under load. The SRS goal is less than 3 seconds with 50 users at the same time |
| Security | 11 | Authentication, role permissions and data protection |
| Compatibility | 1 | Different browsers and screen widths |

### CP-060 local load test

**Result: Passed.** On 2026-12-02 at 03:51 Colombia time (UTC-5), all 50 virtual users completed the run. All 1,500 measured requests returned successfully in under 3 seconds. The slowest response was a sign-in at 728 ms.

The test ran against the local PARKEA API and MySQL database `parkea_cp060` on Windows (build 10.0.26300), with an Intel Core i7-12700H, 31.6 GiB RAM and Node.js v24.15.0. Each user signed in, listed zones, checked availability, reserved a car spot, made a simulated PSE payment and cancelled the reservation. The bookings were for 2026-12-03 from 10:00 to 11:00 Colombia time.

New user journeys started during a 30-second window. Journeys already in progress finished their payments and cancellations, giving a total elapsed time of 32.2 seconds. The timings below include those final requests. Account preparation and the vehicle lookup are excluded from the route metrics.

| Route | Requests | Errors | p95 (ms) | Maximum (ms) | Requests ≥ 3 s |
|---|---:|---:|---:|---:|---:|
| `POST /auth/login` | 250 | 0 | 589 | 728 | 0 |
| `GET /zones` | 250 | 0 | 30 | 36 | 0 |
| `GET /zones/:id/availability` | 250 | 0 | 42 | 73 | 0 |
| `POST /reservations` | 250 | 0 | 187 | 243 | 0 |
| `POST /payments/:id` | 250 | 0 | 127 | 156 | 0 |
| `PATCH /reservations/:id/cancel` | 250 | 0 | 90 | 107 | 0 |


### Test case design techniques

| Technique | Examples |
|---|---|
| Equivalence partitioning | Password without uppercase, number or special character; payment by card, PSE or an invalid method; car and motorcycle plates |
| Boundary values | Passwords of 7, 8, 20 and 21 characters; reservations of 29 minutes, 30 minutes, 24 hours and 24 hours plus 1 minute; capacity 0, 1, 500 and 501; latitude 90 and 91 |
| Scenarios | Sign up, sign in, register a vehicle, reserve and pay |
| Business rules | The 15 minutes to pay, no cancelling a reservation that started, spots in use when lowering the capacity, a plate that can be reused after deleting its vehicle |
| Negative tests | A repeated email, paying another user's reservation, a user on administrator routes, an altered token |

### Environment and test data

- Each member runs the cases on their own computer, always prepared the same way: the database built from scratch with the migrations and seeders, and the backend `.env` based on `.env.example`.
- Browsers: Chrome, Firefox and Edge. Widths: 320, 375, 768, 1024, 1366 and 1920 px.
- Password recovery emails are captured by Mailtrap.
- All the data is made up: invented names, emails with the `correo.test` domain, test documents, phones and plates. For payments, only the last 4 digits of test cards are used; the one ending in `0002` is declined.

### Entry and exit criteria

A story can be tested when it is merged in the integration branch with lint and build passing, and the database was built from scratch. The test round ends when:

- 100% of the 51 high priority cases have been run.
- At least 90% of the cases run have passed.
- There are no open defects of high severity, and every open defect of medium or low severity has an owner and a sprint.
- The traceability matrix and the execution sheet are up to date, with evidence.
- The Product Owner has reviewed the final report.

### Defects

The plan registers the real defects found during development, code reviews and the audit, each one linked to the test case that detects it, so it is repeated in the regression.

| Severity | Criterion |
|---|---|
| High | Affects security, loses or corrupts data, or blocks a main flow |
| Medium | A feature does not meet its acceptance criterion, but there is a way to continue |
| Low | A visual or experience problem that does not stop the use of the feature |

In version 1.1, 21 of the 24 defects are closed. Sprint 2 fixed two of the three open ones and one new defect:

| Defect | Problem | Where it stands |
|---|---|---|
| DEF-010 | The frontend does not end the session of an administrator who loses the role | Fixed in Sprint 2 (card #178, pull requests #250 and #264): `FORBIDDEN_ROLE` now ends the session and the sign-in screen says that the permissions changed. Its case must be repeated to close it |
| DEF-022 | The user status switch was hidden on laptops | Fixed by pull request #243 (card #230), merged on October 23 after the plan was written. Its case must be repeated to close it |
| DEF-024 | The date of "Pagos recientes" takes 6 lines on phones | Fixed in Sprint 2 (card #239, pull request #256): the date stays on one line. Its case must be repeated to close it |
| DEF-025 | `npm audit` found new high severity vulnerabilities on October 30 (body-parser in the backend, zod and follow-redirects in the frontend) | Fixed in Sprint 2 (card #251, pull requests #252 and #253). New since version 1.1: it goes into the next version of the plan |

## Code coverage

Measured on December 21, 2026, on commit `dbfaf0b` (`v0.5`), with `npx jest --coverage`:

- **Frontend:** 94.91% line coverage (5915 of 6232 lines). Jest includes all `.js` and `.jsx` files under `src`, including files with 0% coverage.
- **Backend:** 80.18% line coverage (2642 of 3295 lines), with the unit tests only (`npm test`). Jest includes all `.js` files under `src` except migrations and seeders. The files of Sprint 5 with the least unit coverage, the invitations (13%), the parking requests (15%), the photos of the zones (15%) and the deletion of the data of an account (0%), work in transactions on the database and are tested by the integration tests on MySQL, which this number does not count.

Run `npx jest --coverage --runInBand` from the `frontend` or `backend` directory to generate the corresponding report.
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

Each test is listed with ✓ when it passes. At the end of Sprint 2 there are **182 tests in 11 files**, and all of them pass: 105 in the backend and 77 in the frontend.

### Backend: 105 tests in 7 files

| File | Tests | Group | What it checks |
|---|---|---|---|
| `tests/app.test.js` | 16 | `GET /api/health` | It answers 200 while the server is running |
| | | Errors handled by `app.js` | An unknown route answers 404 `ROUTE_NOT_FOUND`; a body that is not valid JSON answers 400 `INVALID_JSON` without the parser's details; a body larger than 100 kB answers 413 `PAYLOAD_TOO_LARGE` |
| | | Damaged or unsupported request bodies (#258) | A damaged gzip, deflate or br body answers 400 `INVALID_JSON`; an unsupported `Content-Encoding` or charset answers 415 `UNSUPPORTED_MEDIA_TYPE`; a form with more than 1000 fields answers 413 `PAYLOAD_TOO_LARGE`; none of them sends the parser's details. A valid gzip body is still read |
| | | `POST /api/auth/login` validation | Empty fields answer 400 `VALIDATION_ERROR` naming both fields; an email sent as a list answers 400 instead of 500 |
| | | Protected routes without a valid token | No token answers 401 `NO_TOKEN`; a token that is not a JWT, or one signed with another secret, answers 403 `INVALID_TOKEN` |
| `tests/rateLimit.test.js` | 15 | Sign-in limit (#191) | 429 `TOO_MANY_REQUESTS` after 10 failed attempts with the same email; the user and admin sign-ins share the count; another visitor can still try; the port that some Azure proxies add to the address (IPv4 and IPv6) is ignored; on a shared network one person's mistakes do not block another; someone who keeps trying after being blocked does not block the network; server errors do not count; one network cannot try more than 100 failed sign-ins with different emails; the answer says how many tries are left |
| | | Password recovery limit (#191) | 429 after 5 requests for the same email; another email on the same network can still ask; the rejected requests do not use the quota of the network; one network cannot ask more than 20 times in an hour |
| | | Sign-up limit (#191) | Attempts that fail do not count toward the 30 accounts per hour |
| `tests/stayPricing.test.js` | 23 | `chargedHours` (HU-27) | Every started hour counts: 1 minute is 1 hour, 60 minutes are 1 hour, 61 minutes are 2, and a stay that ends at the moment it starts still charges the first hour |
| | | `provisionalEndTime` (HU-27) | The provisional exit time of an open stay is the entry plus 24 hours |
| | | `openStayCharge` (HU-27, HU-28) | The first hour is the minimum and it is already paid; never more than 24 hours; two decimals with a rate that has cents; what was already paid is subtracted, and ending before the time already paid charges nothing and refunds nothing |
| | | `paidBeforeBalance` (HU-28) | Adds the approved initial and extension payments only; without any payment it counts the first hour |
| | | `extensionCharge` (HU-28) | Every started hour of the extra time is charged: 20 minutes are 1 hour, 61 minutes are 2 |
| `tests/zona.validation.test.js` | 33 | Decimals of the hourly rate (#198) | 0, whole numbers and 1 or 2 decimals are accepted, up to the largest rate the column holds; 3 or more decimals (also when floating point hides them) answer 400 `VALIDATION_ERROR`; a negative rate still answers `NEGATIVE_VALUE` |
| | | Location inside Colombia (#232) | The 4 seeded zones, Bogotá, San Andrés, Leticia and the 4 corners of the rectangle are accepted; Madrid, Miami, the point 0, 0 and points just outside each side answer `COORDINATES_OUTSIDE_COLOMBIA`; values out of range or sent as text still answer `INVALID_COORDINATES` |
| `tests/mailer.test.js` | 5 | Recovery email (#241) | It connects with the `MAILTRAP_*` settings; it comes from `MAIL_FROM` with the name PARKEA, or from the old sender when `MAIL_FROM` is empty; the link is in the HTML and in the plain-text copy; a failure of the provider reaches the caller |
| `tests/passwordReset.test.js` | 3 | Asking for a recovery link (HU-07, #241) | The link is sent and only the hash of its token is stored; if the email provider fails the answer is still the same 200, so it does not reveal the account; an email without an account gets the same answer and nothing is sent |
| `tests/validation.test.js` | 10 | `isTextOrMissing` | It accepts text, empty text, a missing value and `null`, and rejects lists, empty lists, objects, numbers, zero and booleans |

### Frontend: 77 tests in 4 files

| File | Tests | What it checks |
|---|---|---|
| `tests/validators.test.js` | 30 | `isValidEmail`, `isValidPlate` for each vehicle type, `normalizePhone`, `isValidPhone` and `isNotEmpty`, with empty values and limits |
| `tests/errorMessages.test.js` | 11 | `translateError` returns the Spanish message of known codes, and the generic message for unknown, empty and null codes |
| `tests/zoneForm.test.js` | 34 | The zone form rules (required fields, capacity 1 and 500, spots in use, coordinate limits and format, and the Colombia rectangle of #232: its edges are accepted and points outside show the Colombia message), `buildZonePayload`, `mapZoneApiError`, `parseCoordinatePair` and `zoneToForm` |
| `tests/Login.test.js` | 2 | The sign-in screen: when the API answers `INVALID_CREDENTIALS` it shows "Correo o contraseña incorrectos" and keeps no session; with empty fields it shows the required messages and does not call the API |

### How they grew

| Sprint | Backend | Frontend |
|---|---|---|
| Sprint 1 | 19 tests in 2 files. Added after the first audit asked for automated tests (card #231, pull request #244) | None |
| Sprint 2 | 105 tests in 7 files: the attempt limits (#191), the request body errors (#258), the hourly rate decimals (#198), the Colombia rectangle (#232), the recovery email (#241) and the charges of HU-27 and HU-28 | 77 tests in 4 files, with Jest and React Testing Library (card #240, pull request #291) |

### Integration tests with MySQL (#373)

Some rules can only be proven against a real database: that two reservations never share a spot for overlapping hours when many requests arrive at the same moment, the 10 minutes between two reservations of a spot, or a `Pending` reservation that stops holding its spot when its 15 minutes end. For them the backend has integration tests in `backend/tests/integration/`, which call the API with Supertest against MySQL 8. They are not part of `npm test`, which keeps working without MySQL.

Run them inside `backend/`:

```bash
npm run test:integration
```

They need `TEST_DATABASE_URL` in `backend/.env` (see `.env.example`): a MySQL database only for them, whose name must end in `_test`, for example `mysql://USER:PASSWORD@localhost:3306/parkea_test`. Before the tests, `tests/integration/globalSetup.js` deletes that database and builds it again with the migrations and the seeders; with a name that does not end in `_test`, or without the variable, it stops without touching any database. The files run one at a time (`--runInBand`), and each test creates its own zones and accounts.

| File | Tests | What it checks |
|---|---|---|
| `reservationSpots.test.js` | 6 | 10 requests at the same moment in a zone of 3 spots get 3 different spots; in a zone of 2 spots with two reservations for tomorrow, a third person can reserve for today; a reservation can start 10 minutes after the one before it on the same spot, not 9; 20 requests at the same moment for hours that cross each other never share a spot; an expired `Pending` reservation does not hold its spot before the job runs; an open stay needs a spot free until its provisional exit |
| `availability.test.js` | 11 | The rules of `services/availability.js`: the margin of 10 minutes on both sides, which statuses hold a spot, a `Disabled` spot, the lowest free number, the free spots of several zones in one query, `availableSlots` for the next 30 minutes, the next reservation of a spot and the spots in use |
| `extension.test.js` | 3 | An extension that would reach the next reservation of its spot answers 409 `SPOT_RESERVED_LATER` with `freeUntil`; switching to an open stay is rejected the same way; an extension and a new reservation for the same hours at the same moment: only one succeeds |
| `releasingSpots.test.js` | 3 | The hours of a reservation are free again when it is cancelled, when the expiration job marks it `Expired`, and when its exit time passes, with or without the finish job |
| `zones.test.js` | 5 | `GET /zones` gives each zone its spots free now and orders them by them, with no 500; `GET /zones/:id` and the dashboard show the same number; `GET /zones/all` sends `spotsInUse`; lowering the capacity disables only spots with no reservation from now on |
| `availabilityByHours.test.js` | 5 | `GET /zones/:id/availability` (#375) counts the spots free for some hours with the 10 minutes on both sides and without a `Disabled` spot; the number it gives is how many reservations `POST /reservations` still takes for those hours; an open stay needs the spot for its 24 hours. HU-31: the number of a type is how many reservations of vehicles of that type can still be made, and the cars do not use those spots; a type the zone does not accept answers 409 `VEHICLE_TYPE_NOT_ACCEPTED`, like the reservation |
| `zonesByVehicleType.test.js` | 13 | HU-31: a zone created with several types saves each one with its spots numbered from 1, and answers with its types and their sums, without a rate of the zone; a body with errors answers all of them at once and creates nothing; a type left out of the list is turned off and keeps its spots, its rate and its reservations, the user stops seeing it and the administrator sees it turned off; sending it again turns it on with the spots it kept; below the spots of a type in use it answers 400 with that type; fewer spots disable the free ones of that type, the highest first; a new type starts from 1; the list cannot be empty; the type of a vehicle cannot change while it has a `Pending` reservation, and its other data can |
| `zoneVehicleTypes.test.js` | 9 | HU-31: the types of the 4 demo zones and their sums (AC-16); a zone with cars only keeps its car type when it is created and edited, also when a reduction is refused; a zone written by hand without types gets them when it is edited |
| `vehicleTypeMigrations.test.js` | 10 | The 4 migrations of HU-31 on a database of their own, with data (AC-15): every zone gets the car type with its spots and its rate and every spot becomes a car spot; undoing them leaves the schema and the data exactly as before, and doing them again gives the same; each `down` and `up` refuses, changing nothing, when the data would break (a zone with another type, a zone with no type, a spot of a type its zone does not have); the migration of the cascade can run again after a failure halfway |
| `spotFreeUntil.test.js` | 4 | `spotFreeUntil` of the list and the detail of the reservations (#375): with the spot reserved later, an extension is accepted up to it and not one minute later; with the spot free there is no limit; a reservation of the spot waiting for its payment counts only until its 15 minutes end; with the next reservation 10 minutes after the exit, there is no time to extend |

## Review of every pull request

Every pull request is reviewed and approved by another member before it is merged (see [Git workflow and conventions](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Git-workflow-and-conventions)). The review includes:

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
| Use cases | 9 (see [Use cases](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Use-cases)) |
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

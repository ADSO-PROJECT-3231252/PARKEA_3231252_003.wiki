# Testing

PARKEA is tested in three ways: automated tests of the API, the review of every pull request, and the formal test plan with 70 test cases.

## Automated tests

The backend uses **Jest** and **Supertest**. The tests do not need MySQL: `backend/tests/setup.js` points `DATABASE_URL` at a database that is never used and sets its own `JWT_SECRET`, so they cannot touch a real database even if `backend/.env` has one.

Run them inside `backend/`:

```bash
npm test
```

Each test is listed with ✓ when it passes. Today there are **19 tests in 2 files**, and all of them pass:

| File | Group | What it checks |
|---|---|---|
| `tests/app.test.js` | `GET /api/health` | It answers 200 while the server is running |
| | Errors handled by `app.js` | An unknown route answers 404 `ROUTE_NOT_FOUND`; a body that is not valid JSON answers 400 `INVALID_JSON` without the parser's details; a body larger than 100 kB answers 413 `PAYLOAD_TOO_LARGE` |
| | Damaged or unsupported request bodies | A damaged gzip, deflate or br body answers 400 `INVALID_JSON`; an unsupported `Content-Encoding` or charset answers 415 `UNSUPPORTED_MEDIA_TYPE`; a form with more than 1000 fields answers 413 `PAYLOAD_TOO_LARGE`; none of them sends the parser's details. A valid gzip body is still read |
| | `POST /api/auth/login` validation | Empty fields answer 400 `VALIDATION_ERROR` naming both fields; an email sent as a list answers 400 instead of 500 |
| | Protected routes without a valid token | No token answers 401 `NO_TOKEN`; a token that is not a JWT, or one signed with another secret, answers 403 `INVALID_TOKEN` |
| `tests/validation.test.js` | `isTextOrMissing` | 10 cases: it accepts text, empty text, a missing value and `null`, and rejects lists, empty lists, objects, numbers, zero and booleans |

They were added in Sprint 1 (card #231, pull request #244), after the first audit asked for automated tests. Frontend tests with Jest are planned for Sprint 2 (card #240).

## Review of every pull request

Every pull request is reviewed and approved by another member before it is merged (see [Git workflow and conventions](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Git-workflow-and-conventions)). The review includes:

- Lint and build of every commit of the pull request.
- Each acceptance criterion of the user story, checked one by one.
- The screens tested in the browser against the real backend, in all their states (data, empty, errors, loading), with the keyboard, and at widths from 320px to 1920px.
- Backend changes tested against MySQL built from scratch with the migrations and seeders.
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

In version 1.1, 21 of the 24 defects are closed. The three open ones are:

| Defect | Problem | Where it stands |
|---|---|---|
| DEF-010 | The frontend does not end the session of an administrator who loses the role | Sprint 2, card #178 |
| DEF-022 | The user status switch was hidden on laptops | Fixed by pull request #243 (card #230), merged on October 23 after the plan was written. Its case must be repeated to close it |
| DEF-024 | The date of "Pagos recientes" takes 6 lines on phones | Sprint 2, card #239 |

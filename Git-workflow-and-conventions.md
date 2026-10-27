# Git workflow and conventions

How the team uses branches, commits and pull requests, and the code conventions that every change follows.

## Branches

The team uses a simplified Git Flow.

```text
main                     stable releases
└── develop              integration of backend and frontend, once per sprint
    ├── backend          integrated backend work
    │   └── {name}_backend    each member's backend work
    └── frontend         integrated frontend work
        └── {name}_frontend   each member's frontend work
```

| Branch | Purpose |
|---|---|
| `main` | Stable releases. `develop` is merged into it only for a stable version |
| `develop` | Receives `backend` and `frontend` at the end of every sprint. Files not tied to one area, such as the README or `database/schema.sql`, also go here, through their own pull request |
| `backend`, `frontend` | Area branches. Every change of the application reaches them through a reviewed pull request |
| `{name}_backend`, `{name}_frontend` | Personal branches of each member (see below) |
| `integration/sprint-1` | Integration of Sprint 1, and the branch deployed to Azure (see [Deployment](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Deployment)) |
| `leon_sql` | Original design of the database |
| Short-lived branches, such as `readme-update` or `run-project-guide` | One change that goes straight to `develop` |

Personal branches:

| Member | Branches |
|---|---|
| Michael Isaza | `isaza_backend`, `isaza_frontend` |
| Jhoan Marín | `marin_backend`, `marin_frontend` |
| Stiven Sánchez | `stiven_backend`, `stiven_frontend` |
| David León | `leon_backend`, `leon_frontend`, `leon_sql` |
| Jhoan Almario | `almario_backend`, `almario_frontend` |

## Flow of a change

1. Bring your personal branch up to date with its area branch:

   ```bash
   git checkout marin_frontend
   git pull origin frontend
   ```

2. Make the change in small commits (see [Commits](#commits)).
3. Push the branch and open a pull request to `backend` or `frontend`.
4. Link the pull request to its card: in the pull request, use the **Development** panel to link the issue, and end the description with `Part of #<issue>`. `Closes #<issue>` does not work here, because GitHub only closes issues automatically when the pull request goes to the default branch.
5. Another member reviews it. It is merged only after their approval.
6. The card moves to **Done** when every acceptance criterion and the [Definition of Done](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Project-management#definition-of-done) are met.

At the end of each sprint, `backend` and `frontend` are integrated into `develop`. The integration of Sprint 1 was prepared in `integration/sprint-1`, which is also what the hosted version runs. The plan is to merge it into `develop` through a pull request and tag it `v0.1`.

## Commits

- In English.
- Small: one step or one file each, so each commit is easy to review and to undo.
- With a prefix that says what kind of change it is:

  | Prefix | Use |
  |---|---|
  | `feat:` | Something new |
  | `fix:` | A correction |
  | `refactor:` | Same behavior, better code |
  | `docs:` | Documentation only |
  | `test:` | Automated tests |

- A scope in parentheses is optional: `fix(users): keep the actions column in sight when the table is wider than its card`.
- When the commit belongs to a card, its number goes at the end: `docs: add the first steps to run PARKEA locally (#229)`.
- Every new or changed file ends with a newline.

The `.mailmap` file at the root of `develop` joins the different names and emails each member used in their commits, so `git log` and `git shortlog` show one name per person.

## Pull requests

- Title and description in English.
- They go to the area branch (`backend` or `frontend`), never directly to `develop` or `main`, except the files that only belong to `develop`.
- One approval from another member is required before merging.
- The description says what changed and how to test it, and ends with `Part of #<issue>`.
- Every commit must pass lint and build (see [Testing](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Testing#review-of-every-pull-request)).
- No credentials: `.env` files are never committed, only `.env.example`.

## Language

| Where | Language |
|---|---|
| Repository: code, comments, commits, pull requests, issues, the board and this wiki | English |
| Interface text (what the user reads) | Spanish |
| Names of business entities and actions in the backend: models, controller files and functions (`Usuario`, `Zona`, `vehiculo.controller.js`, `cambiarRol`) | Spanish, an official team decision, because they follow the vocabulary of the SRS |
| Routes of the web app (`/login`, `/forgot-password`, `/admin/login`) | English, an official team decision |

## Backend conventions

- **Models:** PascalCase in singular (`Usuario`, `Vehiculo`). **Tables:** snake_case in plural (`users`, `parking_spots`).
- **Database changes:** always through a new migration in `src/migrations`.
- **Deleting:** records are never removed. Vehicles use a soft delete (`deleted_at`); zones and accounts are deactivated.
- **Errors:** business errors answer `{ code, message }` and validation errors `{ code: "VALIDATION_ERROR", errors }`. Codes are English, uppercase with underscores, and live only in `src/constants/errorCodes.js`. See [API reference](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/API-reference#errors).
- **Validation:** express-validator rules, most of them in their own `*.validator.js` files in `src/middlewares/` (the vehicle and reservation rules are in their route files, and the zone rules in `zona.controller.js`). Text fields use `isTextOrMissing` from `src/utils/validation.js`, so a list or an object gets a validation error instead of a server error.
- **Controllers:** `async`/`await` with `try`/`catch`.

## Frontend conventions

- **Error messages:** always `translateError(code)` from `utils/errorMessages.js`. Never compare or show the English `message` of the API.
- **Icons:** lucide-react with Tailwind classes (`className="h-4 w-4"`), never the `size` or `color` props. Decorative icons get `aria-hidden="true"`.
- **Colors:** only the theme tokens. Secondary text uses `neutral-600`. See [Design system](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Design-system).
- **Shared code:** reuse `utils/` and `components/` (for example `ConfirmDialog` and `FieldRow`) instead of copying them.
- **Accessibility:** WCAG 2.1 AA: keyboard access, visible focus, and status messages announced to screen readers.
- **Names:** components in PascalCase (`Login.jsx`), hooks in camelCase starting with `use` (`useAuth`), services in camelCase (`authService.js`).
- **Styles:** Tailwind CSS classes, with the PARKEA theme in `index.css`.

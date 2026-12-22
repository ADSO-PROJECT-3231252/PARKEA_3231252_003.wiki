# Git workflow and conventions

How the team uses branches, commits and pull requests, and the code conventions that every change follows.

## Branches

The team uses a simplified Git Flow.

```text
main                     stable releases, with their tags
└── develop              integration of backend and frontend, once per sprint
    ├── backend          integrated backend work
    │   └── {name}_backend    each member's backend work
    └── frontend         integrated frontend work
        └── {name}_frontend   each member's frontend work
```

| Branch | Purpose |
|---|---|
| `main` | Stable releases. At each release, `develop` is merged into it through a pull request, and the tag of the version goes here (#380) |
| `develop` | Receives `backend` and `frontend` at the end of every sprint. Files not tied to one area, such as the README or `database/schema.sql`, also go here, through their own pull request |
| `backend`, `frontend` | Area branches. Every change of the application reaches them through a reviewed pull request |
| `{name}_backend`, `{name}_frontend` | Personal branches of each member (see below) |
| `integration/sprint-1` to `integration/sprint-5` | The integration of each sprint into `develop`. The last one is the branch deployed to Azure (see [Deployment](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Deployment)) |
| Short-lived branches, such as `docs-terms` | One change that goes straight to `develop` |

Personal branches:

| Member | Branches |
|---|---|
| Michael Isaza | `isaza_backend`, `isaza_frontend` |
| Jhoan Marín | `marin_backend`, `marin_frontend` |
| Stiven Sánchez | `stiven_backend`, `stiven_frontend` |
| David León | `leon_backend`, `leon_frontend` |
| Jhoan Almario | `almario_backend`, `almario_frontend` |
| Julián Quintero | `julian_backend`, `julian_frontend` |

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

At the end of each sprint, `backend` and `frontend` are integrated into `develop`: both are merged into an `integration/sprint-N` branch created from `develop`, that branch is deployed to Azure, and then it is merged into `develop` through a pull request. Until Sprint 3 the tag of the version went on `develop`; from Sprint 4, `develop` is merged into `main` through another pull request, and the tag goes on `main` (#380):

| Sprint | Integration | Version |
|---|---|---|
| Sprint 1 | `integration/sprint-1`, pull request #249 | `v0.1` |
| Sprint 2 | `integration/sprint-2`, pull request #294 | `v0.2` |
| Sprint 3 | `integration/sprint-3`, pull request #417 | `v0.3` |
| Sprint 4 | `integration/sprint-4`, pull request #470, and `develop` into `main`, pull request #471 | `v0.4`, on `main` |
| Sprint 5 | `integration/sprint-5`, pull request #577, and `develop` into `main`, pull request #579 | `v0.5`, on `main` |

Before the integration, the version of the release goes in both `package.json` and their `package-lock.json` (#508), through a pull request to `backend` and another to `frontend`. In each folder run, for example for Sprint 5, `npm version 0.5.0 --no-git-tag-version`: it changes both files and makes no commit or tag. The footer of the site shows it with the name of the release, the same as its tag on `main` (`0.5.0` is `v0.5`, and a later fix `0.5.1` is `v0.5.1`), so after a deploy anyone can tell which release is live. A fix released later, such as `v0.5.1`, first changes the version the same way (`npm version 0.5.1 --no-git-tag-version`) in both folders, also when the fix changes only one of them, so the footer and the tag say the same.

A fix made directly in `develop` or in an integration branch goes back to its area branch through a pull request in the same sprint, so the next integration does not undo it or conflict with it (#380). For example, the encrypted database connection of `backend/src/config/config.js` was only in `develop`, so merging `backend` into `develop` gave a conflict in that file, until pull request #459 brought it to `backend`.

Files that only belong to `develop`, such as the README, reach it through their own pull request. If one of them also lives in an area branch (for example `backend/API_REFERENCE.md`), it is merged into the area branch first and then brought to `develop`, as in pull requests #296 and #297.

Pull requests are merged with **Create a merge commit**, never with Squash or Rebase, so every commit keeps its author in the history.

Once its pull request is merged, the branch of a task (a short-lived branch, or one such as `marin_api_checks`) is deleted with **Delete branch** in the pull request. The personal branches and the `integration/*` branches stay, and a branch with an open pull request is never deleted (#380).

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

The `.editorconfig` file at the root (card #177) sets the same basic style in every editor: spaces instead of tabs (4 per level, 2 in JSON and YAML), a newline at the end of every file and no spaces at the end of the lines. VS Code needs the EditorConfig extension to apply it.

The `.mailmap` file at the root of `develop` joins the different names and emails each member used in their commits, so `git log` and `git shortlog` show one name per person.

## Pull requests

- Title and description in English.
- They go to the area branch (`backend` or `frontend`), never directly to `develop` or `main`, except the files that only belong to `develop` and the pull request of a release, from `develop` to `main`.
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

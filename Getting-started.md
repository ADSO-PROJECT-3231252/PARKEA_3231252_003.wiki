# Getting started

How to run PARKEA on your computer, step by step. The same steps are in [`runProjectParkea.md`](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/blob/develop/runProjectParkea.md), at the root of the repository.

If you only want to see the application, open the [hosted version](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Deployment#live-urls).

## 1. Requirements

| Tool | Version | Check it with |
|---|---|---|
| Node.js | 22.13 or a later 22, or 24 and newer, as `engines` in both `package.json` asks (#380). The team uses 24.15.0 | `node -v` |
| MySQL | 8.0 or newer, with the service running | MySQL Workbench or `mysql --version` |
| Git | Any recent version | `git --version` |

Run the commands below in **Git Bash**.

## 2. Get the code

```bash
git clone https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003.git
cd PARKEA_3231252_003
git checkout develop
```

`develop` is the branch that receives the integrated code of `backend` and `frontend` at the end of every sprint. Since `v0.4`, `develop` also goes to `main` with each release, so on December 20, 2026 both have `v0.5`. See [Git workflow and conventions](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Git-workflow-and-conventions).

## 3. Run the backend

Create your `.env` from the example:

```bash
cd backend
cp .env.example .env
```

Open `backend/.env` and fill in:

| Variable | What to write |
|---|---|
| `DATABASE_URL` | Your local MySQL user and password, for example `mysql://root:your_password@localhost:3306/parkea_db`. If the password has special characters, encode them (`$` → `%24`, `@` → `%40`). The user must be allowed to create databases |
| `JWT_SECRET` | At least 32 characters, and not the example value of `.env.example`, which is public. Create one with `node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"`. Without a valid one, the API does not start (#378) |
| `MAILTRAP_HOST`, `MAILTRAP_PORT`, `MAILTRAP_USER`, `MAILTRAP_PASS` | The SMTP settings of your Mailtrap sandbox. They send every email of PARKEA: the one that confirms a new account, the password recovery and, since Sprint 5, the answer to a parking request, the invitation to administer a zone and the answer to a PQRS. Without them you can still sign in with the accounts of the seeders, but a new account cannot be confirmed |
| `MAIL_FROM` | Leave it empty: Mailtrap accepts any sender. Only the published site uses it (`no-reply@parkeaweb.me`, see [Deployment](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Deployment)) |
| `PRIMARY_ADMIN_EMAIL`, `PRIMARY_ADMIN_PASSWORD` | The email and password you want for the administrator. Write the password between the single quotes of `.env.example`, for example `PRIMARY_ADMIN_PASSWORD='...'`: without them, dotenv cuts it at a `#`, and it cannot have a single quote itself. The password needs 8 to 20 characters, an uppercase letter, a number and a special character. Set both or neither |
| `SEED_DEMO_ADMIN` | Only for the PARKEA team, who knows the password of the demo administrator `admin@parkea.com`: with `true` and the two values above empty, the seeders create it, only on a database of your computer, and also the demo zone administrator `zona@parkea.com` of the zone Centro, with the same password (HU-32). That password is not written in the repository, so anyone else fills in the two values above |

The other variables already have working values for local use:

| Variable | Default | Used for |
|---|---|---|
| `PORT` | `3000` | Port of the API |
| `NODE_ENV` | `development` | Sequelize environment |
| `JWT_EXPIRES_IN` | `1h` | Lifetime of the session token |
| `FRONTEND_URL` | `http://localhost:5173` | The only address allowed to call the API from a browser (CORS), and the address of the links of the emails |

Install the dependencies, create the database and load the demo data:

```bash
npm ci
npm run db:create
npm run db:migrate
npm run db:seed
```

Run `npm run db:seed` only once: the second time it fails with `Validation error`, because the demo data is already there. To start over, see step 6.

If it stops with `Set PRIMARY_ADMIN_EMAIL and PRIMARY_ADMIN_PASSWORD`, fill in those two values (or, in the PARKEA team, `SEED_DEMO_ADMIN=true`) and run only the seeder of the administrator, because the rest of the demo data is already there:

```bash
npx sequelize-cli db:seed --seed 20260808234824-demo-primary-admin.js
```

The 53 migrations create 22 tables, described in the [Data dictionary](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Data-dictionary). The seeders add the three roles (the migration of the zone administrator already adds `zone_admin`), 4 demo zones with their vehicle types and their spots, the primary administrator and, only in demo mode, the demo zone administrator.

Start the API:

```bash
npm run dev
```

It is ready when it prints `PARKEA server running on http://localhost:3000`. Open http://localhost:3000/api/health: it must answer `{"status":"ok","service":"PARKEA API"}`. While MySQL does not answer, it answers 503 with `"status":"error"` (#378).

## 4. Run the frontend

In a second terminal, from the root of the repository:

```bash
cd frontend
cp .env.example .env
npm ci
npm run dev
```

Open http://localhost:5173.

`frontend/.env` has one variable, `VITE_API_URL=http://localhost:3000/api`: the address of the API.

## 5. Sign in

| Account | How |
|---|---|
| Administrator | The email and password of `PRIMARY_ADMIN_EMAIL` and `PRIMARY_ADMIN_PASSWORD` in `backend/.env` (or `admin@parkea.com` with `SEED_DEMO_ADMIN=true`), at http://localhost:5173/admin/login. It is already verified |
| Zone administrator | Only in demo mode: `zona@parkea.com`, with the password of the demo administrator (HU-32). It manages the zone Centro at http://localhost:5173/admin/login, and reserves as a user at http://localhost:5173/login |
| User | Create an account with "Crear cuenta" at http://localhost:5173/register. Then open the email "Confirma tu correo de PARKEA" in your Mailtrap inbox and select "Confirmar mi correo": from then on the account can sign in. The link works for 24 hours; if it expired, try to sign in, and the page offers "Reenviar correo" |

Every account must accept the terms and the personal data policy (#376): a new account checks the box of the sign-up, and the administrator of the seeders, which has not accepted them, sees them with "Aceptar" the first time it signs in.

## 6. Start over with a clean database

```bash
cd backend
npm run db:reset
```

`db:reset` deletes the whole database with all its data and builds it again with the migrations and the demo data. Use it only on your local database: check that `DATABASE_URL` in `backend/.env` points to `localhost`, never to the Azure database.

## 7. After a `git pull`

- Run `npm ci` in `backend` and in `frontend`, so any new library gets installed.
- Run `npm run db:migrate` in `backend`, so any new migration is applied.

## Available scripts

Backend (inside `backend/`):

| Command | What it does |
|---|---|
| `npm run dev` | Starts the API with nodemon, which restarts it when a file changes |
| `npm start` | Starts the API with plain Node, without restarting on changes |
| `npm test` | Runs the automated tests of the API (Jest and Supertest). They do not need MySQL |
| `npm run lint` | Checks the code with ESLint |
| `npm run test:integration` | Runs the integration tests of the API against MySQL (#373). They delete and build again the database of `TEST_DATABASE_URL`, whose name must end in `_test`; see [Testing](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Testing) |
| `npm run db:create` | Creates the database named in `DATABASE_URL` |
| `npm run db:migrate` | Creates or updates the tables |
| `npm run db:seed` | Loads the demo data (only once) |
| `npm run db:reset` | Deletes the database and builds it again (local only) |
| `npx sequelize-cli db:migrate:undo` | Undoes the last migration |
| `npx sequelize-cli db:seed:undo:all` | Removes the demo data |

Frontend (inside `frontend/`):

| Command | What it does |
|---|---|
| `npm run dev` | Starts the Vite development server at http://localhost:5173 |
| `npm run build` | Builds the production version in `dist/` |
| `npm run preview` | Serves the production build to check it |
| `npm run lint` | Checks the code with ESLint |
| `npm test` | Runs the automated tests of the web app (Jest and React Testing Library). They do not need the API |

## Common problems

| Problem | Cause and fix |
|---|---|
| The API stops with `ECONNREFUSED` | The MySQL service is not running. Start it and run `npm run dev` again |
| The API stops with `PARKEA cannot start:` | A variable of `backend/.env` is missing or wrong, and the message names it: `JWT_SECRET` needs at least 32 characters and cannot be the example value, and `DATABASE_URL` is required (#378). Fix it and run `npm run dev` again |
| `/api/health` answers 503 | MySQL stopped answering after the API started. Start the service again |
| `npm run db:seed` fails with `Validation error` | The demo data is already loaded. Nothing to do, or use `npm run db:reset` to start over |
| `npm run db:create` fails with `Access denied` | The user or password of `DATABASE_URL` is wrong, or the user cannot create databases |
| The web app says "El servidor no respondió. Intenta de nuevo en unos segundos" when signing in | The API is not running, or `VITE_API_URL` in `frontend/.env` does not point to it |
| An email of PARKEA (the confirmation of an account, the password recovery) does not arrive | The `MAILTRAP_*` variables are empty or wrong. On a computer the emails arrive in the Mailtrap inbox, not in a real mailbox. The screen of the password recovery always shows the same message, even when the email could not be sent, so check the API log |
| Sign-in or "¿Olvidaste tu contraseña?" says "Hiciste demasiados intentos" | The attempt limit was reached: 10 failed sign-ins per email or 5 recovery requests per email every 15 minutes (see [API reference](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/API-reference#attempt-limits)). Wait or restart the API, which starts the counts again |

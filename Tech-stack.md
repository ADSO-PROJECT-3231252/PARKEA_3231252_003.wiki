# Tech stack

PARKEA is a single-page web application (React) that talks to a REST API (Node.js and Express), which stores its data in MySQL through the Sequelize ORM.

The versions below come from the `package.json` and `package-lock.json` files of `main` on December 20, 2026 (version `v0.5`, Sprint 5), where both say `0.5.0`. "Declared" is the range written in `package.json`; "Installed" is the exact version that `npm ci` installs from `package-lock.json`.

## Architecture at a glance

| Layer | What it is | Where it lives |
|---|---|---|
| Client | React single-page application, built with Vite and styled with Tailwind CSS | `frontend/` |
| API | REST API with Express. Requests go through routes, then middlewares (authentication and validation), then controllers | `backend/src/` |
| Data | MySQL 8 database, created and changed only through Sequelize migrations | `backend/src/migrations/`, `backend/src/models/` |
| Background jobs | Two timers inside the API process, every 60 seconds: one expires unpaid reservations, the other finishes reservations whose end time has passed and closes open stays after 24 hours | `backend/src/jobs/` |
| External services | Email by SMTP: Mailtrap (a sandbox that captures the emails) on a computer, and Resend (real delivery from `no-reply@parkeaweb.me`) on the published site. OpenStreetMap tiles (maps), Google Fonts (the fonts), Google Maps (the "Ver en el mapa" link of a reservation and the "Ver en Google Maps" link of a parking request) | |

The [Diagrams](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Diagrams) page shows the architecture, components and deployment in detail.

## Frontend

| Technology | Declared | Installed | Used for |
|---|---|---|---|
| React and React DOM | ^19.2.7 | 19.2.8 | User interface |
| Vite | ^8.1.1 | 8.3.4 | Development server and production build |
| Tailwind CSS and `@tailwindcss/vite` | ^4.3.3 | 4.3.3 | Styles. The PARKEA theme is defined with `@theme` in `src/index.css` (there is no `tailwind.config.js`) |
| React Router DOM | ^7.18.1 | 7.18.4 | Routes of the single-page application |
| Axios | ^1.18.1 | 1.20.0 | Calls to the API. `src/services/api.js` adds the token to every request and ends the session when the API rejects it |
| lucide-react | ^1.33.0 | 1.33.0 | Icons |
| Recharts | ^3.10.1 | 3.10.1 | Charts of the administrative dashboard |
| Leaflet | ^1.9.4 | 1.9.4 | Interactive maps with OpenStreetMap tiles |
| React Leaflet | ^5.0.0 | 5.0.0 | React components for the zones map and the location picker |

Development only: ESLint ^10.6.0 (installed 10.14.0) with `@eslint/js` ^10.0.1, `eslint-plugin-react-hooks` ^7.1.1, `eslint-plugin-react-refresh` ^0.5.3 (installed 0.5.7) and `globals` ^17.7.0 (installed 17.8.0); `@vitejs/plugin-react` ^6.0.3 (installed 6.0.4); PostCSS ^8.5.31, which the style tests use to read `index.css` (#431); and the types `@types/react` and `@types/react-dom`.

Tests, development only (Sprint 2, card #240): Jest ^30.5.2 with `jest-environment-jsdom` (a browser simulated in Node), React Testing Library (`@testing-library/react` ^16.3.3, `@testing-library/jest-dom` ^6.9.1, `@testing-library/user-event` ^14.6.8 and `@testing-library/dom` ^10.4.2), and `babel-jest` with `@babel/preset-env` and `@babel/preset-react` ^7.29.7, so Jest understands JSX. `babel.config.cjs` is only used by Jest; Vite builds the app on its own. See [Testing](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Testing).

Fonts are loaded from Google Fonts in `frontend/index.html`: Barlow, Barlow Condensed and IBM Plex Mono. See [Design system](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Design-system).

## Backend

| Technology | Declared | Installed | Used for |
|---|---|---|---|
| Express | ^5.2.1 | 5.2.1 | Web framework of the REST API |
| Sequelize | ^6.37.8 | 6.37.8 | ORM: models, associations and transactions |
| mysql2 | ^3.23.1 | 3.23.1 | MySQL driver used by Sequelize |
| jsonwebtoken | ^9.0.3 | 9.0.3 | Session tokens (JWT), valid for 1 hour |
| bcrypt | ^6.0.0 | 6.0.0 | Password hashing (10 salt rounds) |
| express-validator | ^7.3.2 | 7.3.2 | Validation of request bodies |
| express-rate-limit | ^8.7.1 | 8.7.1 | Attempt limits on sign-in, sign-up, password recovery and, per account, on the parking requests, the photos, the reviews, the PQRS and the invitations (#191). See [API reference](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/API-reference#attempt-limits) |
| Helmet | ^8.3.0 | 8.3.0 | HTTP security headers |
| cors | ^2.8.6 | 2.8.6 | Only the frontend address (`FRONTEND_URL`) can call the API from a browser |
| dotenv | ^17.4.2 | 17.4.2 | Reads `backend/.env` |
| Nodemailer | ^10.1.7 | 10.1.7 | Sends the emails by SMTP (verification, password recovery, the answer to a parking request, the invitation to a zone and the answer to a PQRS): to Mailtrap on a computer, through Resend on the published site (#241) |
| uuid | ^14.0.1 | 14.0.1 | Ids of the demo zones in the seeders |

Development only: sequelize-cli ^6.6.5 (migrations and seeders), nodemon ^3.1.14 (restarts the API when a file changes), ESLint ^10.6.0 (installed 10.14.0) with `@eslint/js` ^10.0.1 and `globals` ^17.7.0 (installed 17.8.0), Jest ^30.5.2 and Supertest ^7.3.1 (automated tests, see [Testing](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Testing)).

## Runtime and database

| Item | Local development | Hosted version (Azure) |
|---|---|---|
| Node.js | 22.13 or a later 22, or 24 and newer: `engines` in both `package.json` (#380). The team uses 24.15.0 | Node 22 LTS |
| MySQL | 8.0 or newer | Azure Database for MySQL flexible server, MySQL 8.4 |
| Character set and collation | `utf8mb4`, with the server's default collation (`utf8mb4_0900_ai_ci` on MySQL 8 with its default settings) | `utf8mb4`, with the server's default collation |

See [Getting started](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Getting-started) and [Deployment](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Deployment).

## Tools

| Tool | Used for |
|---|---|
| Git and GitHub | Version control, pull requests, issues and this wiki |
| GitHub Projects | The Scrum board (see [Project management](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Project-management)) |
| VS Code | Main editor |
| Postman | Manual API tests |
| MySQL Workbench | Checking the database during tests |
| Figma | Screen mockups |
| draw.io | The project diagrams |
| Azure CLI | Publishing the hosted version |

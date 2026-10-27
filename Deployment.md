# Deployment

PARKEA is published on Microsoft Azure, with the Azure for Students subscription. This page explains how the hosted version is built and how to publish a new version. The same guide is in the repository as `docs/deployment.md` (branch `integration/sprint-1`).

## Live URLs

| Part | URL |
|---|---|
| Web app | https://parkea-web-sena-gcf8d5ggfcdncyam.chilecentral-01.azurewebsites.net |
| API | https://parkea-api-sena-c2bjcbhqg7f3epfz.chilecentral-01.azurewebsites.net/api |
| Health check | https://parkea-api-sena-c2bjcbhqg7f3epfz.chilecentral-01.azurewebsites.net/api/health |

The apps use the free plan, which sleeps after about 20 minutes without visits. The first visit after that takes 30 to 60 seconds; then the site works normally.

## How it is built

All the resources are in the resource group `parkea-rg`, region **Chile Central**.

| Resource | Name | Plan | What it does |
|---|---|---|---|
| Azure Database for MySQL (flexible server) | `parkea-db-sena` | Burstable B1ms, 20 GiB, MySQL 8.4 | Database `parkea_db` (`utf8mb4`). Connections are encrypted (TLS) |
| App Service plan | `parkea-plan` | Free F1, Linux | Runs the two apps below |
| App Service (web app) | `parkea-api-sena` | Node 22 LTS | The API (Express) |
| App Service (web app) | `parkea-web-sena` | Node 22 LTS | The web app: the React build, served with PM2 |

The [deployment diagram](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Diagrams#3-deployment) shows how they connect.

Why it is built this way:

- The subscription only allows five regions: North Central US, West US, Canada Central, Chile Central and France Central. The MySQL server could not be created in North Central US, so everything was created in Chile Central, the closest allowed region to Colombia.
- Azure Static Web Apps is not available in any of the allowed regions, so the web app runs as a second App Service on the same free plan.
- Both apps accept HTTPS only (HTTP is redirected to HTTPS), and FTP access is turned off.
- **Azure is not connected to GitHub.** A push or a merge does not change the live site. It only changes when someone runs the deploy steps below.

## What code runs there

- The live site runs the code of the branch that was last deployed. For Sprint 1 that is `integration/sprint-1`.
- App changes follow the normal flow: personal branch, pull request to `frontend` or `backend`, review, merge (see [Git workflow and conventions](https://github.com/ADSO-PROJECT-3231252/PARKEA_3231252_003/wiki/Git-workflow-and-conventions)). To publish them, merge `frontend` and `backend` into the branch you deploy from, and then deploy.
- Changes that only matter for the hosted version, such as the encrypted database connection in `backend/src/config/config.js`, go directly to the branch you deploy from.

## Before the first deploy

1. Access to the Azure subscription that owns `parkea-rg`.
2. Node 22 and the repository cloned, with `npm ci` run in `backend` and in `frontend`.
3. Azure CLI. Install it from PowerShell:

   ```
   winget install -e --id Microsoft.AzureCLI
   ```

   Then close VS Code completely, open it again, and check it in Git Bash:

   ```
   az version
   ```

4. Sign in. A window or the browser opens: choose the account of the subscription and then **Azure for Students**.

   ```
   az login
   ```

   If the sign-in window never appears, use `az login --use-device-code`.

Run every command below in **Git Bash**, from the root of the repository, on the branch you deploy from.

## Environment variables

They are set in the Azure portal: web app, **Settings > Environment variables > App settings**. Their values are never written in the repository or in this wiki.

After adding or editing a variable, click **Apply** in the small panel, then **Apply** again at the bottom of the list, and confirm. If the second **Apply** is skipped, the change is lost.

### API (`parkea-api-sena`)

| Name | Value |
|---|---|
| `NODE_ENV` | `production` |
| `DATABASE_URL` | `mysql://parkeaadmin:<password>@parkea-db-sena.mysql.database.azure.com:3306/parkea_db` |
| `JWT_SECRET` | A long random value, different from any local one |
| `JWT_EXPIRES_IN` | `1h` |
| `FRONTEND_URL` | The web app URL, with `https://` and without a final `/` |
| `MAILTRAP_HOST`, `MAILTRAP_PORT`, `MAILTRAP_USER`, `MAILTRAP_PASS` | The values of the Mailtrap sandbox |
| `TZ` | `America/Bogota`, so "today" in the dashboard starts at midnight in Colombia |
| `SCM_DO_BUILD_DURING_DEPLOYMENT` | `true`. Azure runs `npm install` on Linux, which `bcrypt` needs |

Do not set `PORT`: Azure provides it.

To create a new `JWT_SECRET`:

```
node -e "console.log(require('crypto').randomBytes(48).toString('hex'))"
```

### Web app (`parkea-web-sena`)

The web app has no variables in Azure. The API address is written into the build from `frontend/.env.production.local`, on the computer that builds it. Git ignores that file.

The web app has this **startup command** (Settings > Configuration > General settings):

```
pm2 serve /home/site/wwwroot --no-daemon --spa
```

`--spa` answers `index.html` for any route, so reloading a page such as `/zones` works.

## Deploy the API

1. Make sure everything is committed. Only committed files are deployed.

   ```
   git status
   ```

2. Package the `backend` folder. The zip is created outside the repository and includes neither `node_modules` nor `.env`.

   ```
   git archive --format=zip -o ../parkea-backend.zip HEAD:backend
   ```

3. Upload it. It takes a few minutes, because Azure runs `npm install` and restarts the API.

   ```
   az webapp deploy --resource-group parkea-rg --name parkea-api-sena --src-path ../parkea-backend.zip --type zip
   ```

4. Open the health check URL. It must answer `{"status":"ok","service":"PARKEA API"}`.

## Deploy the web app

If the API also changed, deploy the API first.

1. Point the build at the hosted API. This is needed only once per computer.

   ```
   echo "VITE_API_URL=https://parkea-api-sena-c2bjcbhqg7f3epfz.chilecentral-01.azurewebsites.net/api" > frontend/.env.production.local
   ```

2. Build:

   ```
   cd frontend
   ```

   ```
   npm run build
   ```

3. Package the `dist` folder with the Windows `tar`, which can create zip files:

   ```
   cd dist
   ```

   ```
   /c/Windows/System32/tar.exe -a -c -f ../../../parkea-frontend.zip *
   ```

4. Go back to the root and upload it:

   ```
   cd ../..
   ```

   ```
   az webapp deploy --resource-group parkea-rg --name parkea-web-sena --src-path ../parkea-frontend.zip --type zip
   ```

5. Open the web app URL and reload it with Ctrl + F5.

## Database changes

New migrations must run on the hosted database before (or right after) deploying the API that needs them. From the root of the repository:

```
cd backend
```

```
export DATABASE_URL='mysql://parkeaadmin:<password>@parkea-db-sena.mysql.database.azure.com:3306/parkea_db'
```

```
npx sequelize-cli db:migrate --env production
```

Only on an empty database, load the initial data:

```
npx sequelize-cli db:seed:all --env production
```

Always finish with:

```
unset DATABASE_URL
```

Never run `npm run db:reset` against the hosted database: it deletes the whole database.

The database firewall only accepts the IP addresses listed in **parkea-db-sena > Networking**. If the commands fail with `ETIMEDOUT` or `ECONNREFUSED`, add your current IP there with **Add current client IP address** and save.

The hosted database is separate from everyone's local database. Everything done on the live site stays there.

## Free plan and costs

- Each app has a daily CPU quota of 60 minutes. Normal use is far below it. Do not run load tests on the live site: if the quota runs out, the app stops until the next day.
- The cost today is 0: the apps use the Free F1 plan, and the MySQL server (B1ms, 20 GiB) is covered by the student offer of 750 hours per month for 12 months. The subscription has no credit card, so it can never charge money; if the 100 USD credit ran out, Azure would stop the services.
- A custom domain is not possible on the Free F1 plan; it needs the Basic B1 plan, which is paid with the credit.

To stop or start an app: web app, **Overview**, **Stop** or **Start**.

## Troubleshooting

| Problem | Cause and fix |
|---|---|
| Signing in shows "Ocurrió un error inesperado. Intenta de nuevo" and the browser console says "blocked by CORS policy" | `FRONTEND_URL` of the API is missing or different from the web app URL. Fix it and click **Apply** twice |
| `az: command not found` | VS Code was open while Azure CLI was installed. Close VS Code completely, or restart the computer |
| Migrations fail with `ETIMEDOUT` | Your IP is not in the database firewall. See [Database changes](#database-changes) |
| Creating a resource fails with "policy violation" | The region is not allowed. Use one of the allowed regions above |
| The API does not start | Read the live log: `az webapp log tail --resource-group parkea-rg --name parkea-api-sena` (stop it with Ctrl + C) |

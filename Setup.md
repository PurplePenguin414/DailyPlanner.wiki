## What you need

- A machine with Docker and Docker Compose v2 (`docker compose`)
- An HTTPS reverse proxy if you will reach it from outside your own machine

The compose file publishes the container on `127.0.0.1:3015` (host) to port `3000` (container), so the app is only reachable from the host itself unless you put a proxy in front.

## Steps

1. Get the code and open the folder.
2. Create the shared Docker network the compose file expects. The file lists `apps-net` as an **external** network, so Compose will refuse to start until it exists:
   ```
   docker network create apps-net
   ```
3. Create your settings file without overwriting an existing one:
   ```
   cp -n .env.example .env
   ```
4. Edit `.env`. At minimum set `SESSION_SECRET`, `DEFAULT_USERNAME`, `DEFAULT_PASSWORD` and `APP_URL`. See [[Configuration]].
5. Start it:
   ```
   docker compose up -d --build
   ```
6. Check the log:
   ```
   docker compose logs --tail 20
   ```
   You should see `Daily Planner running on port 3000`. If you did not set a Discord webhook you will also see `Job pings: DISCORD_JOBS_WEBHOOK_URL not set — pings disabled.` That is normal.
7. Open the app and log in with the username and password from `.env`.
8. Open Settings and use **Change Password**.

## How the first login works

There is no password hash in `.env`. On first start, if the `users` table is empty, the app creates one user from `DEFAULT_USERNAME` and `DEFAULT_PASSWORD` and hashes the password itself (bcrypt). The log then prints a reminder to change it. After that the two variables are not used.

## Container details

- Image: `node:20-slim`, with `python3`, `make`, `g++` and `tzdata` installed so `better-sqlite3` can build
- `TZ` is set to `America/Detroit` in the Dockerfile; change it to your own zone
- The `./data` folder is mounted into the container, and the database is created there on first run

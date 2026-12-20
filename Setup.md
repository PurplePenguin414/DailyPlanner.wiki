# Setup

## Requirements

- A server or computer with Docker and Docker Compose v2 (`docker compose`)
- An HTTPS reverse proxy if you will use it away from your own machine

## Steps

1. Clone the repository and open the folder.
2. Create your settings file without overwriting an existing one:
   ```
   cp -n .env.example .env
   ```
3. Fill in `.env` (see [[Configuration]]). At minimum, set the session secret and the login password hash. If you write a bcrypt hash into `.env`, write every `$` as `$$`; Docker Compose treats `$` as a variable marker and silently corrupts the hash otherwise.
4. Start it:
   ```
   docker compose up -d --build
   ```
5. Check the log:
   ```
   docker compose logs --tail 20
   ```
   You should see the app report that it is running on its port. If you did not set a Discord webhook, expect a note that job pings are disabled; that is normal.
6. Open it in a browser and log in.

## If it talks to other apps

Containers that call each other (the dashboard reading this app's tasks, this app reading the health tracker) must be on a shared Docker network and address each other by container name and internal port, not by the host-mapped port. Put the network in an untracked `docker-compose.override.yml` so a `git pull` never removes it. See [[Integrations]].

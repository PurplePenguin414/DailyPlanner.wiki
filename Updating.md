# Updating

```
git pull
docker compose build && docker compose up -d
```

Your `.env` and data folder are not tracked by git, so a pull does not touch them.

## Rules that save time

- **Fixes go in GitHub, not only on the server.** If you deploy with `git reset --hard origin/main`, anything edited by hand on the server is wiped. Server-specific settings, such as a shared Docker network, belong in an untracked `docker-compose.override.yml`.
- **Bump the cache-busting number** (`?v=N`) on every changed JS or CSS file. Otherwise the browser keeps serving the old file and it looks as if the feature does not exist. Hard-refresh after deploying.
- If a change touches the database schema, see [[Troubleshooting]] for how migrations are tested.

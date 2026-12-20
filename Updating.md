On the server, in the app's folder:

```
git fetch origin && git reset --hard origin/main
docker compose up -d --build
```

`git reset --hard` discards local edits to tracked files. Your `.env` and the `data` folder are not tracked, so they are left alone.

## Rules that save time

- **Fixes go in GitHub, not only on the server.** The reset above wipes anything edited by hand on the server.
- **Bump the `?v=N` on every changed JS or CSS file** in `index.html`. Otherwise the browser keeps the old file and the feature looks as if it does not exist. Hard-refresh after deploying.
- New database tables and columns are added automatically on start. Look at the log afterwards, for example `docker logs daily-planner --tail 10`; a migration prints a line such as `Migrated day_entries table`.
- A one-off `docker network connect` is lost when the container is recreated. Keep the shared network in the compose setup (the repo's compose file already lists `apps-net`).

See `SECURITY.md` in the repository for how to report a problem.

- **One login.** On first start the app creates the user from `DEFAULT_USERNAME` and `DEFAULT_PASSWORD` and stores only a bcrypt hash in its database. Change the password in the app after the first login. The session cookie is HTTP-only and lasts 30 days; sessions are kept in memory, so a restart logs you out.
- **Routes with their own keys instead of a login** (anyone holding the key can read what it exposes):
  - the iCal feed, `ICAL_FEED_KEY`, passed in the feed address, so **the feed address is a secret**. It shows your calendar, including job follow-ups and calls.
  - the widget endpoint, `WIDGET_API_KEY`
  - the tasks endpoint the Dashboard app uses, `DASHBOARD_API_KEY`
  Each answers 503 if its key is not set and 401 for a wrong key. Rotate a key by changing it in `.env` and restarting.
- The Google Calendar link asks for read-only access.
- Serve only over HTTPS and keep the container port bound to `127.0.0.1`.
- Never commit `.env`. Keep `data/` and backups private; they hold your schedule and job-search notes.
- There is no built-in rate limiting.

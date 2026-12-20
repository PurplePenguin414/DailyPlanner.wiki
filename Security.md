# Security

See `SECURITY.md` in the repository for how to report a problem.

- Single-user password login (bcrypt hash) with a session cookie.
- Separate keys for the iCal feed, the widget API and each app-to-app API. Treat them like passwords and rotate any that is exposed.
- Serve only over HTTPS.
- Never commit `.env`.
- Anyone who has the iCal feed URL (it contains its key) can read your calendar. Do not share it.

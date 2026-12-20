# Backups and Data

All data is in a SQLite database inside the mounted data folder. **Do not copy the live `.db` file.** A copy taken while the app is writing can be corrupt.

Use SQLite's own online backup instead, for example `sqlite3 data/<file>.db ".backup '/path/to/backup.db'"`, run from cron into a dated file in a backups folder. Back up that folder with your normal backup tool.

Also keep a copy of `.env`; it holds your keys and the hash of your password.

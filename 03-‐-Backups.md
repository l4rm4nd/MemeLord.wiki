# General Backup Strategy
The `./volume-data/` Docker bind mount volume holds all application data.

Within this bind mount directory, you will typically find:

- The `/database/db.sqlite3` file if `sqlite3` is used as database engine (default)
- The `/database/psql/` directory, which holds your PostgreSQL database data if `postgres` is used as database engine
- The `/media/` directory, which holds your uploaded media (images, videos)

Therefore, by backing up this bind mount volume, all application data is saved.

> [!WARNING]
> Read the official [SQLite3 documentation](https://sqlite.org/backup.html) or [PostgreSQL documentation](https://www.postgresql.org/docs/current/backup.html) regarding backups.
# General Backup Strategy
The `./volume-data/` Docker bind mount volume typically holds all application data.

Within this bind mount directory, you will typically find:

- The `/database/db.sqlite3` file if `sqlite3` is used as database engine (default)
- The `/database/psql/` directory, which holds your PostgreSQL database data if `postgres` is used as database engine
- The `/media/` directory, which holds your uploaded media (images, videos) if `local` storage provider is used (default)

Therefore, by backing up this bind mount volume, all application data is saved.

> [!NOTE]
> If you use a different storage provider than `local`, the uploaded media is stored at the storage provider.
>
> For `s3`, the data persists on the configured S3 bucket (e.g. on AWS or your Minio instance)

> [!WARNING]
> Read the official [SQLite3 documentation](https://sqlite.org/backup.html) or [PostgreSQL documentation](https://www.postgresql.org/docs/current/backup.html) regarding backups.

# Backups via Admin Panel

The Django admin panel provides a convenient way to export uploaded media files with their metadata as ZIP.

## Creating a Backup

1. Navigate to the Media section in the Django admin panel at `/admin/myapp/media/`
2. Select the media items you want to backup (or use "Select all" to backup everything)
3. Choose "Download selected media as ZIP (with JSON metadata)" from the Actions dropdown
4. Click "Go"

The downloaded `media_backup.zip` will contain:
- All media files organized in their original folder structure (memes/user_X/...)
- A metadata.json file with all database records for the selected media

## Restoring a Backup

To restore media to a new MemeLord instance, follow these steps in order:

### Step 0: Exec into the MemeLord container
```bash
docker exec -it memelord bash
```

### Step 1: Export Users and Groups (on old instance)
```bash
# Export users and groups from the old instance
python3 manage.py dumpdata auth.user --indent 2 > /app/database/users.json
python3 manage.py dumpdata auth.group --indent 2 > /app/database/groups.json

# then inspect your mount database volume (old instance) and copy the json files
# you must copy the json files onto the new instance's mount database volume
```

### Step 2: Import Users and Groups (on new instance)
```bash
# Import users and groups into the new instance
python3 manage.py loaddata /app/database/users.json
python3 manage.py loaddata /app/database/groups.json
```

### Step 3: Restore Media Files (on new instance)
```bash
# copy the media_backup.zip onto the mount volume and move it
mv /app/database/media_backup.zip /app/media/.
# extract it
cd /app/media && unzip media_backup.zip

# This will create:
# - memes/user_1/...
# - memes/user_2/...
# - metadata.json
```

### Step 4: Import Media Metadata (on new instance)
```bash
# Load the media records into the database
cd /app
python3 manage.py loaddata /app/media/metadata.json
```

### Important Notes

- Order matters: Always import users before importing media metadata, as media records reference user accounts
- Tip: If you are also using Tags and Albums, export and import those before the media:
```bash
python3 manage.py dumpdata myapp.tag myapp.album --indent 2 > tags_albums.json
python3 manage.py loaddata tags_albums.json
```
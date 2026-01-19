## General Backup Strategy

The `./volume-data/` Docker bind mount volume contains all critical application data.

### What's in the Volume?

Within the bind mount directory, you will find:

- **`/database/db.sqlite3`** - SQLite database file (if using `sqlite3` engine - default)
- **`/database/psql/`** - PostgreSQL data directory (if using `postgres` engine)
- **`/media/`** - Uploaded media files (images, videos) (if using `local` storage - default)

> [!TIP]
> By backing up the entire `./volume-data/` directory, you preserve all application data in one go.

### External Storage Considerations

> [!NOTE]
> If you use a different storage provider than `local`, uploaded media is stored externally:
> - **S3**: Data persists on your configured S3 bucket (AWS S3, MinIO, etc.)
> - **Azure/GCS/Dropbox**: Data stored on respective cloud platforms
> 
> In these cases, you only need to backup the database, as media files are already stored remotely.

### Database-Specific Backup Warnings

> [!WARNING]
> For production databases, follow official backup procedures:
> - **SQLite3**: [Official SQLite Backup Documentation](https://sqlite.org/backup.html)
> - **PostgreSQL**: [Official PostgreSQL Backup Documentation](https://www.postgresql.org/docs/current/backup.html)

---

## Backups via Admin Panel

The Django admin panel provides a convenient export feature that creates a complete, portable backup of selected media with all related data.

### What Gets Exported?

The export creates a single ZIP file containing:

- **`media/`** - All media files in their original folder structure (`memes/user_X/...`)
- **`fixtures/`** - Complete database fixtures in JSON format:
  - `groups.json` - User groups and permissions
  - `users.json` - User accounts (passwords excluded for security)
  - `tags.json` - All tags associated with the selected media
  - `media.json` - Media records with metadata and relationships
  - `comments.json` - All comments on the selected media
- **`README.md`** - Detailed restoration instructions
- **`summary.json`** - Backup statistics and metadata

### Creating a Backup

**Step 1:** Navigate to the Media admin section
```
https://your-domain.com/admin/myapp/media/
```

**Step 2:** Select the media items you want to backup
- Use checkboxes to select specific items
- Or click "Select all" in the top-left to backup everything (recommended)

**Step 3:** Execute the backup action
1. Open the **Actions** dropdown menu
2. Select **"Download selected media as ZIP (with all fixtures)"**
3. Click **"Go"**

**Step 4:** Save the downloaded file
- The file will be named `memeloard_backup.zip`
- Store it securely in your backup location

> [!TIP]
> This backup method works with **all storage backends** (local, S3, Azure, GCS, SFTP, Dropbox, FTP).
> The export will fetch files from your configured storage and bundle them in the ZIP.

---

## Restoring a Backup

Follow these steps to restore a backup to a new or existing MemeLoard instance.

### Prerequisites

- A running MemeLoard instance (Docker container or standalone)
- The `memeloard_backup.zip` file
- Admin/shell access to the server

### Step 1: Access the Container

If using Docker:
```bash
docker exec -it memelord bash
```

### Step 2: Upload and Extract the Backup

Copy the backup ZIP to the container and extract it:

```bash
# Copy backup to container (from host)
docker cp memeloard_backup.zip memelord:/tmp/

# Inside container - extract to temporary location
cd /tmp
unzip memeloard_backup.zip -d restore/
cd restore/
```

### Step 3: Restore Media Files

Copy media files to the correct location:

```bash
# Copy media files to MEDIA_ROOT
cp -r media/* /opt/app/media/

# Verify files are in place
ls -la /opt/app/media/memes/
```

### Step 4: Load Database Fixtures

**CRITICAL:** Load fixtures in the exact order below to respect foreign key dependencies.

```bash
# Navigate to your Django project
cd /opt/app

# 1. Load groups (no dependencies)
python3 manage.py loaddata /tmp/restore/fixtures/groups.json

# 2. Load users (depends on groups)
python3 manage.py loaddata /tmp/restore/fixtures/users.json

# 3. Load tags (no dependencies)
python3 manage.py loaddata /tmp/restore/fixtures/tags.json

# 4. Load media (depends on users)
python3 manage.py loaddata /tmp/restore/fixtures/media.json

# 5. Load comments (depends on media and users)
python3 manage.py loaddata /tmp/restore/fixtures/comments.json
```

> [!IMPORTANT]
> **Loading order matters!** Always follow: groups → users → tags → media → comments

### Step 5: Generate Thumbnails (Optional)

Thumbnails are not exported and can be manually re-created:

```bash
python3 manage.py generate_thumbnails
```

> [!TIP]
> On each container start, an automatic thumbnail creation process is running. So there is no need to manually create thumbnails

### Step 6: Clean Up

```bash
# Remove temporary files
rm -rf /tmp/restore/
rm /tmp/memeloard_backup.zip
```
---

## Troubleshooting

### Foreign Key Errors

**Problem:** `IntegrityError: FOREIGN KEY constraint failed`

**Solution:**
- Ensure you loaded fixtures in the correct order (groups → users → tags → media → comments)
- Check that all referenced objects exist before loading dependent fixtures
- Use `--ignorenonexistent` flag if some references are intentionally missing

### Duplicate Key Errors

**Problem:** `IntegrityError: UNIQUE constraint failed`

**Solution:**
- IDs in fixtures conflict with existing database records
- Either restore to a fresh database, or manually edit fixture files to use different IDs
- Consider exporting existing data before importing new fixtures

### Missing Files

**Problem:** Media records exist but files are missing (broken images)

**Solution:**
- Verify `MEDIA_ROOT` setting matches extraction location
- Check file permissions (should be readable by web server: `644` for files, `755` for directories)
- Ensure storage backend configuration matches original instance
- Re-extract media files from backup ZIP

### Permission Denied

**Problem:** Cannot write files during extraction

**Solution:**
```bash
# Fix media directory permissions
chown -R www-data:www-data /app/media/
chmod -R 755 /app/media/
```

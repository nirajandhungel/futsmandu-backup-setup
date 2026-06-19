# Futsmandu — PostgreSQL → Google Drive Backup Setup

Status as of 2026-06-19: **Working.** First manual backup ran successfully
(`Backup completed: 2026-06-19`). Cron NOT yet added — do that next.

---

## 1. What's installed / configured

| Item | Value |
|---|---|
| VPS Postgres container name | `futsmandu-db` |
| Postgres image | `postgres:16-alpine` |
| DB name | `futsmandu` |
| DB user | `futsmandu_user` |
| Postgres port binding | `127.0.0.1:5432:5432` (host-local only, not public) |
| rclone remote name | `gdrive` |
| rclone remote type | Google Drive (`drive`), scope `drive` (full access) |
| Drive backup folder | `gdrive:futsmandu-backups` |
| Backup script location | `/opt/futsmandu/scripts/backup-db.sh` |
| Local backup staging dir | `/opt/futsmandu/backups` |
| Env file (DB password etc.) | `/opt/futsmandu/.env` |
| Log file | `/var/log/futsmandu-backup.log` |
| Retention | 5 days, both local and remote |

## 2. rclone — how it got configured (for reference if you ever redo it)

Headless VPS = no browser, so the auth flow needs **two machines**:

1. On VPS: `rclone config` → `n` (new remote) → name `gdrive` → storage
   type `24` (Google Drive) → leave `client_id` / `client_secret` blank →
   scope `1` (full access — **not** 2, not drive.file) → leave
   `service_account_file` blank → advanced config `n` → "Use web browser
   to automatically authenticate?" → **`n`** (VPS has no browser).
2. VPS prints a command like `rclone authorize "drive" "<base64-blob>"`.
3. On your **laptop** (Kali), install rclone if missing
   (`sudo apt install rclone`), then run that exact command VPS gave you:
   `rclone authorize "drive" "<that blob>"`.
4. It opens a browser on your laptop, you log into the Google account you
   want backups stored in, and it prints a long `config_token` JSON blob.
5. Paste that blob back into the VPS `rclone config` prompt at
   `config_token>`.
6. "Configure as Shared Drive?" → `n`. Save → `y`.

Verify it worked:
```bash
rclone lsd gdrive:
rclone about gdrive:
```

**Mistake made and fixed along the way:** scope was accidentally set to
`2` (read-only) partway through — this would have made uploads silently
fail. Final saved config has scope `drive` (full access), which is
correct. If you ever run `rclone config` → `e` (edit) → `gdrive` again,
double check scope is `1`/`drive`, not `2`/`drive.readonly`.

## 3. The `.env` bug that broke the first run

Error seen:
```
/opt/futsmandu/.env: line 77: Dhungel: command not found
```

Cause: a line in `/opt/futsmandu/.env` had a space in an unquoted value —
something like:
```
ADMIN_SEED_NAME=Nirajan Dhungel
```
When you `source` a `.env` file in bash, unquoted values with spaces get
split and bash tries to *execute* the second word (`Dhungel`) as a
command. Fix is to quote any value containing spaces:
```
ADMIN_SEED_NAME="Nirajan Dhungel"
```
Apply this to any other `.env` line with a space in the value (names,
addresses, multi-word strings).

## 4. The working backup script

Path: `/opt/futsmandu/scripts/backup-db.sh`

```bash
#!/usr/bin/env bash
# /opt/futsmandu/scripts/backup-db.sh
set -euo pipefail

# ── Config ──────────────────────────────────────────────────────────────
CONTAINER="futsmandu-db"
DB_USER="${DB_USER:-futsmandu_user}"
DB_NAME="${DB_NAME:-futsmandu}"
BACKUP_DIR="/opt/futsmandu/backups"
GDRIVE_REMOTE="gdrive:futsmandu-backups"
RETENTION_DAYS=5
DATE=$(date +%F)                      # e.g. 2026-06-19
FILENAME="futsmandu-${DATE}.sql.gz"
LOCAL_PATH="${BACKUP_DIR}/${FILENAME}"
LOG_FILE="/var/log/futsmandu-backup.log"

log() { echo "[$(date '+%F %T')] $1" | tee -a "$LOG_FILE"; }

# Load DB password from .env (quote any multi-word values inside it!)
set -a
source /opt/futsmandu/.env
set +a
export PGPASSWORD="${DB_PASSWORD:?DB_PASSWORD not set in .env}"

mkdir -p "$BACKUP_DIR"

log "Starting backup: ${FILENAME}"

# ── Dump + compress in one pipe (no intermediate uncompressed file) ──────
if ! docker exec -e PGPASSWORD="$DB_PASSWORD" "$CONTAINER" \
    pg_dump -U "$DB_USER" -d "$DB_NAME" --no-owner --no-acl \
    | gzip -9 > "$LOCAL_PATH"; then
  log "ERROR: pg_dump failed"
  rm -f "$LOCAL_PATH"
  exit 1
fi

# Sanity check: gzip integrity + non-trivial size
if ! gzip -t "$LOCAL_PATH" 2>/dev/null; then
  log "ERROR: backup file is corrupt (gzip test failed)"
  exit 1
fi

SIZE=$(stat -c%s "$LOCAL_PATH")
if [ "$SIZE" -lt 1024 ]; then
  log "ERROR: backup suspiciously small (${SIZE} bytes) — aborting upload"
  exit 1
fi

log "Dump OK: ${FILENAME} (${SIZE} bytes)"

# ── Upload to Google Drive ────────────────────────────────────────────────
if ! rclone copy "$LOCAL_PATH" "$GDRIVE_REMOTE" --quiet; then
  log "ERROR: rclone upload failed"
  exit 1
fi

log "Uploaded to ${GDRIVE_REMOTE}/${FILENAME}"

# ── Prune: keep last N days, both local and remote ────────────────────────
find "$BACKUP_DIR" -name "futsmandu-*.sql.gz" -mtime +"$RETENTION_DAYS" -delete
log "Pruned local backups older than ${RETENTION_DAYS} days"

CUTOFF_DATE=$(date -d "-${RETENTION_DAYS} days" +%F)
rclone lsf "$GDRIVE_REMOTE" --format "tp" | while IFS=';' read -r modtime fname; do
  file_date=$(echo "$fname" | grep -oP '\d{4}-\d{2}-\d{2}')
  if [[ -n "$file_date" && "$file_date" < "$CUTOFF_DATE" ]]; then
    rclone deletefile "${GDRIVE_REMOTE}/${fname}"
    log "Deleted remote: ${fname}"
  fi
done

log "Backup completed successfully: ${FILENAME}"
```

Note: this version pulls `DB_PASSWORD` from `.env` and passes it into
`docker exec` explicitly via `-e PGPASSWORD=...`, instead of relying on
`export PGPASSWORD` alone reaching into the container — the version you
last ran successfully (`./backup.sh`) used a simpler inline form; this
merged version is the more correct one of the two you've now run and is
the one to keep going forward. Overwrite the file with this content to
standardize on one canonical script.

```bash
chmod +x /opt/futsmandu/scripts/backup-db.sh
```

## 5. Still TODO (not done yet)

- [ ] **Add the cron job** — nothing is scheduled yet, only manual runs
      have happened so far:
      ```bash
      crontab -e
      ```
      add:
      ```
      30 2 * * * /opt/futsmandu/scripts/backup-db.sh >> /var/log/futsmandu-backup.log 2>&1
      ```
- [ ] **Test a real restore** — you've only run the backup direction.
      Until you've pulled a `.sql.gz` back down and restored it into a
      throwaway container, you don't actually know the backup works.
      ```bash
      rclone copy gdrive:futsmandu-backups/futsmandu-2026-06-19.sql.gz /tmp/
      docker run -d --name pg-restore-test -e POSTGRES_PASSWORD=test postgres:16-alpine
      sleep 5
      gunzip -c /tmp/futsmandu-2026-06-19.sql.gz | docker exec -i pg-restore-test psql -U postgres
      docker exec -it pg-restore-test psql -U postgres -c "\dt"
      docker rm -f pg-restore-test
      ```
- [ ] **Decide on media/R2 backup** — Postgres backup does not cover
      venue photos / KYC docs stored in Cloudflare R2. If R2 has its own
      durability guarantees you're relying on, that's fine — just a
      conscious decision, not an oversight.
- [ ] **Failure notification** — right now if cron fails silently, you
      won't know. Cheapest fix: a free [healthchecks.io](https://healthchecks.io)
      ping at the end of the script (`curl -fsS https://hc-ping.com/<uuid> >/dev/null`).
- [ ] Optionally encrypt the dump before upload (`gpg --symmetric`) since
      it contains user emails/phones/booking data — your call given it's
      a Drive account only you control.

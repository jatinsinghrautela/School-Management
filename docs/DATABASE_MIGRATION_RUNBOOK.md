# SchoolGlass database migration runbook

**Migration completed:** 21 December 2026  
**Production database:** TiDB Cloud Serverless  
**Application:** SchoolGlass / Orbit School  
**Repository:** [jatinsinghrautela/School-Management](https://github.com/jatinsinghrautela/School-Management)

> **Current-state notice:** The production database is now TiDB Cloud. Aiven MySQL references in older deployment notes describe the retired arrangement only. Do not reuse old Aiven endpoints, usernames, CA certificates, allowlists, credentials, pricing assumptions or service controls.

## 1. Executive summary

The SchoolGlass production database was migrated to TiDB Cloud Serverless. The data was prepared and validated from the local Docker MySQL 8.4 source database, then imported into the TiDB target. The production application now connects to TiDB over verified TLS using a dedicated, least-privilege runtime account.

Cloudflare R2 remains the private object store for uploaded files. Render hosts the Node.js API and built React frontend. The migration preserved source data and local backups; it did not require deleting the old database volume or original upload files.

### Final verification

| Check | Result |
| --- | ---: |
| Source tables migrated | 57 |
| Imported rows | 486 |
| Row-count mismatches | 0 |
| Foreign-key relationships checked | 154 |
| Imported R2 files verified | 5 |
| R2 file verification | SHA-256 verified |
| Security tokens revoked | 29 |
| API automated tests | 78 passed |
| Production build | Passed |
| Production health endpoint | `/api/health` returned `ok` |
| Production readiness endpoint | `/api/ready` returned `ready` |

TiDB contains an additional `sg_cloud_budget` table used by the application’s persistent R2 usage accounting. Therefore, the target may show 58 tables even though 57 source tables were migrated.

## 2. Architecture after migration

```text
Browser
  |
  v
Cloudflare DNS / proxy
  |
  v
Render Web Service
  |-- React frontend
  |-- Node.js API
  |
  |-- verified TLS / MySQL protocol --> TiDB Cloud Serverless
  |
  '-- authenticated object operations --> Cloudflare R2 (private bucket)
```

- **Application hosting:** Render.
- **Database:** TiDB Cloud Serverless, MySQL-compatible.
- **Production database name:** `schoolglass_migration`.
- **Database port:** `4000`.
- **Database TLS:** Required; certificate and hostname verification enabled.
- **Runtime identity:** Dedicated TiDB cluster-prefixed account ending in `.sg_runtime`.
- **File storage:** Private Cloudflare R2 bucket.
- **Public application URL:** https://schoolglass.jatinsinghrautela.com

Render's filesystem is ephemeral. Permanent relational data belongs in TiDB and uploaded file bytes belong in R2.

## 3. Source, target and safety boundaries

### Source used for the migration

The source dataset was available in the local Docker MySQL 8.4 environment:

- Container: `schoolmanagement-mysql-1`
- Database: `orbit_school`
- Local endpoint: `127.0.0.1:3306`
- Local application database user: `orbit`

Aiven was the previous hosted database provider referenced in earlier deployment documentation. The migration process used a local MySQL source/export as the controlled import source for TiDB; this runbook does not imply a live database-to-database replication stream from Aiven.

### Target

- Provider: TiDB Cloud Serverless.
- Database: `schoolglass_migration`.
- Port: `4000`.
- Observed server version: `8.0.11-TiDB-v8.5.3-serverless`.
- TLS: Required and successfully verified.

### Preserve these items

Do not delete or overwrite any of the following as part of ordinary deployment or troubleshooting:

- The original Docker MySQL volume.
- The original local upload directory.
- The verified migration backup and encrypted backup.
- The TiDB production database.
- The private R2 bucket or its objects.

The old local database and files do not automatically synchronize with production after cutover. New production writes are stored in TiDB/R2.

## 4. Backup and pre-migration preparation

1. Stop or otherwise quiesce local writers before taking a consistent source backup.
2. Keep the source MySQL database and upload files intact.
3. Create the full database backup using the project's backup workflow and a private backup passphrase.
4. Verify the backup before import.
5. Keep backup files under the ignored `database-backups/` directory or another protected location. Do not commit backups, school data, credentials or passphrases to Git.
6. Record the backup timestamp and retain the original source until the target has passed verification and production acceptance.

The project backup format used for this migration was encrypted and verified. Treat the historical migration backup as a cutover artifact, not as a current backup of the live database. It does not contain changes made in production after the migration.

## 5. TiDB compatibility and application changes

The following changes were made and tested for the TiDB production target.

### 5.1 TLS-aware MySQL configuration

File: `apps/api/src/mysql-config.js`

- TLS is enabled when `MYSQL_TLS=required`.
- Certificate verification remains enabled.
- Hostname identity verification remains enabled.
- Minimum TLS version is TLS 1.2.
- A custom CA can be supplied with `MYSQL_CA_FILE` when a provider requires one.
- The current TiDB Render connection uses Node's trusted CA store, so `MYSQL_CA_FILE` is not set in Render.

Never set `rejectUnauthorized: false`, disable hostname verification, or use `NODE_TLS_REJECT_UNAUTHORIZED=0` to work around a TLS issue.

### 5.2 Backup and restore connection options

File: `apps/api/src/backup.js`

Backup/restore connection options were updated to support TLS and an optional CA file, including restore-specific connection environment variables. Keep backup/restore credentials separate from the normal application runtime account.

### 5.3 Render deployment preflight

File: `apps/api/src/deployment-config.js`

The Render preflight now requires `MYSQL_TLS=required`. It no longer requires `MYSQL_CA_FILE`, because the active TiDB connection validates using Node's trusted CA store.

### 5.4 TiDB-compatible user constraints

File: `apps/api/src/relational-store.js`

The generated user-role CHECK constraint was removed from the database-generated constraints because of TiDB compatibility. The unique email constraint remains. Role assignment and authorization continue to be enforced by application logic and authorization checks; this database compatibility adjustment is not a relaxation of application access control.

### 5.5 Repository hygiene

The root `.gitignore` excludes:

- `/database-backups/`
- `/outputs/customer-documents/`
- `/tmp/`

Migration diagnostics and local verification scripts were kept out of the production commit unless explicitly needed by the project.

## 6. Import and data verification

The import was performed against the TiDB target database after confirming it was the intended empty migration target. Do not rerun the import against the live production database.

Verification established:

1. All 57 source tables were present in the target.
2. The imported row total was 486.
3. Every compared table row count matched; there were zero mismatches.
4. 154 foreign-key relationships were checked.
5. The additional `sg_cloud_budget` table was initialized for persistent R2 accounting.
6. 29 prior security tokens were revoked as part of the cutover, requiring users to establish fresh sessions.

The target's additional budget table explains the difference between 57 migrated source tables and 58 tables visible in TiDB.

## 7. Runtime database account and grants

A dedicated TiDB runtime account was created for the application. Use the complete cluster-prefixed username shown in TiDB Cloud; it ends in `.sg_runtime`.

The effective grants were verified as:

- `SELECT`
- `INSERT`
- `UPDATE`
- `DELETE`

These privileges are scoped to `schoolglass_migration`. The runtime account does not have global/admin privileges, DDL privileges, `GRANT OPTION`, or role-administration privileges.

Keep migration/admin credentials separate and out of Render. Do not use a former Aiven account or an administrator account as the application runtime identity.

## 8. Cloudflare R2 file migration

R2 remains the private file store. The migration retained local originals and verified the copied objects.

- Five objects were recovered/imported and verified.
- Object bytes were checked using SHA-256.
- Existing identical objects can be treated as safe retries by the migration workflow.
- Conflicting objects stop the migration rather than being overwritten.
- Local source files were not deleted.
- The bucket remains private; application routes enforce authorization.

R2 credentials belong only in the backend environment. Do not put access keys in source files, client-side code, Git history or public URLs.

## 9. Render production environment

The Render service uses the following non-secret configuration:

```env
NODE_ENV=production
DEPLOYMENT_PROFILE=render
HOST=0.0.0.0
TRUST_PROXY=1
DATA_MODE=mysql
FILE_STORAGE=r2

MYSQL_PORT=4000
MYSQL_DATABASE=schoolglass_migration
MYSQL_TLS=required
MYSQL_AUTO_MIGRATE=no

PUBLIC_APP_URL=https://schoolglass.jatinsinghrautela.com
UPLOAD_SCAN_MODE=unscanned
```

Set these values privately in Render; never put actual credentials in this document:

| Variable | Production value |
| --- | --- |
| `MYSQL_HOST` | TiDB Cloud endpoint for the active cluster |
| `MYSQL_PORT` | `4000` |
| `MYSQL_USER` | Full TiDB cluster-prefixed runtime username ending in `.sg_runtime` |
| `MYSQL_PASSWORD` | Current TiDB runtime password |
| `MYSQL_DATABASE` | `schoolglass_migration` |
| `MYSQL_TLS` | `required` |
| `MYSQL_CA_FILE` | Omit for the current setup; Node trust store validates the TiDB certificate |
| `MYSQL_AUTO_MIGRATE` | `no` |
| `R2_ENDPOINT` | Private account S3 endpoint |
| `R2_BUCKET` | `schoolglass-private` |
| `R2_ACCESS_KEY_ID` | Bucket-scoped R2 key |
| `R2_SECRET_ACCESS_KEY` | Corresponding R2 secret |

Render supplies `PORT` and `RENDER`. Do not add bootstrap passwords, backup passphrases, restore credentials or migration/admin credentials to the running service.

The current Render service has an empty Root Directory, build command `npm ci --include=dev && npm run build`, and start command `npm start`.

### Upload scanning note

`UPLOAD_SCAN_MODE=unscanned` is an explicitly authorized pilot setting. It means uploaded files are not antivirus-scanned. Existing authorization, type, size and quota checks remain, but these checks are not malware scanning. Do not describe unscanned files as clean. A real scanner must be provisioned and tested before switching to required scanning mode.

## 10. Deployment and production validation

The application changes were committed in:

- Commit: `8c0c843`
- Message: `Prepare production deployment with TiDB TLS support`

Validation before/around deployment:

- `npm test`: 78 passed, 0 failed.
- `npm run build`: successful.
- `git diff --check`: no errors; only line-ending warnings were observed on Windows.
- Production API health: `/api/health` returned `status: ok`, `mode: mysql`.
- Production readiness: `/api/ready` returned `status: ready`.
- Owner confirmed the production website was working.

PowerShell smoke checks:

```powershell
$base = "https://schoolglass.jatinsinghrautela.com"

Invoke-RestMethod "$base/api/health"
Invoke-RestMethod "$base/api/ready"
```

Do not run `npm run db:init` against the production migration database. Keep `MYSQL_AUTO_MIGRATE=no`. Normal application deployments must not re-import the migration backup.

## 11. Rollback and recovery principles

A code rollback is not a database rollback. Reverting application code does not undo database writes or schema changes.

Before any future database/provider change:

1. Create a fresh consistent backup of the current production TiDB database, including `sg_cloud_budget`.
2. Independently back up referenced R2 objects.
3. Verify backup integrity and record timestamps, row counts and file hashes.
4. Test restore into a disposable target.
5. Confirm application compatibility and the required runtime grants.
6. Keep the current production database and bucket intact until recovery is tested.

The old migration backup is not a substitute for a current backup. Full automated cloud backup/recovery remains a separate operational task.

## 12. Operational checklist

- [ ] TiDB cluster is active and within the selected plan's quota/billing limits.
- [ ] Render uses the current TiDB endpoint, database, runtime username and password.
- [ ] `MYSQL_TLS=required`; certificate and hostname verification are enabled.
- [ ] Runtime account has only the required database-scoped DML grants.
- [ ] `MYSQL_AUTO_MIGRATE=no`.
- [ ] R2 bucket is private and credentials are bucket-scoped.
- [ ] Current cloud database and R2 backup procedures are established and restore-tested.
- [ ] Upload scanning limitations are clearly understood and communicated.
- [ ] No secrets, backups, student data or generated credential spreadsheets are committed.
- [ ] Login, role/school isolation, private file access and key workflows are acceptance-tested after relevant releases.

## 13. Historical Aiven references

Aiven MySQL was part of the previous hosted database arrangement. It is no longer the production database. Any Aiven-specific instructions retained in older dated documents are historical context only.

For current operations, use TiDB Cloud settings in this runbook and in [CLOUD-DEPLOYMENT.md](CLOUD-DEPLOYMENT.md). Do not copy old Aiven credentials, CA certificate paths, IP allowlists, plan/pricing assumptions or power-management procedures into Render or new deployment instructions.

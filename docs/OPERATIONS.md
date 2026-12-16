# Operations: database protection, migrations, backups

Everything here was exercised by `npm run test:migrations`, `npm run test:ops` and `npm run test:packaged` on
throwaway databases (`beauty_pos_e2e_*`) and test roles that those runs create and remove.

## The three rules (source-based / external PostgreSQL mode)

The commands below manage **an explicitly connected external PostgreSQL database**. They do **not** describe the first-run provisioning or Maintenance window of the **0.8.2 self-contained installation**; that separate workflow can create its own isolated database and apply approved schema updates after a verified backup (`docs/SELF_CONTAINED_INSTALLER.md`). Never run these development migration commands against the managed cluster or mistake opening the app for permission to update a schema.

1. **Normal startup against an already configured external database does not migrate its schema.** The app checks (with `SELECT`s) that the database has exactly the migrations this version requires; missing or newer schema versions produce an explanatory window, without creating tables or accepting logins/sales. **The distinct managed first-run wizard is not covered by this statement.**
2. **An external database schema is changed only by an explicit reviewed command** (`npm run db:migrate -- --apply --confirm-database=<name>`), after preflight and a verified backup. The managed instance uses its **own** Maintenance flow.
3. **Restores only create a new database.** Nothing in this repository drops, overwrites or restores over an existing
   database (the only `DROP DATABASE` calls are in the tests, on databases the test itself created).

## Daily use in development

`npm run dev` starts the app against the database in `.env`. If the window says *"La base de datos necesita actualizarse"*,
the database is behind this version: follow *Updating a database* below. Nothing was changed by opening the app.

Check at any time (read-only):

```bash
npm run db:status
```

## Updating a database (migrations)

```bash
npm run db:backup -- --label antes-de-actualizar                    # optional extra copy
npm run db:migrate                                                  # report + dry run: changes NOTHING
npm run db:migrate -- --apply --confirm-database=<database-name>   # does the update
```

`--apply` refuses to run unless `--confirm-database` repeats the exact database name (an explicit decision about *that*
database). On a database that already has data it then: runs the read-only integrity precheck (blockers stop everything),
takes a **verified backup** (`pg_dump` + `pg_restore -l` + SHA-256) in `POS_BACKUP_DIR`
(default `%USERPROFILE%\Backups\beauty-pos`, always outside the project), and only then migrates and re-verifies. A brand-new
empty database needs neither. A database from a *newer* version is refused.

### What to do with the owner's `beauty_pos`

**Historic snapshot, not a current inspection:** the read-only check on **2026-10-30** found `beauty_pos` with seven applied migrations (`0000`–`0006`) and test data (9 sales, 3 cash sessions). At that time `0007` (sales history/receipts/settings), `0008` (cash movement link) and `0009` (refund ledger) had not been applied. **Do not assume they are still pending today** or use those counts to approve an update. Confirm the exact local database and role, check `npm run db:status` and run the protected `npm run db:migrate` **dry-run**, preserve a verified independent backup, and resolve every blocker before obtaining explicit approval for `--apply`. The 0.8.2 source has no new schema migrations beyond `0009`; never invoke external-PostgreSQL migration scripts against the installer-managed cluster. Historical reproduction evidence remains below. Example commands for a separately approved external-database update:

```bash
npm run db:migrate                                          # review the plan
npm run db:migrate -- --apply --confirm-database=beauty_pos
```

**Validated on a copy (Sprint 06, `npm run test:legacy`).** The newest validated backup (`beauty_pos_sprint04_after-user-manual-tests_20261030T051158.dump`, taken after the
owner's manual tests; its SHA-256 matches its summary) was restored into a NEW disposable database, and the whole update was run there with the real commands: the dry run
reported exactly `0007`, `0008` and `0009` as missing and changed nothing; `--apply` refused to run without the exact database name, took a verified pre-migration backup
and applied them. The counts the backup itself recorded were checked, not assumed: **9 sales, 3 register sessions, 12 cash movements, 9 inventory movements, 2 users
(one scrypt, one legacy SHA-256), 1 product, 0 returns**. After the migration every historical table is byte-identical (compared without the columns the migrations add),
every foreign key has no orphan, every sale equals the sum of its lines, the 3 sessions reconcile to the cent, **9 of the 12 cash movements were linked to their sale** (the
other 3 are manual movements), the business settings row is the default one, the refund ledger is empty and nothing became "paid". The packaged application then opened that
copy and showed the history, a receipt, the three register sessions and a report whose totals equal SQL; a scrypt test admin and a legacy-hash test vendor (added to the COPY)
both signed in and the legacy hash was upgraded. `beauty_pos` itself was not opened by that test, and the backup files were only read (SHA-256 and timestamps compared).
Remember it is **not** applied to `beauty_pos`: that is your decision.

## Backups

```bash
npm run db:backup                                       # manual, to POS_BACKUP_DIR or %USERPROFILE%\Backups\beauty-pos
npm run db:backup -- --out "D:\Respaldos POS" --label diario --keep 14
```

* File: `<database>_<label>_<UTC timestamp>.dump` (PostgreSQL custom format) plus `<same name>.summary.json` (row counts,
  schema fingerprint, applied migrations, size, SHA-256). Never overwritten. Credentials are never written anywhere.
* The destination must be outside the project; backups contain real data and never go to Git (`*.dump` and the folder are
  not part of the repository).
* `--keep N` keeps the newest N backups **made by this tool for this database** and deletes older ones with their
  summaries. Other files in the folder are never touched.
* Exit code 0 only when the dump was verified; otherwise non-zero and a safe message. Paths with spaces are supported.

### Second copy (external location)

```bash
npm run db:backup -- --out "D:\Respaldos POS" --label diario --keep 14 --second-copy "E:\Copia externa"
set POS_BACKUP_SECOND_DIR=E:\Copia externa            # or this variable (used by scripts/db-backup-task.cmd)
```

* The second location is chosen **by the operator**: an external drive, a USB stick, or a folder of another PC of the local network. The tool only COPIES there.
  It uploads nothing to any service, **refuses URLs** (`https://`, `s3://`, ...) and the **folders that cloud clients synchronize** (OneDrive, Dropbox, Google Drive, iCloud,
  MEGA, Nextcloud; `POS_ALLOW_SYNCED_FOLDER=1` overrides it under your responsibility), the **same place** as the primary and a folder **inside the project**.
* Every file (the dump and its summary) is copied to a `.partial` name, **verified with SHA-256**, and only then renamed. A file that already exists is never replaced (the same
  content is recognised as already there; different content is reported and kept). **Nothing is ever deleted** from the second location (`--keep` only prunes the primary one).
* If the location is not there (drive unplugged) or not writable: the primary backup still counts and is complete, the second copy is reported as `unavailable`, and the command
  exits with code **3** (so Task Scheduler shows it). A refused or failed second copy exits 3 as well. Exit 0 means primary AND second copy verified.
* Every run appends a dated line to `backup.log` next to the primary backups: `OK <db> <file> <size> sha256=... second=verified|unavailable|failed dir=...`.
* **Recovery from the second copy** is tested: `npm run db:restore -- --file "E:\Copia externa\<dump>" --target <new_db>` checks the SHA-256 against the summary copied next to it and
  compares rows, migrations and schema; a corrupted copy is refused with `CHECKSUM` and no database is left behind.
* **Privacy and protection of backups.** A backup holds the whole database: customers' purchases, users' names and the PIN hashes (old accounts may still carry an unsalted SHA-256 hash
  until they log in once). Keep the external media encrypted (BitLocker To Go) or physically controlled, never share the folder, never put it in Git, and remember that the
  primary backups are also on the PC. There is no off-site/cloud copy by design.

### Scheduling (Windows Task Scheduler)

`scripts/db-backup-task.cmd` runs a daily-labelled backup, keeps 14, and appends the output to `task.log` in the backup folder.
From an administrator or normal prompt (adjust the time):

```bat
schtasks /Create /TN "Beauty POS backup" /SC DAILY /ST 22:30 /RL LIMITED /F ^
  /TR "\"C:\Projects\beauty-supply-POS\scripts\db-backup-task.cmd\""
schtasks /Run /TN "Beauty POS backup"
```

**Second-copy scheduling pitfall:** `set POS_BACKUP_SECOND_DIR=E:\Copia externa` in a separate interactive `cmd.exe` or `$env:POS_BACKUP_SECOND_DIR = ...` in PowerShell only changes that shell's environment. An independently started Task Scheduler job does **not** automatically inherit it. Configure the second-copy variable in the task's actual launch environment, for example through an operator-managed wrapper outside this repository, and point the scheduled action to that wrapper:

```bat
@echo off
set "POS_BACKUP_SECOND_DIR=E:\Copia externa"
call "C:\Projects\beauty-supply-POS\scripts\db-backup-task.cmd"
exit /b %ERRORLEVEL%
```

Replace the example paths with the real ones and protect the wrapper from unauthorized edits. After scheduling, run `schtasks /Run /TN "Beauty POS backup"` and verify both `task.log` and `backup.log` show `second=verified`, **not** merely that a primary dump exists. This procedure concerns a source-based/external-PostgreSQL installation. The current **0.8.2 self-contained managed instance** still has **no automatic backup scheduler**; operator-triggered backups belong to its Maintenance window. A scheduled job set up for an external `DATABASE_URL` must not be assumed to protect the managed cluster. See `docs/SELF_CONTAINED_INSTALLER.md` and verify an independent second copy before relying on the backups.

Requirements: Node.js on the machine, the project folder with `node_modules`, `.env` with `DATABASE_URL`, and the PostgreSQL
client tools (`pg_dump`/`pg_restore`; or set `POS_PG_BIN`). Check `task.log` and `backup.log` regularly: a failed run is
logged as `FALLO` and Task Scheduler shows a non-zero result. **Use the second copy** (see above): a backup on the same disk does not survive the disk.

### Restoring (always into a NEW database)

```bash
npm run db:restore -- --file "C:\Users\me\Backups\beauty-pos\beauty_pos_diario_20261030T223000Z.dump" --target beauty_pos_recuperada
```

It checks the checksum against the `.summary.json`, creates `beauty_pos_recuperada` (it must not exist; `beauty_pos`,
`beauty_pos_smoke`, `postgres`, templates and the configured database are refused), restores, and compares row counts,
migrations and the schema fingerprint. If anything fails it drops only the database it just created.

To use a recovered copy with an **externally managed** PostgreSQL: stop the POS, restore into a NEW database, then point `DATABASE_URL` (or development `.env`) to the new database name. For a packaged app using `%APPDATA%\Beauty POS\config.json`, **do not edit the protected JSON or try to replace its encrypted password manually**: start `"Beauty POS.exe" --reconfigure`, enter and test the recovered database credentials through the setup window, then restart and verify the data. For the current **self-contained 0.8.2 managed instance**, use **Maintenance** to create the backup and follow the [managed-instance restore notes](#the-dedicated-instance-of-the-self-contained-installer) with a technician. A dump restored into a separate external database does **not** automatically reconnect the managed installation; keep both instances and their data paths distinct, confirm the correct recovery flow in `docs/SELF_CONTAINED_INSTALLER.md`, and verify the copy before changing configuration. **Keep the old database** until recovery has been verified; deletion is a separate manual decision.

#### Validate a restored copy before switching the connection

Have the operator identify one known sale and one closed register session from before the backup. In the separately restored database, compare their timestamps, amounts and payment methods with the original records. Check that the restored copy's latest known transaction fits the backup time. Record the source database, restore target and checks performed while the application still points to the original database.

### If something goes wrong

| Situation | What to do |
|---|---|
| The POS says the database needs updating | **Stop normal operations and identify the exact installation mode first.** For **external PostgreSQL** only, verify the database name and current schema with read-only commands, capture a backup and **independently verified second copy**, run `npm run db:migrate` as a dry run, review each proposed migration and obtain explicit authorization **before** `--apply --confirm-database=<name>`. A warning may also indicate the wrong connection or an incompatible release; do not call it a routine update. For **0.8.2 self-contained**, follow the managed Maintenance workflow, **not** these source-based commands. |
| The POS says the database is newer | **Stop and preserve the data.** Identify the actual database, current application build and applied migration history with read-only diagnostics. Choose a release **explicitly compatible** with that schema, after verifying its origin; simply downloading the latest available installer is not proof of compatibility. Never downgrade the schema, remove migration rows or restore an older dump in place to suppress the warning. If no verified compatible build is available, escalate the mismatch before reopening the POS. |
| `db:migrate --apply` fails | Nothing half-applied (one transaction). The verified pre-migration backup path is printed; restore it into a new database if needed |
| Wrong data written / disaster | Stop the POS, restore the latest verified backup into a new database, point the POS at it |
| Backup task fails | Read `backup.log`/`task.log`; typical causes: PostgreSQL stopped, wrong credentials, disk full, missing `pg_dump` (set `POS_PG_BIN`) |
| PostgreSQL restarts while the POS runs | The pool drops the lost connections and reconnects on the next operation; the app does not crash |

## Credentials and least privilege

* Packaged app: `DATABASE_URL` in the environment, or `%APPDATA%\Beauty POS\config.json` (see `docs/PACKAGING.md`). Since Sprint 06 the password in `config.json`
  is **encrypted with Windows (safeStorage / DPAPI), bound to the Windows user**, written by the first-run setup window; a legacy plain-text file is upgraded in place.
  Copying the file or the profile to another user or PC does not work. Any process running AS that Windows user can still use the application's connection: that is why the role below matters.
* Because the app no longer migrates, its runtime connection does not need to own or alter anything. Create a login that can only
  read and write data:

```bash
npm run db:roles -- --role pos_runtime                       # prints the plan, changes nothing
set POS_RUNTIME_PASSWORD=<at least 12 random characters>
npm run db:roles -- --role pos_runtime --apply --confirm-database=<database-name>
```

  Then use that login in `DATABASE_URL`/`config.json`; keep the owner login only for `db:migrate`/`db:backup`/`db:restore`.
  After every migration run `npm run db:roles -- --role pos_runtime --regrant --confirm-database=<name>` so new tables are covered.
  The role **cannot** create/alter/drop tables, truncate, forge or edit migration rows, or create roles/databases (verified by
  `OPS-07` and, with the packaged app, `PK-14`). The tool never alters a role it did not create and never takes the password from the command line.
* The setup window checks the role it is given: a superuser, a role that can create databases or roles, or an owner of tables gets a warning (it can still be saved, the operator decides).
  The administrator's `postgres` password and the owner login are for `db:migrate`, `db:backup`, `db:restore` and `db:roles` only; they are never typed into the application.
* The PIN-attempt counter (login and administrator authorization share it) is persisted in `%APPDATA%\Beauty POS\auth-limiter.json` (three numbers, no PIN or user); deleting it
  resets the counter, which is a limit of any local file: the real defences are PostgreSQL's own protection and the Windows account.

## Databases that must never be used by tests

`beauty_pos`, `beauty_pos_smoke`, the preserved `beauty_pos_e2e_mvt8e0lo9825` / `beauty_pos_e2e_mvt8xx9l9133`, and any database
with real data. The E2E runners create their own `beauty_pos_e2e_<id>` database, migrate it explicitly
(`prepareRunDb`, which refuses a database it did not create or that already has tables), and drop only that one. `DATABASE_URL`
is used by the tests only to find the local server and its credentials. Run the tests next to a developer session with
`E2E_PORT=5183`.

## The dedicated instance of the self-contained installer

Installations made by the 0.8.0 installer own a PostgreSQL that nobody else uses (design: `docs/SELF_CONTAINED_INSTALLER.md`). Everything lives under `%LOCALAPPDATA%\Estetica Leal POS` (permissions: this Windows account, SYSTEM and Administrators):
`installation.json` (what this installer created), `cluster-admin.json` (superuser password, protected by Windows), `runtime\<version>` (verified copy of PostgreSQL), `data`, `logs`, `backups`.

* **It starts and stops with the application.** Opening Estética Leal POS starts it (after proving it is the installation's own); closing the application stops it cleanly. It is not a Windows service.
* **Backups:** `"Beauty POS.exe" --manage` (or `resources\tools\Mantenimiento.cmd`) -> *Crear respaldo ahora* (verified `pg_dump` into `backups\`, with its SHA-256 summary). Copy it to a second place (USB). There is no scheduled backup for this instance yet.
* **Restore:** a backup is a standard, verified PostgreSQL archive (`.dump` + `.summary.json`), and restoring it (always into a NEW database, with row-by-row verification) is implemented and tested in the library (`restoreToNewDatabase`), but there is **no restore button yet**:
  the cluster superuser's password is random and only the application can read it (Windows protection), so today a restore is done by an operator with the project (`scripts/lib/db-ops.mjs`). Keep your backups: they are the way to recover. Never restore over the live database.
* **Schema updates** happen only in the maintenance window, after a verified backup (*Actualizar estructura*); the regular application only verifies the schema.
* **Stopping it by hand** (for example after uninstalling with the application open) is a technician-only recovery operation. The former example referenced `runtime\18.6-1` directly, which may not match an installation after a PostgreSQL runtime update. Prefer closing the POS normally. If manual recovery is required, first inspect the installation ownership manifest, verify the real running `postgres.exe` executable and its `-D` data directory belong to **this** `%LOCALAPPDATA%\Estetica Leal POS` instance, and use the matching current runtime's `pg_ctl.exe` with `-m fast`. Never guess a runtime folder or terminate another application's PostgreSQL.
* **Updating the application** with the installer on top never touches this folder. A newer PostgreSQL of the same major version is adopted automatically (the old copy is kept if the new one does not start); a different
  major version is refused (needs `pg_upgrade`).
* **Retiring an installation (manual, irreversible; technician approval required).** Uninstalling the application ordinarily **preserves** the managed data; removing it is an additional destructive decision. Before retiring a test installation: (1) create a verified backup, **copy it to independent storage** and confirm it is recoverable; (2) close the app and check that its **owned** PostgreSQL process has stopped. Do not rely on a bare process-name match: multiple unrelated installations may run `postgres.exe`, and the `Path` property may be unavailable. Confirm the actual executable path and data directory against the app's ownership manifest; if identity is unclear, **stop rather than terminate any process**; (3) compare `installation.json`'s `installId` with `data\estetica-leal-managed.json` and review the exact target paths. Only after explicit approval may a technician remove **this installation's** `%LOCALAPPDATA%\Estetica Leal POS` data and `%APPDATA%\Beauty POS\config.json`. Never remove a foreign PostgreSQL instance or replace this procedure with a broad folder/process deletion command. A backup on the folder being deleted is **not** a separate copy.

## Known limits

* The administrative commands (`db:*`) are Node scripts for a development checkout or an external PostgreSQL. For the self-contained installation the equivalent operations (backup, schema update, demonstration reset)
  are in the maintenance window (`--manage`) and need nothing else installed; restoring still uses the PostgreSQL tools as shown above.
* Backups are as good as their second copy; there is no cloud/off-site step here.
* **Line endings of the migrations.** drizzle records the SHA-256 of each migration file's bytes, so the same migration checked out with LF or with CRLF (Windows `core.autocrlf=true`)
  has two hashes. The startup check recognises a migration by its raw, LF and CRLF hashes (only line endings are normalised: any other edit is still refused), and `.gitattributes`
  keeps `drizzle/*.sql` and `drizzle/meta/*.json` as LF on every checkout. This was found by the final validation (a copy of the real data was suddenly "behind" after a fresh checkout
  produced CRLF files) and is covered by unit tests and by `test:legacy`.

## Backup handoff record

Record the application version, installation mode, backup creation time, archive filename, summary filename, SHA-256 verification result and independent storage location. Keep this record separate from the live data directory and omit credentials and PINs. A copied archive is not a completed restore rehearsal; record the isolated restore result separately.

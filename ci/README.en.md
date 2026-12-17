# nextxch: deploy by pipeline with restore

Deutsche Fassung: [README.md](README.md)

One command or one pipeline step rebuilds a nextxch server from a backup (disaster recovery, move to another provider):
install (container or unattended MSI), apply the configuration, restore data, run checks, optionally switch DNS/MX
(instructions only, DNS is never changed automatically).

| File | Purpose |
|---|---|
| `github-actions/nextxch-restore.yml` | GitHub Actions: plan (dry run) on a throwaway instance, then container install with restore on the first start, checks, optional DNS step |
| `github-actions/nextxch-dr-probe.yml` | Nightly DR probe: restore into a throwaway environment, checks, report with duration (RTO) and backup age (RPO) |
| `gitlab/.gitlab-ci.yml` | GitLab CI: restore (manual pipeline with variables) and nightly DR probe (pipeline schedule) in one file |
| `azure-devops/azure-pipelines.yml` | Azure DevOps: restore with parameters, plan stage and deployment job on environment `production` |
| `azure-devops/azure-pipelines-dr-probe.yml` | Azure DevOps: nightly DR probe with run summary |
| `ansible/roles/nextxch_restore`, `ansible/playbook-restore.yml` | Ansible role: container (Linux) or unattended MSI (Windows), restore, checks, optional DNS step |
| `mapping.example.yaml`, `mapping.schema.json` | Example and JSON Schema of the mapping file |

## Three ways, one flow

1. **CLI** (existing server, e.g. restoring one domain):
   ```
   nextxch-cli deploy --restore ./nextxch-config.zip --scope config --map mapping.yaml --dry-run
   nextxch-cli deploy --restore s3://dr-bucket/nextxch/ --map mapping.yaml --test-mail mailpit --yes
   ```
   Authenticate with an integration key with the scope `deploy.restore` (Admin > API & Integrations, tenant key, server
   administrators only). An admin session needs a fresh step-up for the real restore (2FA or password,
   `NEXTXCH_STEP_UP_TOKEN`); the dry run works without.
2. **REST API**: `POST /api/v1/deploy/restore` with `{source, scope, mapping, dryRun, passphrase, prune, withCredentials, force,
   allowUnsigned, restart, dataVersion, dataFrom, hashSample, testMail, dnsInstructions, stepUpToken}` (`dryRun` defaults to
   `true`; CLI: `--prune`, `--with-credentials`, `--force`, `--allow-unsigned`, `--restart`, `--data-version`, `--data`,
   `--hash-sample`, `--test-mail`, `--dns-instructions`). Upload local packages first with
   `POST /api/v1/deploy/restore/upload` (application/zip) and use the returned `upload:<sha256>` as `source`.
   Runs: `GET /api/v1/deploy/restore/runs`. Mapping schema: `GET /api/v1/deploy/mapping-schema`.
3. **First start** (Docker, Helm, MSI): set the environment variables; the server restores once after it has started.

| Variable | Meaning |
|---|---|
| `NEXTXCH_RESTORE_FROM` | Source: `s3://bucket/prefix/`, `s3://bucket/package.zip`, `https://.../package.zip`, a path on the host, `config-backup:<id>` |
| `NEXTXCH_RESTORE_SCOPE` | `config`, `domain:<name>`, `mailbox:<address>` or `all` (default) |
| `NEXTXCH_RESTORE_MAPPING` | Path of the mapping file |
| `NEXTXCH_BACKUP_PASSPHRASE` (or `NEXTXCH_RESTORE_PASSPHRASE`) | Passphrase or recovery key of the backup |
| `NEXTXCH_RESTORE_DATA_FROM` | Data backup location when the source holds none (directory, `s3://bucket/prefix`); REST `dataFrom`, CLI `--data` |
| `NEXTXCH_RESTORE_PRUNE` | `true`: remove objects of the fresh installation that are not in the package |
| `NEXTXCH_RESTORE_WITH_CREDENTIALS` | passwords (with 2FA), API keys and the licence too; default `true` on the first start, `false` leaves them out |
| `NEXTXCH_RESTORE_TEST_MAIL` | `mailpit`, `mailpit:host:port` or a local mailbox; never external addresses |
| `NEXTXCH_RESTORE_BEARER` | Bearer secret for `https://` sources; sent only to the host in `NEXTXCH_RESTORE_BEARER_HOST` |
| `NEXTXCH_RESTORE_BEARER_HOST` | Host (or `host:port`, compared exactly) the bearer secret belongs to; required as soon as `NEXTXCH_RESTORE_BEARER` is set. `https://` only (`http://` only to localhost) |
| `NEXTXCH_RESTORE_S3_ENDPOINT`, `_REGION`, `_ACCESS_KEY`, `_SECRET_KEY` | Access for `s3://` sources |
| `NEXTXCH_RESTORE_FORCE` | `true`: restore even when the environment differs from the mapping (and replace the database of a server in use, see "Safety") |

The first start accepts signed data backups only (there is no variable for `allowUnsigned`); a backup without catalog
signature is restored with `nextxch-cli setup restore --data <location> --allow-unsigned` or `deploy --restore ... --allow-unsigned`.

The first start is one flow shared with the bare-metal recovery (also `Setup:RestoreFrom` and so on, see `docs/protect/bare-metal-recovery.md`): it runs only on a fresh installation while the setup wizard is open, and closes the wizard on success. The outcome is written to `{DataDirectory}/pipeline-restore/first-start.json`. While it says `"ok": true` the variable is
ignored on later starts. An interrupted run continues on the next start. Helm: `restore.*` in `values.yaml` (use
`replicaCount: 1` and `autoscaling.enabled: false` during the restore).

## Source

* Configuration package (`.zip` from Admin > Sicherung & Wiederherstellung > Konfiguration or `nextxch-cli config backup -o`).
* Directory with `config/*.zip` (the last name in sort order wins) and/or a data backup (`nextxch-backup.json`).
* S3 prefix with `config.zip` and/or a data backup.

## Idempotent and resumable

Every run (source + scope + mapping) has a progress file in `{DataDirectory}/pipeline-restore/runs/`. The same command
continues after an interruption from the last finished step; blobs whose SHA-256 is already stored are skipped. A finished
run is not repeated (`--restart` forces a new run). Only one restore runs at a time.

## Mapping

Rewrites host names, IP addresses and paths in the restored configuration, chooses where certificates come from (`backup`,
`acme`, `files`) and describes database provider and storage target of the new host. The dry run lists every rewrite (file,
old, new, count). Mail domains are never renamed.

**Data scope:** the data restore of the pipeline restores the whole server (scope `all`). With `domain:<name>` the
configuration of the domain comes back and the data part reports "unavailable"; single domains and mailboxes come back
from the data backup with `nextxch-cli restore start --source backup` after the configuration restore. `mailbox:<address>`
therefore stops with `DATA_RESTORE_UNAVAILABLE`.

**Changing the database provider (e.g. SQLite to PostgreSQL):** install or start the new host with the target provider
(`Storage__Provider`, connection string from the variable the mapping names); the restore checks this and stops when it
differs. Moving an existing database between providers in place is not supported yet; the data restore writes the
provider-neutral snapshot of the data backup into the running provider.

## Checks

* Hash sample: SHA-256 of stored blobs (20 by default, `--hash-sample`).
* Health: database, cache, domains (the CLI additionally asks `/health` from the outside).
* Test mail to Mailpit (`127.0.0.1:52025`) or a local mailbox of the restored server, never to external addresses.
* DNS/MX (optional, `--dns-instructions`): the records to switch; `nextxch-cli dns <domain> --bind` prints the zone.

## Safety

* **Signature:** the catalog of every data backup version is signed with Ed25519 (`catalog.json.sig`, see
  `docs/protect/backup-format.md`). A signature that does not match is always refused (`SIGNATURE_INVALID`). A catalog
  without signature is refused (`SIGNATURE_MISSING`, in the pipeline restore as `DATA_BACKUP_UNUSABLE`) unless
  `allowUnsigned` (REST) or `--allow-unsigned` (CLI) is given. Plan and result show the key id of the signature in the step
  `data-signature`: compare it with the key id of the old server before you confirm.
* **Server in use:** the data restore replaces the whole database. On a server that holds more than the bootstrap and whose
  setup wizard is closed, the restore stops before the first write with `DATABASE_IN_USE` (HTTP 409). With `force`
  (`--force`, `NEXTXCH_RESTORE_FORCE=true`) it is replaced anyway; the server first writes a safety snapshot of the current
  database to `{DataDirectory}/data-backup/pre-restore/`.
* **Setup token:** the setup wizard (`/setup/`, `/api/setup`) and `nextxch-cli setup restore` need the one-time token from
  `{DataDirectory}/first-run/setup-token.txt` (header `X-Nextxch-Setup-Token`, CLI `NEXTXCH_SETUP_TOKEN`), on the server
  itself too, unless `Setup:TrustLoopback=true`. `deploy --restore` uses an integration key with the scope `deploy.restore`
  or an admin session with step-up instead.
* **Bearer secret:** `NEXTXCH_RESTORE_BEARER` goes only to the host in `NEXTXCH_RESTORE_BEARER_HOST` and only over
  `https://`; redirects do not carry it on. Without `NEXTXCH_RESTORE_BEARER_HOST` the download stops.
* **SMB/UNC:** paths such as `\\host\share` from the REST API, the CLI or the wizard are accepted only when they lie inside a
  configured backup target (Sicherung & Wiederherstellung > Zeitpläne & Ziele), otherwise `LOCATION_NOT_ALLOWED`, so nobody
  can make the server sign in to a foreign host with its service account. Variables set on the server itself
  (`NEXTXCH_RESTORE_FROM`, `NEXTXCH_RESTORE_DATA_FROM`) are trusted. The same applies to the live sync source.

## Live sync for a provider move

After the full restore the new server follows the old one with delta runs until the cut-over, so the move needs only a
short freeze instead of a long downtime. The old server keeps writing its data backup (C3, e.g. hourly to S3); every run
applies only what changed between the last applied backup version and the newest one:

* Blobs by SHA-256: only hashes the applied version did not reference, and only if they are not stored here yet.
* Tables: unchanged content hash = skipped; otherwise rows by primary key. Tables with a change timestamp column
  (`updated_at_utc`, `modified_at_utc`, ...) take rows newer than the newest change of the applied version, all others are
  compared by row hash; keys missing in the new version are deleted. Tables without a primary key are replaced as a whole.
* State files of the data directory by content hash.

```
nextxch-cli deploy --restore s3://dr-bucket/nextxch/ --scope all --yes                       # 1. full restore (baseline)
nextxch-cli deploy --restore s3://dr-bucket/nextxch/ --live-sync --dry-run                   # remaining delta, nothing changes
nextxch-cli deploy --restore s3://dr-bucket/nextxch/ --live-sync --interval 5m --until-cutover   # 2. follow the old server
nextxch-cli deploy --restore s3://dr-bucket/nextxch/ --cutover                               # 3. freeze instructions
nextxch-cli deploy --restore s3://dr-bucket/nextxch/ --cutover --source-frozen               # 4. final backup, last run
```

The old server's data backup is read through `DataBackupDeltaSource` (directory, SMB share or S3 prefix, access as for the
restore). The source is always a location on the server or in S3; nothing is uploaded.

* Baseline: the data version of the completed `deploy --restore` from the same source, or `--since <version>`.
* Idempotent and resumable: progress in `{DataDirectory}/pipeline-restore/live-sync.json` (applied version, finished
  tables of a running run; in a cluster in the shared store, one run at a time cluster-wide). The same command again is a
  no-op ("up to date") or continues the interrupted run.
* Rows are upserted (existing rows updated in place, child rows with ON DELETE CASCADE stay), inserts and updates in foreign
  key order, deletes afterwards children first. A sync of one domain or mailbox never deletes rows the backup does not
  hold and never replaces a table without primary key; such a table, or one whose key column is missing in the backup, is
  reported as `aborted`. Large tables are compared with bounded memory (sorted on disk).
* Each result reports the remaining delta: newer versions on the old server and the lag of the applied snapshot.
* Signature as for the restore: versions without catalog signature are refused (`SIGNATURE_MISSING`, HTTP 400) before
  anything is written, unless `--allow-unsigned` is given (for `--live-sync` and `--cutover`, and for every version the run
  reads, the applied one too); a wrong signature always (`SIGNATURE_INVALID`). The result names the key id
  (`signingKeyId`, step `signature`) or says `unsigned: true`.
* Cut-over: nextxch has no read-only or maintenance switch yet, so the old server is frozen by hand: block inbound mail and
  client ports at its firewall (keep the service running), run a final data backup on it (`nextxch-cli backup run --full`),
  then confirm with `--cutover --source-frozen`. The server waits for a backup taken after the freeze, applies it with a
  full row comparison (`--full-diff`) plus a comparison of the keys with this server's database (missing rows written,
  leftovers deleted) and closes the live sync. Afterwards restart the new server once and switch DNS.
* Keep at least two backup versions on the target during the move (retention), otherwise the delta to the applied version
  cannot be computed (`BASELINE_GONE`, restore again with `--restart`).
* REST: `POST /api/v1/deploy/live-sync` `{source, scope, passphrase, dryRun, since, fullDiff, allowUnsigned, stepUpToken}`
  (`dryRun` defaults to `true`), `POST /api/v1/deploy/live-sync/cutover` `{source, scope, passphrase, sourceFrozen,
  frozenAtUtc, allowUnsigned, stepUpToken}`, `GET /api/v1/deploy/live-sync`. Same authentication as the restore (scope
  `deploy.restore`; an admin session needs a step-up for real runs and the cut-over); Business licence.

## GitLab CI

`gitlab/.gitlab-ci.yml` holds both pipelines. Restore: Build > Pipelines > Run pipeline with `RESTORE_SOURCE`,
`RESTORE_SCOPE`, `PLAN_ONLY`, `WITH_CREDENTIALS`, `DNS_STEP`; jobs `plan` and `restore` run on a shell runner with Docker on
the new host (tag `nextxch-target`), `restore` on environment `production` (protect it with an approval). DR probe: a pipeline
schedule (`17 3 * * *`) with the variable `NEXTXCH_PIPELINE=dr-probe`, job `dr-probe` on a runner with tag `docker`, report in
the artifact `dr-report.md`. Secrets as masked, protected CI/CD variables (list in the file header). Mailpit is started as a
container next to the job; test mails never leave it.

## Azure DevOps

`azure-devops/azure-pipelines.yml` (restore, manual run with parameters `source`, `scope`, `planOnly`, `withCredentials`,
`dnsStep`) runs on a self-hosted agent pool `nextxch-target` on the new host; the restore is a deployment job on environment
`production` (add an approval check there). `azure-devops/azure-pipelines-dr-probe.yml` runs nightly on `ubuntu-latest` and
writes the report to the run summary. Variables come from the variable groups `nextxch-restore` and `nextxch-dr-probe`;
secrets are mapped into the steps explicitly (Azure does not expose secret variables otherwise).

## State of this version

* Configuration: complete (C2 package, mapping, certificates, checks).
* Data: full server restore from the data backup (C3) through `IDataRestoreRunner` (`DataBackupPipelineRunner` on top of
  `DataBackupServerRestore`): blobs (present ones skipped by SHA-256, every new one verified), database snapshot, state
  files and archive manifest (retention and legal hold set again), with progress and resume. The same code serves the
  wizard, `setup restore --data` and the first start. Single domains and mailboxes: `nextxch-cli restore start --source
  backup` (see "Data scope").
* Restore safety: setup token, `DATABASE_IN_USE` with `--force` and safety snapshot, unsigned catalogs refused without
  `allowUnsigned`, `NEXTXCH_RESTORE_BEARER_HOST`, SMB/UNC only from configured targets (see "Safety").
* Live sync: delta engine, SQL writer (SQLite, PostgreSQL, SQL Server), progress, cut-over and CLI/REST, reading the real
  data backup of the old server (`DataBackupDeltaSource`); signature check as for the restore.
* CI templates: GitHub Actions, GitLab CI, Azure DevOps, Ansible.
* Limits: no in-place move of a database between providers (see "Mapping"); no read-only or maintenance switch for the
  cut-over (the old server is frozen by hand); the SQLite full-text index is not part of the backup, the data restore starts
  a rebuild afterwards (until it has finished, search does not find every restored mail).

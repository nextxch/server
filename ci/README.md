# nextxch: Ausrollen per Pipeline mit Restore

English version: [README.en.md](README.en.md)

Ein Befehl bzw. ein Pipeline-Schritt baut einen nextxch-Server aus einer Sicherung neu auf (Disaster Recovery,
Anbieterwechsel): Installation (Container oder MSI unbeaufsichtigt), Konfiguration einspielen, Daten wiederherstellen,
Prüflauf, DNS/MX-Umschaltung optional (nur als Anleitung, DNS wird nie automatisch geändert).

| Datei | Zweck |
|---|---|
| `github-actions/nextxch-restore.yml` | GitHub Actions: Plan (Trockenlauf) auf einer Wegwerf-Instanz, dann Installation als Container mit Restore beim ersten Start, Prüfungen, optionaler DNS-Schritt |
| `github-actions/nextxch-dr-probe.yml` | Nächtliche DR-Probe: Restore in eine Wegwerf-Umgebung, Prüfungen, Bericht mit Dauer (RTO) und Stand (RPO) |
| `gitlab/.gitlab-ci.yml` | GitLab CI: Restore (manuelle Pipeline mit Variablen) und nächtliche DR-Probe (Pipeline-Zeitplan) in einer Datei |
| `azure-devops/azure-pipelines.yml` | Azure DevOps: Restore mit Parametern, Plan-Stage und Deployment-Job auf der Umgebung `production` |
| `azure-devops/azure-pipelines-dr-probe.yml` | Azure DevOps: nächtliche DR-Probe mit Bericht in der Laufzusammenfassung |
| `ansible/roles/nextxch_restore`, `ansible/playbook-restore.yml` | Ansible-Rolle: Container (Linux) oder MSI unbeaufsichtigt (Windows), Restore, Prüfungen, optionaler DNS-Schritt |
| `mapping.example.yaml`, `mapping.schema.json` | Beispiel und JSON Schema der Mapping-Datei |

## Drei Wege, ein Ablauf

1. **CLI** (bestehender Server, z. B. Teil-Restore einer Domäne):
   ```
   nextxch-cli deploy --restore ./nextxch-config.zip --scope config --map mapping.yaml --dry-run
   nextxch-cli deploy --restore s3://dr-bucket/nextxch/ --map mapping.yaml --test-mail mailpit --yes
   ```
   Anmeldung mit einem Integrations-Schlüssel mit dem Scope `deploy.restore` (Admin > API & Integrationen, Mandanten-Schlüssel,
   nur Server-Administratoren). Eine Admin-Sitzung braucht für den echten Restore einen frischen Step-up (2FA oder Passwort,
   `NEXTXCH_STEP_UP_TOKEN`); der Trockenlauf geht ohne.
2. **REST-API**: `POST /api/v1/deploy/restore` mit `{source, scope, mapping, dryRun, passphrase, prune, withCredentials, force,
   allowUnsigned, restart, dataVersion, dataFrom, hashSample, testMail, dnsInstructions, stepUpToken}` (`dryRun` ist
   standardmäßig `true`; CLI: `--prune`, `--with-credentials`, `--force`, `--allow-unsigned`, `--restart`, `--data-version`,
   `--data`, `--hash-sample`, `--test-mail`, `--dns-instructions`). Lokale Pakete vorher mit
   `POST /api/v1/deploy/restore/upload` (application/zip) hochladen, Antwort `upload:<sha256>` als `source` verwenden.
   Laufende und frühere Läufe: `GET /api/v1/deploy/restore/runs`. Schema der Mapping-Datei: `GET /api/v1/deploy/mapping-schema`.
3. **Erster Start** (Docker, Helm, MSI): Umgebungsvariablen setzen, der Server stellt nach dem Start einmalig wieder her.

| Variable | Bedeutung |
|---|---|
| `NEXTXCH_RESTORE_FROM` | Quelle: `s3://bucket/prefix/`, `s3://bucket/paket.zip`, `https://.../paket.zip`, Pfad auf dem Host, `config-backup:<id>` |
| `NEXTXCH_RESTORE_SCOPE` | `config`, `domain:<name>`, `mailbox:<adresse>` oder `all` (Standard) |
| `NEXTXCH_RESTORE_MAPPING` | Pfad der Mapping-Datei |
| `NEXTXCH_BACKUP_PASSPHRASE` (oder `NEXTXCH_RESTORE_PASSPHRASE`) | Passphrase oder Wiederherstellungsschlüssel der Sicherung |
| `NEXTXCH_RESTORE_DATA_FROM` | Ort der Datensicherung, wenn die Quelle keine enthält (Verzeichnis, `s3://bucket/prefix`); REST `dataFrom`, CLI `--data` |
| `NEXTXCH_RESTORE_PRUNE` | `true`: Objekte der Neuinstallation entfernen, die nicht im Paket sind |
| `NEXTXCH_RESTORE_WITH_CREDENTIALS` | auch Passwörter (inkl. 2FA), API-Schlüssel und Lizenz; beim ersten Start Standard `true`, `false` lässt sie weg |
| `NEXTXCH_RESTORE_TEST_MAIL` | `mailpit`, `mailpit:host:port` oder ein lokales Postfach; nie externe Adressen |
| `NEXTXCH_RESTORE_BEARER` | Bearer-Geheimnis für `https://`-Quellen; wird nur an den Host aus `NEXTXCH_RESTORE_BEARER_HOST` gesendet |
| `NEXTXCH_RESTORE_BEARER_HOST` | Host (oder `host:port`, exakt verglichen), dem das Bearer-Geheimnis gehört; Pflicht, sobald `NEXTXCH_RESTORE_BEARER` gesetzt ist. Nur `https://` (`http://` nur an localhost) |
| `NEXTXCH_RESTORE_S3_ENDPOINT`, `_REGION`, `_ACCESS_KEY`, `_SECRET_KEY` | Zugang für `s3://`-Quellen |
| `NEXTXCH_RESTORE_FORCE` | `true`: trotz Abweichungen der Umgebung vom Mapping wiederherstellen (und die Datenbank eines Servers in Benutzung ersetzen, siehe "Sicherheit") |

Der erste Start nimmt nur signierte Datensicherungen an (es gibt keine Variable für `allowUnsigned`); eine Sicherung ohne
Katalogsignatur wird dann mit `nextxch-cli setup restore --data <ort> --allow-unsigned` oder `deploy --restore ... --allow-unsigned`
wiederhergestellt.

Der erste Start ist ein gemeinsamer Ablauf mit der Bare-Metal-Recovery (auch `Setup:RestoreFrom` usw., siehe `docs/protect/bare-metal-recovery.md`): er läuft nur auf einer frischen Installation, solange der Einrichtungsassistent offen ist, und schließt ihn nach Erfolg. Das Ergebnis steht in `{DataDirectory}/pipeline-restore/first-start.json`. Solange dort `"ok": true` steht, wird die
Variable bei weiteren Starts ignoriert. Ein abgebrochener Lauf wird beim nächsten Start fortgesetzt. Helm: `restore.*` in
`values.yaml` (während des Restores `replicaCount: 1` bzw. `autoscaling.enabled: false`).

## Quelle

* Konfigurationspaket (`.zip` aus Admin > Sicherung & Wiederherstellung > Konfiguration oder `nextxch-cli config backup -o`).
* Verzeichnis mit `config/*.zip` (der alphabetisch letzte Name gewinnt) und/oder einer Datensicherung (`nextxch-backup.json`).
* S3-Präfix mit `config.zip` und/oder einer Datensicherung.

## Idempotent und wiederaufnehmbar

Jeder Lauf (Quelle + Umfang + Mapping) hat eine Fortschrittsdatei unter `{DataDirectory}/pipeline-restore/runs/`. Derselbe
Befehl setzt nach einem Abbruch beim letzten fertigen Schritt fort; Blobs, deren SHA-256 schon im Speicher liegt, werden
übersprungen. Ein fertiger Lauf wird nicht wiederholt (`--restart` erzwingt einen neuen Lauf). Es läuft immer nur ein Restore.

## Mapping

Schreibt Hostnamen, IP-Adressen und Pfade in der wiederhergestellten Konfiguration um, legt fest, woher die Zertifikate
kommen (`backup`, `acme`, `files`), und beschreibt Datenbankanbieter und Speicherziel des neuen Hosts. Der Trockenlauf zeigt
jede Ersetzung (Datei, alt, neu, Anzahl). Maildomänen werden nie umbenannt.

**Umfang der Daten:** Die Datenwiederherstellung der Pipeline stellt den ganzen Server wieder her (Umfang `all`). Bei
`domain:<name>` kommt die Konfiguration der Domäne zurück, der Datenteil meldet "nicht verfügbar"; einzelne Domänen und
Postfächer kommen nach dem Konfigurations-Restore mit `nextxch-cli restore start --source backup` aus der Datensicherung zurück.
`mailbox:<adresse>` bricht deshalb mit `DATA_RESTORE_UNAVAILABLE` ab.

**Datenbankanbieter wechseln (z. B. SQLite nach PostgreSQL):** Der neue Host wird mit dem Zielanbieter installiert bzw.
gestartet (`Storage__Provider`, Verbindungszeichenfolge aus der im Mapping genannten Variablen); der Restore prüft das und
bricht bei Abweichung ab. Ein Umzug einer bestehenden Datenbank zwischen Anbietern an Ort und Stelle wird noch nicht
unterstützt; die Datenwiederherstellung schreibt den anbieterneutralen Snapshot der Datensicherung in den laufenden Anbieter.

## Prüflauf

* Hash-Stichprobe: SHA-256 von gespeicherten Blobs (Standard 20, `--hash-sample`).
* Health: Datenbank, Cache, Domänen (die CLI fragt zusätzlich `/health` von außen ab).
* Testmail an Mailpit (`127.0.0.1:52025`) oder an ein lokales Postfach des wiederhergestellten Servers, nie an externe Adressen.
* DNS/MX (optional, `--dns-instructions`): Liste der umzustellenden Einträge; `nextxch-cli dns <domain> --bind` gibt die Zone aus.

## Sicherheit

* **Signatur:** Der Katalog jeder Datensicherungsversion ist mit Ed25519 signiert (`catalog.json.sig`, siehe
  `docs/protect/backup-format.md`). Eine Signatur, die nicht passt, wird immer abgelehnt (`SIGNATURE_INVALID`). Ein Katalog
  ohne Signatur wird abgelehnt (`SIGNATURE_MISSING`, im Pipeline-Restore als `DATA_BACKUP_UNUSABLE`), außer mit
  `allowUnsigned` (REST) bzw. `--allow-unsigned` (CLI). Plan und Ergebnis zeigen im Schritt `data-signature` die
  Schlüssel-Id der Signatur: vor dem Bestätigen mit der Schlüssel-Id des alten Servers vergleichen.
* **Server in Benutzung:** Die Datenwiederherstellung ersetzt die ganze Datenbank. Auf einem Server, der mehr als den
  Bootstrap enthält und dessen Einrichtungsassistent geschlossen ist, bricht der Restore vor dem ersten Schreiben mit
  `DATABASE_IN_USE` (HTTP 409) ab. Mit `force` (`--force`, `NEXTXCH_RESTORE_FORCE=true`) wird sie trotzdem ersetzt; vorher
  schreibt der Server einen Sicherheits-Snapshot der aktuellen Datenbank nach `{DataDirectory}/data-backup/pre-restore/`.
* **Einrichtungs-Token:** Der Einrichtungsassistent (`/setup/`, `/api/setup`) und `nextxch-cli setup restore` brauchen das
  einmalige Token aus `{DataDirectory}/first-run/setup-token.txt` (Header `X-Nextxch-Setup-Token`, CLI
  `NEXTXCH_SETUP_TOKEN`), auch auf dem Server selbst, außer bei `Setup:TrustLoopback=true`. `deploy --restore` nutzt
  stattdessen einen Integrations-Schlüssel mit dem Scope `deploy.restore` oder eine Admin-Sitzung mit Step-up.
* **Bearer-Geheimnis:** `NEXTXCH_RESTORE_BEARER` geht nur an den Host aus `NEXTXCH_RESTORE_BEARER_HOST` und nur über
  `https://`; Weiterleitungen tragen es nicht weiter. Ohne `NEXTXCH_RESTORE_BEARER_HOST` bricht der Download ab.
* **SMB/UNC:** Pfade wie `\\host\share` aus der REST-API, der CLI oder dem Assistenten werden nur angenommen, wenn sie in
  einem eingerichteten Sicherungsziel (Sicherung & Wiederherstellung > Zeitpläne & Ziele) liegen, sonst
  `LOCATION_NOT_ALLOWED`. So kann niemand den Server dazu bringen, sich mit seinem Dienstkonto bei einem fremden Host
  anzumelden. Auf dem Server selbst gesetzte Variablen (`NEXTXCH_RESTORE_FROM`, `NEXTXCH_RESTORE_DATA_FROM`) gelten als
  vertrauenswürdig. Dasselbe gilt für die Quelle des Live-Sync.

## Live-Sync für den Anbieterwechsel

Nach dem vollständigen Restore folgt der neue Server dem alten mit Delta-Läufen bis zur Umschaltung; der Umzug braucht
dadurch nur ein kurzes Einfrieren statt einer langen Auszeit. Der alte Server schreibt weiter seine Datensicherung (C3, z. B.
stündlich nach S3); jeder Lauf übernimmt nur, was sich zwischen der zuletzt übernommenen und der neuesten Sicherungsversion
geändert hat:

* Blobs nach SHA-256: nur Hashes, die die übernommene Version nicht kannte, und nur, wenn sie hier noch nicht liegen.
* Tabellen: gleicher Inhalts-Hash = übersprungen; sonst Zeilen nach Primärschlüssel. Tabellen mit Änderungszeitstempel
  (`updated_at_utc`, `modified_at_utc`, ...) übernehmen Zeilen, die neuer sind als die neueste Änderung der übernommenen
  Version, alle anderen werden per Zeilen-Hash verglichen; Schlüssel, die in der neuen Version fehlen, werden gelöscht.
  Tabellen ohne Primärschlüssel werden als Ganzes ersetzt.
* Zustandsdateien des Datenverzeichnisses nach Inhalts-Hash.

```
nextxch-cli deploy --restore s3://dr-bucket/nextxch/ --scope all --yes                       # 1. vollständiger Restore (Basis)
nextxch-cli deploy --restore s3://dr-bucket/nextxch/ --live-sync --dry-run                   # verbleibendes Delta, ändert nichts
nextxch-cli deploy --restore s3://dr-bucket/nextxch/ --live-sync --interval 5m --until-cutover   # 2. dem alten Server folgen
nextxch-cli deploy --restore s3://dr-bucket/nextxch/ --cutover                               # 3. Anleitung zum Einfrieren
nextxch-cli deploy --restore s3://dr-bucket/nextxch/ --cutover --source-frozen               # 4. letzte Sicherung, letzter Lauf
```

Gelesen wird die Datensicherung des alten Servers über `DataBackupDeltaSource` (Verzeichnis, SMB-Freigabe oder S3-Präfix,
Zugang wie beim Restore). Die Quelle ist immer ein Ort auf dem Server bzw. in S3; hochgeladen wird nichts.

* Basis: die Datenversion des abgeschlossenen `deploy --restore` aus derselben Quelle oder `--since <version>`.
* Idempotent und wiederaufnehmbar: Fortschritt in `{DataDirectory}/pipeline-restore/live-sync.json` (übernommene
  Version, fertige Tabellen eines laufenden Laufs; im Cluster im gemeinsamen Speicher, clusterweit nur ein Lauf zugleich).
  Derselbe Befehl erneut ändert nichts ("up to date") oder setzt den abgebrochenen Lauf fort.
* Zeilen werden per Upsert geschrieben (vorhandene Zeilen werden aktualisiert, Kindzeilen mit ON DELETE CASCADE bleiben),
  Einfügungen und Änderungen in Fremdschlüssel-Reihenfolge, Löschungen danach Kinder zuerst. Ein Sync einer Domain oder
  Mailbox löscht nie Zeilen, die die Sicherung nicht enthält, und ersetzt nie eine Tabelle ohne Primärschlüssel; eine solche
  Tabelle oder eine, deren Schlüsselspalte in der Sicherung fehlt, wird als `aborted` gemeldet. Große Tabellen werden mit
  begrenztem Speicher verglichen (Sortierung auf der Platte).
* Jedes Ergebnis meldet das verbleibende Delta: neuere Versionen auf dem alten Server und den Rückstand des übernommenen Stands.
* Signatur wie beim Restore: Versionen ohne Katalogsignatur werden abgelehnt (`SIGNATURE_MISSING`, HTTP 400), bevor etwas
  geschrieben wird, außer mit `--allow-unsigned` (gilt für `--live-sync` und `--cutover` und für jede Version, die der Lauf
  liest, auch die bereits übernommene); eine falsche Signatur immer (`SIGNATURE_INVALID`). Das Ergebnis nennt die
  Schlüssel-Id (`signingKeyId`, Schritt `signature`) bzw. `unsigned: true`.
* Umschaltung: nextxch hat noch keinen Nur-Lesen- oder Wartungsschalter, der alte Server wird daher von Hand eingefroren:
  eingehende Mail- und Client-Ports an seiner Firewall sperren (Dienst weiterlaufen lassen), dort eine letzte Datensicherung
  starten (`nextxch-cli backup run --full`), dann mit `--cutover --source-frozen` bestätigen. Der Server wartet auf eine
  Sicherung nach dem Einfrieren, übernimmt sie mit vollständigem Zeilenvergleich (`--full-diff`) und einem Abgleich der
  Schlüssel mit der Datenbank dieses Servers (fehlende Zeilen geschrieben, übrige gelöscht) und schließt den Live-Sync ab. Danach den neuen Server einmal neu starten und DNS umstellen.
* Während des Umzugs mindestens zwei Sicherungsversionen auf dem Ziel behalten (Aufbewahrung), sonst lässt sich das Delta
  zur übernommenen Version nicht berechnen (`BASELINE_GONE`, dann mit `--restart` neu wiederherstellen).
* REST: `POST /api/v1/deploy/live-sync` `{source, scope, passphrase, dryRun, since, fullDiff, allowUnsigned, stepUpToken}`
  (`dryRun` ist standardmäßig `true`), `POST /api/v1/deploy/live-sync/cutover` `{source, scope, passphrase, sourceFrozen,
  frozenAtUtc, allowUnsigned, stepUpToken}`, `GET /api/v1/deploy/live-sync`. Anmeldung wie beim Restore (Scope
  `deploy.restore`; eine Admin-Sitzung braucht für echte Läufe und die Umschaltung einen Step-up); Business-Lizenz.

## GitLab CI

`gitlab/.gitlab-ci.yml` enthält beide Pipelines. Restore: Build > Pipelines > Pipeline ausführen mit `RESTORE_SOURCE`,
`RESTORE_SCOPE`, `PLAN_ONLY`, `WITH_CREDENTIALS`, `DNS_STEP`; die Jobs `plan` und `restore` laufen auf einem Shell-Runner mit
Docker auf dem neuen Host (Tag `nextxch-target`), `restore` auf der Umgebung `production` (mit Freigabe schützen). DR-Probe:
ein Pipeline-Zeitplan (`17 3 * * *`) mit der Variablen `NEXTXCH_PIPELINE=dr-probe`, Job `dr-probe` auf einem Runner mit Tag
`docker`, Bericht im Artefakt `dr-report.md`. Geheimnisse als maskierte, geschützte CI/CD-Variablen (Liste im Dateikopf).
Mailpit läuft als Container neben dem Job; Testmails verlassen ihn nie.

## Azure DevOps

`azure-devops/azure-pipelines.yml` (Restore, manueller Lauf mit den Parametern `source`, `scope`, `planOnly`,
`withCredentials`, `dnsStep`) läuft auf einem selbst gehosteten Agent-Pool `nextxch-target` auf dem neuen Host; der Restore ist
ein Deployment-Job auf der Umgebung `production` (dort eine Freigabe-Prüfung einrichten).
`azure-devops/azure-pipelines-dr-probe.yml` läuft nächtlich auf `ubuntu-latest` und schreibt den Bericht in die
Laufzusammenfassung. Variablen kommen aus den Variablengruppen `nextxch-restore` und `nextxch-dr-probe`; Geheimnisse werden
ausdrücklich in die Schritte übergeben (Azure stellt geheime Variablen sonst nicht bereit).

## Stand dieser Version

* Konfiguration: vollständig (C2-Paket, Mapping, Zertifikate, Prüfungen).
* Daten: vollständige Server-Wiederherstellung aus der Datensicherung (C3) über `IDataRestoreRunner`
  (`DataBackupPipelineRunner` auf `DataBackupServerRestore`): Blobs (vorhandene per SHA-256 übersprungen, jeder neue geprüft),
  Datenbank-Snapshot, Zustandsdateien und Archiv-Manifest (Aufbewahrung und Legal Hold neu gesetzt), mit Fortschritt und
  Wiederaufnahme. Derselbe Code steckt hinter dem Assistenten, `setup restore --data` und dem ersten Start. Einzelne Domänen
  und Postfächer: `nextxch-cli restore start --source backup` (siehe "Umfang der Daten").
* Sicherheit des Restores: Einrichtungs-Token, `DATABASE_IN_USE` mit `--force` und Sicherheits-Snapshot, Ablehnung
  unsignierter Kataloge ohne `allowUnsigned`, `NEXTXCH_RESTORE_BEARER_HOST`, SMB/UNC nur aus eingerichteten Zielen (siehe
  "Sicherheit").
* Live-Sync: Delta-Logik, SQL-Schreiber (SQLite, PostgreSQL, SQL Server), Fortschritt, Umschaltung sowie CLI/REST, gelesen
  aus der echten Datensicherung des alten Servers (`DataBackupDeltaSource`); Signaturprüfung wie beim Restore.
* CI-Vorlagen: GitHub Actions, GitLab CI, Azure DevOps, Ansible.
* Grenzen: kein Umzug einer Datenbank zwischen Anbietern an Ort und Stelle (siehe "Mapping"); kein Nur-Lesen- oder
  Wartungsschalter für die Umschaltung (der alte Server wird von Hand eingefroren); der SQLite-Volltextindex ist nicht Teil
  der Sicherung, die Datenwiederherstellung startet danach eine Neuindizierung (bis sie fertig ist, findet die Suche nicht
  alle wiederhergestellten Mails).

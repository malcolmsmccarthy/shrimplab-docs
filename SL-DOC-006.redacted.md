**ShrimpLab**

**Data Pipeline & Logging Architecture**

MQTT ingest to PostgreSQL/TimescaleDB, the JSONL edge logger, and
SQL-backed chart retrieval

| **Document** | Data Pipeline & Logging Architecture |
|----|----|
| **Document number** | SL-DOC-006 |
| **Revision** | E |
| **Date** | 2026-06-19 |
| **Scope** | Ingest bridge and TimescaleDB persistence on the backend server, the JSONL edge logger (retained as design documentation, superseded as the durability mechanism by the database backups in SL-DOC-007 §4.5), and Mac-side SQL retrieval/charting |
| **Prepared by** | <AUTHOR> |
| **Status** | Released — telemetry live end-to-end into TimescaleDB on the backend server (<DB_CT>); 55k historical records migrated from the Pi. The JSONL edge logger was found subscribed to a now-orphaned broker and is not a live safety net; database durability is provided by the physical and logical backups in SL-DOC-007 §4.5. Pi decommissioning pending. |
| **Supersedes** | Rev D (2026-06-19) |
| **Rev E changes** | JSONL safety-net correction and database-backup documentation, from the post-cutover operating session (2026-06-19). The JSONL edge logger that Rev D framed as a live dual-write safety net was found subscribed to the now-orphaned plaintext broker rather than the live TLS broker — so it had not been capturing the stream since the broker cutover, and a database outage would not have been recoverable from it. §1, §1.1, §2, and §2.3 are corrected to remove the dual-write-safety-net framing; database durability is now provided by the physical and logical backups documented in SL-DOC-007 §4.5 (Proxmox vzdump and pg_dump, both restore-verified, both landing on a separate host, <BACKUP_HOST>). The §2–§4 logger / rotation / sizing detail is retained as a record of the edge-logging design, and the historical JSONL it produced — which seeded the 55k-record migration — is kept as a cold archive pending Pi decommission. Separately, a naked pg_restore was found to silently flatten the TimescaleDB hypertable and drop its foreign keys; the required timescaledb_pre_restore() / timescaledb_post_restore() procedure is documented in SL-DOC-007 §4.5. |
| **Rev D changes** | Major architecture change: the authoritative datastore moved off the Pi flat-file log to a PostgreSQL / TimescaleDB hypertable on the backend server (<DB_CT>, <DB_HOST>, <DB_HOST>). §1–§1.1 rewritten: the Pi is no longer the source of truth or DB host — the MQTT broker moved to its own container (<BROKER_CT>) and an ingest bridge running in <DB_CT> subscribes and writes each reading into the multi-tenant readings hypertable (owner-scoped, RLS-enforced). §2 reframed: the Pi’s handle-owning JSONL logger is retained but demoted from primary persistence to a dual-write edge backup. §5 rewritten end-to-end: retrieval no longer scps a snapshot from the Pi — make_chart.py now queries the database directly over mutual TLS as a SELECT-only reader role (psql service=<DATABASE>), so the snapshot model, the archive-aware fetch (old §5.1/§5.3), and the gzip-archive retrieval are superseded. 55,367 historical records were migrated from the Pi JSONL into TimescaleDB (column rename temp_c → water_temp_c; the four derived psychrometric fields are now computed on read by a view, not stored). The Pi-side rotation/archival design (§3–§4) and the record schema (§6) are retained for the edge logger. Full backend, broker, certificate, and read-path detail in SL-DOC-007. |
| **Rev C changes** | §5 retrieval pipeline gained an archive-aware interactive mode. Omitting the hours argument (pull \<tank\>) now retrieves across both the hot log and the gzip archives: a Python wrapper (pull_archive.py) prompts for a CT date range, computes which files the range needs (hot file and/or per-month archives), fetches only the existing subset from the Pi via ssh/scp, decompresses, and merges them into the transient snapshot before charting. New §5.3 documents the four-stage pipeline (file selection, existence check & fetch, merge & dedup, integration), the ±6-hour timezone padding on month selection (so UTC/CT month-boundary records are never missed), the graceful degradation when requested archives do not yet exist, and the hot-wins-on-conflict dedup rule. The explicit-hours fast path (pull \<tank\> \<hours\>) is unchanged. Both paths were validated end-to-end against <EDGE_NODE>, including a real gzip archive. Pi-side logging, rotation, storage, and schema sections are unchanged. |
| **Rev B changes** | §5 retrieval pipeline updated for the 2026-06-17 make_chart.py / pull changes: the hours argument is now optional — omitting it launches an interactive prompt for a date range (YYYY-MM-DD) and an optional recurring per-day time-of-day window, with a guard that flags requested ranges extending past available data · a json token added to the panels slot (pull \<tank\> \<hours\> json) writes a keyed JSON record array instead of a chart · the chart x-axis now uses ISO date labels at day boundaries with auto-scaling tick density for multi-day windows · the EXCLUDE list gained the 2026-06-17 pH re-calibration window. Same-day additions (2026-06-17, later): EXCLUDE windows are now drawn as labelled “calibration” bands; the pipeline auto-detects node-publishing gaps (\>15 s) and classifies each as a red “Powered off” (reboot) or blue “Network loss” band using the firmware boot_id (§5, §6); the §6 record-schema table gained boot_id and uptime_s; and the SL-DOC-004 cross-reference was corrected to Rev D. Pi-side logging, rotation, and storage sections are unchanged. |
| **Rev A changes** | Initial issue. Documents the handle-owning MQTT logger (<DATABASE>_logger.py) that replaced the shell-redirect service; the 30-day rotation/gzip-archive system (<DATABASE>_rotate.py); storage layout and sizing; and the pull / make_chart.py retrieval pipeline. |
| **Related documents** | SL-DOC-004 Firmware Reference (Rev E) · SL-DOC-001 Wiring Schematic · SL-DOC-003 Calibration & Commissioning · SL-DOC-007 Backend & Infrastructure Architecture |
| **Reference standards** | OASIS MQTT v3.1.1 (29 Oct 2014) · TLS 1.2/1.3 · PostgreSQL / TimescaleDB · systemd · gzip (RFC 1952) |

# 1 Purpose & Overview

This document describes everything that happens to a sensor reading
**after** it leaves the SL-NODE-001 firmware. The firmware (SL-DOC-004)
samples four sensors, converts each raw value, and publishes a combined
JSON record over Wi-Fi by mutually-authenticated MQTT to a Mosquitto
broker every 5 seconds. This document picks up at the broker and covers
three stages: (1) ingest into a PostgreSQL/TimescaleDB time-series
database on the backend server, (2) the JSONL edge logger that
previously ran alongside ingest (now superseded as a safety net — see §2
and SL-DOC-007 §4.5), and (3) on-demand SQL retrieval and charting on
the Mac. The authoritative datastore is the database, not the Pi’s flat
file. The backend itself — the Proxmox host, the database and broker
containers, the multi-tenant schema, and the certificate trust chain —
is specified in SL-DOC-007; this document covers the data path that runs
on top of it.

**Pipeline at a glance.** ESP32-S3 reads, filters, converts, and
publishes over mutual TLS → Mosquitto broker (<BROKER_CT>) → an ingest bridge
(<DB_CT>) subscribes and INSERTs each record into the TimescaleDB
readings hypertable → the Mac queries the database directly over TLS on
demand and renders a multi-panel chart. (The Pi’s JSONL edge logger once
ran alongside ingest, but was found subscribed to the now-orphaned
broker and is no longer a live capture path; database durability is
provided by the backups in SL-DOC-007 §4.5.)

**Division of responsibility.** The broker is the hub: it fans each
published record to its subscribers, and the ingest bridge — the one
production subscriber — writes every record into TimescaleDB (the
authoritative store). The backend captures and stores; the Mac queries
and renders. This separation keeps the always-on ingest path isolated
from interactive charting. Database durability is not provided by the
edge logger — that logger was found subscribed to a now-orphaned broker
and is not a live safety net — but by the physical and logical backups
in SL-DOC-007 §4.5. (The 55k-record migration in §5 was nonetheless
backfilled from the historical JSONL the logger produced before the
broker cutover, which is retained as a cold archive.)

## 1.1 Hosts and roles

| **Host** | **Identity** | **Role** |
|----|----|----|
| <EDGE_NODE> | <USER2>@<EDGE_NODE> | Headless Raspberry Pi. Edge node, pending decommission. Ran the MQTT-to-JSONL logger, which was found subscribed to the now-orphaned broker and is not a live backup writer (see §2). No longer the broker or the authoritative datastore. Retains the historical JSONL that seeded the database migration, kept as a cold archive. |
| <DB_HOST> (<DB_CT>) | <DB_HOST> | LXC container on the Proxmox host. Runs PostgreSQL / TimescaleDB — the authoritative datastore. Hosts the ingest bridge (subscribes to the broker and writes each reading) and serves SQL reads to the Mac over mutual TLS. See SL-DOC-007. |
| <BROKER_HOST> (<BROKER_CT>) | <BROKER_HOST> | LXC container on the Proxmox host. Runs the Mosquitto broker (TLS-only, port 8883, client-certificate auth with per-node CN ACLs). The single hub the ingest bridge subscribes to. See SL-DOC-007. |
| Mac | (local) | Retrieval and rendering. Queries the database directly on demand over mutual TLS as a SELECT-only reader role, bins the result, and produces the chart and data workbook. No always-on role. |

# 2 MQTT Ingest & Logging Service

**Status of this section (Rev E).** As of this revision the JSONL logger
described in §2–§4 is neither the authoritative datastore (that role
belongs to TimescaleDB, §1 and §5) nor a live safety net. During the
post-cutover operating session it was found still subscribed to the
now-orphaned plaintext broker rather than the live TLS broker, so it has
not been capturing the stream since the broker moved to the <BROKER_HOST>
container — a database outage would not have been recoverable from it.
Database durability is instead provided by the physical and logical
backups in SL-DOC-007 §4.5. The logger is pending decommission;
everything in §2–§4 (the handle-owning logger, rotation, archival, and
storage sizing) is retained as a record of the edge-logging design and
because the historical JSONL it produced — from before the cutover —
seeded the migration in §5.

The logging service subscribes to the node’s combined state topic and
appends each received JSON line to an on-disk log. It is a systemd
service that starts on boot, restarts on failure, and runs unattended.

**Topic and file.** The service subscribes to <TOPIC_ROOT>/<NODE_ID>/state and
appends to /home/<USER2>/<DATABASE>-logs/<NODE_ID>_live.jsonl. One MQTT record
produces one newline-terminated JSON object in the file. At one record
per 5 seconds this is ~17,280 records/day.

## 2.1 Handle-owning logger (<DATABASE>_logger.py)

The logger is a small Python program (/home/<USER2>/<DATABASE>_logger.py)
that owns the output file handle directly and can cleanly close and
reopen it on receipt of SIGHUP. This reopen-on-signal capability is the
foundation that makes safe rotation possible (see §3).

**Invocation.**

python3 /home/<USER2>/<DATABASE>_logger.py \<tank_id\> \<logfile_path\>

**Behaviour:**

- Subscribes to <TOPIC_ROOT>/\<tank_id\>/state via mosquitto_sub and
  streams each line into a line-buffered file handle it holds open.

- On SIGHUP, it closes the current handle and reopens the same path. If
  a rotation has swapped the file underneath it, the logger seamlessly
  resumes writing to the new file.

- Parameterised by \<tank_id\>, so a single program serves every tank in
  the fleet (<NODE_ID>…tankN) with a per-instance log path.

**Why it replaced the shell redirect.** The previous service used a
shell redirect (mosquitto_sub … \>\> file). With \>\>, the shell holds
an append handle to a fixed inode; renaming or trimming the file out
from under it causes the logger to keep writing to the old
(now-detached) file, silently. That behaviour is incompatible with
rotation. The handle-owning logger reopens on demand, eliminating the
lost-write failure mode. The reopen handoff was validated to lose zero
records (consecutive records across a swap were exactly one publish
interval, 5 s, apart).

## 2.2 systemd unit

The service is defined at /etc/systemd/system/<DATABASE>-logger.service.
Key fields:

| **Field** | **Value / Notes** |
|----|----|
| Type | simple |
| User | <USER2> |
| ExecStart | /usr/bin/python3 /home/<USER2>/<DATABASE>_logger.py <NODE_ID> /home/<USER2>/<DATABASE>-logs/<NODE_ID>_live.jsonl |
| Restart | always (RestartSec=5) |
| After / Wants | network-online.target, mosquitto.service |

**Operational note.** A backup of the prior unit is retained at
<DATABASE>-logger.service.bak. Reverting is a copy-back, daemon-reload,
and restart.

## 2.3 Ingest bridge (primary write path)

Alongside the backup logger, a second subscriber — the ingest bridge —
is the authoritative write path. It runs inside the database container
(<DB_CT>) as a systemd service, subscribes to the same combined state
topic over the TLS broker, and writes each received reading into the
TimescaleDB readings hypertable. Running the bridge in the same
container as the database lets it connect to PostgreSQL over the local
socket as a dedicated, least-privilege writer role, so the write path
never crosses the network.

Mapping. The bridge translates the JSON record to table columns: tank
and ts as written, temp_c stored as water_temp_c, and ph / ph_raw /
air_temp_c / tds_ppm / ec_us / humidity_pct / pressure_hpa stored
directly; owner_id is set from the node’s tenant. The derived
psychrometric fields the firmware emits are not stored — they are
recomputed on read by a database view — keeping the stored row to
measured quantities. Writes are idempotent on the (tank_id, ts) primary
key, so a reconnect or replay cannot create duplicates.

The writer role, the SECURITY-DEFINER function it uses, row-level
security, and the broker/certificate configuration are specified in
SL-DOC-007; this section records only that the bridge is the production
persistence path. The JSONL logger (§2.1–§2.2) was intended as its
parallel backup but is not a live safety net — see the §2 status note;
database durability is provided by the SL-DOC-007 §4.5 backups.

# 3 Log Rotation & Archival

**Status: built and validated; automated scheduling pending.** The
rotation script described here has been written and tested against a
copy of production data with a verified zero-loss result, but is **not
yet wired to a scheduler (cron/timer).** It is currently run manually.
Automation is the next planned step (see §7).

Rotation keeps the live log small — so retrieval stays fast regardless
of how long the project runs — while preserving 100% of history in
compressed archives. It is implemented by
/home/<USER2>/<DATABASE>_rotate.py.

**Invocation.**

python3 /home/<USER2>/<DATABASE>_rotate.py \<tank_id\> \<live_logfile\>
\<keep_days\>

## 3.1 Algorithm and integrity guarantees

For each run the script partitions the live file by record timestamp
into “older than keep_days” (to be archived) and “within the hot window”
(to be retained), then:

- Appends archived records to per-month gzip files
  archive/\<tank\>\_YYYY-MM.jsonl.gz — **append-only**; existing history
  is never overwritten.

- Writes retained records to a temporary file in the same directory and
  **atomically renames** it over the live file (os.replace). The live
  file is never in a half-written state; if the script dies mid-run, the
  live file is untouched and only an orphan temp file remains.

- Sends SIGHUP to the running logger so it reopens the freshly-trimmed
  live file (see §2.1).

- Unparseable lines are **retained, never discarded** — a malformed
  record (e.g. a partially-written line) is kept in the hot window so
  data is never lost to a parse error.

- If nothing is older than the window, the script makes **no changes**
  to the file or logger — it is safe to run on any schedule, including
  when there is nothing to do.

**Conservation property.** Every input record is written to exactly one
destination (archive or retained live file). Validation on a real
snapshot confirmed the arithmetic conserves exactly: total = archived +
retained, with no loss or duplication.

## 3.2 Configured retention

| **Parameter** | **Value** |
|----|----|
| Hot window (keep_days) | 30 days |
| Approx. hot-file size | ~130 MB (30 × ~4.3 MB/day, one tank) |
| Archive granularity | One gzip file per calendar month per tank |
| Archive compression | gzip, lossless (~10:1 on this JSON — highly repetitive keys) |

**Why 30 days.** The hot window only needs to cover the longest window
pulled in a single chart. 30 days comfortably covers any normal
retrieval while keeping the live file bounded so parse time stays
roughly constant over the life of the project. The window is a single
tunable argument and can be changed without code edits.

# 4 Storage Layout & Sizing

## 4.1 On-disk layout (Pi)

| **Path** | **Contents** |
|----|----|
| /home/<USER2>/<DATABASE>-logs/ | Logging root. |
| <NODE_ID>_live.jsonl | Active log (hot window). Read by the Mac pull. |
| archive/ | Compressed long-term history. |
| <NODE_ID>_YYYY-MM.jsonl.gz | One gzip file per month per tank (append-only). |

## 4.2 Sizing

| **Quantity**             | **Figure**                              |
|--------------------------|-----------------------------------------|
| Raw rate (one tank)      | ~250 B/record × 17,280/day ≈ 4.3 MB/day |
| One year, uncompressed   | ~1.5 GB                                 |
| One decade, gzip archive | ~1.6 GB (≈10:1)                         |
| Storage device           | NVMe on /dev/sda2, 917 GB, ~1% used     |

**Headroom.** Disk is not the constraint on this design — a decade of
archived history is under 2% of the drive. The constraint that rotation
addresses is **retrieval latency**: an ever-growing single file is
re-read in full on every pull. The signal that the flat-file approach
has been outgrown is pull latency, not disk usage; at that point a
time-series database (added as an additional broker subscriber) is the
intended successor.

# 5 Data Retrieval & Charting Pipeline (Mac)

Retrieval is a single parameterised shell function, pull, defined in the
Mac’s ~/.zshrc. It queries the TimescaleDB database directly over mutual
TLS, runs the processing script on the returned rows, and opens the
resulting chart. No file is copied from the Pi.

**Syntax.**

pull \<tank#\> \[hours\] \[panels\]

| **Argument** | **Meaning** |
|----|----|
| tank# | Required. Tank number (selects the source log and output filenames). |
| hours | Optional. Window to chart, in hours; accepts decimals (e.g. 3.25 = 3 h 15 m). Omit to enter interactive mode: the script prompts for a start/end date (YYYY-MM-DD) and an optional recurring per-day time-of-day window (HH:MM start/end applied to each day in the range). A guard flags a requested range that extends before or past the data actually present. |
| panels | Optional, default all. Comma-separated, no spaces. Chart tokens: ph, temp, tds, ambient. Special token json: emits the binned data as a keyed JSON record array (tank\<N\>\_data.json) and opens it, skipping chart generation. |

**Examples:**

- pull 1 24 — all four panels, last 24 h.

- pull 1 48 ph,temp — pH and temperature panels, last 48 h.

- pull 1 3.25 ambient — atmospheric panel only, last 3 h 15 m.

- pull 1 — hours omitted; enters the interactive date-range /
  time-of-day prompt.

- pull 1 24 json — last 24 h as a JSON record array (no chart).

## 5.1 Query model

Each pull issues a parameterised SQL query to the TimescaleDB readings
hypertable and processes the returned rows. There is no snapshot file
and no copy from the Pi: the database is the single source, and the time
window is applied as a WHERE ts \>= … predicate server-side, so only the
rows needed for the chart cross the wire. The connection is made with
psql service=<DATABASE>, a named service entry that resolves to the
database container and supplies the mutual-TLS material (CA, client
certificate and key) and the SELECT-only reader role; the password is
held in the operating system's credential store, never in the script. Output files
(chart, data workbook) are keyed to the tank number and overwritten each
run — the latest pull is always present, history is not accumulated on
the Mac. Because the database holds the full history (the 30-day
hot-window limitation of the old flat-file model is gone), a single
query can reach any date range without assembling archives.

Reader role and isolation. The Mac connects as a least-privilege role
that can only SELECT, scoped by row-level security to its own owner’s
rows; it cannot write, and it cannot see another tenant’s data. The
credentials, certificate trust chain, and the SECURITY-DEFINER ingest
role that writes the data are all specified in SL-DOC-007. This document
treats the database as a read source with a fixed connection contract.

## 5.2 Processing (make_chart.py)

The processing script applies the following stages:

| **\#** | **Stage** |
|----|----|
| 1 | Read the rows returned by the SQL query; any row with a malformed or null field is skipped defensively. (The query is delivered as CSV via psql COPY, so parsing is column-wise rather than JSON line-by-line.) |
| 2 | Exclude probe-out windows by timestamp (an EXCLUDE list of cal/buffer periods), so brief out-of-tank excursions do not distort the chart. Timestamp-based, not value-based — it cannot discard legitimate readings. Each excluded window is also shaded on the chart as a labelled “calibration” band (so the resulting gap reads as intentional rather than as missing data or a dead line bridged across the hole). |
| 3 | Window to the last N hours, relative to the newest record in the result set (robust to clock skew), not wall-clock now. If hours is omitted, the window is instead an interactive date range with an optional recurring per-day time-of-day filter (the time-of-day filter selects the same clock-time window within each day across the range — useful for comparing the same hours day over day). |
| 4 | Bin to 5-minute means (pandas resample), turning the dense 5-second stream into a readable series. |
| 5 | Write outputs. Default: a data-only workbook tank\<N\>\_data.xlsx (all channels, no embedded chart) and a multi-panel gradient PNG tank\<N\>\_chart.png. With the json panel token: the workbook plus tank\<N\>\_data.json (a keyed record array of the binned data), and chart generation is skipped. |

**Panels.** Four stacked, time-aligned panels share one x-axis
(small-multiples layout): **pH** (value-mapped gradient), **temp**
(water as a value-gradient with air temperature as a dashed reference on
the same °C axis), **TDS** (value-gradient), and **ambient** (humidity
as a value-gradient with pressure as a dashed line on a secondary axis).
Each gradient panel is keyed to its own range; the y-axis carries the
actual value, so colour is redundant rather than load-bearing.

**X-axis.** The shared time axis uses ISO date labels (YYYY-MM-DD)
printed at each day boundary with HH:MM at intermediate ticks, so
multi-day windows are unambiguous. Tick density auto-scales with the
window span (denser for short pulls, sparser for long ones) to prevent
label collision without manual adjustment.

**Outage bands (auto-detected).** Separately from the manual EXCLUDE
calibration bands, the script scans the raw record stream for gaps where
the node stopped publishing — any interval longer than GAP_THRESHOLD_S
(15 s, i.e. three or more missed 5-second records; shorter gaps are
treated as single-publish jitter and ignored). Detection runs on the raw
data before exclusion and before binning, and any gap overlapping a
calibration window is skipped (the node keeps publishing through a
calibration, so probe-handling there is not an outage). Each remaining
gap is classified using the firmware boot_id field (SL-DOC-004 §6.2): if
boot_id changes across the gap the node rebooted — a power loss — drawn
as a red band labelled “Powered off”; if boot_id is unchanged the node
stayed up but lost the broker/network — a network loss — drawn as a blue
band labelled “Network loss”. Gaps in pre-boot_id data (no id on either
side) default to the red/“Powered off” treatment. Both band types are
validated against live events: a node power-cycle yields a boot_id
change (red), and a broker stop with the node left powered yields an
unchanged boot_id (blue).

**Output paths.** Script paths are home-relative
(os.path.expanduser("~/Desktop")) rather than hard-coded, so no username
appears in the code or console output.

## 5.3 Historical reach (no archive assembly)

The flat-file era split history across a 30-day hot log and per-month
gzip archives, so reaching an old date meant selecting, fetching,
decompressing, and merging the right archive files (the multi-stage
retrieval that occupied this section in Rev C). That machinery is gone.
TimescaleDB stores the entire history in one hypertable, transparently
partitioned into time chunks, so any date range — recent or old — is a
single query with a date predicate. There is no file selection, no
existence check, no scp, no gunzip, and no merge step; the database does
the time-range selection internally. The month-boundary timezone padding
and the hot-wins dedup rule that the old merge needed no longer apply,
because there is only one copy of each record and it is keyed by
(tank_id, ts).

Migration of prior history. The records logged during the flat-file era
were not lost in the cutover: 55,367 readings from the Pi’s JSONL (the
live log plus its older roll) were loaded into the hypertable with an
idempotent, conflict-skipping importer (ON CONFLICT (tank_id, ts) DO
NOTHING), bringing the database’s history back to the first logged
reading. The column rename applied at load time — temp_c → water_temp_c
— matches the schema in §6; the four derived psychrometric fields were
dropped on import because they are now computed on read by a database
view rather than stored. Eight truncated lines lacking a timestamp were
skipped (they cannot be placed in time). The JSONL files that seeded
this migration are retained on the Pi as a cold backup until the Pi is
formally decommissioned.

All downstream chart logic — exclusion bands, binning, outage-band
detection, and labelling — operates identically regardless of whether a
record was ingested live or backfilled from the migrated history,
because by the time it reaches the chart it is just a row in the result
set.

# 6 Record Schema (as consumed downstream)

Each line of the JSONL backup is one JSON object, and the same fields
are what the ingest bridge maps into database columns. The firmware
(SL-DOC-004 §6) is the authoritative source for the publish-side
contract; this table reflects the JSON record as published and logged.
Two points of difference at the database boundary: the water-temperature
field temp_c is stored in the column water_temp_c, and the four derived
psychrometric fields (dew_point_c, abs_humidity_gm3, vpd_kpa) are
computed on read by a view rather than stored. The remaining fields map
one-to-one.

| **Field** | **Unit** | **Notes** |
|----|----|----|
| tank | — | Node identity (e.g. <NODE_ID>). |
| ts | s | UTC epoch seconds; basis for windowing and archive month. |
| temp_c | °C | Water temperature (DS18B20). |
| tds_raw | counts | Raw TDS ADC value. |
| tds_ppm | ppm | Temperature-compensated TDS. |
| ec_us | µS | Electrical conductivity. |
| ph_raw | counts | Raw pH ADC value (64-sample mean per SL-DOC-004). |
| ph | pH | Converted pH (no temperature compensation — see SL-DOC-004). |
| air_temp_c | °C | Air temperature (BME280). |
| humidity_pct | % | Relative humidity (BME280). |
| pressure_hpa | hPa | Barometric pressure (BME280). |
| dew_point_c | °C | Derived dew point. |
| abs_humidity_gm3 | g/m³ | Derived absolute humidity. |
| vpd_kpa | kPa | Derived vapour-pressure deficit. |
| boot_id | — | Random per-boot id (esp_random()). The outage classifier compares it across a gap: changed = reboot (power loss), unchanged = network loss. See §5. |
| uptime_s | s | Seconds since boot (millis()/1000). Corroborates boot_id: continues across a network blip, resets to ~0 on a reboot. |

# 7 Operational Notes

## 7.1 Reopen mechanism (integrity)

The logger’s SIGHUP reopen is the single mechanism that lets rotation
modify the live file without losing records. Any process that moves or
replaces the live file **must** send SIGHUP to the logger afterward so
it reopens the new file. The rotation script does this automatically;
manual file operations on the live log must do the same.

## 7.2 Revert path (logger service)

If the logging service misbehaves, restore the prior unit:

sudo cp /etc/systemd/system/<DATABASE>-logger.service.bak \\

/etc/systemd/system/<DATABASE>-logger.service

sudo systemctl daemon-reload && sudo systemctl restart
<DATABASE>-logger.service

## 7.3 Pending automation

The rotation script (§3) is validated but runs manually. The planned
next step is to schedule it once daily (cron or a systemd timer) after
the logger has demonstrated a clean multi-day run on the current
service. Scheduling should be added as a separate, individually-verified
change rather than concurrently with a logger change.

## 7.4 Scaling to the fleet

Both the logger and the rotation script are parameterised by tank ID,
and the pull function takes the tank number as an argument — the design
extends to tanks 2–12 without per-tank duplication. Beyond a handful of
tanks, or when pull latency becomes noticeable on large logs, migrating
ingest to a time-series database (added as an additional broker
subscriber alongside the flat-file logger) is the intended evolution;
the flat-file logger and this retrieval pipeline can run unchanged
during such a transition.

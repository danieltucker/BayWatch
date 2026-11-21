# BayWatch

A self-hosted Docker app that creates a visual bay map for your NAS or server — showing which drive is in which slot, with live SMART health, temperature, warranty tracking, ZFS pool integration, and more.

No more pulling drives to figure out which one is which.

## Features

- **Visual bay map** — every chassis, disk shelf and remote instance as a bay grid in its real row × column shape; colour by health, temperature or ZFS pool group; map a new chassis quickly with **Place drives**, which walks the empty bays and matches each to a drive by serial
- **Fleet health at a glance** — one gauge segment per drive, a "Needs attention" list (damaged bays, failing or degraded drives, reallocated sectors, hot or disconnected drives) and an all-clear state when nothing does
- **Search** — find drives by serial, model, bay or pool, with matches highlighted on a mini bay map
- **Phone-friendly** — the same app reflows to a single-column layout with a bottom tab bar on small screens
- **SMART monitoring** — automated temperature, power-on hours, reallocated/pending sectors, and uncorrectable error collection
- **Drive health score** — drive-type-aware composite 0–100 score with ring gauge; click the ring for a per-factor breakdown modal with temperature history chart
- **Drive classification** — tag each drive as Consumer HDD, NAS HDD, Enterprise HDD, Consumer/Enterprise SSD, NVMe, or Optane; shapes the age curve and heat exposure scoring
- **Lifetime I/O** — cumulative bytes read and written shown on every drive card, sourced from SMART history
- **Per-drive metadata** — make, model, serial, capacity, firmware, form factor, RPM, drive type, rated TBW, ZFS pool assignment
- **ZFS pool integration** — pool topology panel with vdev tree, pool capacity widgets, and per-drive pool labels
- **Disconnected drive detection** — drives no longer found by the scanner are flagged in the bay grid and Drive Details panel; a toast and Telegram notification fire on disconnect
- **Drive history modal** — 90-day charts for temperature, used space, I/O activity, and reallocated sectors, accessible from any drive's details panel
- **Customizable widgets** — add, remove and drag to reorder: Avg Temp, Hottest Drive, Oldest Drive, Total Capacity, ZFS Pools, Warranty, Reallocated and more; tap one for details
- **Terminal console** — press `` ` `` for live log streaming with level filters and a full command interface
- **Warranty tracking** — expiry alerts and warnings configurable in advance
- **Telegram notifications** — SMART failures, overtemp, disconnect events, warranty warnings, scheduled status reports
- **CSV bulk import** — import existing drive inventories from a spreadsheet
- **REST API** — `/v1/` endpoints with API key auth for Grafana, Home Assistant, scripts, and integrations
- **Federation** — aggregate drive data from multiple remote BayWatch instances; each remote instance appears as a read-only location in the bay map, with click-to-detail
- Works on **TrueNAS Scale**, **Unraid**, or any Linux-based Docker host

![Bays page: fleet health gauge, widgets, the chassis map and the selected drive](screenshots/bays.png)

![Widgets: tap one for details; add, remove and drag to reorder](screenshots/widget-details.png)

![Chassis map coloured by ZFS pool group](screenshots/zfs-pool-groups.png)

![ZFS vdev topology panel showing pool hierarchy and drive assignments](screenshots/pool-topology.png)

![Drives: sortable, filterable inventory with bulk edit and export](screenshots/drives.png)

![Reports: health KPIs with inventory, SMART events, temperature and pool tabs, exportable as CSV, XLS or Markdown](screenshots/reports.png)

![Search with highlighted matches and a map of where they are](screenshots/search.png)

![On a phone: Bays, drive detail and the Edit bay and drive sheet](screenshots/mobile.png)

![Bays page in dark mode](screenshots/bays-dark.png)

*Screenshots use the built-in mock API with invented sample data (`npm run dev:mock`).*

---

## Installing on TrueNAS Scale

BayWatch ships as a single combined container (nginx + uvicorn under supervisord), so the entire app is one image with one exposed port.

### Option A — Custom App via iX Apps UI (recommended)

This is the preferred setup for auto-updates with Watchtower or management through the TrueNAS Apps UI.

1. In the TrueNAS web UI, go to **Apps → Discover Apps → Custom App**
2. Fill in the sections as follows:

**Image Configuration**
| Field | Value |
|---|---|
| Repository | `danielgt/baywatch` |
| Tag | `latest` |
| Pull Policy | Always pull |

**Container Configuration → Ports**

| Field | Value |
|---|---|
| Host Port | `8585` (or any port you prefer) |
| Container Port | `80` |
| Protocol | TCP |

**Container Configuration → Environment Variables**

| Name | Value |
|---|---|
| `DATABASE_URL` | `sqlite:////app/data/baywatch.db` |
| `SCAN_INTERVAL_MINUTES` | `60` |

> Temperature thresholds, log level, and Telegram credentials are configured inside the app under **Settings → Notifications**.

**Container Configuration → Storage**

Host path mounts:

| Host Path | Mount Path | Read Only |
|---|---|---|
| `/dev` | `/dev` | No |
| `/run/udev` | `/run/udev` | Yes |

Persistent volume:

| Type | Mount Path |
|---|---|
| ixVolume (or host path) | `/app/data` |

> This is where the SQLite database lives — your bay map, drive profiles, and settings are all stored here. Use an ixVolume or a bind-mount to a path on your pool (e.g. `/mnt/tank/baywatch-data`).

**Security Context**

Enable **Privileged Mode** — required for `smartctl` to access block devices.

3. Click **Install**

### Option B — docker-compose

Paste [`docker-compose.truenas.yml`](docker-compose.truenas.yml) into the **Compose File** field in Custom App, or run directly with `docker compose`:

```yaml
services:
  baywatch:
    image: danielgt/baywatch:latest
    restart: unless-stopped
    volumes:
      - /dev:/dev
      - /run/udev:/run/udev:ro
      - baywatch_data:/app/data
    privileged: true
    ports:
      - "8585:80"
    environment:
      DATABASE_URL: sqlite:////app/data/baywatch.db
      SCAN_INTERVAL_MINUTES: "60"

volumes:
  baywatch_data:
```

---

## Auto-updates with Watchtower

Watchtower will automatically update BayWatch whenever a new `latest` tag is pushed to Docker Hub.

**Watchtower iX App setup:**

| Field | Value |
|---|---|
| Repository | `containrrr/watchtower` |
| Tag | `latest` |
| Pull Policy | Always pull |

Under **Volumes**, mount the Docker socket:

| Host Path | Mount Path |
|---|---|
| `/var/run/docker.sock` | `/var/run/docker.sock` |

Watchtower polls Docker Hub every 24 hours by default and restarts containers when a new image is found.

> Your data is stored in the `/app/data` volume and is never touched during an update — only the container image is replaced.

---

## Accessing the App

Once running, open:

```
http://<host-ip>:8585
```

---

## First-time Setup

1. Go to **Settings** (top-right gear icon) and open the **Enclosures** tab
2. Add an enclosure (e.g. "TrueNAS Main", type: Server)
3. Add a bay array with the correct row × column layout for your chassis
4. Click **Scan drives** on the Bays page to detect all connected drives
5. Click **Place drives** above the chassis map. BayWatch walks through the empty bays one at a time: type part of the serial printed on the drive in that bay, press Enter, and it moves on to the next bay. You can skip a bay or undo the last placement. Single bays can also be filled by clicking them, and **Edit bay and drive → Move drive** fixes a placement later

![Place drives: walk the empty bays and match each to a drive by serial](screenshots/place-drives.png)

![Settings: Enclosures tab for managing enclosures and bay arrays](screenshots/settings/enclosures.png)

---

## Installing on Other Systems

### Docker Compose (generic Linux)

```bash
git clone https://github.com/danielgt/baywatch.git
cd baywatch
cp .env.example .env
docker compose up -d
```

Then open `http://localhost:8585`.

---

## Environment Variables

| Variable | Default | Description |
|---|---|---|
| `DATABASE_URL` | `sqlite:////app/data/baywatch.db` | SQLite path inside the container |
| `SCAN_INTERVAL_MINUTES` | `60` | Background scan frequency in minutes |

Temperature thresholds, log level, Telegram credentials, and warranty warning days are all configured inside the app under **Settings → Notifications**.

![Settings: Notifications tab with Telegram config and temperature thresholds](screenshots/settings/notifications.png)

---

## Console Commands

Press `` ` `` to open the terminal console. Type `help` for a full command list.

| Command | Description |
|---|---|
| `drives` | List all drives |
| `drive <serial>` | Full details for a drive |
| `find <query>` | Search by model, make, serial, or device path |
| `scan` | Trigger a drive scan |
| `edit <serial> <field> <value>` | Edit a drive field (`make`, `model`, `form_factor`, `rpm`) |
| `profile <serial>` | Show warranty and purchase info |
| `bays` | List all enclosures and bay assignments |
| `assign <serial> <bay-label>` | Assign a drive to a bay |
| `unassign <bay-label>` | Remove a bay assignment |
| `fed list` | List all federated instances with status |
| `fed sync <name>` | Trigger an immediate sync for a named instance |
| `fed status` | Show last sync time and error for all instances |
| `fed drives <name>` | List drives reported by a named remote instance |
| `logs [level]` | Toggle log level filter |
| `clear` | Clear console output |

![Terminal console with log level filtering and command interface](screenshots/log-console.png)

---

## CSV Import

Bulk-import drive inventory from a spreadsheet via **Settings → Import**.

Supported columns (all optional except **Serial**):

| Column | Description |
|---|---|
| `Serial` | Drive serial number — required, used as the unique key |
| `Position` | Bay label — assigns the drive to a matching bay if found |
| `Dev Name` | Device path, e.g. `/dev/sda` |
| `Make` | Manufacturer |
| `Model` | Drive model |
| `Size` | Capacity — accepts `4 TB`, `500 GB`, `4000 GB` |
| `Mfg Date` | Manufacturing date — accepts `YYYY-MM-DD`, `MM/DD/YYYY`, `DD/MM/YYYY` |
| `Source` | Vendor / purchase source |
| `Warranty` | Warranty period — accepts `24`, `24 months`, `2 years` |
| `Notes` | Free-text notes |

Download a pre-formatted template from **Settings → Import → Download Template**.

---

## Drive Health Score

Each drive displays a composite health score from 0–100, shown as a ring gauge in the drive details panel. Click the ring to open a per-factor breakdown with a recommendation and full temperature history chart.

### How it's calculated

The score starts at **100** for any drive with a `PASSED` SMART status. Drives with a `FAILED` SMART status are immediately scored **0**. Drives with an `UNKNOWN` SMART status show no score.

Deductions are applied across four factor categories:

**SMART errors**

| Factor | Condition | Deduction |
|---|---|---|
| **SMART status** | `FAILED` | Score = 0 immediately |
| **Reallocated sectors** | > 0 | −4 per sector, max −40 |
| **Pending sectors** | > 0 | −5 per sector, max −25 |
| **Uncorrectable errors** | > 0 | −10 per error, max −35 |

**Age (drive-type-aware)**

Age curves vary by drive class so that enterprise and NAS drives are not penalised as early as consumer models:

| Drive type | Warn threshold | Max threshold | Deductions |
|---|---|---|---|
| Consumer HDD / Consumer SSD / NVMe consumer | 30,000 h | 50,000 h | −5 / −10 / −20 |
| NAS HDD | 40,000 h | 60,000 h | −5 / −10 / −20 |
| Enterprise HDD / Enterprise SSD / NVMe enterprise | 55,000 h | 80,000 h | −5 / −10 / −20 |
| Intel Optane | 70,000 h | 100,000 h | −5 / −10 / −20 |

Drive type is set in Edit Drive → Drive Classification. If left on auto-detect it is inferred from RPM and model name.

**Cumulative heat exposure**

Rather than checking the current temperature at a single point in time, the heat factor analyses all available scan history to compute what percentage of readings exceeded the warn and danger thresholds:

| History depth | Condition | Deduction |
|---|---|---|
| ≥ 3 readings | > 30% of readings above danger threshold | −20 |
| ≥ 3 readings | > 15% of readings above danger threshold | −10 |
| ≥ 3 readings | > 40% of readings above warn threshold | −8 |
| ≥ 3 readings | > 20% of readings above warn threshold | −4 |
| < 3 readings (spot check) | Current temp ≥ danger | −15 |
| < 3 readings (spot check) | Current temp ≥ warn | −8 |

**TBW endurance (SSD only)**

If a rated TBW is set for the drive (in Edit Drive → Rated TBW), and cumulative write history is available:

| Condition | Deduction |
|---|---|
| > 80% of rated TBW used | −25 |
| > 60% of rated TBW used | −15 |
| > 40% of rated TBW used | −8 |

### Score labels

| Score | Label |
|---|---|
| 90–100 | Excellent |
| 75–89 | Good |
| 60–74 | Fair |
| 40–59 | Poor |
| 0–39 | Critical |

![Selected drive panel showing health score, temperature, power-on hours, 30-day I/O and temperature history](screenshots/selected-drive.png)

---

## External API

BayWatch exposes a versioned REST API at `/v1/` for external integrations — dashboards, monitoring tools, Home Assistant, scripts, and federation between instances.

### Authentication

All `/v1/` endpoints except `/v1/health` require an API key in the `Authorization` header:

```
Authorization: Bearer dm_your_key_here
```

Generate keys under **Settings → API Keys**. The full plaintext key is shown **once** at creation — copy it immediately. After leaving the tab, use the **Show** button to reveal it again within the same browser session, or **Regenerate** to issue a new key (the old key is revoked immediately).

**Rate limit:** 120 requests per minute per key prefix. Exceeding this returns `429 Too Many Requests`.

![Settings: API Keys tab for generating and managing API keys](screenshots/settings/api-keys.png)

### Error Responses

All authenticated endpoints share the same error shapes:

| Status | When | Response body |
|---|---|---|
| `401 Unauthorized` | Missing or invalid API key | `{"detail": "Invalid or missing API key"}` |
| `429 Too Many Requests` | Rate limit exceeded (120 req/min per key) | `{"detail": "Rate limit exceeded"}` |
| `404 Not Found` | Requested resource doesn't exist | `{"detail": "Drive not found"}` |
| `422 Unprocessable Entity` | Invalid query parameter type or value | `{"detail": [{"loc": ["query", "days"], "msg": "Input should be less than or equal to 90", "type": "less_than_equal"}]}` |

---

### `GET /v1/health`

Unauthenticated liveness check. Use this to verify connectivity before configuring federation.

**Request**
```http
GET /v1/health HTTP/1.1
Host: 192.168.1.50:8585
```

**Response `200 OK`**
```json
{
  "status": "ok",
  "version": "1.6.0",
  "instance_name": "truenas"
}
```

---

### `GET /v1/drives`

Returns all drives. Optionally filter to a single drive by serial.

**Request**
```http
GET /v1/drives HTTP/1.1
Host: 192.168.1.50:8585
Authorization: Bearer dm_your_key_here
```

**Query parameters**

| Parameter | Type | Description |
|---|---|---|
| `serial` | string | Return only the drive with this serial number |

**Response `200 OK`** — array of drive objects

```json
[
  {
    "serial": "WD-WX41E23T1234",
    "device_path": "/dev/sda",
    "by_id_path": "/dev/disk/by-id/ata-WDC_WD80EFBX_WD-WX41E23T1234",
    "make": "Western Digital",
    "model": "WD Red Plus 8TB",
    "capacity_bytes": 8001563222016,
    "rpm": 5400,
    "form_factor": "3.5\"",
    "firmware_version": "81.00A81",
    "smart_status": "PASSED",
    "temperature_c": 36,
    "power_on_hours": 18432,
    "reallocated_sectors": 0,
    "pending_sectors": 0,
    "uncorrectable_errors": 0,
    "last_scanned": "2024-06-01T04:00:00",
    "zfs_pool": "tank",
    "vdev_name": "mirror-0"
  }
]
```

**Field notes:**
- `smart_status`: `"PASSED"`, `"FAILED"`, or `"UNKNOWN"`
- `capacity_bytes`, `temperature_c`, `power_on_hours`, `reallocated_sectors`, `pending_sectors`, `uncorrectable_errors`: `null` if not yet scanned
- `zfs_pool` / `vdev_name`: `null` if the drive is not in a ZFS pool

**Possible errors:** `401`, `429`

---

### `GET /v1/drives/{serial}`

Returns a single drive by serial number.

**Request**
```http
GET /v1/drives/WD-WX41E23T1234 HTTP/1.1
Host: 192.168.1.50:8585
Authorization: Bearer dm_your_key_here
```

**Response `200 OK`** — single drive object (same shape as one item from `GET /v1/drives`)

**Possible errors:** `401`, `404`, `429`

---

### `GET /v1/drives/{serial}/history`

Returns time-series scan history for a drive. Each record represents one completed background scan.

**Request**
```http
GET /v1/drives/WD-WX41E23T1234/history?days=7 HTTP/1.1
Host: 192.168.1.50:8585
Authorization: Bearer dm_your_key_here
```

**Query parameters**

| Parameter | Type | Default | Max | Description |
|---|---|---|---|---|
| `days` | integer | `30` | `90` | Number of days of history to return |

**Response `200 OK`** — array of history records, ordered oldest first

```json
[
  {
    "id": 482,
    "drive_serial": "WD-WX41E23T1234",
    "recorded_at": "2024-06-01T04:00:00",
    "temperature_c": 36,
    "reallocated_sectors": 0,
    "power_on_hours": 18432,
    "read_bytes": 1234567890,
    "write_bytes": 987654321,
    "used_bytes": 6442450944
  }
]
```

**Field notes:**
- `read_bytes` / `write_bytes`: cumulative bytes read/written since the drive was powered on (sourced from `/proc/diskstats`)
- `used_bytes`: space used on the drive's filesystem at scan time; `null` if not available
- All numeric fields may be `null` if the scanner could not read them for a given scan

**Possible errors:** `401`, `404`, `422`, `429`

---

### `GET /v1/bays`

Returns all bays across all enclosures and arrays. Each bay record includes `enclosure_name` and `array_name` for context.

**Request**
```http
GET /v1/bays HTTP/1.1
Host: 192.168.1.50:8585
Authorization: Bearer dm_your_key_here
```

**Query parameters**

| Parameter | Type | Description |
|---|---|---|
| `array_id` | integer | Filter to bays belonging to a specific bay array |

**Response `200 OK`** — array of bay objects

```json
[
  {
    "id": 1,
    "array_id": 1,
    "row": 1,
    "col": 1,
    "label": "1-1",
    "status": "normal",
    "drive_serial": "WD-WX41E23T1234",
    "enclosure_name": "Main Server",
    "array_name": "Drive Bays"
  }
]
```

**Field notes:**
- `drive_serial`: `null` if the bay is empty
- `label`: the bay's display label (e.g. `"1-1"`, `"A3"`); `null` if not set
- `status`: `"normal"`, `"damaged"`, `"hot_spare"`, or `"cold_spare"`

**Possible errors:** `401`, `422`, `429`

---

### `GET /v1/enclosures`

Returns all enclosures with their bay arrays. Does not include individual bay detail.

**Request**
```http
GET /v1/enclosures HTTP/1.1
Host: 192.168.1.50:8585
Authorization: Bearer dm_your_key_here
```

**Response `200 OK`** — array of enclosure objects

```json
[
  {
    "id": 1,
    "name": "Main Server",
    "type": "server",
    "description": null,
    "display_order": 0,
    "arrays": [
      {
        "id": 1,
        "enclosure_id": 1,
        "name": "Drive Bays",
        "rows": 4,
        "cols": 6,
        "display_order": 0,
        "group_type": "drive_bays",
        "purpose": null
      }
    ]
  }
]
```

**Field notes:**
- `type`: `"server"`, `"jbod"`, or `"other"`
- `group_type`: `"drive_bays"`, `"zfs_pool"`, `"zfs_mirror"`, `"zfs_raidz1"`, `"zfs_raidz2"`, `"hardware_raid"`, `"pcie_slots"`, `"standalone"`, or `"other"`

**Possible errors:** `401`, `429`

---

### `GET /v1/pools`

Returns current ZFS pool statistics. Returns an empty array on systems without ZFS or where `zpool` is not available.

**Request**
```http
GET /v1/pools HTTP/1.1
Host: 192.168.1.50:8585
Authorization: Bearer dm_your_key_here
```

**Response `200 OK`** — array of pool objects

```json
[
  {
    "name": "tank",
    "size_bytes": 16003146711040,
    "alloc_bytes": 9663676416,
    "free_bytes": 6339470295040,
    "capacity_pct": 60
  }
]
```

**Possible errors:** `401`, `429`

---

### Example: shell

```bash
# List all drives and print serial + temp
curl -s \
  -H "Authorization: Bearer dm_your_key_here" \
  http://192.168.1.50:8585/v1/drives \
  | jq '.[] | "\(.serial)  \(.temperature_c)°C  \(.smart_status)"'

# Get 7 days of history for one drive
curl -s \
  -H "Authorization: Bearer dm_your_key_here" \
  "http://192.168.1.50:8585/v1/drives/WD-WX41E23T1234/history?days=7" \
  | jq '.[].temperature_c'
```

### Example: Python

```python
import httpx

BASE = "http://192.168.1.50:8585"
HEADERS = {"Authorization": "Bearer dm_your_key_here"}

drives = httpx.get(f"{BASE}/v1/drives", headers=HEADERS).raise_for_status().json()
for d in drives:
    print(f"{d['serial']}  {d['temperature_c']}°C  {d['smart_status']}")
```

---

## Federation

Federation lets you designate one BayWatch instance as a hub that pulls live data from one or more remote BayWatch instances ("targets") and shows each one as a read-only location on the Bays page.

### How it works

The hub polls each target's `/v1/` API at a configurable interval (5, 15, 30, or 60 minutes), caches the snapshot in memory, and renders the remote drives in a read-only panel below the local bay grid.

### Setup

**On each target instance:**
1. Go to **Settings → API Keys** and generate a key. Copy it — it's shown once (or use **Show** to reveal it again in the same browser session).

**On the hub instance:**
1. Go to **Settings → Federation** and click **Add Target**
2. Enter a name, the target's URL (e.g. `http://192.168.1.51:8585`), the API key from step 1, and a sync interval
3. Click **Add Target** — the hub will begin polling on the next scheduler tick

Once a target has synced, it appears in the Bays page's location switcher, tagged **Remote**, next to your own computers and shelves. Its bay grid matches the remote enclosure layout and supports the same Health, Temperature and Pool group colouring. Click a drive to open its full details with temperature history (fetched live from the remote instance). Remote drives are read-only and don't count toward your local widgets, health gauge or "Needs attention" list. Click **Sync Now** in Settings → Federation to trigger an immediate poll.

![Settings: Federation tab for managing remote BayWatch instances](screenshots/settings/federation.png)

### Notes

- Targets must be running BayWatch v1.0.0 or later.
- Federation target API keys are stored in plaintext in the local SQLite database — the same threat model as the Telegram bot token. This is appropriate for LAN-only deployments on a trusted host.
- If a sync fails, the last error is shown in the Federation tab. The hub continues serving the last successful snapshot until the next successful poll.
- Before exposing any BayWatch instance to the internet, restrict CORS origins and place the app behind a reverse proxy with TLS and authentication.

---

## Development

The UI can be worked on without drives, `smartctl` or Python, using a mock of the API with invented sample data:

```bash
cd frontend
npm install
npm run dev:mock             # http://localhost:5173 — a fleet with a few issues to look at
npm run dev:mock -- --clear  # the all-clear state
npm test                     # unit tests for the fleet/widget logic (Vitest)
```

Against a real backend, use `npm run dev` (proxies `/api` to `VITE_API_TARGET`, default `http://localhost:8000`) or `docker compose -f docker-compose.yml -f docker-compose.dev.yml up`.

### Releasing

Pushing a tag that starts with `v` runs the GitHub Actions workflow, which builds the combined image for amd64 and arm64 and pushes it to Docker Hub as `danielgt/baywatch:<version>`.

- A normal tag (`v3.0.0`) also moves `danielgt/baywatch:latest`, which TrueNAS ("Always pull") and Watchtower pick up.
- A pre-release tag (`v3.0.0-rc.1`) publishes only `danielgt/baywatch:3.0.0-rc.1`, so you can point one install at it and test before anyone gets it.

Checklist:

1. Set the version in `backend/main.py` (two places), `frontend/src/components/shell/AppHeader.jsx` (`APP_VERSION`) and `frontend/package.json` (run `npm version <x.y.z> --no-git-tag-version` in `frontend/` so the lockfile follows)
2. Move the `[Unreleased]` notes in `CHANGELOG.md` under the new version and date
3. Commit and merge to `main`, then `git tag vX.Y.Z && git push origin vX.Y.Z`
4. Watch the build under the repo's **Actions** tab; when it's green the image is on Docker Hub

---

## Requirements

- Docker & Docker Compose
- Linux host (bare metal or VM) — required for `/dev` access and SMART data
- Privileged container mode (required for `smartctl`)

---

## Related Projects

BayWatch is part of the **\*Watch** suite of self-hosted monitoring apps.

| App | Description |
|---|---|
| **BayWatch** *(this repo)* | Visual drive bay map for NAS/server — SMART health, ZFS integration, drive tracking |
| [**NetWatch**](https://github.com/danieltucker/NetWatch) | Network monitoring companion app |

---

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## Project Docs

- [Data model, tech stack, decisions](project/info.md)
- [File structure](project/structure.md)

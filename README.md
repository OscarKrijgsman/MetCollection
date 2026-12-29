# MetCollection

PostgreSQL database of the Metallica collection in `Metallica_disc.xls`. The Excel file is the master; the database is refreshed from it. The file lives in `~/Dropbox/MetCollection/`; `Metallica_disc.xls` in the repo is a symlink to it, like `media/`. See `PLAN.md` for the design.

Requires Docker Desktop.

## How it fits together

![Components and data flow](docs/architecture.svg)

The import runs as a one-off container: it reads the Excel file, validates it and refreshes PostgreSQL in one transaction. Nothing is written back to Excel except the IDs that `assign_ids.py` adds on the Mac. The web container reads the database and writes only photos: the files go to `media/`, their paths to `item_image`.

![Database schema](docs/schema.svg)

`item.id` is the ID from the Excel sheet, so photos stay attached when rows are edited, moved or sorted.

## First run

```bash
docker compose build
docker compose run --rm app import Metallica_disc.xls
```

This starts PostgreSQL, creates the schema and imports everything.

## Browsing

```bash
docker compose up -d
```

Open http://localhost:8000. Stop with `docker compose down` (the data stays).

The site has no login, so port 8000 only accepts connections from this Mac. Phones, tablets and other computers go through Tailscale, also at home.

### From other devices (Tailscale)

The Mac is on a private Tailscale network under the name `metcollection`. Only devices logged in to the same Tailscale account can reach it; nothing is open to the internet.

1. Install Tailscale on the phone or laptop (App Store, Play Store or tailscale.com) and log in with the same account as the Mac.
2. Turn Tailscale on and open http://metcollection:8000. If a browser doesn't resolve the short name, use the full name shown in the Tailscale admin console (`metcollection.<tailnet>.ts.net`).

The Mac has to be awake with Docker running. To keep it awake while plugged in: System Settings, Battery, Options.

Setup on the Mac, once, with Tailscale on. The first command sets the name, the second passes Tailscale traffic on port 8000 to the site:

```bash
/Applications/Tailscale.app/Contents/MacOS/Tailscale set --hostname=metcollection
/Applications/Tailscale.app/Contents/MacOS/Tailscale serve --bg --http=8000 http://127.0.0.1:8000
```

`serve status` shows the forwarding and `serve reset` removes it.

## Images

Open an item (click its ID or title) and use **Upload** at the bottom. Select several files at once; JPEG, PNG, WebP and HEIC (iPhone photos, converted to JPEG) up to 20 MB each. Add a caption, reorder with the arrows, or delete.

Files are stored in `media/items/<ID>/`, with a thumbnail next to each. `media` is a symlink to `~/Dropbox/MetCollection`, so the photos are synced by Dropbox; `docker-compose.yml` mounts that folder at the same path so the link also works inside the container. On a new Mac, recreate the link with `ln -s ~/Dropbox/MetCollection media` (after Dropbox has synced the folder). They are linked to the Excel ID, so editing, moving or sorting rows in Excel never detaches them.

After a fresh database (new Mac, Docker reinstalled, volume removed), the photos are still in `media/` but the database doesn't know them. Import the Excel file first, then link them again:

```bash
docker compose run --rm app relink-images --dry-run
docker compose run --rm app relink-images
```

Photos that are already linked are left alone, so it is safe to run again. Missing thumbnails are recreated. Captions and the custom order are not stored in the files, so they have to be set again; photos come back in the order they were uploaded.

## Updating the collection

1. Edit `Metallica_disc.xls` in Excel. New rows go in without an ID.
2. Give new rows an ID (runs on the Mac and uses Excel, so formatting is kept):
   ```bash
   .venv/bin/python scripts/assign_ids.py --dry-run
   .venv/bin/python scripts/assign_ids.py
   ```
3. Preview, then import:
   ```bash
   docker compose run --rm app import Metallica_disc.xls --dry-run
   docker compose run --rm app import Metallica_disc.xls
   ```

The import stops without changing anything when a row has no ID, an ID is duplicated, an era is unknown, or a column header moved. The message says what to fix.

- **Unknown era:** add the spelling as an alias (or a new era) in `config/eras.yaml`.
- **New or moved column:** update `config/sheets.yaml`. Extra columns at the end of a sheet are picked up automatically (blank header: appended to the description, named header: extra field). To also append an existing column to the description, list it under `append_to_description` for that sheet (CDs do this for Made and Matrix).
- **Row removed from Excel:** the item stays in the database, marked `missing_from_excel`. It comes back if the ID returns.

## IDs

| Sheet | Prefix |
|---|---|
| CDs | `CD-` |
| Vinyl | `LP-` |
| 7Inch | `7IN-` |
| DVD and boxsets | `DVD-` |
| Cassettes | `CAS-` |

IDs never change and are never reused. Sorting or moving rows is safe.

## Tests

```bash
docker compose run --rm --entrypoint pytest app
```

## Database access

PostgreSQL listens on `localhost:5433` (database, user and password: `metcollection`), for tools like TablePlus or DBeaver.

## Backup

```bash
docker compose exec -T db pg_dump -U metcollection metcollection > backup-$(date +%F).sql
```

The photos don't need copying: they live in `~/Dropbox/MetCollection` (linked as `media`). The database stores only their paths.

## Mac-side Python environment

`scripts/assign_ids.py` runs on the Mac (not in Docker) because it drives Excel. Its one dependency, `xlrd`, lives in `.venv` in this folder. To recreate it:

```bash
python3 -m venv .venv && .venv/bin/pip install xlrd==2.0.2
```

## Setlists

Each date on the Concerts page links to its setlist. The setlists are transcribed from setlist.fm in `scripts/make_setlists.py`, which writes `config/setlists.json` (read by the app) and one Markdown file per concert in `setlists/`. To add a concert, append it to the list in the script, using the same date as the Concerts tab, and run:

```bash
.venv/bin/python scripts/make_setlists.py
```

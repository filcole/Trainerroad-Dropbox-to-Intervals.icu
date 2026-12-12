# TrainerRoad → Dropbox → intervals.icu

A Home Assistant add-on (and plain Python script) that uploads TrainerRoad
`.fit` files from Dropbox to intervals.icu.

TrainerRoad saves each completed ride as a `.fit` file in Dropbox. This service
polls that folder, downloads every new `.fit` and uploads it to intervals.icu
with the activity upload API. If Strava has already pushed the same ride,
intervals.icu's own duplicate handling decides which copy stays; the upload
response is logged so you can see what happened.

## How it works

- Lists the Dropbox folder (recursively) every `poll_interval_hours`.
- Keeps state in `/data/state.json` keyed by Dropbox file id and content hash,
  so a ride is never uploaded twice, even across restarts.
- On the first run it uploads only files from the last `backfill_days` (7) and
  marks older ones as skipped.
- A failed upload is retried on later passes, up to 5 attempts.
- `sync_once()` does one pass, so a Dropbox webhook can call it later instead
  of polling.

## Dropbox app setup

1. In the [Dropbox App Console](https://www.dropbox.com/developers/apps),
   create an app: **Scoped access**, **Full Dropbox**.
2. On **Permissions**, tick `files.metadata.read` and `files.content.read`, then **Submit**.
3. Copy the **App key** and **App secret** from **Settings**.
4. Open
   `https://www.dropbox.com/oauth2/authorize?client_id=APP_KEY&response_type=code&token_access_type=offline`,
   approve, and copy the code.
5. Exchange it for a refresh token:
   ```
   curl https://api.dropboxapi.com/oauth2/token -d code=THE_CODE \
     -d grant_type=authorization_code -u APP_KEY:APP_SECRET
   ```
   Keep `refresh_token` from the reply.

## Install in Home Assistant

1. **Settings → Add-ons → Add-on store → ⋮ → Repositories**, add
   `https://github.com/filcole/Trainerroad-Dropbox-to-Intervals.icu`.
   (While the repo is private, HA can't read it; see below.)
2. Install **TrainerRoad Dropbox to intervals.icu**.
3. On the **Configuration** tab fill in the options, then **Start**.
4. Watch the **Log** tab for the first sync.

### Options

| Option | Default | Notes |
|---|---|---|
| `intervals_athlete_id` | | e.g. `i123456` |
| `intervals_api_key` | | intervals.icu → Settings → Developer |
| `dropbox_app_key` / `dropbox_app_secret` / `dropbox_refresh_token` | | from the setup above |
| `dropbox_folder` | `/Apps/TrainerRoad` | folder TrainerRoad writes to |
| `poll_interval_hours` | `6` | |
| `backfill_days` | `7` | first run only |
| `log_level` | `INFO` | |

### Private repository

The HA add-on store can only read public Git repositories. To keep the repo
private, install it as a local add-on: with the **Samba share** add-on running,
open the `addons` share (e.g. `\\homeassistant.local\addons`) and copy the
`trainerroad_dropbox_intervals` folder into it. (The Terminal & SSH add-on does
not map `/addons`, so use Samba.) Then in the add-on store use
**⋮ → Check for updates**; it appears under **Local add-ons**.

## Running outside Home Assistant

```
pip install -r trainerroad_dropbox_intervals/app/requirements.txt
export INTERVALS_ATHLETE_ID=i123456 INTERVALS_API_KEY=... \
       DROPBOX_APP_KEY=... DROPBOX_APP_SECRET=... DROPBOX_REFRESH_TOKEN=... \
       STATE_FILE=./state.json
python trainerroad_dropbox_intervals/app/sync.py --dry-run   # show what would upload
python trainerroad_dropbox_intervals/app/sync.py --once      # one sync
```

## Tests

```
pip install pytest requests
pytest
```

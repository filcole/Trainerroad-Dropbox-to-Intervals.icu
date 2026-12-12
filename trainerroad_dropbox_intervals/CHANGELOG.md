# Changelog

## 0.2.0
- Near-real-time sync: watches Dropbox with long-polling and syncs within seconds of a new file (no public URL needed). The full sync every `poll_interval_hours` stays as a safety net. Turn off with `realtime: false`.

## 0.1.0
- First version: polls Dropbox, uploads new .fit files to intervals.icu, backfills 7 days on first run.

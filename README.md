# IPTV Player Free

Player only. Bring your own playlist. No channels included.

**Live (Web):** https://faizan.is-a.dev/iptv-player-free/

## Screenshots

| Home (Dark) | Home (Light) |
|---|---|
| ![Home dark](docs/screenshots/home-dark.png) | ![Home light](docs/screenshots/home-light.png) |

| Player | Mobile |
|---|---|
| ![Player](docs/screenshots/player.png) | <img src="docs/screenshots/home-mobile.png" alt="Mobile home" width="260" /> |

## Features

- **Free Channels tab** — 11,000+ public channels (from iptv-org) with country and category filters
- **My Playlist tab** — paste your own M3U link and play it instantly
- **Search + favourites** — filter by name, heart channels to keep them handy (localStorage)
- **HLS player** — hls.js on web, quality levels, speed control, volume, PiP, fullscreen
- **Resume playback** — remembers where you left off per stream
- **Dark / light theme** — toggle from the header
- **Local-first** — no account needed; Supabase is optional

## Apps

- Android: Flutter in `lib`, package `com.iptvplayer.app`
- Web: Next.js in `web`, hls.js player

## Run Android

```
flutter pub get
flutter run
```

## Run Web

```
cd web
npm install
npm run dev
```

## Backend

Local-first v1. Supabase optional via `SUPABASE_URL` and `SUPABASE_ANON_KEY`. Schema in `supabase/schema.sql`.

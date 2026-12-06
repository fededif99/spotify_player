# Dock

A minimal, zero-dependency, low-power StandBy-style landscape Spotify controller, clock, and weather display designed for phones, tablets, and desk/monitor docks.

## Features

- **Zero-backend Spotify auth**: Uses OAuth 2.0 PKCE with CSRF `state` verification—only your Spotify App **Client ID** is needed (no Client Secret, no server).
- **StandBy-style landscape UI**: Colored glow behind the artwork, glass widget card, cross-fade on track change, auto-scrolling for long titles, touch-grow seek/volume bars, arm's-length controls, shuffle/repeat toggles, library heart/save, and device volume/mute when supported.
- **Clock, Calendar & Weather mode**:
  - Automatically shown when nothing is playing, or toggled anytime via the top-right button, `C` key, or a vertical swipe.
  - Displays a large clock on the left and a StandBy-style **Calendar / Weather carousel** on the right (swipe left or right on the card to cycle between the month calendar and local suburb weather).
- **Smart pause & session recovery**: Remembers your paused state and last track/context in `localStorage` to resume playback even after Spotify's Connect session times out, with a one-tap **Open Spotify** button if no device is active.
- **Gestures & shortcuts**:
  - **Tap artwork** to play/pause; **swipe left/right** on artwork to skip tracks.
  - **Swipe up/down** anywhere on the player/clock to switch between Player and Clock modes.
  - **Swipe left/right** on the calendar card to switch between Calendar and Weather.
  - **Keyboard**: `Space` (play/pause), `←`/`→` (seek ±10s), `Shift+←`/`→` (previous/next), `M` (mute), `A` (Ambient night mode), `C` (Clock/Player view), `Esc` (close panel).
- **Podcast support**: Reveals `-15s` / `+15s` seek buttons when playing episodes.
- **Playlists, Liked Songs & Spotify DJ**:
  - Browse playlists and drill into their tracks.
  - Lazy-load Liked Songs (50 at a time) or shuffle & play loaded tracks.
  - Detect active **Spotify AI DJ** playback and open/attempt launch. *(Note: Spotify's public Web API does not expose AI DJ's generated tracklist or voice commentary, and may block remote launch outside official Spotify apps.)*
- **Power & OLED efficiency**:
  - Adaptive polling (`3s` while playing, `10s–30s` when paused/idle, `0` timers when the tab is hidden).
  - Battery-aware Wake Lock (acquired only while visible and playing; released after 45s of pause/idle).
  - **Ambient OLED night mode** (`A` or moon icon): Red-on-black StandBy night filter with subtle burn-in protection drift and minimal controls. Automatically activates after 2 minutes of inactivity while playing.
- **PWA ready**: Includes [manifest.json](manifest.json) and [apple-touch-icon.png](apple-touch-icon.png) for full-screen Home Screen installation on iOS and Android.

## Setup

1. Open the [Spotify Developer Dashboard](https://developer.spotify.com/dashboard), create an app, and enable **Web API**.
2. Host this repository on **GitHub Pages** (under **Settings → Pages**, deploy from your main branch).
   > **Note:** Opening `index.html` directly via `file://` will not work because Spotify OAuth requires `https://` (or `http://127.0.0.1`).
3. Open your GitHub Pages URL, copy the **Redirect URI** shown on the setup screen, and add it to your Spotify app's Redirect URIs.
4. Paste your app's **Client ID** and click **Connect Spotify** (Spotify Premium is required to control playback).

## Add to iPhone Home Screen

1. Open the hosted player URL in Safari on your iPhone.
2. Tap **Share → Add to Home Screen**.
3. Launch from the Home Screen icon and rotate your phone to landscape.

## Security & Privacy

- Protected by a strict `Content-Security-Policy` meta tag restricting network connections to `accounts.spotify.com`, `api.spotify.com`, `api.open-meteo.com`, and `api.bigdatacloud.net`.
- Access/refresh tokens, Client ID, and cached playback/weather state are stored only in your browser's `localStorage` and never sent to any third-party backend.

## Credits

- Weather data by [Open-Meteo](https://open-meteo.com/) ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)).
- Suburb reverse-geocoding by [BigDataCloud](https://www.bigdatacloud.com/).

## Files

- `index.html` — Single-file app (HTML, CSS, and JS)
- `manifest.json` — Web app manifest for standalone landscape mode
- `apple-touch-icon.png` — `180×180` iOS Home Screen icon

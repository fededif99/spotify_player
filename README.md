# Landscape Player

A minimal, zero-dependency, low-power landscape Spotify controller and now-playing display designed for phones, tablets, and desk/car docks.

## Features

- **Zero-backend Spotify auth**: Uses OAuth 2.0 PKCE with CSRF `state` verification—only your Spotify App **Client ID** is needed (no Client Secret, no server).
- **Glanceable landscape UI**: Dynamic radial background tinted from album art, progress scrubbing, shuffle/repeat toggles, library heart/save, and device volume/mute when supported.
- **Gestures & shortcuts**:
  - **Tap artwork** to play/pause; **swipe left/right** on artwork to skip tracks.
  - **Keyboard**: `Space` (play/pause), `←`/`→` (seek ±10s), `Shift+←`/`→` (previous/next), `M` (mute), `A` (Ambient OLED mode), `Esc` (close panel).
- **Podcast support**: Reveals `-15s` / `+15s` seek buttons when playing episodes.
- **Playlists, Liked Songs & Spotify DJ**:
  - Browse playlists and drill into their tracks.
  - Lazy-load Liked Songs (50 at a time) or shuffle & play loaded tracks.
  - Detect active **Spotify AI DJ** playback and open/attempt launch. *(Note: Spotify's public Web API does not expose AI DJ's generated tracklist or voice commentary, and may block remote launch outside official Spotify apps.)*
- **Power & OLED efficiency**:
  - Adaptive polling (`3s` while playing, `10s–30s` when paused/idle, `0` timers when the tab is hidden).
  - Battery-aware Wake Lock (acquired only while visible and playing; released after 45s of pause/idle).
  - **Ambient OLED mode** (`A` or moon icon): Pure `#000` background, dimmed artwork, and minimal controls (`Prev` / `Play` / `Next` + clock). Automatically activates after 2 minutes of inactivity.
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

- Protected by a strict `Content-Security-Policy` meta tag restricting network connections to `accounts.spotify.com` and `api.spotify.com`.
- Access/refresh tokens and your Client ID are stored only in your browser's `localStorage` and never sent anywhere else.

## Files

- `index.html` — Single-file app (HTML, CSS, and JS)
- `manifest.json` — Web app manifest for standalone landscape mode
- `apple-touch-icon.png` — `180×180` iOS Home Screen icon

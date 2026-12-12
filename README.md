# Rustify
A minimal-dependency, low-disk-footprint Spotify controller desktop app built with Rust, `eframe` (`egui`), and `rspotify`.
A lightweight, low-RAM, minimal-dependency Spotify desktop client and controller written in Rust with `eframe` (`egui`), `rspotify`, `rodio`, and Discord Rich Presence.
## Features
- **Spotify OAuth 2.0 PKCE Login** — Authenticates via `http://127.0.0.1:8888/callback` using your `SPOTIFY_CLIENT_ID` (from `.env` or UI input) with automatic token persistence and refresh in your OS app data directory.
- **Dark `egui` Interface** — Minimalist dark theme (`#0D0F14` background, `#161A23` cards, `#1DB954` accent) with Playlists, Liked Songs, Search, and a live bottom player bar.
- **Low-RAM Direct PC Playback (`rodio` + `yt-dlp`)** — Plays tracks directly on your PC via `rodio` without requiring Spotify Desktop or a Chromium/WebView process, with queue navigation (Next / Prev / Auto-advance), seek, and volume control.
- **Spotify Connect Support** — Switch between `Rustify (Local Audio)` and any active Spotify Connect device from the sidebar dropdown.
- **Discord Rich Presence** — Displays *"Listening to Rustify"* with track title, artist, album cover art, and live progress bar.
## Tech Stack
- **GUI:** `eframe` (`glow`, `default_fonts`)
- **Spotify API & Auth:** `rspotify` (`client-reqwest`, `reqwest-native-tls`)
- **Local Audio:** `rodio` (`playback`, `mp4`, `mp3`, `vorbis`) + `yt-dlp`
- **Discord RPC:** `discord-rich-presence`
- **Async Runtime:** `tokio`
## Setup
1. Create an app in the [Spotify Developer Dashboard](https://developer.spotify.com/dashboard).
2. Add the exact Redirect URI:
   ```
2. Add the exact Redirect URI in your app settings:
   ```text
   http://127.0.0.1:8888/callback
   ```
3. Copy `.env.example` to `.env` and set your `SPOTIFY_CLIENT_ID` (or enter your Client ID directly in the app's login screen).
3. Copy `.env.example` to `.env` and set your `SPOTIFY_CLIENT_ID` (or paste it directly in the app's login screen):
   ```env
   SPOTIFY_CLIENT_ID=your_spotify_client_id_here
   ```
4. For direct PC audio playback, have `yt-dlp` in your `PATH` (or click **Download yt-dlp** in the app banner on first launch).
## Run
## Build & Run
```bash
cargo run --release
```
> **Note:** Playback control requires an active Spotify Connect device (e.g. Spotify Desktop, Mobile, or Web Player) and a Spotify Premium account.
Release builds use `strip = true`, `lto = "thin"`, and `codegen-units = 1` for a compact binary footprint (~10 MB on Windows)

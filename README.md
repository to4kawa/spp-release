# SPP — Suno Playlist Player (Windows)

**Native Rust + GPUI desktop app — smooth scrolling and instant search (including `/` meta filters) even on huge 800–1,000+ track playlists.**

SPP is a Windows desktop player for Suno playlists. This repository publishes binaries only — the source code is not published here.

![SPP screenshot](docs/screenshot.png)

[日本語版 README](README.ja.md)

## Getting started

1. Download `suno-player.exe` from [Releases](https://github.com/to4kawa/spp-release/releases).
2. Put it in any folder and double-click to launch.
3. On first launch Windows may show a warning. Choose **More info → Run anyway** (the executable is unsigned).

## Requirements

- Windows 10 / 11
- Nothing else is needed for the basics: importing public playlist URLs, playback and plain lyrics work with `suno-player.exe` alone.
- Optional: Node.js plus `scripts/suno-mcp.mjs` from the source repository enables timed lyrics for your own Suno songs. Without it, SPP falls back to plain lyrics.
- `ffmpeg` is only a fallback, used when the built-in decoders (Opus / AAC) cannot open a file.

## Features

- Paste a playlist URL to import it (public playlists)
- Search, reorder, right-click menu, JA / EN switching
- Accent colors sampled from cover art for the spectrum, lyrics and the playing row
- Decode and play Suno tracks without spending download credits

## Data and limitations

Settings and playlists are stored in `%APPDATA%\suno-player\player.db`. Keep that file when updating if you want to preserve your playlists.

SPP is an unofficial tool for Suno. Suno may change its service and break SPP without notice.

## Files

| File | Contents |
|---|---|
| `suno-player.exe` | Release build of the app |
| `SHA256SUMS.txt` | SHA-256 of the executable |
| `THIRD_PARTY_NOTICES.md` | License list of bundled dependencies |

## License

See `THIRD_PARTY_NOTICES.md`. MPL-2.0 crates (symphonia and friends) are used unmodified; their source is available from the original distributors.

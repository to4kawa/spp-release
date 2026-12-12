# SPP — Suno Playlist Player (Windows)

SPP is a Windows desktop player for Suno playlists. This repository publishes binaries only — the source code is not published here.

[日本語版 README](README.ja.md)

## Getting started

1. Download `suno-player.exe` from [Releases](../../releases).
2. Put it in any folder and double-click to launch.
3. On first launch Windows may show a warning. Choose **More info → Run anyway** (the executable is unsigned).

## Requirements

- Windows 10 / 11
- **Node.js** — used as a child process for lyrics sync. Playback works without it.
- `ffmpeg` is only a fallback, used when the built-in decoders (Opus / AAC) cannot open a file.

## Features

- Paste a playlist URL to import it (public playlists by URL; private ones via MCP JSON)
- Search, reorder, right-click menu, JA / EN switching
- Accent colors sampled from cover art for the spectrum, lyrics and the playing row
- Decode and play Suno tracks without spending download credits

## Files

| File | Contents |
|---|---|
| `suno-player.exe` | Release build of the app |
| `SHA256SUMS.txt` | SHA-256 of the executable |
| `THIRD_PARTY_NOTICES.md` | License list of bundled dependencies |

## License

See `THIRD_PARTY_NOTICES.md`. MPL-2.0 crates (symphonia and friends) are used unmodified; their source is available from the original distributors.

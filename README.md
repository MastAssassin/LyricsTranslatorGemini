# LyricsTranslatorGemini

A C++20 command-line tool that detects the song currently playing on **Spotify**, fetches its time-synced lyrics from [lrclib.net](https://lrclib.net), translates them with **Google Gemini**, and prints original and translation side by side in the terminal, in sync with playback. Lyrics and translations are cached locally, so each song is translated only once per language.

## Platform support

| OS | Status |
|---|---|
| **Linux** | ✅ supported and tested |
| **Windows** | ❌ not supported |
| **macOS** | ⚠️ untested |

The app only runs on Linux. It uses POSIX system and network headers directly (`<sys/socket.h>`, `<netinet/in.h>`, `<arpa/inet.h>`, `<poll.h>`, `<unistd.h>`, `wcwidth()`, `xdg-open`). Windows needs different headers and APIs for this (Winsock with `<winsock2.h>`/`<ws2tcpip.h>`, `closesocket()`, console-input APIs instead of `poll()` on stdin), so the code doesn't build there. macOS has the POSIX headers but has not been tested.

## Requirements

- Spotify account (Premium only needed to *start* playback from the app)
- A Spotify app from the [Developer Dashboard](https://developer.spotify.com/dashboard) with redirect URI **exactly** `http://127.0.0.1:8888/callback` and the Web API enabled. While the app is in development mode, every user must be added under *User Management*.
- A Gemini API key (e.g. from [Google AI Studio](https://aistudio.google.com))
- C++20 compiler, CMake ≥ 3.20, Git, OpenSSL and libsecret dev packages, pkg-config

```bash
# CachyOS / Arch
sudo pacman -S --needed base-devel cmake git openssl libsecret pkgconf xdg-utils
# Fedora
sudo dnf install gcc-c++ make cmake git openssl-devel libsecret-devel pkgconf-pkg-config xdg-utils
# Ubuntu / Debian
sudo apt install build-essential cmake git libssl-dev libsecret-1-dev pkg-config xdg-utils
```

CMake downloads cpr 1.11.0 (with its own libcurl), nlohmann/json 3.11.3 and keychain automatically.

## Build

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j"$(nproc)"
```

> **GCC 13 (e.g. Ubuntu 24.04):** `Secrets/secrets.cpp` uses `std::numeric_limits` without including `<limits>`, so the build fails there with `incomplete type 'std::numeric_limits<long int>'`. Workaround without touching the code: add `-DCMAKE_CXX_FLAGS="-include limits"` to the first command.

Keep the `build/` folder, because `build/app` links against the libcurl built inside it.

## Setup

The app needs `GEMINI_API_KEY` and `SPOTIFY_CLIENT_ID`. It looks for them in environment variables first, then in the system keyring (libsecret). If neither has them, it asks for them and saves them to the keyring.

On the first Spotify request, the app opens the Spotify login in your browser (or prints the URL) and waits for the callback on `127.0.0.1:8888`. The refresh token is then stored in the keyring as `SPOTIFY_REFRESH_TOKEN`.

To inspect or remove a stored value:

```bash
secret-tool lookup service lyrics-translator username GEMINI_API_KEY
secret-tool clear  service lyrics-translator username GEMINI_API_KEY
```

**Headless (e.g. a server):** without a Secret Service (GNOME Keyring, KWallet) nothing can be stored. Set both values as environment variables, and expect to log in to Spotify on every start. From another machine, forward the callback port with `ssh -L 8888:127.0.0.1:8888 user@server`.

## Usage

Run the app from the project folder, because the cache is created in `./.cache` relative to the working directory:

```bash
./build/app
```

On start, the app asks whether to run a cache integrity check (`y/N`), then for the target language. The language is free text passed to Gemini (e.g. `german`, `japanese`). It must not contain spaces.

| Input during playback | Action |
|---|---|
| `Enter` | open menu: `0` continue / `1` change language / `2` pause display / `3` exit |
| `p` + `Enter` | resume Spotify playback (Premium) |

If nothing is playing, `Enter` tries to start playback and `q` quits.

## Cache

```
.cache/
├── index.json                              # artist, title, duration, language, file
├── <artist>_<title>_<duration>_original.txt   # LRC lyrics from lrclib
└── <artist>_<title>_<duration>_<language>.txt # one translated line per original line
```

A cache hit requires an exact match of title, artist, duration and language. The language match is case-sensitive. If `index.json` is missing, it is rebuilt from the file names. The integrity check adds unindexed files, re-downloads missing ones, and refills empty ones. This may call Gemini.

## Project structure

| File | Purpose |
|---|---|
| `main.cpp` | main loop, menu, synced two-column output (`SongClock`, `poll()`-based input) |
| `Songinfo.*` | `Songinfo` (lyrics from lrclib), `Translation` (Gemini, JSON-array response), Spotify playback calls |
| `caching.*` | cache index, lookup, writing, integrity check |
| `Secrets/secrets.*` | secrets from env vars or the keyring |
| `Secrets/SpotifyToken.*` | Spotify OAuth with PKCE, local callback server on port 8888 |
| `utfcheck.h` | warns if the terminal isn't UTF-8 |

The Gemini model is hard-coded in `Songinfo.cpp` (constant `gemini`).

## Known limitations

- Linux only (see above).
- Seeking, skipping or pausing in Spotify isn't noticed until the next resync. Press `Enter`, then `Enter` again to resync.
- Only the first artist is used. An `_` in the artist name breaks parsing of cache file names.
- Songs without synced lyrics on lrclib.net aren't translated.
- If Gemini returns a different number of lines than the original, missing lines stay empty.
- Port 8888 must be free for the Spotify login.

## Troubleshooting

| Message | Fix |
|---|---|
| `Terminal doesn't use UTF-8` | `export LANG=en_US.UTF-8` (or another UTF-8 locale) |
| `keychain: Cannot autolaunch D-Bus…` | no Secret Service running; use env vars (see *Headless*) |
| `INVALID_CLIENT: Invalid redirect URI` | the redirect URI in the dashboard must be exactly `http://127.0.0.1:8888/callback` |
| `Spotify Error 403` | most likely your account isn't listed under *User Management* |
| `Spotify Premium required` | start playback in Spotify itself |
| `Gemini Error: 400/403` | invalid key; clear it with `secret-tool` (see Setup) and re-enter it |
| `Gemini Error: 404` | the model name in `Songinfo.cpp` no longer exists |

## Repository note

Add `build/` and `.cache/` to `.gitignore`. The cache contains downloaded song lyrics, which are usually copyrighted and shouldn't be published.

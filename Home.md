# aniar Wiki

> **Arabic Anime Streaming Tool** — A bash script that searches, scrapes, streams, and downloads Arabic-subbed anime directly from the terminal.

---

## Table of Contents

- [Overview](#overview)
- [Installation](#installation)
- [Dependencies](#dependencies)
- [Usage](#usage)
- [Commands](#commands)
- [Configuration](#configuration)
- [How It Works](#how-it-works)
- [File Structure](#file-structure)
- [Troubleshooting](#troubleshooting)
- [Maintenance & Site Changes](#maintenance--site-changes)
- [FAQ](#faq)

---

## Overview

`aniar` is a lightweight terminal tool for streaming Arabic anime. It scrapes [Anime4Up](https://w1.anime4up.rest), extracts video embed sources, and pipes them directly into `mpv` — no browser, no GUI, no 500MB Electron app needed.

**Features:**
- Search anime by English name
- Full episode list with multi-page support (1000+ episodes)
- Arrow key navigation between episode pages in fzf
- Auto-play next episode after current one ends
- Download single episodes or full series
- OVA , movies and special episode detection
- Smart caching — pages load once, then instantly
- Watch history tracking
- Prioritizes fast sources (upload.is first)
- Debug mode for troubleshooting

---

## Installation

```bash
# Clone the repo
git clone https://github.com/MickaelDLeonhart/aniar.git
cd aniar
chmod +x aniar
sudo cp aniar /usr/local/bin/aniar
```

Or via the install script:

```bash
curl -sL https://github.com/MickaelDLeonhart/aniar/raw/main/install.sh | bash
```

---

## Dependencies

| Tool | Purpose | Install |
|------|---------|---------|
| `curl` | HTTP requests / scraping | `pacman -S curl` / `apt install curl` |
| `yt-dlp` | Video URL extraction and downloading | `pip install yt-dlp` |
| `mpv` | Video playback | `pacman -S mpv` / `apt install mpv` |
| `fzf` | Interactive fuzzy selection UI | `pacman -S fzf` / `apt install fzf` |

> `fzf` is optional but **strongly recommended** — without it the UI falls back to numbered lists.

---

## Usage

```bash
# Interactive mode — prompts for anime name
aniar

# Search directly
aniar "detective conan"
aniar "high school dxd"
```

> **Note:** Search only works with English names. Arabic search is not currently supported.

### Episode Navigation

Once episodes load in fzf:
- **Type** to search/filter episodes by number
- **→ Right arrow** — go to next page of episodes
- **← Left arrow** — go to previous page of episodes
- **Enter** — play selected episode
- **Esc** — cancel

---

## Commands

```bash
aniar [QUERY]               # Search and play
aniar search QUERY          # Search only, no playback
aniar direct URL [TITLE]    # Play a direct episode URL
aniar continue "SERIES"     # Continue from last watched episode
aniar download QUERY        # Download full series
aniar download URL          # Download single episode
aniar history               # Show watch history
aniar config                # Open config file in $EDITOR
aniar update                # Check for updates
aniar clean                 # Clear cache
aniar debug QUERY           # Run with debug output
aniar help                  # Show help
aniar version               # Show version
```

### Examples

```bash
aniar "detective conan"         # Search and play
aniar continue "bleach"         # Continue from last watched episode
aniar download "bleach"         # Download full series
aniar download "URL" "Title" 5  # Download single episode
aniar direct "https://..."      # Play direct link
aniar history                   # See what you watched
aniar clean                     # Clear all cached pages
```

---

## Configuration

The config file is created automatically at `~/.config/aniar/config`.

Edit it with:
```bash
aniar config
```

### Available Options

```bash
# Preferred video sources (tried in order)
PREFERRED_SOURCES=("videa.hu" "drive.google.com" "ok.ru" "solidfiles.com" "mp4upload.com" "4shared.com")

# Video player
DEFAULT_PLAYER="mpv"

# Extra mpv options
MPV_OPTIONS="--force-window=yes --keep-open=yes"

# Automatically play next episode after current one ends
AUTO_NEXT=false

# Download directory
DOWNLOAD_DIR="$HOME/Anime"

# Enable watch history
TRACK_HISTORY=true
```

---

## How It Works

### 1. Search
`aniar` sends a GET request to Anime4Up's search endpoint and parses `<h3><a href=...>` tags to extract anime titles and URLs.

### 2. Episode Loading
Episodes are loaded page by page from URLs like:
```
https://w1.anime4up.rest/anime/SLUG/
https://w1.anime4up.rest/anime/SLUG/page/2/
https://w1.anime4up.rest/anime/SLUG/page/3/
...
```

Each page contains up to 48 episodes inside `#episodesList`. The script collapses multiline HTML, extracts `href` and episode numbers from `title` attributes, detects OVAs from URL slugs, and continues until a page returns empty.

### 3. Source Extraction
Episode pages contain embed sources in `data-watch="URL"` attributes. The script:
1. Tries **upload.is** first (fastest and most reliable)
2. Falls back through other sources
3. Skips broken ones: `mega.nz`, `ok.ru`, `solidfiles`, `dood`, etc.
4. Uses `yt-dlp` to resolve final video URLs

### 4. Playback
The resolved video URL is passed to `mpv` with proper `--referrer` and `--user-agent` headers so the CDN accepts the request. After the episode ends, aniar asks whether to play the next one.

### 5. Download
For downloads, the same source extraction is used but the URL is passed to `yt-dlp` or `curl` instead of `mpv`. Files are saved to `~/Anime/SERIES_NAME/`.

### 6. Caching
Every search result and episode page is cached in `~/.cache/aniar/` using MD5-hashed keys. Cached data is used on repeat visits, making subsequent loads instant.

---

## File Structure

```
~/.config/aniar/
├── config          # User configuration
└── history         # Watch history (last 50 entries)

~/.cache/aniar/
└── [md5hash]       # Cached search results and episode pages

~/Anime/
└── SERIES_NAME/    # Downloaded episodes
```

---

## Troubleshooting

### No episodes found
The site may have updated its HTML structure. Run:
```bash
curl -s -L -A "Mozilla/5.0" "https://w1.anime4up.rest/anime/SLUG/" | grep -A 5 'episodesList'
```
Check if `col-6 image` and `title="... الحلقة NUMBER"` still exist in the output.

### Episodes stop loading mid-way
Usually a rate limit. The script uses `sleep 3` between page fetches. Clear the cache and try again:
```bash
aniar clean
```

### Video won't play
Try debug mode to see which sources are being tried:
```bash
aniar debug "anime name"
```

### Stream rejected by CDN
The script passes `--referrer` to mpv automatically. If it still fails, update `USER_AGENT` in the script to a more recent browser string.

### fzf not found
```bash
# Arch
pacman -S fzf

# Debian/Ubuntu
apt install fzf

# Manual
git clone --depth 1 https://github.com/junegunn/fzf.git ~/.fzf && ~/.fzf/install
```

---

## Maintenance & Site Changes

Anime4Up changes its domain and HTML structure periodically (especially around holidays). Here is what to check and where to fix it:

### Domain changed
Edit the top of the script:
```bash
ANIME4UP_BASE="https://w1.anime4up.rest"  # Update this
```

### Search results broken
The script looks for:
```html
<h3><a href="https://w1.anime4up.rest/anime/SLUG/">Title</a></h3>
```
Fix in `search_anime4up_fast()`.

### Episodes not loading
The script looks for:
```html
<a href="...episode/SLUG" class="col-6 image ..." title="Anime الحلقة NUMBER">
```
Fix in `get_episodes_from_anime4up()`.

### Embed sources not found
The script looks for:
```html
<li data-watch="EMBED_URL">
```
Fix in `extract_anime4up_video()`.

### Quick diagnosis commands
```bash
# Check search HTML
curl -s -L -A "Mozilla/5.0" "https://w1.anime4up.rest/?search_param=animes&s=conan" | grep -i "anime4up.rest/anime" | head -5

# Check episode list HTML
curl -s -L -A "Mozilla/5.0" "https://w1.anime4up.rest/anime/detective-conan/" | grep -A 3 'col-6 image' | head -20

# Check embed sources
curl -s -L -A "Mozilla/5.0" "EPISODE_URL" | grep 'data-watch' | head -5
```

---

## FAQ

**Q: Why bash and not Python?**  
A: No dependencies beyond curl, yt-dlp, and mpv. Runs on any Linux system with no setup.

**Q: Does it work on macOS?**  
A: Mostly — some GNU-specific flags (`date -d`, `tac`) may need adjustment. Use `gdate` and `tail -r` as alternatives.

**Q: Can I use a different player?**  
A: Yes, set `DEFAULT_PLAYER="vlc"` or any player that accepts a URL as argument in your config.

**Q: Why does loading 1000+ episodes take a while the first time?**  
A: The script fetches each page with a 3-second delay to avoid rate limiting. Results are cached after the first load — subsequent opens are instant.

**Q: How do I update yt-dlp?**  
A: `yt-dlp -U` or `pip install -U yt-dlp`. Keep it updated as video hosts change frequently.

**Q: The site redesigned, nothing works!**  
A: See the [Maintenance & Site Changes](#maintenance--site-changes) section. Usually only 1-3 regex patterns need updating.

**Q: Why emojis in a terminal tool?**  
A: Because it's a terminal app for watching anime at 2AM — not a NASA mission control system. Emojis serve a real purpose though: `✅` `❌` `⚠️` tell you status faster than reading "SUCCESS" or "ERROR", and `📄` `🚀` `📡` let you scan logs instantly without reading every word. They are just Unicode — every modern terminal supports them with zero overhead. The tool is supposed to be fun to use. You are watching anime, not filing taxes.

---

*Enjoy your Anime*

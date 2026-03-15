<html><head></head><body><h1>aniar Wiki</h1>
<blockquote>
<p><strong>Arabic Anime Streaming Tool</strong> — A bash script that searches, scrapes, streams, and downloads Arabic-dubbed anime directly from the terminal.</p>
</blockquote>
<hr>
<h2>Table of Contents</h2>
<ul>
<li><a href="https://claude.ai/chat/e49be70f-fd02-4746-90cd-aeb1beb1c7eb#overview">Overview</a></li>
<li><a href="https://claude.ai/chat/e49be70f-fd02-4746-90cd-aeb1beb1c7eb#installation">Installation</a></li>
<li><a href="https://claude.ai/chat/e49be70f-fd02-4746-90cd-aeb1beb1c7eb#dependencies">Dependencies</a></li>
<li><a href="https://claude.ai/chat/e49be70f-fd02-4746-90cd-aeb1beb1c7eb#usage">Usage</a></li>
<li><a href="https://claude.ai/chat/e49be70f-fd02-4746-90cd-aeb1beb1c7eb#commands">Commands</a></li>
<li><a href="https://claude.ai/chat/e49be70f-fd02-4746-90cd-aeb1beb1c7eb#configuration">Configuration</a></li>
<li><a href="https://claude.ai/chat/e49be70f-fd02-4746-90cd-aeb1beb1c7eb#how-it-works">How It Works</a></li>
<li><a href="https://claude.ai/chat/e49be70f-fd02-4746-90cd-aeb1beb1c7eb#file-structure">File Structure</a></li>
<li><a href="https://claude.ai/chat/e49be70f-fd02-4746-90cd-aeb1beb1c7eb#troubleshooting">Troubleshooting</a></li>
<li><a href="https://claude.ai/chat/e49be70f-fd02-4746-90cd-aeb1beb1c7eb#maintenance--site-changes">Maintenance &amp; Site Changes</a></li>
<li><a href="https://claude.ai/chat/e49be70f-fd02-4746-90cd-aeb1beb1c7eb#faq">FAQ</a></li>
</ul>
<hr>
<h2>Overview</h2>
<p><code>aniar</code> is a lightweight terminal tool for streaming Arabic anime. It scrapes <a href="https://w1.anime4up.rest/">Anime4Up</a>, extracts video embed sources, and pipes them directly into <code>mpv</code> — no browser, no GUI, no 500MB Electron app needed.</p>
<p><strong>Features:</strong></p>
<ul>
<li>Search anime by English name</li>
<li>Full episode list with multi-page support (1000+ episodes)</li>
<li>Arrow key navigation between episode pages in fzf</li>
<li>Auto-play next episode after current one ends</li>
<li>Download single episodes or full series</li>
<li>OVA and special episode detection</li>
<li>Smart caching — pages load once, then instantly</li>
<li>Watch history tracking</li>
<li>Prioritizes fast sources (upload.is first)</li>
<li>Debug mode for troubleshooting</li>
</ul>
<hr>
<h2>Installation</h2>
<pre><code class="language-bash"># Clone the repo
git clone https://github.com/MickaelDLeonhart/aniar.git
cd aniar
chmod +x aniar
sudo cp aniar /usr/local/bin/aniar
</code></pre>
<p>Or via the install script:</p>
<pre><code class="language-bash">curl -sL https://github.com/MickaelDLeonhart/aniar/raw/main/install.sh | bash
</code></pre>
<hr>
<h2>Dependencies</h2>

Tool | Purpose | Install
-- | -- | --
curl | HTTP requests / scraping | pacman -S curl / apt install curl
yt-dlp | Video URL extraction and downloading | pip install yt-dlp
mpv | Video playback | pacman -S mpv / apt install mpv
fzf | Interactive fuzzy selection UI | pacman -S fzf / apt install fzf


<blockquote>
<p><code>fzf</code> is optional but <strong>strongly recommended</strong> — without it the UI falls back to numbered lists.</p>
</blockquote>
<hr>
<h2>Usage</h2>
<pre><code class="language-bash"># Interactive mode — prompts for anime name
aniar

# Search directly
aniar "detective conan"
aniar "high school dxd"
</code></pre>
<blockquote>
<p><strong>Note:</strong> Search only works with English names. Arabic search is not currently supported.</p>
</blockquote>
<h3>Episode Navigation</h3>
<p>Once episodes load in fzf:</p>
<ul>
<li><strong>Type</strong> to search/filter episodes by number</li>
<li><strong>→ Right arrow</strong> — go to next page of episodes</li>
<li><strong>← Left arrow</strong> — go to previous page of episodes</li>
<li><strong>Enter</strong> — play selected episode</li>
<li><strong>Esc</strong> — cancel</li>
</ul>
<hr>
<h2>Commands</h2>
<pre><code class="language-bash">aniar [QUERY]               # Search and play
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
</code></pre>
<h3>Examples</h3>
<pre><code class="language-bash">aniar "detective conan"         # Search and play
aniar continue "bleach"         # Continue from last watched episode
aniar download "bleach"         # Download full series
aniar download "URL" "Title" 5  # Download single episode
aniar direct "https://..."      # Play direct link
aniar history                   # See what you watched
aniar clean                     # Clear all cached pages
</code></pre>
<hr>
<h2>Configuration</h2>
<p>The config file is created automatically at <code>~/.config/aniar/config</code>.</p>
<p>Edit it with:</p>
<pre><code class="language-bash">aniar config
</code></pre>
<h3>Available Options</h3>
<pre><code class="language-bash"># Preferred video sources (tried in order)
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
</code></pre>
<hr>
<h2>How It Works</h2>
<h3>1. Search</h3>
<p><code>aniar</code> sends a GET request to Anime4Up's search endpoint and parses <code>&lt;h3&gt;&lt;a href=...&gt;</code> tags to extract anime titles and URLs.</p>
<h3>2. Episode Loading</h3>
<p>Episodes are loaded page by page from URLs like:</p>
<pre><code>https://w1.anime4up.rest/anime/SLUG/
https://w1.anime4up.rest/anime/SLUG/page/2/
https://w1.anime4up.rest/anime/SLUG/page/3/
...
</code></pre>
<p>Each page contains up to 48 episodes inside <code>#episodesList</code>. The script collapses multiline HTML, extracts <code>href</code> and episode numbers from <code>title</code> attributes, detects OVAs from URL slugs, and continues until a page returns empty.</p>
<h3>3. Source Extraction</h3>
<p>Episode pages contain embed sources in <code>data-watch="URL"</code> attributes. The script:</p>
<ol>
<li>Tries <strong>upload.is</strong> first (fastest and most reliable)</li>
<li>Falls back through other sources</li>
<li>Skips broken ones: <code>mega.nz</code>, <code>ok.ru</code>, <code>solidfiles</code>, <code>dood</code>, etc.</li>
<li>Uses <code>yt-dlp</code> to resolve final video URLs</li>
</ol>
<h3>4. Playback</h3>
<p>The resolved video URL is passed to <code>mpv</code> with proper <code>--referrer</code> and <code>--user-agent</code> headers so the CDN accepts the request. After the episode ends, aniar asks whether to play the next one.</p>
<h3>5. Download</h3>
<p>For downloads, the same source extraction is used but the URL is passed to <code>yt-dlp</code> or <code>curl</code> instead of <code>mpv</code>. Files are saved to <code>~/Anime/SERIES_NAME/</code>.</p>
<h3>6. Caching</h3>
<p>Every search result and episode page is cached in <code>~/.cache/aniar/</code> using MD5-hashed keys. Cached data is used on repeat visits, making subsequent loads instant.</p>
<hr>
<h2>File Structure</h2>
<pre><code>~/.config/aniar/
├── config          # User configuration
└── history         # Watch history (last 50 entries)

~/.cache/aniar/
└── [md5hash]       # Cached search results and episode pages

~/Anime/
└── SERIES_NAME/    # Downloaded episodes
</code></pre>
<hr>
<h2>Troubleshooting</h2>
<h3>No episodes found</h3>
<p>The site may have updated its HTML structure. Run:</p>
<pre><code class="language-bash">curl -s -L -A "Mozilla/5.0" "https://w1.anime4up.rest/anime/SLUG/" | grep -A 5 'episodesList'
</code></pre>
<p>Check if <code>col-6 image</code> and <code>title="... الحلقة NUMBER"</code> still exist in the output.</p>
<h3>Episodes stop loading mid-way</h3>
<p>Usually a rate limit. The script uses <code>sleep 3</code> between page fetches. Clear the cache and try again:</p>
<pre><code class="language-bash">aniar clean
</code></pre>
<h3>Video won't play</h3>
<p>Try debug mode to see which sources are being tried:</p>
<pre><code class="language-bash">aniar debug "anime name"
</code></pre>
<h3>Stream rejected by CDN</h3>
<p>The script passes <code>--referrer</code> to mpv automatically. If it still fails, update <code>USER_AGENT</code> in the script to a more recent browser string.</p>
<h3>fzf not found</h3>
<pre><code class="language-bash"># Arch
pacman -S fzf

# Debian/Ubuntu
apt install fzf

# Manual
git clone --depth 1 https://github.com/junegunn/fzf.git ~/.fzf &amp;&amp; ~/.fzf/install
</code></pre>
<hr>
<h2>Maintenance &amp; Site Changes</h2>
<p>Anime4Up changes its domain and HTML structure periodically (especially around holidays). Here is what to check and where to fix it:</p>
<h3>Domain changed</h3>
<p>Edit the top of the script:</p>
<pre><code class="language-bash">ANIME4UP_BASE="https://w1.anime4up.rest"  # Update this
</code></pre>
<h3>Search results broken</h3>
<p>The script looks for:</p>
<pre><code class="language-html">&lt;h3&gt;&lt;a href="https://w1.anime4up.rest/anime/SLUG/"&gt;Title&lt;/a&gt;&lt;/h3&gt;
</code></pre>
<p>Fix in <code>search_anime4up_fast()</code>.</p>
<h3>Episodes not loading</h3>
<p>The script looks for:</p>
<pre><code class="language-html">&lt;a href="...episode/SLUG" class="col-6 image ..." title="Anime الحلقة NUMBER"&gt;
</code></pre>
<p>Fix in <code>get_episodes_from_anime4up()</code>.</p>
<h3>Embed sources not found</h3>
<p>The script looks for:</p>
<pre><code class="language-html">&lt;li data-watch="EMBED_URL"&gt;
</code></pre>
<p>Fix in <code>extract_anime4up_video()</code>.</p>
<h3>Quick diagnosis commands</h3>
<pre><code class="language-bash"># Check search HTML
curl -s -L -A "Mozilla/5.0" "https://w1.anime4up.rest/?search_param=animes&amp;s=conan" | grep -i "anime4up.rest/anime" | head -5

# Check episode list HTML
curl -s -L -A "Mozilla/5.0" "https://w1.anime4up.rest/anime/detective-conan/" | grep -A 3 'col-6 image' | head -20

# Check embed sources
curl -s -L -A "Mozilla/5.0" "EPISODE_URL" | grep 'data-watch' | head -5
</code></pre>
<hr>
<h2>FAQ</h2>
<p><strong>Q: Why bash and not Python?</strong><br>
A: No dependencies beyond curl, yt-dlp, and mpv. Runs on any Linux system with no setup.</p>
<p><strong>Q: Does it work on macOS?</strong><br>
A: Mostly — some GNU-specific flags (<code>date -d</code>, <code>tac</code>) may need adjustment. Use <code>gdate</code> and <code>tail -r</code> as alternatives.</p>
<p><strong>Q: Can I use a different player?</strong><br>
A: Yes, set <code>DEFAULT_PLAYER="vlc"</code> or any player that accepts a URL as argument in your config.</p>
<p><strong>Q: Why does loading 1000+ episodes take a while the first time?</strong><br>
A: The script fetches each page with a 3-second delay to avoid rate limiting. Results are cached after the first load — subsequent opens are instant.</p>
<p><strong>Q: How do I update yt-dlp?</strong><br>
A: <code>yt-dlp -U</code> or <code>pip install -U yt-dlp</code>. Keep it updated as video hosts change frequently.</p>
<p><strong>Q: The site redesigned, nothing works!</strong><br>
A: See the <a href="https://claude.ai/chat/e49be70f-fd02-4746-90cd-aeb1beb1c7eb#maintenance--site-changes">Maintenance &amp; Site Changes</a> section. Usually only 1-3 regex patterns need updating.</p>
<p><strong>Q: Why emojis in a terminal tool?</strong><br>
A: Because it's a terminal app for watching anime at 2AM — not a NASA mission control system. Emojis serve a real purpose though: <code>✅</code> <code>❌</code> <code>⚠️</code> tell you status faster than reading "SUCCESS" or "ERROR", and <code>📄</code> <code>🚀</code> <code>📡</code> let you scan logs instantly without reading every word. They are just Unicode — every modern terminal supports them with zero overhead. The tool is supposed to be fun to use. You are watching anime, not filing taxes.</p>
<p><strong>Q: Is it AI generated?</strong><br>
A: The ideas, the bugs, the debugging sessions, the curl commands, and the "why does this only return 48 episodes" headaches were all very human. AI was a pair programmer — it suggested code, but every decision of what to keep, what to test, and what actually works was validated by a real person on a real terminal. Just like using Stack Overflow doesn't make your project "Stack Overflow generated". The tool works, and that's what matters.</p>
<hr>
<p><em>Made with 22KB of bash</em></p></body></html># aniar Wiki

> **Arabic Anime Streaming Tool** — A bash script that searches, scrapes, streams, and downloads Arabic-dubbed anime directly from the terminal.

---

## Table of Contents

- [[Overview](https://claude.ai/chat/e49be70f-fd02-4746-90cd-aeb1beb1c7eb#overview)](#overview)
- [[Installation](https://claude.ai/chat/e49be70f-fd02-4746-90cd-aeb1beb1c7eb#installation)](#installation)
- [[Dependencies](https://claude.ai/chat/e49be70f-fd02-4746-90cd-aeb1beb1c7eb#dependencies)](#dependencies)
- [[Usage](https://claude.ai/chat/e49be70f-fd02-4746-90cd-aeb1beb1c7eb#usage)](#usage)
- [[Commands](https://claude.ai/chat/e49be70f-fd02-4746-90cd-aeb1beb1c7eb#commands)](#commands)
- [[Configuration](https://claude.ai/chat/e49be70f-fd02-4746-90cd-aeb1beb1c7eb#configuration)](#configuration)
- [[How It Works](https://claude.ai/chat/e49be70f-fd02-4746-90cd-aeb1beb1c7eb#how-it-works)](#how-it-works)
- [[File Structure](https://claude.ai/chat/e49be70f-fd02-4746-90cd-aeb1beb1c7eb#file-structure)](#file-structure)
- [[Troubleshooting](https://claude.ai/chat/e49be70f-fd02-4746-90cd-aeb1beb1c7eb#troubleshooting)](#troubleshooting)
- [[Maintenance & Site Changes](https://claude.ai/chat/e49be70f-fd02-4746-90cd-aeb1beb1c7eb#maintenance--site-changes)](#maintenance--site-changes)
- [[FAQ](https://claude.ai/chat/e49be70f-fd02-4746-90cd-aeb1beb1c7eb#faq)](#faq)

---

## Overview

`aniar` is a lightweight terminal tool for streaming Arabic anime. It scrapes [[Anime4Up](https://w1.anime4up.rest/)](https://w1.anime4up.rest), extracts video embed sources, and pipes them directly into `mpv` — no browser, no GUI, no 500MB Electron app needed.

**Features:**
- Search anime by English name
- Full episode list with multi-page support (1000+ episodes)
- Arrow key navigation between episode pages in fzf
- Auto-play next episode after current one ends
- Download single episodes or full series
- OVA and special episode detection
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
A: See the [[Maintenance & Site Changes](https://claude.ai/chat/e49be70f-fd02-4746-90cd-aeb1beb1c7eb#maintenance--site-changes)](#maintenance--site-changes) section. Usually only 1-3 regex patterns need updating.

**Q: Why emojis in a terminal tool?**  
A: Because it's a terminal app for watching anime at 2AM — not a NASA mission control system. Emojis serve a real purpose though: `✅` `❌` `⚠️` tell you status faster than reading "SUCCESS" or "ERROR", and `📄` `🚀` `📡` let you scan logs instantly without reading every word. They are just Unicode — every modern terminal supports them with zero overhead. The tool is supposed to be fun to use. You are watching anime, not filing taxes.

**Q: Is it AI generated?**  
A: The ideas, the bugs, the debugging sessions, the curl commands, and the "why does this only return 48 episodes" headaches were all very human. AI was a pair programmer — it suggested code, but every decision of what to keep, what to test, and what actually works was validated by a real person on a real terminal. Just like using Stack Overflow doesn't make your project "Stack Overflow generated". The tool works, and that's what matters.

---

*Enjoy your Anime*
# ROOM2MP3

A self-hosted YouTube to MP3/MP4 converter: paste a link or search, pick a format and quality, and the server downloads and converts the file with yt-dlp and FFmpeg. No ads, no pop-ups, no third-party sites.

![ROOM2MP3 home page with the link box, format toggle and recently added files](screenshots/01-home.png)
*Home: one box for a link or a search, an MP3/MP4 toggle, a quality menu and the most recent files.*

## Overview

I do video editing, so I'm constantly pulling audio and video clips into projects. For years that meant using online converter sites covered in fake download buttons, pop-ups and installers, with a real chance of picking up a virus every time. That has bothered me since high school. ROOM2MP3 is my answer: a converter I run on my own server, which I can reach from any of my devices and trust completely.

It is a small web app built for speed. Paste a link and press Enter twice, or search by keywords and pick several results. Conversions run in a background queue on the server, and finished files go into a library to play or save.

This repository holds the documentation and pictures. The source code is not included.

## Architecture

```mermaid
flowchart LR
  user["Paste a link / search"] --> lookup["yt-dlp lookup<br/>metadata only"]
  lookup --> queue["Job queue<br/>SQLite, up to 3 at once"]
  queue --> convert["yt-dlp + FFmpeg"]
  convert --> lib["Library<br/>/var/lib/ytdlp/files"]
  convert -.->|"same file already on disk"| cache["Hard-link cache<br/>instant, no re-download"]
  queue -->|"server-sent events"| user
  updater["Daily timer<br/>updates yt-dlp"] -.-> convert
```

*Everything runs on my own server, so there are no converter-site pop-ups or installers. A daily timer updates yt-dlp so the converter keeps working when YouTube changes.*

## Walkthrough

### Home

*Pictured at the top of this page.*

Everything starts from one box. It takes a YouTube link or plain search words, and Ctrl+V anywhere on the page pastes a link and looks it up. The format and quality I last used are remembered in the browser.

### Looking up a video

![Preview card for a looked-up video with download buttons](screenshots/02-video-preview-mp3.png)
*Lookup: the server reads the video's title, channel, length and views first, then offers "Download MP3" or "Get MP4 instead".*

A lookup only reads the video's details; nothing downloads until I press Download (or Enter a second time). MP3 quality ranges from 128 to 320 kbps plus VBR V0. MP4 goes from 360p up to 2160p (4K) or "best available". Playlist links offer a "Whole playlist" option. In Settings, "One-step downloads" skips the preview so a pasted link starts converting right away.

### Searching

![Search results list with checkboxes and durations](screenshots/03-search-results.png)
*Search: typing words instead of a link returns the top 12 YouTube results; tick several and download them all in the chosen format.*

### Library

The library shows every finished file with its format, quality and size. Files can be played, saved to the device, retried or deleted, and select mode allows several files to be downloaded together as a ZIP. Files are kept for 14 days by default.

### Settings and shortcuts

![Settings dialog with toggles, server storage and keyboard shortcuts](screenshots/06-settings.png)
*Settings: save to device automatically, one-step downloads, desktop notifications, server storage and yt-dlp version, and the keyboard shortcuts.*

The settings dialog also shows how much space the library uses, the installed yt-dlp version, how many downloads run in parallel (3) and how long files are kept. Keyboard shortcuts cover the whole flow: `/` to search, Enter to look up and Enter again to download, M or V to switch format, L for the library and Esc to clear.

### The job queue

When downloads are running, a queue appears on the home page with live progress, speed, ETA and the current stage. Progress is pushed from the server over server-sent events, so every open tab updates on its own. Jobs can be cancelled or retried. The queue was empty when these screenshots were taken, so it is not pictured.

## How it works

- **Backend:** a FastAPI app served by uvicorn. It calls the yt-dlp library directly, with system FFmpeg for audio and video conversion and AtomicParsley for metadata.
- **Lookup:** a pasted link is read with yt-dlp; search words become a YouTube search for the top 12 results. Lookups only read metadata.
- **Queue:** each download becomes a job in SQLite with its status, progress, speed, ETA, stage, size and output path. A thread pool runs up to 3 jobs at once (`YTDLP_MAX_JOBS`). Jobs that were running when the service stopped are marked interrupted at startup.
- **Cache:** if the same video in the same format and quality is already on disk, the new job is completed instantly with a hard link, with no second download and no extra disk space.
- **Live updates:** the browser receives job changes over a server-sent events stream.
- **Retention:** finished files live in `/var/lib/ytdlp/files` and are removed after 14 days (`YTDLP_RETENTION_DAYS`).
- **Phone integration:** the web app manifest registers a share target, so on Android I can share a YouTube link to ROOM2MP3 and it opens with that link already looked up.
- **Updates:** `ytdlp-update.timer` runs daily at 04:30 (randomized delay, catches up after downtime) and updates yt-dlp, then restarts the server only when no jobs are running. This keeps the converter working when YouTube changes.
- **Service hardening:** `ytdlp.service` runs as a dedicated `ytdlp` user with NoNewPrivileges, ProtectSystem=strict, PrivateTmp and only `/var/lib/ytdlp` writable, and binds port 80 with CAP_NET_BIND_SERVICE instead of root.
- **Hosting:** unprivileged Debian 13 LXC 114 (4 vCPU, 2 GB RAM, 32 GB disk) on Proxmox node Brazilnode2, reachable from my own devices.

## Tech stack

Python 3.13, FastAPI, Uvicorn, Pydantic, yt-dlp, FFmpeg, AtomicParsley, Deno, SQLite, vanilla JavaScript single-page front end with a web app manifest, server-sent events, systemd (service and timer), Tailscale, Debian 13 LXC on Proxmox VE.

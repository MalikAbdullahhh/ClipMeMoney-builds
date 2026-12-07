# Clip Me Money — download the free AI clipping software for streamers

**Clip Me Money** is free AI clipping software for streamers and creators. It records your Twitch, YouTube, Kick or
TikTok Live streams, finds the best moments, edits them into vertical clips for TikTok, YouTube Shorts, Instagram Reels
and Facebook, and posts them for you — all on your own computer (Windows, macOS, Linux). This repository hosts the
**installers**; the files are attached to each [release](../../releases) because they're too large to keep in git.

**Website:** https://clipmemoney.fluxwright.co · **Download page:** https://clipmemoney.fluxwright.co/download ·
**Latest release:** [v0.2.0](../../releases/latest)

![Clip Me Money — streams in, viral clips out](https://clipmemoney.fluxwright.co/og.png)

## What it does

- **Records streams automatically** — Twitch, YouTube, Kick and TikTok Live; it starts recording when a channel goes
  live. Past streams, any video link and local files work too.
- **Finds the best moments** from chat speed, sound and picture, each with a score you can review.
- **Edits vertical clips** in 9 built-in styles (gaming, reaction, podcast, tracking, simple, catchy split) or your own,
  with the streamer's camera found automatically, 89 caption looks and your logo — no forced watermark.
- **Posts everywhere** — TikTok, YouTube, Instagram and Facebook, many accounts, groups and scheduling.
- **Autopilot** runs the whole chain by itself: record → find → make clips → post.
- **Local AI, no API keys** — speech-to-text (whisper.cpp) and captions (llama.cpp) run on your computer; your videos
  are not uploaded for processing.

## Latest: v0.2.0

| System | File |
|---|---|
| Windows 10 / 11 (64-bit) | `ClipMeMoney-Setup-0.2.0-win-x64.exe` |
| macOS — Apple Silicon (M1–M4) | `ClipMeMoney-0.2.0-mac-arm64.zip` |
| macOS — Intel | `ClipMeMoney-0.2.0-mac-x64.zip` |
| Linux — any distro | `ClipMeMoney-0.2.0-linux-x86_64.AppImage` |
| Linux — Ubuntu, Debian, Mint, Kali | `ClipMeMoney-0.2.0-linux-amd64.deb` |

`SHA256SUMS.txt` lists the checksum of every file.

These builds are **not code-signed yet**, so Windows and macOS show a "new publisher" warning the first time. That
warning is about the publisher being new — not about the app being unsafe.

## Install

**Windows** — double-click the installer. If a blue box says *"Windows protected your PC"*, click **More info →
Run anyway**, then follow the installer.

**macOS** — unzip, drag **Clip Me Money.app** to Applications. The first time only: right-click (or Control-click)
the app → **Open** → **Open**. After that it opens normally.

**Linux (AppImage)** — right-click → Properties → Permissions → tick *Allow executing file as program* (or
`chmod +x ClipMeMoney-*-linux-x86_64.AppImage`), then double-click it.

**Linux (.deb)** — `sudo apt install ./ClipMeMoney-*-linux-amd64.deb`, then open *Clip Me Money* from the apps menu.

## Check a download (optional)

- Windows (PowerShell): `Get-FileHash .\ClipMeMoney-Setup-0.2.0-win-x64.exe -Algorithm SHA256`
- macOS / Linux: `shasum -a 256 ClipMeMoney-0.2.0-*`

Compare the result with the matching line in `SHA256SUMS.txt`.

## What was verified for v0.2.0

- Full test pass before building: typecheck, 439 unit tests, design rules, 89 caption looks, main flow 12/12,
  whole-app suite 103/103.
- Linux: the packaged app starts (`engine ready (0.2.0)`) with release hardening active.
- Windows: every bundled tool (FFmpeg, FFprobe, yt-dlp, whisper, llama) runs, and FFmpeg encodes a vertical
  H.264 video (tested under Wine).
- macOS: every binary matches its processor (arm64 / x86_64), keeps its run permission, and only uses macOS
  system libraries.
- Release hardening: code obfuscated, test/automation hooks removed; Windows and Linux also have Electron's
  integrity fuses. macOS gets the fuses once it's built on a Mac with an Apple Developer ID.

## FAQ

**Is Clip Me Money free?**
Yes — free to download and use during early access, with a lifetime licence: no trial, credits, subscription or sign-up.

**Which systems does it run on?**
Windows 10 and 11 (64-bit), macOS 12 or later (Apple Silicon and Intel) and 64-bit Linux (AppImage or .deb).

**Can it automatically clip Twitch, YouTube and Kick streams?**
Yes. Add a channel and it records by itself when the channel goes live; turn on Autopilot and it finds moments, makes
the clips and posts them without you.

**Do I need API keys or a cloud account?**
No. The AI that finds moments, transcribes speech and writes captions runs locally. You only need the internet to
record online streams and to post clips.

**How is it different from cloud clippers like Opus Clip?**
Cloud clipping tools upload your video to their servers and usually charge for credits or a monthly plan. Clip Me Money
does the work on your own computer, with no upload limits and no subscription.

**Why does Windows or macOS warn me when I open it?**
The builds are not code-signed yet, so the system shows a "new publisher" warning the first time — see *Install* above.

**Where is the source code?**
The app's source is in a private repository; this public repository only hosts the release files and checksums.

---

Built by [Abdullah Malik](https://abdullahmalik.work) at [Fluxwright](https://www.fluxwright.co).


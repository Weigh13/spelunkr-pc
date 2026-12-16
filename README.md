# SPELUNKR for PC (unofficial)

[![Downloads](https://img.shields.io/github/downloads/Weigh13/spelunkr-pc/total?label=downloads)](https://github.com/Weigh13/spelunkr-pc/releases) [![Latest release](https://img.shields.io/github/v/release/Weigh13/spelunkr-pc)](https://github.com/Weigh13/spelunkr-pc/releases/latest) [![YouTube](https://img.shields.io/badge/YouTube-The%20Logical%20Shaman-red?logo=youtube)](https://www.youtube.com/@thelogicalshaman) [![X](https://img.shields.io/badge/X-@LogicalShaman-black?logo=x)](https://x.com/LogicalShaman) [![Ko-fi](https://img.shields.io/badge/Ko--fi-Support-ff5e5b?logo=kofi&logoColor=white)](https://ko-fi.com/thelogicalshaman)

**[spelunkr.tv](https://spelunkr.tv)** is free 24/7 cable TV built from the Internet Archive: themed channels of old broadcasts, Saturday-morning cartoons, commercials, game shows and B-movies, playing on a "live" schedule so everyone tuned in sees the same thing at the same time. It has an old-school TV guide, plus live chat and reactions.

**SPELUNKR for PC** is a free, fan-made, unofficial app for Windows and Linux that puts spelunkr.tv in a window (or full screen) on your computer, and adds retro TV sets, cozy rooms and a 3DS remote.

**Not made by or affiliated with spelunkr.tv.** All channels and programming belong to spelunkr.tv. Watch it on the web at **https://spelunkr.tv**.

**Also on:** [SPELUNKR for Switch](https://github.com/Weigh13/spelunkr-switch) and [SPELUNKR for 3DS](https://github.com/Weigh13/spelunkr-3ds) (which doubles as a remote for this app).

<p align="center"><a href="https://www.youtube.com/@thelogicalshaman"><img src="docs/youtube-thumbnail.png" alt="SPELUNKR for PC: cable TV on your PC" width="640"></a></p>

<p align="center"><img src="docs/feature-tour.jpg" alt="spelunkr.tv: live channels, an old-school TV guide, live chat and reactions. SPELUNKR for PC adds retro TV sets, cozy rooms and your 3DS as the remote" width="100%"></p>

<p align="center"><img src="docs/whats-new.jpg" alt="New in v1.1: picture-in-picture, a mini guide in the corner, show facts and more" width="100%"></p>

## Features
**From spelunkr.tv**
- "Live" TV channels streamed from the Internet Archive, in sync with the website
- Old-school TV guide: what's on now and next, and how many people are watching
- Live chat (from Discord) and reactions that float over the picture

**Added for the PC**
- Retro TV sets (50s to 90s) and cozy rooms to watch them in, or plain full screen
- Your New 3DS as the remote and second screen
- **Picture-in-picture** (new in v1.1): a second channel or a mini guide in the corner, in three sizes, that you can swap onto the big screen
- Bulletins that crawl along the bottom when a new channel starts or a favorite show comes on
- Show facts on the info banner (from Wikipedia and the Internet Archive), auto volume to even out loud and quiet tapes, and a Stats page
- Screenshots with **F12** (saved in Pictures/SPELUNKR)
- Captions, favorites, profiles, a sleep timer, a TV-guide book and a lock for the controls
- Keyboard, mouse or game controller
- Tells you when there's a new version (Menu > APP > Updates)

## Install
**Windows (10 or 11, 64-bit):** download `SPELUNKR-PC-windows.zip` from the [latest release](../../releases/latest), unzip it anywhere and run `spelunkr.exe`.
- The app isn't code-signed yet, so Windows SmartScreen may say "Windows protected your PC": choose **More info > Run anyway**.
- If the firewall asks, allow **private networks** so the 3DS remote can find the app.

**Linux (64-bit):** download `SPELUNKR-PC-linux.tar.gz`, unpack it and run `./spelunkr`. It needs SDL2, SDL2_ttf, FFmpeg (libavcodec, libavutil, libswscale) and libcurl from your distribution, e.g. on Debian/Ubuntu:
```sh
sudo apt install libsdl2-2.0-0 libsdl2-ttf-2.0-0 libavcodec60 libswscale7 libcurl4
```
(these are the Ubuntu 24.04 package names the build is made on; other distributions need the same library versions, or can build from source).

Settings, the channel cache and logs are kept in `%APPDATA%\TheLogicalShaman\SPELUNKR\` (Windows) or `~/.local/share/TheLogicalShaman/SPELUNKR/` (Linux).

## Controls
| Key | Does |
| --- | --- |
| Up / Down (Page Up / Down) | Channel up / down |
| 0-9 | Go to a channel number |
| G | TV guide |
| Backspace | Last channel |
| I | What's on (info banner) |
| S | Spelunk (random channel) |
| B | Favorite / hide menu |
| T | Chat and reactions |
| P | TV sets and rooms |
| Left / Right, M | Volume, mute |
| Space | Pause |
| F or F11 | Fullscreen |
| Esc | Menu (settings) |
| Shift+Left / Right | Picture-in-picture: off, second channel, mini guide |
| Shift+Up / Down | Picture-in-picture channel (or scroll the mini guide) |
| Backspace with a picture-in-picture | Swap it onto the big screen (or watch the channel picked in the mini guide) |
| F12 | Screenshot |
| Ctrl+Alt+L | Lock / unlock the controls |

**Mouse:** click anything on the controls bar, turn a TV set's knobs and press its buttons, scroll to zoom, double-click a set or room for full screen. Drag the chat panel's left edge (or Ctrl+wheel) to size it. In a room, drag the TV-guide book down (or Shift+Down / Shift+wheel) to see the TV past it.

**Controllers** work too (Xbox, PlayStation, Switch Pro and others). Every key and button can be changed in **Menu > APP > Controls**.

## 3DS remote
<p align="center"><img src="docs/3ds-remote.jpg" alt="Your 3DS is the remote: SPELUNKR for 3DS showing what is on and changing channels on SPELUNKR for PC" width="100%"></p>

With **[SPELUNKR for 3DS](https://github.com/Weigh13/spelunkr-3ds)** v1.2 or newer on a New 3DS, on the same Wi-Fi:

1. On the 3DS: **Settings > APP > TV remote > On**.
2. The PC shows a 4-digit code the first time; type it on the 3DS.
3. Change channels, volume, captions and zoom, send reactions and see what's on, all from the 3DS.

It uses UDP 41870 and TCP 41871 on your local network. **Menu > APP > 3DS remote** turns it off or forgets paired 3DSes.

## Support
SPELUNKR is free. If you enjoy it, you can support development on **[Ko-fi](https://ko-fi.com/thelogicalshaman)**, and follow along on **[YouTube](https://www.youtube.com/@thelogicalshaman)** and **[X](https://x.com/LogicalShaman)**.

### Bitcoin
Prefer Bitcoin? Scan the code with any Bitcoin wallet, or copy the address:

<p><img src="docs/btc-qr.png" alt="Bitcoin donation QR code" width="180"></p>

```
bc1q9sn79g47dqwhwcr5sq68gps5d0hxyudelnv6g3
```

Every show on spelunkr.tv comes from the **[Internet Archive](https://archive.org)**, a non-profit library that keeps these tapes online for everyone. Please consider **[donating to them](https://archive.org/donate)** too.

## Reporting problems
Open an Issue with the newest file from the `logs` folder (Menu > APP > Open logs folder), the channel number, and what you saw.

## How it works
- The schedule comes from spelunkr.tv's published timetable (`data.spelunkr.tv/timetable.json` and its per-channel day files), so the app always matches the site.
- Videos stream directly from the Internet Archive and are decoded with FFmpeg; the sound card is the clock, so picture and sound stay together. When a tape is bigger than the computer can decode smoothly, the app finds a smaller copy of it on archive.org.
- It shares its tuner with SPELUNKR for 3DS and Switch, so a fix to one helps all three.
- Requests identify themselves as `spelunkr-pc/<version>` and back off when something fails.

## Building
Needs SDL2, SDL2_ttf, FFmpeg (libavcodec, libavutil, libswscale), libcurl and pkg-config. In `desktop/`: `sh scripts/fetch-deps.sh && make` (output: `build/spelunkr` and `build/assets/`). Windows builds use MSYS2 UCRT64; see `.github/workflows/build.yml` for the package list. GitHub Actions builds both on every push and attaches them to releases.

## License
GPL-3.0 (see `LICENSE`). Third-party components and fonts are listed in `THIRD_PARTY.md`.

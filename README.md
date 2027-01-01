<div align="center">

<img src="images/icon.png" width="140" alt="SpotMasterDX icon">

# SpotMasterDX

**Watch the bands. Catch the DX.**

A free Windows DX cluster client for amateur radio, by Q-Sky Solutions

<a href="https://github.com/Guernseypilot/SpotMasterDX-Releases/releases/latest"><img src="images/download.png" width="290" alt="Download for Windows"></a>

64-bit Windows 10 or 11 · **New: [Linux preview](#linux-preview)** · Everything needed is included · 12 languages (beta)

[Website](https://spotmasterdx.com) · [Features](#features) · [Screenshots](#screenshots) · [Install](#install) · [Getting started](#getting-started) · [Help](#help)

</div>

![The Spots tab, with watched stations in colour, highlight words in orange and the watch panel below](images/spots.png)

SpotMasterDX connects to a DX cluster and picks out the stations you are looking for. Tell it which calls, countries or words
matter to you, and it colours them, counts them and alerts you when they appear.

## Features

- **Live spots** with country, band, mode, distance and heading worked out for you. Filter by band, mode, spotter's continent
  or distance, or search any text.
- **Watch panel.** Pin calls and countries below the spots, see at a glance which are active, and click one to list its spots.
- **LoTW users.** Calls that have uploaded to Logbook of The World in the last 36 months are shown in blue.
- **Managed watchlist** for calls, countries, continents, zones or comment text, with start and end dates, bands, modes, colours
  and a status. Clear out expired entries in one click.
- **Alerts** with a pop-up and sound, and a repeat delay so the same spot doesn't keep interrupting you.
- **Highlight words.** List any words or phrases, such as `F/H, IOTA, up 5`. Matches turn orange and give a ping.
- **DX calendar.** Read NG3K's announced operations, add the ones you want to your watchlist with their dates, and see what has
  changed each day.
- **DX news** headlines from DX-World, with callsigns ready to watch.
- **Send spots** from the main window, and use the full cluster terminal.
- **Server config.** See and change the settings a cluster keeps for your callsign, such as your name, locator, which messages it
  sends and which skimmer spots you get. Works with DXSpider, CC Cluster and AR-Cluster, and shows the commands before sending them.
- **Light and dark themes**, a sound switch, and newest spots at the top or the bottom.
- **12 languages (beta).** English, Dansk, Deutsch, Français, Italiano, Nederlands, Norsk, Polski, Suomi, Svenska, 日本語 and
  中文（简体）. It follows your Windows language, or choose one in Settings > Language. Cluster traffic stays as the cluster sends it.
  The translations were drafted with machine help and may need improving: if you use SpotMasterDX in another language, we
  welcome your corrections at info@spotmasterdx.com.
- **Servers included.** New installs start with a list of DX clusters around the world, and you can add your own.
- **Demo mode.** A five-minute looping tour for club evenings and shop displays.

## Screenshots

*All callsigns and operations shown are invented, from SpotMasterDX's demo mode.*

### Dark theme

![The Spots tab in the dark theme](images/dark.png)

### Watchlist

Everything you watch in one place, with dates, last heard and status.

![The Watchlist tab, showing active, quiet and upcoming entries](images/watchlist.png)

### DX calendar

New, changed and withdrawn operations are listed until you mark them as seen.

![The DX calendar tab, listing three changes above the announced operations](images/calendar.png)

### Cluster terminal

See everything the cluster sends, with your highlight words picked out.

![The Terminal tab, with lines containing highlight words in orange](images/terminal.png)

### Server config

See the settings your cluster keeps for your callsign, and change them. The exact commands are shown before anything is sent.

![The Server config tab, showing example settings from a CC Cluster node with the cluster's reply on the right](images/server.png)

## Install

1. Open the [latest release](https://github.com/Guernseypilot/SpotMasterDX-Releases/releases/latest) and download
   `SpotMaster-x.y.z-Setup.exe`.
2. Run it and accept the licence agreement. It installs for you only, so no administrator rights are needed.

**SpotMasterDX is code-signed by Jason Smith, its publisher.** Windows may still show "Windows protected your PC" for a new release,
because few people have downloaded it yet. This applies to the zip too. Download it only from our
[official GitHub page](https://github.com/Guernseypilot/SpotMasterDX-Releases/releases/latest). If you're happy to continue,
choose **More info**, check that the publisher is Jason Smith, then choose **Run anyway**. To check the file first, compare it with `SHA256SUMS.txt` on the release page. A zip
that needs no installation is there too.

**Updates:** SpotMasterDX looks for a new version once a day, and always asks before installing one. Each release carries a signed
`update.json`, which SpotMasterDX verifies first. The check sends nothing about you, and you can turn it off.

## Linux (preview)

SpotMasterDX also runs on Linux, with every feature of the Windows version. It is a **preview**: please tell us how it goes,
good or bad, at info@spotmasterdx.com or with **Report a problem** in About.

1. From the [latest release](https://github.com/Guernseypilot/SpotMasterDX-Releases/releases/latest), download
   `SpotMasterDX-x.y.z-linux-x64.AppImage` for 64-bit PCs and laptops, or `SpotMasterDX-x.y.z-linux-arm64.AppImage` for a
   Raspberry Pi 4 or 5 running a 64-bit system.
2. Make it executable: right-click > Properties > allow running as a program, or `chmod +x SpotMasterDX-*.AppImage`.
3. Run it. The window title says *SpotMasterDX (preview)*.

A few systems need FUSE for AppImages (`sudo apt install fuse3`), or start it with `--appimage-extract-and-run`. Checksums are in
`SHA256SUMS-linux.txt`. Settings are kept in `~/.config/SpotMasterDX`, and it updates itself from signed `update-linux-*.json`
files. More in the [user guide](https://spotmasterdx.com/guide.html#linux-preview).

## Getting started

1. In **Settings**, enter your callsign and, if you want distances and headings, your locator. Click **Save settings**. Country
   data and the LoTW users list download by themselves the first time.
2. Choose a cluster at the top left and click **Connect**. The light turns green when you are connected.
3. Type a call, prefix or country into **Search** and press Enter to start watching it.

To look around first, use **Settings > Start demo**. The full user guide, `USER-GUIDE.md`, is installed with the program.

## Help

[Report a problem](https://github.com/Guernseypilot/SpotMasterDX-Releases/issues/new?template=bug_report.yml), or use **Report a
problem** in the About window (from version 1.3.0). You need a GitHub account, and reports are public.

## Credits and licence

The calendar is NG3K's [Announced DX Operations](https://www.ng3k.com), and headlines are from
[DX-World](https://www.dx-world.net). SpotMasterDX reads them directly from those sites; none of it is included in the download.

Copyright © 2026 Q-Sky Solutions. All rights reserved. Free to use and share unmodified under the
[licence agreement](LICENSE). The bundled .NET runtime is under its own licence from Microsoft.

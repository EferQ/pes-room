[README.md](https://github.com/user-attachments/files/37097038/README.md)
# pes-room
PES Room Launcher
<div align="center">

<img src="assets/icon.png" alt="PES Room icon" width="112">

# PES Room

**One room for every game and every mod.**

A Windows launcher for games based on PES 2021. Start your games, install mods<br>and keep them organized, all from one window.

[![Latest release](https://img.shields.io/github/v/release/EferQ/pes-room?label=release&color=2740AF)](https://github.com/EferQ/pes-room/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/EferQ/pes-room/total?label=downloads&color=2740AF)](https://github.com/EferQ/pes-room/releases)
![Platform](https://img.shields.io/badge/Windows-10%20%7C%2011-0078F0)
![Languages](https://img.shields.io/badge/language-English%20%7C%20Indonesia-34C759)

[**Download**](https://github.com/EferQ/pes-room/releases/latest) · [Features](#features) · [Getting started](#getting-started) · [FAQ](#faq) · [Support](#support-the-project)

<br>

<img src="assets/game.webp" alt="The eFootball PES 2021 page in PES Room, with rating, playtime and the Play button" width="900">

</div>

<br>

> [!IMPORTANT]
> PES Room does not include or download games, patches, mods or Sider. You need to have them already.

## At a glance

| | | |
|:---:|---|---|
| <img src="assets/icons/add.png" alt="" width="36"> | **Add games quickly** | Choose the game's `.exe`. The name, `sider.exe` and CPK option are filled in for you. |
| <img src="assets/icons/play.png" alt="" width="36"> | **Play in one click** | If the game uses Sider, it starts first, then the game. |
| <img src="assets/icons/install.png" alt="" width="36"> | **Drag and drop mods** | Archives are unpacked and placed in the right folder. |
| <img src="assets/icons/check.png" alt="" width="36"> | **Switch mods on or off** | A mod that is off stays installed. The game just doesn't load it. |
| <img src="assets/icons/folder.png" alt="" width="36"> | **Group and search** | Sort mods into folders and find them as you type. |
| <img src="assets/icons/time.png" alt="" width="36"> | **Track your playtime** | See your hours, the last day you played and your own rating. |
| <img src="assets/icons/tools.png" alt="" width="36"> | **Keep tools close** | Run your mod editors from the same page. |
| <img src="assets/icons/update.png" alt="" width="36"> | **Stay up to date** | Update from Settings, or let the launcher do it by itself. |

## Features

### <img src="assets/icons/add.png" alt="" width="26" align="top"> Add a game

Click **+** in the sidebar and choose the game's `.exe`. PES Room looks through the game folder and fills in the rest. Check it, click **Okay**, and the game is in your sidebar.

<p align="center"><img src="assets/add-game.webp" alt="The Add Game window with the game file and sider.exe filled in" width="800"></p>

### <img src="assets/icons/star.png" alt="" width="26" align="top"> Every game gets its own look

PES Room recognizes these games and gives each one its own animated background, logo and color. Any other game gets the PES Room background.

<table>
  <tr>
    <td align="center" width="33%"><img src="assets/games/pes-2021.webp" alt="eFootball PES 2021 page"><br><sub><b>eFootball PES 2021</b></sub></td>
    <td align="center" width="33%"><img src="assets/games/football-life.webp" alt="SP Football Life 2027 page"><br><sub><b>SP Football Life 2027</b></sub></td>
    <td align="center" width="33%"><img src="assets/games/ultimate-master-league.webp" alt="Ultimate Master League page"><br><sub><b>Ultimate Master League</b></sub></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/games/bmpes.webp" alt="BMPES page"><br><sub><b>BMPES</b></sub></td>
    <td align="center"><img src="assets/games/virtuared.webp" alt="VirtuaRED page"><br><sub><b>VirtuaRED</b></sub></td>
    <td align="center"><img src="assets/games/generic.webp" alt="Page for any other game"><br><sub><b>Any other game</b></sub></td>
  </tr>
</table>

The arrow next to **Play** opens the game's settings, details and edit options. For SP Football Life, it also opens the Switcher.

### <img src="assets/icons/install.png" alt="" width="26" align="top"> Install mods

Open a game's **Mods** page and drop your files on the window, or click **Add Mod**. You can install several at once.

<p align="center"><img src="assets/install-drop.webp" alt="The drop area that appears when a file is dragged onto the Mods page" width="800"></p>

| You can install | How |
|---|---|
| `.zip` `.rar` `.7z` | Drag and drop, or **Add Mod**. No need for WinRAR. |
| `.cpk` | Drag and drop, or **Add Mod** |
| Folders | Drag and drop |

PES Room then does the rest:

- Places the mod in the correct folder: `livecpk`, `modules`, `content` or `download`.
- Adds LiveCpk mods and modules to `sider.ini`, after backing that file up.
- Asks for the password if the archive has one.
- Asks whether to **replace** or **skip** files that already exist.
- Continues with the next file if one fails, and lets you retry the one that failed.

### <img src="assets/icons/check.png" alt="" width="26" align="top"> Manage mods

See every mod with its location, size and status. Use the checkbox to switch a mod on or off.

<p align="center"><img src="assets/status.webp" alt="The mod list with New, Normal and Alert statuses" width="800"></p>

| Status | Meaning |
|---|---|
| 🔵 **New** | Just installed with PES Room |
| 🟢 **Normal** | The mod's files are in place |
| 🔴 **Alert** | A file is missing or empty. Hover over it to see the cause and how to fix it. |

CPK mods can be installed or deleted, but not switched off. Deleting a mod removes its files from your disk, and PES Room always asks first.

### <img src="assets/icons/folder.png" alt="" width="26" align="top"> Organize and search

Group mods into folders such as *Stadiums* or *Kits & Boots*. Folders only change how the list looks, so your files stay where they are. When you know the name, just start typing.

<table>
  <tr>
    <td width="50%"><img src="assets/folders.webp" alt="Mods grouped into folders"></td>
    <td width="50%"><img src="assets/search.webp" alt="Searching the mod list, with suggestions"></td>
  </tr>
</table>

### <img src="assets/icons/settings.png" alt="" width="26" align="top"> Make it yours

Switch between English and Indonesian without restarting. Choose whether PES Room starts with Windows, updates itself, and closes to the system tray or exits.

<p align="center"><img src="assets/settings.webp" alt="The General page in Settings" width="800"></p>

## Getting started

**You need**

- Windows 10 or 11, 64-bit
- [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/), which most PCs already have
- A game based on PES 2021. Some mods also need Sider.

**Install**

1. Download `PES-Room-Setup-x.x.x.exe` from the [latest release](https://github.com/EferQ/pes-room/releases/latest).
2. Run it. You don't need administrator rights.
3. Open PES Room, click **+** and choose your game's `.exe`.
4. Open the **Mods** tab and drop in your first mod.

> [!NOTE]
> Windows may show "Windows protected your PC" because the installer isn't digitally signed. If you downloaded it from this page, click **More info**, then **Run anyway**.

## FAQ

<details>
<summary><b>Where do I get games, patches or mods?</b></summary>
<br>

Not from PES Room. It has no store or online mod list. It works with the games and mods you already have.
</details>

<details>
<summary><b>If I remove a game from PES Room, is the game deleted?</b></summary>
<br>

No. It only disappears from the launcher. Your game files are not touched.
</details>

<details>
<summary><b>What happens to my <code>sider.ini</code>?</b></summary>
<br>

PES Room backs it up before changing it and keeps the last 10 backups for each game in `%APPDATA%\PES Room\backups`. The newest backup is also next to the original, as `sider.ini.launcher-backup`.
</details>

<details>
<summary><b>How do updates work?</b></summary>
<br>

New versions come only from this page's releases, and each download is verified before it is installed. PES Room never updates while a game is running or a mod is being installed. Your settings and games are kept.
</details>

<details>
<summary><b>Where are my settings stored?</b></summary>
<br>

In `%APPDATA%\PES Room`. Uninstalling the launcher leaves this folder in place.
</details>

<details>
<summary><b>Does it work on Mac, Android or consoles?</b></summary>
<br>

No, PES Room is for Windows only.
</details>

## Support the project

Found a bug or have an idea? [Open an issue](https://github.com/EferQ/pes-room/issues). If something went wrong, attach `%APPDATA%\PES Room\pes_room.log` after checking it for anything you'd rather not share.

If you enjoy PES Room, you can support its development:

[**YouTube**](https://www.youtube.com/channel/UCmE2kmjR3c4e3Zh4X-K6D3A) · [**Saweria**](https://saweria.co/EferQ) · [**PayPal**](https://www.paypal.me/EFERQ333)

## Credits

- [7-Zip](https://www.7-zip.org/) for unpacking archives (GNU LGPL, with the unRAR restriction)
- Funnel Sans and Funnel Display (SIL Open Font License)
- Label Input by Bencho (MIT)
- Animation recipes from [Transitions.dev](https://transitions.dev/)

## Disclaimer

PES Room is a community project. It is not affiliated with or endorsed by Konami. Game names, logos, club names and player images belong to their respective owners. Mod names, sizes and playtimes in the screenshots are sample data.

<div align="center">
<br>
<sub>© EFERQ. All rights reserved.</sub>
</div>

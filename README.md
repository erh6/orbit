<p align="center"><img src="pictures/orbit.svg" width="96" alt="Orbit"></p>
<h1 align="center">Orbit</h1>
<p align="center"><b>A very light game clip recorder for Windows 11.</b><br>Something great just happened? Press a key, and the last minutes are saved.</p>

<p align="center">
  <a href="https://github.com/erh6/orbit/releases/latest"><img alt="Version" src="https://img.shields.io/github/v/release/erh6/orbit?label=version&color=101113"></a>
  <a href="https://github.com/erh6/orbit/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/erh6/orbit/total?color=101113"></a>
  <img alt="Windows 11" src="https://img.shields.io/badge/Windows-11-101113">
  <img alt="Free" src="https://img.shields.io/badge/price-free-101113">
  <a href="https://github.com/erh6/orbit/issues"><img alt="Open issues" src="https://img.shields.io/github/issues/erh6/orbit?color=101113"></a>
</p>

<p align="center"><a href="https://github.com/erh6/orbit/releases/latest"><b>Download the setup file</b></a></p>

<p align="center"><img src="pictures/preview.webp" width="100%" alt="Orbit's window growing from a notch, with Home, Clips and Settings"></p>

## What it does

- **Replay buffer.** Orbit keeps the last 15 seconds to 20 minutes of your screen ready. Press **Alt+F7**, or any key you choose, and they become an MP4.
- **Light while you play.** Your graphics card's own video encoder does the work, and nothing is injected into the game.
- **Three sound tracks.** The mix, the desktop and your microphone, each on its own.
- **Your clips in one place.** Search, folders, stars, and a player with every sound track.
- **An editor built in.** Trim, split, speed, crop, 9:16, text, stickers, blur and transitions.
- **Quiet.** One small line says "Clip saved". It makes no sound and never shows in your recordings.

## A look inside

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="pictures/clips.png" alt="Clips"><br>
      <b>Clips</b><br>Everything you saved, by day, with search, folders and stars.
    </td>
    <td width="50%" valign="top">
      <img src="pictures/settings.png" alt="Settings"><br>
      <b>Settings</b><br>Turn the dial to a category and click it.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="pictures/editor.png" alt="Simple editor"><br>
      <b>Simple editor</b><br>Trim, split, change the speed and the sound, then export.
    </td>
    <td width="50%" valign="top">
      <img src="pictures/advanced.png" alt="Advanced editor"><br>
      <b>Advanced editor</b><br>Every sound track, plus text, captions, stickers, blur and more.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="pictures/quality.png" alt="Quality"><br>
      <b>Quality</b><br>From light files to 50 Mbps, in AV1, HEVC or H.264.
    </td>
    <td width="50%" valign="top">
      <img src="pictures/small.png" alt="While you play"><br>
      <b>While you play</b><br>The save bar in the corner, and the menu by the clock.
    </td>
  </tr>
</table>

<p align="center"><sub>The clips and scenes in these pictures are drawn samples.</sub></p>

## Status

| | |
|---|---|
| Recording, replay, clips and editor | Working |
| NVIDIA graphics cards | Tested on an RTX 4060 Ti |
| AMD and Intel graphics cards | Should work, **not tested yet**. [Tell us how it goes](https://github.com/erh6/orbit/issues/new/choose) |
| HDR games | Recorded in normal colours |
| Windows 10, macOS, Linux | Not supported |

What changed in each version is in the [changelog](CHANGELOG.md).

## How light

Measured with version 0.3.0 on an RTX 4060 Ti at 1440p 60 fps, with a test scene that keeps the graphics card fully busy:

| | |
|---|---|
| Processor | 2.6 % of **one** core |
| Memory, without the replay | about 32 MB |
| Frames per second | 124 without Orbit, 120 while it records |
| Saving a clip of about 25 seconds | about 0.2 seconds |

Your numbers depend on your PC and the game. The replay itself is kept in memory or on disk, as you choose.

## Install

1. Download **Orbit-Setup** from the [latest release](https://github.com/erh6/orbit/releases/latest) and open it. It needs no administrator.
2. Windows may say **"Windows protected your PC"**, because the file isn't signed with a paid certificate. Choose *More info*, then *Run anyway*.
3. Four short steps ask for the screen, the sound, the key and the folder. Then play.

**Updates:** Orbit looks at this page at most once a day, when you open its window, and shows **Update** when there is a new version. Nothing installs by itself, and you can turn the check off. Every update is signed, and Orbit refuses one that was changed.

**Uninstall:** Windows Settings, Apps, Installed apps. Your clips always stay.

## Questions

<details><summary><b>Where are my clips?</b></summary><br>In your Videos folder, unless you choose another one in Settings, Saving. Orbit never uploads them.</details>
<details><summary><b>Can I use it with anti-cheat?</b></summary><br>Orbit uses Windows' own screen capture and doesn't touch the game. No game's anti-cheat has been tested with it, though.</details>
<details><summary><b>A clip doesn't play somewhere?</b></summary><br>Orbit records HEVC by default, which some apps can't play. Export an H.264 copy in the editor, or choose H.264 in Settings, Quality.</details>
<details><summary><b>Is it open source?</b></summary><br>No. Orbit is [free to use](LICENSE.txt), and its source code isn't published. The libraries it uses are listed, with their licenses, in its folder.</details>

## Found a problem, or have an idea?

[Open an issue](https://github.com/erh6/orbit/issues/new/choose). The log files in `%LOCALAPPDATA%\Orbit\logs` help. They contain folder and file names, so look through them before you attach them.

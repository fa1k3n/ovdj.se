---
title: Getting started
description: Install OV DJ, take the first-time tour and play your first song.
other: /manual/kom-igang/
---
## What you need

- A computer that plays, with Fedora Linux or with Windows 10 or 11. A Raspberry Pi 4 works too: see [A small player to take along](/en/manual/phones/#a-small-player-to-take-along).
- A cable from it to the arena's sound system. A USB sound card gives better sound than most headphone jacks.
- Your own songs as files. MP3, FLAC, WAV, Ogg, Opus and M4A play.
- The licences your arena needs to play music in public. In Sweden that is STIM and SAMI.

One computer is enough to begin with. It then runs both the engine and the app.

## Install

Everything is on the [download page](https://github.com/fa1k3n/ovdj/releases/tag/nightly). These are test builds, made at night from the newest version.

### On Fedora

Take the files for your Fedora release. `fc45` in the name is Fedora 45.

```
sudo dnf install ./ovdj-*.fc45.x86_64.rpm
systemctl --user enable --now ovdj-engine
loginctl enable-linger
```

The second line starts the engine. The third keeps the music playing when you log out, and starts the engine when the computer starts. Then open **OV DJ Desktop** in the app menu.

### On Windows

1. Run `ovdj-…-windows-x64.exe`. Windows warns, as the program is not signed. Press **More info** and **Run anyway**.
2. Choose **Both, on this computer**. If the engine runs on another computer, choose only OV DJ Desktop.
3. Start **OV DJ Desktop** from the Start menu. The engine is an icon by the clock. Its menu opens the web screen, the setup and the log.

The engine on Windows is new and little tried. Try it well before a game.

## Your songs

The engine plays the songs in your music folder: `Music`, or what it is called in your language on Fedora, such as `Musik` in Swedish. If the songs are somewhere else, write that folder in [the setup file](/en/manual/default-toml/). A new song shows in the app within some seconds.

Folders help. The tour and the web screen know these:

| Folder | For |
|---|---|
| `goals` | goal songs |
| `pause` | break music |
| `sfx` | short sounds, such as a horn |

## The first-time tour

The first time, a short tour opens after the splash. It shows you round, helps you to put songs on the shortcuts and can fill the rest from your folders. **Skip** closes it. You find it again in **Setup › Look › Show the tour again**.

{% include shot.html f="splash" alt="The splash: a puck, a skate and a bandy ball go round the record" %}

## Play your first song

1. Open **Media** and click the lane **Home goal** in the column **LANES**.
2. Click a song and press <kbd>E</kbd>. It is added.
3. Open **In-game** and press **Home goal**. It plays. Press it again, and it fades out.

The language follows the computer. To choose yourself: **Setup › Look › Language**.

---
title: Troubleshooting
description: No sound, no connection, a missing song? What to do.
other: /manual/felsokning/
---
## In the middle of a game

| What you see | What to do |
|---|---|
| No sound | Is a **blue frame** round the screen? Press the headphones button. Is there a **red dot** at Mixer? Something is muted. Is the amplifier on? |
| "Sound lost on …" | Put the sound card's cable back, or press **Switch to standby**. |
| **Offline — reconnecting…** | The music goes on. Use another device, or go to the computer with OV DJ Engine. The app connects again by itself. |
| "Not delivered · press again" | The press did not arrive. Press again. It never plays late by itself. |
| The wrong song | **Stop now**, and then the right shortcut. |
| **MISSING** | The file is gone from the music folder. Press another shortcut. |
| The music stays low | **Announce** is on. Press it. |

After a restart of the computer, the songs, the shortcuts and the score are there. Nothing plays by itself: press a shortcut.

## Before the game

**The app does not find OV DJ Engine.** Is Engine running? On Fedora: `systemctl --user status ovdj-engine`. On Windows: is its icon by the clock? Is the address right in **Setup › Server**?

**OV DJ Engine does not start.** Most often a word in `default.toml` is wrong. The log says which line:

```
journalctl --user -u ovdj-engine -n 30
```

On Windows: **Show the log (and the PIN)** in the menu of the icon. Correct the file and start OV DJ Engine again, as it does not do so itself after such a mistake. On Fedora: `systemctl --user restart ovdj-engine`. On Windows, choose **Restart, with the setup as it is now**.

**A phone cannot open the page.** Is it on the same network, and not on mobile data? Is `address = "0.0.0.0"` in the setup file? Is the firewall open? See [Phones and other computers](/en/manual/phones/).

**The PIN is wrong.** It changes every five minutes and after each pairing. Look at the newest one.

**A song does not show in Media.** Is it in the folder that `media` names, or in your music folder without a setup file? MP3, FLAC, WAV, Ogg, Opus and M4A show. A big folder takes a while the first time.

**The Stream Deck stays dark.** Quit Elgato's app and Companion. Is **Stream Deck** switched on in Setup? Take the cable out and put it back.

**The headphones button is not there.** The headphones are not in the setup file. See [Headphones](/en/manual/default-toml/#headphones).

**The songs are not equally loud.** Switch on **Equally loud songs** in **Setup › Sound**. It counts from the next song.

**It crackles.** If `buffer` is in the setup file, take it away or use a higher number.

**Spotify does not play.** See [Spotify](/en/manual/spotify/). It does not play from Windows yet. On a Raspberry Pi it needs a module from Google.

## Tell us

Write an issue on [GitHub](https://github.com/fa1k3n/ovdj/issues): what you did, what you saw and what you expected. Leave out players' names.

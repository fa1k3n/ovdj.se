---
title: Mixer and headphones
description: The faders of the Mixer, and how to listen in the headphones before the arena hears it.
other: /manual/mixer/
---
## The Mixer

{% include shot.html f="mixer" alt="The Mixer: a fader for Music, one for Effects, and Master" %}

There is a fader for each bus and one for everything, **Master**. At 100 % a fader changes nothing; drag it down, and it is quieter. The meter beside it shows what is heard.

- **Mute** silences a bus. Its song plays on, unheard. A red dot at **Mixer** in the menu reminds you.
- **PFL** lets you hear the bus in the headphones, also when it is muted.
- **Open in its own window** puts the mixer on another screen.

Leave the faders at 100 % at a normal game. Set the level on the amplifier, and use **Equally loud songs** and the level of each song in **Media** for the rest.

## The headphones

With headphones you can hear a song before the arena does. They need an output of their own, which the arena does not use. Add it to [the setup file](/en/manual/default-toml/#headphones).

{% include shot.html f="headphones" alt="Headphones only: the screen is tinted blue, and the song is heard only by you" %}

Press the round headphones button at the top. The screen turns blue and says **HEADPHONES ONLY**. Whatever you play now, only you hear. The arena plays on as before. Press the button again to go back.

- The button beside it has two sliders: your **Volume**, and how much of the **Arena** you hear as well.
- The small headphones on a lane in the **Set list** let you follow what that lane plays.
- With headphones set up, songs you play in **Media** are heard only there.

> Look for the blue frame before you press a goal song. If it is there, the arena hears nothing.

## If the sound is lost

If the sound card's cable comes out, a red bar says so on every screen. If the setup file has a standby output, the bar has a button that moves the music there. In **Setup › Sound** you can choose that it moves by itself.

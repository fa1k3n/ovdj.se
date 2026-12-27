---
title: The setup file, default.toml
description: "The venue's setup file: the music folder, the loudspeakers, the headphones and who gets in."
other: /manual/default-toml/
---
What belongs to the venue is in one text file on the computer with OV DJ Engine: where the songs are, which loudspeakers to use, and who gets in. Without it OV DJ Engine plays your music folder to the computer's own sound output, and lets only that computer in.

| | The file |
|---|---|
| Fedora | `~/.config/ovdj/default.toml`. Copy `/usr/share/ovdj/default.toml` to begin. |
| Windows | **Change the setup…** in the menu of the OV DJ Engine icon by the clock |

OV DJ Engine reads the file only when it starts. After a change:

- Fedora: `systemctl --user restart ovdj-engine`. The music stops.
- Windows: **Restart, with the setup as it is now** in the same menu.

If a word is wrong, OV DJ Engine does not start, and its log says which line.

## An example

```toml
[paths]
media = "/home/YOU/arena-music"

[ovcp]
address = "0.0.0.0"        # let phones and other computers in

[[channel]]                # a bus
id = 1
name = "Music"
output = "default"

[[channel]]
id = 2
name = "Effects"
output = "default"

[ovr]
district = 15              # the games to choose from: 15 is Stockholm
```

Always write `media`: with a setup file, OV DJ Engine does not look for a music folder by itself. Do not put OV DJ Engine's own data folder inside the music folder.

## Choose the loudspeakers

This lists the computer's sound outputs:

```
ovdj-engine --list-outputs
```

Write the first word of the right line as `output`. It stays the same after a restart.

A standby, if the first one is lost:

```toml
outputs = [
  { name = "THE-ARENA-SOUND-CARD" },
  { name = "default", muted = true },
]
```

If the amplifier has only one cable, add `mono = true`, so that you hear both sides of each song.

## Headphones

They need an output that no channel has:

```toml
[pfl]
outputs = [{ name = "THE-HEADPHONES" }]
```

If you sit at another computer than the one with OV DJ Engine, write `{ network = "desks" }` instead. Then switch on **On this computer** in **Setup › Sound** there.

## More

| Part | For |
|---|---|
| `[sound]` `buffer = 512` | Quicker from the press to the sound. Try a whole evening first: if it crackles, use a higher number. |
| `[notice]` | A message to your phone when something goes wrong, through [ntfy](https://ntfy.sh) |
| `[mcp]` | Lets a language model help to plan. It cannot play or stop anything. Off from the start. |

Every setting is explained in [the example file](https://github.com/fa1k3n/ovdj/blob/main/ovcp/default.example.toml).

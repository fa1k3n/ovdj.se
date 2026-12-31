---
title: Automation & Alerts
description: "What OV DJ can do by itself: the scripts that come with it, and how to write one of your own."
other: /manual/automation/
---
{% include shot.html f="automation" alt="Automation & Alerts: a list of automations, and the settings of the goal song with players' own songs" %}

An automation does something by itself when something happens. Press **+ Add**, **Choose** a script, fill in the lanes and the times, and press **Add it**. A switch turns it on and off. **What they did** shows what it has done and when.

What you do yourself always counts: press another shortcut or stop the music, and the automation gives way.

## The scripts that come with it

| Script | What it does | Needs |
|---|---|---|
| **Hand over when a song ends** | One lane takes over when another's song is done. The same as **Goes over to** in the Set list. | |
| **Goal song at a goal** | Plays the scoring team's lane when OVR reports a goal. Players can have songs of their own. | OVR, or your press |
| **Intermission music when a period ends** | Your lane takes over when the period ends. | OVR, or the period by hand |
| **Countdown to the start** | Counts down to the entrance and the start. It can start the entrance music on time and be silent at the start. | A start time |
| **One minute left of a period** | An alert, so that the announcer can say it. | A clock that goes |
| **A penalty ends** | An alert some seconds before the player is back. | OVR |
| **The intermission ends** | An alert some minutes before the next period. | OVR, or the period by hand |
| **An alert of your own** | Your own words at a time of the day or in a period, such as the raffle. | |

### A goal song for each player

Add **Goal song at a goal**. Write a player's number, press **Choose a song…** and pick one. With OVR, that song plays when that player scores. Without OVR, a press of the goal shortcut asks **who scored?**: type the number, or wait a second for the team's song. Press twice for the team's song at once.

## Alerts

An alert is a bar on every device with a few words, often with a countdown. Press it to close it on your device. The arena never hears an alert. A Stream Deck can have a key for them, and you can have a soft chime in the headphones.

## Write a script of your own

A script is a small text file in the language [Lua](https://www.lua.org). Save it in this folder on the computer with OV DJ Engine, and it shows under **+ Add** within some seconds:

- Fedora: `~/.config/ovdj/scripts`
- Windows: the page **Automation & Alerts** shows the folder under the scripts

If something is wrong with the file, the list says what in red. Scripts are changed only on that computer, never from another device.

This one plays a lane, for example the crowd, a few seconds after a goal:

```lua
return {
  name = "Cheer after a goal",
  line = "{lane}, {wait} s after",
  params = {
    side = { type = "choice", of = { "home", "away" }, default = "home", order = 1 },
    lane = { type = "lane", label = "Lane", order = 2 },
    wait = { type = "seconds", label = "Wait", default = 5, max = 30, order = 3 },
  },
  run = function(p)
    ovdj.on("goal", function(e)
      if e.side == p.side then
        ovdj.after(p.wait * 1000, function() ovdj.play(p.lane) end)
      end
    end)
  end,
}
```

- `params` are the fields that you fill in on the page.
- `ovdj.on` waits for something to happen: `goal`, `penalty`, `period_start`, `period_end`, `song_start`, `song_ending`, `song_end`, `pressed`, `clock`, `time` and some more.
- `ovdj.after` does something later. The time is in thousandths of a second.
- `ovdj.play`, `ovdj.stop`, `ovdj.fade`, `ovdj.handover` and `ovdj.alert` do things.

The easiest way to begin: press **Show the script** on one that comes with the program, save its text under another name and change it. The full list is in [the README of OV DJ Engine](https://github.com/fa1k3n/ovdj/blob/main/ovcp/README.md#automation-335).

> Take care that two scripts do not answer each other. If one starts a lane because another lane stopped, and a second script does the opposite, they can go on for ever. Try a new script before a game, not during one.

A script cannot reach files, the internet or other programs. One that fails is switched off, and the music goes on.

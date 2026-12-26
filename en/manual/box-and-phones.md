---
title: The box and the phones
description: Use OV DJ from phones, tablets and other computers, pair them, and make a portable box.
other: /manual/lada-och-telefoner/
---
The box is the computer that is connected to the loudspeakers and runs **OV DJ Engine**. Everything else is a screen for it. If a screen loses its connection, the box plays on.

## Let other screens in

From the start only the box's own computer gets in. To let others in, write this in [the setup file](/en/manual/default-toml/) and restart the engine:

```toml
[ovcp]
address = "0.0.0.0"
```

If they still cannot reach the box, open its firewall. On Fedora:

```
sudo firewall-cmd --permanent --add-port=5270-5271/tcp
sudo firewall-cmd --reload
```

On Windows, allow OV DJ Engine on private networks when Windows asks.

Use a network of your own with a password, not the audience's Wi-Fi.

## A phone or a tablet

{% include shot.html f="tablet" alt="OV DJ Web on a tablet" %}

1. Join the same network as the box.
2. Open `http://BOX-ADDRESS:5271/` in the browser. `hostname -I` on Fedora and `ipconfig` on Windows show the address.
3. Write the PIN, and a name for the screen.

Put it on the home screen to have it as an app: **Share › Add to Home Screen** in Safari, **Install** in Chrome. Set the phone so that the screen does not go dark.

## Another computer

Write the box's address in **Setup › Server** in OV DJ Desktop, press **Connect** and write the PIN.

## Pairing

Each screen is paired once. The PIN is on a screen that is already in: **Setup › Server › Pair another screen** in OV DJ Desktop, or **⋯ › Pair another screen** on a phone. It is also in the engine's log. A new PIN comes every five minutes and after each pairing.

**View only** is for a screen that shows and cannot change anything. **Forget this computer**, or **Forget this screen**, takes a pairing away.

## If the box goes away

In **Setup › Sound**, under **If the box is gone**, you can choose a few songs on the app's own computer. If the box is gone for some seconds, the app offers to play them there. For the arena to hear them, that computer must be connected to the loudspeakers.

## A portable box

A Raspberry Pi 4 with a USB sound card can be a small box with its own Wi-Fi, to take along or to lend. Join the network **OV DJ**, open `http://ovdj.local` and press **Home goal**. No PIN is needed on the kit's own network. How to make one is in [the kit's guide](https://github.com/fa1k3n/ovdj/blob/main/packaging/kit/GUIDE.md). It is new: try it at home first.

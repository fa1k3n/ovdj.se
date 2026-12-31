---
title: Phones and other computers
description: Use OV DJ from phones, tablets and other computers, pair them, and take OV DJ Engine along on a Raspberry Pi.
other: /manual/telefoner/
redirect_from: /en/manual/box-and-phones/
---
One computer plays the music. It is connected to the loudspeakers and runs **OV DJ Engine**. Everything else is a device that controls it: a phone, a tablet or a computer. If a device loses its connection, the music goes on.

## Let other devices in

From the start you can only control it from the computer with OV DJ Engine. To let others in, write this in its [setup file](/en/manual/default-toml/) and restart OV DJ Engine:

```toml
[ovcp]
address = "0.0.0.0"
```

If they still cannot get in, open the firewall on the computer with OV DJ Engine. On Fedora:

```
sudo firewall-cmd --permanent --add-port=5270-5271/tcp
sudo firewall-cmd --reload
```

On Windows, allow OV DJ Engine on private networks when Windows asks.

Use a network of your own with a password, not the audience's Wi-Fi.

## A phone or a tablet

{% include shot.html f="tablet" alt="OV DJ Web on a tablet" %}

1. Join the same network as the computer with OV DJ Engine.
2. Open `http://THE-ADDRESS:5271/` in the browser. You get the address on the computer with OV DJ Engine, with `hostname -I` on Fedora and `ipconfig` on Windows.
3. Write the PIN, and a name for the device.

Put it on the home screen to have it as an app: **Share › Add to Home Screen** in Safari, **Install** in Chrome. Set the phone so that the screen does not go dark.

## Another computer

Write the address of the computer with OV DJ Engine in **Setup › Server** in OV DJ Desktop, press **Connect** and write the PIN.

## Pairing

Each device is paired once. The PIN is on a device that is already in: **Setup › Server › Pair another device** in OV DJ Desktop, or **⋯ › Pair another device** on a phone. It is also in the log of OV DJ Engine. A new PIN comes every five minutes and after each pairing.

**View only** is for a device that shows and cannot change anything. **Forget this computer**, or **Forget this device**, takes a pairing away.

## If OV DJ Engine stops answering

You can keep a few songs in reserve on the computer with OV DJ Desktop. Choose them in **Setup › Sound**. If OV DJ Engine does not answer for some seconds, the app offers to play them there. For the arena to hear them, the reserve must be connected to the loudspeakers.

## OV DJ Engine to take along

A Raspberry Pi 4 with a USB sound card can be a small OV DJ Engine with its own Wi-Fi, to take along or to lend. Join the network **OV DJ**, open `http://ovdj.local` and press **Home goal**. No PIN is needed on that network. How to make one is in [the kit's guide](https://github.com/fa1k3n/ovdj/blob/main/packaging/kit/GUIDE.md). It is new: try it at home first.

---
title: Spotify and its rules
description: What Spotify may be used for in OV DJ, and how to log in.
other: /manual/spotify/
---
> Spotify is for private listening. Use your own files at games.

[Spotify's rules](https://developer.spotify.com/policy) say, in short:

- It is for personal use. It has no licence for playing in public, such as in an arena. The arena's own licences do not change Spotify's rules.
- Its songs may not be mixed with other sound, and a crossfade is such a mix.
- Its songs may not be analysed, so OV DJ does not measure their tempo or loudness.

Spotify can shut off an account or an app that breaks the rules, also in the middle of a game.

## What it is good for

Listening at home, finding songs and planning. Then get the songs as files for the game.

## Log in

You need Spotify Premium, and Firefox on the computer with OV DJ Engine. It should be a PC with Fedora: Spotify does not play from Windows yet. A Raspberry Pi needs Chromium instead, and a module from Google that **Setup › Spotify** fetches when you say yes.

1. Make an app of your own at [developer.spotify.com](https://developer.spotify.com) with the redirect URI `http://127.0.0.1:8898/login`.
2. Stop OV DJ Engine and give it the app's Client ID once. Press <kbd>Ctrl+C</kbd> when it has started, and start Engine again:

   ```
   systemctl --user stop ovdj-engine
   ovdj-engine --spotify-client-id YOUR-CLIENT-ID
   systemctl --user start ovdj-engine
   ```

3. In **Setup › Spotify**, read the rules and press **I understand, log in**.

Then paste a link to a song or a playlist in the search field in **Media**.

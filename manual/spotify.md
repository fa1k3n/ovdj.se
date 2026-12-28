---
title: Spotify och dess regler
description: Vad Spotify får användas till i OV DJ, och hur du loggar in.
other: /en/manual/spotify/
---
> Spotify är för privat lyssning. Använd dina egna filer på matcher.

[Spotifys regler](https://developer.spotify.com/policy) säger i korthet:

- Det är för personligt bruk. Det finns ingen licens för att spela offentligt, till exempel i en arena. Arenans egna licenser ändrar inte Spotifys regler.
- Låtarna får inte mixas med annat ljud, och en övertoning är en sådan mix.
- Låtarna får inte analyseras, så OV DJ mäter varken deras tempo eller ljudstyrka.

Spotify kan stänga av ett konto eller en app som bryter mot reglerna, också mitt i en match.

## Vad det är bra till

Att lyssna hemma, hitta låtar och planera. Skaffa sedan låtarna som filer till matchen.

## Logga in

Du behöver Spotify Premium, och Firefox på datorn med OV DJ Engine. Det ska vara en PC med Fedora: Spotify spelas inte från Windows än. På en Raspberry Pi behövs Chromium i stället, och en modul från Google som **Ställ in › Spotify** hämtar när du säger ja.

1. Gör en egen app på [developer.spotify.com](https://developer.spotify.com) med adressen (redirect URI) `http://127.0.0.1:8898/login`.
2. Stoppa OV DJ Engine och ge det appens Client ID en gång. Tryck på <kbd>Ctrl+C</kbd> när det har startat, och starta Engine igen:

   ```
   systemctl --user stop ovdj-engine
   ovdj-engine --spotify-client-id DITT-CLIENT-ID
   systemctl --user start ovdj-engine
   ```

3. I **Ställ in › Spotify**, läs reglerna och tryck på **Jag förstår, logga in**.

Klistra sedan in en länk till en låt eller en spellista i sökfältet i **Media**.

---
title: Felsökning
description: Inget ljud, ingen förbindelse, en låt som saknas? Så gör du.
other: /en/manual/troubleshooting/
---
## Mitt i en match

| Det du ser | Gör så här |
|---|---|
| Inget ljud | Är det en **blå ram** runt skärmen? Tryck på hörlursknappen. Är det en **röd prick** vid Mixer? Något är tystat. Är förstärkaren på? |
| "Ljudet försvann på …" | Sätt tillbaka ljudkortets kabel, eller tryck på **Byt till reserven**. |
| **Ingen kontakt** | Musiken fortsätter. Använd en annan enhet, eller gå till datorn med OV DJ Engine. Appen ansluter igen av sig själv. |
| "Kom inte fram · tryck igen" | Trycket kom inte fram. Tryck igen. Det spelas aldrig för sent av sig självt. |
| Fel låt | **Stoppa nu**, och sedan rätt genväg. |
| **SAKNAS** | Filen är borta från musikmappen. Tryck på en annan genväg. |
| Musiken är fortfarande låg | **Speaker** är på. Tryck på den. |

Efter en omstart av datorn finns låtarna, genvägarna och ställningen kvar. Inget spelas av sig självt: tryck på en genväg.

## Före matchen

**Appen hittar inte OV DJ Engine.** Är Engine igång? På Fedora: `systemctl --user status ovdj-engine`. På Windows: finns ikonen vid klockan? Är adressen rätt i **Ställ in › Server**?

**OV DJ Engine startar inte.** Oftast är ett ord i `default.toml` fel. Loggen säger vilken rad:

```
journalctl --user -u ovdj-engine -n 30
```

På Windows: **Show the log (and the PIN)** i ikonens meny. Rätta filen och starta OV DJ Engine igen, för det sker inte av sig självt efter ett sådant fel. På Fedora: `systemctl --user restart ovdj-engine`. På Windows väljer du **Restart, with the setup as it is now**.

**En telefon kan inte öppna sidan.** Är den på samma nät, och inte på mobildata? Står det `address = "0.0.0.0"` i inställningsfilen? Är brandväggen öppen? Se [Telefoner och fler datorer](/manual/telefoner/).

**PIN-koden är fel.** Den byts var femte minut och efter varje ihopparning. Titta på den senaste.

**En låt syns inte i Media.** Ligger den i mappen som `media` säger, eller i din musikmapp utan inställningsfil? MP3, FLAC, WAV, Ogg, Opus och M4A syns. En stor mapp tar en stund första gången.

**Stream Deck är mörkt.** Avsluta Elgatos app och Companion. Är **Stream Deck** på i Ställ in? Dra ur kabeln och sätt i den igen.

**Hörlursknappen finns inte.** Hörlurarna står inte i inställningsfilen. Se [Hörlurar](/manual/default-toml/#hörlurar).

**Låtarna är inte lika starka.** Slå på **Lika starka låtar** i **Ställ in › Ljud**. Det gäller från nästa låt.

**Det knastrar.** Står `buffer` i inställningsfilen, ta bort den eller skriv en högre siffra.

**Spotify spelar inte.** Se [Spotify](/manual/spotify/). Det spelas inte från Windows än. På en Raspberry Pi behöver det en modul från Google.

## Berätta för oss

Skriv ett ärende på [GitHub](https://github.com/fa1k3n/ovdj/issues): vad du gjorde, vad du såg och vad du väntade dig. Lämna bort spelares namn.

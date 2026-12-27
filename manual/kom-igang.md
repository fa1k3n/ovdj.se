---
title: Kom igång
description: Installera OV DJ, ta rundturen och spela din första låt.
other: /en/manual/getting-started/
---
## Det här behövs

- En dator till OV DJ Engine, som spelar musiken, med Fedora Linux eller Windows 10 eller 11. En Raspberry Pi 4 går också: se [OV DJ Engine att ta med](/manual/telefoner/#ov-dj-engine-att-ta-med).
- En kabel från den till arenans ljudanläggning. Ett USB-ljudkort låter bättre än de flesta hörlursuttag.
- Egna låtar som filer. MP3, FLAC, WAV, Ogg, Opus och M4A går att spela.
- De licenser arenan behöver för att spela musik offentligt, från STIM och SAMI.

En dator räcker till att börja med. Då har den både OV DJ Engine och OV DJ Desktop.

## Installera

Allt finns på [hämtningssidan](https://github.com/fa1k3n/ovdj/releases/tag/nightly). Det är testversioner, som byggs på natten av det senaste.

### På Fedora

Ta filerna för din version av Fedora. `fc45` i namnet är Fedora 45.

```
sudo dnf install ./ovdj-*.fc45.x86_64.rpm
systemctl --user enable --now ovdj-engine
loginctl enable-linger
```

Den andra raden startar OV DJ Engine. Den tredje gör att musiken fortsätter när du loggar ut, och att Engine startar med datorn. Öppna sedan **OV DJ Desktop** i programmenyn.

### På Windows

1. Kör `ovdj-…-windows-x64.exe`. Windows varnar, eftersom programmet inte är signerat. Tryck på **Mer information** och **Kör ändå**.
2. Välj att installera båda på den här datorn. Går OV DJ Engine på en annan dator väljer du bara OV DJ Desktop.
3. Starta **OV DJ Desktop** från Startmenyn. OV DJ Engine är en ikon vid klockan. Dess meny öppnar webbskärmen, inställningarna och loggen.

OV DJ Engine på Windows är nytt och lite provat. Prova det ordentligt före en match.

## Dina låtar

OV DJ Engine spelar låtarna i din musikmapp: `Musik` på ett svenskt Fedora, annars oftast `Music`. Ligger låtarna någon annanstans skriver du mappens namn i [inställningsfilen](/manual/default-toml/). En ny låt syns i appen inom några sekunder.

Mappar hjälper. Rundturen och webbskärmen känner till de här:

| Mapp | För |
|---|---|
| `goals` | mållåtar |
| `pause` | pausmusik |
| `sfx` | korta ljud, till exempel en tuta |

## Rundturen

Första gången öppnas en kort rundtur. Den visar runt, hjälper dig att lägga låtar på genvägarna och kan fylla resten från dina mappar. **Hoppa över** stänger den. Du hittar den igen i **Ställ in › Utseende › Visa rundturen igen**.

{% include shot.html f="splash" alt="Startbilden: en puck, en skridsko och en bandyboll far runt skivan" %}

## Spela din första låt

1. Öppna **Media** och klicka på spåret **Home goal** i kolumnen **SPÅR**.
2. Klicka på en låt och tryck på <kbd>E</kbd>. Den läggs till.
3. Öppna **Match** och tryck på **Home goal**. Låten spelas. Tryck igen, så tonar den ut.

Språket följer datorn. Vill du välja själv: **Ställ in › Utseende › Språk**.

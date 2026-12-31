---
title: Telefoner och fler datorer
description: Använd OV DJ från telefoner, surfplattor och andra datorer, para ihop dem, och ta med OV DJ Engine på en Raspberry Pi.
other: /en/manual/phones/
redirect_from: /manual/lada-och-telefoner/
---
En dator spelar musiken. Den är kopplad till högtalarna och kör **OV DJ Engine**. Allt annat är enheter som styr den: telefoner, surfplattor och datorer. Om en enhet tappar förbindelsen fortsätter musiken.

## Släpp in andra enheter

Från början går det bara att styra från datorn med OV DJ Engine. För att släppa in andra skriver du det här i dess [inställningsfil](/manual/default-toml/) och startar om OV DJ Engine:

```toml
[ovcp]
address = "0.0.0.0"
```

Kommer de ändå inte in, öppna brandväggen på datorn med OV DJ Engine. På Fedora:

```
sudo firewall-cmd --permanent --add-port=5270-5271/tcp
sudo firewall-cmd --reload
```

På Windows tillåter du OV DJ Engine på privata nätverk när Windows frågar.

Använd ett eget nät med lösenord, inte publikens wifi.

## En telefon eller surfplatta

{% include shot.html f="tablet" alt="OV DJ Web på en surfplatta" %}

1. Anslut till samma nät som datorn med OV DJ Engine.
2. Öppna `http://ADRESSEN:5271/` i webbläsaren. Adressen får du på datorn med OV DJ Engine, med `hostname -I` på Fedora och `ipconfig` på Windows.
3. Skriv PIN-koden och ett namn på enheten.

Lägg den på hemskärmen för att ha den som app: **Dela › Lägg till på hemskärmen** i Safari, **Installera** i Chrome. Ställ in telefonen så att skärmen inte släcks.

## En annan dator

Skriv adressen till datorn med OV DJ Engine i **Ställ in › Server** i OV DJ Desktop, tryck på **Anslut** och skriv PIN-koden.

## Para ihop

Varje enhet paras ihop en gång. PIN-koden finns på en enhet som redan är inne: **Ställ in › Server › Para ihop en enhet till** i OV DJ Desktop, eller **⋯ › Parkoppla en enhet till** på en telefon. Den finns också i loggen för OV DJ Engine. En ny PIN-kod kommer var femte minut och efter varje ihopparning.

**Bara titta** är för en enhet som visar men inte kan ändra något. **Glöm den här datorn**, eller **Glöm den här enheten**, tar bort en ihopparning.

## Om OV DJ Engine slutar svara

Du kan ha några låtar i reserv på datorn med OV DJ Desktop. Välj dem i **Ställ in › Ljud**. Svarar inte OV DJ Engine på några sekunder erbjuder appen att spela dem där. För att arenan ska höra dem måste reservdatorn vara kopplad till högtalarna.

## OV DJ Engine att ta med

En Raspberry Pi 4 med ett USB-ljudkort kan bli en egen liten OV DJ Engine med eget wifi, att ta med eller låna ut. Anslut till nätet **OV DJ**, öppna `http://ovdj.local` och tryck på **Home goal**. På det nätet behövs ingen PIN-kod. Hur du gör en står i [guiden](https://github.com/fa1k3n/ovdj/blob/main/packaging/kit/GUIDE.md), på engelska. Den är ny: prova den hemma först.

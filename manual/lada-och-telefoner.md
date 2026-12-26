---
title: Lådan och telefonerna
description: Använd OV DJ från telefoner, surfplattor och andra datorer, para ihop dem, och gör en bärbar låda.
other: /en/manual/box-and-phones/
---
Lådan är datorn som är kopplad till högtalarna och kör **OV DJ Engine**. Allt annat är skärmar till den. Om en skärm tappar förbindelsen spelar lådan vidare.

## Släpp in andra skärmar

Från början kommer bara lådans egen dator in. För att släppa in andra skriver du det här i [inställningsfilen](/manual/default-toml/) och startar om motorn:

```toml
[ovcp]
address = "0.0.0.0"
```

Når de ändå inte lådan, öppna dess brandvägg. På Fedora:

```
sudo firewall-cmd --permanent --add-port=5270-5271/tcp
sudo firewall-cmd --reload
```

På Windows tillåter du OV DJ Engine på privata nätverk när Windows frågar.

Använd ett eget nät med lösenord, inte publikens wifi.

## En telefon eller surfplatta

{% include shot.html f="tablet" alt="OV DJ Web på en surfplatta" %}

1. Anslut till samma nät som lådan.
2. Öppna `http://LÅDANS-ADRESS:5271/` i webbläsaren. `hostname -I` på Fedora och `ipconfig` på Windows visar adressen.
3. Skriv PIN-koden och ett namn på skärmen.

Lägg den på hemskärmen för att ha den som app: **Dela › Lägg till på hemskärmen** i Safari, **Installera** i Chrome. Ställ in telefonen så att skärmen inte släcks.

## En annan dator

Skriv lådans adress i **Ställ in › Server** i OV DJ Desktop, tryck på **Anslut** och skriv PIN-koden.

## Para ihop

Varje skärm paras ihop en gång. PIN-koden finns på en skärm som redan är inne: **Ställ in › Server › Para ihop en skärm till** i OV DJ Desktop, eller **⋯ › Parkoppla en skärm till** på en telefon. Den finns också i motorns logg. En ny PIN-kod kommer var femte minut och efter varje ihopparning.

**Bara titta** är för en skärm som visar men inte kan ändra något. **Glöm den här datorn**, eller **Glöm den här skärmen**, tar bort en ihopparning.

## Om lådan är borta

I **Ställ in › Ljud**, under **Om lådan är borta**, kan du välja några låtar på appens egen dator. Är lådan borta i några sekunder erbjuder appen att spela dem där. För att arenan ska höra dem måste den datorn vara kopplad till högtalarna.

## En bärbar låda

En Raspberry Pi 4 med ett USB-ljudkort kan bli en liten låda med eget wifi, att ta med eller låna ut. Anslut till nätet **OV DJ**, öppna `http://ovdj.local` och tryck på **Home goal**. På lådans eget nät behövs ingen PIN-kod. Hur du gör en står i [guiden](https://github.com/fa1k3n/ovdj/blob/main/packaging/kit/GUIDE.md), på engelska. Den är ny: prova den hemma först.

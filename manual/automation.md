---
title: Automation & larm
description: "Det OV DJ kan göra av sig självt: skripten som följer med, och hur du skriver ett eget."
other: /en/manual/automation/
---
{% include shot.html f="automation" alt="Automation & larm: en lista med automationer, och inställningarna för mållåten med spelarnas egna låtar" %}

En automation gör något av sig själv när något händer. Tryck på **+ Lägg till**, **Välj** ett skript, fyll i spåren och tiderna och tryck på **Lägg till**. En knapp slår på och av den. **Vad de gjorde** visar vad den har gjort och när.

Det du gör själv gäller alltid: tryck på en annan genväg eller stoppa musiken, så ger automationen sig.

## Skripten som följer med

| Skript | Vad det gör | Behöver |
|---|---|---|
| **Lämna över när en låt tar slut** | Ett spår tar över när ett annats låt är slut. Samma som **Går över till** i låtlistan. | |
| **Mållåt vid mål** | Spelar spåret för laget som gjorde mål när OVR rapporterar det. Spelare kan ha egna låtar. | OVR, eller ditt tryck |
| **Pausmusik när en period tar slut** | Ditt spår tar över när perioden är slut. | OVR, eller perioden för hand |
| **Nedräkning till start** | Räknar ner till intåget och starten. Kan starta intågsmusiken i rätt tid och ha tyst vid start. | En starttid |
| **En minut kvar av en period** | Ett larm, så att speakern kan säga det. | En klocka som går |
| **En utvisning tar slut** | Ett larm några sekunder innan spelaren är tillbaka. | OVR |
| **Pausen tar slut** | Ett larm några minuter före nästa period. | OVR, eller perioden för hand |
| **Ett eget larm** | Dina egna ord vid ett klockslag eller i en period, till exempel lotteriet. | |

### En mållåt för varje spelare

Lägg till **Mållåt vid mål**. Skriv en spelares nummer, tryck på **Välj en låt…** och välj en. Med OVR spelas den låten när spelaren gör mål. Utan OVR frågar målgenvägen **vem gjorde målet?**: skriv numret, eller vänta en sekund så spelas lagets låt. Tryck två gånger för lagets låt genast.

## Larm

Ett larm är en list på alla enheter med några ord, ofta med en nedräkning. Tryck på den för att stänga den på din enhet. Arenan hör aldrig ett larm. Stream Deck kan ha en knapp för dem, och du kan få en mjuk signal i hörlurarna.

## Skriv ett eget skript

Ett skript är en liten textfil i språket [Lua](https://www.lua.org). Spara den i den här mappen på datorn med OV DJ Engine, så syns den under **+ Lägg till** inom några sekunder:

- Fedora: `~/.config/ovdj/scripts`
- Windows: sidan **Automation & larm** visar mappen under skripten

Är något fel i filen säger listan vad, i rött. Skript ändras bara på den datorn, aldrig från en annan enhet.

Det här spelar ett spår, till exempel publiken, några sekunder efter ett mål:

```lua
return {
  name = "Jubel efter mål",
  line = "{lane}, {wait} s efter",
  params = {
    side = { type = "choice", of = { "home", "away" }, labels = { home = "Hemma", away = "Borta" }, label = "Lag", default = "home", order = 1 },
    lane = { type = "lane", label = "Spår", order = 2 },
    wait = { type = "seconds", label = "Vänta", default = 5, max = 30, order = 3 },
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

- `params` är fälten som du fyller i på sidan.
- `ovdj.on` väntar på att något ska hända: `goal`, `penalty`, `period_start`, `period_end`, `song_start`, `song_ending`, `song_end`, `pressed`, `clock`, `time` och några till.
- `ovdj.after` gör något senare. Tiden är i tusendels sekunder.
- `ovdj.play`, `ovdj.stop`, `ovdj.fade`, `ovdj.handover` och `ovdj.alert` gör saker.

Det enklaste sättet att börja: tryck på **Visa skriptet** på ett som följer med, spara dess text under ett annat namn och ändra den. Hela listan finns i [README för OV DJ Engine](https://github.com/fa1k3n/ovdj/blob/main/ovcp/README.md#automation-335), på engelska.

> Se till att två skript inte svarar på varandra. Om ett startar ett spår för att ett annat stannade, och ett annat skript gör tvärtom, kan de hålla på för evigt. Prova ett nytt skript före en match, inte under en.

Ett skript kommer inte åt filer, internet eller andra program. Ett som går fel stängs av, och musiken fortsätter.

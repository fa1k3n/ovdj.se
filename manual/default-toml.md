---
title: Inställningsfilen, default.toml
description: "Arenans inställningsfil: musikmappen, högtalarna, hörlurarna och vem som kommer in."
other: /en/manual/default-toml/
---
Det som hör till arenan står i en enda textfil på datorn med OV DJ Engine: var låtarna finns, vilka högtalare som används och vem som kommer in. Utan den spelar OV DJ Engine din musikmapp på datorns egen ljudutgång, och släpper bara in den datorn.

| | Filen |
|---|---|
| Fedora | `~/.config/ovdj/default.toml`. Kopiera `/usr/share/ovdj/default.toml` till att börja med. |
| Windows | **Change the setup…** i menyn på ikonen för OV DJ Engine vid klockan |

OV DJ Engine läser filen bara när den startar. Efter en ändring:

- Fedora: `systemctl --user restart ovdj-engine`. Musiken stannar.
- Windows: **Restart, with the setup as it is now** i samma meny.

Är ett ord fel startar OV DJ Engine inte, och loggen säger vilken rad det är.

## Ett exempel

```toml
[paths]
media = "/home/DU/Musik"

[ovcp]
address = "0.0.0.0"        # släpp in telefoner och andra datorer

[[channel]]                # en buss
id = 1
name = "Musik"
output = "default"

[[channel]]
id = 2
name = "Effekter"
output = "default"

[ovr]
district = 15              # matcherna att välja bland: 15 är Stockholm
```

Skriv alltid `media`: med en inställningsfil letar OV DJ Engine inte efter någon musikmapp själv. Lägg inte datamappen för OV DJ Engine i musikmappen.

## Välj högtalarna

Det här listar datorns ljudutgångar:

```
ovdj-engine --list-outputs
```

Skriv det första ordet på rätt rad som `output`. Det är detsamma efter en omstart.

En reserv, om den första försvinner:

```toml
outputs = [
  { name = "ARENANS-LJUDKORT" },
  { name = "default", muted = true },
]
```

Har förstärkaren bara en kabel lägger du till `mono = true`, så att du hör båda sidorna av varje låt.

## Hörlurar

De behöver en utgång som ingen kanal har:

```toml
[pfl]
outputs = [{ name = "HÖRLURARNA" }]
```

Sitter du vid en annan dator än den med OV DJ Engine skriver du `{ network = "desks" }` i stället. Slå sedan på **På den här datorn** i **Ställ in › Ljud** där.

## Mer

| Del | För |
|---|---|
| `[sound]` `buffer = 512` | Snabbare från trycket till ljudet. Prova en hel kväll först: knastrar det tar du en högre siffra. |
| `[notice]` | Ett meddelande till din telefon när något går fel, genom [ntfy](https://ntfy.sh). Skriv `language = "sv"` för svenska. |
| `[mcp]` | Låter en språkmodell hjälpa till att planera. Den kan inte spela eller stoppa något. Av från början. |

Alla inställningar förklaras i [exempelfilen](https://github.com/fa1k3n/ovdj/blob/main/ovcp/default.example.toml), på engelska.

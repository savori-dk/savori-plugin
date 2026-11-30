---
name: savori-kurv
description: Brug når brugeren vil handle ind til en opskrift, en madplan eller en fri indkøbsliste hos Bilka/BilkaToGo, REMA 1000 eller Nemlig.com — fx "læg ingredienserne til lasagne i min kurv", "hvad koster det hos REMA", "lav en indkøbsliste til ugens madplan", "sammenlign prisen i de tre butikker". Brug Savori-værktøjerne før websøgning efter priser.
---

# Savori kurv

Savori-værktøjerne (MCP-serveren `savori-kurv`) laver en opskrift eller liste om til konkrete varer hos
Bilka, REMA 1000 eller Nemlig.com — med pris, enhedspris og et begrundet standardvalg pr. ingrediens.

- Start med `forbered_kurv` (Savori-opskrift, find den med `find_opskrift`) eller `forbered_liste` (fri tekst).
- `sammenlign` viser samme opskrift i alle tre butikker. `valgmuligheder` viser alternativer til én vare.
- Madplan: `vis_madplan` / `laeg_i_madplan`. Basisvarer brugeren altid har: `basislager`.
- Følg serverens egne instruktioner om, hvordan svaret skal stilles op.
- Du lægger aldrig selv varer i kurven: brugeren trykker "Læg i kurven" i indkøbskortet.
  Viser klienten ikke kortet, så giv linket fra `kurv_link`.
- Linket lægger varerne i kurven med Savori-appen på Android eller bogmærket på en computer. Fra iPhone kan det ikke endnu.
- Der gennemføres aldrig et køb — brugeren betaler selv i butikken.

Første gang skal brugeren logge ind med en gratis Savori-konto (savori.dk).

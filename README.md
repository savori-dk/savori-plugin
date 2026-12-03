# Savori plugins til Claude

Installér i Claude Code:

```
/plugin marketplace add savori-dk/savori-plugin
/plugin install savori-kurv@savori
```

Eller tilføj connectoren direkte i Claude: Indstillinger → Connectors → Tilføj custom connector → `https://kurv.savori.dk/mcp`.

**savori-kurv** — fra opskrift til indkøbskurv hos Bilka, REMA 1000 og Nemlig.com.

## Sådan kommer varerne i kurven

Du vælger varerne i indkøbskortet i Claude og trykker på knappen. Derefter:

- **Android:** [Savori-appen](https://play.google.com/store/apps/details?id=dk.savori.app) lægger varerne i din kurv. Du logger ind på butikkens egen side i appen.
- **Computer:** bogmærket *Savori → kurv* fra [savori.dk/kurv](https://savori.dk/kurv) lægger varerne i kurven i din browser.
- **iPhone:** ikke endnu.

Savori ser aldrig dit butikslogin, og der gennemføres aldrig et køb. Du betaler selv i butikken.

## Værktøjer

| Værktøj | Skriver? | Bilka | REMA 1000 | Nemlig | Hvad |
|---|---|---|---|---|---|
| `forbered_kurv` | nej | ✓ | ✓ | ✓ | En Savori-opskrift (eller ugens madplan) som varer i én butik: standardvare med begrundelse (billigst, dit valg sidst, mærke, fedt %, tilbud), antal pakker der dækker mængden, og hvad du skal vælge. Skalerer til antal portioner |
| `forbered_liste` | nej | ✓ | ✓ | ✓ | Det samme for en opskrift eller indkøbsliste i fri tekst |
| `valgmuligheder` | nej | ✓ | ✓ | ✓ | Alle varer til én ingrediens med pris, størrelse, enhedspris, øko og tilbud |
| `sammenlign` | nej | ✓ | ✓ | ✓ | Samme opskrift eller liste i alle tre butikker side om side: samlet pris, og hvad der mangler |
| `kurv_link` | nej | ✓ | ✓ | ✓ | Link der lægger de valgte varer i din kurv, når du selv trykker (Android-appen eller bogmærket) |
| `bilka_varehus` | ja | ✓ | | | Vælg dit Bilka-varehus ud fra postnummer, så varerne tjekkes mod lageret dér |
| `find_opskrift` | nej | | | | Søg i Savoris opskrifter |
| `gem_opskrift` | ja | | | | Gem en opskrift fra samtalen som din private opskrift i Savori |
| `basislager` | ja | | | | Tilføj eller fjern det, du har hjemme. Det springes over i kurven |
| `vis_madplan` | nej | | | | Din madplan for en uge |
| `laeg_i_madplan` | ja | | | | Læg en opskrift på en dag i madplanen. Intet fjernes eller overskrives |

Ingen værktøjer logger ind hos butikkerne for dig. Varerne kommer i kurven fra indkøbskortet eller linket, når du selv trykker.

## Bemærk

Uofficiel. Bruger butikkernes egne, ikke-offentlige web-API'er og kan derfor holde op med at virke når som helst. Ikke tilknyttet Nemlig.com, Salling Group eller REMA 1000.

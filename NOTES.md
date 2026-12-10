# Modular Hybrid Architecture — Noter og retning

> Interne arbejdsnoter fra en gennemgang af `modular-hybrid-architecture` (2026-12-10).
> Ikke en del af skill-indholdet — dette er strategi, feedback og den destillerede pattern.

---

## Hvad "hybrid" betyder

Hybrid kommer af en **let blanding af Node-modulers lethed og clean architecture fra C# — anvendt med let hånd.**

- Node-moduler giver ejerskab og grænser uden ceremonier.
- Clean architecture giver intern struktur *hvor det betaler sig*.
- Taget med let hånd bliver det noget, ingen af dem alene formår.

Denne definition bør stå i toppen af `SKILL.md` — «hybrid» er navnet, men forklares ikke eksplicit i dag.

---

## Kerneværdien: portabilitet

Det, der gør patternet værd at gøre færdigt, er ikke at det er komplet — det er at det er **let nok til at rejse på tværs af sprog**.

Tungere arkitekturer (fuld DDD, hexagonal, «enterprise clean architecture») kollapser ofte under deres egen ceremoni, især i PHP, C++ eller på små teams. Dette pattern bærer, fordi det ikke kræver noget af sproget eller frameworket.

**Vigtigt skel:** *patternet* er let (det er derfor, det er portabelt), selvom *dokumentationen* er lang. Når det vokser, er disciplinen at **bevare patternets konceptuelle lethed — ikke at tilføje mere**.

---

## Det pattern man bærer med sig

Det man tager med sig er **ikke** de mange regler — det er en let kerne + en beslutningsprocedure + en anti-pattern-radar.

### Én sætning

> Kode hører til i den capability, der ejer den — flyt det kun ud, når en anden modul beviseligt har brug for det.

### Fire verber

- **Place** — nyt kode lægges lokalt i ejer-modulen. Default er *inde*.
- **Expose** — modulens rod viser kun intention: kontrakter (evner) + events (fakta). Alt andet er privat.
- **Promote** — flyt udad (`shared/<ejer>/`, root `runtime/`, teknisk modul) *kun* på bevis, aldrig på formodning.
- **Own** — modulen ejer sine data, sin transaktion, sin runtime og sit workflow-resultat.

### Beslutningsløkken

```text
Nyt kode?
  → i den modul der ejer capabilityen. (Place)
Brug for noget fra en anden modul?
  → dens public contract. Data? dens boundary-DTO. Aldrig tabeller/repos/entities.
Fristet til at dele?
  → findes der en ÆGTE anden forbruger i dag?
     nej  → bliv lokal.
     ja   → promote til shared/<ejer>/.
Skal det splittes i en service/runtime?
  → er runtime-ansvaret lokalt eller reelt på tværs?
Workflow spænder over moduler?
  → ejeren af forretningsresultatet orkestrerer (eller en dedikeret workflow-modul).
     Orkestratoren ejer workflow-state, ikke deltagernes forretningsdata.
Cykel dukker op?
  → ikke et event-problem, et ejerskabs-problem. Find resultat-ejeren.
```

### Anti-pattern-radar

Det man skal genkende med det samme:

- **Module bleeding** — at flytte ansvar ud af sin ejer uden grund.
- **Commands forklædt som events** (fx `CreateShipment` i stedet for `ShipmentCreated`).
- **Global transaktion** hen over modulernes persistence.
- **`shared` / `utils` / `common` som losseplads.**
- **Spekulativ promotion** («vi får måske brug for det senere»).
- **«Runtime = hvor al executabel kode bor».**
- **Orkestrator opfundet** bare for at få dependency-pilene til at se pæne ud.

---

## Hvorfor det rejser på tværs af sprog

Patternet hviler på kun **tre primitive byggeklodser**, som alle sprog har:

| Primitiv | Node | C# | Java | PHP | C++ | Go |
|---|---|---|---|---|---|---|
| **Modulgrænse** | mappe | projekt/namespace | package | namespace (PSR-4) | mappe/lib | package |
| **Privathed** | ikke-eksporteret | `internal` | `package-private` | `@internal` / visibility | header = overflade | u-eksporteret / `internal/` |
| **Komposition** | DI/registry | DI | DI | DI/factory | link/DI | eksplicit wiring |

Intet framework, ingen annotations, ingen bestemt mappestruktur påkrævet. En «modul» er bare en grænse + noget skjult bag den + en måde at sammensætte dem.

Sprognoter:

- **Go** — mest naturligt fit; compileren håndhæver privathed gratis, `internal/` gør grænser fysiske.
- **Java** — `package-private` + ArchUnit / Spring Modulith gør reglerne håndhævelige; tættest på «executable spec».
- **C#** — `internal` + projektgrænser + DI. Undgå at auto-lave `Infrastructure`/`Domain`-projekter pr. modul.
- **PHP** — namespaces som moduler, `@internal` + PHPStan/deptrac. Let at bære, kræver disciplin.
- **C++** — headerne *er* kontrakten; «kun det offentlige er inkluderbart» passer næsten for godt. Intet værktøj håndhæver det — ren disciplin.

---

## Ærlig begrænsning

**Håndhævelsen rejser ikke lige så godt som konceptet.** Go og Java kan automatisere grænser; PHP/C++ gør det kun ved konvention og review. Det ændrer ikke patternet — kun hvor meget man kan stole på automatik. Derfor må portabiliteten bevises med *eksempler*, ikke med *enforcement*.

---

## Hvornår man IKKE bruger det

En del af at bære et pattern ordentligt er at vide, hvornår man lader det ligge:

- Single-file scripts / prototyper — der er ingen modulgrænse at eje. Skriv det bare.
- Før en *anden* reel forbruger findes — promotion er da spekulativ og gør skade (bleeding).
- Når man griber sig selv i at opfinde en orkestrator «for at få pilene til at se pæne ud» — så er patternet symptomet, ikke løsningen.

---

## Status i repoet

Den foreslåede **pattern vs. guides**-opdeling er allerede delvist implementeret: `SKILL.md` er nu en let indgang, og de detaljerede regler ligger i `references/` og indlæses kun ved behov. Det rammer præcis intentionen: en let kerne man kan bære i hovedet, plus en guide-bunke man slår op i.

---

## Videre arbejde (ideer)

1. **Definér «hybrid» eksplicit** i toppen af `SKILL.md` (Node-moduler + C# clean architecture, let hånd).
2. **Cross-module reads / queries** mangler — hvordan en modul læser data den ikke ejer (read models/projektioner, undgå N+1 gennem orkestrator).
3. **Kontrakt- og event-versionering** — der står «compatibility surface», men ikke *hvordan* man versionerer.
4. **Bevis portabiliteten** med den samme lille app (~100-200 linjer) i PHP, C#, C++, Node — det mest overbevisende artefakt givet portabilitets-tesen.
5. **Udvid `language-mappings.md`** med PHP og C++.
6. **Positionering** mod Spring Modulith (Java-tungt, nær 1:1 overlap med Hard Rules), Nx/Lerna, hexagonal og microservices.

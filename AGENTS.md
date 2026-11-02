# Project Standards

Detta repo samlar metoder och konventioner för utveckling av
demo-applikationer och relaterade projekt.

## Regler

| Fil | Innehåll |
| --- | --- |
| `rule-frontend-demo.md` | Frontend-versioner av applikationer som hostas i demosyfte utan riktig backend. |
| `rule-techstack-conventions.md` | Gemensam teknikstack och konventioner för hur kod skrivs med stacken. |
| `rule-uc-driven-development.md` | Användarfallscentrerat arbetssätt — ny och ändrad funktionalitet utgår från dokumenterade UC. |
| `rule-testing-change-management.md` | Opt-in-testlager som aktiveras när användardesignen stabiliserat sig; testfall som exekverbar sanningskälla, UC alltid före test och kod. |

## Övriga regler och referenser

| Fil | Innehåll |
| --- | --- |
| `code-conventions.md` | Aletheia-specifika konventioner (monorepo, Socket.IO, state machine, Definition of Done). Gäller endast det projektet. |
| `git-conventions.md` | Git-workflow: små commits, branchbeslut, skydd av användarens ändringar. |
| `global rules.md` | Korsklippta arbetsregler: UC-analys och refaktoreringsbedömning före större förändringar. |
| `tools.md` | Verktygslänkar. |
| `notes.md` | Idéer och påminnelser, ej regler. |
| `Ai basics/` | Kunskapsdokument om AI/LLM — referensmaterial, inte konventioner. |

## Regelprioritet

Vid konflikt mellan regler gäller följande hierarki:

```text
User Case
    ↓
Arkitektur
    ↓
Teknikstack
    ↓
Konvention
    ↓
Implementation
```

Lagren svarar på olika frågor och bör normalt inte konflikta. Vid äkta
konflikt: identifiera reglerna, avgör vilket lager som äger beslutet,
lös konflikten explicit och uppdatera berörd dokumentation — kringgå
aldrig en högre regel tyst i koden.

Projektspecifika krav (t.ex. `code-conventions.md` för Aletheia) kan
utöka de gemensamma metoderna, men avvikelser ska vara explicita.

## Vägledande princip

Reglernas syfte är inte att maximera antalet regler, utan att göra
applikationer strukturellt förutsägbara, tekniskt sammanhängande och
lätta att resonera om.

Föredra:

- explicit framför implicit
- enkelt framför clever
- observerbart beteende framför implementationsantaganden
- små abstraktioner framför för tidiga abstraktioner
- delade konventioner framför individuella preferenser

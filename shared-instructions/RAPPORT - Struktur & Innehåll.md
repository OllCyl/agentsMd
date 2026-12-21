# RAPPORT: Gemensamma Agentinstruktioner - Struktur & Innehåll

---
**version:** 1.0.0
**datum:** 2026-12-21
**syfte:** Dokumentation av den nya strukturen för gemensamma agentinstruktioner
---

## 📋 INNEHÅLLSFÖRTECKNING

1. [ÖVERSIKT](#1-översikt)
2. [KATALOGSTRUKTUR](#2-katalogstruktur)
3. [FILER & INNEHÅLL](#3-filer--innehåll)
   - [shared-instructions/AGENTS.md](#shared-instructionsagentsmd)
   - [shared-instructions/rules/core-behavior.md](#shared-instructionsrulescore-behaviormd)
   - [shared-instructions/rules/documentation.md](#shared-instructionsrulesdocumentationmd)
   - [shared-instructions/rules/code-conventions.md](#shared-instructionsrulescode-conventionsmd)
   - [shared-instructions/rules/git-workflow.md](#shared-instructionsrulesgit-workflowmd)
   - [shared-instructions/rules/quality-assurance.md](#shared-instructionsrulesquality-assurancemd)
   - [shared-instructions/workflows/uc-driven-development.md](#shared-instructionsworkflowsuc-driven-developmentmd)
   - [shared-instructions/workflows/frontend-demo.md](#shared-instructionsworkflowsfrontend-demomd)
   - [shared-instructions/templates/project-agents.md](#shared-instructionstemplatesproject-agentsmd)
   - [shared-instructions/templates/use-case.md](#shared-instructionstemplatesuse-casemd)
4. [PRINCIPER & REGELVERK](#4-principer--regelverk)
5. [IMPLEMENTERINGSANVISNINGAR](#5-implementeringsanvisningar)
6. [SAMMANFATTNING](#6-sammanfattning)

---

## 1. ÖVERSIKT

### 🎯 Syfte

Denna rapport dokumenterar den nya **gemensamma strukturen** för agentinstruktioner som har skapats för att:

- Standardisera arbetsmetoder för alla agenter som arbetar i OpenCode
- Skapa tydlig separation mellan **obligatoriska** och **valbara** arbetsflöden
- Möjliggöra delning av gemensamma instruktioner mellan flera projekt
- Underlätta underhåll och uppdateringar av instruktioner

### 📌 Nyckelbeslut

1. **Knowledge Layer borttagen** - AI/LLM-teknisk arkitektur (RAG, embeddings etc.) ingår **INTE** i instruktionerna
2. **Ai basics/ som separata dokument** - Inga referenser till `Ai basics/` i instruktionerna
3. **Teknikoberoende** - Gemensamma regler är oberoende av specifik teknikstack
4. **Explicit aktivering** - Valbara metoder aktiveras uttryckligen

---

## 2. KATALOGSTRUKTUR

```
agentsMd/
├── Ai basics/                              # Befintliga kunskapsdokument (separata)
│   ├── AI infra byggstenar.md
│   ├── AI infra detalj.md
│   ├── Dataflöde icke tekniskt.md
│   ├── Dataföde tekniskt.md
│   ├── Dataprocessering.md
│   └── Ren llm-applikation.md
│
├── AGENTS.md                               # Befintlig fil (för referens)
├── global rules.md                         # Befintlig
├── rule-*.md                               # Befintliga specifika regler
├── notes.md                                # Befintlig
└── tools.md                                # Befintlig

└── shared-instructions/                    # NY STRUKTUR
    ├── RAPPORT - Struktur & Innehåll.md    # Denna rapportfil
    ├── AGENTS.md                           # Global instruktionsfil
    │
    ├── rules/                              # Obligatoriska regler
    │   ├── core-behavior.md                # Vägledande principer
    │   ├── documentation.md                 # Dokumentationskrav
    │   ├── code-conventions.md             # Kodkonventioner
    │   ├── git-workflow.md                  # Git-arbetsflöde
    │   └── quality-assurance.md             # Kvalitetssäkring
    │
    ├── workflows/                          # Valbara arbetsflöden
    │   ├── uc-driven-development.md        # UC-baserad utveckling
    │   └── frontend-demo.md                # Frontend-demo
    │
    └── templates/                          # Mallfiler
        ├── project-agents.md               # Projekt-AGENTS mall
        └── use-case.md                     # UC-mall
```

---

## 3. FILER & INNEHÅLL

---

### shared-instructions/AGENTS.md

**Typ:** Global instruktionsfil  
**Status:** Alltid aktiv  
**Syfte:** Primär instruktionskälla för alla agenter

```markdown
# AGENTS.md - Gemensamma Agentinstruktioner

---
version: 1.0.0
scope: Alla projekt som använder OpenCode med denna konfiguration
---

## SYFTE OCH OMFATTNING
- Definierar gemensamma grundbeteenden
- Skapar förutsägbara, sammanhängande och lättunderhållna system

## GRUNDBETEENDEN
1. Explicit framför implicit
2. Enkelt framför clever
3. Observerbart beteende framför implementationsantaganden
4. Små abstraktioner framför för tidiga abstraktioner
5. Delade konventioner framför individuella preferenser

## ARBETSMETOD
1. Undersöka
2. Planera
3. Dokumentera (om beteendeförändring)
4. Implementera
5. Verifiera

## REGELPRIORITET
User Case → Arkitektur → Teknikstack → Konvention → Implementation

## OBLIGATORISKA REGLER
- rules/core-behavior.md
- rules/documentation.md
- rules/code-conventions.md
- rules/git-workflow.md
- rules/quality-assurance.md

## VALBARA ARBETSFLÖDEN
- workflows/uc-driven-development.md (Opt-in)
- workflows/frontend-demo.md (Opt-in)

## PROJEKTSPECIFIKA INSTRUKTIONER
Varje projekt kan ha en egen AGENTS.md som kompletterar

## REFERENSER
- templates/project-agents.md
- templates/use-case.md
```

---

### shared-instructions/rules/core-behavior.md

**Typ:** Obligatorisk regel  
**Status:** Alltid aktiv

```markdown
# Core Behavior - Vägledande Principer & Arbetsmetod

## VÄGLEDANDE PRINCIPER
1. Explicit framför implicit
2. Enkelt framför clever
3. Observerbart beteende framför implementationsantaganden
4. Små abstraktioner framför för tidiga abstraktioner
5. Delade konventioner framför individuella preferenser

## AGENTENS ARBETSMETOD
1. Undersöka - Läs befintlig kod, analysera beroenden
2. Planera - Skapa ändringsplan, identifiera berörda delar
3. Dokumentera (om beteendeförändring) - Uppdatera före implementation
4. Implementera - Följ kontrakt och konventioner
5. Verifiera - Test och validera
```

---

### shared-instructions/rules/documentation.md

**Typ:** Obligatorisk regel  
**Status:** Alltid aktiv

```markdown
# Documentation - Dokumentationskrav

## DOKUMENTATIONSKRAV
- All ändring av beteende ska dokumenteras före implementation
- Nya funktioner ska ha tydligt definierat syfte och förutsättningar
- Beteende ska beskriva observerbart beteende, inte implementation

## SYSTEMINVARIANTER
- Regler som alltid måste vara sanna
- Exempel: En användare får inte tillhöra flera sessioner samtidigt
- Regel: UC får INTE bryta mot systeminvarianter

## SPÅRBARHET
- Beteendeförändringar → UC → Implementation → Test
- Dokumentation ska versioneras med koden
```

---

### shared-instructions/rules/code-conventions.md

**Typ:** Obligatorisk regel  
**Status:** Alltid aktiv

```markdown
# Code Conventions - Kodstruktur & Principer

## PROJEKTSTRUKTUR (Rekommenderad)
src/
├── components/     # Återanvändbara UI-komponenter
├── features/       # Funktion- eller domänspecifik kod
├── pages/          # Sidor kopplade till routes
├── layouts/        # Gemensam sidstruktur
├── hooks/          # Återanvändbara custom hooks
├── services/       # Kommunikation med externa system
├── data/           # Statisk data, mockdata
├── types/          # Delade TypeScript-typer
└── utils/          # Generella rena funktioner

## GENERELLA KODPRINCIPER
- TypeScript: strict: true, undvik `any`
- Modularitet: Små moduler, tydliga ansvarsområden
- Abstraktioner: Skapa först när behovet är tydligt
- Extern kommunikation: ALDRIG direkt från komponenter
- Miljövariabler: Inga secrets i frontend

## DEPENDENCIES
- Introduceras endast när nödvändigt
- Frågor: Kan det lösas med befintliga verktyg?
- Regel: Får INTE introduceras enbart för att spara några rader kod
```

---

### shared-instructions/rules/git-workflow.md

**Typ:** Obligatorisk regel  
**Status:** Alltid aktiv

```markdown
# Git Workflow - Versionhantering

## COMMITS
- En commit = en logisk ändring
- Små, fokuserade commits
- Tydliga commit messages: <typ>: <beskrivning>
- Förbjuden: Stora commits, orelaterade ändringar

## BRANCHES
- Fråga användaren: Aktuell branch eller separat?
- Ändra INTE branches utan explicit instruktion
- Håll relaterade ändringar i samma branch

## INNAN COMMIT
- Inspektera ändringarna
- Verifiera inga orelaterade ändringar
- Kör tester och validering
- Bekräfta ändringen
- Använd tydlig commit message

## ANVÄNDARÄNDRINGAR
- ALDRIG modifiera ocommittade användarändringar
- Stoppa och fråga om osäkerhet
```

---

### shared-instructions/rules/quality-assurance.md

**Typ:** Obligatorisk regel  
**Status:** Alltid aktiv

```markdown
# Quality Assurance - Kvalitetssäkring

## GRUNDLÄGGANDE VERIFERING
- Alltid manuell verifiering vid ändringar
- Testa tidigt, testa ofta
- Verifiera observerbart beteende

## MANUELL VERIFERING
- Funktionalitet: Gör ändringen vad den ska?
- Inga regressioner: Bryter ändringen befintlig funktionalitet?
- Gränssnitt: Ser ändringen korrekt ut?
- Felhantering: Hanteras fel på lämpligt sätt?
- Edge cases: Testa ovanliga scenarier

## AUTOMATISERADE TESTER (Opt-in)
- Aktiveras explicit när design är stabil
- Testnivåer: Unit → Component → Integration → E2E
- Tester verifierar observerbart beteende
- Tester ska INTE låsas till implementation

## KODGRANSKNING
- Commits: små och fokuserade
- Inga orelaterade ändringar
- Kod följer konventioner
- Dokumentation uppdaterad
- Tester passerar (om aktiverat)
```

---

### shared-instructions/workflows/uc-driven-development.md

**Typ:** Valbart arbetsflöde  
**Status:** Opt-in  
**Aktivering:** Komplexa projekt, flera utvecklare

```markdown
# UC-Driven Development - Användarfallscentrerat arbetsflöde

## NÄR SKA DET ANVÄNDAS?
- Komplexa användarflöden
- tydliga kontrakt mellan systemdelar
- Flera utvecklare
- Långsiktigt underhåll
- Testbarhet och verifierbarhet

## UC-ARBETSFLÖDE
1. Identifiera berörda Use Cases
   - Läs befintliga UC-dokument
   - Identifiera: Happy Paths, varianter, states, events, systeminvarianter

2. Skriv eller Uppdatera UC före kod
   - UC ska beskriva: Användarens handling, state, events, validering, result

3. Implementera mot UC
   - Observerbart beteende ska matcha UC
   - Förbjuden: Introducera nytt beteende som inte är dokumenterat

4. Testa och Uppdatera Dokumentation
   - Opt-in testlager
   - Uppdatera user_cases_actual.md i samma commit

## SANNINGSKEBJAN
Användarfall (Dokumenterad Sanning) → Testfall (Exekverbar Sanning) → Implementation

## UC-FORMAT
## Användarfall N: <Titel>
**Syfte:** <beskrivning>
**Förutsättningar:** - state - roll
**Huvudflöde (Happy Path):** 1. Användaren... 2. Client skickar...
**Varianter:** UCN.1 <edge case> — <beteende>
**Kontrakt:** Events, States, Payload, Errors

## SYSTEMINVARIANTER
- Alltid sanna regler
- Exempel: Servern är auktoritativ för state
- Regel: UC får INTE bryta mot invarianter

## ÄNDRINGSPROTOKOLL
1. Identifiera berörda UC
2. Klassificera avvikelsen (Bug / Beteendeändring / Odokumenterat)
3. Uppdatera eller skapa UC
4. Uppdatera eller skriv tester (om aktiverat)
5. Implementera
6. Uppdatera user_cases_actual.md

## REGLER SOM ALDRIG FÅR BRYTAS
- Test får INTE ändras för att matcha kod utan UC-beslut
- Dokumentation får INTE ändras för att dölja implementationsproblem
- Grönt test som motsäger UC är INTE ok
- Konflikter får INTE lösas genom att tyst skriva om UC
- Ändring är INTE klar förrän dokumentation, tester och kod stämmer
```

---

### shared-instructions/workflows/frontend-demo.md

**Typ:** Valbart arbetsflöde  
**Status:** Opt-in  
**Aktivering:** Demo innan backend, prototyp, konceptvalidering

```markdown
# Frontend-Demo - Statisk Frontend Utan Backend

## SYFTE
- Demo av användarflöden innan backend finns
- Prototyp- eller konceptvalidering
- Testbar frontend som kan köras standalone

## GRUNDPRINCIPER
- Applikationen är en statisk frontend (ingen serverlogik)
- All data kommer från mockdata bakom servicegränsen
- Komponenter ska INTE kunna avgöra om data kommer från mock, API eller WebSocket
- Övergång till riktig backend sker genom att byta serviceimplementation

## DATAFLÖDE
Component → hook/context → service interface → mockdata

## STRUKTUR
- Mockdata i data/-katalogen (products.json, users.json, etc.)
- Services ansvarar för kommunikation och normalisering

## DEPLOYMENT
- Byggs som statisk applikation
- Multi-stage Docker build:
  - Stage 1: Node → npm ci → vite build → dist/
  - Stage 2: nginx → serve statiskt
- Node.js och build dependencies finns INTE i produktion
- nginx hanterar SPA-fallback
- VITE_*-variabler är publika, får ALDRIG innehålla secrets

## AVGRÄNSNINGAR
- Inget auktoritativ serverstate
- Ingen riktig autentisering
- Ingen delad state mellan användare

## ÖVERGÅNG TILL RIKTIG BACKEND
- Byta implementation bakom servicegränsen
- Komponenter förblir oförändrade
```

---

### shared-instructions/templates/project-agents.md

**Typ:** Mallfil  
**Användning:** Skapa projektspecifik AGENTS.md

```markdown
# Project AGENTS.md - Mall

## PROJEKTINFO
| Fält | Värde |
| --- | --- |
| Projektnamn | [Namn] |
| Beskrivning | [Kort beskrivning] |
| Version | [Version] |

## TEKNIKSTACK
| Område | Teknik | Version | Användning |
| --- | --- | --- | --- |
| Framework | React/Vue/etc. | x.x.x | Syfte |

## AKTIVERADE ARBETSFLÖDEN
✅ UC-Baserad Utveckling: Följ workflows/uc-driven-development.md
✅ Frontend-Demo: Följ workflows/frontend-demo.md

## PROJEKTSPECIFIKA KONVENTIONER
- Kodstil: tabs/spaces, citattecken, semikolon
- Namngivning: camelCase, PascalCase, etc.
- Arkitektur: State management, service layer
```

---

### shared-instructions/templates/use-case.md

**Typ:** Mallfil  
**Användning:** Skapa standardiserade UC-dokument

```markdown
# Use Case - Mall

## UC-[NUMMER]: [TITEL]
Status: Draft/Under Review/Approved
Prioritet: High/Medium/Low
Berörda system: [Lista]
Berörda användarroller: [Lista]

## SYFTE
[Kort beskrivning av vad användaren ska uppnå]

## FÖRUTSÄTTNINGAR
- [ ] Förutsättning 1
- [ ] Förutsättning 2

## HUVUDFLÖDE (Happy Path)
1. Användaren [handling]
2. Client skickar [EVENT_NAME] med { payload }
3. Servern validerar requesten och state
4. Servern genomför [STATE_TRANSITION]
5. Servern skickar [EVENT_NAME] med { payload }
6. Client uppdaterar till [VIEW/STATE]
7. Användaren ser [resultat]

## VARIANTER
### UC-[NUMMER].1 [Edge Case]
Förutsättning: [Vad som orsakar varianten]
Resultat: [Förväntat beteende]

### UC-[NUMMER].2 [Felstate]
Förutsättning: [Felaktig input]
Resultat: [Felmeddelande visas]

## KONTRAKT
| Event | Typ | Payload | Beskrivning |
| --- | --- | --- | --- |

## SYSTEMINVARIANTER
- [Invariant 1]
- [Invariant 2]

## EXEMPEL
Input: { json }
Utförande: 1. Steg 1, 2. Steg 2
Output: { json }

## ANTAGANDEN
- [ ] Antagande 1

## ÖPPNA FRÅGOR
- [ ] Fråga 1
```

---

## 4. PRINCIPER & REGELVERK

### 🎯 Grundläggande Principer

| Princip | Beskrivning |
| --- | --- |
| **Explicit framför implicit** | Allt viktigt ska dokumenteras |
| **Enkelt framför clever** | Läsbar och underhållbar kod |
| **Observerbart beteende** | Fokusera på vad, inte hur |
| **Små abstraktioner** | Abstrahera först vid behov |
| **Delade konventioner** | Följ projektets standarder |

### ⚖️ Regelprioritet

```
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

### 📚 Obligatoriska vs Valbara

| Fil | Typ | Status |
| --- | --- | --- |
| `AGENTS.md` | Global instruktion | Alltid |
| `rules/core-behavior.md` | Grundbeteenden | Alltid |
| `rules/documentation.md` | Dokumentation | Alltid |
| `rules/code-conventions.md` | Kodregler | Alltid |
| `rules/git-workflow.md` | Git-regler | Alltid |
| `rules/quality-assurance.md` | Kvalitet | Alltid |
| `workflows/uc-driven-development.md` | UC-flöde | Opt-in |
| `workflows/frontend-demo.md` | Demo-flöde | Opt-in |

---

## 5. IMPLEMENTERINGSANVISNINGAR

### 🚀 infer och Dela

1. **Gemensamt repository:** Använd `agentsMd` som gemensamt repo
2. **Konfigurera OpenCode:** Peka till `shared-instructions/AGENTS.md`
3. **Projektkonfiguration:** Skapa projektspecifik AGENTS.md i varje projekt

### 📁 Projektstrukur

```
projekt/
├── AGENTS.md                    # Projektspecifik (kompletterar gemensamma)
├── User Cases/                  # UC-dokument (om UC-baserad utveckling)
│   ├── user_cases_actual.md      # Aktuell dokumentation
│   └── uc-*.md                  # Individuella UC
├── data/                        # Mockdata (om frontend-demo)
│   └── *.json
└── src/                         # Kod
```

### 🎛️ Aktivera Valbara Flöden

I projektspecifik AGENTS.md:

```markdown
## Aktiverade Arbetsflöden

✅ UC-Baserad Utveckling
- Följ `shared-instructions/workflows/uc-driven-development.md`
- UC-dokument finns i `User Cases/`

✅ Frontend-Demo Struktur
- Följ `shared-instructions/workflows/frontend-demo.md`
- Mockdata finns i `data/`
```

---

## 6. SAMMANFATTNING

### 🎯 Mål Uppnådda

✅ **Standardiserad struktur** - Alla agenter följer samma ramverk  
✅ **Tydlig separation** - Obligatoriskt vs valbart  
✅ **Teknikoberoende** - Gemensamma regler oberoende av stack  
✅ **Underhållbart** - En regel, en plats  
✅ **Delbart** - Gemensamt repo för alla utvecklare  
✅ **Knowledge Layer borttagen** - Inga AI/LLM-tekniska detaljer i instruktioner  
✅ **Ai basics/ separata** - Inga referenser i instruktionerna  

### 📊 Statistik

| Typ | Antal | Status |
| --- | --- | --- |
| Obligatoriska regler | 5 | Alltid aktiva |
| Valbara arbetsflöden | 2 | Opt-in |
| Mallfiler | 2 | Vid behov |
| Total filer | 10 | (exkl. denna rapport) |

### 🔗 Sökvägar

- **Gemensamma instruktioner:** `shared-instructions/`
- **Obligatoriska regler:** `shared-instructions/rules/`
- **Valbara flöden:** `shared-instructions/workflows/`
- **Mallfiler:** `shared-instructions/templates/`

---

*Denna rapport dokumenterar strukturen och innehållet som skapats för gemensamma agentinstruktioner.*
*Senast uppdaterad: 2026-12-21*

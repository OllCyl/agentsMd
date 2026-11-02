---
description: "Gemensam teknikstack och konventioner för hur kod skrivs med stacken"
trigger: always_on
---

# Teknikstack och kodkonventioner

## Teknikstack

### Core

| Område | Teknik | Användning |
| --- | --- | --- |
| Framework | React + TypeScript | Applikationsutveckling |
| Build tool | Vite | Development server och production build |
| Routing | React Router | Klientbaserad routing |
| Styling | Tailwind CSS | Styling, layout och responsivitet |
| UI components | shadcn/ui | Återanvändbara UI-komponenter |
| UI primitives | Radix UI | Tillgängliga primitives |
| Icons | Lucide React | Standardbibliotek för ikoner |

### State och data

| Område | Teknik | Användning |
| --- | --- | --- |
| Local state | React state | Primär state-hantering |
| Shared state | React Context | State som faktiskt behöver delas mellan komponenter |
| Forms | React Hook Form | Komplexare formulär |
| Validation | Zod | Schema- och datavalidering |
| API state | TanStack Query | När caching/refetching/mutations behövs |
| API mocking | MSW | Mockade API-anrop vid behov |

### Data och presentation

| Område | Teknik | Användning |
| --- | --- | --- |
| Tables | TanStack Table | Komplexa eller interaktiva tabeller |
| Charts | Recharts | Datavisualiseringar |
| Date handling | date-fns | Datumhantering |

Bibliotek listade för specifika behov ska inte introduceras när
funktionaliteten kan implementeras enkelt utan dem.

### Testning och kodkvalitet

| Område | Teknik | Användning |
| --- | --- | --- |
| Unit/component tests | Vitest | Test runner |
| Component testing | Testing Library | Testning av React-komponenter |
| E2E | Playwright | End-to-end-testning av centrala användarflöden |
| Linting | ESLint | Statisk kodanalys |
| Formatting | Prettier | Automatisk kodformatering |
| Type checking | TypeScript | Statisk typkontroll |

## Animation

Tailwind CSS används för enkla transitions och animationer.

Motion kan introduceras när mer avancerad animation eller
transition-beteende krävs — inte för enkla hover-, focus- eller
transition-effekter.

## Projektstruktur

```text
src/
├── components/
├── features/
├── pages/
├── layouts/
├── hooks/
├── services/
├── data/
├── types/
└── utils/
```

- `components/` — återanvändbara UI-komponenter. En komponent flyttas hit
  först när den faktiskt delas av flera features.
- `features/` — funktions- eller domänspecifik kod, med egna
  `components/`, `hooks/`, `services/` och `types/`. Feature-specifik kod
  placeras nära den feature den tillhör.
- `pages/` — sidor kopplade till routes.
- `layouts/` — gemensam sidstruktur.
- `hooks/` — återanvändbara custom hooks. Hooks som bara används av en
  feature placeras i featuren.
- `services/` — kommunikation med externa system, inklusive
  normalisering vid systemgränsen.
- `data/` — statisk data, mockdata och datarelaterad konfiguration.
- `types/` — delade TypeScript-typer. Feature-specifika typer placeras i
  respektive feature.
- `utils/` — generella rena funktioner. Feature-specifik logik placeras
  inte här.

## TypeScript

- TypeScript används med `strict: true`.
- Undvik `any` om det inte finns en konkret och dokumenterad anledning.
- Föredra sund typdesign framför typassertioner.

## React

- Funktionella komponenter och hooks.
- Named exports.
- Komponenter hålls fokuserade och rimligt små.
- Abstraktioner införs vid konkret behov — inte för att få filstrukturen
  att se avancerad ut.

## State

- Lokal UI-state stannar i komponenten när den inte behöver delas.
- Context används för avgränsad delad state.
- Server state skiljs från UI-state. TanStack Query används när
  API-baserad server state kräver caching, refetching eller
  mutationshantering.
- Komponenter ska inte skapa parallella kopior av state som ägs av en
  annan källa.

## Extern kommunikation

Komponenter kommunicerar aldrig direkt med externa system. De uttrycker
applikationens intentioner via service-, hook-, context- eller
query-gränsen.

```ts
submitAnswer(answer)
```

föredras framför:

```ts
socket.emit("SUBMIT_ANSWER", answer)
```

## Styling

- Tailwind CSS för applikationsstyling.
- Föredra befintliga shadcn/ui- och Radix-primitives framför att skapa
  duplicerade implementationer.

## Ikoner

Lucide React används som standard. Custom inline SVG används bara när den
visuella formen saknas i ikonbiblioteket eller krävs specifikt av
applikationen.

## Tillgänglighet

- Interaktiva element ska ha korrekta accessible names och semantiskt
  beteende.
- Synlig användartext ska vara på svenska om inte applikationen explicit
  riktar sig till ett annat språk.
- Svenska aria-labels används där det är lämpligt.

## Miljövariabler

- `VITE_*`-variabler är publika och får aldrig innehålla secrets.
- Secrets bundlas aldrig in i frontend.

## Dependencies

Nya dependencies introduceras bara när befintliga verktyg eller
plattforms-API:er inte rimligen kan lösa problemet.

Innan en dependency läggs till:

- Kan funktionaliteten implementeras med befintliga dependencies?
- Kan den implementeras med plattformens standard-API?
- Introducerar den betydande komplexitet?
- Påverkar den bundle size, säkerhet eller underhåll?
- Behöver konventioner eller dokumentation uppdateras?

En dependency får inte introduceras enbart för att spara några rader kod.

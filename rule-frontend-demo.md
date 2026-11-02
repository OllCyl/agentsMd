---
description: "Frontend-versioner av applikationer som kan hostas i demosyfte utan riktig backend"
trigger: always_on
---

# Frontend-demo utan backend

## Syfte och tillämpningsområde

Metoden används för att skapa en frontend-version av en applikation som kan
hostas och demonstreras utan en riktig backend.

Typiska situationer:

- demo av användarflöden innan backend finns
- prototyp- eller konceptvalidering
- en testbar frontend som kan köras standalone

## Grundprinciper

- Applikationen är en statisk frontend. Det finns ingen serverlogik.
- All extern data kommer från mockdata, men mockdatan ligger bakom samma
  servicegräns som en riktig datakälla skulle ha.
- Komponenter ska inte kunna avgöra om data kommer från statisk mockdata,
  ett API eller en WebSocket.
- Övergången från mockdata till riktig data sker genom att byta
  implementationen bakom servicegränsen, inte genom att ändra komponenter.

## Dataflöde

```text
Component
    ↓
hook / context
    ↓
service interface
    ↓
mockdata
```

Mockdata placeras i `data/`:

```text
data/
├── products.json
└── users.json
```

Services ansvarar för kommunikation och eventuell normalisering vid
systemgränsen. Om samma tjänst senare ska prata med ett riktigt API byts
endast serviceimplementationen — inte komponenterna.

## Hostning och deployment

Frontend byggs som en statisk applikation och distribueras som
Docker image — den primära deploymentartefakten.

Multi-stage build:

```text
Stage 1: Node
  npm ci → vite build → dist/

Stage 2: nginx-unprivileged
  copy dist/ → serve statiskt
```

- Node.js och build dependencies finns inte i produktionsimagen.
- nginx hanterar SPA-fallback: alla routes returnerar `index.html` så att
  React Router kan hantera klientrouting.
- Build-konfiguration anges via `VITE_*`-variabler. De är publika och får
  aldrig innehålla secrets.
- Runtime-konfiguration införs först när samma image ska konfigureras olika
  per miljö, och dokumenteras då explicit.
- Samma image ska kunna användas mellan miljöer när konfigurationen inte
  kräver en ny frontend-build.

## Avgränsningar

Detta är en demo-applikation. Metoden innebär att:

- det inte finns någon auktoritativ serverstate
- ingen riktig autentisering eller behörighetskontroll kan utövas
- state som måste delas mellan användare inte kan realiseras

Om demon senare ska få en riktig backend införs den som ett eget steg:
klienten skickar intentioner, servern blir auktoritativ för state och
serviceskiktet byter datakälla. Backend-arkitektur och dess konventioner
beskrivs separat (se `code-conventions.md` för Aletheia-varianten).

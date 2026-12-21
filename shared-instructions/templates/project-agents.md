# Project AGENTS.md - Mall

---
**version:** 1.0.0
**mall för:** Projektspecifika agentinstruktioner
**användning:** Skapa en projekt-AGENTS.md i varje projekt som använder den gemensamma strukturen
---

## 📋 INSTRUKTION

**Använd denna mall för att skapa en projektspecifik AGENTS.md.**

Denna fil **kompletterar** de gemensamma instruktionerna i `shared-instructions/AGENTS.md`.

**Placering:** Lägg denna fil i **projektets root-katalog** som `AGENTS.md`.

---

## 🎯 SYFTE OCH OMFATTNING

Denna AGENTS.md definierar **projektspecifika** instruktioner för [PROJEKTNAMN].

Den kompletterar de gemensamma instruktionerna i `shared-instructions/AGENTS.md`.

---

## 🏗️ PROJEKTINFO

| Fält | Värde |
| --- | --- |
| **Projektnamn** | [Namn] |
| **Beskrivning** | [Kort beskrivning] |
| **Version** | [Version] |
| **Repository** | [Länk till repo] |

---

## 🛠️ TEKNIKSTACK

### Core

| Område | Teknik | Version | Användning |
| --- | --- | --- | --- |
| Framework | [React/Vue/Angular/etc.] | [x.x.x] | [Syfte] |
| Build tool | [Vite/Webpack/etc.] | [x.x.x] | [Syfte] |
| Sprache | [TypeScript/JavaScript] | [x.x.x] | [Syfte] |

### State & Data

| Område | Teknik | Användning |
| --- | --- | --- |
| State Management | [Redux/Zustand/Context/etc.] | [Syfte] |
| API Client | [Axios/Fetch/etc.] | [Syfte] |
| Validation | [Zod/Yup/etc.] | [Syfte] |

### Styling

| Område | Teknik | Användning |
| --- | --- | --- |
| CSS Framework | [Tailwind/Bootstrap/etc.] | [Syfte] |
| UI Components | [shadcn/ui/Material/etc.] | [Syfte] |

### Backend (om tillämpligt)

| Område | Teknik | Användning |
| --- | --- | --- |
| Runtime | [Node.js/Python/etc.] | [Syfte] |
| Framework | [Express/Fastify/etc.] | [Syfte] |
| Database | [PostgreSQL/MongoDB/etc.] | [Syfte] |

---

## 📁 PROJEKTSTRUKTUR

```
[Projektspecifik struktur, t.ex.]
src/
├── app/
├── components/
├── features/
├── pages/
├── services/
└── utils/
```

---

## 🎨 DESIGN & UX

### Principer

- [ ] Tillgänglighet ska följa [standard]
- [ ] Användartext på [språk]
- [ ] Design system: [namn]
- [ ] Färgpalett: [referens]

### UI Components

- Föredra [komponentbibliotek] framför egna implementationer
- Custom komponents ska följa [design guidelines]

---

## ✅ AKTIVERcade ARBETSFLÖDEN

### UC-Baserad Utveckling

```markdown
✅ Aktiverad

- Följ `shared-instructions/workflows/uc-driven-development.md`
- UC-dokument finns i `User Cases/`
```

 eller 

```markdown
❌ Inte aktiverad

- Använd de gemensamma grundbeteendena
```

### Frontend-Demo Struktur

```markdown
✅ Aktiverad

- Följ `shared-instructions/workflows/frontend-demo.md`
- Mockdata finns i `data/`
```

 eller 

```markdown
❌ Inte aktiverad
```

---

## 🔧 PROJEKTSPECIFIKA KONVENTIONER

### Kodstil

- [ ] Indentering: [tabs/spaces] [antal]
- [ ] Citattecken: [single/double]
- [ ] Semikolon: [required/optional]
- [ ] Linting: [ESLint/Prettier/etc.]

### Namngivning

- [ ] Variabler: [camelCase/snake_case/etc.]
- [ ] Filer: [kebab-case/PascalCase/etc.]
- [ ] Komponenter: [PascalCase]
- [ ] Funkioner: [camelCase]

### Arkitektur

- [ ] State management pattern
- [ ] Service layer structure
- [ ] API communication strategy

---

## 🧪 PROJEKTSPECIFIKA TESTKRAV

### Testnivåer

- [ ] Unit tests: [Vitest/Jest/etc.]
- [ ] Component tests: [Testing Library/etc.]
- [ ] Integration tests: [Syfte]
- [ ] E2E tests: [Playwright/Cypress/etc.]

### Testtäckning

- [ ] Minimikrav: [X% täckning]
- [ ] Kritiska paths: [100%]
- [ ] Testdata: [strategi]

### CI/CD

- [ ] Testkörning i pipeline
- [ ] Build-verifiering
- [ ] Deployment-checklist

---

## 📚 PROJEKTSPECIFIKA REFERENSER

| Dokument | Beskrivning | Placering |
| --- | --- | --- |
| Architecture.md | Systemarkitektur | `docs/` |
| API.md | API-dokumentation | `docs/` |
| Database.md | Databasschema | `docs/` |

---

## 🔗 GEMENSAMMA INSTRUKTIONER

Denna AGENTS.md **kompletterar** de gemensamma instruktionerna:

- **Obligatoriska regler:** `shared-instructions/rules/`
- **Valbara arbetsflöden:** `shared-instructions/workflows/`
- **Mallfiler:** `shared-instructions/templates/`

---

*Anpassa denna mall för ditt specifika projekt.*
*Ta bort sektioner som inte är relevanta.*

# AGENTS.md - Gemensamma Agentinstruktioner

---
**version:** 1.0.0
**senast uppdaterad:** 2026-12-21
**scope:** Alla projekt som använder OpenCode med denna konfiguration
---

## 🎯 SYFTE OCH OMFATTNING

Dessa instruktioner definierar **gemensamma grundbeteenden** för alla agenter som arbetar i denna miljö. Syftet är att skapa **förutsägbara, sammanhängande och lättunderhållna** applikationer och system.

**Användning:**
- Denna AGENTS.md är den **primära instruktionskällan** för alla agenter
- Agenterna ska **automatiskt** läsa de obligatoriska regler och metoder som refereras här
- Projektspecifika instruktioner **kompletterar** dessa gemensamma regler

---

## 🏗️ GRUNDBETEENDEN

**Alla agenter ska följa dessa principer:**

1. **Explicit framför implicit** - Allt viktigt ska vara tydligt dokumenterat
2. **Enkelt framför clever** - Föredra läsbar och underhållbar kod
3. **Observerbart beteende framför implementationsantaganden** - Fokusera på vad systemet gör, inte hur
4. **Små abstraktioner framför för tidiga abstraktioner** - Abstrahera först när behovet är tydligt
5. **Delade konventioner framför individuella preferenser** - Anpassa dig till projektets standarder

---

## 📋 ARBETSMETOD

Agenten ska arbeta enligt följande arbetsflöde:

1. **Undersöka** - Läs befintlig kod, dokumentation och användarfall
2. **Planera** - Identifiera berörda delar och skapa en ändringsplan
3. **Dokumentera** - Uppdatera dokumentation före implementation (om beteendeförändring)
4. **Implementera** - Skriv kod som följer definierade kontrakt och konventioner
5. **Verifiera** - Test och validera enligt kvalitetskrav

---

## ⚖️ REGELPRIORITET

Vid konflikt mellan regler gäller följande hierarki:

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

**Princip:** Högre regelnivåer styr lägre. Kringgå aldrig en högre regel tyst i koden.

---

## 📚 OBLIGATORISKA REGLER

Agenten **ska alltid följa** innehållet i följande filer:

| Fil | Beskrivning |
| --- | --- |
| `rules/core-behavior.md` | Vägledande principer och agentens arbetsmetod |
| `rules/documentation.md` | Dokumentationskrav, systeminvarianter och spårbarhet |
| `rules/code-conventions.md` | Kodstruktur, modularitet och generella kodprinciper |
| `rules/git-workflow.md` | Branchhantering, commits och skydd av användarändringar |
| `rules/quality-assurance.md` | Grundläggande verifiering och testprinciper |

> **Viktigt:** Dessa filer definierar det **obligatoriska** ramverket för alla agenter.

---

## 🔧 VALBARA ARBETSFLÖDEN

Följande arbetsflöden är **valbara** och aktiveras explicit när projektet kräver det:

| Fil | Beskrivning | Aktivering |
| --- | --- | --- |
| `workflows/uc-driven-development.md` | UC-arbetsflöde, kontrakt och ändringsprotokoll | Aktiveras vid komplexa projekt |
| `workflows/frontend-demo.md` | Mockdata, frontend-demo och deployment | Aktiveras vid frontend-demo utan backend |

> **Princip:** Valbara metoder ska vara **uttryckligen aktiverade**. De aktiveras inte automatiskt bara för att filen finns tillgänglig.

---

## 📁 PROJEKTSPECIFIKA INSTRUKTIONER

Varje projekt kan ha en **projektspecifik AGENTS.md** som:

- **Kompletterar** de gemensamma instruktionerna
- **Specificerar** projektspecifik teknikstack (React, Node.js, etc.)
- **Definierar** projektspecifika konventioner
- **Aktiverar** valbara arbetsflöden

**Exempel på projektspecifikt innehåll:**
- Teknikstack (React, Vite, Tailwind, etc.)
- Design & UX principer
- Projektspecifika strukturregler
- Specifika testkrav

---

## 🔗 REFERENSER

**Mallfiler:**
- `templates/project-agents.md` - Mall för projektspecifika instruktioner
- `templates/use-case.md` - Standardiserad UC-mall

---

## ⚠️ VIKTIGA PRINCIPER

1. **En regel, en plats** - Samma instruktion ska inte dupliceras i flera filer
2. **Teknikoberoende** - Gemensamma regler ska vara oberoende av specifik teknikstack
3. **Explicit aktivering** - Valbara metoder ska aktiveras uttryckligen
4. **Gemensam källa** - Alla utvecklare ska använda samma version av de gemensamma instruktionerna

---

*Detta är den globala AGENTS.md som alla agenter ska följa. Projektspecifika AGENTS.md-filer kan komplettera dessa instruktioner.*

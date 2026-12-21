# Code Conventions - Kodstruktur & Principer

---
**version:** 1.0.0
**typ:** Obligatorisk
**status:** Alltid aktiv
---

## 📁 PROJEKTSTRUKTUR (Rekommenderad)

```
src/
├── components/          # Återanvändbara UI-komponenter
├── features/            # Funktion- eller domänspecifik kod
│   ├── feature-a/       # Med egna components/, hooks/, services/, types/
│   └── feature-b/
├── pages/               # Sidor kopplade till routes
├── layouts/             # Gemensam sidstruktur
├── hooks/               # Återanvändbara custom hooks
├── services/            # Kommunikation med externa system
├── data/                # Statisk data, mockdata, konfiguration
├── types/               # Delade TypeScript-typer
└── utils/               # Generella rena funktioner
```

### **Placeringsprinciper**

- **components/** - Återanvändbara UI-komponenter. Flytta hit först när komponenten används av flera features
- **features/** - Funktion- eller domänspecifik kod. Feature-specifik kod placeras nära den feature den tillhör
- **pages/** - Sidor kopplade till routes
- **layouts/** - Gemensam sidstruktur och layout-komponenter
- **hooks/** - Återanvändbara custom hooks. Feature-specifika hooks placeras i respektive feature
- **services/** - Kommunikation med externa system. Ansvarar för normalisering vid systemgränsen
- **data/** - Statisk data, mockdata och datarelaterad konfiguration
- **types/** - Delade TypeScript-typer. Feature-specifika typer placeras i respektive feature
- **utils/** - Generella rena funktioner. Feature-specifik logik placeras inte här

---

## 🛠️ GENERELLA KODPRINCIPER

### **TypeScript**
- Använd TypeScript med `strict: true` (om TypeScript används)
- Undvik `any` om det inte finns en konkret och dokumenterad anledning
- Föredra sund typdesign framför typassertioner (`as`)

### **Modularitet**
- Håll modulerna små och fokuserade
- Varje modul ska ha ett tydligt ansvarsområde
- Minimera beroenden mellan moduler
- Undvik cirkulära beroenden

### **Abstraktioner**
- Skapa abstraktioner först när behovet är tydligt
- Abstraktioner ska lösa konkreta problem
- Undvik abstraktioner för framtida behov som inte är bekräftade
- Nen abstraktion ska göra koden svårare att förstå

### **Extern Kommunikations**

**Komponenter kommunicerar ALDRIG direkt med externa system.**

✅ **Korrekt:**
```typescript
// Komponent anropar service
submitAnswer(answer)
```

❌ **Fel:**
```typescript
// Komponent pratar direkt med socket
socket.emit("SUBMIT_ANSWER", answer)
```

**Komponenter uttrycker applikationens intentioner via:**
- Service-gränsen
- Hook-gränsen
- Context-gränsen
- Query-gränsen

### **Miljövariabler**
- `VITE_*` variabler (eller motsvarande) är publika och får **aldrig** innehålla secrets
- Secrets bundlas **aldrig** in i frontend
- Använd lämpliga säkerhetsmekanismer för hantering av secrets

---

## 📦 DEPENDENCIES

### **Arbeta med dependencies**

Nya dependencies introduceras **endast** när:
- Befintliga verktyg eller plattforms-API:er inte rimligen kan lösa problemet
- Den löser ett konkret, dokumenterat behov
- Den introducerar inte betydande komplexitet
- Den påverkar inte negativt bundle size, säkerhet eller underhåll

### **Frågor att ställa före installation**

- Kan funktionaliteten implementeras med befintliga dependencies?
- Kan den implementeras med plattformens standard-API?
- Introducerar den betydande komplexitet?
- Påverkar den bundle size, säkerhet eller underhåll?
- Behöver konventioner eller dokumentation uppdateras?

### **Regel**

❌ En dependency får **INTE** introduceras enbart för att spara några rader kod.

---

## 🎨 DESIGN & UX PRINCIPER

- **Tillgänglighet** ska alltid beaktas (ARIA-labels, semantisk HTML, etc.)
- **Användartext** ska vara på **svenska** om inte applikationen explicit riktar sig till ett annat språk
- **Konsistent styling** med befintliga UI-komponenter och design system

---

## 💡 SAMMANFATTNING

| Princip | Beskrivning | Status |
| --- | --- | --- |
| Modulär struktur | Tydliga ansvarsområden, minima beroenden | Obligatorisk |
| TypeScript | Sträng typning, ingen `any` | Obligatorisk (om TS används) |
| Inga direkta extern kommunikation | Komponenter använder services | Obligatorisk |
| Säkra miljövariabler | Inga secrets i frontend | Obligatorisk |
| Medvetna dependency-val | Lös konkret behov | Obligatorisk |

---

*Se `rules/core-behavior.md` för vägledande principer.*
*Se projektspecifika AGENTS.md för teknikstack (React, Vite, etc.)*.

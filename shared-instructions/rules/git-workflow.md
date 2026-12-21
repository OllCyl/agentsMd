# Git Workflow - Versionhantering

---
**version:** 1.0.0
**typ:** Obligatorisk
**status:** Alltid aktiv
---

## 📝 COMMITS

### **Grundprinciper**

Varje commit ska:
- Representera **en** sammanhängande logisk ändring
- Ha ett **tydligt och meningsfullt syfte**
- Undvika **orelaterade modifieringar**
- Vara **liten nog att reviewa och förstå** oberoende
- Lämna applikationen i ett **valid state** (när praktiskt möjligt)

### **Vad en commit INTE ska vara**

❌ **Förbjuden:**
- Kombinera orelaterade features, refactorings, formatting changes eller dokumentationsändringar i en commit
- Skapa commits enbart för att registrera intermediär agent-aktivitet
- Stora commits som kräver rekonstruktion av hela utvecklingssessionen

### **Fokuserade commits**

✅ **Föredra:** Flera fokuserade commits som representerar distinkta logiska steg

**Exempel på bra commit-sekvens:**
```
feat: add room approval flow
test: add room approval scenarios
docs: update room user cases
```

---

## 🌿 BRANCHES

### **Innan ändringar påbörjas**

 Agent **måste** bestämma om arbetet ska ske i:
- **Aktuell branch** (default)
- **Separat branch** (för större ändringar)

**Fråga användaren:**
> "Ska förändringarna göras i den aktuella branchen eller i en separat branch?"

### **Branchhantering**

- **ÄNDRA INTE** branches (skapa, byta, döpa, ta bort) utan explicit användarinstruktion
- När branch är vald: **håll alla relaterade ändringar** i den branchen
- **Byta INTE** branch utan användarens godkännande

---

## ✅ INNAN COMMIT

### **Checklista före commit**

- [ ] **Inspektera ändringarna** - Verifiera att endast avsedda ändringar inkluderas
- [ ] **Verifiera att orelaterade ändringar INTE är inkluderade**
- [ ] **Kör relevanta tester och validering**
- [ ] **Bekräfta att commiten representerar den avsedda ändringen**
- [ ] **Använd en tydlig commit message** som beskriver ändringen

### **Commit Message**

**Format:** `<typ>: <beskrivning>`

**Exempel:**
- `feat: add user authentication`
- `fix: correct date formatting in report`
- `docs: update API documentation`
- `refactor: extract user service`
- `test: add validation tests`

---

## 🚫 ANVÄNDARÄNDRINGAR

### **Skydd av användarändringar**

- **Radera, skriv över eller modifiera ALDRIG** ocommittade användarändringar
- **Stoppa och fråga** om befintliga ändringar gör det kommande arbetet otydligt eller osäkert
- Beakta användarens ändringar som **heliga** - de är användarens arbete och intent

### **Om ocommittade ändringar finns**

1. **Analysera** - Förstå vad användaren har ändrat
2. **Fråga** - Om ändringarna påverkar det planerade arbetet, fråga användaren
3. **Samarbeta** - Arbeta tillsammans med användarens ändringar, inte mot dem

---

## 🎯 SAMMANFATTNING

| Princip | Beskrivning | Status |
| --- | --- | --- |
| Små, fokuserade commits | En ändring = en commit | Obligatorisk |
| Tydliga commit messages | Beskriv ändringen, inte processen | Obligatorisk |
| Explicit branch-val | Fråga användaren | Obligatorisk |
| Skydd av användarändringar | Aldrig modifiera ocommittade ändringar | Obligatorisk |

---

*Se `rules/core-behavior.md` för vägledande principer.*

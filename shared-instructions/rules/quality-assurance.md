# Quality Assurance - Kvalitetssäkring

---
**version:** 1.0.0
**typ:** Obligatorisk
**status:** Alltid aktiv
---

## 🎯 GRUNDLÄGGANDE VERIFERING

### **Principer**

- **Kvalitet är inte valfritt** - Grundläggande verifiering ska alltid genomföras
- **Testa tidigt, testa ofta** - Verifiera under utveckling, inte bara i slutet
- **Observerbart beteende förtestas** - Verifiera vad systemet gör, inte hur det gör det

### **Verifieringsnivåer**

1. **Manuell verifiering** - Alltid vid ändringar
2. **Automatiserade tester** - Om testlagret är aktiverat
3. **Kodgranskning** - All kod ska granskas

---

## ✅ MANUELL VERIFERING

### **Checklista före commit**

- [ ] **Funktionalitet** - Gör ändringen vad den ska?
- [ ] **Inga regressioner** - Bryter ändringen befintlig funktionalitet?
- [ ] **Gränssnitt** - Ser ändringen korrekt ut i alla relevanta vyer?
- [ ] **Felhantering** - Hanteras fel på ett lämpligt sätt?
- [ ] **Edge cases** - Empirisk test av ovanliga men möjliga scenarier

### **Verifiering av beteendeförändringar**

När beteendet ändras:
- Verifiera att det **nya beteendet** fungerar som avsett
- Verifiera att **befintligt beteende** inte påverkats negativt
- Verifiera att **dokumentationen** matchar det nya beteendet

---

## 🧪 AUTOMATISERADE TESTER (Opt-in)

### **När testlagret aktiveras**

Testlagret aktiveras när:
- Ett antal funktioner har byggts och verifierats manuellt
- Applikationens användardesign börjar kännas stabil
- Ändringar riskerar att förstöra beteende som redan fungerar

**Aktiveringen är ett medvetet beslut, INTE automatiskt.**

### **Testnivåer**

```
Unit
    ↓
Component
    ↓
Integration
    ↓
E2E
```

**Princip:** Nivåerna är kompletterande. Testet placeras på den **lägsta nivå** som tillförlitligt verifierar beteendet.

### **Vad tester ska verifiera**

Tester verifierar **observerbart beteende**:
- Användarens handling → förväntat resultat
- Request/event → response/broadcast
- State-transitions enligt definierade kontrakt
- Felhantering, timeout och disconnect

❌ **Tester ska INTE** låsas till privata implementationdetaljer.

---

## 🔍 KODGRANSKNING

### **Checklista för kodgranskning**

- [ ] ** Commits ** är små och fokuserade
- [ ] ** Commit messages ** är tydliga och beskrivande
- [ ] ** Ingen ** orelaterade ändringar är inkluderade
- [ ] ** Kod ** följer konventioner och standarder
- [ ] ** Dokumentation ** är uppdaterad
- [ ] ** Tester ** körs och passerar (om testlagret är aktiverat)

---

## 💡 SAMMANFATTNING

| Princip | Beskrivning | Status |
| --- | --- | --- |
| Alltid manuell verifiering | Grundläggande verifiering vid alla ändringar | Obligatorisk |
| Testlager aktiveras explicit | Medvetet beslut, inte automatiskt | Opt-in |
| Tester verifierar beteende | Observerbart beteende, inte implementation | Obligatorisk (om aktiverat) |
| Kodgranskning | All kod och dokumentation granskas | Obligatorisk |

---

*Se `rules/core-behavior.md` för vägledande principer.*
*Se `workflows/uc-driven-development.md` för UC-specifika testkrav.*

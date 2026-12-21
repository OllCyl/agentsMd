# Documentation - Dokumentationskrav

---
**version:** 1.0.0
**typ:** Obligatorisk
**status:** Alltid aktiv
---

## 📋 DOKUMENTATIONSKRAV

### **All ändring av beteende ska dokumenteras före implementation**

Innan en ändring implementeras ska följande dokumenteras:
- **Syfte** - Vad ska ändringen uppnå?
- **Förutsättningar** - Vilka förutsättningar måste vara uppfyllda?
- **Observerbart beteende** - Vad ska systemet göra från användarens perspektiv?
- **Berörda delar** - Vilka komponenter, system eller flöden påverkas?

### **Nya funktioner ska ha tydligt definierat syfte och förutsättningar**

Varje ny funktion ska dokumenteras med:
- Kort beskrivning av funktionens syfte
- Förutsättningar som måste vara uppfyllda
- Förväntat beteende och resultat
- Eventuella fel hantering och edge cases

### **Beteende ska beskriva observerbart beteende, inte implementation**

✅ **Korrekt:**
```
När användaren klickar på "Spara" skickas data till servern och användaren ser en bekräftelsemeddelande.
```

❌ **Fel:**
```
När onClick anropas i SaveButton-komponenten kallar den submitFunction som skickar en POST-request.
```

---

## 🔒 SYSTEMINVARIANTER

### **Definition**

Systeminvarianter är regler som **alltid** måste vara sanna, oavsett användarflöde eller systemstate.

### **Exempel på systeminvarianter**

- En användare får inte tillhöra flera aktiva sessioner samtidigt
- Ett avslutat arbetsflöde får inte återgå till ett aktivt state
- Servern är auktoritativ för applikationens state
- Klienten får inte självständigt besluta om serverns state-transition
- Privata data får inte exponeras genom publika gränssnitt

### **Regler för systeminvarianter**

1. **Dokumentera explicit** - Alla systeminvarianter ska dokumenteras
2. **Aldrig bryta** - Ett UC eller en ändring får INTE bryta mot en systeminvariant
3. **Ändra explicit** - Om en systeminvariant behöver ändras, ska detta ske som en **explicit arkitektonisk förändring**
4. **Verifiera** - Systeminvarianter ska kunna verifieras via tester eller manuell kontroll

---

## 🔄 SPÅRBARHET

### **Krav på spårbarhet**

- **Beteendeförändringar** ska kunna spåras till dokumenterade UC eller krav
- **Kodändringar** ska referera till relevanta UC, issue eller dokumentation
- **Tester** ska spåra till UC-varianter eller krav
- **Dokumentation** ska vara versionerad tillsammans med koden

### **Spårbarhetskedjan**

```
Användarkrav
    ↓
Användarfall (UC)
    ↓
Implementation
    ↓
Testfall
```

---

## 📝 BRANCHHANATERING OCH DOKUMENTATION

- **Dokumentation** ska uppdateras i samma branch som den relaterade koden
- **UC och dokumentation** ska uppdateras före eller tillsammans med implementation
- **Ändringar i dokumentation** ska granskas lika noggrant som kodändringar

---

## 🎯 SAMMANFATTNING

| Krav | Beskrivning | Status |
| --- | --- | --- |
| Dokumentera beteendeförändringar | Alltid före implementation | Obligatorisk |
| Definiera syfte och förutsättningar | För alla nya funktioner | Obligatorisk |
| Beskriva observerbart beteende | Ej implementation | Obligatorisk |
| Dokumentera systeminvarianter | Explicit och verifierbar | Obligatorisk |
| Säkerställa spårbarhet | UC → Kod → Test | Obligatorisk |

---

*Se `rules/core-behavior.md` för vägledande principer.*
*Se `workflows/uc-driven-development.md` för UC-specifika dokumentationskrav.*

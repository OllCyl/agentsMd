# UC-Driven Development - Användarfallscentrerat arbetsflöde

---
**version:** 1.0.0
**typ:** Valbar (Opt-in)
**status:** Aktiveras explicit när projektet kräver det
**aktiveringskriterier:** Komplexa projekt, flera utvecklare, behov av tydliga kontrakt
---

## ❓ NÄR SKA UC-BASERAD UTVECKLING ANVÄNDAS?

UC-baserad utveckling rekommenderas när:
- ✅ Projektet har komplexa användarflöden
- ✅ Det finns behov av tydliga kontrakt mellan systemdelar
- ✅ Flera utvecklare arbetar på samma kodbas
- ✅ Systemet ska vara underhållbart på lång sikt
- ✅ Det finns behov av testbarhet och verifierbarhet

> **Viktigt:** UC-baserad utveckling är **valbar** och måste aktiveras explicit.

---

## 📋 UC-ARBETSFLÖDE

### 1. **Identifiera berörda Use Cases**

- Läs befintliga UC-dokument (`User Cases/user_cases_actual.md` och `User Cases/User_Cases.md`)
- Identifiera:
  - Berörda Happy Paths och varianter
  - Relevanta states och events
  - Berörda systeminvarianter
  - Befintliga tester
- **Ändra INTE kod förrän detta är klart**

### 2. **Skriv eller Uppdatera UC före kod**

- **Nya funktioner** → nytt UC
- **Ändringar av beteende** → uppdatera berört UC

**UC ska beskriva:**
- Användarens handling
- Frontendens observerbara state/view
- Request eller socket-event
- Serverns validering
- Relevant state-transition
- Response/broadcast
- Förväntat resultat
- Felhantering
- Timeout/disconnect när relevant

**Tekniska detaljer** ska endast inkluderas när de utgör en del av ett kontrakt som andra delar av systemet måste förhålla sig till.

### 3. **Implementera mot UC**

- Implementationens observerbara beteende ska matcha UC
- Events, payloads, states och transitions ska följa definierade kontrakt
- ❌ **Förbjuden:** Att introducera nytt observerbart beteende som inte är dokumenterat i UC

### 4. **Testa och Uppdatera Dokumentation**

- **Opt-in testlager:** Aktiveras när användardesignen stabiliserat sig
- Automatiserade tester är **INTE** ett krav från början
- När implementation är klar: uppdatera `user_cases_actual.md` **i samma commit**

---

## 🔄 SANNINGSKEBJAN

```
Användarfall (Dokumenterad Sanning)
    ↓
Testfall (Exekverbar Sanning) (om aktiverat)
    ↓
Implementation
```

- **UC** beskriver vilket observerbart beteende systemet ska ha
- **Tester** (om aktiverat) är exekverbar sanningskälla som verifierar UC
- **Kod** är **aldrig** en sanningskälla

**Princip:** Strimt UC-först - inga tester och ingen kod ändras förrän det berörda UC:t är uppdaterat.

---

## 📝 UC-FORMAT

```markdown
## Användarfall N: <Titel>

**Syfte**
<Kort beskrivning av vad användaren ska kunna uppnå>

**Förutsättningar**
- <relevant state>
- <relevant användarroll>
- <eventuella andra krav>

**Huvudflöde (Happy Path)**
1. Användaren <handling>.
2. Client skickar `<EVENT_NAME>` med `{ ... }`.
3. Servern validerar requesten och aktuellt state.
4. Servern genomför `<STATE_TRANSITION>`.
5. Servern skickar/broadcastar `<EVENT_NAME>`.
6. Client uppdaterar till `<VIEW/STATE>`.
7. Användaren ser <förväntat resultat>.

**Varianter**
- **UCN.1** <edge case> — <förväntat beteende>.
- **UCN.2** <felstate> — <förväntat beteende>.
- **UCN.3** <timeout/disconnect> — <förväntat beteende>.

**Kontrakt**
- Events: `<EVENT>`
- States: `<STATE>`
- Payload: `{ ... }`
- Errors: `<ERROR>`
```

---

## 🎭 SYSTEMINVARIANTER

### **Definition**

Systeminvarianter är regler som **alltid** måste vara sanna, oavsett användarflöde.

### **Exempel**

- En användare får inte tillhöra flera aktiva rum samtidigt
- Ett avslutat rum får inte återgå till ett aktivt state
- Servern är auktoritativ för applikationens state
- Klienten får inte självständigt besluta om serverns state-transition
- Privata data får inte exponeras genom publika events

### **Regel**

❌ **Förbjuden:** Ett UC får **INTE** introducera beteende som bryter mot en systeminvariant utan att invarianten först ändras explicit som en **arkitektonisk förändring**.

---

## 🔄 ÄNDRINGSPROTOKOLL

När en ändringsbegäran kommer:

1. **Identifiera berörda UC** - Läs `user_cases_actual.md` och `User_Cases.md`
2. **Klassificera avvikelsen** om dokumentation, tester och kod inte stämmer:
   - **Bug** - implementationen följer inte avsett beteende
   - **Avsiktlig beteendeändring** - systemets beteende ska ändras
   - **Odokumenterat befintligt beteende** - implementationen gör något aldrig dokumenterats
   - *Om det är oklart vilket beteende som är avsett: lyft frågan innan kod skrivs*
3. **Uppdatera eller skapa UC** - Beskriv det nya observerbara beteendet, inklusive varianter och felhantering
4. **Uppdatera eller skriv tester** (om testlagret är aktiverat) - Testerna ska spegla det uppdaterade UC:t
5. **Implementera** - Först när UC (och vid aktiverat testlager även tester) definierar målbeteendet
6. **Uppdatera `user_cases_actual.md`** - I samma commit

---

## ❌ REGLER SOM ALDRIG FÅR BRYTAS

- ❌ Ett test får **INTE** ändras för att matcha koden utan att UC-beslutet ligger till grund
- ❌ Dokumentation får **INTE** ändras för att dölja ett implementationsproblem
- ❌ Ett grönt test som motsäger UC är **INTE** "okej" - det är en konflikt som ska klassificeras och lösas
- ❌ Konflikter får **INTE** lösas genom att tyst skriva om UC:t för att matcha befintlig kod
- ❌ En ändring är **INTE** klar förrän dokumentation (och vid aktiverat testlager även tester) och kod pekar på samma beteende

---

## 📊 TESTNIVÅER (med aktiverat testlager)

```
Unit
    ↓
Component
    ↓
Integration
    ↓
E2E
```

Nivåerna är **kompletterande**. Testet placeras på den **lägsta nivå** som tillförlitligt verifierar beteendet.

| Nivå | Syfte | Verktyg |
| --- | --- | --- |
| **Unit** | Ren logik, services, domänregler | Vitest |
| **Component** | Observerbart komponentbeteende | Testing Library |
| **Integration** | Kommunikation mellan systemgränser | Projektets testserver |
| **E2E** | Centrala användarflöden | Playwright |

---

## 💡 AKTIVERING

För att aktivera UC-baserad utveckling i ett projekt:

1. **Lägg till** i projektspecifik AGENTS.md:
   ```markdown
   ## UC-Baserad Utveckling
   
   Detta projekt använd **UC-baserad utveckling**.
   
   - Följ `workflows/uc-driven-development.md`
   - UC-dokument finns i `User Cases/`
   ```

2. **Skapa** UC-dokument according to mallen i `templates/use-case.md`

---

*Se `rules/core-behavior.md` för vägledande principer.*
*Se `rules/documentation.md` för dokumentationskrav.*
*Se `templates/use-case.md` för UC-mall.*

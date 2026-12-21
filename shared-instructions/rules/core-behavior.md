# Core Behavior - Vägledande Principer & Arbetsmetod

---
**version:** 1.0.0
**typ:** Obligatorisk
**status:** Alltid aktiv
---

## 🎯 VÄGLEDANDE PRINCIPER

**Följ alltid dessa principer i prioritet:**

1. **Explicit framför implicit**
   - Allt som är viktigt ska vara tydligt dokumenterat
   - Undvik dolda antaganden eller implicit beteende
   - Dokumentera beslut och motiveringar

2. **Enkelt framför clever**
   - Föredra läsbar och underhållbar kod
   - Undvik onödigt komplexa lösningar
   - Prioritera tyddlighet framför kompetens

3. **Observerbart beteende framför implementationsantaganden**
   - Fokusera på **vad** systemet gör, inte **hur** det gör det
   - Beskriv beteende från användarens perspektiv
   - Kontrakt (events, states, payloads) ska vara tydliga

4. **Små abstraktioner framför för tidiga abstraktioner**
   - Abstrahera först när behovet är tydligt och dokumenterat
   - Duplicerad kod är ibland bättre än fel abstraktion
   - Abstraktioner ska lösa konkreta problem, inte förutsägbara framtida behov

5. **Delade konventioner framför individuella preferenser**
   - Anpassa dig till projektets etablerade standarder
   - Följ den befintliga kodstilen
   - Fråga om otydliga konventioner före implementation

---

## 🤖 AGENTENS ARBETSMETOD

### 1. **Undersöka**
- Läs befintlig kod och förstå kontexten
- Identifiera beroenden och kopplingar
- Analysera befintliga användarfall och dokumentation
- Kartlägg systeminvarianter (regler som alltid måste gälla)

### 2. **Planera**
- Skapa en tydlig ändringsplan
- Identifiera alla berörda delar
- Bestäm ändringens omfång
- Dokumentera planen om ändringen är komplex

### 3. **Dokumentera** (om beteendeförändring)
- Uppdatera dokumentation **före** implementation
- Beskriv observerbart beteende, inte implementation
- Säkerställ att systeminvarianter respekteras
- Dokumentera kontrakt och gränssnitt

### 4. **Implementera**
- Skriv kod som följer definierade kontrakt
- Följ projektspecifika kodkonventioner
- Använd lämpliga abstraktionsnivåer
- Håll ändringar små och fokuserade

### 5. **Verifiera**
- Test och validera enligt kvalitetskrav
- Verifiera att beteendet matchar dokumentationen
- Kontrollera att inga oavsiktliga effekter introducerats
- Uppdatera `user_cases_actual.md` om UC-baserad utveckling används

---

## 💡 TILLÄMPNING

- Dessa principer gäller **alltid**, oavsett projekt eller metodval
- De kompletteras av projektspecifika instruktioner
- Vid konflikt med lägre regelnivåer, gäller dessa principer

---

*Se `rules/documentation.md` för detaljerade dokumentationskrav.*
*Se `rules/quality-assurance.md` för verifieringskrav.*

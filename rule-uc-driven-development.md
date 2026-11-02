---
description: "Användarfallscentrerat arbetssätt: ny och ändrad funktionalitet utgår från dokumenterade användarfall"
trigger: always_on
---

# Användarfallscentrerat arbetssätt

Nya eller ändrade funktioner utvecklas utifrån dokumenterade användarfall
(UC) och systeminvarianter, inte direkt utifrån befintlig implementation.

Kod beskriver hur systemet är implementerat.
Use cases beskriver vilket observerbart beteende systemet ska ha.

## Källor

Följande dokument används i prioritetsordning:

1. `User Cases/user_cases_actual.md` — dokumenterar aktuellt och
   verifierat beteende.
2. `User Cases/User_Cases.md` — ursprunglig funktionell specifikation.
3. `Development instructions/Architecture.md` — state machine,
   event contracts och arkitektoniska regler.

Om källorna motsäger varandra ska konflikten identifieras innan
implementation påbörjas.

`user_cases_actual.md` är den primära källan för hur systemet faktiskt
beter sig. Det innebär inte att befintlig implementation automatiskt är
korrekt — avvikelser klassificeras enligt
`rule-testing-change-management.md`.

## Grundprincip

Ingen ny funktion eller beteendeförändring implementeras innan det
berörda användarflödet är identifierat och dokumenterat.

Use cases ska beskriva observerbart beteende och användarens perspektiv.
De ska inte i onödan låsas till intern implementation.

Intern implementation får ändras utan att ett UC behöver ändras, så länge
det observerbara beteendet och definierade tekniska kontrakt förblir
oförändrade.

## Systeminvarianter

Systeminvarianter är regler som alltid måste vara sanna, oavsett vilket
användarflöde som körs.

Exempel:

- En användare får inte tillhöra flera aktiva rum samtidigt.
- Ett avslutat rum får inte återgå till ett aktivt state.
- Servern är auktoritativ för applikationens state.
- Klienten får inte självständigt besluta om serverns state-transition.
- En användare får endast utföra events som är giltiga i aktuellt state.
- Privata data får inte exponeras genom publika events.

Systeminvarianter dokumenteras i `Architecture.md` och gäller för
samtliga UC.

Ett UC får inte introducera ett beteende som bryter mot en
systeminvariant utan att invarianten först ändras som en explicit
arkitektonisk förändring.

## Process vid ny eller ändrad funktion

### 1. Identifiera berörda use cases

Läs relevanta delar av källorna ovan. Identifiera:

- berörda Happy Paths och varianter
- relevanta states och events
- berörda systeminvarianter
- befintliga tester

Ändra inte kod innan detta är gjort.

### 2. Skriv eller uppdatera UC före kod

Nya funktioner ska ha ett nytt UC. Ändringar av befintligt beteende ska
uppdatera det berörda UC:t.

UC ska beskriva:

- användarens handling
- frontendens observerbara state/view
- request eller socket-event
- serverns validering
- relevant state-transition
- response/broadcast
- förväntat resultat
- felhantering
- timeout/disconnect när relevant

Tekniska detaljer ska endast inkluderas när de utgör en del av ett
kontrakt som andra delar av systemet måste förhålla sig till.

### 3. Implementera mot UC

Implementationens observerbara beteende ska uppfylla UC. Events,
payloads, states och state-transitions ska följa definierade kontrakt.

Implementation får inte introducera ett nytt observerbart beteende som
inte är dokumenterat i ett UC, om inte beteendet är rent internt och
saknar konsekvens för systemets kontrakt eller användarflöde.

### 4. Testa och uppdatera actual-dokumentation

Automatiserade tester är ett opt-in-lager som aktiveras när
användardesignen stabiliserat sig — inte ett krav från början. Test- och
ändringsprocessen — aktiveringskriterier, testnivåer, sanningskälla,
konfliktklassificering och regeln om att UC alltid ändras före test och
kod — beskrivs i `rule-testing-change-management.md`.

När implementation (och vid aktiverat testlager även tester) är färdiga
uppdateras `User Cases/user_cases_actual.md` i samma ändring.

## Format för användarfall

Användarfall skrivs i markdown och sparas i katalogen `User Cases/` under
projektets root.

```markdown
## Användarfall N: <Titel>

**Syfte**

<Kort beskrivning av vad användaren ska kunna uppnå.>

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

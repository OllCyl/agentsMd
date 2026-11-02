---
description: "Testlager (opt-in): aktiveras när användardesignen stabiliserat sig; testfall är då exekverbar sanningskälla och UC ändras alltid före test och kod"
trigger: always_on
---

# Tester och ändringshantering

## Syfte

Metoden beskriver när automatiserade tester införs, hur tester förhåller
sig till användarfall och kod, och vilken ordning som gäller när
beteendet ska ändras.

## När testlagret aktiveras

Automatiserade tester införs inte från början. En demo-applikation byggs
först utifrån användarfall, och de första UC:na körs och utvärderas
manuellt.

Testlagret aktiveras när:

- ett antal UC har byggts och verifierats manuellt
- applikationens användardesign börjar kännas stabil
- ändringar riskerar att förstöra beteende som redan fungerar

Aktiveringen är ett medvetet beslut, inte ett automatiskt steg. Ändra
inte bara på att skriva tester — dokumentera i projektet att testlagret
är påslaget.

### Utan testlagret

- UC-dokumentationen är den enda sanningskällan.
- Ändringar följer: uppdatera/skapa UC → implementera → uppdatera
  `user_cases_actual.md`.
- Manuell verifiering av berörda flöden räcker.

### Med testlagret

- Sanningskedjan nedan gäller fullt ut för de delar som täcks av tester.
- Delar utan testtäckning följer fortfarande UC-first-principen mot
  `user_cases_actual.md`.

## Sanningskedjan

```text
Användarfall (dokumenterad sanning)
        ↓
Testfall (exekverbar sanning)
        ↓
Implementation
```

- **Användarfallen** beskriver vilket observerbart beteende systemet ska
  ha. Se `rule-uc-driven-development.md`.
- **Testfallen** är den exekverbara sanningskällan: de kodifierar UC:ns
  Happy Paths och varianter till automatiska verifieringar.
- **Implementationen** är inte en sanning. Kod kan vara fel även när den
  fungerar.

Strikt UC-först: inga tester och ingen kod ändras förrän det berörda UC:t
är uppdaterat — eller ett nytt UC har skapats om ändringen inte passar
något befintligt.

## Testnivåer

```text
Unit
  ↓
Component
  ↓
Integration
  ↓
E2E
```

Nivåerna är kompletterande. Testet placeras på den lägsta nivå som
tillförlitligt verifierar beteendet.

- **Unit tests** — ren logik, services och domänregler. Frontend: Vitest.
  Backend-domänlogik testas direkt utan transportlager.
- **Component tests** — observerbart komponentbeteende via
  Testing Library, inte implementationdetaljer.
- **Integration tests** — kommunikation mellan systemgränser. För
  Socket.IO-appar: riktig testserver och riktig socket.io-client, inte
  enbart mockade unit tests.
- **E2E tests** — centrala användarflöden via Playwright. Motsvarar
  viktiga UC, inte en kopia av varje unit/component-test.

Varje UC-variant ska kunna spåras till ett eller flera tester. Ett UC
behöver inte motsvara exakt ett test.

## Vad testerna verifierar

Tester verifierar observerbart beteende:

- användarens handling → förväntat resultat
- request/event → response/broadcast
- state-transitions enligt definierade kontrakt
- felhantering, timeout och disconnect där UC kräver det

Tester ska inte låsas till privata implementationdetaljer när det går
att verifiera beteendet istället. Vid mockad socket.io-client injiceras
servermeddelanden genom projektets mock-mekanism (`__mocks__/`,
`vi.mock(...)`).

## Ändringsprotokoll

När en ändringsbegäran kommer:

1. **Identifiera berörda UC.** Läs `user_cases_actual.md` och
   `User_Cases.md`. Ändra inget annat än.
2. **Klassificera avvikelsen** om dokumentation, tester och kod inte
   stämmer överens:
   - **Bug** — implementationen följer inte avsett beteende.
   - **Avsiktlig beteendeändring** — systemets beteende ska ändras.
   - **Odokumenterat befintligt beteende** — implementationen gör något
     som aldrig dokumenterats.
   Är det oklart vilket beteende som är avsett: lyft frågan innan kod
   skrivs.
3. **Uppdatera eller skapa UC.** Beskriv det nya observerbara beteendet,
   inklusive varianter och felhantering.
4. **Uppdatera eller skriv tester** (om testlagret är aktiverat).
   Testerna ska spegla det uppdaterade UC:t — gärna failande före
   implementationen.
5. **Implementera.** Först när UC — och vid aktiverat testlager även
   tester — definierar målbeteendet.
6. **Uppdatera `user_cases_actual.md`** i samma ändring, så att
   dokumentation, tester och kod aldrig lämnas medvetet inkonsekventa.

## Regler som inte får brytas

- Ett test får inte ändras för att matcha koden utan att UC-beslutet
  ligger till grund.
- Dokumentation får inte ändras för att dölja ett implementationsproblem.
- Ett grönt test som motsäger UC är inte "okej" — det är en konflikt som
  ska klassificeras och lösas.
- Konflikter får inte lösas genom att tyst skriva om UC:t för att matcha
  befintlig kod.
- En ändring är inte klar förrän dokumentation — och vid aktiverat
  testlager även tester — och kod pekar på samma beteende.

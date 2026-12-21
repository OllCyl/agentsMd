# Use Case - Mall

---
**version:** 1.0.0
**mall för:** Standardiserat användarfall
**användning:** Skapa UC-dokument i `User Cases/` katalogen
**format:** Markdown
---

## 📋 INSTRUKTION

**Använd denna mall för att dokumentera användarfall.**

- **Ett UC = ett dokument** per användarfall
- **Filnamn:** `uc-<nummer>-<beskrivande-namn>.md`
- **Placering:** `User Cases/` katalogen

---

## UC-[NUMMER]: [TITEL]

**Status:** [Draft/Under Review/Approved/Deprecated]
**Prioritet:** [High/Medium/Low]
**Komplexitet:** [Low/Medium/High]
**Berörda system:** [Lista]
**Berörda användarroller:** [Lista]

---

## 🎯 SYFTE

[Kort beskrivning av vad användaren ska kunna uppnå med detta användarfall.]

**Mål:** [Vad är det övergripande målet?]

---

## 📌 FÖRUTSÄTTNINGAR

- [ ] [Förutsättning 1]
- [ ] [Förutsättning 2]
- [ ] [Förutsättning 3]

**Exempel:**
- Användaren är inloggad
- Användaren har behörighet [X]
- Systemet är i state [Y]

---

## 🟢 HUVUDFLÖDE (Happy Path)

1. **Användaren** [handling]
2. **Client** skickar `[EVENT_NAME]` med `{ [payload] }`
3. **Servern** validerar requesten och aktuellt state
4. **Servern** genomför `[STATE_TRANSITION]`
5. **Servern** skickar/broadcastar `[EVENT_NAME]` med `{ [payload] }`
6. **Client** uppdaterar till `[VIEW/STATE]`
7. **Användaren** ser `[förväntat resultat]`

---

## 🟡 VARIANTER

### UC-[NUMMER].1 [Edge Case]

**Förutsättning:** [Vad som orsakar varianten]
**Huvudflöde:**
1. [Steg 1]
2. [Steg 2]
... 
**Resultat:** [Förväntat beteende]

### UC-[NUMMER].2 [Felstate]

**Förutsättning:** [Felaktig input/state]
**Huvudflöde:**
1. [Steg 1]
2. [Felmeddelande visas]
... 
**Resultat:** [Användaren får feedback om felet]

### UC-[NUMMER].3 [Timeout/Disconnect]

**Förutsättning:** [Nätverksproblem/timeout]
**Huvudflöde:**
1. [Steg 1]
2. [Timeout detekteras]
3. [Återställningsmekanism aktiveras]
... 
**Resultat:** [Systemet återgår till säkert state]

---

## 📜 KONTRAKT

### Events

| Event | Typ | Payload | Beskrivning |
| --- | --- | --- | --- |
| `[EVENT_NAME]` | [Request/Response/Broadcast] | `{...}` | [Beskrivning] |

### States

| State | Beskrivning | Övergångar |
| --- | --- | --- |
| `[STATE_NAME]` | [Beskrivning] | [Från → Till] |

### Payload

```typescript
// Request payload
type [EventName]Payload = {
  [field1]: [type];
  [field2]: [type];
  // ...
};

// Response payload
type [EventName]Response = {
  [field1]: [type];
  // ...
};
```

### Errors

| Error | Kod | Beskrivning | HTTP Status |
| --- | --- | --- | --- |
| `[ERROR_NAME]` | `[KOD]` | [Beskrivning] | [400/401/403/404/500] |

---

## 🔒 SYSTEMINVARIANTER

[Liste eventuella systeminvarianter som är specifika för detta UC]

**Exempel:**
- En användare får endast utföra detta event i state [X]
- Data måste valideras enligt schema [Y]
- Åtgärden kan inte ångras

---

## 🎭 EXEMPEL

### Input

```json
{
  "field1": "value1",
  "field2": "value2"
}
```

### Utförande

1. [Steg för steg beskrivning]

### Output

```json
{
  "result": "success",
  "data": {...}
}
```

---

## 📝 ANTAGANDEN

- [ ] [Antagande 1]
- [ ] [Antagande 2]

---

## 🔍 ÖPPNA FRÅGOR

- [ ] [Fråga 1]
- [ ] [Fråga 2]

---

## 📚 RELATERAD DOKUMENTATION

- [Länk till relaterat UC]
- [Länk till arkitekturdokumentation]
- [Länk till API-dokumentation]

---

## 🏷️ METADATA

| Fält | Värde |
| --- | --- |
| **Skapad** | [Datum] |
| **Skapare** | [Namn] |
| **Senast uppdaterad** | [Datum] |
| **Uppdaterad av** | [Namn] |
| **Version** | [1.0] |

---

*Använd denna mall för alla användarfall.*
*Ta bort sektioner som inte är relevanta för det specifika UC:t.*

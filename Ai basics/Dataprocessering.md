# Datapreparering för LLM-appar, arbetsflöden och agenter

*En praktisk introduktion – från dokument till tillförlitliga AI-svar*

## Så använder du guiden

Guiden är uppdelad i tre delar:

1. **Grunderna:** vad datapreparering är och hur information blir till ett AI-svar.
2. **Praktiska beslut:** hur man väljer en rimlig lösning och håller informationen aktuell.
3. **Teknisk fördjupning:** hur sökning, indexering och kvalitetsmätning fungerar.

Du behöver inte läsa den tekniska fördjupningen för att förstå huvudprinciperna. Om du redan arbetar med söksystem kan du gå direkt till del 3.

## Del 1. Grunderna

### 1. Vad är datapreparering?

Datapreparering innebär att göra information **läsbar, organiserad, sökbar och tillförlitlig** för ett AI-system. Informationen kan komma från PDF-filer, Word-dokument, databaser, webbsidor eller andra källor.

Tänk dig att ett företag vill ha en AI-assistent som kan svara på frågor om sina produktmanualer. För att ge ett bra svar måste systemet kunna:

1. Hämta rätt manual.
2. läsa texten, även om den exempelvis ligger i en PDF eller en skannad sida.
3. identifiera vilken produkt och version manualen gäller.
4. hitta avsnittet som besvarar frågan.
5. skicka relevant information till AI-modellen.
6. se till att en gammal manual inte används efter att den har ersatts.

Det är detta arbete som dataprepareringen och informationshämtningen tillsammans möjliggör.

### 2. Ett exempel från början till slut

En användare frågar: **”Vilken säkring ska jag använda i produkt X?”** Företaget har flera manualer, och en äldre manual anger en annan säkring än den nyare.

**Steg 1 – Källan**

Systemet hämtar manualerna från företagets dokumentlager.

**Steg 2 – Läsbar text**

Texten extraheras. Sidnummer, tabeller och annan struktur bevaras där det behövs.

**Steg 3 – Organisation**

Varje manual får exempelvis ett dokument-ID, produkt-ID, versionsnummer och status.

**Steg 4 – Sökning**

Systemet hittar avsnittet som beskriver säkringen och kontrollerar att det gäller rätt produkt och aktuell version.

**Steg 5 – AI-svar**

Det relevanta avsnittet skickas till modellen. Modellen formulerar ett svar med hänvisning till källan.

**Steg 6 – Uppdatering**

När en ny manual publiceras uppdateras dokumentet och sökindexet. Den gamla versionen får inte längre dyka upp som gällande instruktion.


Grundprincipen är enkel: **modellen kan bara använda det underlag den får tillgång till, och ett välformulerat svar är inte i sig ett bevis på att underlaget var rätt.**

### 3. Två olika uppgifter: förbereda och hitta

Det är viktigt att skilja mellan två delar av arbetet:

- **Datapreparering:** göra källinformationen läsbar, strukturerad och uppdateringsbar.
- **Informationshämtning:** välja ut den information som är relevant när en fråga ställs.

De samverkar, men löser olika problem. En perfekt extraherad manual hjälper föga om sökningen inte hittar den. En avancerad sökmotor kan å andra sidan inte reparera information som saknas eller har extraherats fel.

### 4. Måste man bygga ett avancerat system?

Nej. Börja med den enklaste lösning som uppfyller kraven.

| Alternativ | Hur det fungerar | Passar när | Begränsning |
|---|---|---|---|
| Skicka dokument direkt | Relevanta dokument skickas direkt till modellen. | Informationen är liten, stabil och lätt att välja ut. | Svårare när dokumenten är många eller långa. |
| Fulltextsökning | Systemet hittar dokument utifrån ord, fraser och metadata. | Exakta termer, produkt-ID:n eller paragrafnummer är viktiga. | Kan missa innehåll som uttrycks med andra ord. |
| Semantisk sökning | Systemet söker efter innehåll som liknar frågan i betydelse. | Användare formulerar sig ofta annorlunda än källorna. | Kräver fler komponenter och kvalitetskontroll. |
| Hybrid sökning | Fulltextsökning och semantisk sökning kombineras. | Både exakta termer och betydelse är viktiga. | Kräver utvärdering och mer inställning. |

En stor modell gör inte automatiskt ett stort dokumentsystem onödigt. Och en stor mängd dokument betyder inte automatiskt att semantisk sökning behövs. Valet bör avgöras av faktiska frågor, krav och uppmätta resultat.

### 5. Sex typer av funktionalitet

Följande nivåer är ett **praktiskt ramverk, inte en officiell standard**. De beskriver funktioner som kan införas vid behov. De är inte en obligatorisk trappa, och alla system behöver inte alla nivåer.

| Nivå | Funktion | Exempel i produktmanualen | Vilket problem den hjälper till att lösa |
|---|---|---|---|
| 0 | Direkt kontext | Skicka en utvald manual till modellen. | Enkelt att komma igång. |
| 1 | Normalisering | Extrahera text och ta bort återkommande sidhuvuden. | Gör materialet mer läsbart och konsekvent. |
| 2 | Struktur och metadata | Spara produkt-ID, dokumenttyp, version och status. | Gör dokument lättare att identifiera, filtrera och uppdatera. |
| 3 | Sökindexering | Hitta relevanta avsnitt, även när frågan använder andra ord. | Förbättrar informationshämtningen. |
| 4 | Automatisk berikning | Märk upp dokument med ämne eller produkttyp. | Gör kategorisering och filtrering enklare. |
| 5 | Relationsmodellering | Koppla produkter till reservdelar, kompatibilitet och krav. | Hjälper systemet att följa samband mellan objekt. |

**Kom ihåg:** högre nivå betyder fler möjligheter – inte automatiskt bättre resultat. En välskött dokumentdatabas med bra fulltextsökning kan vara mer lämplig än en kunskapsgraf för ett enkelt användningsfall.

### Kontrollera din förståelse

- Varför räcker det inte att modellen är kraftfull om den får fel manual?
- Vad är skillnaden mellan att förbereda information och att hitta information?
- När kan fulltextsökning vara tillräcklig?

## Del 2. Praktiska beslut och underhåll

### 6. Vad avgör hur avancerad lösningen behöver vara?

Fyra faktorer är särskilt viktiga:

| Faktor | Enklare situation | Mer krävande situation |
|---|---|---|
| Informationsmängd | Ett fåtal dokument. | Hundratusentals eller miljontals dokument. |
| Förändringstakt | Dokument ändras sällan. | Information ändras ofta och måste uppdateras snabbt. |
| Precision | Relevant bakgrund räcker. | Rätt uppgift, version och källa måste identifieras. |
| Spårbarhet | Ett användbart svar räcker. | Svaret måste kopplas till rätt källa och version. |

Antalet dokument är bara en del av bilden. Trettio dokument som ändras flera gånger om dagen kan vara mer krävande än tiotusen stabila dokument.

### 7. Tre typfall – och var man börjar

I stället för att välja arkitektur enbart efter antal dokument, utgå från hur informationen ska användas.

**Typfall A: Få och stabila dokument**

Exempel: tio interna riktlinjer som sällan ändras. Börja med att extrahera text, ge dokumenten tydliga namn och skicka relevanta delar direkt till modellen. Lägg till sökning först om det blir svårt att välja rätt material.

**Typfall B: Många dokument eller många olika frågor**

Exempel: tiotusentals produktmanualer. Använd stabila dokument-ID:n, metadata och ett sökindex. Mät om fulltextsökningen hittar relevanta avsnitt. Om den missar innehåll på grund av varierande formuleringar, utvärdera semantisk eller hybrid sökning.

**Typfall C: Få dokument men höga krav på aktualitet**

Exempel: trettio säkerhetsinstruktioner som ändras dagligen. Prioritera versionshantering, kontrollerade uppdateringar och tester som visar att gamla instruktioner inte längre används. En större modell kan inte kompensera för en inaktuell källa.

### 8. Modellstorlek, modellkapacitet och kontextfönster

Dessa tre begrepp hänger ihop men betyder olika saker.

- **Modellstorlek:** antal parametrar, när det är känt. Det är en grov storleksindikator, inte ett kvalitetsbetyg.
- **Modellkapacitet:** hur väl modellen utför uppgifter som instruktionstolkning, analys och resonemang.
- **Kontextfönster:** mängden text och andra indata som modellen kan ta emot i ett sammanhang, vanligen mätt i tokens.

Ett större kontextfönster kan göra det möjligt att skicka fler eller längre dokument på en gång. Det garanterar inte att modellen hittar varje relevant detalj. På samma sätt kan en större modell förbättra analysen, men den löser inte automatiskt problem med datakvalitet, åtkomst eller versionshantering.

Kontextgränser varierar mellan modeller och tjänster. Kontrollera alltid gränsen för den modell som faktiskt ska användas i stället för att utgå från generella storleksklasser.

### 9. Uppdateringar: den del som lätt underskattas

Att läsa in ett dokument första gången är ofta enkelt. Svårigheterna uppstår när det ändras, flyttas, tas bort eller ersätts.

Fortsätt med exemplet: manual version 2 ersätts av version 3. Ett robust flöde behöver:

1. upptäcka ändringen,
2. identifiera dokumentet och den nya versionen,
3. extrahera och normalisera texten på nytt,
4. uppdatera dokumentet och dess metadata,
5. uppdatera sökindex och andra berörda dataobjekt,
6. verifiera att version 3 hittas och att version 2 inte längre används som aktuell instruktion.

```mermaid
flowchart TD
    A[Ändring upptäcks] --> B[Identifiera dokument och version]
    B --> C[Extrahera och normalisera]
    C --> D[Uppdatera dokument och metadata]
    D --> E[Uppdatera sökindex och berörda data]
    E --> F[Testa att ny version används]
    F --> G[Kontrollera att gammal version inte används felaktigt]
```

I en verklig lösning behöver flödet också hantera misslyckade körningar, dubbla händelser och uppdateringar som kommer i fel ordning.

| Funktion | Vad som behöver uppdateras | Vanlig risk |
|---|---|---|
| Direkt kontext | Dokumentet som väljs inför varje fråga. | En gammal kopia används. |
| Normalisering | Den extraherade texten. | Formatändringar eller OCR ger felaktig text. |
| Struktur och fulltext | Dokumentpost, metadata och fulltextindex. | Fel version eller gamla poster blir kvar. |
| Semantisk sökning | Textsegment, embeddings och sökindex. | Gamla vektorer ligger kvar eller indexet blir inkonsekvent. |
| Automatisk berikning | Taggar, klassificeringar och extraherade entiteter. | Etiketter blir inaktuella eller felaktiga. |
| Relationsmodellering | Relationer och beroenden mellan objekt. | En ändring påverkar fler objekt än själva källdokumentet. |

En ändrad pipeline eller embeddingmodell kan också kräva att befintliga dokument bearbetas på nytt, även om källorna är oförändrade. Vektorer från olika embeddingmodeller är normalt inte direkt utbytbara.

### 10. En enkel startarkitektur

För många interna AI-assistenter är följande en rimlig första version:

```mermaid
flowchart LR
    A[Källdokument] --> B[Extrahera och normalisera]
    B --> C[Dokumentlager med ID och metadata]
    C --> D[Fulltextindex]
    D --> E[Sök och filtrera]
    E --> F[Skicka relevanta avsnitt till modellen]
    F --> G[Svar med källhänvisning]
    H[Kontrollerade uppdateringar] --> C
```

Den ger en grund för sökning, filtrering, versionshantering och källhänvisningar. Om tester visar att fulltextsökningen missar relevant information kan semantisk sökning läggas till. Om information behöver kategoriseras automatiskt kan berikning införas. Om uppgiften kräver att systemet följer många samband mellan objekt kan en kunskapsgraf bli motiverad.

### Kontrollera din förståelse

- Vilket av de tre typfallen liknar ditt användningsområde mest?
- Varför kan uppdateringshantering vara viktigare än avancerad sökning?
- Vilka tester skulle visa att den gamla manualen inte längre används?

## Del 3. Teknisk fördjupning

### 11. Vad betyder chunking och embeddings?

Två begrepp som ofta förekommer tillsammans är **chunking** och **embeddings**. De gör olika saker.

- **Chunking:** att dela upp ett dokument i mindre textsegment.
- **Embeddings:** numeriska representationer av text som kan användas för att jämföra semantisk likhet, alltså ungefär hur nära innehåll ligger varandra i betydelse.

Exempel: en manual på 200 sidor kan delas upp i segment efter rubriker eller avsnitt. Varje segment kan få en embedding som används vid sökning. När användaren frågar om överhettning kan systemet hitta ett avsnitt om temperaturproblem även om frågan inte innehåller exakt samma ord.

Chunking och embeddings används ofta tillsammans, men de är inte samma sak. Man kan dela upp dokument utan embeddings och använda fulltextsökning utan vektorsökning. Segmentens storlek och gränser påverkar vad som hittas; de bör därför testas med riktiga frågor.

### 12. Vad är hybrid sökning?

Hybrid sökning kombinerar vanligen två metoder:

1. **Lexikal sökning**, exempelvis BM25, som letar efter ord och termer i texten.
2. **Semantisk sökning**, som använder embeddings för att hitta innehåll med liknande betydelse.

Detta är användbart eftersom vissa frågor kräver exakta träffar – exempelvis ett produktnummer – medan andra uttrycks med andra ord än källan. Resultaten kan kombineras med en metod som Reciprocal Rank Fusion (RRF) och vid behov sorteras om av en **reranker**, en modell som bedömer vilka träffar som bäst svarar på frågan.

Komponenterna bör inte läggas till av slentrian. Jämför sökresultaten med en enkel baslinje och behåll bara det som ger en mätbar förbättring.

### 13. Automatisk berikning och kunskapsgrafer

**Automatisk berikning** innebär att systemet lägger till information som inte uttryckligen finns som färdiga metadatafält. Exempel är ämnesetiketter, sammanfattningar eller identifierade produktnamn. Resultatet kan vara fel och behöver därför kontrolleras eller utvärderas.

En **kunskapsgraf** representerar objekt och relationer mellan dem. Exempel:

```text
Produkt X ──har manual──> Manual version 3
Produkt X ──använder──> Säkring A
Säkring A ──uppfyller krav──> Standard B
```

Det kan vara värdefullt när frågor kräver att systemet följer flera relationer, beroenden eller kompatibilitetskrav. Om användarna bara behöver hitta ett stycke i en manual kan en kunskapsgraf däremot vara onödigt komplicerad.

### 14. Bygg- och underhållskomplexitet

Skalan nedan uppskattar den samlade komplexiteten i att både bygga och löpande underhålla en lösning. Den är kvalitativ, inte en empiriskt uppmätt branschstandard. Den faktiska nivån beror bland annat på datakällor, volym, krav och om tjänsterna är hanterade eller driftas internt.

| Funktion | Stabil data: bygga och underhålla | Data som ändras ofta: bygga och underhålla |
|---|---:|---:|
| Direkt kontext | 1 | 2 |
| Normalisering | 2 | 3 |
| Dokument, metadata och fulltext | 2 | 3 |
| Chunking, embeddings och vektorsökning | 3 | 4 |
| Klassificering och berikning | 4 | 4–5 |
| Kunskapsgraf och beroenden | 4–5 | 5 |

Skala: 1 = låg komplexitet, 5 = hög komplexitet. Intervall används där byggande och löpande underhåll kan ha olika komplexitet.

Komplexiteten ökar framför allt när systemet måste uppdatera flera komponenter konsekvent, hantera fel och kontrollera kvaliteten i automatiskt skapade data.

### 15. Hur mäter man kvalitet?

Att dokument har lästs in betyder inte att systemet fungerar. Mät varje del separat.

| Område | Exempel på mått | Vad det visar |
|---|---|---|
| Extraktion och normalisering | Extraktionsgrad, OCR-fel, dubblettgrad | Om texten har hämtats och städats korrekt. |
| Dokumentstruktur | Fullständiga metadata, giltiga ID:n, saknade fält | Om dokumenten är identifierbara och hanterbara. |
| Sökning | Precision@k, Recall@k, MRR, nDCG@k | Om relevanta dokument hittas och hamnar tillräckligt högt. |
| Automatisk berikning | Precision, recall och F1 | Om etiketter och extraherad information stämmer. |
| Kunskapsgraf | Precision och recall för relationer, brutna relationer | Om sambanden är korrekta och sammanhängande. |
| Uppdateringar | Uppdateringsfördröjning, lyckade körningar, inaktuella poster | Om ändringar slår igenom korrekt och i tid. |
| AI-svar | Korrekthet, relevans, källförankring, obestyrkta påståenden | Om modellen använder underlaget tillförlitligt. |
| Drift | Svarstid, felfrekvens, kostnad per fråga, tillgänglighet | Om lösningen fungerar effektivt i praktiken. |

Om du börjar från noll, fokusera först på två frågor:

1. Hittar systemet rätt avsnitt för ett urval av verkliga användarfrågor?
2. Svarar modellen korrekt utifrån det avsnittet och hänvisar den till rätt källa?

Bra sökresultat garanterar inte korrekta AI-svar. Korrekt information i källorna garanterar inte heller att den senaste versionen används. Sökning, källkvalitet, uppdateringar och slutliga svar behöver därför utvärderas separat.

### 16. Ordlista

| Begrepp | Kort förklaring |
|---|---|
| **Datapreparering** | Att göra data läsbar, strukturerad och användbar för ett system. |
| **Metadata** | Information om ett dokument, exempelvis ID, datum, produkt eller version. |
| **OCR** | Teknik som omvandlar text i bilder eller skannade dokument till maskinläsbar text. |
| **Fulltextsökning** | Sökning som matchar ord och uttryck i text. |
| **Semantisk sökning** | Sökning efter innehåll som liknar frågan i betydelse. |
| **Chunking** | Uppdelning av text i mindre segment. |
| **Embedding** | Numerisk representation av text som kan användas för jämförelser i betydelse. |
| **Vektordatabas** | Databas eller index som lagrar vektorer och möjliggör sökning efter likhet. |
| **Hybrid sökning** | Kombination av exempelvis fulltextsökning och semantisk sökning. |
| **Reranker** | Komponent som bedömer och sorterar om redan framtagna sökträffar. |
| **Kontextfönster** | Mängden information modellen kan ta emot i ett sammanhang. |
| **Kunskapsgraf** | Representation av objekt och relationerna mellan dem. |
| **Källförankring** | Att ett AI-svar stöds av identifierbara källor. |
| **Proveniens** | Uppgifter om var information kommer ifrån och hur den har förändrats. |

## Sammanfattning: en praktisk beslutsordning

| Fråga | Börja med | Gå vidare om det inte räcker |
|---|---|---|
| Kan systemet läsa informationen? | Extraktion och normalisering. | Förbättra parsning, OCR och struktur. |
| Kan systemet hitta rätt dokument? | ID:n, metadata och fulltextsökning. | Förbättra indexering, filtrering eller sökstrategi. |
| Missar sökningen innehåll som uttrycks på andra sätt? | Mät relevansen i sökresultaten. | Utvärdera semantisk eller hybrid sökning. |
| Behöver innehåll kategoriseras automatiskt? | Kontrollera om metadata och regler räcker. | Inför klassificering eller entitetsigenkänning. |
| Behöver systemet följa relationer mellan objekt? | Bedöm om metadata och vanlig sökning räcker. | Överväg relationsmodellering eller kunskapsgraf. |
| Slår ändringar igenom säkert? | Testa versioner, borttagningar och uppdateringsflöden. | Inför loggning, validering, återförsök och inkrementell bearbetning. |
| Är svaren tillförlitliga? | Utvärdera sökning och AI-svar separat. | Förbättra källurval, rangordning och kvalitetssäkring. |

**Slutprincip:** Datapreparering är inte ett mål i sig. Målet är att AI:n ska kunna använda rätt information, i rätt version, med tillräcklig kvalitet och till rimlig kostnad.

Börja enkelt. Mät vad som inte fungerar. Bygg ut först när det finns ett konkret behov.

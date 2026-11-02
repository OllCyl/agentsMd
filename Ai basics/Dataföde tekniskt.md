
# LLM-anpassad datapreprocessing för RAG

## 1. Introduktion

Detta dokument beskriver hur filbaserad råinformation förbereds för användning i en LLM-baserad söktjänst, exempelvis en RAG-lösning (*Retrieval-Augmented Generation*).

Målet är att språkmodellen (LLM) ska kunna ge svar som bygger på kvalitetssäkrad och relevant verksamhetsinformation, i stället för att enbart förlita sig på sin generella träningsdata. Flödet omfattar både traditionellt dataarbete och LLM-nära funktioner såsom chunkning, embeddings, hybridsökning, sammanfattningar och utvärdering av RAG-svar.

Data lagras och kvalitetssäkras först i **datalagret**. Därefter omvandlas informationen till sökbar kunskap i **kunskapslagret**. **Integrationslagret** gör kunskapen tillgänglig för söktjänsten, medan **modellagret** tillhandahåller språk- och embeddingmodeller. **Plattformslagret** stödjer säkerhet, drift, loggning, utvärdering och styrning.

## 2. Översikt över flödet

Följande diagram illustrerar hur råinformation omvandlas till kvalitetssäkrad och sökbar kunskap för en RAG-lösning.

```mermaid
flowchart LR
    A["1. Källdata<br/>Filbaserad råinformation"]

    subgraph DL["Datalagret – tillförlitlig information"]
        B["2. Extrahera och strukturera<br/>ETL · filtolkning · datamodell"]
        C["3. Standardisera värden<br/>Taxonomier · mappningsregler"]
        D["4. Koppla ihop information<br/>Entitetsmappning · fuzzy matching"]
        E["5. Skapa sökord och metadata<br/>Taggar · stoppordslistor"]
        F["6. Kontrollera datakvalitet<br/>Validering · kvalitetsflaggor"]
    end

    subgraph KL["Kunskapslagret – RAG-kontext"]
        G["7. Bygg sökregister och filter<br/>Keyword-index · facets"]
        H["8. Skapa textdelar<br/>Chunkning · metadata · tokenhantering"]
        I["9. Skapa embeddings och vektorsökning<br/>Embeddingmodell · vektordatabas"]
        J["10. Skapa översikter<br/>Summary chunks · LLM eller regler"]
    end

    subgraph IL["Integrationslagret – tillgängliggör kunskap"]
        K["11. Paketera för söktjänst<br/>JSONL · batchimport · API"]
    end

    subgraph PL["Plattformslagret – kvalitet, styrning och drift"]
        L["12. Testa och utvärdera<br/>Retrieval · RAG-svar · övervakning"]
    end

    A --> B --> C --> D --> E --> F --> G --> H --> I --> J --> K --> L

    M["Modellagret<br/>Embeddingmodell<br/>Generativ LLM<br/>Eventuell reranker"]
    M -. används i .-> I
    M -. används i .-> J
    M -. används i .-> L

    N["Gemensamt plattformsstöd<br/>Behörighet · säkerhet · loggning<br/>Versionshantering · drift"]
    N -. stödjer .-> DL
    N -. stödjer .-> KL
    N -. stödjer .-> IL
    N -. stödjer .-> PL
```

## 3. Teknisk nivå

Följande klassificering används för att beskriva den tekniska komplexiteten i respektive steg.

| Markering | Teknisk nivå | Betydelse |
|---|---|---|
| ○ | Grundläggande | Kan främst genomföras med filhantering, regler, datamodeller och vanliga skript. |
| ◐ | Medel | Kräver datamodellering, söklogik, kvalitetskontroller eller anpassad teknisk design. |
| ● | Hög / LLM-nära | Kräver modellval, modellkörning, vektorsökning, promptdesign eller systematisk utvärdering. |

## 4. Steg för steg

### 4.1. Källdata

**Lager:** Källager  
**Teknisk nivå:** ○ Grundläggande  
**Metoder och verktyg:** Excel, CSV, JSON och andra filformat.

Detta steg avgränsar vilket informationsunderlag AI-lösningen får använda. Källornas kvalitet och aktualitet påverkar direkt kvaliteten i LLM-svaren.

### 4.2. Extrahera och strukturera

**Lager:** Datalagret  
**Teknisk nivå:** ○ Grundläggande  
**Metoder och verktyg:** ETL-skript, TypeScript eller Python, Excel-parser, JSON Schema och en kanonisk datamodell.

Råfiler omvandlas till maskinläsbara och enhetliga strukturer. Exempelvis separeras produkter, organisationer, personer, beroenden och tjänster i tydliga objekt med stabila ID:n.

En kanonisk datamodell skapar en gemensam representation av informationen, vilket förenklar efterföljande standardisering, validering och sökning.

### 4.3. Standardisera värden

**Lager:** Datalagret  
**Teknisk nivå:** ◐ Medel  
**Metoder och verktyg:** Taxonomier, mappningstabeller, normaliseringsregler och kvalitetsflaggor.

Standardiseringen säkerställer att samma företeelse inte förekommer under flera olika benämningar. Detta förbättrar filtrering, sökning och konsekvensen i LLM:ens svar.

Värden som inte passar in i en styrd lista kan flaggas för manuell granskning.

### 4.4. Koppla ihop information

**Lager:** Datalagret  
**Teknisk nivå:** ◐ Medel  
**Metoder och verktyg:** Entitetsmappning, exakta matchningar, substring-matchning, Levenshtein-avstånd och manuell granskning.

Detta steg kopplar samman relaterad information, exempelvis ett fritextnamn i ett beroende med rätt produkt eller organisatorisk enhet.

Resultatet blir en mer komplett kontext för LLM:en och möjliggör frågor om relationer och beroenden. Osäkra matchningar bör granskas innan informationen publiceras.

### 4.5. Skapa sökord och metadata

**Lager:** Datalagret  
**Teknisk nivå:** ○ Grundläggande  
**Metoder och verktyg:** Regelbaserad nyckelordsextraktion, svenska och domänspecifika stoppordslistor, taggar och metadatafält.

Nyckelord och metadata kompletterar betydelsesökning med exakta ord, förkortningar och verksamhetsspecifika begrepp.

Taggar kan användas både som filter i nyckelordssökning och som metadata vid semantisk sökning.

### 4.6. Kontrollera datakvalitet

**Lager:** Datalagret  
**Teknisk nivå:** ◐ Medel  
**Metoder och verktyg:** Valideringsskript, referensintegritet, dubblettkontroll, obligatoriska fält och kvalitetsrapporter.

Datakvalitetskontroller minskar risken för att felaktig, ofullständig eller motsägelsefull information används som kontext för LLM:en.

Kvalitetsflaggor ger dessutom ett underlag för manuell rättning innan data publiceras till kunskapslagret.

### 4.7. Bygg sökregister och filter

**Lager:** Kunskapslagret  
**Teknisk nivå:** ◐ Medel  
**Metoder och verktyg:** Inverterade index, keyword-index, metadatafilter och facets.

Sökregistren gör det möjligt att hitta information med exakta sökord och begränsa urvalet utifrån exempelvis verksamhetsområde, status eller tagg.

Detta utgör den strukturerade delen av en hybridsökning. Keyword-index kan exempelvis innehålla index för:

- Organisation
- Verksamhetsområde
- Status
- Taggar
- Roller
- Beroenden

### 4.8. Skapa textdelar (chunkning)

**Lager:** Kunskapslagret  
**Teknisk nivå:** ◐ Medel  
**Metoder och verktyg:** Chunk-strategier, textmallar, metadata per chunk och tokenräkning.

Informationen delas upp i begripliga kontextstycken som kan skickas till embeddingmodellen och senare användas av LLM:en.

En genomtänkt chunk-strategi avgör hur mycket relevant sammanhang som återfinns vid sökning. Strategin behöver balansera detaljnivå, kontextbevarande och modellernas tokenbegränsningar.

I ett begränsat produktkatalogsunderlag kan exempelvis en hel produkt utgöra en chunk för att bevara information om produktens egenskaper och relationer.

### 4.9. Skapa embeddings och vektorsökning

**Lager:** Kunskapslagret  
**Teknisk nivå:** ● Hög / LLM-nära  
**Metoder och verktyg:** Embeddingmodell, cosine similarity, vektordatabas som Qdrant eller Chroma och eventuell reranker.

Text och användarfrågor omvandlas till numeriska vektorer, så kallade embeddings. Systemet kan därmed identifiera information med liknande betydelse även när frågan inte använder exakt samma ord som källmaterialet.

Relevanta tekniska komponenter omfattar:

- En embeddingmodell anpassad för svenska och den aktuella domänen.
- En metod för vektorsökning, exempelvis cosine similarity.
- En vektordatabas för lagring, indexering och hämtning av vektorer.
- En eventuell cross-encoder för omrangordning av sökresultat.

Valet av modell och sökmetod bör utvärderas mot representativa frågor och dokument.

### 4.10. Skapa översikter och sammanfattningar

**Lager:** Kunskapslagret  
**Teknisk nivå:** ● Hög / LLM-nära  
**Metoder och verktyg:** Regelbaserad aggregering, LLM-genererade sammanfattningar, promptmallar, källspårning och versionshantering.

Sammanfattningar kan skapas av exempelvis produktrelationer, beroenden och återkommande teman.

Dessa sammanfattningar, så kallade *summary chunks*, hjälper LLM:en att besvara bredare frågor utan att behöva tolka ett stort antal detaljposter vid varje fråga.

LLM-genererade sammanfattningar bör vara spårbara till sitt ursprungliga källunderlag. De behöver även versionshanteras och vid behov granskas när källdata uppdateras.

### 4.11. Paketera för söktjänst

**Lager:** Integrationslagret  
**Teknisk nivå:** ◐ Medel  
**Metoder och verktyg:** JSON, JSONL, batchimport, API-integration och vektordatabas.

Det kvalitetssäkrade kunskapsunderlaget paketeras så att det kan användas av RAG-tjänsten.

JSONL är ett lämpligt format för många importflöden, eftersom varje rad kan innehålla en separat post med text och metadata. Embeddingvektorer kan inkluderas när målplattformens importformat stöder det, eller lagras separat i vektordatabasen.

Paketet behöver bevara kopplingen mellan text, metadata, embedding och ursprunglig källa.

### 4.12. Testa och utvärdera

**Lager:** Plattformslagret  
**Teknisk nivå:** ● Hög / LLM-nära  
**Metoder och verktyg:** Testfrågor, Precision@k, Recall@k, Hit@k, MRR samt bedömning av faithfulness, relevans och hallucinationer.

Utvärderingen verifierar både att rätt information hämtas och att LLM:en håller sig till den hämtade kontexten.

Resultaten används för att jämföra och välja:

- Embeddingmodell.
- Chunk-strategi.
- Retrieval-metod.
- Generativ språkmodell.
- Eventuell reranker.

Utvärderingen bör omfatta både representativa frågor och svåra eller obesvarbara frågor. Detta gör det möjligt att analysera sökkvalitet, svarskvalitet och systemets förmåga att avstå från obestyrkta svar.

## 5. Särskilt tekniskt krävande delar

Följande områden kräver normalt mest teknisk implementation och särskild kompetens inom AI och informationssökning.

### 5.1. Chunk-strategi

Arbetet omfattar:

- Val av storlek och struktur för textdelar.
- Utformning av metadata per chunk.
- Avvägning mellan detaljnivå och bevarat sammanhang.
- Anpassning till embeddingmodellens och LLM:ens tokenbegränsningar.

### 5.2. Embeddings och vektorsökning

Arbetet omfattar:

- Val och drift av embeddingmodell.
- Skapande, lagring och uppdatering av vektorer.
- Val av vektordatabas eller sökmotor.
- Mätning av relevansen i sökresultaten.

### 5.3. Hybridsökning

Hybridsökning kombinerar flera metoder för att förbättra träffsäkerheten:

- Metadatafilter för att begränsa sökområdet.
- Nyckelordssökning för exakta begrepp och identifierare.
- Semantisk vektorsökning för betydelsebaserade matchningar.
- Sammanvägning av träfflistor, exempelvis med Reciprocal Rank Fusion (RRF).
- Eventuell omrangordning av de bästa träffarna med en reranker.

### 5.4. LLM-genererade sammanfattningar

Arbetet omfattar:

- Promptdesign och instruktioner för att minska feltolkningar.
- Källspårning mellan sammanfattningar och ursprungsdata.
- Versionshantering när källdata uppdateras.
- Kontroller av att sammanfattningarna inte introducerar obestyrkta uppgifter.

### 5.5. RAG-utvärdering

Arbetet omfattar:

- Framtagning av representativa testfrågor, inklusive svåra och obesvarbara frågor.
- Mätning av retrieval-kvalitet och svarskvalitet.
- Analys av hallucinationer och svar som saknar stöd i källkontexten.
- Jämförelse av modeller, chunk-strategier och sökmetoder.

I den befintliga utvärderingsstrategin jämförs bland annat modeller och chunk-strategier utifrån precision, recall, faithfulness, relevans och hallucinationer. Resultaten används som beslutsunderlag för val av embeddingmodell, chunk-strategi och retrieval-metod i produktionsmiljön.

## 6. Hur informationen används vid en fråga

När preprocessingen är klar kan RAG-tjänsten använda det förberedda kunskapsunderlaget enligt följande flöde.

```mermaid
flowchart LR
    A["Användarens fråga"]
    B["Identifiera filter och avsikt<br/>Exempelvis verksamhetsområde eller produkt"]
    C["Skapa embedding av frågan"]
    D["Hybridsökning<br/>Filter + nyckelord + vektorsökning"]
    E["Rangordna relevanta textdelar<br/>Top-k chunks och sammanfattningar"]
    F["Bygg RAG-prompt<br/>Fråga + källkontext + instruktioner"]
    G["Generativ LLM"]
    H["Svar baserat på<br/>hämtad information"]

    A --> B
    A --> C
    B --> D
    C --> D
    D --> E --> F --> G --> H
```

### 6.1. Beskrivning av frågeflödet

1. **Användarens fråga:** Systemet tar emot frågan och identifierar dess avsikt.
2. **Identifiera filter och avsikt:** Relevanta filter identifieras, exempelvis verksamhetsområde, produkt eller status.
3. **Skapa embedding:** Frågan omvandlas till en vektor som representerar dess semantiska innehåll.
4. **Genomför hybridsökning:** Metadatafilter, nyckelordssökning och vektorsökning används för att hitta relevanta poster.
5. **Rangordna resultat:** Träffarna sammanvägs och rangordnas. De mest relevanta textdelarna väljs ut, eventuellt med hjälp av en reranker.
6. **Bygg RAG-prompt:** Frågan kombineras med den hämtade källkontexten och instruktioner för hur svaret ska utformas.
7. **Generera svar:** LLM:en använder frågan och den hämtade kontexten för att formulera ett svar.
8. **Presentera svaret:** Svaret bör vara förankrat i den hämtade informationen och vid behov innehålla hänvisningar till källorna.

### 6.2. Hybridsökning och sammanvägning av resultat

En hybridsökning kombinerar strukturerad filtrering och semantisk sökning. Systemet kan först begränsa materialet utifrån exempelvis verksamhetsområde, status eller tagg och därefter använda embeddings för att identifiera de mest relevanta textdelarna.

Resultat från olika sökmetoder kan kombineras med Reciprocal Rank Fusion (RRF) innan kontexten skickas till LLM:en. Därefter kan en reranker användas för att förbättra ordningen på de mest lovande träffarna.

Detta ger en sökprocess som kan hantera både exakta sökbegrepp och frågor där användaren uttrycker sig på ett annat sätt än källmaterialet.

## 7. Sammanfattning

Preprocessingen för en RAG-lösning består av tre övergripande delar:

1. **Datakvalitet:** Råinformation extraheras, struktureras, standardiseras, kopplas samman och valideras i datalagret.
2. **Kunskapsförberedelse:** Informationen omvandlas till sökbara textdelar, metadata, embeddings och sammanfattningar i kunskapslagret.
3. **Integration och kvalitetssäkring:** Kunskapen görs tillgänglig för söktjänsten och utvärderas med avseende på sökträffar, svarskvalitet och förankring i källmaterialet.

En välfungerande RAG-lösning förutsätter således mer än en embeddingmodell och en vektordatabas. Datakvalitet, informationsstruktur, chunk-strategi, söklogik, källspårning och systematisk utvärdering behöver utformas som delar av en sammanhängande arkitektur.

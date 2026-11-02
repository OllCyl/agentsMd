```mermaid
flowchart LR
    A["1. Källdata<br/>Filbaserad rå information"]

    subgraph DL["Datalagret – ordnar och kvalitetssäkrar informationen"]
        B["2. Samla och strukturera<br/>informationen"]
        C["3. Standardisera<br/>benämningar och värden"]
        D["4. Koppla ihop relaterad<br/>information"]
        E["5. Skapa sökord"]
        F["6. Kontrollera kvalitet"]
    end

    subgraph KL["Kunskapslagret – gör informationen sökbar"]
        G["7. Bygg sökregister<br/>och filter"]
        H["8. Dela upp informationen<br/>i lagom stora delar"]
        I["9. Gör innehållet<br/>meningssökbart"]
        J["10. Skapa sammanfattningar<br/>för översiktsfrågor"]
    end

    subgraph PL["Plattformslagret – följer upp och säkrar lösningen"]
        K["11. Testa och utvärdera<br/>sökkvaliteten"]
        L["12. Paketera för användning<br/>i söktjänst"]
    end

    A --> B --> C --> D --> E --> F --> G --> H --> I --> J --> K --> L

    M["Modellagret<br/>Språkmodell för att förstå<br/>innebörden i text"]
    M -. stödjer .-> I
    M -. stödjer .-> J
    M -. stödjer .-> K

    N["Plattformens gemensamma stöd<br/>Säkerhet · drift · loggning · uppföljning"]
    N -. stödjer .-> DL
    N -. stödjer .-> KL
    N -. stödjer .-> PL
```
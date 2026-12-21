# AI infra lager

| Lager | Ansvar |
| --- | --- |
| **Data layer** | Få in, rengöra, transformera och kvalitetssäkra rådata |
| **Knowledge layer** | Göra data till sökbar/användbar kunskap |
| **Integration layer** | Ge AI-systemet tillgång till externa system och funktioner |
| **AI application layer** | Bygga själva AI-beteendet och applikationslogiken |
| **Model layer** | Abstrahera och tillhandahålla modeller |
| **Platform layer** | Säkerhet, drift, observability, governance och deployment |

```mermaid
flowchart TB

    DATA["DATA LAYER<br/><br/>
    Data Ingestion<br/>
    Data Processing<br/>
    Data Storage<br/>
    Data Quality & Management<br/>
    Data Orchestration"]

    KNOW["KNOWLEDGE LAYER<br/><br/>
    Document Processing<br/>
    Knowledge Modeling<br/>
    Knowledge Storage<br/>
    Embedding & Indexing<br/>
    Search & Retrieval<br/>
    Ranking & Context<br/>
    Knowledge Lifecycle"]

    INT["INTEGRATION LAYER<br/><br/>
    API Management<br/>
    System Integration<br/>
    Tool Integration<br/>
    Event Integration<br/>
    Service Integration<br/>
    Process Integration"]

    APP["AI APPLICATION LAYER<br/><br/>
    AI Orchestration<br/>
    RAG Orchestration<br/>
    Prompt Management<br/>
    Agent Runtime<br/>
    Tool Execution<br/>
    Conversation Management<br/>
    AI Safety & Control"]

    MODEL["MODEL LAYER<br/><br/>
    Language Models<br/>
    Embedding Models<br/>
    Ranking Models<br/>
    Model Serving<br/>
    Model Management<br/>
    Model Optimization<br/>
    Model Access & Abstraction"]

    PLATFORM["PLATFORM LAYER<br/><br/>
    Infrastructure & Deployment<br/>
    Security & Identity<br/>
    Observability & Monitoring<br/>
    Governance & Compliance<br/>
    Evaluation & Testing<br/>
    Reliability & Operations<br/>
    Resource Management"]

    DATA --> KNOW
    KNOW --> APP
    INT --> APP

    MODEL -.-> APP
    MODEL -.-> KNOW

    PLATFORM -.-> DATA
    PLATFORM -.-> KNOW
    PLATFORM -.-> INT
    PLATFORM -.-> APP
    PLATFORM -.-> MODEL

    style PLATFORM fill:#334155,color:#fff,stroke:#64748b
    style APP fill:#14532d,color:#fff,stroke:#22c55e
    style KNOW fill:#164e63,color:#fff,stroke:#06b6d4
```

## LLM flöde enkel

```mermaid
flowchart LR
    Input --> LLM --> Output
```

## RAG enkel

```mermaid
flowchart TD
    Question --> RI[Retrieve information] --> LLM --> Answer
```

## Tool enkel

```mermaid
flowchart TD
    Question --> L1[LLM] --> Tool --> Result --> L2[LLM] --> Answer
```

## Workflow enkel

```mermaid
flowchart TD
    Input --> L1[LLM] --> Tool --> L2[LLM] --> RAG --> L3[LLM] --> Output
```

## Agent enkel

```mermaid
flowchart TD
    Goal --> L1[LLM]
    L1 --> Q1["Vad behöver jag göra?"]
    Q1 --> RAG
    Q1 --> Tool
    RAG --> Resultat
    Tool --> Resultat
    Resultat --> L2[LLM]
    L2 --> Q2["Vad gör jag nu?"]
    Q2 -->|Ny iteration| Q1
    Q2 -->|Klar| Done["Goal nått"]
```

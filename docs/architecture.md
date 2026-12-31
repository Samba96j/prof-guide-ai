# Architecture — prof-guide-ai

```mermaid
flowchart TB
    classDef offline fill:#e0f2f1,stroke:#0f766e,color:#134e4a
    classDef serving fill:#e0e7ff,stroke:#4338ca,color:#1e1b4b
    classDef rag fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef guide fill:#ffedd5,stroke:#c2410c,color:#7c2d12
    classDef session fill:#fef9c3,stroke:#a16207,color:#713f12
    classDef llm fill:#e0f2fe,stroke:#0369a1,color:#0c4a6e
    classDef obs fill:#f1f5f9,stroke:#475569,color:#1e293b

    subgraph Offline["Ingestion batch offline"]
        Corpus["Corpus PDF local<br/>10-15 cours cibles"]
        Ingest["PyMuPDF -> Chunks<br/>BM25 + embeddings ONNX -> FAISS"]
        Corpus --> Ingest
    end

    subgraph Serving["Interface et API legeres"]
        UI["UI legere (HTML/JS ou CLI)<br/>Mode 1 : Q&R sourcee<br/>Mode 2 : Parcours guide"]
        API["FastAPI leger<br/>/ask - /guide - /health - /metrics"]
        UI --> API
    end

    subgraph Core["Coeur IA frugal"]
        RAG["RAG frugal<br/>BM25 + ONNX + RRF<br/>Citations [doc:page] verifiables"]
        Guide["Guide Engine<br/>Machine a etats deterministe<br/>Diagnostic -> Plan -> Lecon -> Exercice -> Bilan"]
        Session[("Session JSON / SQLite<br/>reprise de parcours")]
    end

    LLM["LLM Provider (multi-backend)<br/>1. llama.cpp GGUF - CPU 0.5B Q4 (~400-700 Mo)<br/>2. Gemini Free API (optionnel)<br/>3. FakeProvider (CI/tests - 0 RAM - 0 reseau)"]

    subgraph Transverse["Observabilite et Evaluation (transverse)"]
        Obs["Logs JSONL + /metrics<br/>Latence p50/p95 - RAM - Tokens - Citations"]
        Eval["Eval harness (make eval)<br/>Recall@5 - Reponses correctes - Refus pieges"]
        Obs --> Eval
    end

    Ingest --> RAG
    API --> RAG
    API --> Guide
    Guide -.->|"interroge et cite"| RAG
    Guide <--> Session
    RAG --> LLM
    Guide --> LLM
    API -.-> Obs
    RAG -.-> Obs
    Guide -.-> Obs
    LLM -.->|"FakeProvider"| Eval

    class Corpus,Ingest offline
    class UI,API serving
    class RAG rag
    class Guide guide
    class Session session
    class LLM llm
    class Obs,Eval obs
```
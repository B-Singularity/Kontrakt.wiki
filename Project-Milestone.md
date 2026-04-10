```mermaid
flowchart LR
    subgraph Phase_Core["Phase: Foundation"]
        V1["v1: Constitutional MVP\nIR / Planning / VM Core"]
        V2["v2: Static & Optimized\nKSP / Compiler Opts"]
        V1 --> V2
    end
    subgraph Phase_Expansion["Phase: Ecosystem"]
        V3["v3: Synthetic Mocking\nIR-based Mock Engine"]
        V4["v4: Standalone Platform\nJUnit-Independent Runner"]
        V5["v5: Declarative Contract Governance\nStatic-Analytic JSON / DDD Expression"]
        V6["v6: Domain-Specific Plugins\nIndustry-Customized Modules"]
        V2 --> V3
        V3 --> V4
        V4 --> V5
        V5 --> V6
    end
    style V1 fill:#f9f,stroke:#333,stroke-width:2px
    style V2 fill:#bbf,stroke:#333,stroke-width:2px
    style V5 fill:#bfb,stroke:#333,stroke-width:4px
    style V6 fill:#dfd,stroke:#333,stroke-width:2px
```
```mermaid
    flowchart LR
        subgraph Phase_Core["Phase: Foundation"]
            V1["v1: Constitutional MVP<br/>(IR / Planning / VM Core)"]
            V2["v2: Static & Optimized<br/>(KSP / Compiler Opts)"]
            V1 -->|MVP| V2
        end

        subgraph Phase_Expansion["Phase: Ecosystem"]
            V3["v3: Synthetic Mocking<br/>(IR-based Mock Engine)"]
            V4["v4: Standalone Platform<br/>(Plugin / Independent Runner)"]
            V5["v5: Domain-Specific DSL<br/>(Modular Contract Syntax)"]

            V2 -->|KSP| V3
            V3 -->|Mock| V4
            V4 -->|Platform| V5
        end

        style V1 fill:#f9f,stroke:#333,stroke-width:2px
        style V2 fill:#bbf,stroke:#333,stroke-width:2px
        style V5 fill:#bfb,stroke:#333,stroke-width:4px
```
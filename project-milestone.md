graph TD
    V1[<b>v1: Constitutional MVP</b><br/>IR / Planning / VM Core]
    V2[<b>v2: Static Shift & Optimization</b><br/>Reflection to KSP / Compiler Opts]
    V3[<b>v3: Synthetic Mocking</b><br/>IR-based Mock Engine]
    V4[<b>v4: Standalone Platform</b><br/>Independent Runner & Plugin System]
    V5[<b>v5: Domain-Specific DSL</b><br/>Modular Contract Syntax]

    V1 --> V2
    V2 --> V3
    V3 --> V4
    V4 --> V5
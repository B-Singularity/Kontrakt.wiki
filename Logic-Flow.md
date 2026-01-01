# 🧠 Architecture: The Test Lifecycle

This document outlines the internal mechanics of the **Kontrakt** framework.

---

## 1. Discovery Phase (The Blueprint)

**Goal:** Transform raw source code into a structured `TestSpecification`.

```text
[ SOURCE INPUT ]
      │
      ▼
┌──────────────────────────────────────────────────────────────┐
│  TestDiscovererImpl                                          │
│  (Orchestrator)                                              │
└──────────────────────────────────────────────────────────────┘
      │
      ├── 1. SCANNING ───────────────────────────────────┐
      │   Call: ClasspathScanner.scan(scope)             │
      │   Return: List<Class<?>> (Candidates)            │
      │                                                  │
      ├── 2. STRATEGY SELECTION ─────────────────────────┤
      │   Decision Logic:                                │
      │   if (@Test exists) -> CustomTestStrategy        │
      │   else if (Interface) -> InterfaceContractStrategy │
      │   else -> ClassDataContractStrategy              │
      │                                                  │
      └── 3. SPECIFICATION BUILDING ─────────────────────┘
          Action: Parse Annotations (@IntRange, @Contract)
          Action: Analyze Constructors (DependencyMetadata)
      │
      ▼
[ OUTPUT ARTIFACT ]
TestSpecification (Value Object)
  ├── targetClass: Class<?>
  ├── contractClauses: List<ContractClause>
  └── dependencyMetadata: Map<Param, Strategy>

***

[ INPUT: TestSpecification ]
      │
      ▼
┌──────────────────────────────────────────────────────────────┐
│  TestInstanceFactory                                         │
│  (The Assembler)                                             │
└──────────────────────────────────────────────────────────────┘
      │
      ▼
┌── RECURSIVE RESOLUTION LOOP ─────────────────────────────────┐
│                                                              │
│  [Check Dependency Strategy]                                 │
│                                                              │
│  PATH A: MOCKING (Strategy == MOCK)                          │
│  ┌──────────────────────┐                                    │
│  │ MockingEngine        │──> Create Dynamic Proxy            │
│  └──────────────────────┘                                    │
│                                                              │
│  PATH B: GENERATION (Strategy == REAL)                       │
│  ┌──────────────────────┐    ┌─────────────────────────┐     │
│  │ FixtureGenerator     │───>│ TypeGenerator (Router)  │     │
│  └──────────────────────┘    └─────────────────────────┘     │
│             ▲                             │                  │
│             └────── (Recursion) ──────────┘                  │
│                                                              │
└──────────────────────────────────────────────────────────────┘
      │
      ▼
[ OUTPUT ARTIFACT ]
EphemeralTestContext
  ├── targetInstance: Object (Ready to run)
  └── generatedFixtures: Map<String, Object>
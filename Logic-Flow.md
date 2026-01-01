# 🧠 Architecture: The Test Lifecycle

This document outlines the internal mechanics of the **Kontrakt** framework. It details how the engine discovers tests, assembles dependencies using generative logic, and executes them in an isolated environment.

The lifecycle consists of three distinct phases: **Discovery**, **Assembly**, and **Execution**.

---

## 1. Discovery Phase (The Blueprint)

**Goal:** Transform raw source code into a structured `TestSpecification`.
The framework scans the classpath to identify test candidates and determines the appropriate testing strategy (e.g., Interface Contract vs. Custom Test).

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
```

### 📦 Output Artifact: `TestSpecification`
* **Target Class**: The actual class under test.
* **Contract Clauses**: Immutable list of rules derived from annotations.
* **Dependency Metadata**: Instructions on how to resolve constructor parameters (Mock vs. Real).

---

## 2. Assembly Phase (The Fabrication)

**Goal:** Create an executable `EphemeralTestContext` from the specification.
This phase involves the "Magic" of generative testing. The framework recursively resolves dependencies, deciding whether to generate real fixtures or create dynamic mocks.

```text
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
```

### 📦 Output Artifact: `EphemeralTestContext`
* **Target Instance**: The fully instantiated object ready for execution.
* **Generated Fixtures**: A map of all dependencies (mocks and fixtures) created during assembly.

---

## 3. Execution Phase (The Simulation)

**Goal:** Execute the target behavior and validate the results.
The execution path bifurcates based on the test mode: **Auto Contract** (Generative/Fuzzing) or **Custom Test** (User-defined logic).

```text
[ INPUT: EphemeralTestContext ]
      │
      ▼
┌──────────────────────────────────────────────────────────────┐
│  DefaultScenarioExecutor                                     │
│  (The Runner)                                                │
└──────────────────────────────────────────────────────────────┘
      │
      ▼
   [ CONDITION: Test Mode? ]
      │
      ├─ CASE 1: AUTO CONTRACT ──────────────────────────┐
      │  Agent: ConstructorComplianceExecutor            │
      │  Action 1: Sanity Check (Valid Inputs)           │
      │  Action 2: Property-Based Fuzzing                │
      │                                                  │
      ├─ CASE 2: CUSTOM TEST ────────────────────────────┤
      │  Agent: Reflection API                           │
      │  Action: Method.invoke(target, args)             │
      │                                                  │
      └──────────────────────────────────────────────────┘
      │
      ▼
┌──────────────────────────────────────────────────────────────┐
│  ContractValidator (The Enforcer)                            │
│  Action: Validate @Contract Clauses & Class Invariants       │
└──────────────────────────────────────────────────────────────┘
      │
      ▼
[ OUTPUT ARTIFACT ]
1. TestResult (PASS/FAIL Verdict)
2. TraceEvents (Stream of Execution Logs)
```

### 📦 Output Artifacts
1.  **`TestResult`**: The final verdict (PASS/FAIL/ERROR).
2.  **`TraceEvents`**: A stream of events capturing the execution flow for auditing (Design -> Execution -> Verification).
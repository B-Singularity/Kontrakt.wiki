# 🗺️ Architecture: The Complete Lifecycle Map

This document visualizes the end-to-end lifecycle of the **Kontrakt** framework, from the initial discovery of tests to the final reporting of results.

The process is divided into **6 Distinct Phases**, orchestrated by the **Composition Root**.

---

## Phase 1: Discovery
**Goal:** Scan the classpath and identify what needs to be tested.

**Key Files:**
* `execution/adapter/junit/KontraktTestEngine.kt` (Entry Point)
* `discovery/domain/service/TestDiscovererImpl.kt` (Domain Service)
* `discovery/adapter/ClassGraphScannerAdapter.kt` (Infrastructure)

```text
[ JUnit Platform ]
      │
      ▼
┌──────────────────────────────────────────────────────────────┐
│  KontraktTestEngine.discover()                               │
└──────────────────────────────────────────────────────────────┘
      │
      ▼
┌──────────────────────────────────────────────────────────────┐
│  TestDiscovererImpl                                          │
│  (Ref: ClassGraphScannerAdapter)                             │
└──────────────────────────────────────────────────────────────┘
      │
      ├── 1. SCANNING ───────────────────────────────────┐
      │  Input: Classpath                                │
      │  Action: Find classes w/ @Contract, @Spec        │
      │                                                  │
      └── 2. MAPPING ────────────────────────────────────┘
         Output: List<TestSpecification>
                 (Target Class, Contract Clauses)
```

---

## Phase 2: Initialization (The Source of Truth)
**Goal:** Establish the **Master Seed** and bake it into the global policy. This guarantees determinism across the entire system.

**Key Files:**
* `execution/adapter/junit/KontraktTestEngine.kt` (Composition Root)
* `execution/domain/vo/ExecutionPolicy.kt` (Value Object)
* `execution/adapter/UserControlOptions.kt` (DTO)

```text
[ USER CONFIG (-Dkontrakt.seed=...) ]
      │
      ▼
┌──────────────────────────────────────────────────────────────┐
│  KontraktTestEngine.execute()                                │
└──────────────────────────────────────────────────────────────┘
      │
      ├── 1. SEED DECISION ──────────────────────────────┐
      │  val masterSeed = userSeed ?: System.currentTime │
      │  (The Big Bang: Source of all randomness)        │
      │                                                  │
      ├── 2. POLICY BAKING ──────────────────────────────┤
      │  ExecutionPolicy(seed = masterSeed)              │
      │  * This policy is propagated to Factory/Env!     │
      │                                                  │
      └── 3. INFRASTRUCTURE WIRING ──────────────────────┘
         Setup: MockitoAdapter, TraceSinkPool, Clock
```

---

## Phase 3: Setup (Environment Construction)
**Goal:** Create an isolated, deterministic environment for a single test spec using the Master Seed.

**Key Files:**
* `execution/adapter/junit/KontraktTestEngine.kt` (executeSpec)
* `execution/domain/factory/ExecutionEnvironmentFactory.kt`
* `execution/adapter/state/ThreadLocalScenarioControl.kt`

```text
[ INPUT: ExecutionPolicy (w/ Master Seed) ]
      │
      ▼
┌──────────────────────────────────────────────────────────────┐
│  KontraktTestEngine.executeSpec()                            │
└──────────────────────────────────────────────────────────────┘
      │
      ▼
┌──────────────────────────────────────────────────────────────┐
│  ExecutionEnvironmentFactory                                 │
└──────────────────────────────────────────────────────────────┘
      │
      ├── 1. RANDOM SEEDING ─────────────────────────────┐
      │  Random(seed = policy.determinism.seed)          │
      │  (Deterministic Random Generator Created)        │
      │                                                  │
      └── 2. CONTEXT BINDING ────────────────────────────┘
         ThreadLocalScenarioControl.bind(env)
         (Now the thread is ready for deterministic runs)
```

---

## Phase 4: Assembly (Pipeline Construction)
**Goal:** Assemble the execution pipeline (Interceptors + Executor) for the specific test.

**Key Files:**
* `execution/api/DefaultRuntimeFactory.kt`
* `execution/domain/aggregate/TestExecution.kt` (Aggregate Root)
* `execution/domain/interceptor/ResultResolverInterceptor.kt`
* `execution/domain/interceptor/AuditingInterceptor.kt`

```text
┌──────────────────────────────────────────────────────────────┐
│  TestExecution (Aggregate Root)                              │
│  Action: Assemble Interceptor Chain                          │
└──────────────────────────────────────────────────────────────┘
      │
      ▼
[ INTERCEPTOR CHAIN ASSEMBLY ]
      │
      ├── [Outer] ResultResolverInterceptor                    │
      │    Role: Exception Translation & Verdict Safety        │
      │    File: execution/domain/interceptor/                 │
      │                                                        │
      ├── [Middle] AuditingInterceptor                         │
      │    Role: Log Flush & Report Generation                 │
      │    File: execution/domain/interceptor/                 │
      │                                                        │
      └── [Inner] DefaultScenarioExecutor                      │
           Role: The core runner executing the Lambda          │
           File: execution/domain/service/orchestration/       │
```

---

## Phase 5: Run & Trace (Execution Phase)
**Goal:** Execute the user code and record every interaction (Fact-Based Tracing).

**Key Files:**
* `execution/domain/service/orchestration/DefaultScenarioExecutor.kt`
* `execution/adapter/MockitoEngineAdapter.kt`
* `execution/domain/trace/InMemoryScenarioTrace.kt`

```text
[ EXECUTION PIPELINE STARTED ]
      │
      ▼
┌──────────────────────────────────────────────────────────────┐
│  DefaultScenarioExecutor                                     │
└──────────────────────────────────────────────────────────────┘
      │
      ├── A. EXECUTE SUT (System Under Test) ────────────┐
      │   │                                              │
      │   ├── Action: Run user lambda                    │
      │   └── Record: trace.add(ExecutionTrace)          │
      │       (Records: Duration, Arguments)             │
      │                                                  │
      └── B. MOCK INTERACTION (Side Effects) ────────────┘
          │
          ▼
    ┌───────────────────────────────────────┐
    │  MockitoEngineAdapter                 │
    │  (The Bridge)                         │
    └───────────────────────────────────────┘
          │
          ├── 1. GENERATIVE FALLBACK ──────────────┐
          │  If not stubbed -> Generate Value      │
          │                                        │
          └── 2. SAFE TRACING ─────────────────────┘
             Action: trace.add(ExecutionTrace)
             Safety: Key converted to String (Immutable)
             Target: InMemoryScenarioTrace (Bounded Queue)
```

---

## Phase 6: Reporting (Finalization)
**Goal:** Persist logs to disk and notify the JUnit platform of the verdict.

**Key Files:**
* `execution/domain/interceptor/AuditingInterceptor.kt`
* `execution/adapter/trace/WorkerTraceSinkPool.kt`
* `execution/port/outgoing/TestResultPublisher.kt`

```text
[ EXECUTION FINISHED ]
      │
      ▼
[ RETURN PATH (Back up the Interceptor Chain) ]
      │
      ▼
┌──────────────────────────────────────────────────────────────┐
│  AuditingInterceptor                                         │
└──────────────────────────────────────────────────────────────┘
      │
      ├── 1. FLUSH ──────────────────────────────────────┐
      │  Source: InMemoryScenarioTrace                   │
      │  Target: TraceSink (File System)                 │
      │  Result: build/kontrakt/run-{id}.log created     │
      │                                                  │
      └── 2. PUBLISH ────────────────────────────────────┘
         Target: TestResultPublisher
         Action: Notify ConsoleReporter, JsonReporter
      │
      ▼
┌──────────────────────────────────────────────────────────────┐
│  KontraktTestEngine                                          │
└──────────────────────────────────────────────────────────────┘
      │
      └── FINAL: Notify JUnit Listener (PASS/FAIL)
          (IDE turns Green/Red)
```
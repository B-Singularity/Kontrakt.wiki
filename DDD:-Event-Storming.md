# ⚡ DDD Event Storming: Process Modeling (v0.5.0)

> **Version:** v0.5.0 
> **Alignment:** Strictly mapped to `kotlin/execution`, `kotlin/discovery`, and `kotlin/reporting` packages.

---

## 🗝️ Legend

* 🟦 **Command**: Action requested to the system (User/System Action)
* 🟧 **Event**: Fact that happened as a result (Past Tense)
* 🟪 **Policy**: Business rule triggered by an event
* 🟩 **Read Model**: Information view required for decision-making
* 🟥 **External System**: Third-party dependencies (ClassGraph, Reflection, etc.)

---

## 1. 🔍 Discovery Context (The Decision Phase)
*Domain: `discovery` | Impl: `TestDiscovererImpl`, `ClassGraphScannerAdapter`*

### 1-1. Scanning
🟦 **Command**: Scan Classpath

🟥 **External System**: ClassGraph API

🟧 **Event**: `Candidates Found`
*(Scanned by `ClassGraphScannerAdapter`)*
* **Classes**: annotated with `@KontraktTest`
* **Methods**: annotated with `@Test`
* **Interfaces**: annotated with `@Contract`
* **Dataclass or Vo**: `@DataContract`


### 1-2. Analysis
🟦 **Command**: Analyze Dependencies

🟩 **Read Model**: `DependencyMetadata`

> 🟪 **Policy (Dependency Resolution)**
> * **Interface**: Resolved to `MockingStrategy`
> * **Concrete Class**: Resolved to `GenerationStrategy` (via `FixtureGenerator`)

🟧 **Event**: `Test Specification Finalized` 🌟
*(Aggregate: `TestSpecification` created via `TestSpecification.create()`)*

---

## 2. ⚙️ Execution Context (The Runtime Core)
*Domain: `execution` | Orchestrator: `TestExecution`, `TestInstanceFactory`*

### 2-1. Initialization
🟦 **Command**: Initialize Environment
*(Factory: `ExecutionEnvironmentFactory`)*

🟧 **Event**: `Execution Environment Created`
*(VO: `ExecutionEnvironment`, `WorkerId` assigned)*

🟦 **Command**: Configure Runtime

> 🟪 **Policy (Runtime Configuration)**
> * **Audit**: Bind `AuditingInterceptor` with `ExecutionPolicy`
> * **Trace**: Initialize `RecyclingFileTraceSink` or `InMemoryScenarioTrace`

🟧 **Event**: **`Execution Plan Assembled`** 🧩


### 2-2. Phase 1: The Assembly (Fixture Generation)
*Service: `TestInstanceFactory` -> `FixtureGenerator`*

🟦 **Command**: Create Test Instance

🟧 **Event**: `Setup Started`


🟦 **Command**: Generate Fixture (by `FixtureGenerator`)

**[Branch: Strategy Selection]**
> 🟪 **Policy (Generator Priority)**
> * Iterate `generators` list (`BooleanTypeGenerator`, `StringTypeGenerator`, `ObjectGenerator`, etc.)
> * Select first matching `TypeGenerator`

🟧 **Event**: `Generator Selected`


**[Branch: Recursion Handling]**
*(Logic: `RecursiveGenerator.kt`)*

🟧 **Event**: `Recursion Detected`
*(Check: `GenerationContext.history` contains type)*

> 🟪 **Policy (Recursive Fallback)**
> "If cycle is detected, delegate to `MockingEngine` to create a fallback mock."

🟧 **Event**: `Fallback Mock Created`


**[Branch: Normal Generation]**
🟧 **Event**: `Value Generated`


🟧 **Event**: **`Ephemeral Test Context Created`** 🌟
*(Entity: `EphemeralTestContext` holding `targetInstance`)*


### 2-3. Phase 2: The Run (Interceptor Chain)
*Component: `TestScenarioExecutor` -> `ScenarioExecutionChain`*

🟦 **Command**: Run Scenario

🟧 **Event**: `Interceptor Chain Started`
*(Chain: `AuditingInterceptor` -> `ResultResolverInterceptor` -> ...)*


**[Step: Auditing]**
*(Interceptor: `AuditingInterceptor`)*

> 🟪 **Policy (Trace Logging)**
> "Capture `TraceEvent` and flush to `TraceSink`."

🟧 **Event**: `Audit Log Recorded`


**[Step: Execution]**
*(Executor: `DefaultScenarioExecutor`)*

🟦 **Command**: Invoke Target Method

🟥 **External System**: Java Reflection API

🟧 **Event**: `Return Value Captured` **OR** `Exception Caught`


**[Step: Resolution]**
*(Interceptor: `ResultResolverInterceptor`)*

🟦 **Command**: Decide Verdict
*(Service: `VerdictDecider`)*

> 🟪 **Policy (Exception Mapping)**
> * `ContractViolationException` -> `TestStatus.FAILED`
> * `KontraktConfigurationException` -> `TestStatus.ERROR`
> * Other Exceptions -> `TestStatus.ERROR`

🟧 **Event**: **`Result Normalized`** 🌟
*(VO: `AssertionRecord` created)*

---

## 3. 📊 Reporting Context (The Output)
*Domain: `reporting` | Port: `TestResultPublisher`*

### 3-1. Publication
🟧 **Event**: `Execution Finished`
*(Aggregate: `TestResult` finalized)*

🟦 **Command**: Publish Result
*(Adapter: `BroadcastingResultPublisher`)*

> 🟪 **Policy (Broadcasting)**
> "Multicast the result to all registered reporters (`ConsoleReporter`, `JsonReporter`)."


### 3-2. Rendering
**[Actor: Console]**
*(Adapter: `ConsoleReporter`)*
🟧 **Event**: `Console Output Rendered`
*(Logic: `ConsoleTheme` applies ANSI colors based on `TestStatus`)*

**[Actor: File]**
*(Adapter: `JsonReporter`)*
🟧 **Event**: `JSON Artifact Generated`
*(Logic: `JsonUtils` serializes `TestResult` to file)*

🟧 **Event**: `Engine Exited`
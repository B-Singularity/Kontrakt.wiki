# ⚡ DDD Event Storming: Process Modeling (v0.5.0)

> **Version:** v0.5.0 (Codebase Aligned)
> **Focus:** Strict Alignment with `FixtureGenerator`, `TestDiscoverer`, and `KontraktTestEngine` logic.

---

## 🗝️ Legend

* 🟦 **Command**: Action requested to the system (User/System Action)
* 🟧 **Event**: Fact that happened as a result (Past Tense)
* 🟪 **Policy**: Business rule triggered by an event
* 🟩 **Read Model**: Information view required for decision-making
* 🟥 **External System**: Third-party dependencies (Reflection, ClassGraph)

---

## 1. 🔍 Discovery Context (The Decision Phase)
*Scans the classpath for valid test candidates and contract definitions.*

### 1-1. Initiation
🟦 **Command**: Start Framework (Launcher)

🟧 **Event**: `Launcher Invoked`


### 1-2. Scanning
🟦 **Command**: Scan Classpath

🟩 **Read Model**: Target Package Info

🟧 **Event**: `Candidates Found`
*(Scanned Elements via `ClassGraphScannerAdapter`)*
* **Classes**: annotated with `@KontraktTest`
* **Methods**: annotated with `@Test`
* **Interfaces**: annotated with `@Contract` or 
* **Dataclass or Vo**: `@DataContract`


### 1-3. Analysis
🟦 **Command**: Analyze Dependencies

> 🟪 **Policy (Dependency Resolution)**
> * If Interface → Mark as `MockingTarget`
> * If Concrete Class → Mark as `GenerationTarget`

🟧 **Event**: `Dependency Metadata Resolved`

🟧 **Event**: **`Test Specification Finalized`** 🌟
*(Input for `KontraktTestDescriptor`)*

---

## 2. ⚙️ Execution Context (The Runtime Core)
*Orchestrated by `TestExecution`, driven by `FixtureGenerator` and `InterceptorChain`.*

### 2-1. Initialization
🟦 **Command**: Load Execution Policy

🟧 **Event**: `Execution Policy Activated`
*(Context: Random Seed, Audit Config)*


🟦 **Command**: Configure Runtime

> 🟪 **Policy (Runtime Assembly)**
> * Bind **Interceptor Chain** (`AuditingInterceptor`, etc.)
> * Initialize **Strategy Registry** (`BooleanTypeGenerator`, `ObjectGenerator`, etc.)

🟧 **Event**: **`Execution Plan Assembled`** 🧩


### 2-2. Phase 1: The Assembly (Object Wiring)
*(Service: `TestInstanceFactory` & `FixtureGenerator`)*

🟦 **Command**: Create Test Instance

🟧 **Event**: `Setup Started`


🟦 **Command**: Generate Fixture (by `FixtureGenerator`)

**[Branch: Strategy Selection]**
> 🟪 **Policy (Generator Priority)**
> * Check `generators` list order (Boolean -> Time -> Numeric -> String -> Collection -> Object)
> * Select first matching `TypeGenerator`

🟧 **Event**: `Generator Selected`
*(e.g., `StringTypeGenerator`, `ObjectGenerator`)*


**[Branch: Recursion Handling]**
🟧 **Event**: `Recursion Detected`
*(Detected via `GenerationContext.history` check)*

> 🟪 **Policy (Recursion Fallback)**
> "If cycle detected in history, delegate to `MockingEngine`."

🟧 **Event**: `Fallback Mock Created`


**[Branch: Normal Generation]**
🟧 **Event**: `Value Generated`


🟧 **Event**: **`Ephemeral Test Context Created`** 🌟
*(Contains: `targetInstance`, `dependencies`)*


### 2-3. Phase 2: The Run (Interceptor Chain)
*(Component: `TestScenarioExecutor`)*

🟦 **Command**: Run Scenario

🟧 **Event**: `Interceptor Chain Started`

> 🟪 **Policy (Auditing)**
> "Record events to `TraceSink` (via `InMemoryScenarioTrace` or `RecyclingFileTraceSink`)."

🟧 **Event**: `Audit Log Recorded`


🟦 **Command**: Invoke Target Method

🟥 **External System**: Java Reflection API

🟧 **Event**: `Return Value Captured` **OR** `Exception Caught`


🟦 **Command**: Resolve Result

> 🟪 **Policy (Smart Diagnostics)**
> * **If Exception**: Extract File/Line via `ExceptionUtils`.
> * **If Success**: Standard recording.

🟧 **Event**: `Coordinates Mined`

🟧 **Event**: **`Result Normalized`** 🌟
🟩 **Read Model**: `AssertionRecord`

---

## 3. 📊 Reporting Context (The Output)
*Broadcasts results via `TestResultPublisher`.*

### 3-1. Finalization
🟧 **Event**: `Execution Finished`

🟦 **Command**: Publish Result (via `BroadcastingResultPublisher`)


### 3-2. Blame Assignment
> 🟪 **Policy (Blame Assignment)**
> * `ContractViolationException` → Contract Failure
> * `KontraktConfigurationException` → Configuration Error
> * `KontraktInternalException` → Internal Error

🟧 **Event**: **`Accountability Classified`** 🏷️


### 3-3. Rendering
🟧 **Event**: `Result Rendered`
*(Adapters: `ConsoleReporter`, `JsonReporter`)*

🟧 **Event**: `Engine Exited`
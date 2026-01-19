# ⚡ DDD Event Storming: Process Modeling (v0.5.0)

> **Version:** v0.6.0 (Architecture Stabilized)
> **Focus:** Hexagonal Architecture, Interceptors, Independent Reporting

---

## 🗝️ Legend

* 🟦 **Command**: Action requested to the system (User/System Action)
* 🟧 **Event**: Fact that happened as a result (Past Tense)
* 🟪 **Policy**: Business rule triggered by an event
* 🟩 **Read Model**: Information view required for decision-making
* 🟥 **External System**: Third-party dependencies (JUnit, Reflection, etc.)

---

## 1. 🔍 Discovery Context (The Decision Phase)
*This phase determines "What to execute". It now includes a **Fail-Fast** mechanism.*

### 1-1. Initiation
🟦 **Command**: Start Framework (Launcher)

🟧 **Event**: `Launcher Invoked`

> 🟪 **Policy (Environment Filtering)**
> "If a CI environment variable is detected, disable ANSI colors in the output."


### 1-2. Scanning
🟦 **Command**: Scan Classpath

🟩 **Read Model**: Target Package Info

🟧 **Event**: `Candidates Found`
*(Classes annotated with `@KontraktTest`)*


### 1-3. Analysis & Strategy
🟦 **Command**: Analyze Dependencies

> 🟪 **Policy (Strategy Selection)**
> * If Interface → Select `MockingStrategy`
> * If Concrete Class → Select `InstantiatingStrategy`


#### 🚩 Branch: Validation Failure (Fail Fast)
> 🟪 **Policy (Fail Fast)**
> "If configuration is invalid (e.g., Ambiguous Constructors), abort immediately."

🟧 **Event**: `Invalid Configuration Detected`

🟧 **Event**: **`Discovery Aborted`** 🛑
*(Terminal Event: The process stops here.)*


#### ✅ Branch: Success
🟧 **Event**: `Dependency Strategies Resolved`

🟧 **Event**: **`Test Specification Finalized`** 🌟
*(Crucial Contract: The output of Discovery is the immutable input for Execution.)*

---

## 2. ⚙️ Execution Context (The Runtime Core)
*This is the orchestrator. It connects Services, Strategies, and Interceptors.*

### 2-1. Initialization & Planning
🟦 **Command**: Load Execution Policy

🟧 **Event**: `Execution Policy Activated`
*(Context: Max Depth = 50, Random Seed = 12345)*


🟦 **Command**: Configure Runtime

> 🟪 **Policy (Runtime Assembly)**
> * Bind **Interceptor Chain** (Audit -> User -> System)
> * Select **Generator Strategies** based on Policy
> * Bind **Error Handling Strategy**

🟧 **Event**: **`Execution Plan Assembled`** 🧩
*(Milestone: The runtime knows "How" to run. Strategies are locked in.)*


### 2-2. Phase 1: The Assembly (Object Wiring)
*(Goal: Create a fully instantiated context before running any logic.)*

🟦 **Command**: Create Test Instance (by `TestExecution`)

🟧 **Event**: `Setup Started`


🟦 **Command**: Generate Fixture (by `FixtureGenerator`)

**[Branch: Recursion Handling]**
🟧 **Event**: `Recursion Detected`

> 🟪 **Policy (Recursion Guard)**
> "When a cycle is detected, abort generation and attempt to create a Mock."

🟧 **Event**: `Fallback Mock Created`

**[Branch: Normal Generation]**
🟧 **Event**: `Value Generated`


🟧 **Event**: **`Ephemeral Test Context Created`** 🌟
*(Crucial Contract: The system state is now fully wired. Wiring logic ends here.)*


### 2-3. Phase 2: The Run (Interceptor Chain)
*(Goal: Execute the method via the plan, capture results, and apply diagnostics.)*

🟦 **Command**: Run Scenario

🟧 **Event**: `Interceptor Chain Started`

> 🟪 **Policy (Auditing)**
> "Record all entry/exit events to the `TraceSink`."

🟧 **Event**: `Audit Log Recorded`


🟦 **Command**: Invoke Target Method (by `ScenarioExecutor`)

🟥 **External System**: Java Reflection API

🟧 **Event**: `Return Value Captured` **OR** `Exception Caught`


🟦 **Command**: Resolve Result

> 🟪 **Policy (Smart Diagnostics)**
> * **If Exception**: Use `ExceptionUtils` to mine Stack Trace for File/Line Numbers.
> * **If Success**: Skip detailed tracing.

🟧 **Event**: `Coordinates Mined`

🟧 **Event**: **`Result Normalized`** 🌟
🟩 **Read Model**: `AssertionRecord` (Status: PASSED / FAILED / ERROR)

---

## 3. 📊 Reporting Context (The Output)
*This phase broadcasts the result and assigns final accountability.*

### 3-1. Finalization
🟧 **Event**: `Execution Finished`

🟦 **Command**: Broadcast Result


### 3-2. Blame Assignment
> 🟪 **Policy (Blame Assignment)**
> * `ContractViolation` → User Assertion Error
> * `ConfigurationException` → User Setup Error
> * `InternalException` → Framework Bug

🟧 **Event**: **`Accountability Classified`** 🏷️
*(New Event: The system explicitly decided "Who is responsible".)*


### 3-3. Rendering
🟧 **Event**: `Result Rendered` (Console / JSON)

🟧 **Event**: `Engine Exited`
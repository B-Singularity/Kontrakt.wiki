# ⚡ DDD Event Storming: Process Modeling (v0.5.0)

**Legend:**<br>
🟦 **Command**: An action requested to the system (User or System Action).<br>
🟧 **Event**: A fact that happened as a result (Past Tense).<br>
🟪 **Policy**: A business rule triggered by an event ("When X happens, then do Y").<br>
🟩 **Read Model**: Information view required for decision-making.<br>
🟥 **External System**: Third-party dependencies (JUnit, Mockito, Reflection API, etc.).

---

## 1. 🔍 Discovery Context (The Decision Phase)
*This phase determines "What to execute". It now includes a Fail-Fast mechanism.*

🟦 **Command**: Start Framework (Launcher)
🟧 **Event**: Launcher Invoked

🟪 **Policy (Environment Filtering)**:
"If a CI environment variable is detected, disable ANSI colors in the output."

🟦 **Command**: Scan Classpath
🟩 **Read Model**: Target Package Info
🟧 **Event**: Candidates Found (Classes annotated with `@KontraktTest`)

🟦 **Command**: Analyze Dependencies
🟪 **Policy (Strategy Selection)**:
* If Interface → Select `MockingStrategy`.
* If Concrete Class → Select `InstantiatingStrategy`.

**[Branch: Validation Failure]**
🟪 **Policy (Fail Fast)**:
"If the configuration is invalid (e.g., Ambiguous Constructors, Private Test Classes), abort immediately."
🟧 **Event**: Invalid Configuration Detected
🟧 **Event**: **Discovery Aborted** 🛑
*(Terminal Event: The process stops here to prevent wasting resources.)*

**[Branch: Success]**
🟧 **Event**: Dependency Strategies Resolved
🟧 **Event**: **Test Specification Finalized** 🌟
*(Crucial Contract: The output of Discovery is the immutable input for Execution.)*

---

## 2. ⚙️ Execution Context (The Runtime Core)
*This is the orchestrator. It connects Services, Strategies, and Interceptors.*

### 🚀 Initialization & Planning
*(Refinement: The "Plan" is now a concrete aggregate of strategies and chains.)*

🟦 **Command**: Load Execution Policy
🟧 **Event**: Execution Policy Activated
*(Context: Max Depth = 50, Random Seed = 12345, Auditing Level = FULL)*

🟦 **Command**: Configure Runtime
🟪 **Policy (Runtime Assembly)**:
* Bind **Interceptor Chain** (Audit -> User -> System).
* Select **Generator Strategies** based on Policy.
* Bind **Error Handling Strategy**.

🟧 **Event**: **Execution Plan Assembled** 🧩
*(Milestone: The runtime knows "How" to run. Interceptors and Generators are locked in.)*

### 🛠️ Phase 1: The Assembly (Object Wiring)
*(Goal: Create a fully instantiated context before running any logic.)*

🟦 **Command**: Create Test Instance (by `TestExecution`)
🟧 **Event**: Setup Started

🟦 **Command**: Generate Fixture (by `FixtureGenerator`)

**[Branch: Recursion Handling]**
🟧 **Event**: Recursion Detected
🟪 **Policy (Recursion Guard)**:
"When a cycle is detected, abort generation and attempt to create a Mock."
🟧 **Event**: Fallback Mock Created

**[Branch: Normal Generation]**
🟧 **Event**: Value Generated

🟧 **Event**: **Ephemeral Test Context Created** 🌟
*(Crucial Contract: The system state is now fully wired. Wiring logic ends here.)*

### 🏃 Phase 2: The Run (Interceptor Chain)
*(Goal: Execute the method via the plan, capture results, and apply diagnostics.)*

🟦 **Command**: Run Scenario
🟧 **Event**: Interceptor Chain Started

🟪 **Policy (Auditing)**:
"Record all entry/exit events to the `TraceSink`."
🟧 **Event**: Audit Log Recorded

🟦 **Command**: Invoke Target Method (by `ScenarioExecutor`)
🟥 **External System**: Java Reflection API
🟧 **Event**: Return Value Captured **OR** Exception Caught

🟦 **Command**: Resolve Result
🟪 **Policy (Smart Diagnostics)**:
* **If Exception**: Use `ExceptionUtils` to mine Stack Trace for File/Line Numbers.
* **If Success**: Skip detailed tracing.

🟧 **Event**: Coordinates Mined
🟧 **Event**: **Result Normalized** 🌟
🟩 **Read Model**: `AssertionRecord` (Status: PASSED / FAILED / ERROR)

---

## 3. 📊 Reporting Context (The Output)
*This phase broadcasts the result and assigns final accountability.*

🟧 **Event**: Execution Finished
🟦 **Command**: Broadcast Result

🟪 **Policy (Blame Assignment)**:
* `ContractViolation` → User Assertion Error.
* `ConfigurationException` → User Setup Error.
* `InternalException` → Framework Bug.

🟧 **Event**: **Accountability Classified** 🏷️
*(New Event: The system explicitly decided "Who is responsible".)*

🟧 **Event**: Result Rendered (Console / JSON)
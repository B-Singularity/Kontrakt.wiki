# DDD: Bounded Contexts in Kontrakt v2.0

The **Kontrakt** framework is architecturally divided into the following Bounded Contexts. Each context represents a clear separation of responsibilities, ensuring modularity and defining the boundaries of our domain models.

## 1. Discovery & Planning Context

This context is responsible for analyzing the static structure of the codebase to determine *what* needs to be tested and *how* to construct the test environment.

* **Core Responsibility:**
    * **Classpath Scanning:** To scan user code for interfaces marked with `@Contract` and identify their corresponding **Implementation** classes (Concrete Classes).
    * **Dependency Analysis:** To parse the constructors of the target implementations and build a dependency graph.
    * **Plan Generation:** To produce a comprehensive `TestSpecification` (Blueprint) that details which class to test, which dependencies need to be mocked, and which strategies (Stateful vs. Stateless) apply.

* **Primary Aggregate:** `TestSpecification`
* **Ubiquitous Language:**
    * `Contract` (Interface), `Implementation` (Concrete Class)
    * `Test Target`, `DependencyMetadata`
    * `TestSpecification`, `ImplementationFinder`
* **Interactions:** Produces `TestSpecifications` to be consumed by the Execution Context.

## 2. Execution Context

This context is the heart of the framework. It is no longer just a "runner" but a **Simulation Engine** that creates isolated, virtual ecosystems for each test scenario.

* **Core Responsibility:**
    * **Micro-DI Simulation:** Acts as a lightweight, transient Dependency Injection container. It automatically instantiates the *Test Target* by resolving its constructor parameters without requiring external containers (like Spring).
    * **Semantic Mocking Engine:** Dynamically creates test doubles based on the semantic role of the dependency:
        * **Stateless Mocking (PBT):** For general dependencies, it generates return values based on constraints (`@IntRange`, `@Pattern`) using Property-Based Testing principles.
        * **Stateful Faking (Semantic):** For repositories or dependencies marked with `@Stateful`, it creates in-memory implementations (Map-based) by analyzing method signatures (e.g., mapping `save()` to `put()`).
    * **Ephemeral Lifecycle Management:** Enforces strict isolation by creating a **brand new object graph** for every single test scenario and **discarding** it immediately after execution. It ensures no state leaking occurs (No `tearDown` required).

* **Primary Aggregate:** `TestExecution`
* **Ubiquitous Language:**
    * `TestContext` (Ephemeral), `TestExecution`
    * `TestInstanceFactory` (The Micro-DI assembler)
    * `StatefulFake`, `StatelessMock`
    * `SmartMockEngine`, `ContextCleaner`
    * `TestResult`, `AssertionRecord`
* **Interactions:** Consumes `TestSpecifications` to instantiate targets and produces `TestResults`.

## 3. Reporting Context

This context is responsible for aggregating the outcomes of the simulations and translating them into human-readable feedback.

* **Core Responsibility:**
    * **Result Aggregation:** Collects individual `TestResult` objects from the Execution Context.
    * **Contract Verification:** logical analysis of whether the "Contract" (Interface constraints) was upheld during the execution.
    * **Report Generation:** Produces the final output (Console, HTML, or IDE-friendly formats) summarizing pass/fail statistics, coverage, and contract violations.

* **Primary Aggregate:** `TestRunReport`
* **Ubiquitous Language:**
    * `TestRunReport`, `RunSummary`
    * `ContractViolation`
    * `TestStatus` (Passed, Failed, Error)
* **Interactions:** Consumes `TestResults` and produces the final user-facing output.
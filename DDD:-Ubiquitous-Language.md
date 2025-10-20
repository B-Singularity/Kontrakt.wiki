# DDD: Ubiquitous Language for Kontrakt

This document defines the official, shared vocabulary used throughout the `Kontrakt` project. This language will be used consistently in our code, documentation, and discussions to eliminate ambiguity and ensure a shared understanding of the domain.

| Term | Definition | Aliases / Related Terms |
| :--- | :--- | :--- |
| **Contract** | A Kotlin `interface` marked with the `@Contract` annotation. It defines the set of public behaviors that must be verified. | `Testable Interface` |
| **Test Target** | A concrete `class` that implements a **Contract**. This is the primary subject of a test execution. | `Implementation`, `SUT` |
| **DiscoveredTestTarget** | A Value Object that holds all metadata about a **Test Target**, such as its `kClass`, `displayName`, and `fullyQualifiedName`. | `Target Metadata` |
| **DependencyMetadata** | A Value Object that holds metadata about a single dependency required by a **Test Target**'s constructor, including its `name` and `type`. | `Dependency Metadata` |
| **TestSpecification** | The immutable "blueprint" Aggregate for a single **Test Target**, created during the Discovery phase. It is composed of a `DiscoveredTestTarget` and a list of `RequiredDependency` VOs. | `Test Plan`, `Blueprint` |
| **Discovery & Planning Context** | The architectural boundary responsible for performing the `Classpath Scan` and creating `TestSpecification`s. | `Discovery Phase` |
| **Mock** | A simulated object used to replace a real dependency (`RequiredDependency`) of a **Test Target**. | `Mock Object`, `Test Double` |
| **Dependency Injection (DI)** | The process of providing dependencies (usually **Mocks**) to a **Test Target** when it is instantiated. | `DI`, `Injection` |
| **TestContext** | The stateful `Entity` that represents the live workspace for a single test execution. It holds the `Test Target` instance and all its mocked dependencies. | `Test Fixture` |
| **TestScenarioExecutor**| A Domain Service that defines a 'strategy' for how to execute test scenarios against a prepared **TestContext**. | `Execution Strategy` |
| **TestExecution** | The Aggregate Root that manages the entire dynamic process of testing one **Test Target**, from setting up the **TestContext** to recording the final **TestResult**. | `Single Test Run` |
| **Execution Context** | The architectural boundary responsible for managing the lifecycle of a **TestExecution**. | `Execution Phase` |
| **Assertion** | A declaration that a certain condition must be true to verify a **Contract**. | `Assert`, `Verification` |
| **AssertionStatus** | A simple `enum` (`PASSED`, `FAILED`) representing the outcome of a single **Assertion**. Used within an `AssertionRecord`. | `Assertion Outcome` |
| **AssertionRecord** | A Value Object that logs the result of a single **Assertion**, including its `status` and failure details. | `Assertion Log` |
| **TestStatus** | A `sealed interface` representing the detailed, final outcome of a **TestExecution** (e.g., `Passed`, `AssertionFailed`, `ExecutionError`). | `Final Status`, `Diagnosis` |
| **TestResult** | A Value Object representing the final, immutable outcome of a single **TestExecution**, containing the `target`, `status` (`TestStatus`), `duration`, and a list of `AssertionRecord`s. | `Execution Result` |
| **Test Run** | The complete, end-to-end execution of the `Kontrakt` framework for a given session. | `Full Test Suite Run` |
| **Report** | The final, user-facing output that aggregates all **Test Results** from a **Test Run**. | `Test Report`, `Summary` |
| **Reporting Context** | The architectural boundary responsible for aggregating all **Test Results** and generating the final `Report`. | `Reporting Phase` |
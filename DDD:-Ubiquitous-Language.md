# DDD: Ubiquitous Language for Kontrakt

This document defines the official, shared vocabulary used throughout the `Kontrakt` project. This language will be used consistently in our code (class, method, variable names), documentation, and discussions to eliminate ambiguity and ensure a shared understanding of the domain.

| Term | Definition | Aliases / Related Terms |
| :--- | :--- | :--- |
| **Contract** | A Kotlin `interface` marked with a `Kontrakt` annotation. It defines the set of public behaviors that must be verified for all its implementations. | `Annotated Interface`, `Testable Interface` |
| **Test Target** | A concrete `class` that implements a **Contract**. This is the primary subject of a test execution. | `Implementation`, `SUT` |
| **Classpath Scan** | The process of searching through specified packages to find class files that match certain criteria (e.g., implementing a `Contract`). This is the core mechanism of the `Discovery & Planning Context`. | `Scanning`, `Discovery Process` |
| **Test Specification** | An immutable "plan" for a single **Test Target**, created during the Discovery phase. It contains what the target is and what dependencies it has. | `Test Plan`, `Discovery Result` |
| **Discovery & Planning Context** | The architectural boundary responsible for performing the **Classpath Scan** to discover `Contracts` and `Test Targets`, and creating the `Test Specification` for each target. | `Discovery Phase` |
| **Mock** | A simulated object used to replace a real dependency of a **Test Target**. `Kontrakt` automatically creates `Mocks` to ensure the target is tested in isolation. | `Mock Object`, `Test Double` |
| **Dependency Injection (DI)** | The process by which the `Execution Context` provides dependencies (usually **Mocks**) to a **Test Target** when it is instantiated, typically via its constructor. | `DI`, `Injection` |
| **Test Context** | The live, stateful environment for a single test execution. It holds the **Test Target** instance and all of its mocked dependencies. | `Test Fixture`, `Execution Environment` |
| **Test Execution** | The entire dynamic process of testing one **Test Target**, from setting up the **Test Context** to recording the final **Test Result**. | `Single Test Run` |
| **Execution Context** | The architectural boundary responsible for taking a `Test Specification`, managing the lifecycle of a `Test Execution` (including mocking and **DI**), and producing a **Test Result**. | `Execution Phase` |
| **Assertion** | A declaration that a certain condition must be true for a test to pass. In `Kontrakt`, `Assertions` are the final step in verifying that a **Test Target**'s behavior fulfills its **Contract**. | `Assert`, `Verification` |
| **Status** | A `Value Object` representing the outcome of a **Test Execution** or **Assertion**. Common values include `PASSED`, `FAILED`, and `SKIPPED`. | `Test Status`, `Outcome` |
| **Test Result** | The outcome of a single **Test Execution**, containing the **Status** (e.g., Passed, Failed) and any error details. | `Execution Result` |
| **Test Run** | The complete, end-to-end execution of the `Kontrakt` framework, encompassing discovery, execution for all found **Test Target**s, and reporting. | `Full Test Suite Run` |
| **Report** | The final, user-facing output that aggregates all **Test Result**s from a **Test Run**. | `Test Report`, `Summary` |
| **Reporting Context** | The architectural boundary responsible for aggregating all **Test Result**s from the `Test Run` and generating the final, user-facing **Report**. | `Reporting Phase` |
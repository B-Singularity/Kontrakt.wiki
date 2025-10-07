# DDD: Ubiquitous Language for Kontrakt

This document defines the official, shared vocabulary used throughout the `Kontrakt` project. This language will be used consistently in our code (class, method, variable names), documentation, and discussions to eliminate ambiguity and ensure a shared understanding of the domain.

| Term | Definition | Aliases / Related Terms |
| :--- | :--- | :--- |
| **Contract** | A Kotlin `interface` marked with a `Kontrakt` annotation. It defines the set of public behaviors that must be verified for all its implementations. | `Annotated Interface`, `Testable Interface` |
| **Test Target** | A concrete `class` that implements a **Contract**. This is the primary subject of a test execution. | `Implementation`|
| **Test Specification** | An immutable "plan" for a single **Test Target**, created during the Discovery phase. It contains what the target is and what dependencies it has. | `Test Plan`, `Discovery Result` |
| **Discovery & Planning Context** | The architectural boundary responsible for scanning user code to discover `Contracts` and `Test Targets`, and creating the `Test Specification` for each target. | `Discovery Phase` |
| **Execution Context** | The architectural boundary responsible for taking a `Test Specification`, managing the lifecycle of a `Test Execution`, and producing a `Test Result`. | `Execution Phase` |
| **Reporting Context** | The architectural boundary responsible for aggregating all `Test Result`s from the `Test Run` and generating the final, user-facing `Report`. | `Reporting Phase` |
| **Test Context** | The live, stateful environment for a single test execution. It holds the **Test Target** instance and all of its mocked dependencies. | `Test Fixture`, `Execution Environment` |
| **Test Execution** | The entire dynamic process of testing one **Test Target**, from setting up the **Test Context** to recording the final **Test Result**. | `Single Test Run` |
| **Test Result** | The outcome of a single **Test Execution**, containing the status (e.g., Passed, Failed) and any error details. | `Outcome`, `Execution Result` |
| **Test Run** | The complete, end-to-end execution of the `Kontrakt` framework for a given session, encompassing discovery, execution for all found **Test Target**s, and reporting. | `Full Test Suite Run` |
| **Report** | The final, user-facing output that aggregates all **Test Results** from a **Test Run**. | `Test Report`, `Summary` |
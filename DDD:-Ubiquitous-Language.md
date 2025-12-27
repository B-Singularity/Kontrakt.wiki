# DDD: Ubiquitous Language for Kontrakt (v2.2)

This document defines the official, shared vocabulary used throughout the `Kontrakt` project. It reflects the architecture of the **Discovery**, **Generation**, and **Execution** bounded contexts.

## 1. Discovery & Planning
*(Bounded Context: Discovery)*

| Term | Definition | Aliases / Related Terms |
| :--- | :--- | :--- |
| **Contract** | An interface marked with `@Contract` defining behavioral constraints. | `Behavioral Contract` |
| **Data Contract** | A class marked with `@DataContract` defining data integrity constraints. | `State Contract` |
| **Scan Scope** | The boundary within which the framework searches for contracts (e.g., `All`, `Packages`, `Classes`). | `Search Scope` |
| **Compliance Strategy** | The logic that determines *if* and *how* a class should be tested (e.g., `InterfaceContractStrategy`, `ClassDataContractStrategy`). | `Selection Strategy` |
| **Mocking Strategy** | The decision on how to resolve a dependency for the Test Target. Types: `Real` (Environment), `StatelessMock` (Service), `StatefulFake` (Repository). | `Resolution Strategy` |
| **Test Target** | The concrete implementation (SUT) identified for testing. Wrapped in `DiscoveredTestTarget` metadata. | `SUT`, `Target Class` |
| **TestSpecification** | The immutable "Blueprint" containing the Target, its required dependencies, and the assigned strategies. | `Test Plan` |

## 2. Data Generation & Factory
*(Bounded Context: Generator)*

| Term | Definition | Aliases / Related Terms |
| :--- | :--- | :--- |
| **Fixture Generator** | The service responsible for automatically creating random data, mocks, and objects based on type definitions. | `Auto-Fixture` |
| **Generation Request** | A Value Object encapsulating *what* to create (Type, Name, Annotations). | `Request DTO` |
| **Generation Context** | A stateful object tracking the **Recursion History** and providing the seeded `Random` instance. | `Recursion Context` |
| **Recursive Generation** | The process of creating nested object graphs while preventing infinite loops via depth checks. | `Deep Generation` |
| **Test Instance Factory** | The service that orchestrates the **Dependency Injection (DI)** to instantiate the Test Target. | `DI Factory` |

## 3. Execution & Validation
*(Bounded Context: Execution)*

| Term | Definition | Aliases / Related Terms |
| :--- | :--- | :--- |
| **Ephemeral Context** | A short-lived `Entity` holding the live Object Graph (Target + Dependencies) for a single test run. | `TestContext`, `Sandbox` |
| **Scenario Control** | The interface enabling the definition of stubbing behavior (e.g., `every { ... } returns ...`) within a test. | `Stubbing API` |
| **Configuration Validator** | A "Pre-flight Check" service that ensures annotations are logically consistent *before* execution (e.g., `min < max`). | `Static Validator` |
| **Contract Validator** | The runtime service that verifies if a value complies with constraints (e.g., `@Positive`). | `Runtime Validator` |
| **Constructor Compliance** | A specialized verification process ensuring the Target's constructor correctly handles invalid inputs. | `Defensive Check` |

## 4. Reporting & Diagnosis
*(Bounded Context: Reporting)*

| Term | Definition | Aliases / Related Terms |
| :--- | :--- | :--- |
| **AssertionRecord** | A detailed log of a single check, containing `Expected` vs `Actual` values and a status (`PASSED`/`FAILED`). | `Check Result` |
| **TestResult** | The immutable final outcome of a Test Execution, aggregating all assertion records and duration. | `Execution Report` |
| **TestStatus** | The high-level diagnosis of the run. <br>• **Passed**: All checks OK.<br>• **AssertionFailed**: Logic/Contract violation.<br>• **ExecutionError**: Unexpected crash. | `Verdict` |
| **Contract Violation** | A specific type of failure where the SUT breaks the rules defined in the `@Contract`. | `Violation` |
| **Configuration Error** | A failure caused by incorrect user usage (e.g., invalid annotation usage), stopping the test before it starts. | `User Error` |
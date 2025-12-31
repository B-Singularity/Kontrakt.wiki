# DDD: Ubiquitous Language for Kontrakt (v3.1)

This document defines the official, shared vocabulary used throughout the `Kontrakt` project. It reflects the architecture of the **Discovery**, **Generation**, **Execution**, and **Reporting** bounded contexts.

## 1. Initialization & Discovery
*(Bounded Context: Discovery)*

| Term | Definition | Aliases / Related Terms |
| :--- | :--- | :--- |
| **Launcher** | The entry point that boots the framework without JUnit. It accepts arguments and triggers the scanning process. | `KontraktLauncher` |
| **Contract Clause** | **[New]** An immutable object representing a single rule derived from an annotation (e.g., `@IntRange`). It contains the `Subject`, `Predicate`, and `Parameters`. | `The Law`, `Clause` |
| **Contract** | An interface marked with `@Contract` defining behavioral constraints using multiple `ContractClauses`. | `Behavioral Contract` |
| **Data Contract** | A class marked with `@DataContract` defining data integrity constraints. | `State Contract` |
| **Scan Scope** | The boundary within which the framework searches for contracts (e.g., `All`, `Packages`, `Classes`). | `Search Scope` |
| **Compliance Strategy** | The logic that determines *if* and *how* a class should be tested (e.g., `InterfaceContractStrategy`, `ClassDataContractStrategy`). | `Selection Strategy` |
| **Mocking Strategy** | The decision on how to resolve a dependency for the Test Target. Types: `Real`, `StatelessMock`, `StatefulFake`. | `Resolution Strategy` |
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
| **Ephemeral Context** | A short-lived `Entity` holding the live Object Graph (Target + Dependencies) for a single test run. It must be discarded immediately after execution. | `TestContext`, `Sandbox` |
| **TestResultEvent** | **[New]** An asynchronous DTO emitted immediately after execution, containing the raw result data to be consumed by the Reporting Context. | `Result Payload` |
| **Scenario Control** | The interface enabling the definition of stubbing behavior (e.g., `every { ... } returns ...`) within a test. | `Stubbing API` |
| **Configuration Validator** | A "Pre-flight Check" service that ensures annotations are logically consistent *before* execution. | `Static Validator` |
| **Contract Validator** | The runtime service that verifies if a value complies with the `ContractClause`. | `Runtime Validator` |
| **Constructor Compliance** | A specialized verification process ensuring the Target's constructor correctly handles invalid inputs. | `Defensive Check` |

## 4. Reporting & Diagnosis
*(Bounded Context: Reporting)*

| Term | Definition | Aliases / Related Terms |
| :--- | :--- | :--- |
| **Failure Card** | **[New]** The structured visual representation of a failure, separating "Expected Behavior" (Law) from "Actual Violation" (Fact). | `Console Card` |
| **Error Code** | **[New]** A machine-readable, hierarchical identifier for the failure type (e.g., `CONTRACT.RANGE.MAX_EXCEEDED`). Used for statistics and CI. | `Violation Code` |
| **Attribution** | **[New]** The explicit identification of the responsible party: Class, Method, and **Parameter**. | `Responsibility`, `Culprit` |
| **Contract Clause (View)** | The "Expected" section of the report. It displays the human-readable rule derived from the annotation. | `Expected Behavior` |
| **Violation Details** | The "Actual" section of the report. It contains the specific `Input`, `Actual Value`, and `Expected Value` that caused the failure. | `Actual Violation` |
| **Synthetic Snapshot** | A generated string of executable code that reconstructs the exact method call and arguments used in a test. | `Code Snippet`, `Reproduction` |
| **AssertionRecord** | The persisted data object containing the `Status`, `Error Code`, `Attribution`, `Contract Clause`, and `Violation Details`. | `Test Result Log` |
| **TestRun** | The aggregate root representing the entire session of tests. | `Session` |
| **Reporting Configuration** | User settings defining policies like `Archive Mode` (File Strategy) and `Verbosity`. | `View Config` |
| **View vs Storage** | The distinction between what is *saved* (Storage: 100% of data including JSON schema) and what is *shown* (View: Filtered by Configuration). | `Filter Logic` |
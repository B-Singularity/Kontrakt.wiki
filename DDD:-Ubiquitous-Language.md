# DDD: Ubiquitous Language for Kontrakt (v3.3)

This document defines the official, shared vocabulary used throughout the `Kontrakt` project. It reflects the architecture of the **Discovery**, **Generation**, **Execution**, and **Reporting** bounded contexts.

## 1. Initialization & Discovery
*(Bounded Context: Discovery)*

| Term | Definition | Aliases / Related Terms |
| :--- | :--- | :--- |
| **Launcher** | The entry point that boots the framework without JUnit. It accepts arguments and triggers the scanning process. | `KontraktLauncher` |
| **Scan Scope** | The boundary within which the framework searches for contracts (e.g., `All`, `Packages`, `Classes`). | `ScanScope` |
| **Test Specification** | The immutable "Blueprint" containing the Target, its Execution Mode (`ContractAuto` / `UserScenario`), and required dependencies. | `TestSpecification` |
| **Test Target** | The concrete implementation (SUT) identified for testing. Contains metadata like `fullyQualifiedName`. | `DiscoveredTestTarget` |
| **Dependency Metadata** | A descriptor for a constructor parameter, defining its name, type, and **Mocking Strategy** (Real, Mock, Fake). | `DependencyMetadata` |
| **Mocking Strategy** | The decision on how to resolve a dependency. Computed during discovery based on the type (Interface vs Class). | `MockingStrategy` |

## 2. Data Generation & Factory
*(Bounded Context: Generator)*

| Term | Definition | Aliases / Related Terms |
| :--- | :--- | :--- |
| **Phase 1: Setup** | The critical lifecycle phase where `TestInstanceFactory` attempts to instantiate the Target. **Failure here is fatal** (Setup Failure). | `Creation Phase`, `Assembly` |
| **Fixture Generator** | The service responsible for recursively creating random data and objects. **It must swallow internal exceptions** and retry using Fallbacks. | `FixtureGenerator` |
| **Generation Request** | A Value Object encapsulating *what* to create (Type, Annotations, Parameter Name). | `GenerationRequest` |
| **Generation Context** | A stateful object tracking the **Recursion History** and providing the seeded `Random` instance. | `GenerationContext` |
| **Generative Fallback** | The logic where the Generator switches strategies (e.g., Constructor -> Mock) upon failure. | `Retry Logic` |
| **Terminal Generator** | A generator that produces a value without further recursion (e.g., `Int`, `String`, `Enum`). | `TerminalGenerator` |
| **Recursive Generator** | A generator that delegates back to the main loop to create complex objects or collections. | `RecursiveGenerator` |

## 3. Execution & Validation
*(Bounded Context: Execution)*

| Term | Definition | Aliases / Related Terms |
| :--- | :--- | :--- |
| **Phase 2: Execution** | The lifecycle phase where the fully assembled test target is invoked. Controlled by the Interceptor Chain. | `Runtime Phase` |
| **Result Resolver** | The **Central Brain** interceptor. It catches all unhandled exceptions, performs **Coordinate Mining**, and normalizes results. | `ResultResolverInterceptor` |
| **Coordinate Mining** | The process of analyzing a Stack Trace to extract the exact **File Name** and **Line Number** of an event using `ExceptionUtils`. | `Source Mapping` |
| **Stack Trace Filter** | The logic that programmatically removes internal framework frames (e.g., `execution.*`, `reflect.*`) from the report. | `Trace Sanitizer` |
| **Ephemeral Context** | A short-lived object holding the live `targetInstance` and `dependencies` for a single test run. Discarded immediately after. | `EphemeralTestContext` |
| **Scenario Executor** | The terminal component that performs the actual `method.invoke()`. It is stateless and does not catch exceptions. | `TestScenarioExecutor` |
| **Assertion Rule** | An object representing the violated contract rule (e.g., "Must be positive"). Found inside `ContractViolationException`. | `AssertionRule` |

## 4. Reporting & Diagnosis
*(Bounded Context: Reporting)*

| Term | Definition | Aliases / Related Terms |
| :--- | :--- | :--- |
| **Blame Assignment** | The logic determining whether a failure is the **User's fault** or a **Framework bug**. | `Fault Attribution` |
| **Setup Failure** | A failure in Phase 1 caused by **User Configuration** (e.g., `KontraktConfigurationException`). The user must fix their code. | `User Fault` |
| **Internal Error** | A crash caused by a **Framework Bug** (e.g., `KontraktInternalException`, Uncaught NPE). Reported with a "Report Bug" banner. | `Framework Fault` |
| **Assertion Record** | The persisted data object containing the `Status` (Passed/Failed/Error), `Message`, and `Coordinates`. | `AssertionRecord` |
| **Failure Card** | The structured visual representation of a failure, separating "Expected" from "Actual". | `Console Card` |
| **Source Coordinate** | The pair of `FileName` and `LineNumber`. Guaranteed for failures; lazy for successes (unless `TraceMode` is ON). | `Location` |
| **Reporting Configuration** | User settings defining policies like `Trace Mode`, `Archive Mode`, and `Verbosity`. | `ReportingConfig` |
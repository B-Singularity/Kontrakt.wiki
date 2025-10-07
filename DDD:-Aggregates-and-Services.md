# DDD: Aggregates and Domain Services

This document provides a detailed blueprint of the core tactical patterns used within the `Kontrakt` framework. It serves as the single source of truth for the composition, responsibilities, and consistency rules of our domain's Aggregates and Domain Services.

---

## Aggregates in Kontrakt

Aggregates are clusters of domain objects that are treated as a single unit for data changes. They are responsible for enforcing consistency rules (invariants) within their boundary via the Aggregate Root.

### The `TestSpecification` Aggregate
- **Context:** `Discovery & Planning Context`
- **Aggregate Root:** `TestSpecification`
- **Responsibility:** To represent the complete, immutable "plan" or "blueprint" for testing a single `Test Target`.
- **Invariants (Consistency Rules):**
  - A `TestSpecification` must always refer to exactly one `Test Target`.
  - Once created, a `TestSpecification` is immutable.
- **Composition:**
  - `TargetClass` (Value Object)
  - A list of `DependencyMetadata` (Value Objects)

### The `TestExecution` Aggregate
- **Context:** `Execution Context`
- **Aggregate Root:** `TestExecution`
- **Responsibility:** To manage the entire lifecycle and state of a single, live test run for one `Test Target`.
- **Invariants (Consistency Rules):**
  - A `TestResult` can only be recorded once for a single execution.
  - The final `Status` cannot be changed after being set.
- **Composition:**
  - `TestContext` (Entity)
  - `TestResult` (Value Object)
  - A list of `AssertionRecord` (Value Objects)

### The `TestRunReport` Aggregate
- **Context:** `Reporting Context`
- **Aggregate Root:** `TestRunReport`
- **Responsibility:** To collect all `TestResult`s and provide a final summary of the entire `Test Run`.
- **Invariants (Consistency Rules):**
  - The list of `TestResult`s is append-only.
  - The `RunSummary` must always be consistent with the collected `TestResult`s.
- **Composition:**
  - A collection of all `TestResult`s (Value Objects)
  - `RunSummary` (Value Object)

---

## Domain Services in Kontrakt

Domain Services are stateless operations that encapsulate domain logic that doesn't naturally belong to a single Aggregate.

### `TestDiscoverer`
- **Context:** `Discovery & Planning Context`
- **Responsibility:** A stateless service that performs the `Classpath Scan`. It acts as a factory to create `TestSpecification` aggregates.

### `MockingEngine`
- **Context:** `Execution Context`
- **Responsibility:** A stateless service that abstracts away the specific mocking library (e.g., Mockito, MockK). It is used by the `TestContext`.

### `ReportGenerator`
- **Context:** `Reporting Context`
- **Responsibility:** A stateless service that takes a collection of all `TestResult`s from a `Test Run`. It is responsible for **formatting both successful and failed results**, calculating a summary, and using this information to build the final `TestRunReport` aggregate. It encapsulates all logic related to creating the final user-facing output.
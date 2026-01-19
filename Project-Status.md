# 📢 Project Status

## ✨ Recent Achievements
* **Architectural Overhaul**: Successfully transitioned to a **Hexagonal Architecture (Ports & Adapters)** with strict Domain-Driven Design principles.
* **Core Observability**: Established the foundational structures for **Interceptors**, **Auditing**, and the independent **Reporting Domain**.

## 🚀 Upcoming Updates
* **v1.0 Official Release**: The first stable major release of Kontrakt is scheduled, featuring a fully independent execution engine without JUnit dependencies.

## 🚧 Work in Progress

### 1. Reporting & CI/CD Integration
* **Status**: *Active Development*
* **Goal**: expanding the newly established `reporting` domain to serve as the single source of truth for CI/CD pipelines.
    * [ ] **Standard Artifact Generator**: Implementing logic for `TEST-*.xml` (Jenkins/GitHub Actions compatible) and `kontrakt-result.json` snapshots.
    * [ ] **CI-Friendly Output**: Auto-detection of CI environments to disable ANSI colors and enable Plain Text logging.

### 2. Standalone Execution Ecosystem
* **Status**: *Prototyping*
* **Goal**: Complete decoupling from JUnit 5 to orchestrate test discovery and execution directly via a native launcher.
    * [ ] **Native CLI Launcher**: Developing a standalone launcher based on `void main(args)` to integrate directly with Gradle `JavaExec`.
    * [ ] **Process Exit Code Strategy**: Implementing precise exit codes (0 for success, 1 for failure) based on aggregated test results.

### 3. Native IntelliJ Plugin
* **Status**: *Research & Design*
* **Goal**: Providing first-class IDE support by rejecting console-based workarounds.
    * [ ] Implementation of `TestFramework`, `RunLineMarkerContributor`, and `RunConfiguration` extensions for the IntelliJ Platform.
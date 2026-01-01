# 📢 Project Status

## 🚀 Upcoming Updates
* **v1.0 Official Release**: The first stable major release of Kontrakt is scheduled, featuring a fully independent execution engine without JUnit dependencies.

## 🚧 Work in Progress
* **Reporting Domain & System**: Designing a dedicated domain for test result aggregation. This system will serve as the single source of truth for generating CI/CD XML reports and providing structured data to the IntelliJ Plugin.
* **Native IntelliJ Plugin**: Developing a full-featured IntelliJ Platform Plugin (implementing `TestFramework`, `RunLineMarkerContributor`, `RunConfiguration`) to provide first-class IDE support, rejecting console-based workarounds.
* **Standalone Execution Ecosystem**: Decoupling from JUnit 5. Developing a native CLI Launcher to orchestrate test discovery and execution directly.
* **Proprietary CI/CD Integration System**: Establishing an independent build and reporting pipeline that completely bypasses the JUnit Platform.
    * [ ] **Native CLI Launcher**: Developing a standalone launcher based on `void main(args)` instead of `TestEngine` (integrating with Gradle `JavaExec`).
    * [ ] **Process Exit Code Strategy**: Implementing logic to return precise process exit codes (0 for success, 1 for failure) based on test results.
    * [ ] **CI-Friendly Output**: Supporting auto-detection of CI environments to disable ANSI colors and enable Plain Text logging mode.
    * [ ] **Standard Artifact Generator**: Implementing generation logic for `TEST-*.xml` (Jenkins/GitHub Actions compatible) and `kontrakt-result.json` snapshots for debugging.
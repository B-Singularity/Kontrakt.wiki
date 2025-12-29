# 📢 Project Status

## 🚀 Upcoming Updates
* **v1.0 Official Release**: The first stable major release of Kontrakt is scheduled, featuring a fully independent execution engine without JUnit dependencies.

## 🚧 Work in Progress
* **Reporting Domain & System**: Designing a dedicated domain for test result aggregation. This system will serve as the single source of truth for generating CI/CD XML reports and providing structured data to the IntelliJ Plugin.
* **Native IntelliJ Plugin**: Developing a full-featured IntelliJ Platform Plugin (implementing `TestFramework`, `RunLineMarkerContributor`, `RunConfiguration`) to provide first-class IDE support, rejecting console-based workarounds.
* **Standalone Execution Ecosystem**: Decoupling from JUnit 5. Developing a native CLI Launcher to orchestrate test discovery and execution directly.
* **Automated Custom Test Setup**: Refactoring the architecture to automate the initialization of custom test environments within the new standalone runner.
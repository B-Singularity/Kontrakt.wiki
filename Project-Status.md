# 📢 Project Status

## 🚀 Upcoming Updates
* **v1.0 Official Release**: The first stable major release of Kontrakt is scheduled, featuring a fully independent execution engine without JUnit dependencies.

## 🚧 Work in Progress
* **Reporting Domain & System**: Designing a dedicated domain for test result aggregation. Implementing `ConsoleReporter` with TeamCity Service Message support for native IDE integration and XML generation for CI/CD compatibility.
* **Standalone Execution Ecosystem**: Decoupling from JUnit 5. Developing a native CLI Launcher to orchestrate test discovery and execution directly.
* **Automated Custom Test Setup**: Refactoring the architecture to automate the initialization of custom test environments within the new standalone runner.
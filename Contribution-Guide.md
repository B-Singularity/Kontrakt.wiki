# Contributing to Kontrakt

Thank you for your interest in contributing to Kontrakt! We welcome contributions of all kinds, from bug reports and documentation improvements to new features. To ensure the project remains consistent and well-structured, please follow the guidelines below.

---

## 1. Architectural Principles

Before writing any code, it is crucial to understand the core architectural principles that guide this project. All contributions must respect these principles.

- **Hexagonal Architecture:** `Kontrakt` is built upon a Hexagonal Architecture (Ports and Adapters). The core domain logic is kept completely independent of external technologies like test runners or classpath scanners.
  - **For more details, please read: [[ADR-001: Adoption of Hexagonal Architecture]]**

- **Domain-Driven Design (DDD):** The core logic is designed using DDD principles to manage complexity and create an expressive model.
  - **Before contributing, please familiarize yourself with our [[DDD in Kontrakt|DDD Overview]] and the project's [[DDD: Ubiquitous Language|Ubiquitous Language]].**

---

## 2. Development Workflow

We follow a standard development workflow based on **GitHub Flow**.

### Branching Strategy

1.  Always start your work from an up-to-date `main` branch.
2.  Create a new branch for your work with a descriptive name, prefixed by its type (e.g., `feature/`, `fix/`, `docs/`).
3.  Once your work is complete, submit a Pull Request to the `main` branch.

### Commit Message Convention

We follow the **[Conventional Commits](https://www.conventionalcommits.org/)** specification. This is important for automating our release process. Please adhere to the `<type>(<scope>): <subject>` format.

---

## 3. Submitting a Pull Request

1.  Ensure all new and existing tests pass locally by running `./gradlew build`.
2.  Push your branch and open a Pull Request.
3.  Fill out the Pull Request template as completely as possible.
4.  Wait for all CI checks to pass. A maintainer will then review your code.

We look forward to your contributions!
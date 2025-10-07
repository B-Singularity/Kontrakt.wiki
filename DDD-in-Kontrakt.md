# DDD in Kontrakt

Kontrakt adopts Domain-Driven Design (DDD) as its core architectural methodology for designing the `Kontrakt` framework. The primary reason for this choice is my belief that **DDD provides the most effective and practical guide to achieving a truly object-oriented design.**

Since Kontrakt is designed as a long-term, evolving framework, architectural extensibility is a primary goal. DDD provides the tools to build a solid foundation by "appropriately dividing" responsibilities into Bounded Contexts, and "appropriately grouping" related concepts into Aggregates the framework's complex responsibilities from the very beginning. This process establishes the strong architectural "pillars" needed for future growth and maintainability.

This section of the Wiki serves as the architectural foundation of Kontrakt, documenting our DDD journey and its resulting domain model. The following pages provide a detailed blueprint of my architecture:

- **[[DDD: Event Storming]]**: The workshop results that map the core process flow of the framework.
- **[[DDD: Ubiquitous Language]]**: The official dictionary of terms used within the `Kontrakt` domain.
- **[[DDD: Bounded Contexts]]**: The high-level architectural boundaries that separate the framework's responsibilities.
- **[[DDD: Aggregates and Services]]**: The detailed blueprint of the core domain objects and their behaviors.
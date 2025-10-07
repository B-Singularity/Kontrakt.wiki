# DDD in Kontrakt

Domain-Driven Design (DDD) is the core methodology used to design the `Kontrakt` framework. This choice is rooted in the principle that DDD offers the most effective and practical path to a truly object-oriented design.

As `Kontrakt` is a long-term, evolving project, extensibility is a primary architectural goal. DDD provides the patterns to build a solid foundation from the outset by "appropriately dividing" responsibilities into **Bounded Contexts** and "appropriately grouping" them into **Aggregates**. This process establishes the strong architectural pillars required for future growth and maintainability.

This section of the Wiki documents the project's DDD journey and the resulting domain model. The following pages provide a detailed blueprint of the `Kontrakt` architecture:

- **[[DDD: Event Storming]]**: The workshop results that map the core process flow of the framework.
- **[[DDD: Ubiquitous Language]]**: The official dictionary of terms used within the `Kontrakt` domain.
- **[[DDD: Bounded Contexts]]**: The high-level architectural boundaries that separate the framework's responsibilities.
- **[[DDD: Aggregates and Services]]**: The detailed blueprint of the core domain objects and their behaviors.
# DDD in Kontrakt

I adopt Domain-Driven Design (DDD) as the core methodology for designing the `Kontrakt` framework. The primary reason for this choice is my belief that **DDD provides the most effective and practical guide to achieving a truly object-oriented design.**

For a long-term project like `Kontrakt`, extensibility is a primary architectural goal. DDD provides the tools to build a solid foundation by **"appropriately dividing"** (into Bounded Contexts) and **"appropriately grouping"** (into Aggregates) the framework's complex responsibilities from the very beginning. This process establishes the strong architectural "pillars" needed for future growth and maintainability.

This section of the Wiki documents our DDD journey and the resulting domain model. The following pages provide a detailed blueprint of my architecture:

- **[[DDD: Event Storming]]**: The workshop results that map the core process flow of the framework.
- **[[DDD: Ubiquitous Language]]**: The official dictionary of terms used within the `Kontrakt` domain.
- **[[DDD: Bounded Contexts]]**: The high-level architectural boundaries that separate the framework's responsibilities.
- **[[DDD: Aggregates and Services]]**: The detailed blueprint of the core domain objects and their behaviors.
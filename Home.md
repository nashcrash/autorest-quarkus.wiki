# Autorest Quarkus

**Autorest Quarkus** is an annotation-processor-based library that automatically generates a full CRUD REST layer — Repository, Mapper, Service and JAX-RS Controller (and optionally a REST Client) — for an entity/DTO pair, on top of Quarkus, Panache, MapStruct and Lombok.

You write two classes (an entity and a DTO), annotate the entity with [`@ResourceAPI`](ResourceAPI-Annotation.md), and the rest of the CRUD stack is generated for you at compile time, for both SQL and MongoDB, with optional support for reactive endpoints, aggregation pipelines, and historical (time-validity) entities.

This wiki is the detailed technical reference for the library. For a quick installation + minimal example, see the [README](https://github.com/nashcrash/autorest-quarkus#readme).

## Getting started

- [Getting Started](Getting-Started.md) — dependencies, Maven setup, and a minimal end-to-end example.
- [Core Concepts](Core-Concepts.md) — how the annotation processor works and what it generates.

## Entities, DTOs and identifiers

- [Entities and DTOs](Entities-and-DTOs.md) — the base classes for SQL, MongoDB, and historical (time-validity) entities.
- [The `@ResourceAPI` Annotation](ResourceAPI-Annotation.md) — full reference and the generated CRUD endpoints.
- [Identifiers](Identifiers.md) — SQL auto-increment vs. MongoDB logical/hash IDs with `IdUtils`.

## Feature reference

- [Querying and Filtering](Querying-and-Filtering.md) — the generic `query` parameter, `QueryBuilder`, and `FindDTO` (pagination/sorting).
- [Reactive APIs and REST Clients](Reactive-and-Client.md) — `@Reactive` and `@ResourceClient`.
- [Aggregate Pipelines](Aggregate-Pipelines.md) — `@Aggregate` and `PipelineUtils` for MongoDB aggregation endpoints.
- [Context and Headers](Context-and-Headers.md) — `ContextBean`, header propagation, and `RequiredFilter`.
- [Validation](Validation.md) — additional Bean Validation constraints (`@CheckNotNullFields`, `@MultipleDateTimeFormat`).
- [Exception Handling and the Strategy Pattern](Exception-Handling-and-Strategy.md) — `CustomException`, `ExceptionStrategy`, and the reusable `@Strategy` qualifier.

## Testing

- [Testing](Testing.md) — writing YAML-driven tests with `AbstractTestEngine` and `TestCasesProperties`.

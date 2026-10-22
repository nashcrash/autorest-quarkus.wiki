# Autorest Quarkus

**Autorest Quarkus** is an annotation-processor-based library that automatically generates a full CRUD REST layer — Repository, Mapper, Service and JAX-RS Controller (and optionally a REST Client) — for an entity/DTO pair, on top of Quarkus, Panache, MapStruct and Lombok.

You write two classes (an entity and a DTO), annotate the entity with [`@ResourceAPI`](ResourceAPI-Annotation), and the rest of the CRUD stack is generated for you at compile time, for both SQL and MongoDB, with optional support for reactive endpoints, aggregation pipelines, and historical (time-validity) entities.

This wiki is the detailed technical reference for the library. For a quick installation + minimal example, see the [README](https://github.com/nashcrash/autorest-quarkus#readme).

## Getting started

- [Getting Started](Getting-Started) — dependencies, Maven setup, and a minimal end-to-end example.
- [Core Concepts](Core-Concepts) — how the annotation processor works and what it generates.

## Entities, DTOs and identifiers

- [Entities and DTOs](Entities-and-DTOs) — the base classes for SQL, MongoDB, and historical (time-validity) entities.
- [The `@ResourceAPI` Annotation](ResourceAPI-Annotation) — full reference and the generated CRUD endpoints.
- [Identifiers](Identifiers) — the technical `id` that identifies one version (SQL identity column vs. MongoDB ULID) and the `businessKey` that identifies the entity over time, with `businessKeyFields` and `IdUtils`.

## Feature reference

- [Querying and Filtering](Querying-and-Filtering) — the generic `query` parameter, `QueryBuilder`, and `FindDTO` (pagination/sorting).
- [Reactive APIs and REST Clients](Reactive-and-Client) — `@Reactive` and `@ResourceClient`.
- [Aggregate Pipelines](Aggregate-Pipelines) — `@Aggregate` and `PipelineUtils` for MongoDB aggregation endpoints.
- [Context and Headers](Context-and-Headers) — `ContextBean`, header propagation, and `RequiredFilter`.
- [Validation](Validation) — per-verb validation groups (a `@NotNull` that blocks a POST but not a PATCH), plus the additional constraints `@CheckNotNullFields` and `@MultipleDateTimeFormat`.
- [Exception Handling and the Strategy Pattern](Exception-Handling-and-Strategy) — `CustomException`, `ExceptionStrategy`, and the reusable `@Strategy` qualifier.

## Testing

- [Testing](Testing) — writing YAML-driven tests with `AbstractTestEngine` and `TestCasesProperties`.

## AI-assisted development

- [Using Autorest Quarkus with an AI coding agent](AI-Agent-Guide) — a downloadable instruction file (`CLAUDE.md` / `AGENTS.md`) that makes an AI assistant use the library correctly instead of hand-writing the CRUD stack.

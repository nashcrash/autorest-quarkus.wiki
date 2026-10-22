# Core Concepts

Autorest Quarkus is built around one annotation processor, `AutoRestProcessor` (`io.github.nashcrash.autorest.processor.AutoRestProcessor`, in `C:\prj\lutech\autorest\autorest-quarkus-processor\src\main\java\io\github\nashcrash\autorest\processor\AutoRestProcessor.java`), which runs at compile time and turns an annotated entity into a full CRUD stack. This page explains the contract you write against and exactly what the processor does.

## The entity/DTO contract

You write two plain classes:

- **An entity** — extends one of the four abstract entity base classes (`AbstractEntitySQL`, `AbstractEntityMongo`, `AbstractEntityHistoricalSQL`, `AbstractEntityHistoricalMongo`), described in detail in [Entities and DTOs](Entities-and-DTOs).
- **A DTO** — extends one of the two abstract DTO base classes (`AbstractDTO`, `AbstractHistoricalDTO`), also described in [Entities and DTOs](Entities-and-DTOs).

You annotate the entity with:

- `@ResourceAPI(basePath, dto, businessKeyFields = {...}, generate = ...)` (required) — declares the REST base path and the DTO to map to/from, optionally the business fields the entity's `businessKey` is derived from (see [Identifiers and business keys](Identifiers)), and optionally which of the four generated layers (Repository/Mapper/Service/Resource) to skip via `generate()`. Full reference: [`@ResourceAPI` Annotation](ResourceAPI-Annotation).
- `@Reactive` (optional) — generates a reactive (Mutiny `Uni`-based) resource/service instead of a blocking one. See [Reactive APIs and REST Clients](Reactive-and-Client).
- `@ResourceClient(configKey)` (optional) — additionally generates a REST client interface for calling this resource from another service. See [Reactive APIs and REST Clients](Reactive-and-Client).
- `@Aggregate(...)` (optional, repeatable) — declares a MongoDB aggregation-pipeline endpoint. See [Aggregate Pipelines](Aggregate-Pipelines).
- `@Consumer` (optional) — read by the processor into the internal descriptor, but **no generator currently uses it**: placing it on an entity changes nothing in the generated code today. For consuming Kafka messages, write the consumer yourself and see [Exception Handling and Strategy](Exception-Handling-and-Strategy) for the deserialization-failure helper.

## What `AutoRestProcessor` does

`AutoRestProcessor` is registered for `@ResourceAPI`:

```java
@SupportedAnnotationTypes("io.github.nashcrash.autorest.api.ResourceAPI")
@SupportedSourceVersion(SourceVersion.RELEASE_21)
public class AutoRestProcessor extends AbstractProcessor
```

Its `process(Set<? extends TypeElement> annotations, RoundEnvironment roundEnv)` method iterates every element annotated with `@ResourceAPI` and calls `processElement(TypeElement entityElement)` for each one. `processElement` performs these steps, in order:

1. **Validate the database type.** `validateElement(TypeElement typeElement)` checks, via `processingEnv.getTypeUtils().isAssignable(...)`, whether the entity is assignable to `AbstractEntitySQL` or `AbstractEntityMongo`. If neither matches, it throws `IOException("@ResourceAPI can only be used on classes that extend AbstractEntity")`, which the caller turns into a compiler error. The result (`DatabaseType.SQL` or `DatabaseType.NOSQL`) drives which repository/resource superclass gets generated.
2. **Validate Lombok builder usage.** `checkLombokBuilder(TypeElement element)` is called once for the entity and once for the DTO. If the class has a non-`Object` superclass and uses `lombok.Builder` instead of `lombok.experimental.SuperBuilder`, it emits a compiler error (see [Getting Started](Getting-Started) for the exact message and rationale).
3. **Read the companion annotations.** It reads `@Reactive`, `@Consumer`, `@ResourceClient` and all repeated `@Aggregate` occurrences off the entity, and resolves the DTO `TypeElement` for the main mapping and for each `@Aggregate`.
4. **Assemble a `GenericRestApiDTO`** — an internal descriptor (base path, package, entity/DTO type names, database type, reactive/consumer/client flags, `businessKeyFields`, aggregate descriptors) that is passed to each generator. `businessKeyFields` is read through the annotation mirrors (`getBusinessKeyFieldsSafe`), because an array-valued attribute cannot be read off the annotation instance; only explicitly declared values end up in the list.
5. **Generate classes, in this fixed order**, each gated by `checkExists(...)`:
   1. **Repository** — `AutoRepositoryGenerator.generateRepository(...)`, class name `<Entity>Repository`.
   2. **Mapper** — `AutoMapperGenerator.generateMapper(...)`, class name `<Entity>Mapper` (abstract, MapStruct-annotated; MapStruct's own processor generates `<Entity>MapperImpl`).
   3. **Service** — `AutoServiceGenerator.generateService(...)`, class name `<Entity>Service`.
   4. **Client** (only if `@ResourceClient` is present) — `AutoClientGenerator.generateClient(...)`, class name `<Entity>Client`.
   5. **Resource** — `AutoResourceGenerator.generateResource(...)`, class name `<Entity>Resource`, the JAX-RS controller.

Every generated class carries a `@Generated` annotation (`jakarta.annotation.Generated`) pointing at `AutoRestProcessor` and a timestamp, plus a `// AUTO-GENERATED CODE BY AUTOREST-QUARKUS - DO NOT EDIT` file comment.

## The override mechanism

Before generating each class, the processor calls:

```java
private boolean checkExists(GenericRestApiDTO genericRestApiDTO, String suffix)
```

This builds the fully-qualified name `<package>.<EntityName><suffix>` (e.g. `com.example.catalog.ProductService`) and looks it up with `processingEnv.getElementUtils().getTypeElement(fullClassName)`. If a class with that exact name **already exists** — meaning you hand-wrote it in the same package — the processor logs a `Diagnostic.Kind.NOTE` (`SKIPPED : Class <fullClassName> already present`) and returns `false`, so that layer is **not** regenerated. If no such class exists, it returns `true` and the processor generates it.

This is checked independently for each of the five suffixes (`Repository`, `Mapper`, `Service`, `Client`, `Resource`), so you can override exactly one layer and let the processor keep generating the rest. For example, to add custom business logic you can hand-write:

```java
package com.example.catalog;

public class ProductService /* your own implementation */ {
    // custom logic here
}
```

As long as this class is named `ProductService` and lives in the same package as `Product`, the processor will skip generating it, while still generating `ProductRepository`, `ProductMapper`, and `ProductResource` for you.

### A second, independent gate: `generate()`

`@ResourceAPI` also carries a `generate()` attribute (`ResourceAPI.ClassesToGenerate`, **four** booleans — `repository`, `mapper`, `service`, `resource`, all defaulting to `true`; full reference in [`@ResourceAPI` Annotation](ResourceAPI-Annotation)). Each of those four generation steps checks its `generate()` flag and `checkExists(...)` together, ANDed:

```java
if (genericRestApiDTO.isRepository() && checkExists(genericRestApiDTO, "Repository")) { ... }
if (genericRestApiDTO.isMapper() && checkExists(genericRestApiDTO, "Mapper")) { ... }
if (genericRestApiDTO.isService() && checkExists(genericRestApiDTO, "Service")) { ... }
if (genericRestApiDTO.isResourceClient() && checkExists(genericRestApiDTO, "Client")) { ... }
if (genericRestApiDTO.isResource() && checkExists(genericRestApiDTO, "Resource")) { ... }
```

The Client step has no `generate()` flag: `isResourceClient` is set from the presence of `@ResourceClient` alone (`.isResourceClient(resourceClient != null)`), so the client is generated **if and only if** the entity carries that annotation. In 1.x the flag existed and the condition ORed it with the annotation, which generated a client for every entity; both are gone in 2.0.0.

The two mechanisms serve different intents: `generate` is a compile-time declaration — "never generate a Resource for this entity" — independent of whether a same-named class exists; `checkExists` is what makes hand-writing an override safe in the first place (without it, a hand-written class and the generated one would collide under the same name). Use `generate` when you know upfront you never want a layer generated; rely on `checkExists` (i.e. just write the class) when you want to override one layer's implementation while still letting the processor generate the rest.

## Generation flow

```mermaid
flowchart TD
    A["Entity extends AbstractEntitySQL / AbstractEntityMongo\n(+ Historical variant)"] --> P
    B["DTO extends AbstractDTO / AbstractHistoricalDTO"] --> P
    C["@ResourceAPI(basePath, dto, businessKeyFields)"] --> P
    D["Companion annotations:\n@Reactive, @ResourceClient,\n@Aggregate, @Consumer"] --> P
    P["AutoRestProcessor.processElement()"] --> R["&lt;Entity&gt;Repository"]
    P --> M["&lt;Entity&gt;Mapper\n(abstract, MapStruct)"]
    P --> S["&lt;Entity&gt;Service"]
    P --> RES["&lt;Entity&gt;Resource\n(JAX-RS controller)"]
    P -.->|only if @ResourceClient| CL["&lt;Entity&gt;Client"]
```

## See also

- [Entities and DTOs](Entities-and-DTOs)
- [`@ResourceAPI` Annotation](ResourceAPI-Annotation)
- [Reactive APIs and REST Clients](Reactive-and-Client)
- [Aggregate Pipelines](Aggregate-Pipelines)
- [Getting Started](Getting-Started)

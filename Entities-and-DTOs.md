# Entities and DTOs

Every entity and DTO used with Autorest Quarkus extends one of a small set of abstract base classes, all in package `io.github.nashcrash.autorest.common.entity`. This page describes each base class, the inheritance hierarchy, and how audit fields and ids get populated automatically.

## Base classes at a glance

| Class | Kind | Database | Historical | Adds fields |
|---|---|---|---|---|
| `AbstractEntity` | entity | — (root) | no | `insertionUser`, `lastModifiedUser`, `insertionDate` (`Instant`), `lastModifiedDate` (`Instant`) |
| `AbstractEntitySQL` | entity | SQL | no | `Long id` (`@Id @GeneratedValue(strategy = GenerationType.IDENTITY)`), `@MappedSuperclass` |
| `AbstractEntityMongo` | entity | MongoDB | no | `String id` (`@BsonId @BsonProperty("_id")`) |
| `AbstractEntityHistoricalSQL` | entity | SQL | yes | extends `AbstractEntitySQL`, adds `startValidityDate`, `endValidityDate` (`Instant`), implements `AbstractEntityHistorical` |
| `AbstractEntityHistoricalMongo` | entity | MongoDB | yes | extends `AbstractEntityMongo`, adds `startValidityDate`, `endValidityDate` (`Instant`), implements `AbstractEntityHistorical` |
| `AbstractDTO` | DTO | — | no | `String id`, `insertionUser`, `lastModifiedUser`, `insertionDate` (`Instant`), `lastModifiedDate` (`Instant`) |
| `AbstractHistoricalDTO` | DTO | — | yes | extends `AbstractDTO`, adds `startValidityDate`, `endValidityDate` (`Instant`) |

All six classes are annotated with Lombok `@Data`, `@NoArgsConstructor`, `@AllArgsConstructor`, `@FieldNameConstants` and `@SuperBuilder(toBuilder = true)`; every subclass additionally carries `@EqualsAndHashCode(callSuper = true)`. This is the annotation set your own entity/DTO classes must mirror (see [Getting Started](Getting-Started.md) for why `@SuperBuilder` specifically is mandatory).

`AbstractEntityHistorical` (`io.github.nashcrash.autorest.common.entity.AbstractEntityHistorical`) is a plain interface, not a base class:

```java
public interface AbstractEntityHistorical {
    Instant getStartValidityDate();
    void setStartValidityDate(Instant startValidityDate);
    Instant getEndValidityDate();
    void setEndValidityDate(Instant endValidityDate);
}
```

Both `AbstractEntityHistoricalSQL` and `AbstractEntityHistoricalMongo` implement it (Lombok's `@Data` supplies the getter/setter bodies), which lets shared code (notably `AbstractEntityMapper`, see below) check `entity instanceof AbstractEntityHistorical` regardless of the underlying database.

## Inheritance hierarchy

```mermaid
classDiagram
    class AbstractEntity {
        -String insertionUser
        -String lastModifiedUser
        -Instant insertionDate
        -Instant lastModifiedDate
    }
    class AbstractEntitySQL {
        -Long id
    }
    class AbstractEntityMongo {
        -String id
    }
    class AbstractEntityHistoricalSQL {
        -Instant startValidityDate
        -Instant endValidityDate
    }
    class AbstractEntityHistoricalMongo {
        -Instant startValidityDate
        -Instant endValidityDate
    }
    class AbstractEntityHistorical {
        <<interface>>
        +getStartValidityDate() Instant
        +setStartValidityDate(Instant)
        +getEndValidityDate() Instant
        +setEndValidityDate(Instant)
    }
    class AbstractDTO {
        -String id
        -String insertionUser
        -String lastModifiedUser
        -Instant insertionDate
        -Instant lastModifiedDate
    }
    class AbstractHistoricalDTO {
        -Instant startValidityDate
        -Instant endValidityDate
    }

    AbstractEntity <|-- AbstractEntitySQL
    AbstractEntity <|-- AbstractEntityMongo
    AbstractEntitySQL <|-- AbstractEntityHistoricalSQL
    AbstractEntityMongo <|-- AbstractEntityHistoricalMongo
    AbstractEntityHistorical <|.. AbstractEntityHistoricalSQL
    AbstractEntityHistorical <|.. AbstractEntityHistoricalMongo
    AbstractDTO <|-- AbstractHistoricalDTO
```

## Automatic audit fields and id population

You never set `insertionUser`, `lastModifiedUser`, `insertionDate`, `lastModifiedDate` (or, for Mongo, the id) yourself in normal use — they're populated by the generated mapper.

Every generated `<Entity>Mapper` extends `AbstractEntityMapper<ENTITY extends AbstractEntity, DTO extends AbstractDTO>` (`C:\prj\lutech\autorest\autorest-quarkus-api\src\main\java\io\github\nashcrash\autorest\common\entity\AbstractEntityMapper.java`). This class defines the MapStruct-mapped methods (`toDto`, `toEntity`, `patchToEntity`, `toDtos`, `toEntities`, `cloneToNewInstance`) and one plain `@AfterMapping` hook that MapStruct invokes after every entity-producing mapping:

```java
@AfterMapping
public void addExtraEntityData(@MappingTarget ENTITY entity) {
    String username = contextBean.get(ContextHeader.X_USERNAME.getValue());
    Instant now = Instant.now();
    if (StringUtils.isEmpty(entity.getInsertionUser())) {
        entity.setInsertionUser(username);
    }
    if (entity.getInsertionDate() == null) {
        entity.setInsertionDate(now);
    }
    entity.setLastModifiedUser(username);
    entity.setLastModifiedDate(now);
    if (entity instanceof AbstractEntityHistorical historical) {
        if (historical.getStartValidityDate() == null) {
            historical.setStartValidityDate(now);
        }
    }
    if (entity instanceof AbstractEntityMongo mongo && mongo.getId() == null) {
         mongo.setId(IdUtils.randomULID());
    }
}
```

Concretely, on every mapping into an entity:

- **`insertionUser`** is set from the `x-custom-username` request header (`ContextHeader.X_USERNAME`, read via the request-scoped `ContextBean`) — but only if it isn't already set, so it's not overwritten on updates. See [Context and Headers](Context-and-Headers.md) for how `ContextBean` and header propagation work.
- **`lastModifiedUser`** is always overwritten with the current username, on every mapping (create or update).
- **`insertionDate`** is set to `Instant.now()` only if it's currently `null` (so it's stamped once, on creation).
- **`lastModifiedDate`** is always overwritten with `Instant.now()`.
- **`startValidityDate`** — if the entity implements `AbstractEntityHistorical` — is set to `Instant.now()` only if it's currently `null`.
- **The Mongo `id`** — if the entity is an `AbstractEntityMongo` and its id is currently `null` — is assigned a random ULID via `IdUtils.randomULID()`.

This last point has one important exception: if you declared `@ResourceAPI(idFields = {...})`, the processor-generated `<Entity>Mapper` subclass overrides this behavior and computes a **deterministic** id via `IdUtils.generateId(...)` from the named fields instead of a random ULID. That mechanism (hash-based logical ids, collision behavior, `IdUtils`'s full API) is covered in [Identifiers](Identifiers.md) — this page only covers the default (random-id) path.

## Example: a SQL + historical entity/DTO pair

> _Illustrative example — the reference test module (`autorest-quarkus-test`) currently only demonstrates the MongoDB variant; this SQL/historical example is provided here for documentation purposes._

**`PriceListEntry.java`** — extends `AbstractEntityHistoricalSQL`:

```java
package com.example.pricing;

import io.github.nashcrash.autorest.api.ResourceAPI;
import io.github.nashcrash.autorest.common.entity.AbstractEntityHistoricalSQL;
import jakarta.persistence.Entity;
import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.EqualsAndHashCode;
import lombok.NoArgsConstructor;
import lombok.experimental.SuperBuilder;

@ResourceAPI(
        basePath = "/pricelistentries",
        dto = PriceListEntryDTO.class
)
@Entity
@Data
@EqualsAndHashCode(callSuper = true)
@SuperBuilder(toBuilder = true)
@NoArgsConstructor
@AllArgsConstructor
public class PriceListEntry extends AbstractEntityHistoricalSQL {
    private String sku;
    private Double unitPrice;
    private String currency;
}
```

**`PriceListEntryDTO.java`** — extends `AbstractHistoricalDTO`:

```java
package com.example.pricing;

import io.github.nashcrash.autorest.common.entity.AbstractHistoricalDTO;
import io.quarkus.runtime.annotations.RegisterForReflection;
import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.EqualsAndHashCode;
import lombok.NoArgsConstructor;
import lombok.experimental.SuperBuilder;

@Data
@EqualsAndHashCode(callSuper = true)
@SuperBuilder(toBuilder = true)
@NoArgsConstructor
@AllArgsConstructor
@RegisterForReflection
public class PriceListEntryDTO extends AbstractHistoricalDTO {
    private String sku;
    private Double unitPrice;
    private String currency;
}
```

Because `PriceListEntry` extends `AbstractEntityHistoricalSQL`, which implements `AbstractEntityHistorical`, the generated `PriceListEntryMapper`'s `addExtraEntityData` will stamp `startValidityDate` to "now" on creation, in addition to the usual audit fields; `id` (the SQL `Long` primary key) is left to the database (`GenerationType.IDENTITY`), not to the mapper.

## See also

- [Identifiers](Identifiers.md)
- [`@ResourceAPI` Annotation](ResourceAPI-Annotation.md)
- [Core Concepts](Core-Concepts.md)
- [Context and Headers](Context-and-Headers.md)

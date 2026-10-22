# Entities and DTOs

Every entity and DTO used with Autorest Quarkus extends one of a small set of abstract base classes, all in package `io.github.nashcrash.autorest.common.entity`. This page describes each base class, the inheritance hierarchy, and how audit fields, ids and business keys get populated automatically.

## Base classes at a glance

| Class | Kind | Database | Historical | Adds fields |
|---|---|---|---|---|
| `AbstractEntity` | entity | — (root) | no | `String businessKey` (since 2.0.0), `insertionUser`, `lastModifiedUser`, `insertionDate` (`Instant`), `lastModifiedDate` (`Instant`); `@MappedSuperclass` since 1.5.14 |
| `AbstractEntitySQL` | entity | SQL | no | `Long id` (`@Id @GeneratedValue(strategy = GenerationType.IDENTITY)`), `@MappedSuperclass` |
| `AbstractEntityMongo` | entity | MongoDB | no | `String id` (`@BsonId @BsonProperty("_id")`) |
| `AbstractEntityHistoricalSQL` | entity | SQL | yes | extends `AbstractEntitySQL`, adds `startValidityDate`, `endValidityDate` (`Instant`), implements `AbstractEntityHistorical` |
| `AbstractEntityHistoricalMongo` | entity | MongoDB | yes | extends `AbstractEntityMongo`, adds `startValidityDate`, `endValidityDate` (`Instant`), implements `AbstractEntityHistorical` |
| `AbstractDTO` | DTO | — | no | `String id`, `String businessKey` (since 2.0.0), `insertionUser`, `lastModifiedUser`, `insertionDate` (`Instant`), `lastModifiedDate` (`Instant`) |
| `AbstractHistoricalDTO` | DTO | — | yes | extends `AbstractDTO`, adds `startValidityDate`, `endValidityDate` (`Instant`) |

> **2.0.0 — breaking.** `businessKey` is new on both roots, so every entity table/collection gains a `businessKey` column/field and every DTO gains a `businessKey` JSON property. It is the stable identifier of the entity over time and the value the new `/businessKey/{businessKey}` endpoints work with — see [The two identifiers](#the-two-identifiers-id-and-businesskey) below.

All six classes are annotated with Lombok `@Data`, `@NoArgsConstructor`, `@AllArgsConstructor`, `@FieldNameConstants` and `@SuperBuilder(toBuilder = true)`; every subclass additionally carries `@EqualsAndHashCode(callSuper = true)`. This is the annotation set your own entity/DTO classes must mirror (see [Getting Started](Getting-Started) for why `@SuperBuilder` specifically is mandatory).

**MongoDB entities** (`AbstractEntityMongo`, `AbstractEntityHistoricalMongo`) have two setup requirements:

- **Replica set.** MongoDB must run as a replica set (a single node is fine) in dev and production too, not only in tests: the generated Mongo services write inside transactions (blocking: `@Transactional` on every write since 1.5.14; reactive: `patch`), which a standalone `mongod` rejects with a misleading "does not support retryable writes" error (or, for `PATCH`, `Transaction numbers are only allowed on a replica set member or mongos`). See [Getting Started](Getting-Started#mongodb-run-it-as-a-replica-set) for a local example.
- **`jakarta.persistence` on 1.5.14–1.5.16.** Because `AbstractEntity` carries `@jakarta.persistence.MappedSuperclass`, a MongoDB-only project (no Hibernate) on those versions fails to compile with `cannot access jakarta.persistence.MappedSuperclass` unless it adds `jakarta.persistence:jakarta.persistence-api` (`provided`) — see [Getting Started](Getting-Started#maven-coordinates). From 1.5.17 `autorest-quarkus-api` brings it itself.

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
        -String businessKey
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
        -String businessKey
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

## The two identifiers: `id` and `businessKey`

Since 2.0.0 every entity and DTO carries **two** identifiers, with clearly separated roles:

| | `id` | `businessKey` |
|---|---|---|
| Identifies | **one version** of the entity | **the entity over time** |
| Type | `Long` on SQL (identity column), `String` on Mongo (`_id`) | `String`, on `AbstractEntity`/`AbstractDTO` |
| Generated | per version: by the database on SQL, as a random ULID on Mongo | once, at creation: random ULID, or derived from `@ResourceAPI(businessKeyFields = {...})` |
| Regenerated on a new version | yes — every new version is a new row/document with its own `id` | no — all versions of a historical entity share the same `businessKey` |
| Derived from business fields | never | only when `businessKeyFields` is declared |
| Use it to | address one specific version (`GET {base}/{id}`, `PATCH`) | reference the entity from other entities, and from `GET`/`DELETE {base}/businessKey/{businessKey}` |

The practical rule: **store the `businessKey`, not the `id`, when one entity refers to another.** An `id` becomes stale as soon as the referenced entity is historized, because the new version gets a new one; the `businessKey` keeps pointing at the entity itself, and `findByBusinessKey` always resolves it to the version that is currently open.

The id generation strategies themselves (SQL identity, Mongo ULID, the deterministic `IdUtils.generateId(...)` used for derived business keys) are covered in [Identifiers](Identifiers).

### How historization keeps the business key

When a historical entity is updated (via `PATCH` on a version's `id`, or `PUT`/upsert on its business key), the generated service:

1. closes the current version by setting its `endValidityDate`, and writes that first;
2. clones it into a **new** version, applies the incoming DTO, sets `startValidityDate` to the same instant the previous version was closed (the `[startValidityDate, endValidityDate)` convention) and leaves `endValidityDate` null;
3. inserts the new version.

The clone drops the technical `id` (`cloneToNewInstance` ignores it, and `patchToEntity` never takes it from the DTO), so the new version is a genuinely new row/document — but it deliberately **copies the `businessKey`**, which is what links the versions together. A patch that would change the business key (because it changes a field listed in `businessKeyFields`) is rejected with `409 Conflict`: the business key is immutable after creation.

## Automatic audit fields, id and business key population

You never set `insertionUser`, `lastModifiedUser`, `insertionDate`, `lastModifiedDate`, the `businessKey` (or, for Mongo, the id) yourself in normal use — they're populated by the generated mapper.

Every generated `<Entity>Mapper` extends `AbstractEntityMapper<ENTITY extends AbstractEntity, DTO extends AbstractDTO>` (`io.github.nashcrash.autorest.common.entity.AbstractEntityMapper`). This class defines the MapStruct-mapped methods (`toDto`, `toEntity`, `patchToEntity`, `toDtos`, `toEntities`, `cloneToNewInstance`) and one plain `@AfterMapping` hook that MapStruct invokes after every entity-producing mapping:

```java
@AfterMapping
public  void addExtraEntityData(@MappingTarget ENTITY entity) {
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
    // The business key identifies the entity over time: generate it once, at creation.
    // When @ResourceAPI(businessKeyFields = {...}) is declared, the generated mapper overrides
    // this method and derives the key from those fields instead.
    if (entity.getBusinessKey() == null) {
        entity.setBusinessKey(IdUtils.randomULID());
    }
}
```

Concretely, on every mapping into an entity:

- **`insertionUser`** is set from the `x-custom-username` request header (`ContextHeader.X_USERNAME`, read via the request-scoped `ContextBean`) — but only if it isn't already set, so it's not overwritten on updates. See [Context and Headers](Context-and-Headers) for how `ContextBean` and header propagation work.
- **`lastModifiedUser`** is always overwritten with the current username, on every mapping (create or update).
- **`insertionDate`** is set to `Instant.now()` only if it's currently `null` (so it's stamped once, on creation).
- **`lastModifiedDate`** is always overwritten with `Instant.now()`.
- **`startValidityDate`** — if the entity implements `AbstractEntityHistorical` — is set to `Instant.now()` only if it's currently `null`.
- **The Mongo `id`** — if the entity is an `AbstractEntityMongo` and its id is currently `null` — is assigned a random ULID via `IdUtils.randomULID()`. This is now **always** a random ULID: it is never derived from business fields.
- **`businessKey`** — if it is currently `null` — is assigned a random ULID too, so it is stamped once, at creation, and then kept for the whole life of the entity.

The last point has one important exception: if you declared `@ResourceAPI(businessKeyFields = {...})`, the processor-generated `<Entity>Mapper` subclass **overrides** `addExtraEntityData` and derives the **business key** — not the id — from the named fields:

```java
@Override
@AfterMapping
public void addExtraEntityData(@MappingTarget Entity entity) {
    super.addExtraEntityData(entity);
    // Derive the business key from the declared business key fields
    entity.setBusinessKey(IdUtils.generateId(entity.getEventCode()));
}
```

Two consequences of that override worth knowing:

- it runs **after** `super`, and assigns unconditionally — so a derived business key is recomputed on every mapping into the entity, and a `businessKey` sent by the client is ignored in favour of the derived value;
- because it is recomputed, changing one of the `businessKeyFields` through a `PATCH`/`PUT` is detected by the service and rejected with `409 Conflict` ("Business key cannot be modified, it is derived from the declared business key fields").

> **Changed in 2.0.0.** This override used to set the Mongo **`id`** and the annotation member used to be called `idFields`. It now feeds `businessKey`, and `id` is left to the random-ULID/identity-column path. The deterministic-key mechanism itself (`IdUtils.generateId(...)`, `decodeId(...)`, collision behaviour) is covered in [Identifiers](Identifiers).

### What `patchToEntity` never copies

`patchToEntity` is the method the services use to overlay an incoming DTO onto an existing (or freshly cloned) entity, ignoring null fields. In 2.0.0 it ignores two targets explicitly:

```java
@InheritConfiguration(
        name = "toEntity"
)
@BeanMapping(
        nullValuePropertyMappingStrategy = NullValuePropertyMappingStrategy.IGNORE
)
@Mapping(target = "id", ignore = true)
@Mapping(target = "businessKey", ignore = true)
public abstract void patchToEntity(DTO dto, @MappingTarget ENTITY entity);
```

- **`id` is ignored** because it belongs to the target instance — a brand-new one when historizing. (On Mongo this is also the fix for historization: the new version used to inherit the closed version's `_id` from the DTO and overwrite it instead of being inserted alongside it.)
- **`businessKey` is ignored** because it is immutable after creation; a client cannot repoint an existing entity at another key.

`cloneToNewInstance` is the mirror image: it carries `@Mapping(target = "id", ignore = true)` so the clone starts without a technical id, and copies everything else — including the `businessKey`.

### Constraints on a DTO are validated per verb

Because the same DTO class serves create, upsert and patch, its Bean Validation constraints are evaluated against a different group depending on the endpoint: `PostValidator` on `POST`, `PutValidator` on `PUT`, `PatchValidator` on `PATCH`. The one that matters when writing a DTO is `PatchValidator`, which does **not** extend `Default`: a plain `@NotNull` is enforced on create but skipped on patch, so a partial update is not forced to carry mandatory fields. Declare `groups = {Default.class, PatchValidator.class}` on a constraint that must hold on every write. Full reference in [Validation](Validation).

A related rule on create: a `POST` body that carries an `id` is rejected with `400` (`"Entity id must be null"`), since the technical id is always assigned by the library. A `businessKey` is instead accepted on create when the entity declares no `businessKeyFields` — see [Identifiers](Identifiers).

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
        dto = PriceListEntryDTO.class,
        businessKeyFields = {"sku"}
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

Because `businessKeyFields = {"sku"}` is declared, the generated mapper also sets `businessKey` to `IdUtils.generateId(entity.getSku())` — so every version of the price list entry for `SKU123` shares one business key while each version keeps its own `id`. A couple of rows for the same `sku` would then look like this:

| `id` | `businessKey` | `sku` | `unitPrice` | `startValidityDate` | `endValidityDate` |
|---|---|---|---|---|---|
| 1 | `U0tVMTIz` | `SKU123` | 9.99 | 2026-01-01T00:00:00Z | 2026-06-01T00:00:00Z |
| 2 | `U0tVMTIz` | `SKU123` | 11.49 | 2026-06-01T00:00:00Z | *(null)* |

Row 2 is the current (open) version: `GET /pricelistentries/businessKey/U0tVMTIz` returns it, `GET /pricelistentries/1` still returns the closed row 1, and a `find` filtered on `businessKey` returns the whole history. See [Querying and Filtering](Querying-and-Filtering#current-version-vs-valid-at-a-date) for the query helpers that express those two cases.

## See also

- [Identifiers](Identifiers)
- [`@ResourceAPI` Annotation](ResourceAPI-Annotation)
- [Core Concepts](Core-Concepts)
- [Context and Headers](Context-and-Headers)

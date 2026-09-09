# Aggregate Pipelines

`@Aggregate` exposes custom, read-only "reporting" views over an entity's raw documents, built with the MongoDB aggregation framework. It is declared entirely declaratively on the entity, next to [`@ResourceAPI`](ResourceAPI-Annotation.md), and the processor turns it into three extra REST endpoints (and matching client methods, see [Reactive APIs and REST Clients](Reactive-and-Client.md)) backed by a generated `$group`/`$facet` pipeline — no hand-written repository or query code needed.

This is a **MongoDB-only** feature. The generated SQL service implementations (`AbstractEntityRestSqlService`, `AbstractEntityReactiveSqlService`) implement `aggregate`/`aggregateAndCount` by throwing `NotImplementedException`; only the Mongo services (`AbstractEntityRestMongoService`, `AbstractEntityReactiveMongoService`) actually build and run the pipeline, via `com.mongodb.client.MongoCollection#aggregate`.

## `@Aggregate`

Source: `io.github.nashcrash.autorest.api.Aggregate`.

```java
@Repeatable(Aggregates.class)
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.SOURCE) // Active only during compilation
public @interface Aggregate {
    String name();

    String path();

    /**
     * The Data Transfer Object (DTO) class to be used for input/output mapping.
     */
    Class<?> dto();

    @interface AggregateFieldPair {
        String originalField();
        String targetField();
    }

    @interface AggregateElementField {
        String targetField();
    }

    @interface AggregateUnwindField {
        String originalField();
    }

    @interface AggregateMapEntry {
        AccumulatorType accumulator();
        AggregateFieldPair value();
    }

    AggregateFieldPair[] groupBy() default {};
    AggregateMapEntry[] aggregateBy() default {};
    AggregateElementField elements() default @AggregateElementField(targetField = "");
    AggregateUnwindField unwind() default @AggregateUnwindField(originalField = "");
}
```

It is `@Repeatable(Aggregates.class)`: an entity can carry more than one `@Aggregate`, each producing its own independent set of endpoints and its own result DTO. The implicit container annotation is:

```java
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.SOURCE)
public @interface Aggregates {
    Aggregate[] value();
}
```

Like `@ResourceAPI`, both are `RetentionPolicy.SOURCE` — they only drive code generation and leave nothing in the compiled class.

### Member reference

| Member | Type | Purpose |
|---|---|---|
| `name()` | `String` | Identifier for this aggregate view. Sanitized (non-alphanumeric characters stripped) and used as the prefix of the generated method names, e.g. `name = "byType"` → `byTypeGet`, `byTypePost`, `byTypeAndCountPost`. If blank after sanitizing, the processor falls back to `aggregate`/`aggregateAndCount`. |
| `path()` | `String` | The JAX-RS sub-path for this aggregate's endpoints, added as `@Path` on the generated methods. The class itself is already annotated with the entity's `basePath` (from `@ResourceAPI`), so this path is relative to it — e.g. `basePath = "/movements"` + `path = "/aggregate/by-type"` → `GET/POST /movements/aggregate/by-type`. |
| `dto()` | `Class<?>` | The result DTO for this view — a plain POJO shaped like the projected output (group-by fields + accumulator fields + optional raw-elements list). It does **not** need to extend `AbstractDTO`: aggregate results are read-only projections, not entities with an id/audit-field lifecycle. |
| `groupBy()` | `AggregateFieldPair[]` | The `$group` stage's `_id` fields. Each `@AggregateFieldPair(originalField, targetField)` maps a raw document field to a field name on the result DTO. |
| `aggregateBy()` | `AggregateMapEntry[]` | The `$group` stage's accumulator fields. Each `@AggregateMapEntry(accumulator = AccumulatorType.X, value = @AggregateFieldPair(originalField, targetField))` computes one accumulator (see table below) over `originalField`, exposed as `targetField` on the result DTO. |
| `elements()` | `AggregateElementField` | Optional. When `targetField()` is non-blank, adds a `$push: "$$ROOT"` accumulator to the `$group` stage under that field name, collecting every raw document that fell into each group as a nested list on the result DTO. Left unset (`targetField = ""`) by default, meaning no raw documents are collected. |
| `unwind()` | `AggregateUnwindField` | Optional. When `originalField()` is non-blank, adds a `$unwind` stage on that (array-typed) field **before** grouping — used to aggregate over elements of an embedded array field. Left unset (`originalField = ""`) by default, meaning no unwind stage is added. |

## `AccumulatorType`

Source: `io.github.nashcrash.autorest.common.entity.AccumulatorType`.

```java
public enum AccumulatorType {
    FIRST,
    LAST,
    SUM,
    COUNT,
    AVG,
    MIN,
    MAX,
    PROJECTION
}
```

`PipelineUtils` maps each value to its Mongo Java driver `com.mongodb.client.model.Accumulators` equivalent:

| `AccumulatorType` | Mongo accumulator | Behavior |
|---|---|---|
| `FIRST` | `Accumulators.first(targetField, "$originalField")` | Value of `originalField` from the first document in each group (per the pipeline's sort order). |
| `LAST` | `Accumulators.last(targetField, "$originalField")` | Value of `originalField` from the last document in each group. |
| `SUM` | `Accumulators.sum(targetField, "$originalField")` | Sum of `originalField` across the group. |
| `AVG` | `Accumulators.avg(targetField, "$originalField")` | Average of `originalField` across the group. |
| `MIN` | `Accumulators.min(targetField, "$originalField")` | Minimum value of `originalField` in the group. |
| `MAX` | `Accumulators.max(targetField, "$originalField")` | Maximum value of `originalField` in the group. |
| `COUNT` | `Accumulators.sum(targetField, 1)` | Number of documents in the group (implemented as a sum of the literal `1`, i.e. a document counter). |
| `PROJECTION` | *(not handled)* | Reserved for use without a `$group` stage. `PipelineUtils.generateAccumulator` throws `IllegalArgumentException("Accumulator type PROJECTION is used only without grouping")` if it is ever passed as an accumulator — it must not appear in `aggregateBy()`. |

A `null` accumulator type also throws `IllegalArgumentException("Accumulator type cannot be null")`.

## Generated endpoints

For every `@Aggregate` on an entity, `AutoResourceGenerator` adds three methods to the generated `*Resource` class (and `AutoClientGenerator` mirrors them on the generated `*Client` interface, see [Reactive APIs and REST Clients](Reactive-and-Client.md)):

| Method | Verb | Path | Request | Response (blocking / `@Reactive`) |
|---|---|---|---|---|
| `<name>Get` | `GET` | `{path}` | query params `query`, `orderBy[]`, `orderDirection[]`, `page`, `limit` (same shape as the CRUD `search` endpoint, see [Querying and Filtering](Querying-and-Filtering.md)) | `List<Dto>` / `Uni<List<Dto>>` |
| `<name>Post` | `POST` | `{path}` | JSON body `FindDTO` | `List<Dto>` / `Uni<List<Dto>>` |
| `<name>AndCountPost` | `POST` | `{path}AndCount` | JSON body `FindDTO` | `ResultDTO<Dto>` / `Uni<ResultDTO<Dto>>` |

`<name>` is `checkMethodName(aggregateDTO.getName(), "aggregate")` (and `"...AndCount"` for the third one) — the sanitized `name()` value, or the `aggregate`/`aggregateAndCount` default. All three delegate to the service layer's `aggregate(...)` / `aggregateAndCount(...)`, passing the `groupBy`, `aggregateBy`, `elements`, and `unwind` configuration baked in at compile time, plus the runtime `FindDTO` (built from query params for the `GET` variant, taken directly as the body for the `POST` variants) and the target `Class<Dto>`.

## The generated pipeline (`PipelineUtils.aggregate`)

The actual Mongo pipeline is built by:

```java
public static List<Bson> aggregate(
        List<FieldPair> groupBy,
        List<FieldMap> aggregateBy,
        String elementsKey,
        String unwindFields,
        FindDTO findDTO,
        boolean withCount
)
```

Stage by stage:

1. **Match** — if `findDTO.getQuery()` is non-empty, `Aggregates.match(BsonDocument.parse(findDTO.getQuery()))` filters the raw collection first (same free-form Mongo query filter used by the regular `find`/`search` endpoints — see [Querying and Filtering](Querying-and-Filtering.md)).
2. **Sort (pre-group)** — only added if `elementsKey` (i.e. `elements()`) is set, to give a deterministic order to the documents that will be pushed into the `elements` array.
3. **Unwind** — only added if `unwindFields` (i.e. `unwind()`) is set: `Aggregates.unwind("$" + originalField)` (the `$` prefix is added automatically if missing).
4. **Group** — `Aggregates.group(groupId, accumulators)`, where `groupId` is a `Document` built from every `groupBy` pair (`targetField -> "$originalField"`), and `accumulators` is one `BsonField` per `aggregateBy` entry plus, if `elementsKey` is set, an extra `Accumulators.push(elementsKey, "$$ROOT")`.
5. **AddFields** — flattens each group-id field back out to the top level (`targetField -> "$_id.originalField"`), since after `$group` the group-by values only exist nested under `_id`.
6. **Project** (outer) — `Projections.excludeId()`, dropping the now-redundant `_id`.
7. Branch on `withCount`:
   - **`withCount = false`** (plain `aggregate`/list endpoints): append `Sort` → `Skip` (`page * limit`) → `Limit` directly to the top-level pipeline and return it as-is — pagination is applied once, in place.
   - **`withCount = true`** (`aggregateAndCount` / `*AndCount` endpoints): build a separate `dataPipeline` (`Sort` → `Skip` → `Limit` → `Project` — including group fields, accumulator fields, and the `elements` field if set) and a `metadataPipeline` (`Aggregates.count("totalCount")`), then append a single `Aggregates.facet(new Facet("data", dataPipeline), new Facet("metadata", metadataPipeline))` stage. The service layer reads back `facetResult.data` as the element list and `facetResult.metadata[0].totalCount` as the count, and assembles a `ResultDTO<Dto>`.

```mermaid
flowchart TD
    A["Match (findDTO.getQuery())"] --> B{"elements set?"}
    B -->|yes| C["Sort (pre-group)"]
    B -->|no| D
    C --> D{"unwind set?"}
    D -->|yes| E["Unwind (originalField)"]
    D -->|no| F
    E --> F["Group: _id = groupBy fields,\naccumulators = aggregateBy\n(+ push $$ROOT into elements if set)"]
    F --> G["AddFields: flatten _id.* back to top level"]
    G --> H["Project: excludeId"]
    H --> I{withCount?}
    I -->|false| J["Sort -> Skip -> Limit"]
    J --> K["return List&lt;Dto&gt;"]
    I -->|true| L["Facet"]
    L --> M["data: Sort -> Skip -> Limit -> Project"]
    L --> N["metadata: Count(totalCount)"]
    M --> O["assemble ResultDTO&lt;Dto&gt;"]
    N --> O
```

## Worked example

Grouping "movements" by `transactionType`, summing their `amount`, and also collecting the raw matched documents:

```java
@ResourceAPI(basePath = "/movements", dto = MovementDTO.class)
@Aggregate(
    name = "byType",
    path = "/aggregate/by-type",
    dto = MovementByTypeDTO.class,
    groupBy = {
        @Aggregate.AggregateFieldPair(originalField = "transactionType", targetField = "type")
    },
    aggregateBy = {
        @Aggregate.AggregateMapEntry(
            accumulator = AccumulatorType.SUM,
            value = @Aggregate.AggregateFieldPair(originalField = "amount", targetField = "totalAmount")
        ),
        @Aggregate.AggregateMapEntry(
            accumulator = AccumulatorType.COUNT,
            value = @Aggregate.AggregateFieldPair(originalField = "amount", targetField = "movementCount")
        )
    },
    elements = @Aggregate.AggregateElementField(targetField = "movements")
)
@Entity
public class Movement extends AbstractEntityMongo {
    private String transactionType;
    private BigDecimal amount;
    // ... other fields
}
```

Result DTO sketch — a plain POJO, not tied to `AbstractDTO`:

```java
public class MovementByTypeDTO {
    private String type;              // from groupBy: transactionType -> type
    private BigDecimal totalAmount;    // from aggregateBy: SUM(amount) -> totalAmount
    private long movementCount;        // from aggregateBy: COUNT -> movementCount
    private List<MovementDTO> movements; // from elements: raw $$ROOT documents per group
}
```

This generates, on `MovementResource` (and, with `@ResourceClient`, on `MovementClient`):

- `GET /movements/aggregate/by-type` and `POST /movements/aggregate/by-type` → `List<MovementByTypeDTO>`
- `POST /movements/aggregate/by-typeAndCount` → `ResultDTO<MovementByTypeDTO>`

## See also

- [`@ResourceAPI` Annotation](ResourceAPI-Annotation.md)
- [Querying and Filtering](Querying-and-Filtering.md)
- [Reactive APIs and REST Clients](Reactive-and-Client.md)

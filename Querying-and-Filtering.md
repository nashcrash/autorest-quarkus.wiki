# Querying and Filtering

Every generated search/find endpoint (see [`@ResourceAPI` Annotation](ResourceAPI-Annotation)) accepts a generic `query` parameter for ad-hoc filtering, plus `orderBy`/`orderDirection`/`page`/`limit` for sorting and pagination. This page documents the `query` string format, the `QueryBuilder` helper used to build it, and `FindDTO`, the object that carries all of these together.

## The `query` parameter

`query` is a raw filter string interpreted server-side as a **MongoDB filter document**: it is parsed with `BsonDocument.parse(query)`. Concretely, the string must be the body of a Mongo query document, e.g. `status: "OPEN", amount: {$gte: 100}`.

Because hand-writing this syntax is error-prone, clients are expected to build the `query` string with `QueryBuilder` rather than concatenating Mongo syntax by hand. Note that server-side query interpretation is currently Mongo-only — see the caveat under `getSQLQueryBuilder()` below.

## `QueryBuilder` reference

Source: `io.github.nashcrash.autorest.common.util.QueryBuilder`. All `and*` methods return `this` and can be chained; call `build()` at the end to get the final string.

### Factories

| Method | Signature | Notes |
|---|---|---|
| Mongo builder | `public static QueryBuilder getMongoQueryBuilder()` | The builder to use for anything sent to a generated endpoint's `query` parameter, since server-side parsing is Mongo-only. Produces a `{ ... }` Mongo filter document via `build()`. |
| SQL builder | `public static QueryBuilder getSQLQueryBuilder()` | Builds a SQL `WHERE`-clause fragment instead (e.g. `field = 'value' and other > 1`). It is public API and usable for building your own SQL queries elsewhere in your code, but **do not use it against the generated REST endpoints** — those only parse Mongo-style filter documents. |

### Formatting hooks

| Method | Signature | Purpose |
|---|---|---|
| `withDateFormatter` | `public QueryBuilder withDateFormatter(DateTimeFormatter dateFormatter)` | Overrides the formatter used to render `LocalDate` values (default: `DateTimeFormatter.ISO_DATE`). |
| `withDateTimeFormatter` | `public QueryBuilder withDateTimeFormatter(DateTimeFormatter dateTimeFormatter)` | Overrides the formatter used to render `Instant`/`Date` values (default: `yyyy-MM-dd'T'HH:mm:ss.SSSXXX`). |

### Condition methods

| Method | Signature | Example |
|---|---|---|
| `andEq` | `public <T> QueryBuilder andEq(String field, T value)` | `qb.andEq("status", "OPEN")` → `status: "OPEN"` |
| `andNe` | `public <T> QueryBuilder andNe(String field, T value)` | `qb.andNe("status", "CLOSED")` → `status: {$ne: "CLOSED"}` |
| `andIn` | `public <T> QueryBuilder andIn(String field, List<T> value)` | `qb.andIn("status", List.of("OPEN", "PENDING"))` → `status: {$in: ["OPEN","PENDING"]}` |
| `andNotIn` | `public <T> QueryBuilder andNotIn(String field, List<T> value)` | `qb.andNotIn("status", List.of("CLOSED"))` → `status: {$not: {$in: ["CLOSED"]}}` |
| `andLt` | `public <T> QueryBuilder andLt(String field, T value)` | `qb.andLt("amount", 100)` → `amount: {$lt: 100}` |
| `andGt` | `public <T> QueryBuilder andGt(String field, T value)` | `qb.andGt("amount", 0)` → `amount: {$gt: 0}` |
| `andLte` | `public <T> QueryBuilder andLte(String field, T value)` | `qb.andLte("createdAt", someInstant)` → `createdAt: {$lte: ISODate("...")}` |
| `andGte` | `public <T> QueryBuilder andGte(String field, T value)` | `qb.andGte("createdAt", someInstant)` → `createdAt: {$gte: ISODate("...")}` |
| `andMatch` | `public <T> QueryBuilder andMatch(String field, String value)` / `andMatch(String field, String value, boolean caseInsensitive)` | `qb.andMatch("name", "acme", true)` → `name: {$regex: "acme", $options: "i"}`. The `caseInsensitive` overload maps to a SQL `ILIKE` (vs. `LIKE`) when using the SQL builder, or adds Mongo's `$options: "i"` when using the Mongo builder. |
| `andNotMatch` | `public <T> QueryBuilder andNotMatch(String field, String value)` / `andNotMatch(String field, String value, boolean caseInsensitive)` | `qb.andNotMatch("name", "test")` → `name: {$not: {$regex: "test"}}` |
| `andIsNull` | `public <T> QueryBuilder andIsNull(String field)` | `qb.andIsNull("endDate")` → `endDate: null` |
| `andIsNotNull` | `public <T> QueryBuilder andIsNotNull(String field)` | `qb.andIsNotNull("endDate")` → `endDate: {$ne: null}` |
| `andBetween` | `public <T> QueryBuilder andBetween(String field, T valueFrom, T valueTo)` | `qb.andBetween("amount", 10, 20)` → `amount: {$gte: 10, $lte: 20}` |
| `andNotBetween` | `public <T> QueryBuilder andNotBetween(String field, T valueFrom, T valueTo)` | `qb.andNotBetween("amount", 10, 20)` → `amount: {$not: {$gte: 10, $lte: 20}}` |
| `andAutoBetween` | `public <T> QueryBuilder andAutoBetween(String field, T valueFrom, T valueTo)` | Same as `andBetween` when both bounds are non-null. If only `valueFrom` is given, it degrades to `andGte` (`{$gte: valueFrom}`); if only `valueTo` is given, it degrades to `andLte` (`{$lte: valueTo}`). Convenient for optional "from/to" filter pairs coming from a search form where either bound may be absent. |
| `andHistoricalReference` | `public <T> QueryBuilder andHistoricalReference(String startField, String endField, T referenceValue)` | Convenience for temporal-validity queries on [historical entities](Entities-and-DTOs): builds `startField <= referenceValue AND (endField > referenceValue OR endField IS NULL)` — i.e. "the version that was valid at this reference instant/date", on the `[startValidityDate, endValidityDate)` convention used when historizing. Internally: `return this.andLte(startField, referenceValue).or(subBuilder().andGt(endField, referenceValue), subBuilder().andIsNull(endField));` |
| `andCurrentVersion` | `public QueryBuilder andCurrentVersion(String endField)` | New in 2.0.0. Selects the **open** version of a historical entity — `endField IS NULL` and nothing else. It is a one-line alias for `andIsNull(endField)`, named for intent: `qb.andCurrentVersion("endValidityDate")` → `endValidityDate: null`. See [Current version vs valid at a date](#current-version-vs-valid-at-a-date). |
| `or` | `public QueryBuilder or(QueryBuilder... queryBuilders)` | Combines the given sub-builders with a logical `OR`, wrapped as an `$or` array in Mongo or a parenthesized `( ... )` group in SQL. |
| `addSegment` | `public QueryBuilder addSegment(String segment)` | Raw escape hatch: appends a literal string segment verbatim into the built query, for anything not covered by the other methods. |
| `build` | `public String build()` | Renders all accumulated conditions. Mongo builder wraps the result in `{ ... }`; SQL builder returns the bare `WHERE`-clause fragment. |
| `cleanMatchString` | `public static String cleanMatchString(String value)` | Escapes characters that are special to a `LIKE` pattern or a regular expression (`\\*+[](){}|.^$?%_`) so the given string matches literally instead of being interpreted as a pattern. Use it to sanitize user input before passing it to `andMatch`/`andNotMatch` when you want an exact substring match. |

### Current version vs valid at a date

These two helpers answer two different questions, and mixing them up is the usual source of surprises on historical entities. Historization uses a half-open interval: a version is valid from its `startValidityDate` **inclusive** to its `endValidityDate` **exclusive** (`[start, end)`), and the open — current — version is the one whose `endValidityDate` is `null`.

**"The current version"** — `andCurrentVersion(endField)`:

```java
String query = QueryBuilder.getMongoQueryBuilder()
        .andEq("businessKey", "U0tVMTIz")
        .andCurrentVersion("endValidityDate")
        .build();
// {businessKey: "U0tVMTIz",endValidityDate: null}
```

**"The version valid at a given instant"** — `andHistoricalReference(startField, endField, reference)`:

```java
String query = QueryBuilder.getMongoQueryBuilder()
        .andEq("businessKey", "U0tVMTIz")
        .andHistoricalReference("startValidityDate", "endValidityDate", reference)
        .build();
// {businessKey: "U0tVMTIz",startValidityDate: {$lte: ISODate("2026-06-01T12:00:00.000+02:00")},"$or": [ {endValidityDate: {$gt: ISODate("2026-06-01T12:00:00.000+02:00")}},{endValidityDate: null} ]}
```

(the rendered offset comes from the configured date-time formatter applied in the JVM's default zone — see [Automatic value escaping](#automatic-value-escaping) below.)

**`andHistoricalReference(..., Instant.now())` is not the same as "the current version".** The temporal predicate also matches a version that has already been **closed with a future `endValidityDate`** — perfectly legitimate data, since `patch`/`upsert` accept an explicit `endValidityDate` — and it matches nothing at all for a version whose `startValidityDate` is in the future. If what you want is "the row the service's `findByBusinessKey` would return", use `andCurrentVersion`; if you want "what did this entity look like at time T", use `andHistoricalReference`.

> **Fixed in 2.0.0.** `andHistoricalReference` now builds its two nested sub-builders through a private `subBuilder()` helper that carries over the configured `withDateFormatter`/`withDateTimeFormatter`. Previously the nested builders were created with plain defaults, so after a `withDateTimeFormatter(...)` call the `startField <= reference` half and the `endField > reference` half of the very same predicate could render the same instant in two different formats. The behaviour of the predicate is otherwise unchanged.

### `businessKey` is a normal queryable field

`businessKey` (see [Entities and DTOs](Entities-and-DTOs#the-two-identifiers-id-and-businesskey)) lives on the entity like any other field, so it is filterable, sortable and usable in aggregation `$match` stages with no special support:

- `qb.andEq("businessKey", key)` on a **historical** entity returns the **full history** of that entity — every version, oldest to newest if you add `orderBy=startValidityDate`. This is the `find`-based counterpart of the single-row `GET {base}/businessKey/{businessKey}` endpoint, which returns only the open version.
- `qb.andIn("businessKey", keys)` is the natural way to resolve a batch of references in one call, since references between entities are expected to carry business keys rather than technical ids.
- combined with `andCurrentVersion`/`andHistoricalReference` it gives you "these entities as they are now" or "as they were at time T" in a single query.

### Automatic value escaping

Values passed to condition methods are escaped automatically based on their runtime type: `String` is quoted, `Number` and `Boolean` are rendered as-is, `ObjectId` becomes `ObjectId("...")` (Mongo) or a quoted hex string (SQL), `LocalDate`/`Instant`/`Date` are formatted with the configured date/date-time formatter and wrapped as `ISODate("...")` (Mongo) or a quoted literal (SQL), and a `Collection` is escaped element-by-element and comma-joined (used internally by `andIn`/`andNotIn`).

### Combined example

```java
String query = QueryBuilder.getMongoQueryBuilder()
        .andEq("status", "OPEN")
        .andGte("createdAt", startDate)
        .andLte("createdAt", endDate)
        .andMatch("customerName", QueryBuilder.cleanMatchString("acme"), true)
        .build();
// {status: "OPEN",createdAt: {$gte: ISODate("...")},createdAt: {$lte: ISODate("...")},customerName: {$regex: "acme", $options: "i"}}
```

Pass this string as the `query` parameter of a search/find endpoint, or as the `query` field of a `FindDTO`.

## `FindDTO` reference

Source: `io.github.nashcrash.autorest.common.entity.FindDTO`. It is the object form of a search request — used both as the set of query parameters on the `GET` search endpoint and as the JSON body on the `POST /find` / `POST /findAndCount` endpoints (see [`@ResourceAPI` Annotation](ResourceAPI-Annotation)).

```java
public class FindDTO {
    public static final String ORDER_DESC = "DESC";
    public static final String ORDER_ASC = "ASC";
    public static final String EM_MISSING_ORDER_DIRECTION = "Missing orderDirection";
    public static final String EM_INSUFFICIENT_ORDER_DIRECTION = "Insufficient orderDirection";
    public static final Integer DEFAULT_LIMIT = 100;
    private String query;
    private String[] orderBy;
    private String[] orderDirection;
    private Integer page;
    private Integer limit;

    public Integer getPage() { ... }
    public Integer getLimit() { ... }
}
```

| Field | Type | Meaning |
|---|---|---|
| `query` | `String` | The `QueryBuilder`-produced filter string described above. |
| `orderBy` | `String[]` | Field names to sort by, in order of precedence. |
| `orderDirection` | `String[]` | Direction for each entry in `orderBy`, either `"ASC"` (`ORDER_ASC`) or `"DESC"` (`ORDER_DESC`). Must be the same length as `orderBy`: an empty/missing `orderDirection` while `orderBy` is present raises the error `"Missing orderDirection"` (`EM_MISSING_ORDER_DIRECTION`); a shorter (but non-empty) `orderDirection` array raises `"Insufficient orderDirection"` (`EM_INSUFFICIENT_ORDER_DIRECTION`) — both surfaced to the caller as a validation/bad-request error. |
| `page` | `Integer` | Zero-based page index. Accessed through the normalizing getter `getPage()`, which returns `0` when `page` is `null` or negative — never a raw negative value. |
| `limit` | `Integer` | Page size. Accessed through the normalizing getter `getLimit()`, which returns `DEFAULT_LIMIT` (`100`) when `limit` is `null` or `<= 0`. |

### Validation of a `FindDTO` body

On `POST /find` and `POST /findAndCount` the body is declared as `@Valid @ConvertGroup(from = Default.class, to = FindValidator.class) FindDTO dto`, so it is validated against the `FindValidator` group (`io.github.nashcrash.autorest.common.validator.groups.FindValidator`). Since `FindValidator extends Default`, that group also carries every constraint declared **without** an explicit `groups` attribute: if you subclass `FindDTO` to add your own search fields, a plain `@NotNull`/`@Size`/`@Positive` on them behaves exactly as it would under the `Default` group, and you can additionally target these endpoints specifically with `groups = FindValidator.class`.

```java
public class ProductFindDTO extends FindDTO {
    @NotBlank                                   // Default -> also checked under FindValidator
    private String category;

    @Positive(groups = FindValidator.class)     // checked only when the DTO is a find body
    private Integer minStock;
}
```

Note that the `GET` search endpoint builds its `FindDTO` internally from the query parameters and is **not** annotated with `@Valid`, so these constraints only apply to the `POST` variants. The `orderBy`/`orderDirection` consistency errors are not Bean Validation at all: they are raised by `SortUtils.getSort(...)` as a `400` `CustomException`. See [Validation](Validation) for the per-verb group mechanism.

### Using `FindDTO`

- On the `GET` search endpoint, the fields are supplied as query parameters (`?query=...&orderBy=field1&orderBy=field2&orderDirection=ASC&orderDirection=DESC&page=0&limit=20`) and the resource method builds a `FindDTO` internally from them.
- On the `POST /find` and `POST /findAndCount` endpoints, the same fields are supplied as a single JSON request body, which is more convenient for long `query` strings or programmatic clients.
- Sorting is resolved by `SortUtils.getSort(findDTO)` (`io.github.nashcrash.autorest.common.util.SortUtils`), which turns `orderBy`/`orderDirection` into a Panache `Sort` and raises the `400`s described above. Aggregation pipelines use `PipelineUtils.getBsonSort(findDTO)` instead — see [Aggregate Pipelines](Aggregate-Pipelines).
- `FindDTO` is also the input to aggregation endpoints — see [Aggregate Pipelines](Aggregate-Pipelines), which reuses the same `query`/`orderBy`/`orderDirection`/`page`/`limit` semantics for `$match`/`$sort`/`$skip`/`$limit` stages.

### `FindDTO` and `ResultDTO` in the generated OpenAPI document

The `Product`/`ProductDTO` example from [Getting Started](Getting-Started) (full document: [`products.swagger.yaml`](products.swagger.yaml)) shows exactly what a client sees for these two objects and the endpoints that use them:

```yaml
components:
  schemas:
    FindDTO:
      type: object
      properties:
        query:
          type: string
        orderBy:
          type: array
          items:
            type: string
        orderDirection:
          type: array
          items:
            type: string
        page:
          type: integer
          format: int32
        limit:
          type: integer
          format: int32
    ResultDTOProductDTO:
      type: object
      properties:
        elements:
          type: array
          items:
            $ref: "#/components/schemas/ProductDTO"
        totalCount:
          type: integer
          format: int64
        page:
          type: integer
          format: int32
        limit:
          type: integer
          format: int32
paths:
  /products/find:
    post:
      requestBody:
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/FindDTO"
        required: true
      responses:
        "200":
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: "#/components/schemas/ProductDTO"
      summary: Search resources with filtering and pagination
  /products/findAndCount:
    post:
      requestBody:
        content:
          application/json:
            schema:
              $ref: "#/components/schemas/FindDTO"
        required: true
      responses:
        "200":
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/ResultDTOProductDTO"
      summary: Search resources with filtering and pagination with totalCount
```

Note how `ResultDTO<DTO>` is rendered by MicroProfile OpenAPI as `ResultDTO<Entity's DTO name>` (here `ResultDTOProductDTO`) — the generic type parameter gets appended to the schema name, one concrete schema per DTO type used with `ResultDTO` in your project.

## See also

- [`@ResourceAPI` Annotation](ResourceAPI-Annotation)
- [Aggregate Pipelines](Aggregate-Pipelines)
- [Entities and DTOs](Entities-and-DTOs)

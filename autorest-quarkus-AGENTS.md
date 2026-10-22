# Autorest Quarkus — AI Agent Instructions

> **How to use this file.** Copy it into the root of your Quarkus project and rename it to whatever your AI coding assistant reads as project instructions — `CLAUDE.md` (Claude Code), `AGENTS.md`, `.github/copilot-instructions.md`, `.cursor/rules/autorest.md`, etc. Everything below is written as direct instructions to the agent.
>
> Full library reference: [Autorest Quarkus wiki](https://github.com/nashcrash/autorest-quarkus/wiki).

---

You are building a Quarkus REST service on top of the **Autorest Quarkus** library (`io.github.nashcrash.autorest`). This library generates the entire CRUD stack — Repository, Mapper, Service, JAX-RS Resource and optional REST Client — from an annotated entity/DTO pair. Your job is to write **only** what the library cannot generate: domain modelling, specific business logic, and specific endpoints.

## 1. Before writing any code — ask the user

Never guess these. Ask, wait for answers, then start:

| Question | Options | Drives |
|---|---|---|
| Which database? | MongoDB / SQL | `AbstractEntityMongo` vs `AbstractEntitySQL`, test resources, availability of `@Aggregate` |
| Historical (time-validity) entities? | yes / no (can differ per entity) | `AbstractEntityHistorical*` base classes + `AbstractHistoricalDTO` |
| Reactive endpoints? | yes / no | `@Reactive` on entities; all signatures become `Uni<T>` |
| Is this service called by other services? | yes / no | `@ResourceClient(configKey)` to generate a typed REST client |
| Messaging (Kafka / reactive messaging)? | yes / no | reactive messaging / Kafka extensions (the test-scope `smallrye-reactive-messaging-in-memory` is needed by the test engine anyway, see §7) |
| Entities to expose, their fields, and base paths | — | the `@ResourceAPI(basePath, dto)` declarations |
| Business key per entity — which fields identify it in the domain? | field names, or none | `@ResourceAPI(businessKeyFields = {...})`, the stable identity other entities reference (see §5.7) |

Also ask, when it is not obvious, which **specific endpoints** (beyond CRUD) the user needs — those are the only ones you will hand-write, and the only ones you will test.

## 2. The golden rule

**Never hand-write CRUD.** If an operation is a plain create/read/update/delete/search over a single entity, the library already exposes it. Writing it yourself is a defect, not extra value.

| What you need | Who writes it | Class produced |
|---|---|---|
| CRUD persistence | **Library** | `<Entity>Repository` |
| Entity ↔ DTO mapping for CRUD | **Library** | `<Entity>Mapper` (abstract MapStruct) |
| CRUD service logic | **Library** | `<Entity>Service` |
| CRUD REST endpoints + OpenAPI | **Library** | `<Entity>Resource` |
| Typed client for other services | **Library** (with `@ResourceClient`) | `<Entity>Client` |
| MongoDB aggregation endpoints | **Library** (with `@Aggregate`) | extra methods on `<Entity>Resource` |
| Specific business logic | **You** | `<Name>BusinessService` |
| Specific endpoints | **You** | `<Name>Controller` |
| Mapping for specific DTOs/projections | **You** | `<Name>CustomMapper` |
| Queries the generated search cannot express | **You** | `<Name>CustomRepository` |

## 3. Naming conventions — critical

The annotation processor **skips generating a class if a class with that exact name already exists** in the same package. This is the override mechanism, and it is also a trap: if you name your hand-written class `ProductService`, the CRUD service will silently **not** be generated and the build will break.

| Reserved — never use for your own classes | Use this instead for hand-written code |
|---|---|
| `<Entity>Repository` | `<Entity>CustomRepository` |
| `<Entity>Mapper` | `<Entity>CustomMapper` |
| `<Entity>Service` | `<Entity>BusinessService` |
| `<Entity>Resource` | `<Entity>Controller` |
| `<Entity>Client` | — (never hand-write; use `@ResourceClient`) |

**`Resource` = generated. `Controller` = hand-written.** Keep this distinction absolute, it is how a reader tells the two apart at a glance.

If the user genuinely wants a layer never to be generated, do not rely on the name clash — declare it explicitly:

```java
@ResourceAPI(
        basePath = "/products",
        dto = ProductDTO.class,
        generate = @ResourceAPI.ClassesToGenerate(resource = false)
)
```

`ClassesToGenerate` has exactly four flags: `resource()`, `service()`, `mapper()`, `repository()`, all `true` by default. The REST client is **not** among them — it is generated if and only if the entity also carries `@ResourceClient(configKey = "...")`, which is the only switch for it.

## 4. Standard workflow

1. Ask the questions in §1.
2. Set up `pom.xml` (see §8) — dependency + annotation processor paths in the right order. For MongoDB, also apply the runtime setup in §8 (replica set, `quarkus.mongodb.enabled=true`).
3. For each entity: write the **Model** (entity) and the **DTO**, annotate the entity with `@ResourceAPI` (+ `@Reactive` / `@ResourceClient` / `@Aggregate` as decided).
4. Compile (`mvn -q compile`) and verify the generated classes exist under `target/generated-sources/annotations`. Do not proceed until generation is clean.
5. Only now, add specific business logic (`*BusinessService`) and specific endpoints (`*Controller`).
6. Write YAML test cases for the **specific** endpoints only (§7).
7. Run the checklist in §9.

## 5. Layer-by-layer rules

Always respect the MVC layering, including in hand-written code: **Controller → Service → Repository**. A controller never touches the database or a repository directly; a repository never contains business rules. Model (entity) and DTO are always separate classes, and conversion between them always goes through MapStruct — never write manual `new ProductDTO(entity.getX(), ...)` mapping code.

### 5.1 Model (entity)

Extend the right base class, annotate with `@ResourceAPI`, use `@SuperBuilder` (**not** `@Builder` — the build fails otherwise, because MapStruct needs builders across the inheritance chain).

```java
@ResourceAPI(basePath = "/products", dto = ProductDTO.class, businessKeyFields = {"sku"})
@MongoEntity(collection = "product")
@Data
@EqualsAndHashCode(callSuper = true)
@NoArgsConstructor
@AllArgsConstructor
@FieldNameConstants
@SuperBuilder(toBuilder = true)
public class Product extends AbstractEntityMongo {
    private String sku;
    private String name;
    private Double price;
}
```

Base class selection:

| Database | Plain | Historical (start/end validity) |
|---|---|---|
| MongoDB | `AbstractEntityMongo` | `AbstractEntityHistoricalMongo` |
| SQL | `AbstractEntitySQL` | `AbstractEntityHistoricalSQL` |

**MongoDB must run as a replica set** (a single node is fine) in every environment — dev, test and production. The generated Mongo services write inside transactions (blocking: `@Transactional` on every write since 1.5.14; reactive: `Panache.withTransaction` around `create`, `upsert`, `patch` and `deleteByBusinessKey`), which a standalone `mongod` rejects; the driver then reports a misleading "does not support retryable writes" error (or, for `PATCH`, `Transaction numbers are only allowed on a replica set member or mongos`). Setup in §8.

Fields managed by the library — **never set any of these by hand**:

| Field | Comes from | Managed by |
|---|---|---|
| `insertionUser`, `lastModifiedUser`, `insertionDate`, `lastModifiedDate` | `AbstractEntity` | populated from the request context on every write |
| `businessKey` | `AbstractEntity` | assigned once at creation (see §5.7); immutable afterwards |
| `id` | `AbstractEntityMongo` / `AbstractEntitySQL` | random ULID on Mongo, identity column on SQL; identifies **one version** |
| `startValidityDate`, `endValidityDate` | `AbstractEntityHistorical` | the library opens and closes versions; writing them yourself corrupts the history |

### 5.2 DTO

Extends `AbstractDTO` (or `AbstractHistoricalDTO` for historical entities), same Lombok annotations, plus `@RegisterForReflection` when native builds are in scope. Put Bean Validation constraints here, not on the entity.

```java
@Data
@EqualsAndHashCode(callSuper = true)
@NoArgsConstructor
@AllArgsConstructor
@FieldNameConstants
@SuperBuilder(toBuilder = true)
@RegisterForReflection
public class ProductDTO extends AbstractDTO {
    @NotBlank
    private String sku;
    private String name;
    @Positive
    private Double price;
}
```

`AbstractDTO` already carries `id`, `businessKey` and the four audit fields — never redeclare them, and never put a `@NotNull` on `id` or `businessKey`: callers do not supply them on `POST`. Clients send `businessKey` on `PUT` (it is how `upsert` resolves the target) and `id` on `PATCH`. Any `businessKey` sent on a later write is ignored, so do not build logic on it being writable.

**Never send an `id` on `POST`.** Since 2.0.0 every generated `create` starts with `if (dto.getId() != null) throw new CustomException(BAD_REQUEST, EM_ENTITY_ID_MUST_BE_NULL)` — a body carrying an `id` is a `400` with `"Entity id must be null"`. The technical id is always assigned by the library (ULID on Mongo, identity column on SQL). This does **not** apply to `businessKey`: when the entity declares no `businessKeyFields`, a client-supplied `businessKey` on create is still accepted and kept. So in your own code, in tests and in any client you generate: build the create payload without `id`, and never copy a DTO you just read and re-`POST` it (use `PUT`/`PATCH` for that).

#### Validation groups per HTTP verb

Each generated endpoint validates its body against **one** group, via `@Valid @ConvertGroup(from = Default.class, to = <Group>.class)`. The markers live in `io.github.nashcrash.autorest.common.validator.groups`:

| Endpoint | Group | Extends `Default`? | Which constraints run |
|---|---|---|---|
| `POST {base}` (create) | `PostValidator` | yes | constraints with no `groups` (the `Default` group) **+** those listing `PostValidator` |
| `PUT {base}` (upsert) | `PutValidator` | yes | constraints with no `groups` **+** those listing `PutValidator` |
| `POST {base}/find`, `POST {base}/findAndCount` | `FindValidator` | yes | constraints with no `groups` **+** those listing `FindValidator` (applies to the `FindDTO` body) |
| `PATCH {base}` | `PatchValidator` | **no** | **only** constraints that explicitly list `PatchValidator` |
| `GET` / `DELETE` endpoints | — | — | no body, nothing is validated |

The rule to remember: **a constraint with no `groups` applies to `POST`, `PUT` and `find`, but NOT to `PATCH`.** This is deliberate — a `PATCH` body carries only the fields being changed, so mandatory-field constraints must not fire on the fields that were omitted. To enforce something on `PATCH`, declare `groups = PatchValidator.class` explicitly (add `Default.class` to the list if you also want it on `POST`/`PUT`).

The same `ProductDTO`, made group-aware (Lombok annotations unchanged, omitted here):

```java
import io.github.nashcrash.autorest.common.validator.groups.PatchValidator;
import io.github.nashcrash.autorest.common.validator.groups.PostValidator;
import jakarta.validation.groups.Default;

public class ProductDTO extends AbstractDTO {

    @NotBlank                                                        // POST/PUT/find; a PATCH may omit it
    private String sku;

    @NotBlank                                                        // idem
    @Size(min = 3, max = 80, groups = {Default.class, PatchValidator.class})  // length checked on POST, PUT and PATCH
    private String name;

    @NotNull(groups = PostValidator.class)                           // required on create only, not on upsert
    @Positive(groups = {Default.class, PatchValidator.class})        // sign checked on every write, patch included
    private Double price;
}
```

Reading that example:

- `@NotBlank` with no `groups` is a create/upsert/find rule; it never blocks a `PATCH`.
- Adding `PatchValidator.class` to a constraint's `groups` is what makes it run on a partial update — and keeping `Default.class` in the list is what keeps it running on `POST`/`PUT` as well. Listing only `PatchValidator.class` makes the rule **patch-only**; listing only `PostValidator.class` makes it **create-only** (a `PUT` validates `PutValidator`, which does not include it).
- A constraint always passes on a `null` value unless it is `@NotNull`/`@NotBlank`/`@NotEmpty`, so group-tagging a format, size or range rule is safe on `PATCH`: it checks the fields actually present in the body. Conversely, do **not** put `PatchValidator.class` on a `@NotNull`/`@NotBlank` unless you really mean "this field must be sent in every patch body" — an omitted JSON field arrives as `null` and would be rejected.

Full reference, including the library's own constraint annotations: [Validation](https://github.com/nashcrash/autorest-quarkus/wiki/Validation).

### 5.3 Repository

Do not write one unless the generated Panache repository genuinely cannot express a query. If you must, name it `<Entity>CustomRepository`, make it `@ApplicationScoped`, and inject the generated `<Entity>Repository` (it is a Panache repository) rather than reimplementing persistence from scratch.

### 5.4 Business service

One per functional area. `@ApplicationScoped`, injects the **generated** service(s) and reuses their CRUD operations. This is where business rules, orchestration across entities, and validation beyond Bean Validation live.

Generated blocking service API (`AbstractEntityRestService<ENTITY, DTO>`):

```java
DTO findById(String id);                    // one version, by technical id
DTO findByBusinessKey(String businessKey);  // the open version, by stable key
List<DTO> search(FindDTO findDTO);
Long count(FindDTO findDTO);
DTO create(DTO dto);
DTO upsert(DTO dto);
DTO patch(DTO dto);
void deleteById(String id);                 // physical delete of one version — NOT exposed by the generated REST API
void deleteByBusinessKey(String businessKey);
<T> List<T> aggregate(List<FieldPair> groupBy, List<FieldMap> aggregateBy, String elementField, String unwindFields, FindDTO findDTO, Class<T> clazz);
<T> ResultDTO<T> aggregateAndCount(List<FieldPair> groupBy, List<FieldMap> aggregateBy, String elementField, String unwindFields, FindDTO findDTO, Class<T> clazz);
```

Reactive variant (`AbstractEntityReactiveService<ENTITY, DTO>`) has the same methods with every return type wrapped in `Uni<...>` (`Uni<DTO> findById(...)`, `Uni<Void> deleteById(...)`, …).

```java
@ApplicationScoped
public class ProductBusinessService {

    @Inject
    ProductService productService;          // generated

    @Inject
    ContextBean contextBean;

    public ProductDTO applyDiscount(String id, double percentage) {
        if (percentage <= 0 || percentage >= 100) {
            throw new CustomException(Response.Status.BAD_REQUEST, "Discount must be between 0 and 100");
        }
        ProductDTO product = productService.findById(id);   // reuse generated CRUD
        product.setPrice(product.getPrice() * (1 - percentage / 100));
        return productService.upsert(product);
    }
}
```

### 5.5 Controller

Only for endpoints the library does not already expose. Name it `<Name>Controller`, keep it thin: parameter binding, delegation, response shaping. No business logic, no repository access.

```java
@Path("/products")
@Produces(MediaType.APPLICATION_JSON)
@Consumes(MediaType.APPLICATION_JSON)
@ApplicationScoped
public class ProductController {

    @Inject
    ProductBusinessService productBusinessService;

    @POST
    @Path("/{id}/discount")
    @Operation(summary = "Apply a percentage discount to a product")
    public ProductDTO applyDiscount(@PathParam("id") String id,
                                    @QueryParam("percentage") double percentage) {
        return productBusinessService.applyDiscount(id, percentage);
    }
}
```

A controller may share the same `@Path` root as the generated resource, as long as the sub-paths do not collide with the generated ones (`/{id}`, `/businessKey/{businessKey}`, `/find`, `/findAndCount`, and the bare base path for `GET`/`POST`/`PUT`/`PATCH`) — see the endpoint table in §5.7.

If no specific business logic exists yet, the controller may inject the generated `<Entity>Service` directly — but the moment a rule appears, move it into a `*BusinessService`.

### 5.6 Mapper

Use MapStruct for every model↔DTO conversion. The CRUD mapper is generated; write your own only for extra DTOs (projections, aggregation results, composite responses), never named `<Entity>Mapper`:

```java
@Mapper(componentModel = "jakarta")
public interface ProductCustomMapper {
    ProductSummaryDTO toSummary(Product product);
    List<ProductSummaryDTO> toSummaries(List<Product> products);
}
```

### 5.7 Business keys, historization and the generated endpoints

Every entity has **two** identifiers, and confusing them is the most expensive mistake you can make in a domain model:

| | `id` | `businessKey` |
|---|---|---|
| Identifies | **one version** of the entity | **the entity over time** |
| Generated as | random ULID (Mongo) / identity column (SQL) | hash of `businessKeyFields`, or a random ULID when none are declared |
| Stable? | no — a new version of a historical entity gets a new `id` | yes — never regenerated, immutable after creation |
| Use it to | address a specific version (`GET {base}/{id}`, `PATCH`) | reference the entity from other entities, and from clients |

**Always store the `businessKey` when one entity points at another.** Never store an `id` as a foreign key: on a historical entity it points at a version that the next update turns into history.

Declare the key when the domain has one:

```java
@ResourceAPI(basePath = "/products", dto = ProductDTO.class, businessKeyFields = {"sku"})
```

- **Declared**: the generated mapper derives the key from those fields with `IdUtils.generateId(getSku(), ...)`, so the same business values always yield the same key.
- **Not declared**: a random ULID is assigned once, at creation. A value supplied by the client on `POST` is accepted and kept.

Rules the library enforces for you — **do not reimplement them**:

| Rule | Behaviour |
|---|---|
| `id` is never client-supplied | `create` rejects a body whose `id` is non-null with `400` (`EM_ENTITY_ID_MUST_BE_NULL`, `"Entity id must be null"`). Build `POST` payloads without an `id`; the library assigns it. A `businessKey` in the same payload is still accepted when no `businessKeyFields` are declared |
| Immutability | `patchToEntity` ignores `id` and `businessKey`, so a client cannot overwrite the key directly. On a **historical** entity, changing a declared key field is rejected with `409` (`EM_BUSINESS_KEY_IMMUTABLE`) when the new version is written |
| Uniqueness | checked by the service inside the write transaction (`create` / `upsert`) → `409` (`EM_BUSINESS_KEY_DUPLICATED`). One open version per key for historical entities, absolute otherwise |
| Required | a blank business key on `PUT` / by-key lookups returns `400` (`EM_BUSINESS_KEY_REQUIRED`) |

Treat a declared business key field as **write-once**: a `PATCH`/`PUT` that changes one is rejected with `409` (`EM_BUSINESS_KEY_IMMUTABLE`), on historical and non-historical entities alike. If a business key field can legitimately change, do not declare it in `businessKeyFields`. Note the one case the check cannot catch: a `PUT` whose body changes a declared key field resolves the lookup with the *recomputed* key, so it finds nothing and creates a second entity instead — by definition, a different business key is a different entity.

Honest caveat on uniqueness: the `409` comes from `create`; `upsert` cannot raise it, because an unknown key is a create by definition. And the transaction gives **atomicity, not uniqueness** — under true concurrency two callers can both pass the check and both insert. If duplicates are unacceptable, add a unique index — the only hard guarantee. On MongoDB call `ensureBusinessKeyUniqueIndex()` on the generated repository from a `StartupEvent` observer (it is partial on the open versions for a historical entity); on SQL create a partial unique index in your migration. The library never creates it for you.

`PUT` (`upsert`) resolves the open version by `businessKey`:

| Situation | Result |
|---|---|
| key unknown | create |
| historical entity | the open version is closed (`endValidityDate`) and a **new version** is inserted with the same `businessKey` |
| non-historical entity | updated in place |

Generated endpoints (`{base}` = your `basePath`):

| Verb | Path | Does | Validates body against |
|---|---|---|---|
| `GET` | `{base}/{id}` | one version, by technical id | — (no body) |
| `GET` | `{base}/businessKey/{businessKey}` | the open version, by stable key | — (no body) |
| `GET` | `{base}` | search (query params: `query`, `orderBy`, `orderDirection`, `page`, `limit`) | — (no body) |
| `POST` | `{base}/find` | search with a `FindDTO` body | `FindValidator` |
| `POST` | `{base}/findAndCount` | search + `totalCount` (`ResultDTO`) | `FindValidator` |
| `POST` | `{base}` | create → `201`; a body carrying an `id` is `400` (`EM_ENTITY_ID_MUST_BE_NULL`) | `PostValidator` |
| `PUT` | `{base}` | upsert by business key | `PutValidator` |
| `PATCH` | `{base}` | partial update of the version identified by `id` in the body, ignoring null fields | `PatchValidator` |
| `PATCH` | `{base}/businessKey/{businessKey}` | partial update of the version that is current now, resolved by business key (the path overwrites the body's `businessKey`) | `PatchValidator` |
| `DELETE` | `{base}/{id}` | **physically removes that one version**, historical entities included | — (no body) |
| `DELETE` | `{base}/businessKey/{businessKey}` | historical → logical close (`endValidityDate = now`), history kept; non-historical → physical delete | — (no body) |

Validation groups: see §5.2 — `PostValidator`/`PutValidator`/`FindValidator` extend `Default`, `PatchValidator` does not.

Two operations exist in both an id-based and a business-key-based form — pick deliberately:

- **`PATCH {base}` vs `PATCH {base}/businessKey/{businessKey}`.** The id form edits the exact version named in the body and fails with `409`/`EM_ENTITY_ALREADY_HISTORIZED_WITH_ID` if that version was closed meanwhile — use it after a read-then-write, when a lost update must be detected. The business-key form edits whatever version is current (the path overwrites the body's `businessKey`) and has no such check — use it for a straightforward "apply this change to the entity".
- **`DELETE {base}/{id}` vs `DELETE {base}/businessKey/{businessKey}`.** The id form **physically removes one version**, history included; the business-key form closes a historical entity (`endValidityDate = now`, chain preserved) and physically removes a non-historical one. Default to the business-key form, and if the user asks for the id form on a historical entity, say out loud that it destroys a version.

## 6. Library features you must use

Prefer these over hand-rolled equivalents. Each links to its full reference page.

### 6.1 Errors — `CustomException`

Use it for every expected error condition; the library's `GenericExceptionMapper` turns it into a consistent JSON error body. Never return raw `Response` error objects and never throw bare `RuntimeException`.

```java
throw new CustomException(Response.Status.NOT_FOUND, "Product not found: " + id);
```

Constructors: `()`, `(Throwable)`, `(Status)`, `(Status, String)`, `(Status, Throwable)`, `(Status, String, Throwable)`; plus a builder with `status`, `message` and an `extra` map for structured context. For a new exception type with dedicated handling, implement `ExceptionStrategy<T>` as an `@ApplicationScoped` bean — it is discovered automatically. See [Exception Handling and Strategy](https://github.com/nashcrash/autorest-quarkus/wiki/Exception-Handling-and-Strategy).

MongoDB duplicate-key errors are mapped to `409 Conflict` by the built-in `MongoWriteExceptionStrategy` **only if the application sets `quarkus.mongodb.enabled=true`** in `application.properties`. The bean is guarded by `@UnlessBuildProperty(name = "quarkus.mongodb.enabled", stringValue = "false")` with `enableIfMissing = false`, so without the property it is not registered and a duplicate key becomes a generic 500. The key is not a real Quarkus property (Quarkus only logs a warning for it) — set it anyway in every MongoDB project.

### 6.2 Headers and context — `ContextBean`

Never read headers via `@HeaderParam` plumbing passed down through layers. Inject the request-scoped `ContextBean`; the library's `ContextFilter` has already captured every `x-*`, `Authorization` and `Accept` header, plus `path` (`"<METHOD>:<path>"`).

```java
@Inject
ContextBean contextBean;

String user = contextBean.get(ContextHeader.X_USERNAME.getValue());   // "x-custom-username"
```

Known headers: `ContextHeader.ACCEPT`, `AUTHORIZATION`, `X_USERNAME` (`x-custom-username`), `X_TRANSACTION_ID` (`x-custom-transactionId`). Context is propagated automatically to outbound `@ResourceClient` calls. To make a header or query parameter mandatory on certain routes, configure `required.header.*` / `required.param.*` instead of writing checks — the value is a regex matched against `"<METHOD>:<path>"`. See [Context and Headers](https://github.com/nashcrash/autorest-quarkus/wiki/Context-and-Headers).

### 6.3 Queries — `QueryBuilder`

Never concatenate Mongo/SQL filter strings by hand. Build the `query` value of a `FindDTO` with `QueryBuilder`:

```java
String query = QueryBuilder.getMongoQueryBuilder()
        .andEq("status", "ACTIVE")
        .andAutoBetween("price", minPrice, maxPrice)                     // degrades to gte/lte if one bound is null
        .andMatch("name", QueryBuilder.cleanMatchString(text), true)     // case-insensitive
        .build();

List<ProductDTO> products = productService.search(
        FindDTO.builder().query(query).page(0).limit(50).build());
```

Factories: `QueryBuilder.getMongoQueryBuilder()` / `QueryBuilder.getSQLQueryBuilder()` — pick the one matching the entity's database. Full method list:

| Group | Methods |
|---|---|
| Comparison | `andEq`, `andNe`, `andIn`, `andNotIn`, `andLt`, `andGt`, `andLte`, `andGte` |
| Null | `andIsNull`, `andIsNotNull` |
| Text | `andMatch(field, value)`, `andMatch(field, value, caseInsensitive)`, `andNotMatch(field, value)`, `andNotMatch(field, value, caseInsensitive)` |
| Ranges | `andBetween`, `andNotBetween`, `andAutoBetween` (degrades to `gte`/`lte` when one bound is null) |
| Time validity | `andCurrentVersion(endField)`, `andHistoricalReference(startField, endField, reference)` |
| Composition | `or(QueryBuilder...)`, `addSegment(String)`, `build()` |
| Static helper | `QueryBuilder.cleanMatchString(value)` — escapes regex/LIKE metacharacters, always wrap user input in it before `andMatch` |
| Date rendering | `withDateFormatter(DateTimeFormatter)`, `withDateTimeFormatter(DateTimeFormatter)` |

**"Valid at a date" is not "the current version"** — choose deliberately for historical entities:

- `andCurrentVersion(endField)` → the **open** version only (`endField IS NULL`). This is what you want for "the product as it is now".
- `andHistoricalReference(startField, endField, reference)` → the version valid at that instant/date, on the `[start, end)` convention (`start <= reference AND (end > reference OR end IS NULL)`). Called with `Instant.now()` it also matches a version that was already closed with a **future** end date, so it is **not** a synonym for "current".

```java
String openOnly = QueryBuilder.getMongoQueryBuilder()
        .andEq("category", category)
        .andCurrentVersion(AbstractEntityHistoricalMongo.Fields.endValidityDate)   // "endValidityDate"
        .build();
```

See [Querying and Filtering](https://github.com/nashcrash/autorest-quarkus/wiki/Querying-and-Filtering).

### 6.4 Strategy pattern — `@Strategy`

When behaviour varies by a runtime discriminator (document type, channel, country, …), do not write `if/else` or `switch` chains. Tag each implementation with the `@Strategy` CDI qualifier and resolve it dynamically:

```java
@Strategy("STANDARD")
@ApplicationScoped
public class StandardPricing implements PricingStrategy { ... }

// resolution
@Inject
Instance<PricingStrategy> strategies;

PricingStrategy strategy = strategies.select(new StrategyLiteral(product.getType())).get();
```

`@Strategy` also accepts an optional `group()` to namespace families of strategies. See [Exception Handling and Strategy](https://github.com/nashcrash/autorest-quarkus/wiki/Exception-Handling-and-Strategy).

### 6.5 Aggregations — `@Aggregate` and `PipelineUtils`

**MongoDB only.** Whenever the user asks for grouped/summarised read-only data (totals per category, counts per status, rollups per period), propose `@Aggregate` before writing any custom aggregation code — it declares the pipeline on the entity and generates three endpoints (`GET {path}`, `POST {path}`, `POST {path}AndCount`) returning a plain result DTO.

```java
@Aggregate(
    name = "byCategory",
    path = "/aggregate/by-category",
    dto = ProductByCategoryDTO.class,
    groupBy = @Aggregate.AggregateFieldPair(originalField = "category", targetField = "category"),
    aggregateBy = {
        @Aggregate.AggregateMapEntry(
            accumulator = AccumulatorType.SUM,
            value = @Aggregate.AggregateFieldPair(originalField = "price", targetField = "totalPrice")),
        @Aggregate.AggregateMapEntry(
            accumulator = AccumulatorType.COUNT,
            value = @Aggregate.AggregateFieldPair(originalField = "price", targetField = "productCount"))
    }
)
```

Accumulators: `FIRST`, `LAST`, `SUM`, `AVG`, `MIN`, `MAX`, `COUNT`. Use `unwind` for embedded arrays and `elements` to also return the raw grouped documents. For pipelines `@Aggregate` cannot express, build them with `PipelineUtils.aggregate(...)` (and `PipelineUtils.getBsonSort(findDTO)` for sorting) inside a business service — still never by hand. See [Aggregate Pipelines](https://github.com/nashcrash/autorest-quarkus/wiki/Aggregate-Pipelines).

### 6.6 Identifiers — `IdUtils`

The technical `id` identifies **one version** and is never derived from business fields: a random ULID on MongoDB, an identity column (`Long`) on SQL. The `businessKey` is the **stable reference** — the same on every version of a historical entity — and it is what `upsert` resolves on, what by-key endpoints take, and what other entities must store. Full rules in §5.7.

- Declare the key where the domain has one: `@ResourceAPI(businessKeyFields = {"sku"})`. The generated mapper then derives it with `IdUtils.generateId(...)` over those getters; with no `businessKeyFields`, a random ULID is assigned once at creation.
- Never compute, overwrite or "fix up" `id` or `businessKey` in your own code — the mapper does it, and the service refuses changes with `409`.
- Need an id for something else (a correlation key, a synthetic code)? Use `IdUtils.generateId(Object... keys)` (Base64 of the `|`-joined keys; `Instant`/`ZonedDateTime`/`LocalDateTime`/`LocalDate` are normalised to ISO first), `IdUtils.decodeId(String)` (returns the parts), `IdUtils.randomULID()` (sortable) or `IdUtils.randomUUID()`. Never hand-roll id generation.

See [Identifiers](https://github.com/nashcrash/autorest-quarkus/wiki/Identifiers).

### 6.7 Validation

Standard Bean Validation annotations on the DTO, plus these library additions:

- `@CheckNotNullFields(value = {"email", "phone"}, quantity = 1, message = "...")` — class-level, "at least N of these fields must be non-null" (needs ≥ 2 field names, repeatable).
- `@MultipleDateTimeFormat(patterns = {"yyyy-MM-dd", "dd/MM/yyyy"})` — on a `Date` **or** `Instant` field/parameter, accepts several input formats. There is no separate `@MultipleInstantFormat`; this one annotation covers both types.

**Validation groups (2.0.0).** Each generated endpoint validates its body against a per-verb group from `io.github.nashcrash.autorest.common.validator.groups`: `PostValidator` (`POST`), `PutValidator` (`PUT`), `PatchValidator` (`PATCH`), `FindValidator` (`POST /find`, `POST /findAndCount`); `GET`/`DELETE` take no body and validate nothing. The first three extend `Default`, `PatchValidator` does not — so a constraint with no `groups` runs on `POST`/`PUT`/find but **never** on `PATCH`. Declare `groups = PatchValidator.class` (plus `Default.class` when you also want `POST`/`PUT`) on anything that must hold for a partial update. The full rules, the table and a copyable DTO are in §5.2 — apply them there, on the DTO, not in a service.

Same group mechanism applies when you hand-write a `*Controller` endpoint that takes a DTO body: either annotate the parameter `@Valid @ConvertGroup(from = Default.class, to = PostValidator.class)` to match the generated semantics, or just `@Valid` to validate the `Default` group.

See [Validation](https://github.com/nashcrash/autorest-quarkus/wiki/Validation).

## 7. Testing

Use `autorest-quarkus-test`: tests are **declared in YAML**, not written as JUnit methods.

**Test only the endpoints you wrote.** The generated CRUD endpoints are covered by the library's own test suite — writing cases for `GET /products/{id}` or `POST /products` adds no value. Write cases for your `*Controller` endpoints, for `@Aggregate` endpoints when their pipeline configuration is non-trivial, and for business rules reachable over HTTP.

**1. Mark each properties interface** so it is auto-discovered — one per test suite:

```java
@ConfigMapping(prefix = "product-test")
@TestEngineProperties
public interface ProductTestProperties extends TestCasesProperties {
}
```

**2. Write the YAML fragment** `src/test/resources/application-engine-test-product.yaml` (every `application-engine-test*.yaml` on the classpath is merged automatically):

```yaml
constant:
  product:
    base-path: /products

product-test:
  cases:
    - name: apply-discount-ok
      type: POST
      url: ${constant.product.base-path}/MTAwMDU1/discount
      query: percentage=10
      headers: x-custom-username=TEST
      expected-status: 200
      expected-file-body: "testdata/product/expected_discount.json"
    - name: apply-discount-invalid-percentage
      type: POST
      url: ${constant.product.base-path}/MTAwMDU1/discount
      query: percentage=150
      expected-status: 400
```

Case keys: `name`, `type` (HTTP verb, default `GET`, or `KAFKA`), `url`, `query`, `body` / `file-body`, `headers`, `content-type`, `expected-status`, `expected-content-type`, `expected-body` / `expected-file-body`, `expected-headers`, and for messaging `input-channels`, `output-channels`, `to-send-messages`, `expected-messages`, `max-waiting-millisecond-for-messages`. Expected JSON is matched **partially**: fields you omit are not checked, so leave out generated ids and timestamps.

**3. Write the test class** — no injection, no `@BeforeEach`, no `init(...)`:

```java
@QuarkusTest
@TestProfile(TestEngineProfile.class)
@QuarkusTestResource(EmbeddedMongoReplicaSetTestResource.class)   // MongoDB only
public class EngineTest extends AbstractTestEngine {
}
```

**4. Preload data**: `src/test/resources/import-mongo.yaml` (`database:` + `collections:`) for MongoDB, or the standard `import.sql` for SQL/H2.

**5. Add the test-scope dependencies you actually need.** `autorest-quarkus-test` declares the optional ones as `provided`, so they do **not** reach your project transitively — add explicitly:

| If the project uses | Add with `<scope>test</scope>` |
|---|---|
| MongoDB | `de.flapdoodle.embed:de.flapdoodle.embed.mongo` |
| SQL | `io.quarkus:quarkus-jdbc-h2` |
| Always (the test engine injects the `InMemoryConnector`, even without messaging) | `io.smallrye.reactive:smallrye-reactive-messaging-in-memory` |

See [Testing](https://github.com/nashcrash/autorest-quarkus/wiki/Testing).

## 8. `pom.xml` template

Java 21. Replace `LIBRARY_VERSION` with the version your project targets. **This file documents 2.0.0**, which is a breaking release: business keys and the by-business-key endpoints (§5.7) do not exist in 1.x, and `idFields` was renamed to `businessKeyFields`. The last published 1.x was 1.5.17 — if the project is pinned there, these instructions do not apply as written.

```xml
<properties>
    <maven.compiler.release>21</maven.compiler.release>
    <autorest-quarkus.version>LIBRARY_VERSION</autorest-quarkus.version>
    <mapstruct.version>1.5.5.Final</mapstruct.version>
    <lombok.version>1.18.38</lombok.version>
    <lombok-mapstruct.version>0.2.0</lombok-mapstruct.version>
    <!-- optional: narrows the test-properties classpath scan -->
    <autorest.testengine.scan-package>com.example.myapp</autorest.testengine.scan-package>
</properties>

<dependencies>
    <dependency>
        <groupId>io.github.nashcrash.autorest</groupId>
        <artifactId>autorest-quarkus-api</artifactId>
        <version>${autorest-quarkus.version}</version>
    </dependency>
    <dependency>
        <groupId>org.projectlombok</groupId>
        <artifactId>lombok</artifactId>
        <version>${lombok.version}</version>
    </dependency>
    <dependency>
        <groupId>org.mapstruct</groupId>
        <artifactId>mapstruct</artifactId>
        <version>${mapstruct.version}</version>
    </dependency>

    <!-- pick ONE persistence stack -->
    <!-- on 2.0.0 nothing extra is needed; MongoDB-only on autorest 1.5.14-1.5.16 also needs jakarta.persistence-api, see the note below -->
    <dependency>
        <groupId>io.quarkus</groupId>
        <artifactId>quarkus-mongodb-panache</artifactId>
    </dependency>
    <!--
    <dependency>
        <groupId>io.quarkus</groupId>
        <artifactId>quarkus-hibernate-orm-panache</artifactId>
    </dependency>
    -->

    <!-- testing -->
    <dependency>
        <groupId>io.github.nashcrash.autorest</groupId>
        <artifactId>autorest-quarkus-test</artifactId>
        <version>${autorest-quarkus.version}</version>
        <scope>test</scope>
    </dependency>
    <dependency>
        <groupId>de.flapdoodle.embed</groupId>
        <artifactId>de.flapdoodle.embed.mongo</artifactId>
        <version>4.11.0</version>
        <scope>test</scope>
    </dependency>
    <!-- SQL instead of MongoDB:  io.quarkus:quarkus-jdbc-h2  (test scope) -->
    <dependency>
        <!-- always needed by the test engine (InMemoryConnector), even without messaging -->
        <groupId>io.smallrye.reactive</groupId>
        <artifactId>smallrye-reactive-messaging-in-memory</artifactId>
        <scope>test</scope>
    </dependency>
</dependencies>

<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-compiler-plugin</artifactId>
            <configuration>
                <parameters>true</parameters>
                <!-- ORDER MATTERS: lombok, then lombok-mapstruct-binding, then autorest, then mapstruct -->
                <annotationProcessorPaths>
                    <path>
                        <groupId>org.projectlombok</groupId>
                        <artifactId>lombok</artifactId>
                        <version>${lombok.version}</version>
                    </path>
                    <path>
                        <groupId>org.projectlombok</groupId>
                        <artifactId>lombok-mapstruct-binding</artifactId>
                        <version>${lombok-mapstruct.version}</version>
                    </path>
                    <path>
                        <groupId>io.github.nashcrash.autorest</groupId>
                        <artifactId>autorest-quarkus-processor</artifactId>
                        <version>${autorest-quarkus.version}</version>
                    </path>
                    <path>
                        <groupId>org.mapstruct</groupId>
                        <artifactId>mapstruct-processor</artifactId>
                        <version>${mapstruct.version}</version>
                    </path>
                </annotationProcessorPaths>
            </configuration>
        </plugin>
        <plugin>
            <artifactId>maven-surefire-plugin</artifactId>
            <configuration>
                <systemPropertyVariables>
                    <java.util.logging.manager>org.jboss.logmanager.LogManager</java.util.logging.manager>
                    <!-- system property, NOT a Quarkus config key: it must be passed to the forked test JVM -->
                    <autorest.testengine.scan-package>${autorest.testengine.scan-package}</autorest.testengine.scan-package>
                </systemPropertyVariables>
            </configuration>
        </plugin>
    </plugins>
</build>
```

**Note — `jakarta.persistence` on MongoDB-only projects.** From 1.5.17 (and so on 2.0.0) `autorest-quarkus-api` brings `jakarta.persistence-api` itself: nothing to add. With 1.5.14–1.5.16, a project without Hibernate fails in `javac` with `cannot access jakarta.persistence.MappedSuperclass` (the shared `AbstractEntity` root is a `@MappedSuperclass`). Upgrade, or add this workaround (no `<version>`: it is managed by the Quarkus BOM):

```xml
<dependency>
    <groupId>jakarta.persistence</groupId>
    <artifactId>jakarta.persistence-api</artifactId>
    <scope>provided</scope>
</dependency>
```

**MongoDB runtime setup.** Run MongoDB as a replica set in dev and production too, not only in tests (§5.1) — a single node is enough. Local example:

```bash
mongod --replSet rs0 --dbpath <data-dir>
mongosh --eval "rs.initiate()"
```

`application.properties`:

```properties
# required: Panache ignores the database segment of the connection string
quarkus.mongodb.database=<db-name>
quarkus.mongodb.connection-string=mongodb://localhost:27017/?replicaSet=rs0
# alternatively: mongodb://localhost:27017/?directConnection=true
# not a real Quarkus key (Quarkus logs a warning): it activates MongoWriteExceptionStrategy, see §6.1
quarkus.mongodb.enabled=true
```

## 9. Definition of done

- [ ] The user was asked about database, historical entities, reactive, client generation, and the business key of each entity before any code was written.
- [ ] `mvn -q compile` succeeds and `target/generated-sources/annotations` contains `<Entity>Repository`, `<Entity>Mapper`, `<Entity>Service`, `<Entity>Resource` for every annotated entity.
- [ ] No hand-written class is named `<Entity>Repository`, `<Entity>Mapper`, `<Entity>Service` or `<Entity>Resource`.
- [ ] No hand-written CRUD: every plain create/read/update/delete/search goes through the generated service.
- [ ] Every hand-written endpoint lives in a `*Controller`; every business rule lives in a `*BusinessService`.
- [ ] Model and DTO are separate; all conversions go through MapStruct.
- [ ] Validation lives on the DTO and is group-aware (§5.2): every rule that must also hold on `PATCH` lists `PatchValidator.class` in its `groups`; no `POST` payload carries an `id`.
- [ ] Errors are `CustomException`; headers are read from `ContextBean`; filters are built with `QueryBuilder`.
- [ ] Business keys and historization (§5.7): every entity with a domain key declares `businessKeyFields`; cross-entity references store `businessKey`, never `id`; no code sets `id`, `businessKey`, `startValidityDate` or `endValidityDate`; no hand-written uniqueness check duplicates the service's; historical entities are closed with `DELETE {base}/businessKey/{businessKey}`, never deleted physically.
- [ ] Grouped/summary endpoints were proposed as `@Aggregate` where MongoDB is in use.
- [ ] MongoDB: the connection string points to a replica set, and `quarkus.mongodb.enabled=true` is in `application.properties`.
- [ ] YAML test cases exist for the hand-written endpoints only, and `mvn -q test` passes.

## 10. Anti-patterns — never do these

| Anti-pattern | Do instead |
|---|---|
| Writing a Panache repository for standard CRUD | Let `@ResourceAPI` generate it |
| Naming a hand-written class `ProductService` | `ProductBusinessService` |
| Naming a hand-written REST class `ProductResource` | `ProductController` |
| Editing files under `target/generated-sources` | Change the annotation, or disable that layer with `generate` |
| `@Builder` on an entity or DTO | `@SuperBuilder(toBuilder = true)` |
| Manual entity↔DTO conversion code | MapStruct mapper |
| String-concatenating a Mongo/SQL filter | `QueryBuilder` |
| `throw new RuntimeException(...)` / manual error `Response` | `CustomException` |
| `if/else` or `switch` on a type discriminator | `@Strategy` + `StrategyLiteral` |
| Reading headers with `@HeaderParam` and passing them down | `ContextBean` |
| Setting `insertionUser`/`insertionDate` manually | Populated automatically from context |
| Setting `endValidityDate` (or `startValidityDate`) by hand to "close" a record | `DELETE {base}/businessKey/{businessKey}`, or `patch`/`upsert` — the library opens and closes versions |
| Physically deleting a historical row — calling `DELETE {base}/{id}`, `deleteById`, or a repository `delete`, when you meant "remove this entity" | `DELETE {base}/businessKey/{businessKey}`: it closes the entity and the history survives. The id form destroys one version |
| Putting a create-only rule on a field as a bare `@NotNull` | A bare constraint is `Default`, which `PutValidator` extends, so it also fires on `PUT`. Use `groups = PostValidator.class` (§5.2) |
| Treating `id` as a stable reference, or storing it as a foreign key | Store `businessKey`; `id` identifies one version and changes on every new one |
| Writing your own "does this business key already exist?" check | The generated service checks it inside the write transaction and returns `409` |
| Setting `id` or `businessKey` in code to force an update | `PUT` (upsert) resolves the open version by `businessKey` |
| Sending an `id` in a `POST` body (e.g. re-posting a DTO you just read) | Create without `id` — the library assigns it, and a non-null `id` is a `400` (`EM_ENTITY_ID_MUST_BE_NULL`); use `PUT`/`PATCH` to change an existing one |
| Putting `@NotNull` on a field and expecting it to block a `PATCH` | It does not — `PatchValidator` does not extend `Default`. Add the group: `@NotNull(groups = {Default.class, PatchValidator.class})` (§5.2) |
| JUnit tests for generated CRUD endpoints | YAML cases for your own endpoints only |
| `autorest.testengine.scan-package` in `application.properties` | Surefire `systemPropertyVariables` |

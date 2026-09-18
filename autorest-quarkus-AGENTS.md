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
| Messaging (Kafka / reactive messaging)? | yes / no | test-scope dependency on `smallrye-reactive-messaging-in-memory` |
| Entities to expose, their fields, and base paths | — | the `@ResourceAPI(basePath, dto)` declarations |
| Business keys per entity (MongoDB only) | field names | `@ResourceAPI(idFields = {...})` for deterministic IDs |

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

## 4. Standard workflow

1. Ask the questions in §1.
2. Set up `pom.xml` (see §8) — dependency + annotation processor paths in the right order.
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
@ResourceAPI(basePath = "/products", dto = ProductDTO.class, idFields = {"sku"})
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

Audit fields (`insertionUser`, `lastModifiedUser`, `insertionDate`, `lastModifiedDate`) come from the base class and are populated automatically from the request context — never set them by hand.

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

### 5.3 Repository

Do not write one unless the generated Panache repository genuinely cannot express a query. If you must, name it `<Entity>CustomRepository`, make it `@ApplicationScoped`, and inject the generated `<Entity>Repository` (it is a Panache repository) rather than reimplementing persistence from scratch.

### 5.4 Business service

One per functional area. `@ApplicationScoped`, injects the **generated** service(s) and reuses their CRUD operations. This is where business rules, orchestration across entities, and validation beyond Bean Validation live.

Generated blocking service API (`AbstractEntityRestService<ENTITY, DTO>`):

```java
DTO findById(String id);
List<DTO> search(FindDTO findDTO);
Long count(FindDTO findDTO);
DTO create(DTO dto);
DTO upsert(DTO dto);
DTO patch(DTO dto);
void deleteById(String id);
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

A controller may share the same `@Path` root as the generated resource, as long as the sub-paths do not collide with the generated ones (`/{id}`, `/find`, `/findAndCount`, and the bare base path for `GET`/`POST`/`PUT`/`PATCH`).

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

## 6. Library features you must use

Prefer these over hand-rolled equivalents. Each links to its full reference page.

### 6.1 Errors — `CustomException`

Use it for every expected error condition; the library's `GenericExceptionMapper` turns it into a consistent JSON error body. Never return raw `Response` error objects and never throw bare `RuntimeException`.

```java
throw new CustomException(Response.Status.NOT_FOUND, "Product not found: " + id);
```

Constructors: `()`, `(Throwable)`, `(Status)`, `(Status, String)`, `(Status, Throwable)`, `(Status, String, Throwable)`; plus a builder with `status`, `message` and an `extra` map for structured context. For a new exception type with dedicated handling, implement `ExceptionStrategy<T>` as an `@ApplicationScoped` bean — it is discovered automatically. See [Exception Handling and Strategy](https://github.com/nashcrash/autorest-quarkus/wiki/Exception-Handling-and-Strategy).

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

For historical entities, use `andHistoricalReference(startField, endField, referenceInstant)` to select the record valid at a given instant. Other methods: `andEq/andNe/andIn/andNotIn/andLt/andGt/andLte/andGte/andNotMatch/andIsNull/andIsNotNull/andBetween/andNotBetween/or/addSegment`. See [Querying and Filtering](https://github.com/nashcrash/autorest-quarkus/wiki/Querying-and-Filtering).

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

- **SQL**: the id is an auto-increment `Long`. Nothing to do.
- **MongoDB**: by default a random ULID is assigned. If the entity has a business key, declare it — `@ResourceAPI(idFields = {"sku"})` — so the id becomes a deterministic hash of those fields, which makes upserts idempotent by business key.
- Need an id outside the mapper? Use `IdUtils.generateId(Object... keys)` (Base64 of the `|`-joined keys), `IdUtils.decodeId(String)`, `IdUtils.randomULID()` (sortable) or `IdUtils.randomUUID()`. Never hand-roll id generation.

See [Identifiers](https://github.com/nashcrash/autorest-quarkus/wiki/Identifiers).

### 6.7 Validation

Standard Bean Validation annotations on the DTO, plus these library additions:

- `@CheckNotNullFields(value = {"email", "phone"}, quantity = 1, message = "...")` — class-level, "at least N of these fields must be non-null" (needs ≥ 2 field names, repeatable).
- `@MultipleDateTimeFormat(patterns = {"yyyy-MM-dd", "dd/MM/yyyy"})` — on a `Date` **or** `Instant` field/parameter, accepts several input formats. There is no separate `@MultipleInstantFormat`; this one annotation covers both types.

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
| Kafka / reactive messaging | `io.smallrye.reactive:smallrye-reactive-messaging-in-memory` |

See [Testing](https://github.com/nashcrash/autorest-quarkus/wiki/Testing).

## 8. `pom.xml` template

Java 21. Replace `LIBRARY_VERSION` with the latest published version (1.5.13 at the time of writing).

```xml
<properties>
    <maven.compiler.release>21</maven.compiler.release>
    <autorest-quarkus.version>LIBRARY_VERSION</autorest-quarkus.version>
    <mapstruct.version>1.5.5.Final</mapstruct.version>
    <lombok.version>1.18.38</lombok.version>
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
    <!-- messaging:               io.smallrye.reactive:smallrye-reactive-messaging-in-memory  (test scope) -->
</dependencies>

<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-compiler-plugin</artifactId>
            <configuration>
                <parameters>true</parameters>
                <!-- ORDER MATTERS: lombok, then autorest, then mapstruct -->
                <annotationProcessorPaths>
                    <path>
                        <groupId>org.projectlombok</groupId>
                        <artifactId>lombok</artifactId>
                        <version>${lombok.version}</version>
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

## 9. Definition of done

- [ ] The user was asked about database, historical entities, reactive, and client generation before any code was written.
- [ ] `mvn -q compile` succeeds and `target/generated-sources/annotations` contains `<Entity>Repository`, `<Entity>Mapper`, `<Entity>Service`, `<Entity>Resource` for every annotated entity.
- [ ] No hand-written class is named `<Entity>Repository`, `<Entity>Mapper`, `<Entity>Service` or `<Entity>Resource`.
- [ ] No hand-written CRUD: every plain create/read/update/delete/search goes through the generated service.
- [ ] Every hand-written endpoint lives in a `*Controller`; every business rule lives in a `*BusinessService`.
- [ ] Model and DTO are separate; all conversions go through MapStruct.
- [ ] Errors are `CustomException`; headers are read from `ContextBean`; filters are built with `QueryBuilder`.
- [ ] Grouped/summary endpoints were proposed as `@Aggregate` where MongoDB is in use.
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
| JUnit tests for generated CRUD endpoints | YAML cases for your own endpoints only |
| `autorest.testengine.scan-package` in `application.properties` | Surefire `systemPropertyVariables` |

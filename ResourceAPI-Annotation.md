# The `@ResourceAPI` Annotation

`@ResourceAPI` is the entry point of the library. Put it on an entity class (a subclass of `AbstractEntitySQL` or `AbstractEntityMongo`, see [Entities and DTOs](Entities-and-DTOs)) and the annotation processor generates, at compile time, a full CRUD stack for that entity: Repository, Mapper, Service and a JAX-RS resource class exposing it over HTTP.

Source: `io.github.nashcrash.autorest.api.ResourceAPI`.

```java
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.SOURCE) // Active only during compilation
public @interface ResourceAPI {
    /**
     * The base path for the API (e.g., "/orders").
     */
    String basePath();

    /**
     * The Data Transfer Object (DTO) class to be used for input/output mapping.
     */
    Class<? extends AbstractDTO> dto();

    /**
     * Business fields the business key is derived from, as a hash of their values.
     * When left empty, the business key is generated once, at creation, as a random ULID.
     * It never feeds the technical id, which is always generated per version.
     */
    String[] businessKeyFields() default {};

    /**
     * Configure classes to generate.
     * The REST client is not listed here: it is generated if and only if the entity
     * is also annotated with {@link ResourceClient}.
     */
    @interface ClassesToGenerate {
        boolean resource() default true;
        boolean service() default true;
        boolean mapper() default true;
        boolean repository() default true;
    }

    ResourceAPI.ClassesToGenerate generate() default @ResourceAPI.ClassesToGenerate(
            resource = true, service = true, mapper = true, repository = true
    );
}
```

> **Breaking change in 2.0.0** — `idFields()` is now `businessKeyFields()` and feeds the entity's `businessKey`, not its `id`; and `ClassesToGenerate.client()` is gone, because `@ResourceClient` is the only switch for client generation.

The annotation has `RetentionPolicy.SOURCE`: it only exists for the annotation processor to read during compilation and leaves no trace in the compiled bytecode.

## Members

| Member | Type | Required | Default | Purpose |
|---|---|---|---|---|
| `basePath()` | `String` | yes | — | The JAX-RS base path for the generated resource, e.g. `"/orders"`. Used as the `@Path` value on the generated `*Resource` class; every generated endpoint is rooted under this path. |
| `dto()` | `Class<? extends AbstractDTO>` | yes | — | The Data Transfer Object used as the request/response body for every generated endpoint. See [Entities and DTOs](Entities-and-DTOs) for the `AbstractDTO` contract and how entity/DTO mapping works. |
| `businessKeyFields()` | `String[]` | no | `{}` (empty array) | The business fields the entity's `businessKey` is derived from. Works for **both** SQL and MongoDB entities, since `businessKey` is a `String` field on `AbstractEntity`. When set, the generated Mapper overrides `addExtraEntityData` and computes the key as `IdUtils.generateId(<getters>)` — a deterministic, decodable hash of those field values. When left empty, the key is a random ULID assigned once at creation (a client-supplied value is accepted). It never feeds the technical `id`, which is always generated per version. See [Identifiers and business keys](Identifiers) for the full mechanism, encoding, immutability and uniqueness rules, and a worked example. |
| `generate()` | `ResourceAPI.ClassesToGenerate` | no | all four flags `true` | Selectively disables generation of one or more layers (`resource`, `service`, `mapper`, `repository`). There is no `client` flag: the Client is generated if and only if `@ResourceClient` is present. See [Controlling which classes get generated](#controlling-which-classes-get-generated) below. |

## Minimal usage example

```java
@ResourceAPI(basePath = "/orders", dto = OrderDTO.class, businessKeyFields = {"orderCode"})
@Entity
public class Order extends AbstractEntityMongo {
    private String orderCode;
    // ... other fields
}
```

This single annotation causes the processor to generate (in the same package, unless configured otherwise) an `OrderRepository`, `OrderMapper`, `OrderService` and `OrderResource`, wiring them together and exposing `/orders/**` as a REST API that reads/writes `OrderDTO` payloads.

## Controlling which classes get generated

By default, `@ResourceAPI` generates four layers: Repository, Mapper, Service and Resource. The `generate()` attribute lets you turn off any subset of these, independently of each other, via the nested `ResourceAPI.ClassesToGenerate` annotation shown in the source block above.

A fifth artifact, the **Client**, is not covered by `generate()` at all: it is generated **if and only if** the entity also carries `@ResourceClient`. Adding that annotation is the only way to ask for a client, and removing it is the only way to suppress one — see [Reactive APIs and REST Clients](Reactive-and-Client). (In 1.x there was a `client()` flag defaulting to `true`, and a bug in the processor's condition meant a client was generated for every entity regardless of `@ResourceClient`; both the flag and the bug are gone in 2.0.0.)

Example — generate everything except the Resource (JAX-RS controller), because you want to hand-write a custom controller with extra endpoints on top of the generated Service:

```java
@ResourceAPI(
        basePath = "/orders",
        dto = OrderDTO.class,
        generate = @ResourceAPI.ClassesToGenerate(resource = false)
)
public class Order extends AbstractEntityMongo {
    // ...
}
```

The other three flags keep their default (`true`), so `OrderRepository`, `OrderMapper` and `OrderService` are still generated as usual; only `OrderResource` is skipped, leaving you free to hand-write your own `OrderResource` (or any class/shape you like) wired to the generated `OrderService`.

### How `generate` interacts with the "already exists" skip mechanism

`generate` and the "skip if a class with that name already exists" mechanism (see [Core Concepts](Core-Concepts)) are two **independent** gates. Each generation step in `AutoRestProcessor.processElement` checks both, ANDed together, e.g.:

```java
if (genericRestApiDTO.isResource() && checkExists(genericRestApiDTO, "Resource")) {
    // generate <Entity>Resource
}
```

So there are two different ways to end up without a generated class for a given layer:

- **Set `generate`'s flag to `false`** — the processor never even attempts generation for that layer, regardless of whether a same-named class exists.
- **Leave the `generate` flag at its default `true`, but hand-write a class with the expected generated name** (e.g. `OrderResource`) in the same package — the processor detects it via the existing `checkExists(...)` check and logs `SKIPPED : Class ... already present` instead of overwriting it.

In practice, `generate` is the explicit, declarative way to say "I will never want a generated X for this entity"; the "already exists" mechanism remains the way to override one layer's *implementation* while still letting the processor generate the rest. The Client sits outside `generate` entirely — its gate is the presence of `@ResourceClient` ANDed with the same `checkExists(...)` check, see [Reactive APIs and REST Clients](Reactive-and-Client).

## Generated CRUD endpoints

The generated `*Resource` class extends `AbstractEntityRestResource<ENTITY, DTO>` (blocking) or `AbstractEntityReactiveResource<ENTITY, DTO>` (reactive — see [Reactive APIs and REST Clients](Reactive-and-Client)), which in turn implement the `RestResource<DTO>` / `ReactiveResource<DTO>` contracts. Both contracts define the same set of endpoints; the reactive one just wraps every return type in `Uni<T>`.

Blocking contract, `io.github.nashcrash.autorest.common.entity.rest.RestResource<DTO>`:

```java
import io.github.nashcrash.autorest.common.validator.groups.FindValidator;
import io.github.nashcrash.autorest.common.validator.groups.PatchValidator;
import io.github.nashcrash.autorest.common.validator.groups.PostValidator;
import io.github.nashcrash.autorest.common.validator.groups.PutValidator;
import jakarta.validation.Valid;
import jakarta.validation.groups.ConvertGroup;
import jakarta.validation.groups.Default;

public interface RestResource<DTO> {
    @GET
    @Path("/{id}")
    DTO getById(@PathParam("id") String id);

    @GET
    @Path("/businessKey/{businessKey}")
    DTO getByBusinessKey(@PathParam("businessKey") String businessKey);

    @GET
    List<DTO> search(@QueryParam("query") String query,
                     @QueryParam("orderBy") String[] orderBy,
                     @QueryParam("orderDirection") String[] orderDirection,
                     @QueryParam("page") int page,
                     @QueryParam("limit") int limit);

    @POST
    @Path("/find")
    List<DTO> find(@Valid @ConvertGroup(from = Default.class, to = FindValidator.class) FindDTO dto);

    @POST
    @Path("/findAndCount")
    ResultDTO<DTO> findAndCount(@Valid @ConvertGroup(from = Default.class, to = FindValidator.class) FindDTO dto);

    @POST
    @ResponseStatus(201)
    DTO create(@Valid @ConvertGroup(from = Default.class, to = PostValidator.class) DTO dto);

    @PUT
    DTO upsert(@Valid @ConvertGroup(from = Default.class, to = PutValidator.class) DTO dto);

    @PATCH
    DTO patch(@Valid @ConvertGroup(from = Default.class, to = PatchValidator.class) DTO dto);

    @PATCH
    @Path("/businessKey/{businessKey}")
    @Blocking
    DTO patchByBusinessKey(@PathParam("businessKey") String businessKey,
                           @Valid @ConvertGroup(from = Default.class, to = PatchValidator.class) DTO dto);

    @DELETE
    @Path("/{id}")
    void delete(@PathParam("id") String id);

    @DELETE
    @Path("/businessKey/{businessKey}")
    void deleteByBusinessKey(@PathParam("businessKey") String businessKey);
}
```

The reactive equivalent, `io.github.nashcrash.autorest.common.entity.reactive.ReactiveResource<DTO>`, has identical method names, parameters, HTTP-verb annotations and `@Valid @ConvertGroup(...)` declarations, with every return type wrapped in `io.smallrye.mutiny.Uni<T>` (e.g. `Uni<DTO> getById(...)`, `Uni<Void> deleteByBusinessKey(...)`). The same annotations are repeated on the implementations, `AbstractEntityRestResource<ENTITY, DTO>` and `AbstractEntityReactiveResource<ENTITY, DTO>`.

> **New in 2.0.0** — every endpoint that takes a body validates it against a **per-verb validation group** (`PostValidator`, `PutValidator`, `PatchValidator`, `FindValidator`, all in `io.github.nashcrash.autorest.common.validator.groups`), selected by the `@ConvertGroup` annotations above. See [Per-verb validation groups](#per-verb-validation-groups) below and the full reference in [Validation](Validation).

> **New in 2.0.0** — both `PATCH` and `DELETE` come in two flavours: addressed by the technical `id` (one specific version) or by the `businessKey` (the entity, resolved to whatever version is current). They are not interchangeable — see [Choosing between the two patches and the two deletes](#choosing-between-the-two-patches-and-the-two-deletes) below.

All paths below are relative to the entity's `basePath`:

| Verb | Path | Request | Validation group | Response | Notes |
|---|---|---|---|---|---|
| `GET` | `/{id}` | path param `id` | — (no body) | `DTO` | Fetch **one version** by its technical id. `404` with `EM_ENTITY_NOT_FOUND_WITH_ID` when it does not exist (`400`/`EM_INVALID_ID` on SQL when the id is not numeric). |
| `GET` | `/businessKey/{businessKey}` | path param `businessKey` | — (no body) | `DTO` | Fetch the entity by its stable business key: the **current** version (null `endValidityDate`) of a historical entity, the entity itself otherwise. `404` with `EM_ENTITY_NOT_FOUND_WITH_BUSINESS_KEY` when the key is unknown. See [Identifiers and business keys](Identifiers). |
| `GET` | `/` | query params `query`, `orderBy[]`, `orderDirection[]`, `page`, `limit` | — (no body) | `List<DTO>` | Search/list with filtering, sorting and pagination. The resource builds the `FindDTO` itself from the query params, so no Bean Validation group applies. See [Querying and Filtering](Querying-and-Filtering) for the meaning of each parameter. |
| `POST` | `/find` | JSON body `FindDTO` | `FindValidator` | `List<DTO>` | Same search semantics as the `GET` variant, but with the filter/sort/pagination criteria passed as a JSON body instead of query params — useful when `query` is too large or complex for a query string. |
| `POST` | `/findAndCount` | JSON body `FindDTO` | `FindValidator` | `ResultDTO<DTO>` | Same search as `find`, but the response also carries the total matching count (`totalCount`) plus the echoed `page`/`limit`, for building paginated UIs. |
| `POST` | `/` | JSON body `DTO` | `PostValidator` | `DTO` (HTTP 201) | Create a new resource. **The body must not carry an `id`**: a non-null `id` is rejected with `400`/`EM_ENTITY_ID_MUST_BE_NULL` (`"Entity id must be null"`), because the technical id is always assigned by the library. A `businessKey` *is* accepted when the entity declares no `businessKeyFields`. Returns `201 Created` with the created representation, including the generated `id` and `businessKey`. Rejected with `409`/`EM_BUSINESS_KEY_DUPLICATED` when the business key is already taken. |
| `PUT` | `/` | JSON body `DTO` | `PutValidator` | `DTO` | Upsert **by business key**: the service resolves the open version via `findCurrentByBusinessKey(...)` on the key carried by (or derived from) the payload. Unknown key → create; found and **historical** → close that version (`endValidityDate`, taken from the payload or `now`) and insert a new open version with a fresh `id` and the same `businessKey`; found and non-historical → update in place. Null fields of the body are ignored, as in `PATCH`. |
| `PATCH` | `/` | JSON body `DTO` | `PatchValidator` | `DTO` | Partial update of **one version**, addressed by the `id` in the body: null fields are ignored, only non-null fields are applied (`id` and `businessKey` are always ignored). Because `PatchValidator` does **not** extend `Default`, only constraints explicitly declared with `groups = PatchValidator.class` are checked here. A historical entity is versioned exactly like in `PUT`; patching a version that is already closed fails with `409`/`EM_ENTITY_ALREADY_HISTORIZED_WITH_ID`, and changing one of the declared `businessKeyFields` so that the recomputed key differs fails with `409`/`EM_BUSINESS_KEY_IMMUTABLE`. |
| `PATCH` | `/businessKey/{businessKey}` | path param `businessKey` + JSON body `DTO` | `PatchValidator` | `DTO` | Partial update of **whatever version is current right now**, resolved by business key. The resource forces `dto.setBusinessKey(businessKey)` before delegating, so the path always wins over the body. A historical entity is versioned exactly as in the id-based `PATCH`; a non-historical one is updated in place. `404`/`EM_ENTITY_NOT_FOUND_WITH_BUSINESS_KEY` when the key is unknown. Unlike the id-based form, there is **no** "already closed" check to fail against — see below. |
| `DELETE` | `/{id}` | path param `id` | — (no body) | none | **Physically removes that one version**, historical entities included: it calls `service.deleteById(id)` → `repository.deleteById(id)`. No logical close, no `endValidityDate`, and the rest of the version chain stays behind. Deleting an unknown id still returns `204` (the repository's boolean result is discarded); on SQL a non-numeric id is `400`/`EM_INVALID_ID`. |
| `DELETE` | `/businessKey/{businessKey}` | path param `businessKey` | — (no body) | none | Historical entity: **logical close** — the current version gets `endValidityDate = now` and the history is kept. Non-historical entity: physical delete. `404`/`EM_ENTITY_NOT_FOUND_WITH_BUSINESS_KEY` when the key is unknown. |

### Choosing between the two patches and the two deletes

The two pairs differ in *what* they address, not in what they do to it. See [Identifiers and business keys](Identifiers) for the underlying distinction: an `id` names one version, a `businessKey` names the entity.

| | By `id` | By `businessKey` |
|---|---|---|
| `PATCH` | Targets the version you say you are editing. If that version has meanwhile been closed by someone else, you get `409`/`EM_ENTITY_ALREADY_HISTORIZED_WITH_ID` — an optimistic-concurrency check: a lost update is reported instead of silently happening. Requires you to carry the id of the version you read. | Targets whatever version is current at that instant. Convenient — the business key is the stable reference you already store — but there is no such check: a concurrent update is quietly built upon. |
| `DELETE` | Physically removes that one version, history and all consistency with it. An administrative operation. | Closes the entity: for a historical one the current version gets an `endValidityDate` and the chain is preserved; for a non-historical one the row is removed. |

Rule of thumb: patch by `id` when you did a read-then-write and want to detect a lost update; patch by `businessKey` when you simply want the change applied to the entity as it stands. For deletes, prefer the business-key form — the id form is the one that destroys history.

### Per-verb validation groups

Every endpoint that takes a body carries `@Valid @ConvertGroup(from = Default.class, to = <Group>.class)`, so the body is validated against **one** group instead of the plain `Default` group. The four marker interfaces live in `io.github.nashcrash.autorest.common.validator.groups`:

```java
public interface PostValidator extends Default {}   // POST  /
public interface PutValidator extends Default {}    // PUT   /
public interface FindValidator extends Default {}   // POST /find, POST /findAndCount
public interface PatchValidator {}                  // PATCH / -- does NOT extend Default
```

What this means in practice:

- `PostValidator`, `PutValidator` and `FindValidator` **extend `Default`**, so validating against them also runs every constraint declared without an explicit `groups` attribute. On `POST`, `PUT`, `/find` and `/findAndCount` a plain `@NotNull` still fires, plus anything declared with `groups = PostValidator.class` (resp. `PutValidator`/`FindValidator`).
- `PatchValidator` deliberately **does not extend `Default`**, so a `PATCH` runs **only** the constraints that explicitly list `PatchValidator.class` in their `groups`. Plain `@NotNull`/`@NotBlank` constraints are skipped — which is the point: a `PATCH` body carries only the fields being changed, so mandatory-field constraints must not fire on the ones that were left out.
- A constraint can list several groups, e.g. `@NotNull(groups = {PostValidator.class, PatchValidator.class})`.

So a field that is mandatory on create but optional on a partial update needs nothing special, while a rule you want enforced on `PATCH` too must name the group:

```java
public class ProductDTO extends AbstractDTO {

    @NotBlank                                                   // POST/PUT/find only: a PATCH may omit it
    private String sku;

    @Size(min = 3, groups = {Default.class, PatchValidator.class})   // checked on POST, PUT and PATCH
    private String name;
}
```

`@Size` (like every constraint) only applies to a non-null value, so on `PATCH` the rule fires for the fields actually present in the body and stays silent for the omitted ones. See [Validation](Validation) for the full group reference, more examples and the library's own constraint annotations.

The generated `*Resource` class inherits these annotated methods from `AbstractEntityRestResource`/`AbstractEntityReactiveResource` (it only adds the `@Aggregate` endpoints of its own). The generated `*Client` interface, on the other hand, is built without them: the processor deliberately drops every `jakarta.validation.*` annotation when copying the contract, so the groups are a server-side concern only and a caller going through the typed client is not validated locally — see [Reactive APIs and REST Clients](Reactive-and-Client).

If the entity is annotated with `@Aggregate` (see [Aggregate Pipelines](Aggregate-Pipelines)), the processor additionally generates `GET`/`POST` aggregation endpoints under the path configured on each `@Aggregate`, alongside the CRUD endpoints described above.

## OpenAPI / Swagger

The generated resource class is a plain JAX-RS resource carrying standard MicroProfile OpenAPI annotations (`@Operation`, `@APIResponse`) on each method. Because of this, Quarkus picks it up automatically: the generated endpoints show up in `/q/openapi` and `/q/swagger-ui` exactly like any hand-written REST resource, with no extra configuration needed by the consumer of the library.

Here is the actual OpenAPI document generated for the `Product`/`ProductDTO` example from [Getting Started](Getting-Started) (`@ResourceAPI(basePath = "/products", dto = ProductDTO.class)`, full file: [`products.swagger.yaml`](products.swagger.yaml)) — each `path` entry below corresponds one-to-one to a row in the endpoint table above:

```yaml
paths:
  /products/{id}:
    get:            # GET /{id} -> DTO
      summary: Get a resource by ID
  /products/businessKey/{businessKey}:
    get:            # GET /businessKey/{businessKey} -> DTO
      summary: "Get a resource by business key: the current version of a historical entity"
    delete:         # DELETE /businessKey/{businessKey} -> none
      summary: "Delete a resource by business key: a historical entity is closed, not removed"
  /products:
    get:            # GET / -> List<DTO>
      summary: Search resources with filtering and pagination
    post:           # POST / -> DTO (201)
      summary: Create a new resource
    put:            # PUT / -> DTO
      summary: Upsert a resource
    patch:          # PATCH / -> DTO
      summary: "Update only an existing resource, ignoring null fields"
  /products/find:
    post:           # POST /find -> List<DTO>
      summary: Search resources with filtering and pagination
  /products/findAndCount:
    post:           # POST /findAndCount -> ResultDTO<DTO>
      summary: Search resources with filtering and pagination with totalCount
```

(trimmed to the `summary` of each operation for readability — see [Getting Started](Getting-Started) for the full document, including the `ProductDTO`/`FindDTO`/`ResultDTOProductDTO` schemas referenced by these paths).

Two notes on the attached `products.swagger.yaml`, which was captured before 2.0.0 and still shows the 1.x shape: the `/products/businessKey/{businessKey}` path (with its `get` and `delete`) is new, the `delete` under `/products/{id}` is gone, and the `ProductDTO` schema now carries a `businessKey` property (`type: string`) next to `id`, because the field is declared on `AbstractDTO` — see [Identifiers and business keys](Identifiers).

## Skipping generation when a class already exists

If a class with the same fully-qualified name as one of the generated artifacts (Repository, Mapper, Service, Resource) already exists in the project, the processor skips generating it and logs `SKIPPED : Class <fullClassName> already present` instead of failing the build. This lets you hand-write and customize any part of the generated stack. See [Core Concepts](Core-Concepts) for the full generation pipeline and override mechanism, and [Controlling which classes get generated](#controlling-which-classes-get-generated) above for the complementary `generate()` attribute.

## See also

- [Core Concepts](Core-Concepts)
- [Entities and DTOs](Entities-and-DTOs)
- [Identifiers and business keys](Identifiers)
- [Querying and Filtering](Querying-and-Filtering)
- [Reactive APIs and REST Clients](Reactive-and-Client)
- [Aggregate Pipelines](Aggregate-Pipelines)

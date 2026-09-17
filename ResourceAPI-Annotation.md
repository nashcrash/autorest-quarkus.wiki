# The `@ResourceAPI` Annotation

`@ResourceAPI` is the entry point of the library. Put it on an entity class (a subclass of `AbstractEntitySQL` or `AbstractEntityMongo`, see [Entities and DTOs](Entities-and-DTOs)) and the annotation processor generates, at compile time, a full CRUD stack for that entity: Repository, Mapper, Service and a JAX-RS resource class exposing it over HTTP.

Source: `io.github.nashcrash.autorest.api.ResourceAPI`.

```java
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.SOURCE) // Active only during compilation
public @interface ResourceAPI {
    String basePath();

    Class<? extends AbstractDTO> dto();

    String[] idFields() default {};

    ClassesToGenerate generate() default @ClassesToGenerate(
            resource = true, service = true, mapper = true, repository = true, client = true
    );

    /**
     * Configure classes to generate
     */
    @interface ClassesToGenerate {
        boolean resource() default true;
        boolean service() default true;
        boolean mapper() default true;
        boolean repository() default true;
        boolean client() default true;
    }
}
```

The annotation has `RetentionPolicy.SOURCE`: it only exists for the annotation processor to read during compilation and leaves no trace in the compiled bytecode.

## Members

| Member | Type | Required | Default | Purpose |
|---|---|---|---|---|
| `basePath()` | `String` | yes | — | The JAX-RS base path for the generated resource, e.g. `"/orders"`. Used as the `@Path` value on the generated `*Resource` class; every generated endpoint is rooted under this path. |
| `dto()` | `Class<? extends AbstractDTO>` | yes | — | The Data Transfer Object used as the request/response body for every generated endpoint. See [Entities and DTOs](Entities-and-DTOs) for the `AbstractDTO` contract and how entity/DTO mapping works. |
| `idFields()` | `String[]` | no | `{}` (empty array) | Only meaningful for MongoDB entities. When set, the generated Mapper computes a deterministic hash id from the named entity fields instead of relying on a random ULID. See [Identifiers](Identifiers) for the full mechanism, encoding, and a worked example. |
| `generate()` | `ResourceAPI.ClassesToGenerate` | no | all flags `true` | Selectively disables generation of one or more layers (`resource`, `service`, `mapper`, `repository`, `client`). See [Controlling which classes get generated](#controlling-which-classes-get-generated) below. |

## Minimal usage example

```java
@ResourceAPI(basePath = "/orders", dto = OrderDTO.class, idFields = {"orderCode"})
@Entity
public class Order extends AbstractEntityMongo {
    private String orderCode;
    // ... other fields
}
```

This single annotation causes the processor to generate (in the same package, unless configured otherwise) an `OrderRepository`, `OrderMapper`, `OrderService` and `OrderResource`, wiring them together and exposing `/orders/**` as a REST API that reads/writes `OrderDTO` payloads.

## Controlling which classes get generated

By default, `@ResourceAPI` generates all five layers: Repository, Mapper, Service, Resource, and — only if `@ResourceClient` is also present — Client. The `generate()` attribute lets you turn off any subset of these, independently of each other, via the nested `ResourceAPI.ClassesToGenerate` annotation shown in the source block above.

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

The other four flags keep their default (`true`), so `OrderRepository`, `OrderMapper` and `OrderService` are still generated as usual; only `OrderResource` is skipped, leaving you free to hand-write your own `OrderResource` (or any class/shape you like) wired to the generated `OrderService`.

### How `generate` interacts with the "already exists" skip mechanism

`generate` and the "skip if a class with that name already exists" mechanism (see [Core Concepts](Core-Concepts)) are two **independent** gates. Each of the five generation steps in `AutoRestProcessor.processElement` checks both, ANDed together, e.g.:

```java
if (genericRestApiDTO.isResource() && checkExists(genericRestApiDTO, "Resource")) {
    // generate <Entity>Resource
}
```

So there are two different ways to end up without a generated class for a given layer:

- **Set `generate`'s flag to `false`** — the processor never even attempts generation for that layer, regardless of whether a same-named class exists.
- **Leave the `generate` flag at its default `true`, but hand-write a class with the expected generated name** (e.g. `OrderResource`) in the same package — the processor detects it via the existing `checkExists(...)` check and logs `SKIPPED : Class ... already present` instead of overwriting it.

In practice, `generate` is the explicit, declarative way to say "I will never want a generated X for this entity" (for example, disabling `client` when there's no `@ResourceClient` on the entity is a no-op, since `client` generation already requires `@ResourceClient` to be present — see [Reactive APIs and REST Clients](Reactive-and-Client)); the "already exists" mechanism remains the way to override one layer's *implementation* while still letting the processor generate the rest.

## Generated CRUD endpoints

The generated `*Resource` class extends `AbstractEntityRestResource<ENTITY, DTO>` (blocking) or `AbstractEntityReactiveResource<ENTITY, DTO>` (reactive — see [Reactive APIs and REST Clients](Reactive-and-Client)), which in turn implement the `RestResource<DTO>` / `ReactiveResource<DTO>` contracts. Both contracts define the same set of endpoints; the reactive one just wraps every return type in `Uni<T>`.

Blocking contract, `io.github.nashcrash.autorest.common.entity.rest.RestResource<DTO>`:

```java
public interface RestResource<DTO> {
    @GET
    @Path("/{id}")
    DTO getById(@PathParam("id") String id);

    @GET
    List<DTO> search(@QueryParam("query") String query,
                     @QueryParam("orderBy") String[] orderBy,
                     @QueryParam("orderDirection") String[] orderDirection,
                     @QueryParam("page") int page,
                     @QueryParam("limit") int limit);

    @POST
    @Path("/find")
    List<DTO> find(@Valid FindDTO dto);

    @POST
    @Path("/findAndCount")
    ResultDTO<DTO> findAndCount(@Valid FindDTO dto);

    @POST
    @ResponseStatus(201)
    DTO create(@Valid DTO dto);

    @PUT
    DTO upsert(@Valid DTO dto);

    @PATCH
    DTO patch(@Valid DTO dto);

    @DELETE
    @Path("/{id}")
    void deleteById(@PathParam("id") String id);
}
```

The reactive equivalent, `io.github.nashcrash.autorest.common.entity.reactive.ReactiveResource<DTO>`, has identical method names, parameters and HTTP-verb annotations, with every return type wrapped in `io.smallrye.mutiny.Uni<T>` (e.g. `Uni<DTO> getById(...)`, `Uni<Void> deleteById(...)`).

All paths below are relative to the entity's `basePath`:

| Verb | Path | Request | Response | Notes |
|---|---|---|---|---|
| `GET` | `/{id}` | path param `id` | `DTO` | Fetch a single resource by id. |
| `GET` | `/` | query params `query`, `orderBy[]`, `orderDirection[]`, `page`, `limit` | `List<DTO>` | Search/list with filtering, sorting and pagination. See [Querying and Filtering](Querying-and-Filtering) for the meaning of each parameter. |
| `POST` | `/find` | JSON body `FindDTO` | `List<DTO>` | Same search semantics as the `GET` variant, but with the filter/sort/pagination criteria passed as a JSON body instead of query params — useful when `query` is too large or complex for a query string. |
| `POST` | `/findAndCount` | JSON body `FindDTO` | `ResultDTO<DTO>` | Same search as `find`, but the response also carries the total matching count (`totalCount`) plus the echoed `page`/`limit`, for building paginated UIs. |
| `POST` | `/` | JSON body `DTO` | `DTO` (HTTP 201) | Create a new resource. Returns `201 Created` with the created representation. |
| `PUT` | `/` | JSON body `DTO` | `DTO` | Upsert: creates the resource if it doesn't exist, replaces it otherwise. |
| `PATCH` | `/` | JSON body `DTO` | `DTO` | Partial update: null fields in the request body are ignored, only non-null fields overwrite the existing resource. |
| `DELETE` | `/{id}` | path param `id` | none | Delete a resource by id. |

If the entity is annotated with `@Aggregate` (see [Aggregate Pipelines](Aggregate-Pipelines)), the processor additionally generates `GET`/`POST` aggregation endpoints under the path configured on each `@Aggregate`, alongside the CRUD endpoints described above.

## OpenAPI / Swagger

The generated resource class is a plain JAX-RS resource carrying standard MicroProfile OpenAPI annotations (`@Operation`, `@APIResponse`) on each method. Because of this, Quarkus picks it up automatically: the generated endpoints show up in `/q/openapi` and `/q/swagger-ui` exactly like any hand-written REST resource, with no extra configuration needed by the consumer of the library.

Here is the actual OpenAPI document generated for the `Product`/`ProductDTO` example from [Getting Started](Getting-Started) (`@ResourceAPI(basePath = "/products", dto = ProductDTO.class)`, full file: [`products.swagger.yaml`](products.swagger.yaml)) — each `path` entry below corresponds one-to-one to a row in the endpoint table above:

```yaml
paths:
  /products/{id}:
    get:            # GET /{id} -> DTO
      summary: Get a resource by ID
    delete:         # DELETE /{id} -> none
      summary: Delete a resource by ID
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

## Skipping generation when a class already exists

If a class with the same fully-qualified name as one of the generated artifacts (Repository, Mapper, Service, Resource) already exists in the project, the processor skips generating it and logs `SKIPPED : Class <fullClassName> already present` instead of failing the build. This lets you hand-write and customize any part of the generated stack. See [Core Concepts](Core-Concepts) for the full generation pipeline and override mechanism, and [Controlling which classes get generated](#controlling-which-classes-get-generated) above for the complementary `generate()` attribute.

## See also

- [Core Concepts](Core-Concepts)
- [Entities and DTOs](Entities-and-DTOs)
- [Identifiers](Identifiers)
- [Querying and Filtering](Querying-and-Filtering)
- [Reactive APIs and REST Clients](Reactive-and-Client)
- [Aggregate Pipelines](Aggregate-Pipelines)

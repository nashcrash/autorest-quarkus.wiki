# Reactive APIs and REST Clients

This page covers two independent, opt-in annotations that sit next to [`@ResourceAPI`](ResourceAPI-Annotation) on an entity: `@Reactive`, which switches the generated stack from blocking to Mutiny-reactive, and `@ResourceClient`, which additionally generates a MicroProfile REST Client interface for calling the resource from another service.

Both are declared in `io.github.nashcrash.autorest.api` and both have `RetentionPolicy.RUNTIME` (unlike `@ResourceAPI`, which is source-only), because the generated reactive base classes and the `CustomClientHeaderFactory`/`CustomClientExceptionMapper` providers need them to still be inspectable at runtime by CDI/JAX-RS.

## `@Reactive`

Source: `io.github.nashcrash.autorest.api.Reactive`.

```java
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
public @interface Reactive {
}
```

It is a pure marker annotation — no members. Put it on the same entity class that carries `@ResourceAPI`:

```java
@ResourceAPI(basePath = "/orders", dto = OrderDTO.class)
@Reactive
@Entity
public class Order extends AbstractEntityMongo {
    // ...
}
```

### What changes when it's present

Without `@Reactive`, the processor's `AutoResourceGenerator` makes the generated `OrderResource` extend `AbstractEntityRestResource<Order, OrderDTO>`, which implements `RestResource<DTO>` (blocking, plain return types) and delegates to an `AbstractEntityRestService<ENTITY, DTO>`.

With `@Reactive`, the generated `OrderResource` instead extends `AbstractEntityReactiveResource<Order, OrderDTO>`, which implements `ReactiveResource<DTO>` and delegates to an `AbstractEntityReactiveService<ENTITY, DTO>`. Every method on the contract is the same as the blocking one, but wrapped in `io.smallrye.mutiny.Uni<...>`:

```java
public interface ReactiveResource<DTO> {
    @GET
    @Path("/{id}")
    Uni<DTO> getById(@PathParam("id") String id);

    @GET
    @Path("/businessKey/{businessKey}")
    Uni<DTO> getByBusinessKey(@PathParam("businessKey") String businessKey);

    @GET
    Uni<List<DTO>> search(@QueryParam("query") String query,
                          @QueryParam("orderBy") String[] orderBy,
                          @QueryParam("orderDirection") String[] orderDirection,
                          @QueryParam("page") int page,
                          @QueryParam("limit") int limit);

    @POST
    @Path("/find")
    Uni<List<DTO>> find(@Valid FindDTO dto);

    @POST
    @Path("/findAndCount")
    Uni<ResultDTO<DTO>> findAndCount(@Valid FindDTO dto);

    @POST
    @ResponseStatus(201)
    Uni<DTO> create(@Valid DTO dto);

    @PUT
    Uni<DTO> upsert(@Valid DTO dto);

    @PATCH
    Uni<DTO> patch(@Valid DTO dto);

    @DELETE
    @Path("/businessKey/{businessKey}")
    Uni<Void> deleteByBusinessKey(@PathParam("businessKey") String businessKey);
}
```

> **Changed in 2.0.0.** The contract gained a business-key-addressed form of every operation that needs to name an entity: `getByBusinessKey`, `patchByBusinessKey` and `deleteByBusinessKey`, alongside the id-addressed `getById`, `patch` and `delete`. The two forms are not interchangeable — the id names one version (and the id-based `PATCH` fails with `409` if that version was closed meanwhile), the business key names the entity and resolves to whatever version is current; `DELETE` by id physically removes a version, `DELETE` by business key closes a historical entity keeping its history. See [`@ResourceAPI` Annotation](ResourceAPI-Annotation) for the full comparison. The blocking `RestResource<DTO>` contract mirrors all of this, minus the `Uni` wrappers.

The generated `AbstractEntityReactiveResource<ENTITY, DTO>` implementation builds `findAndCount` by running the search and the count concurrently and joining them:

```java
public Uni<ResultDTO<DTO>> findAndCount(@Valid FindDTO dto) {
    return Uni.combine().all().unis(
                    service.search(dto),
                    service.count(dto)
            ).asTuple()
            .map(tuple -> {
                ResultDTO<DTO> result = new ResultDTO<>();
                result.setElements(tuple.getItem1());
                result.setTotalCount(tuple.getItem2());
                result.setPage(dto.getPage());
                result.setLimit(dto.getLimit());
                return result;
            });
}
```

This is strictly better than the blocking version's sequential `count()` then `search()` calls: both operations run concurrently and the result is assembled only once both complete.

### Writes are chained, not combined (2.0.0)

`findAndCount` is the exception, not the rule: it combines two **reads**. Every write path in the reactive services is now built with sequential `chain(...)` instead of `Uni.combine().all()`. This matters most for historization, where `AbstractEntityReactiveMongoService`/`AbstractEntityReactiveSqlService` close the current version and insert the new one:

- the close must reach the database **before** the insert, so that at no instant two open versions share the same business key (the reactive SQL service additionally calls `repository.flush()` between the two, because Hibernate would otherwise order the `INSERT` before the `UPDATE`);
- combining the two writes would also be plain unsafe on SQL: a Hibernate Reactive session must not be used concurrently.

Earlier versions combined the two writes, which left the ordering up to the runtime. If you override a service write method, keep the same discipline: `chain` the writes, don't combine them.

If the entity also has `@Aggregate` endpoints (see [Aggregate Pipelines](Aggregate-Pipelines)), those are reactive too: the processor's `AutoResourceGenerator` wraps their `List<Dto>` / `ResultDTO<Dto>` return types in `Uni<...>` whenever `genericRestApiDTO.isReactive()` is true.

### The PATCH exception

Even in the reactive variant, the `patch` method carries `@Blocking`:

```java
@PATCH
@Blocking
@Operation(summary = "Update only an existing resource, ignoring null fields")
@APIResponse(responseCode = "200", description = "Resource updated successfully")
public Uni<DTO> patch(@Valid DTO dto) {
    return service.patch(dto);
}
```

(the annotation is `io.smallrye.common.annotation.Blocking`, Vert.x's escape hatch for marking an endpoint as blocking-safe; both contracts declare the same one. The package matters beyond this section: it is the prefix the client generator keys on to leave `@Blocking` out of the generated client — see below.)

This exists because `patch` is implemented as read-then-merge-then-write (fetch the existing entity, overlay only the non-null fields from the incoming DTO, persist the merge) — a sequence that the reactive services don't implement as a non-blocking pipeline. `@Blocking` tells Vert.x/RESTEasy Reactive to dispatch that specific method on a worker thread instead of the event-loop thread.

Operationally this means: every other endpoint on a `@Reactive` resource runs on the event loop and must never block it, but `PATCH` on that same resource is the one exception — it is safe to block there (e.g. call blocking I/O) because it already runs off the event loop, at the cost of consuming a worker-pool thread per invocation instead of being fully non-blocking.

### Effect on `@ResourceClient`

If `@ResourceClient` is also present on the entity, the generated client interface mirrors the same Uni-wrapping: every method inherited from `ReactiveResource<DTO>` returns `Uni<...>` on the client too, so the generated `*Client` stays a drop-in, type-consistent counterpart of the generated `*Resource`.

## `@ResourceClient(configKey)`

Source: `io.github.nashcrash.autorest.api.ResourceClient`.

```java
/**
 * Add ResourceClient for entity
 */
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
public @interface ResourceClient {
    /**
     * The configKey for microservice
     */
    String configKey();
}
```

Adding `@ResourceClient(configKey = "...")` next to `@ResourceAPI` tells the processor to also generate a MicroProfile REST Client interface (`<Entity>Client`) for that entity, in addition to the usual Repository/Mapper/Service/Resource stack.

> **Changed in 2.0.0.** The annotation itself is unchanged, but it is now the **only** switch for client generation: `@ResourceAPI.ClassesToGenerate` no longer has a `client()` flag. The processor decides purely on the presence of the annotation (`isResourceClient(resourceClient != null)`), so a client is generated **if and only if** the entity carries `@ResourceClient`. Projects that used to write `generate = @ClassesToGenerate(client = false)` to suppress a client must simply remove `@ResourceClient`; `generate()` now only controls `resource()`, `service()`, `mapper()` and `repository()` — see [`@ResourceAPI` Annotation](ResourceAPI-Annotation).

```java
@ResourceAPI(basePath = "/orders", dto = OrderDTO.class)
@ResourceClient(configKey = "order-service")
@Entity
public class Order extends AbstractEntityMongo {
    // ...
}
```

### `configKey`

The value of `configKey()` is passed straight into `@RegisterRestClient(configKey = ...)` on the generated interface. This is the standard MicroProfile REST Client mechanism for pointing a named client at a base URL via configuration — the consuming project (the one that will call `Order`'s owning service) must set, in its own `application.properties`:

```properties
quarkus.rest-client."order-service".url=http://order-service:8080
```

If that property is missing, client injection fails at startup with a MicroProfile REST Client configuration error.

### What the generated `<Entity>Client` interface looks like

`AutoClientGenerator` builds the client by copying every method (name, JAX-RS annotations, parameter annotations) from the entity's `RestResource<DTO>` or `ReactiveResource<DTO>` contract — whichever applies depending on `@Reactive` — substituting the generic `DTO` type parameter with the entity's concrete DTO class, and adds one method per `@Aggregate` endpoint declared on the entity (see [Aggregate Pipelines](Aggregate-Pipelines)). The result is a plain interface, not an implementation — RESTEasy Reactive's REST Client extension provides the runtime proxy.

Class-level annotations added by the generator:

```java
@Path("/orders")
@RegisterRestClient(configKey = "order-service")
@RegisterClientHeaders(CustomClientHeaderFactory.class)
@RegisterProvider(CustomClientExceptionMapper.class)
@ApplicationScoped
public interface OrderClient {
    @GET
    @Path("/{id}")
    OrderDTO getById(@PathParam("id") String id);

    @GET
    @Path("/businessKey/{businessKey}")
    OrderDTO getByBusinessKey(@PathParam("businessKey") String businessKey);

    @GET
    List<OrderDTO> search(@QueryParam("query") String query,
                          @QueryParam("orderBy") String[] orderBy,
                          @QueryParam("orderDirection") String[] orderDirection,
                          @QueryParam("page") int page,
                          @QueryParam("limit") int limit);

    // find, findAndCount, create, upsert, patch, deleteByBusinessKey ...
}
```

(with every return type additionally wrapped in `Uni<...>` if the entity is also `@Reactive` — see above.)

Since the client is a copy of the contract, it tracks it exactly: alongside the id-based operations it exposes `getByBusinessKey`, `patchByBusinessKey(String businessKey, OrderDTO dto)` and `deleteByBusinessKey`, plus `delete(String id)` for the physical removal of a single version. Note the naming: the method that deletes by id is called `delete`, not `deleteById` — the latter is the *service* method it ends up calling.

### What the client does *not* copy

The copy is filtered. `AutoClientGenerator.shouldCopyAnnotation(...)` skips three families of annotations:

| Skipped | Why |
|---|---|
| `jakarta.validation.*` | `@Valid` and `@ConvertGroup` belong to the server: the remote service validates the payload it receives. A typed client that re-ran the same constraints locally would just duplicate the rule, and drift from it the moment the service is upgraded. |
| `io.smallrye.common.annotation.*` | `@Blocking` describes how the *server* dispatches the call on its own event loop; it means nothing on a client interface. |
| `org.eclipse.microprofile.openapi.*` | `@Operation` and `@APIResponse` describe the API *of the service*. Left on a client interface they stay visible to the consumer's own OpenAPI scanner, which would publish those endpoints as if the consumer implemented them. |

So the generated method is a plain transport signature:

```java
@POST
@ResponseStatus(201)
Uni<OrderDTO> create(OrderDTO dto);
```

The practical consequence: **calling the typed client does not validate your DTO**. An invalid payload travels to the service and comes back as a `400` (mapped by `CustomClientExceptionMapper` into a `WebApplicationException`, see below). If you want to fail earlier, validate explicitly in the caller — inject a `jakarta.validation.Validator` and run it against the group you care about, or annotate your own calling method. See [Validation](Validation) for which constraints run on which verb.

### `CustomClientHeaderFactory`

Source: `io.github.nashcrash.autorest.common.client.CustomClientHeaderFactory`.

```java
@ApplicationScoped
public class CustomClientHeaderFactory implements ClientHeadersFactory {

    @Inject
    ContextBean contextBean;

    @Override
    public MultivaluedMap<String, String> update(MultivaluedMap<String, String> incomingHeaders,
                                                  MultivaluedMap<String, String> clientOutgoingHeaders) {
        Map<String, String> allContext = contextBean.getAll();
        for (Map.Entry<String, String> context : allContext.entrySet()) {
            clientOutgoingHeaders.add(context.getKey(), context.getValue());
        }
        return clientOutgoingHeaders;
    }
}
```

Registered via `@RegisterClientHeaders` on every generated client, it copies every entry captured in the request-scoped `ContextBean` (auth token, custom `x-*` headers, etc.) onto every outgoing call made through that client — with zero code required from the consumer. See [Context and Headers](Context-and-Headers) for the full mechanism of how `ContextBean` gets populated in the first place.

### `CustomClientExceptionMapper`

Source: `io.github.nashcrash.autorest.common.client.CustomClientExceptionMapper`.

```java
@Provider
public class CustomClientExceptionMapper implements ResponseExceptionMapper<RuntimeException> {

    @Override
    public RuntimeException toThrowable(Response response) {
        String msg = getBody(response);
        return new WebApplicationException(msg, response);
    }

    @Override
    public boolean handles(int status, MultivaluedMap<String, Object> headers) {
        return status >= 400;
    }

    private String getBody(Response response) {
        try {
            if (response.hasEntity()) {
                return response.readEntity(String.class);
            }
        } catch (Exception e) {
            return "Error while parsing remote response body: " + e.getMessage();
        }
        return "No response body available";
    }
}
```

Registered via `@RegisterProvider`, it intercepts any response with status `>= 400` from the downstream service and turns it into a `jakarta.ws.rs.WebApplicationException` whose message is the raw response body (or a fallback string if the body can't be read). This lets calling code catch and handle a remote failure exactly like a local one, instead of dealing with a raw `Response` or a generic client exception. See [Exception Handling and Strategy](Exception-Handling-and-Strategy) for how this fits into the library's overall exception model.

### Usage example

Inject the generated client with the standard MicroProfile REST Client qualifier and call it like a local service:

```java
@Inject
@RestClient
OrderClient orderClient;

public OrderDTO getOrder(String id) {
    return orderClient.getById(id);
}
```

(or `Uni<OrderDTO>` instead of `OrderDTO` if `Order` is also `@Reactive`). No manual header propagation, error handling, or base-URL wiring is needed beyond the `quarkus.rest-client."<configKey>".url` property — `@ResourceClient` takes care of the rest.

## See also

- [`@ResourceAPI` Annotation](ResourceAPI-Annotation)
- [Core Concepts](Core-Concepts)
- [Entities and DTOs](Entities-and-DTOs)
- [Aggregate Pipelines](Aggregate-Pipelines)
- [Context and Headers](Context-and-Headers)
- [Exception Handling and Strategy](Exception-Handling-and-Strategy)

# Exception Handling and Strategy

The library maps every uncaught exception thrown while handling a REST request into a uniform JSON error body, using a pluggable strategy mechanism. It also exposes a small, general-purpose `@Strategy` qualifier utility for building your own "pick an implementation by name" CDI lookups. Source: `io.github.nashcrash.autorest.common.exception` and `io.github.nashcrash.autorest.common.strategy`.

## Exception handling

### `CustomException`

```java
@Data
@AllArgsConstructor
@Builder(toBuilder = true)
@EqualsAndHashCode(callSuper = true)
public class CustomException extends RuntimeException {
    @Builder.Default
    private Response.Status status = Response.Status.INTERNAL_SERVER_ERROR;
    @Builder.Default
    private String message = Response.Status.INTERNAL_SERVER_ERROR.getReasonPhrase();
    private Map<String, Object> extra;

    public CustomException();
    public CustomException(Throwable cause);
    public CustomException(Response.Status status);
    public CustomException(Response.Status status, String message);
    public CustomException(Response.Status status, Throwable cause);
    public CustomException(Response.Status status, String message, Throwable cause);
}
```

`CustomException` is the library's own unchecked exception type, meant to be thrown from your business/resource code whenever you need to control the HTTP status and message returned to the client.

- `status` — a `jakarta.ws.rs.core.Response.Status`, defaults to `INTERNAL_SERVER_ERROR` (500).
- `message` — defaults to the status's reason phrase (e.g. `"Internal Server Error"`) if not set explicitly.
- `extra` — a free-form `Map<String, Object>` for structured error context (validation details, offending field names, ids, etc.) that ends up in the JSON error response.
- The no-arg constructor and `(Throwable)` constructor initialize `extra` to an empty `HashMap`. `@Builder(toBuilder = true)` also lets you clone-and-modify an existing instance (used internally by the strategies below, via `failureMessageDTO.toBuilder()...build()`).

### `FailureMessageDTO`

```java
@Data
@NoArgsConstructor
@AllArgsConstructor
@FieldNameConstants
@SuperBuilder(toBuilder = true)
@Jacksonized
public class FailureMessageDTO {
    private Instant timestamp;
    private Integer status;
    private String error;
    @Builder.Default
    private String message = "";
    private Map<String, Object> extra;
    private String path;
}
```

This is the exact JSON shape returned to clients on any error:

```json
{
  "timestamp": "2026-09-09T10:15:30Z",
  "status": 400,
  "error": "Bad Request",
  "message": "insufficient not-null fields",
  "extra": null,
  "path": "/entity"
}
```

`timestamp` is stamped when the mapper starts handling the exception; `path` is filled in last, from the request context (see below).

### `GenericExceptionMapper`

```java
@Provider
public class GenericExceptionMapper implements ExceptionMapper<Throwable> {
    @Inject ContextBean contextBean;
    @Inject Instance<ExceptionStrategy<? extends Throwable>> strategies;

    public Response toResponse(Throwable e);
}
```

This is a JAX-RS `ExceptionMapper<Throwable>` — it catches **every** exception that propagates out of a resource method. Behavior of `toResponse(e)`:

1. Builds an initial `FailureMessageDTO` with just `timestamp = Instant.now()`.
2. Iterates the CDI beans injected as `Instance<ExceptionStrategy<? extends Throwable>> strategies` (every `@ApplicationScoped`/CDI bean implementing `ExceptionStrategy` is automatically part of this `Instance`). For each strategy, it checks `strategy.getExceptionClass().isInstance(e)`; on the **first** match it calls `strategy.handle(e, failureMessageDTO)`, replaces `failureMessageDTO` with the result, and stops iterating (`break`).
3. **Fallback**: if no strategy matched, the mapper builds the response itself — `status = 500`, `error = "Internal Server Error"`, `message = e.getMessage()`. This is the behavior for any exception type that no registered `ExceptionStrategy` declares.
4. Regardless of which path was taken, `failureMessageDTO.setPath(contextBean.get("path"))` stamps the request path from `ContextBean` (see [Context and Headers](Context-and-Headers) for what `ContextBean` is and how `"path"` gets populated — not duplicated here).
5. Logs the DTO and the original exception (`log.error(...)`), then returns a `Response` with the DTO's `status` code, `MediaType.APPLICATION_JSON`, and the DTO as the entity.

### `ExceptionStrategy<T extends Throwable>`

```java
public interface ExceptionStrategy<T extends Throwable> {
    Class<T> getExceptionClass();
    FailureMessageDTO handle(T exception, FailureMessageDTO failureMessageDTO);
}
```

- `getExceptionClass()` — declares which exception type this strategy handles; `GenericExceptionMapper` uses it (via `isInstance`) to find the right strategy for a given thrown exception.
- `handle(...)` — receives the exception and the in-progress `FailureMessageDTO`, and returns a (typically `toBuilder()`-derived) populated copy.

Three built-in `@ApplicationScoped` implementations ship with the library:

| Strategy | Handles | Behavior |
|---|---|---|
| `CustomExceptionStrategy` | `CustomException` | Copies `status`, `message`, and `extra` straight from the exception onto the DTO: `.status(e.getStatus().getStatusCode()).error(e.getStatus().getReasonPhrase()).message(e.getMessage()).extra(e.getExtra())`. |
| `MongoWriteExceptionStrategy` | `com.mongodb.MongoWriteException` | Maps the Mongo driver's numeric error code to an HTTP status: `11000` (duplicate key) → `409 CONFLICT`, `40413` → `417 EXPECTATION_FAILED`, anything else → `400 BAD_REQUEST`. Sets `message` from `e.getError().getMessage()`. Guarded by `@UnlessBuildProperty(name = "quarkus.mongodb.enabled", stringValue = "false")` with the default `enableIfMissing = false`: the bean exists **only if the application sets `quarkus.mongodb.enabled=true`** (see [below](#enabling-mongowriteexceptionstrategy)). |
| `ConstraintViolationStrategy` | `jakarta.validation.ConstraintViolationException` | Always maps to `400 BAD_REQUEST`, with `message` taken directly from `e.getMessage()` (the standard Bean Validation aggregated violation message — one line per violated constraint, as produced by the Jakarta Validation provider). |

#### Enabling `MongoWriteExceptionStrategy`

`@UnlessBuildProperty` enables the bean when the build-time property does not match `stringValue`, but — since `enableIfMissing` defaults to `false` — **not** when the property is missing altogether. `quarkus.mongodb.enabled` is not a real Quarkus configuration key (Quarkus only logs an "Unrecognized configuration key" warning for it), so a Mongo application that does not set it explicitly gets no `MongoWriteExceptionStrategy`: a duplicate-key `MongoWriteException` then falls through to the generic `500 Internal Server Error` fallback instead of `409 Conflict`. Mongo-backed applications should therefore declare, in `application.properties` (it is read at build time):

```properties
quarkus.mongodb.enabled=true
```

### Request flow

```mermaid
flowchart TD
    A[Exception thrown in resource/service code] --> B[GenericExceptionMapper.toResponse]
    B --> C[Build FailureMessageDTO with timestamp]
    C --> D{Iterate Instance&lt;ExceptionStrategy&gt;<br/>strategy.getExceptionClass&#40;&#41;.isInstance&#40;e&#41;}
    D -->|match found| E[strategy.handle&#40;e, dto&#41;<br/>populates status/error/message/extra]
    D -->|no match| F[Fallback: status=500<br/>error=Internal Server Error<br/>message=e.getMessage&#40;&#41;]
    E --> G[dto.setPath&#40;contextBean.get&#40;"path"&#41;&#41;]
    F --> G
    G --> H[Log dto + original exception]
    H --> I[JSON error response to client]
```

### Adding a custom strategy

To handle your own exception type, implement `ExceptionStrategy<MyException>` as a CDI bean:

```java
@ApplicationScoped
public class MyExceptionStrategy implements ExceptionStrategy<MyException> {
    @Override
    public Class<MyException> getExceptionClass() {
        return MyException.class;
    }

    @Override
    public FailureMessageDTO handle(MyException e, FailureMessageDTO failureMessageDTO) {
        return failureMessageDTO.toBuilder()
                .status(Response.Status.UNPROCESSABLE_ENTITY.getStatusCode())
                .error(Response.Status.UNPROCESSABLE_ENTITY.getReasonPhrase())
                .message(e.getMessage())
                .build();
    }
}
```

No registration step is needed — `@ApplicationScoped` makes the bean discoverable by CDI, and `GenericExceptionMapper`'s `Instance<ExceptionStrategy<? extends Throwable>>` injection point picks up every such bean automatically at runtime.

## The `@Strategy` qualifier (general-purpose Strategy-pattern utility)

### Reference

```java
@Qualifier
@Retention(RetentionPolicy.RUNTIME)
@Target({ElementType.TYPE, ElementType.METHOD})
public @interface Strategy {
    String value();
    String group() default "";
}
```

`@Strategy` is a CDI `@Qualifier`. `value()` is a mandatory discriminator name; `group()` is an optional namespace so different families of strategies can reuse the same `value()` without colliding (e.g. `@Strategy(value = "gold", group = "pricing")` vs. `@Strategy(value = "gold", group = "loyalty")`).

```java
public class StrategyLiteral extends AnnotationLiteral<Strategy> implements Strategy {
    public StrategyLiteral(String value);
    public StrategyLiteral(String value, String group);
    public String value();
    public String group();
}
```

Since annotations can't be instantiated directly in Java, `StrategyLiteral` is an `AnnotationLiteral<Strategy>` that lets you build a `@Strategy` instance at runtime, for use with CDI's programmatic lookup API: `instance.select(new StrategyLiteral("someName"))`.

### Intended pattern

1. Multiple beans implement the same interface, each tagged with a distinct `@Strategy("nameX")` — either directly on the class, or on a `@Produces` method (that's why `@Target` includes both `TYPE` and `METHOD`).
2. A caller injects all of them at once: `@Inject Instance<MyInterface> instances;`
3. At runtime, the caller resolves the one it needs by name, with no `if/else`/`switch` dispatch: `instances.select(new StrategyLiteral("nameX")).get()`.

### Important: this is not what the exception-handling mechanism uses

`@Strategy`/`StrategyLiteral` is a reusable utility the library provides **for your own code** to implement named-strategy lookups. It is **not** used internally by `GenericExceptionMapper`. The exception-handling mechanism documented above implements the same "strategy pattern" *intent* (delegate to one of several interchangeable implementations) but with a simpler, ad-hoc mechanism: it injects `Instance<ExceptionStrategy<? extends Throwable>>` (all beans, unqualified) and picks the right one by checking `getExceptionClass().isInstance(e)` at runtime, rather than by resolving a named `@Strategy` qualifier. This works because exception strategies are naturally keyed by exception *type*, not by an arbitrary string name — there was no need for the qualifier/`StrategyLiteral` machinery.

In short:
- **Generic utility, for you to use**: `@Strategy` + `StrategyLiteral`, for any "select an implementation by name" scenario in your own project.
- **Concrete example already in the library, implemented differently**: `ExceptionStrategy` + `GenericExceptionMapper`, which selects by exception type via `isInstance(...)`, not via `@Strategy`.

### Example: selecting a pricing strategy by product type

```java
public interface PricingStrategy {
    BigDecimal computePrice(Product product);
}

@Strategy("standard")
@ApplicationScoped
public class StandardPricingStrategy implements PricingStrategy {
    public BigDecimal computePrice(Product product) { /* ... */ }
}

@Strategy("clearance")
@ApplicationScoped
public class ClearancePricingStrategy implements PricingStrategy {
    public BigDecimal computePrice(Product product) { /* ... */ }
}
```

```java
@Inject
Instance<PricingStrategy> pricingStrategies;

public BigDecimal price(Product product) {
    PricingStrategy strategy = pricingStrategies.select(new StrategyLiteral(product.getType())).get();
    return strategy.computePrice(product);
}
```

## Localized error messages: `MessagesUtils`

`io.github.nashcrash.autorest.common.util.MessagesUtils` is an `@ApplicationScoped` bean that resolves a message code against a resource bundle, in the language the caller asked for. Nothing in the library calls it — it is there for your own code, typically to build the `message` of a `CustomException`.

```java
public String getMessage(String code, List<String> params, String defaultMessage)
public Locale getLocaleFromHeader()
public Locale getLocaleFromHeader(Locale defaultLocale)
```

- `getMessage(...)` loads `ResourceBundle.getBundle("messages", locale)` — so you provide `messages.properties`, `messages_it.properties`, … on your classpath; the library ships none — looks up `code`, and formats it with `java.text.MessageFormat`. Each entry of `params` is itself resolved as a message code before being substituted, so a message can be composed of other translated fragments. If the bundle or the key is missing, `defaultMessage` is returned instead: an untranslated code degrades to your fallback rather than failing.
- `getLocaleFromHeader()` reads `Accept-Language` from the [`ContextBean`](Context-and-Headers) and resolves it with `Locale.lookup(...)` against the JVM's available locales, falling back to `Locale.getDefault()` (or to the locale you pass).

```java
@Inject
MessagesUtils messagesUtils;

throw new CustomException(Response.Status.NOT_FOUND,
        messagesUtils.getMessage("order.notFound", List.of(orderCode), "Order not found"));
```

## Kafka deserialization failures: `AbstractEntityDeserializationErrorHandler`

A malformed Kafka record normally fails the channel. `io.github.nashcrash.autorest.common.entity.messaging.AbstractEntityDeserializationErrorHandler<DTO extends AbstractDTO>` implements SmallRye's `DeserializationFailureHandler<DTO>` to turn that failure into a logged error and a `null` payload, so the consumer keeps running:

```java
public abstract class AbstractEntityDeserializationErrorHandler<DTO extends AbstractDTO>
        implements DeserializationFailureHandler<DTO> {
    public DTO decorateDeserialization(Uni<DTO> deserialization, String topic, boolean isKey,
                                       String deserializer, byte[] data, Headers headers);
}
```

On failure it logs `"Error while deserializing the object: <raw bytes>"` with the cause and recovers with `null`, waiting at most 50 ms for the deserialization to settle. Extend it for your DTO, make it a bean, and register it on the channel:

```java
@ApplicationScoped
@Identifier("order-deserialization-error-handler")
public class OrderDeserializationErrorHandler extends AbstractEntityDeserializationErrorHandler<OrderDTO> {
}
```

```properties
mp.messaging.incoming.orders.deserialization-failure-handler=order-deserialization-error-handler
```

Your consumer method must then be ready to receive `null` and skip it. Note this swallows the bad record: use it when losing a malformed message is preferable to stalling the channel, and keep the log as the audit trail.

## See also

- [Context and Headers](Context-and-Headers)
- [Validation](Validation)

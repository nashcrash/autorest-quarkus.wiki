# Context and Headers

The library propagates per-request context — auth token, username, transaction id, any other custom header — across the whole call chain: inbound HTTP request → business logic (resources/services) → any outbound call made through a generated [`@ResourceClient`](Reactive-and-Client.md) client. None of this requires manual header plumbing in consumer code: two JAX-RS filters capture the context on the way in, a `ClientHeadersFactory` replays it on the way out.

All classes below live in `io.github.nashcrash.autorest.common.context` (and `common.client` for the outbound factory).

## `ContextBean`

Source: `io.github.nashcrash.autorest.common.context.ContextBean`.

```java
@RequestScoped
@Named
public class ContextBean {
    public boolean isEmpty();
    public String get(String key);
    public void set(String key, String value);
    public String getOrDefault(String key, String defaultValue);
    public void setIfAbsent(String key, String value);
    public Map<String, String> getAll();
    public void setAll(Map<String, String> map);
}
```

It is `@RequestScoped` (one instance per request, backed by a plain `HashMap<String, String>`) and `@Named`, so it can be injected anywhere CDI reaches — a resource, a service, an exception mapper — with:

```java
@Inject
ContextBean contextBean;
```

| Method | Behavior |
|---|---|
| `isEmpty()` | `true` if no context values have been captured for this request. |
| `get(key)` | Returns the raw value for `key`, or `null` if absent. |
| `set(key, value)` | Stores/overwrites `value` under `key`. |
| `getOrDefault(key, defaultValue)` | Returns the value for `key`, or `defaultValue` (via `Objects.toString`) if absent. |
| `setIfAbsent(key, value)` | Stores `value` under `key` only if `key` isn't already set (`Map.putIfAbsent`). |
| `getAll()` | Returns the whole backing map — this is what `CustomClientHeaderFactory` iterates over to replay headers on outbound client calls. |
| `setAll(map)` | Clears the current map and replaces its contents with `map`. |

## `ContextHeader`

Source: `io.github.nashcrash.autorest.common.context.ContextHeader`.

```java
public enum ContextHeader {
    ACCEPT("Accept"),
    AUTHORIZATION("Authorization"),
    X_USERNAME("x-custom-username"),
    X_TRANSACTION_ID("x-custom-transactionId");

    String value; // getValue()

    public static ContextHeader fromString(String value); // throws IllegalArgumentException if unknown
}
```

| Enum constant | Header name (`getValue()`) | Meaning |
|---|---|---|
| `ACCEPT` | `Accept` | Standard `Accept` header, captured into context like any other. |
| `AUTHORIZATION` | `Authorization` | The bearer/basic auth credential of the inbound request. |
| `X_USERNAME` | `x-custom-username` | Custom header carrying the calling user's username — this is also the field the audit columns on `AbstractDTO`/`AbstractEntity` are populated from (see [Entities and DTOs](Entities-and-DTOs.md)). |
| `X_TRANSACTION_ID` | `x-custom-transactionId` | Custom header carrying a transaction/correlation id, for tracing a logical operation across services. |

`fromString(value)` does a case-insensitive lookup by header value and throws `IllegalArgumentException("Invalid ContextHeader: " + value)` if there is no match — `ContextFilter` relies on this to fall back to the raw header name for anything not in this enum.

## `ContextFilter`

Source: `io.github.nashcrash.autorest.common.context.ContextFilter`.

```java
@Provider
@Priority(Priorities.AUTHENTICATION)
public class ContextFilter implements ContainerRequestFilter {
    @Inject
    ContextBean contextBean;

    @Override
    public void filter(ContainerRequestContext requestContext) throws IOException;
}
```

For every inbound request, it iterates all request headers and, for each header whose lowercased name:

- starts with `"x-"`, or
- equals `"authorization"`, or
- starts with `"accept"`,

it stores the header's first value into `contextBean`, keyed by `ContextHeader.fromString(keyLowerCase).getValue()` if the header matches a known `ContextHeader` constant, or by the raw header name (`entry.getKey()`, original case) if `fromString` throws (i.e. any other `x-*` header not in the enum is still captured, just under its own name). Headers that don't match any of the three prefixes/names above are ignored entirely.

It always additionally stores, unconditionally:

```java
contextBean.set("path", requestContext.getMethod() + ":" + requestContext.getUriInfo().getPath());
```

i.e. a `"<METHOD>:<request path>"` string under the key `"path"` — this is the same `"<METHOD>:<path>"` shape that `RequiredFilter` matches its regexes against (see below), and it becomes available in `contextBean` for the rest of the request too.

## `RequiredFilter`

Source: `io.github.nashcrash.autorest.common.context.RequiredFilter`.

```java
@Provider
@Priority(Priorities.AUTHENTICATION - 100)
public class RequiredFilter implements ContainerRequestFilter {
    @ConfigProperty(name = "required.header")
    Optional<Map<String, String>> requiredHeaders;

    @ConfigProperty(name = "required.param")
    Optional<Map<String, String>> requiredParam;

    @Override
    public void filter(ContainerRequestContext requestContext) throws IOException;
}
```

This filter enforces mandatory headers/query-parameters on a per-route basis, entirely from MicroProfile Config — no code changes needed to add a new required header or parameter. Both `required.header` and `required.param` are read as **maps** via `@ConfigProperty`: each entry's **key** is the header name (or query parameter name) that must be present, and each entry's **value** is a regular expression matched against the current request's `"<METHOD>:<path>"` string.

For every configured `required.header.<name>=<regex>` entry: if `<regex>` matches `"<METHOD>:<path>"` for the current request, and the header `<name>` is either absent or blank, the filter throws:

```java
throw new CustomException(Response.Status.BAD_REQUEST, "Missing required header: " + entry.getKey());
```

Symmetrically, for every `required.param.<name>=<regex>` entry, a missing/blank query parameter `<name>` on a matching route throws:

```java
throw new CustomException(Response.Status.BAD_REQUEST, "Missing required parameter: " + entry.getKey());
```

`CustomException(Response.Status, String)` (see [Exception Handling and Strategy](Exception-Handling-and-Strategy.md)) is mapped to an HTTP response using that status and message — so a caller that omits a required header/param on a matching route gets back **400 Bad Request** with body/message exactly `"Missing required header: <name>"` or `"Missing required parameter: <name>"`.

Example `application.properties`:

```properties
required.header."x-custom-username"=POST:/orders.*
required.param.status=GET:/orders/search
```

With this configuration: any `POST` request whose path starts with `/orders` must carry a non-blank `x-custom-username` header, and `GET /orders/search` must carry a non-blank `status` query parameter — both enforced before the request reaches the resource method.

### Filter ordering

`RequiredFilter` has priority `Priorities.AUTHENTICATION - 100` (a **lower** number, which JAX-RS runs **earlier**), while `ContextFilter` has priority `Priorities.AUTHENTICATION`. So `RequiredFilter` always runs first: missing-header/param validation happens before `ContextFilter` even populates `ContextBean`. If a required header/param is missing, the request is rejected with `400` before any context is captured or any business logic runs.

## `CustomClientHeaderFactory`

Source: `io.github.nashcrash.autorest.common.client.CustomClientHeaderFactory`. When a generated [`@ResourceClient`](Reactive-and-Client.md) is used to call another service, this factory (registered via `@RegisterClientHeaders` on every generated client) injects the same `ContextBean` and copies every entry from `contextBean.getAll()` onto the outgoing request's headers — so the auth token, `x-custom-username`, `x-custom-transactionId`, and any other captured header are forwarded downstream automatically, with no extra code in the calling service. See [Reactive APIs and REST Clients](Reactive-and-Client.md) for how the generated client and its providers are wired together.

## Request-to-downstream-call flow

```mermaid
sequenceDiagram
    participant Client
    participant RequiredFilter
    participant ContextFilter
    participant ContextBean
    participant Resource as Resource / Service
    participant GenClient as Generated *Client
    participant HeaderFactory as CustomClientHeaderFactory
    participant Downstream as Downstream Service

    Client->>RequiredFilter: HTTP request
    RequiredFilter->>RequiredFilter: validate required.header / required.param\n(regex match on "METHOD:path")
    RequiredFilter-->>Client: 400 Bad Request (if missing)
    RequiredFilter->>ContextFilter: pass through (if valid)
    ContextFilter->>ContextBean: capture x-*/authorization/accept headers + "path"
    ContextFilter->>Resource: pass through
    Resource->>GenClient: call generated client method
    GenClient->>HeaderFactory: ClientHeadersFactory.update(...)
    HeaderFactory->>ContextBean: getAll()
    HeaderFactory->>Downstream: forward original headers on outbound call
```

## See also

- [Exception Handling and Strategy](Exception-Handling-and-Strategy.md)
- [Entities and DTOs](Entities-and-DTOs.md)
- [Reactive APIs and REST Clients](Reactive-and-Client.md)

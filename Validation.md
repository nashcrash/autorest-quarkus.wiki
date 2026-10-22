# Validation

The library ships a small set of Bean Validation (Jakarta Validation) additions for three recurring needs: validating a DTO **differently depending on the HTTP verb**, requiring "at least N of these fields" on a DTO, and accepting a date/time value in more than one textual format. Source: `io.github.nashcrash.autorest.common.validator`.

## Validation groups

A create and a partial update cannot be validated the same way. `POST /orders` must reject a body without `customerCode`, but `PATCH /orders` carries only the fields being changed, so the very same `@NotNull` must *not* fire. The generated endpoints handle this by validating each verb against its own Bean Validation group.

### The four groups

Source: `io.github.nashcrash.autorest.common.validator.groups`.

```java
public interface PostValidator extends Default {}
public interface PutValidator extends Default {}
public interface FindValidator extends Default {}
public interface PatchValidator {}
```

| Group | Applied to | Extends `Default` | Effect |
|---|---|---|---|
| `PostValidator` | `POST {basePath}` (create) | yes | validates the `Default` constraints **plus** those declared with `groups = PostValidator.class` |
| `PutValidator` | `PUT {basePath}` (upsert) | yes | same, for `PutValidator` |
| `FindValidator` | `POST {basePath}/find`, `POST {basePath}/findAndCount` | yes | same, for `FindValidator`, applied to the `FindDTO` body |
| `PatchValidator` | `PATCH {basePath}` | **no** | validates **only** the constraints declared with `groups = PatchValidator.class` |

The asymmetry is the whole point. Three of the groups extend `jakarta.validation.groups.Default`, so validating against them also runs every constraint that declares no `groups` at all — the usual behaviour. `PatchValidator` deliberately does not extend it, so a plain `@NotNull` is skipped on `PATCH`: a partial update is not required to carry mandatory fields. If you want a rule enforced on `PATCH` as well, you have to say so explicitly.

### How the endpoints apply them

Each generated endpoint converts the `Default` group to its own, on the request body parameter (`RestResource` / `ReactiveResource`, mirrored by `AbstractEntityRestResource` / `AbstractEntityReactiveResource`):

```java
@POST
@ResponseStatus(201)
DTO create(@Valid @ConvertGroup(from = Default.class, to = PostValidator.class) DTO dto);

@PUT
DTO upsert(@Valid @ConvertGroup(from = Default.class, to = PutValidator.class) DTO dto);

@PATCH
DTO patch(@Valid @ConvertGroup(from = Default.class, to = PatchValidator.class) DTO dto);

@POST
@Path("/find")
List<DTO> find(@Valid @ConvertGroup(from = Default.class, to = FindValidator.class) FindDTO dto);
```

`GET` and `DELETE` endpoints take no body, so no group applies to them.

### Writing constraints per group

```java
@Data
@EqualsAndHashCode(callSuper = true)
@SuperBuilder(toBuilder = true)
@NoArgsConstructor
@AllArgsConstructor
@RegisterForReflection
public class OrderDTO extends AbstractDTO {

    // Required when creating or replacing, ignored on PATCH:
    // no groups declared means the Default group, which PatchValidator does not include.
    @NotNull
    private String customerCode;

    // Checked on every write, PATCH included: the format must hold whenever the field is sent.
    @Pattern(regexp = "[A-Z]{3}", groups = {Default.class, PatchValidator.class})
    private String currency;

    // Create-only rule: a discount can be set when the order is created, never patched afterwards.
    @Null(groups = PatchValidator.class)
    @DecimalMin(value = "0.0", groups = PostValidator.class)
    private BigDecimal discount;
}
```

Two things to keep in mind when reading that example:

- `groups = {Default.class, PatchValidator.class}` is the idiom for "always validate this". Listing `Default.class` keeps the constraint active on POST/PUT/find (which convert to groups that extend `Default`), and adding `PatchValidator.class` brings it into PATCH as well.
- A constraint declared **only** with `groups = PostValidator.class` runs on create and nowhere else — not even on PUT, since `PutValidator` and `PostValidator` are unrelated interfaces.

Violations surface as a `400` built by `ConstraintViolationStrategy`; see [Exception Handling and Strategy](Exception-Handling-and-Strategy).

### Which verbs does a constraint apply to?

Everything follows from one fact — `PostValidator`, `PutValidator` and `FindValidator` extend `Default`, `PatchValidator` does not — but it is easier to read off a table. Given how you declare `groups`, the constraint runs on:

| `groups = ...` | `POST` | `PUT` | `PATCH` | `POST /find` |
|---|:---:|:---:|:---:|:---:|
| *(omitted — the `Default` group)* | ✅ | ✅ | ❌ | ✅ |
| `PostValidator.class` | ✅ | ❌ | ❌ | ❌ |
| `PutValidator.class` | ❌ | ✅ | ❌ | ❌ |
| `PatchValidator.class` | ❌ | ❌ | ✅ | ❌ |
| `{PostValidator.class, PutValidator.class}` | ✅ | ✅ | ❌ | ❌ |
| `{Default.class, PatchValidator.class}` | ✅ | ✅ | ✅ | ✅ |

### Recipe: a rule that applies on create only

This is the common case: a rule that must hold when the resource is created, but must not get in the way of later updates. Declare the constraint with `groups = PostValidator.class` and nothing else:

```java
public class OrderDTO extends AbstractDTO {

    // Mandatory when creating the order, never re-checked on PUT or PATCH.
    @NotNull(groups = PostValidator.class)
    private String channel;
}
```

The temptation is to leave the constraint bare (`@NotNull`), because "a PATCH skips it anyway". That is only half true: a bare constraint belongs to `Default`, and `PutValidator` extends `Default`, so it would still fire on `PUT` — and a `PUT` is an update. Naming `PostValidator` explicitly is what makes the rule create-only.

#### Making a field write-once

A create-only *check* often goes together with a field that must not be touched afterwards. Validation can express that too, by requiring the field to be absent on the update verbs:

```java
    // Set at creation, never changed afterwards.
    @NotNull(groups = PostValidator.class)
    @Null(groups = {PutValidator.class, PatchValidator.class})
    private String contractNumber;
```

On `POST` the field is required; on `PUT`/`PATCH` sending it at all is a `400`. One caveat on `PUT`: the usual read-modify-write loop sends back the whole DTO you just read, `contractNumber` included, and that now fails. The pattern fits `PATCH` naturally (you only send what changes); with `PUT`, either strip the field client-side or accept the rule only on `PATCH`.

Note you rarely need this for the fields the library manages itself: `id` and `businessKey` are already protected — `patchToEntity` ignores both, and a `POST` carrying an `id` is rejected (see below) — and the audit fields are overwritten from the request context on every write. See [Entities and DTOs](Entities-and-DTOs).

### Related rule: the id must be null on create

Independently of Bean Validation, all four services reject a `POST` whose body carries an `id`:

```java
if (dto.getId() != null) {
    throw new CustomException(Response.Status.BAD_REQUEST, EntityMessages.EM_ENTITY_ID_MUST_BE_NULL);
}
```

The technical id identifies one version and is always assigned by the library, so supplying it is a client error (`400`, `"Entity id must be null"`). The business key behaves differently: when `businessKeyFields` is not declared, a client-supplied `businessKey` on create *is* accepted. See [Identifiers](Identifiers).

`PUT` is deliberately more forgiving: an `id` in the body is **ignored**, not rejected. An upsert resolves the entity by business key, so the id in the payload is irrelevant — and this is what makes the usual read-modify-write loop work, where you `GET` a DTO, change a field and send the whole object back without stripping its id.

## `@CheckNotNullFields` / `@CheckNotNullFieldsSet`

### Reference

```java
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
@Documented
@Constraint(validatedBy = CheckNotNullFieldsValidator.class)
@Repeatable(CheckNotNullFieldsSet.class)
public @interface CheckNotNullFields {
    String[] value();
    long quantity() default 1;
    String message() default "insufficient not-null fields";
    Class<?>[] groups() default {};
    Class<? extends Payload>[] payload() default {};
}
```

- `value()` — the property names to check, matched **case-insensitively** against the target class's JavaBean getters (not raw field names). Must contain **at least 2 entries**.
- `quantity()` — minimum number of the listed properties that must resolve to a non-null value for the object to be valid. Defaults to `1`.
- `message()`, `groups()`, `payload()` — standard Bean Validation constraint members.

Use case: "at least one of these fields must be provided" — e.g. a contact DTO that requires either an email or a phone number, without making either field individually `@NotNull`.

### Validation logic (`CheckNotNullFieldsValidator`)

```java
public class CheckNotNullFieldsValidator implements ConstraintValidator<CheckNotNullFields, Object> {
    public void initialize(CheckNotNullFields constraintAnnotation);
    public boolean isValid(Object value, ConstraintValidatorContext context);
}
```

- `initialize(...)` throws `IllegalArgumentException("at least two properties needed to make a choice")` if `constraintAnnotation.value().length < 2`. This means a single-field `@CheckNotNullFields` is rejected at validator-initialization time (effectively as soon as the constrained object is first validated) — the annotation is only meaningful as a choice between multiple fields.
- `isValid(...)` introspects the target object with `java.beans.Introspector.getBeanInfo(value.getClass())` to get its `PropertyDescriptor[]`. For each configured property name it looks up a descriptor whose `getName()` matches **ignoring case**, invokes its read method (getter) via reflection, counts how many of the resolved values are non-null, and returns `true` if that count is `>= quantity`. If `Introspector.getBeanInfo` throws `IntrospectionException`, the object is considered invalid. A property name that doesn't resolve to any descriptor (typo, no getter) is silently skipped rather than failing the check — it simply doesn't contribute to the count.

### `@CheckNotNullFieldsSet` (repeatable container)

```java
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
@Documented
public @interface CheckNotNullFieldsSet {
    CheckNotNullFields[] value();
}
```

This is the container the Java compiler generates for `@Repeatable(CheckNotNullFieldsSet.class)`. You never write `@CheckNotNullFieldsSet` yourself — it appears automatically in bytecode when `@CheckNotNullFields` is placed more than once on the same class, and Bean Validation processes each contained `@CheckNotNullFields` as an independent constraint. It's documented here only for completeness (e.g. if you need to look it up reflectively).

### Usage examples

Single rule — at least one of `email`/`phone`:

```java
@CheckNotNullFields(value = {"email", "phone"}, quantity = 1, message = "at least one of email or phone is required")
public class ContactDTO extends AbstractDTO {
    private String email;
    private String phone;
    // ...
}
```

Two independent rules stacked on the same class (this is exactly why the annotation needs to be `@Repeatable`):

```java
@CheckNotNullFields(value = {"email", "phone"}, quantity = 1, message = "at least one of email or phone is required")
@CheckNotNullFields(value = {"billingAddress", "billingVatNumber"}, quantity = 1, message = "billing address or VAT number is required")
public class ContactDTO extends AbstractDTO {
    private String email;
    private String phone;
    private String billingAddress;
    private String billingVatNumber;
    // ...
}
```

Each `@CheckNotNullFields` occurrence is validated independently by its own `CheckNotNullFieldsValidator` instance.

## `@MultipleDateTimeFormat`

### Reference

```java
@Target({ElementType.METHOD, ElementType.FIELD, ElementType.PARAMETER})
@Retention(RetentionPolicy.RUNTIME)
@Documented
public @interface MultipleDateTimeFormat {
    String[] patterns() default {};
    String serializePattern() default "yyyy-MM-dd'T'HH:mm:ss.SSSX";
    String message() default "Invalid date format";
}
```

- `patterns()` — an ordered list of date/time patterns accepted **on input**. If left empty, it falls back to a single ISO pattern: `yyyy-MM-dd'T'HH:mm:ss.SSSX` (`MultipleDateTimeFormatParser.ISO_PATTERN`).
- `serializePattern()` — the single pattern used **on output**, when the value is written back to JSON (or converted to a string by the JAX-RS param converter). Defaults to the same ISO pattern. Input and output are therefore decoupled: a field can accept several formats and always be returned in one canonical form.
- `message()` — error message template, run through `java.text.MessageFormat.format(message, referenceDate)` when no pattern matches (so `{0}` in the message is replaced by the raw input string).

**There is only one annotation** — `@MultipleDateTimeFormat` is applied identically whether the annotated member is of type `java.util.Date` or `java.time.Instant`. There is no separate `@MultipleInstantFormat`. The "Instant" classes described below are thin adapters: they delegate to the same `MultipleDateTimeFormatParser.parseDate(...)` logic (which always produces a `java.util.Date`) and convert the result with `.toInstant()`.

### Why: multiple accepted input formats

Normally a date field is locked to one fixed pattern. `@MultipleDateTimeFormat` lets a single field/parameter accept several textual formats, trying each pattern **in the declared order** until one parses successfully; the first success wins.

### Extended pattern syntax: `@T(...)` and `@Z(...)`

A pattern string can be a plain `SimpleDateFormat` pattern (e.g. `"yyyy-MM-dd"`), optionally decorated with two markers that `MultipleDateTimeFormatParser` interprets itself:

| Marker | Syntax | Meaning |
|---|---|---|
| Fixed time | `@T(HH:mm[:ss][.SSS])` | after parsing the input, force the time of day to this value |
| Zone | `@Z(zoneId)` | parse (and format) in this zone instead of the JVM default |

```
"yyyy-MM-dd@T(23:59:59.999)@Z(Europe/Rome)"
 └─ pattern ─┘└─ fixed time ─┘└─── zone ───┘
```

`parseDate(String referenceDate, String pattern)` strips both markers from the pattern before handing what remains to `SimpleDateFormat`, then:
- if `@Z(...)` was present, sets the formatter's `TimeZone` accordingly;
- if `@T(...)` was present, takes the parsed date, moves it to the effective zone (the `@Z` one, or `ZoneId.systemDefault()`), and replaces its time of day with the declared `LocalTime`.

The typical use is a field received as a bare date that must become an instant: `"yyyy-MM-dd@T(23:59:59.999)"` turns `2026-10-14` into the last millisecond of that day, which is what you usually want for an end-of-validity date.

Patterns are tried in array order; parse failures (`ParseException`) are silently swallowed and the loop moves to the next pattern.

On the way out, `toString(...)` applies `serializePattern()` with the same `@Z(...)` support (a `@T(...)` marker there would be stripped but has no effect, since the time comes from the value itself).

### Wiring: Jackson (de)serialization + JAX-RS param conversion

The same annotation drives two independent integration points:

| Type | Jackson (JSON body) | JAX-RS (`@QueryParam`/`@PathParam`) |
|---|---|---|
| `java.util.Date` | `MultipleDateTimeSerializer` / `MultipleDateTimeDeserializer` | `MultipleDateTimeFormatParser implements ParamConverter<Date>` |
| `java.time.Instant` | `MultipleInstantSerializer` / `MultipleInstantDeserializer` | `MultipleInstantFormatParser implements ParamConverter<Instant>` |

- `MultipleDateTimeSerializer`/`Deserializer` and their Instant counterparts implement `ContextualSerializer`/`ContextualDeserializer`: in `createContextual(...)` they read the `@MultipleDateTimeFormat` annotation off the `BeanProperty` (`property.getAnnotation(MultipleDateTimeFormat.class)`) to pick up `patterns()`/`serializePattern()`/`message()` for that specific field, then return a new (de)serializer instance configured with them. The serializers use `serializePattern()`, the deserializers use `patterns()`.
- `MultipleDateTimeDeserializer.deserialize(...)` calls `MultipleDateTimeFormatParser.parseDate(p.getText(), patterns, message)`. `MultipleInstantDeserializer.deserialize(...)` calls `MultipleInstantFormatParser.parseDate(...)`, which is just `MultipleDateTimeFormatParser.parseDate(...).toInstant()`.
- For JAX-RS parameters, `MultipleDateTimeFormatProvider` (`@Provider`, implements `ParamConverterProvider`) inspects the parameter's annotations; if it finds `@MultipleDateTimeFormat`, it returns a `MultipleDateTimeFormatParser` for a `Date`-typed parameter or a `MultipleInstantFormatParser` for an `Instant`-typed parameter, both constructed with that annotation's `patterns()`/`message()`. If the annotation isn't present, `getConverter(...)` returns `null`, falling back to Quarkus' default converters.

### Failure behavior

If none of the configured patterns parse the input, `MultipleDateTimeFormatParser.parseDate(...)` throws:

```java
throw new CustomException(Response.Status.BAD_REQUEST, MessageFormat.format(message, referenceDate));
```

See [Exception Handling and Strategy](Exception-Handling-and-Strategy) for how `CustomException` is turned into a JSON error response.

### Usage example

```java
@MultipleDateTimeFormat(
        patterns = {"yyyy-MM-dd'T'HH:mm:ss.SSSX", "yyyy-MM-dd HH:mm:ss", "yyyy-MM-dd"},
        serializePattern = "yyyy-MM-dd'T'HH:mm:ss.SSSX")
private Instant eventDate;
```

Accepts `"2026-09-09T14:30:00.000Z"`, `"2026-09-09 14:30:00"` or `"2026-09-09"` as input — both as a JSON field on a DTO and as a query/path parameter of type `Instant` — and always writes the value back in the ISO form.

Forcing a time of day on a date-only input, in a specific zone:

```java
@MultipleDateTimeFormat(patterns = {"yyyy-MM-dd@T(23:59:59.999)@Z(Europe/Rome)"})
private Instant endOfValidity;
```

`"2026-10-14"` becomes `2026-10-14T23:59:59.999` Rome time.

## See also

- [Entities and DTOs](Entities-and-DTOs)
- [Exception Handling and Strategy](Exception-Handling-and-Strategy)

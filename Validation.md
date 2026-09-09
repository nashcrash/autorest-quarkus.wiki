# Validation

The library ships a small set of Bean Validation (Jakarta Validation) constraints and Jackson/JAX-RS integrations for two recurring needs: requiring "at least N of these fields" on a DTO, and accepting a date/time value in more than one textual format. Source: `io.github.nashcrash.autorest.common.validator`.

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
    String message() default "Invalid date format";
}
```

- `patterns()` — an ordered list of date/time patterns to try. If left empty, it falls back to a single ISO pattern: `yyyy-MM-dd'T'HH:mm:ss.SSSX` (`MultipleDateTimeFormatParser.ISO_PATTERN`).
- `message()` — error message template, run through `java.text.MessageFormat.format(message, referenceDate)` when no pattern matches (so `{0}` in the message is replaced by the raw input string).

**There is only one annotation** — `@MultipleDateTimeFormat` is applied identically whether the annotated member is of type `java.util.Date` or `java.time.Instant`. There is no separate `@MultipleInstantFormat`. The "Instant" classes described below are thin adapters: they delegate to the same `MultipleDateTimeFormatParser.parseDate(...)` logic (which always produces a `java.util.Date`) and convert the result with `.toInstant()`.

### Why: multiple accepted input formats

Normally a date field is locked to one fixed pattern. `@MultipleDateTimeFormat` lets a single field/parameter accept several textual formats, trying each pattern **in the declared order** until one parses successfully; the first success wins.

### Extended pattern syntax: `"@T"` separator

A pattern string can be a plain `SimpleDateFormat` pattern (e.g. `"yyyy-MM-dd"`), or it can encode a date pattern, a time pattern, and an optional zone id, separated by the literal `"@T"`:

```
"yyyy-MM-dd@THH:mm:ss@TEurope/Rome"
 └─ date part ─┘└ time part ┘└ zone id ┘
```

`MultipleDateTimeFormatParser.parseDate(...)` splits the pattern on `"@T"`:
- If there's only one part, it's parsed directly with `new SimpleDateFormat(pattern).parse(referenceDate)`.
- If there are two or three parts, the date part parses the input first (to extract the calendar day), then the time part (`HH:mm:ss` with optional milliseconds) is combined with that day using `LocalDate` + `LocalTime` + `ZonedDateTime`, resolved against the given `ZoneId` (third part) or `ZoneId.systemDefault()` if omitted.

Patterns are tried in array order; parse failures (`ParseException`) are silently swallowed and the loop moves to the next pattern.

### Wiring: Jackson (de)serialization + JAX-RS param conversion

The same annotation drives two independent integration points:

| Type | Jackson (JSON body) | JAX-RS (`@QueryParam`/`@PathParam`) |
|---|---|---|
| `java.util.Date` | `MultipleDateTimeSerializer` / `MultipleDateTimeDeserializer` | `MultipleDateTimeFormatParser implements ParamConverter<Date>` |
| `java.time.Instant` | `MultipleInstantSerializer` / `MultipleInstantDeserializer` | `MultipleInstantFormatParser implements ParamConverter<Instant>` |

- `MultipleDateTimeSerializer`/`Deserializer` and their Instant counterparts implement `ContextualSerializer`/`ContextualDeserializer`: in `createContextual(...)` they read the `@MultipleDateTimeFormat` annotation off the `BeanProperty` (`property.getAnnotation(MultipleDateTimeFormat.class)`) to pick up `patterns()`/`message()` for that specific field, then return a new (de)serializer instance configured with them.
- `MultipleDateTimeDeserializer.deserialize(...)` calls `MultipleDateTimeFormatParser.parseDate(p.getText(), patterns, message)`. `MultipleInstantDeserializer.deserialize(...)` calls `MultipleInstantFormatParser.parseDate(...)`, which is just `MultipleDateTimeFormatParser.parseDate(...).toInstant()`.
- For JAX-RS parameters, `MultipleDateTimeFormatProvider` (`@Provider`, implements `ParamConverterProvider`) inspects the parameter's annotations; if it finds `@MultipleDateTimeFormat`, it returns a `MultipleDateTimeFormatParser` for a `Date`-typed parameter or a `MultipleInstantFormatParser` for an `Instant`-typed parameter, both constructed with that annotation's `patterns()`/`message()`. If the annotation isn't present, `getConverter(...)` returns `null`, falling back to Quarkus' default converters.

### Failure behavior

If none of the configured patterns parse the input, `MultipleDateTimeFormatParser.parseDate(...)` throws:

```java
throw new CustomException(Response.Status.BAD_REQUEST, MessageFormat.format(message, referenceDate));
```

See [Exception Handling and Strategy](Exception-Handling-and-Strategy.md) for how `CustomException` is turned into a JSON error response.

### Usage example

```java
@MultipleDateTimeFormat(patterns = {"yyyy-MM-dd", "dd/MM/yyyy", "yyyy-MM-dd@THH:mm:ss"})
private Instant eventDate;
```

Accepts `"2026-09-09"`, `"09/09/2026"`, or `"2026-09-09@T14:30:00"` as valid input for `eventDate`, both as a JSON field on a DTO and as a query/path parameter of type `Instant`.

## See also

- [Entities and DTOs](Entities-and-DTOs.md)
- [Exception Handling and Strategy](Exception-Handling-and-Strategy.md)

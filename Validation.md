# Validation

Annotations are in `io.github.catcherpearce.razorserver.validation.annotations`. They are checked automatically for registered [RequestShape](RequestShape) bodies before a handler runs.

| Annotation | Accepted field values | Constraint |
| --- | --- | --- |
| `@NotNull` | Any reference value | Must not be null. |
| `@Min(int value)` | Numbers | Value must be at least the bound, inclusive. |
| `@Max(int value)` | Numbers | Value must be at most the bound, inclusive. |
| `@Size(min = ..., max = ...)` | Strings/other `CharSequence` values, collections, maps, arrays | Length or size must be within the inclusive bounds. |

`@Size` defaults to `min = 0` and `max = Integer.MAX_VALUE`. String size uses Java's `CharSequence.length()`. `@Min`, `@Max`, and `@Size` skip null values; combine them with `@NotNull` for required fields. Use wrapper types such as `Integer` when a missing numeric value needs to be detected as null.

```java
import io.github.catcherpearce.razorserver.validation.RequestShape;
import io.github.catcherpearce.razorserver.validation.annotations.*;

public record UserBody(
        @NotNull @Size(min = 2, max = 50) String name,
        @NotNull @Min(18) @Max(120) Integer age
) implements RequestShape {}
```

Annotations target fields. They also work on record components because Java propagates these field-targeted annotations to the backing fields. Validation includes inherited instance fields and skips static and synthetic fields. Nested objects are not recursively validated.

## RequestValidator

Package: `io.github.catcherpearce.razorserver.validation`

```java
new RequestValidator().validate(requestShape);
```

`public void validate(RequestShape requestShape)` returns normally when validation succeeds. It gathers constraint violations and throws `RequestValidationException` when any exist; `violations()` returns the messages as an immutable list.

A null request shape, unsupported annotation/field combinations, non-finite numeric values, and invalid size bounds throw `IllegalArgumentException`. These are not ordinary constraint violations and currently become `500` if encountered during request handling. Bounds/type checks for the optional constraints occur only for non-null values.

## RequestDeserializer

Package: `io.github.catcherpearce.razorserver.validation`

The public helper can also be called directly:

```java
RequestShape deserialize(String body, String contentType,
                         Class<? extends RequestShape> requestShape)
```

Construct it with `new RequestDeserializer()`. It returns null when the shape class is null; otherwise it applies the JSON content-type check and deserializes with Jackson. It does not validate the result—call `RequestValidator.validate` separately when using this helper directly. Application routes normally get both steps automatically.

See [Exceptions](Exceptions) for failure types.

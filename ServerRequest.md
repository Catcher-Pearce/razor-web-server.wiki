# ServerRequest

Package: `io.github.catcherpearce.razorserver.server`

`ServerRequest` is the record passed to a [Handler](Handler).

| Accessor | Type | Meaning |
| --- | --- | --- |
| `method()` | `HttpMethod` | Request method. |
| `path()` | `String` | Original request target, including any query string. |
| `pathVariables()` | `Map<String, String>` | Captured path values keyed by the route's variable names. |
| `queryParams()` | `Map<String, String>` | Decoded query keys and values. |
| `headers()` | `Map<String, String>` | Request headers with lowercase names. |
| `body()` | `Object` | Raw string body, or the deserialized object for a typed route. |
| `bodyAs(Class<T> type)` | `T` | Casts the existing body to the supplied class. |

For `GET /users/42?greeting=Hello%20Ada` matching `/users/{id}`:

```java
request.path();                       // "/users/42?greeting=Hello%20Ada"
request.pathVariables().get("id");    // "42"
request.queryParams().get("greeting"); // "Hello Ada"
request.headers().get("content-type"); // null if absent
```

## Query and path values

Query keys and values use UTF-8 form decoding: `%20` becomes a space, and `+` also becomes a space. `?flag` and `?flag=` both give an empty-string value. Missing keys return null from the map; use `getOrDefault` for a fallback.

Duplicate decoded query keys, empty keys or entries, invalid percent escapes, and queries exceeding the parser's limits produce `400` errors. Path variables are not percent-decoded.

## Request bodies

For routes without a request shape:

```java
server.post("/echo", request -> Response.text((String) request.body()));
```

For typed routes, use the same class that was registered:

```java
UserBody body = request.bodyAs(UserBody.class);
```

`bodyAs` only casts; it does not parse JSON or perform validation. An incompatible class throws `ClassCastException`, and a null class argument throws `NullPointerException`. See [RequestShape](RequestShape) for a full registration example.

## Constructing a request

The canonical record constructor is public:

```java
new ServerRequest(method, path, pathVariables, queryParams, headers, body)
```

The server normally constructs requests for you. The record does not defensively copy the supplied maps.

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
| `remoteId()` | `String` | Remote IP address of the peer directly connected to the server. |
| `clientId()` | `String` | Client IP resolved using trusted proxy configuration, or the remote IP when forwarded information is not used. |
| `body()` | `Object` | Raw string body, or the deserialized object for a typed route. |
| `bodyAs(Class<T> type)` | `T` | Casts the existing body to the supplied class. |

The current accessor names are `remoteId()` and `clientId()`, although both contain IP addresses.

For `GET /users/42?greeting=Hello%20Ada` matching `/users/{id}`:

```java
request.path();                        // "/users/42?greeting=Hello%20Ada"
request.pathVariables().get("id");     // "42"
request.queryParams().get("greeting"); // "Hello Ada"
request.headers().get("content-type"); // null if absent
```

## Remote and client IP addresses

The remote IP identifies the peer directly connected to Razor. When a reverse proxy forwards a request, this is the proxy's IP address.

The client IP defaults to the remote IP. If the remote peer belongs to a configured trusted subnet and supplies an `X-Forwarded-For` header, Razor scans the forwarded addresses from right to left. It skips trusted proxies and selects the first untrusted address. If all addresses are trusted, it selects the leftmost address.

For example:

```text
Trusted subnet: 10.0.0.0/24
Connected peer: 10.0.0.10
X-Forwarded-For: 203.0.113.25, 10.0.0.20
```

The handler receives:

```java
request.remoteId(); // "10.0.0.10"
request.clientId(); // "203.0.113.25"
```

Without proxy configuration, with an untrusted peer, or without the forwarded header, both accessors return the remote IP.

Configure trusted proxies before starting the server:

```java
server.configureProxy(List.of(
        "10.0.0.0/24",
        "2001:db8::/64"
));
```

Import `java.util.List` for this example. Both IPv4 and IPv6 subnets are supported. Trust only proxies that maintain the forwarded header correctly. Malformed forwarded addresses can currently cause request processing to fail.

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
new ServerRequest(
        method,
        path,
        pathVariables,
        queryParams,
        headers,
        remoteIp,
        clientIp,
        body
)
```

The server normally constructs requests for you. Calling the constructor directly does not resolve the client IP or validate the supplied addresses. The record does not defensively copy the supplied maps.
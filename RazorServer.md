# RazorServer

Package: `io.github.catcherpearce.razorserver.server`

`RazorServer` is the entry point for configuring and running an application.

## Create and run a server

```java
import io.github.catcherpearce.razorserver.http.Response;
import io.github.catcherpearce.razorserver.server.RazorServer;

public class Main {
    public static void main(String[] args) {
        RazorServer server = new RazorServer(3000);
        server.get("/", request -> Response.text("Hello from Razor!"));
        server.start();
    }
}
```

Visit `http://localhost:3000/` after running the class.

| Signature | Behavior |
| --- | --- |
| `RazorServer(int port)` | Creates a server for the port and registers a JVM shutdown hook. |
| `void start()` | Starts listening and blocks while the server accepts connections. |
| `void stop()` | Stops accepting connections and shuts down worker threads. |
| `void staticFiles(Path root)` | Configures the directory used for static-file fallback. |

Configure routes and static files before calling `start()`. Call `stop()` from another thread when stopping programmatically. Create a new server instance to start again after stopping; the worker executor is shut down by `stop()`.

## Register routes

Every registration method returns `void`. `path` is a route pattern, `handler` is a [Handler](Handler), and `requestShape` is a class implementing [RequestShape](RequestShape).

```java
void get(String path, Handler handler)
void post(String path, Handler handler)
void post(String path, Handler handler, Class<? extends RequestShape> requestShape)
void put(String path, Handler handler)
void put(String path, Handler handler, Class<? extends RequestShape> requestShape)
void patch(String path, Handler handler)
void patch(String path, Handler handler, Class<? extends RequestShape> requestShape)
void delete(String path, Handler handler)
```

Without a request shape, the body is a raw string. With a request shape, JSON deserialization and validation happen before the handler runs.

```java
server.get("/users/{id}", request ->
        Response.text("User " + request.pathVariables().get("id")));
server.delete("/users/{id}", request -> Response.noContent());
```

### Route patterns

Patterns start with `/`. Use `{name}` for a variable occupying one path segment, such as `/users/{id}`. `/` is valid. Empty segments, trailing slashes on other patterns, malformed variable names, and repeated variable names are rejected with `InvalidRoutePatternException`.

Literal segments take precedence over variable segments when a complete route supports the requested method. Matching can fall back to a variable route if the literal branch has no complete match for that method. Literal matching is case-sensitive, and captured path values are not percent-decoded.

The same path can support different methods. Registering the same method and normalized pattern twice throws `DuplicateRouteException`; `/users/{id}` and `/users/{name}` count as the same pattern.

A missing path produces `404`. A matching path with no matching method produces `405` with an `Allow` header.

## Static files

```java
import java.nio.file.Path;

server.staticFiles(Path.of("public"));
```

With `public/index.html` and `public/site.css`, unmatched `GET /` and `GET /site.css` can serve those files. Relative directory paths resolve from the process working directory. Registered routes take priority. Static fallback occurs on a missing route, not a method-not-allowed error.

Missing files return `404`; paths rejected by the handler's traversal checks return `403`. Currently the dispatcher passes the raw request target to static-file lookup, so query strings on static URLs are not stripped.

See [ServerRequest](ServerRequest), [Response](Response), and [Exceptions](Exceptions).

## Configuring trusted proxies

If Razor runs behind a reverse proxy, configure the IP addresses or subnets of the proxies you trust. Call `configureProxy()` before starting the server:

```java
import java.util.List;

RazorServer server = new RazorServer(3000);

server.configureProxy(List.of(
        "192.168.1.10/32",
        "10.0.0.0/24",
        "2001:db8::/64",
        "::1/128"
));

server.start();
```

Each entry must use CIDR notation:

| Example | Addresses trusted |
| --- | --- |
| `192.168.1.10/32` | One IPv4 address |
| `10.0.0.0/24` | IPv4 addresses from `10.0.0.0` through `10.0.0.255` |
| `2001:db8::/64` | An IPv6 subnet |
| `::1/128` | The IPv6 loopback address |

For a single address, append `/32` for IPv4 or `/128` for IPv6. Invalid configuration throws `ProxyConfigurationException` during setup. An empty list trusts no proxies.
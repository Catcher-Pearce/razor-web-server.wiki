# Handler

Package: `io.github.catcherpearce.razorserver.server`

`Handler` is a functional interface with one method:

```java
HttpResponse handle(ServerRequest serverRequest)
```

A handler receives a [ServerRequest](ServerRequest) and returns an [HttpResponse](HttpResponse). Lambdas can be passed directly to [RazorServer](RazorServer) route methods:

```java
import io.github.catcherpearce.razorserver.http.Response;
import io.github.catcherpearce.razorserver.server.Handler;

Handler greeting = request -> Response.text("Hello!");
server.get("/hello", greeting);
```

For typed routes, the body is deserialized and validated before the handler is called. Return a non-null response, usually using [Response](Response).

Handlers can run concurrently on server worker threads. Protect any shared mutable application state. The interface does not declare checked exceptions; handle those inside the handler. An `HttpException` thrown during handling becomes an HTTP error response with its status, while other runtime exceptions during handling become `500` responses. See [Exceptions](Exceptions).

# RequestShape

Package: `io.github.catcherpearce.razorserver.validation`

`RequestShape` is a marker interface for typed JSON request bodies. It has no methods. Implement it on a record or a class that Jackson can deserialize, then pass that class to a typed `post`, `put`, or `patch` registration.

```java
import io.github.catcherpearce.razorserver.http.Response;
import io.github.catcherpearce.razorserver.server.RazorServer;
import io.github.catcherpearce.razorserver.validation.RequestShape;
import io.github.catcherpearce.razorserver.validation.annotations.NotNull;
import io.github.catcherpearce.razorserver.validation.annotations.Size;

public class Main {
    public record UserBody(
            @NotNull @Size(min = 2, max = 50) String name
    ) implements RequestShape {}

    public static void main(String[] args) {
        RazorServer server = new RazorServer(3000);
        server.post("/users", request -> {
            UserBody body = request.bodyAs(UserBody.class);
            return Response.created(body);
        }, UserBody.class);
        server.start();
    }
}
```

Send a request with a JSON content type:

```bash
curl -i http://localhost:3000/users   -H 'Content-Type: application/json'   -d '{"name":"Ada"}'
```

Before calling the handler, Razor deserializes the body with Jackson and runs field validation. Missing or unsupported content types produce `415`. The current content-type check is a case-sensitive `startsWith("application/json")` check. JSON deserialization failures and constraint violations produce `400`.

A literal JSON `null` is rejected by the validator as an illegal argument and currently becomes `500`, so send a JSON object for a request shape.

Without the third registration argument, implementing `RequestShape` alone has no effect: the handler receives a raw string. `bodyAs` does not trigger deserialization.

See [Validation](Validation) for constraints and [ServerRequest](ServerRequest) for body access.

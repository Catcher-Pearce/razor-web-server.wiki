# Response

Package: `io.github.catcherpearce.razorserver.http`

`Response` provides static factory methods. Every method returns an [HttpResponse](HttpResponse) that a [Handler](Handler) can return to the server.

```java
import io.github.catcherpearce.razorserver.http.Response;
import java.util.Map;

// Inside route handlers:
server.get("/health", request -> Response.json(Map.of("status", "ok")));
server.get("/hello", request -> Response.text("Hello!"));
```

## JSON responses

| Method | Status |
| --- | --- |
| `ok(Object body)` | 200 |
| `json(Object body)` | 200 |
| `json(int statusCode, Object body)` | Supplied status |
| `status(int statusCode, Object body)` | Supplied status; same as `json(statusCode, body)` |
| `created(Object body)` | 201 |
| `badRequest(Object body)` | 400 |
| `unauthorized(Object body)` | 401 |
| `forbidden(Object body)` | 403 |
| `notFound(Object body)` | 404 |
| `internalServerError(Object body)` | 500 |

These methods set `Content-Type: application/json; charset=utf-8`. Bodies are serialized by Jackson when the response is written. A string becomes a JSON string, including JSON quotes; use `text` for plain text. A null JSON body serializes as `null`. Raw `byte[]` bodies bypass JSON serialization.

## Text, files, and empty responses

| Method | Behavior |
| --- | --- |
| `text(String body)` | 200 with UTF-8 plain text. |
| `text(int statusCode, String body)` | Supplied status with UTF-8 plain text. |
| `file(byte[] bytes, String contentType)` | 200 with the supplied bytes and content type. Does not read a file itself. |
| `noContent()` | 204 with no response body. |

```java
Response.text(201, "Created");
Response.file(new byte[] {1, 2, 3}, "application/octet-stream");
Response.noContent();
```

Text responses use `text/plain; charset=utf-8`; supply a non-null string. `noContent()` includes JSON content-type headers, but its body is empty on the wire.

## Headers and serialization

All factories set `Connection: close` and create a mutable header map. You can add headers before returning the response:

```java
var response = Response.created(Map.of("id", 42));
response.headers().put("Location", "/users/42");
return response;
```

Bodies and byte arrays are retained without copying. The writer calculates `Content-Length` from the serialized bytes and suppresses the body for status 204. Status codes supplied to factories are not validated; codes outside the writer's reason-phrase table currently use `Unknown` as the reason phrase.

See [HttpResponse](HttpResponse) for custom content types and response construction.

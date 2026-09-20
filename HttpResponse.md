# HttpResponse

Package: `io.github.catcherpearce.razorserver.http`

`HttpResponse` is the response record returned by a [Handler](Handler). [Response](Response) factories cover common cases; construct this record directly to control headers and content types.

```java
public record HttpResponse(int status, Map<String, String> headers, Object body)
```

Accessors are `status()`, `headers()`, and `body()`. The constructor stores values without validation or defensive copies.

## Custom response

```java
import io.github.catcherpearce.razorserver.http.HttpResponse;
import java.util.Map;

return new HttpResponse(
        200,
        Map.of("Content-Type", "text/html; charset=utf-8", "Connection", "close"),
        "<h1>Hello from Razor</h1>"
);
```

The current serializer recognizes the exact header key `Content-Type`. Its value prefixes are case-sensitive:

| Body/content type | Serialization |
| --- | --- |
| `byte[]` | Bytes pass through unchanged. Supply a non-null header map. |
| `application/json...` | Jackson JSON serialization. |
| `text/...` | UTF-8 encoding of `body.toString()`. Body must be non-null. |
| Other content types with a non-byte body | Unsupported. |

Status 204 skips body serialization. The writer replaces supplied content-length headers with the actual byte count. Connections close after the response regardless of custom headers.

## Status-only constructor

`new HttpResponse(int status)` exists and sets headers and body to null. The current writer requires a non-null header map, so this constructor alone does not produce a writable response. Use `Response.noContent()` for an empty 204 response or the full constructor with appropriate headers and body.

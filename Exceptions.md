# Exceptions

Package: `io.github.catcherpearce.razorserver.exception`

## HTTP errors

`HttpException` is an abstract subclass of `RuntimeException`. Its `statusCode()` accessor exposes the status. Subclasses can call the protected constructors `HttpException(int statusCode, String message)` and `HttpException(int statusCode, String message, Throwable cause)`.

When an `HttpException` is thrown during request parsing or dispatch, the server converts it into an HTTP error response. Other runtime exceptions in that stage produce `500`.

| Exception and public constructor | Status | Additional API |
| --- | --- | --- |
| `MalformedHttpRequestException(String message)` or `(String message, Throwable cause)` | 400 | Inherited exception message/cause. |
| `RequestBodyDeserializationException(Throwable cause)` | 400 | Inherited cause. |
| `RequestValidationException(List<String> violations)` | 400 | `violations()` returns an immutable message list. |
| `RouteNotFoundException(String path)` | 404 | Includes the path in its message. |
| `MethodNotAllowedException(HttpMethod method, String path, Set<HttpMethod> allowedMethods)` | 405 | `allowedMethods()` returns an immutable set; the server supplies an `Allow` header. |
| `UnsupportedMediaTypeException(String contentType)` | 415 | Null indicates a missing content type. |

Handlers can usually return [Response](Response) error factories directly when an application condition needs an error response.

## Route registration errors

These extend `RuntimeException` directly and are raised while configuring routes:

| Constructor | Cause |
| --- | --- |
| `InvalidRoutePatternException(String route, String reason)` | The route pattern is invalid. |
| `DuplicateRouteException(HttpMethod method, String path)` | The method and normalized path are already registered. |

Fix registration errors before starting the server. See [RazorServer](RazorServer) for pattern rules.

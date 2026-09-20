# HttpMethod

Package: `io.github.catcherpearce.razorserver.http`

`HttpMethod` is an enum containing `GET`, `POST`, `PUT`, `PATCH`, and `DELETE`.

[ServerRequest](ServerRequest)'s `method()` accessor returns this type:

```java
import io.github.catcherpearce.razorserver.http.HttpMethod;

if (request.method() == HttpMethod.POST) {
    // Handle POST-specific application logic.
}
```

Use the corresponding methods on [RazorServer](RazorServer) to register endpoints. `HEAD` and `OPTIONS` are not currently enum values or registration methods.

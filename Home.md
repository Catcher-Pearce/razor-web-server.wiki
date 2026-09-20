# Razor Web Server

Razor is a small web server and framework written from scratch in Java. The project explores what web frameworks handle behind the scenes, from accepting socket connections and parsing HTTP to matching routes and sending responses.

Applications use a simple Java API to register routes and handle requests. Razor supports named path variables, decoded query parameters, JSON request bodies, validation, JSON and text responses, and static files. Connections are handled concurrently by a bounded worker pool.

The project targets Java 25 and uses Maven for builds, Jackson for JSON, and JUnit for tests. It is a learning project under development; each connection currently handles one request and response, and persistent connections, pipelining, and chunked request-body decoding are not implemented.

## Public API documentation

| Page | Purpose |
| --- | --- |
| [RazorServer](RazorServer) | Create a server, register routes, serve static files, and manage its lifecycle. |
| [Handler](Handler) | Implement the function that handles a request. |
| [ServerRequest](ServerRequest) | Read paths, parameters, headers, and request bodies. |
| [HttpMethod](HttpMethod) | Identify a request's HTTP method. |
| [Response](Response) | Create JSON, text, file, and common status responses. |
| [HttpResponse](HttpResponse) | Construct responses with custom headers and bodies. |
| [RequestShape](RequestShape) | Define typed JSON request bodies. |
| [Validation](Validation) | Apply field constraints or validate request shapes directly. |
| [Exceptions](Exceptions) | Understand route errors and HTTP failures. |

These pages cover the APIs used to build applications with Razor. The socket engine, parser, routing tree, and serialization pipeline are implementation components; the [repository README](https://github.com/Catcher-Pearce/razor-web-server/blob/master/README.md) provides an implementation walkthrough.

[Source repository](https://github.com/Catcher-Pearce/razor-web-server)

These are the methods to extend the `HttpResponse` behavior:

```csharp
Task SendAsync(string body, CancellationToken cancellationToken = default);

Task SendAsync(string body, string mimeType, CancellationToken cancellationToken = default);

Task JsonAsync<T>(T body, CancellationToken cancellationToken = default);

HttpResponse Status(int statusCode);

HttpResponse Status(HttpStatusCode statusCode);
```

- **SendAsync**: Writes a string in the response boy. The default `mimeType` value is "text/plain". If you don't specify `cancellationToken` it uses the current `HttpContext.RequestAborted` value.
- **JsonAsync**: Writes an object serialized as json in the response body. If you don't specify `cancellationToken` it uses the current `HttpContext.RequestAborted` value.
- **Status**: Sets the response HTTP status code.
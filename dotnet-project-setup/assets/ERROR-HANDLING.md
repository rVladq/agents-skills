# Error Handling
## Result vs. Exception
- Prefer Results for intended failures callers must explicitly reason about; prefer Exceptions when execution should terminate and handling belongs at a boundary.
- Catching exceptions for routine business decisions suggests Results; repeatedly forwarding failed Results without evaluation suggests Exceptions.
- Propagation and exposure are independent; errors and exception details are private by default.

## Result Pattern
```csharp
public sealed record Message(
    string Text,                   // Internal information.
    string? PrintableText = null)  // Eligible for frontend exposure.
{
    public static Message Printable(string text) => new(text, text);
    public static Message Internal(string text) => new(text);
}

public sealed class Result<T>
{
    private readonly T? _value;

    public bool IsSuccess { get; }
    public bool IsFailure => !IsSuccess;

    // Errors on failure, warnings on success.
    public IReadOnlyList<Message> Messages { get; }

    public T Value => IsSuccess
        ? _value!
        : throw new InvalidOperationException("Result has failed.");

    private Result(bool success, T? value, Message[] messages)
    {
        IsSuccess = success;
        _value = value;
        Messages = Array.AsReadOnly(messages.ToArray());
    }

    public static Result<T> Success(T value, params Message[] messages)
        => new(true, value, messages);

    public static Result<T> Failure(params Message[] messages)
    {
        if (messages.Length == 0)
            throw new ArgumentException("Messages are required.");

        return new(false, default, messages);
    }

    public string[] GetPrintableMessages() => Messages
        .Select(m => m.PrintableText)
        .OfType<string>()
        .ToArray();
}
```

## Result Exposure
Handle Results at call sites. Consumers decide which printable messages to expose, replace or omit; ASP.NET Core endpoints also select HTTP status codes. ASP.NET Core consumer example only (no such dependencies here):

```csharp
var result = await service.CreateAsync(request);
var messages = result.GetPrintableMessages();

if (result.IsFailure)
{
    return Results.BadRequest(messages.Length > 0
        ? messages
        : ["User creation failed."]);
}

return Results.Ok(new
{
    Data = result.Value,
    Warnings = messages
});
```

## Exception Exposure
Handle unhandled exceptions at the consuming application's boundary using an explicit public-representation allowlist. Never expose stack traces, inner/serialized exceptions, `exception.ToString()` or sensitive information. ASP.NET Core consumer example only (global `IExceptionHandler` or MVC exception filter):

```csharp
// Inside the global IExceptionHandler.

if (exception is OperationCanceledException &&
    context.RequestAborted.IsCancellationRequested)
{
    return false;
}

logger.LogError(exception, "Request failed.");

var (status, messages) = exception switch
{
    // Only expose Message when guaranteed safe.
    QuotaExceededException ex =>
        (409, new[] { ex.Message }),

    ServiceUnavailableException =>
        (503, new[] { "Service unavailable." }),

    _ =>
        (500, new[] { "An unexpected error occurred." })
};

context.Response.StatusCode = status;
await context.Response.WriteAsJsonAsync(messages, ct);

return true;
```

## Exception Types
Prefer existing .NET types. Custom exceptions only to abstract infrastructure failures, enable distinct catching/recovery or selectively expose safe frontend information. Never distinguish exceptions by parsing messages.

```csharp
try
{
    await storage.UploadAsync(file, ct);
}
catch (HttpRequestException ex) when (IsStorageUnavailable(ex))
{
    throw new StorageUnavailableException("Storage unavailable.", ex);
}
```

## Exception Handling & Logging
- Catch only for a meaningful purpose; log at the handling/suppressing boundary, once. For background/detached execution without an existing handler, catch, log and rethrow unless intentional recovery/continuation; ensure task failures are observed.
- Preserve original exceptions when wrapping; rethrow with `throw;`.
- Never swallow cancellation or turn unexpected exceptions into routine Result failures.
- Keep HTTP concepts outside Application and Infrastructure.

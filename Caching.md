**Disabled by default**  

the response cache can be enabled by overriding `GetCacheKey()` which will cause subsequent calls to `ExecuteAsync()` to get the result from the cache.

_Note: Responses are cached per `CommandKey`._

To enable in a command:
```csharp
protected override string GetCacheKey()
{
    return "key";
}
```
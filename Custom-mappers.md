Custom mappers, async mappers and matchers can be created by implementing the appropriate interface: `IMapper`, `IAsyncMapper`, `IMatcher`.

```csharp
public class MyCustomMapper : IMapper{
    ...
}
```

The custom classes then should be registered in the DI container to allow injecting them into the default instance of the service, `ConfigureAll` overloads should be used.

```csharp
services.AddNeatMapper();
services.ConfigureAll<CompositeMapperOptions>(o => o.Mappers.Insert(0, new MyCustomMapper()));
```

The options which can be configured this way are the following:
- `CompositeMapperOptions`
- `CompositeMatcherOptions`
- `AsyncCompositeMapperOptions`
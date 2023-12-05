You can expand the mapper/matcher/projector by creating your own maps on the spot outside mapping classes or build custom maps with Reflection and Expressions and compile them to delegates.

```csharp
services.Configure<CustomNewAdditionalMapsOptions>(o => o.AddMap<string, int>((s, _) => s?.Length ?? 0));

...

mapper.Map<string, int>("Hello world"); // 11
```

You can add maps by configuring the following options:
- `CustomNewAdditionalMapsOptions`
- `CustomMergeAdditionalMapsOptions`
- `CustomMatchAdditionalMapsOptions`
- `CustomHierarchyMatchAdditionalMapsOptions`
- `CustomAsyncNewAdditionalMapsOptions`
- `CustomAsyncMergeAdditionalMapsOptions`
- `CustomProjectionAdditionalMapsOptions`
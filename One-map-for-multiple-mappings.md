### One map to rule them all (use one map for multiple mappings)

If you only define an `IMergeMap<TSource, TDestination>` for two given types
it can also be used when creating a new object instead of defining a separate
`INewMap<TSource, TDestination>` for the same types.

In this case a destination object will be created automatically,
so for this to work a parameterless constructor is required.

```csharp
CategoryDto? IMergeMap<Category, CategoryDto>.Map(Category? source, CategoryDto? destination, MappingContext context){
    if(source != null){
        destination ??= new CategoryDto();
        destination.Id = source.Id;
        ...
    }
    return destination;
}


// Map to an existing object
mapper.Map<Category, CategoryDto>(myCategory, myCategoryDto);

// Create a new object
var myProductDto = mapper.Map<Category, CategoryDto>(myProduct);
```

You can still create both maps for the given types if you need specific behaviour
in one case or the other.
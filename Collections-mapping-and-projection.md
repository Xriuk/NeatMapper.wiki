# Automatic collection maps

When you create a map you can also map collections of the types, even nested, automatically.
When you create an async map, the same happens for async collection maps.
The same applies to projection maps too.

```csharp
// Create a new list
var myProductDtoList = mapper.Map<IEnumerable<Product>, List<ProductDto>>(myProducts);

// Create a new list of lists
var myProductDtoList = mapper.Map<IEnumerable<IEnumerable<Product>>, List<List<ProductDto>>>(myProductss);

// Map to an existing collection
mapper.Map<IList<Category>, ICollection<CategoryDto>>(myCategories, myCategoryDtos);
```

This works with (mostly) all collections, interfaces, even read-only and custom ones (provided that they have a parameterless constructor).

The only limitation is that you <u>cannot map</u> to an existing read-only collection.

If you specify an explicit map for two collections this map will be used instead, so you will be in charge of everything.

```csharp
public class MyMaps :
    INewMap<Product, ProductDto>,
    INewMap<IEnumerable<Product>, List<ProductDto>>
{
    ProductDto? INewMap<Product, ProductDto>.Map(Product? source, MappingContext context){
        if(source == null)
            return null;
        else{
            return new ProductDto{
                Code = source.Code,
                ...
            };
        }
    }

    List<ProductDto>? INewMap<IEnumerable<Product>, List<ProductDto>>.Map(IEnumerable<Product>? source, MappingContext context){
        return source?.
          .Select(s => new ProductDto{
            ...
          })
          .ToList();
    }

    ...

    // Create a new list using your explicit map instead of automatic collection mapping
    var myProductDtoList = mapper.Map<IEnumerable<Product>, List<ProductDto>>(myProducts);
}
```

Projectors in addition to regular collection mapping also supports `IQueryable<T>`.

# Match elements in collections 

The below **does not apply** to projectors.

When merging to an existing collection, by default all the object present are removed and new ones are mapped and added (by using `INewMap<TSource, TDestination>` or `IMergeMap<TSource, TDestination>` in this order).

If you need to match elements and merge them you can implement an `IMatchMap<TSource, TDestination>` (or `IMatchMapStatic<TSource, TDestination>` if you're on .NET 7 or greater) or specify a matching method when mapping.

This way each element is matched with a corresponding element of the destination collection, if found and a `IMergeMap<TSource, TDestination>` is defined it is merged together, otherwise a new element is added to the collection using `INewMap<TSource, TDestination>`.

```csharp
public class MyMaps :
    IMergeMap<Category, CategoryDto>,
    IMatchMap<Category, CategoryDto>,
    IMergeMap<Product, ProductDto>
{
    CategoryDto? IMergeMap<Category, CategoryDto>.Map(Category? source, CategoryDto? destination, MappingContext context){
        if(source != null){
            destination ??= new CategoryDto();
            destination.Id = source.Id;
            ...
        }
        return destination;
    }

    bool IMatchMap<Category, CategoryDto>.Match(Category? source, CategoryDto? destination, MatchingContext context){
        return source?.Id == destination?.Id;
    }

    ProductDto? IMergeMap<Product, ProductDto>.Map(Product? source, ProductDto? destination, MappingContext context){
        if(source != null){
            destination ??= new ProductDto();
            destination.Code = source.Code;
            ...
        }
        return destination;
    }
}

...

// Map to an existing collection using the match map
mapper.Map<IList<Category>, ICollection<CategoryDto>>(myCategories, myCategoryDtos);

// Map to an existing collection using a custom matching method
mapper.Map(myCategories, myCategoryDtos, (source, destination, context) => source?.Code == destination?.Code);
```

You can also match whole hierarchies by creating a `IHierarchyMatchMap<TSource, TDestination>` (or `IHierarchyMatchMapStatic<TSource, TDestination>` if you're on .NET 7 or greater), this will be applied to the specified types and all types derived from them.

# Destination collection cleanup

The below **does not apply** to projectors.

Any element in the destination collection which do not have a corresponding element
in the source collection is removed by default, you can disable this
(if you need to create an add or update collection for example) via global settings
or specific for each mapping.

```csharp
// Global settings via DI
services.ConfigureAll<MergeCollectionsOptions>(o => RemoveNotMatchedDestinationElements = false);

// Single mapping override
mapper.Map<IList<Category>, ICollection<CategoryDto>>(myCategories, myCategoryDtos, new object[]{
    new MergeCollectionsMappingOptions{
        RemoveNotMatchedDestinationElements = false
    }
});
```

# Async parallelization

The below **does not apply** to projectors.

Generally, whenever possible a specific collection map should be created to handle parallel operations.
However, when this is not possible, async automatic collection maps can be parallelized to improve performance for long-running tasks.
This can be done by configuring `AsyncCollectionMappersOptions` like below or specified for individual maps.

```csharp
// Global settings via DI
services.ConfigureAll<AsyncCollectionMappersOptions>(o => MaxParallelMappings = 10);

// Single mapping override
mapper.Map<IList<Entity>, List<EntityDto>>(myEntities, new object[]{
    new AsyncCollectionMappersOptions{
        RemoveNotMatchedDestinationElements = 10
    }
});
```
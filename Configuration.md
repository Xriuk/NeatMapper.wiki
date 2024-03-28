# Options

The mappers/matchers/projectors can be configured on creation to specify global behaviour.

Some options can also be overridden during mapping, to apply some behaviour just for a single map.

## CustomMapsOptions

Options applied to mappers/matchers/projectors with user-defined mappings, which allow to specify types to scan for custom maps.

## Custom{MapType}AdditionalMapsOptions

Options which allow to specify additional user-defined mappings, to be added to maps found in types in `CustomMapsOptions`.
Various options exist for different maps:
- `CustomNewAdditionalMapsOptions`: for `INewMap`
- `CustomMergeAdditionalMapsOptions`: for `IMergeMap`
- `CustomMatchAdditionalMapsOptions`: for `IMatchMap`
- `CustomHierarchyMatchAdditionalMapsOptions`: for `IHierarchyMatchMap`
- `CustomAsyncNewAdditionalMapsOptions`: for `IAsyncNewMap`
- `CustomAsyncMergeAdditionalMapsOptions`: for `IAsyncMergeMap`
- `CustomProjectionAdditionalMapsOptions`: for `IProjectionMap`

## MergeCollectionsOptions

Options applied to automatic collections mapping.

Can be overridden during mapping with `MergeCollectionsMappingOptions`.

## AsyncCollectionMappersOptions

Options applied to automatic asynchronous collections mapping.

Can be overridden during mapping with `AsyncCollectionMappersMappingOptions`.

# Dependency Injection (DI) Configuration

When using Dependency Injection (DI), additional options can be configured to change how some mappers are created.

## Composite{MapperType}Options

Options used to define a list of mappers/matchers/projectors to use to create the final `IMapper`/`IAsyncMapper`/`IMatcher`/`IProjector`.
Various options exist for different services:
- `CompositeMapperOptions`: for `IMapper`
- `AsyncCompositeMapperOptions`: for `IAsyncMapper`
- `CompositeMatcherOptions`: for `IMatcher`
- `CompositeProjectorOptions`: for `IProjector`

# Mapping options

In addition to options which can be used to override [global options](#options), it is also possible to specify other options to change the behaviour of the mappers/maps at runtime, these can be passed directly to the `Map()`/`MapAsync()`/`Match()`/`Project()` methods, and also to their "discovery" counterparts `CanMapNew()`/`CanMapMerge()`/`CanMapAsyncNew()`/`CanMapAsyncMerge()`/`CanMatch()`/`CanProject()`.

## {MapperType}OverrideMappingOptions

Options which allow to override the service provider and mapper/matcher/projector to use for nested maps.

## MergeCollectionsMappingOptions

In addition to override global options for [MergeCollectionsOptions](#mergecollectionsoptions) allows to override the matcher used to match elements in merge collection maps.

## Nested{MapperType}Context

These are not options, but contexts created by mappers/matchers/projectors which use other mappers/matchers/projectors to perform their duties (like Composite and Collection), so that those mappers can check this information and act accordingly whether they are used as standalone or by other mappers.

## ProjectionCompilationContext

This is not an option, but a context created by mappers which use other projectors to compile projection expressions into maps (delegates), so that those projectors can check this information and act accordingly whether they are used as standalone or by other mappers.

## {CustomOptions}

Additional options can be created by the users by using custom classes and checked for in their own maps/mappers via `context.MappingOptions.GetOptions<MyOptions>()`, they can be passed along other options.

Custom option classes should be immutable.
You can check if a (async) mapper supports a (async) map for two given types by using the extension methods.

`IMapper`:

- `CanMapNew`
- `CanMapMerge`

`IAsyncMapper`:
- `CanMapAsyncNew`
- `CanMapAsyncMerge`

`IMatcher`:
- `CanMatch`

This will check and will return true if the mapper/matcher **could** potentially map the two given types (actual mapping can still fail for various reasons). It may throw in the case where it cannot verify if two types can be mapped (currently in case of some interfaces because some details depends on their runtime implementation.
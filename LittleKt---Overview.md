## LDtk
LittleKt offers full [LDtk](https://ldtk.io) parsing, loading, and rendering.

### Loading
A LDtk map can be loaded using the `resourcesVfs` file by using the `readLDtkMap()` extension.

```Kotlin
val map = resourcesVfs["ldtk/sample.ldtk"].readLDtkMap()
```


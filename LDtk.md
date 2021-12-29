LittleKt offers full [LDtk](https://ldtk.io) parsing, loading, and rendering.

# Loading
A LDtk map can be loaded using the `resourcesVfs` file by using the `readLDtkMap()` extension.

```Kotlin
val map = resourcesVfs["ldtk/sample.ldtk"].readLDtkMap()
```

# Rendering

There are multiple ways to render the LDtk map.
1. Render the entire map at once
2. Render a specific level of the map
3. Render specific layers of a level of the map.

## Render the entire map at once
If the map needs to be rendered entirely at one time, the `LDtkWorld` class offers a render method that can do just that.
```Kotlin
val batch = SpriteBatch(context)
val camera = OrthographicCamera(context.graphics.width, context.graphics.height)
batch.use(camere.viewProjection) {
    map.render(it, camera)
}
```

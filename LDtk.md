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

## Render a specific level of the map
If a specific level is needed, one can grab that by using the `levelsMap` property or the `get` operator on the `LDtkWorld` object.
```Kotlin
val level = map["MyLevelName"]
```

To render it one can simply call the `render` method on the level object.
```Kotlin
val batch = SpriteBatch(context)
val camera = OrthographicCamera(context.graphics.width, context.graphics.height)
batch.use(camere.viewProjection) {
    level.render(it, camera)
}
```

## Render specific layers of a level
One can access specific layers of a level by using the `layers` property or the `get` operator on the `LDtkLevel` object.
```Kotlin
val layer = level["MyCustomTilesLayer"]
```

As with the LDtk world and level objects, rendering the layer is done the same:
```Kotlin
val batch = SpriteBatch(context)
val camera = OrthographicCamera(context.graphics.width, context.graphics.height)
batch.use(camere.viewProjection) {
    layer.render(it, camera)
}
```

Rendering each layer separately can be advantageous due to being able to render other items of the application on top or below certain layers if needed. 

```Kotlin
val bgLayer = level["background"]
val foregroundLayer = level["foreground"]
batch.use(camere.viewProjection) {
    bgLayer.render(it, camera)
    player.render(it)
    foregroundLayer.render(it, camera)
}
```
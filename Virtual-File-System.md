**LittleKt** comes with an abstraction over reading and writing to filesystems. The class that handles this is the [Vfs](https://github.com/littlektframework/littlekt/blob/master/core/src/commonMain/kotlin/com/lehaine/littlekt/file/Vfs.kt) class. This handles reading files into bytes. The [VfsFile](https://github.com/littlektframework/littlekt/blob/master/core/src/commonMain/kotlin/com/lehaine/littlekt/file/vfs/VfsFile.kt) class compliments the `Vfs` by allowing to create correct paths easily to files/assets and also able to read those files into certain formats / objects.

## Data buffers
By default, Kotlin multiplatform projects don't offer any data buffer type objects to allow reading and writing data. This makes it hard when needing to target multiple platforms. **LittleKt** offers implementation, with the API very similar to the `Buffer` types on the `JVM`, which makes it easy to use.

* `ByteBuffer`: a buffer object for reading bytes. It is also possible to read bytes as an `Short`, `Int`, and `Float`.
* `ShortBuffer`: a buffer object for reading and writing only shorts.
* `IntBuffer`: a buffer object for reading and writing only integers.
* `FloatBuffer`: a buffer object for reading and writing only floats.

## Vfs

The `Vfs` offers a few methods for both reading files and key-value storage.

* `readBytes()`: reads a file with the given paths and returns it as a `ByteBuffer`
* `store()`: store data as with the specified key.
* `load()`: reads from the key-store storage as a `ByteBuffer`.
* `loadString()`: read from the key-store storage as a `String`.

`Vfs` also supports coroutines for reading data. The `Vfs` itself is a `CoroutineScope` which can be used to launch coroutines when reading files.

```Kotlin
fun loadData() {
    vfs.launch { // launches a coroutine within the vfs context
        val data = vfs.readBytes("my/path/to/file")
    }
}
```
LittleKt makes use of everything stemming from the [Context](https://github.com/littlektframework/littlekt/blob/master/core/src/commonMain/kotlin/com/lehaine/littlekt/Context.kt). The `Context` contains everything we need to actually create a game. It contains the instances of the `Graphics`, `Input`, `GL`, `Stats`, and others. From just the context we can access all of these instances. 

To get access to a `Context` instance we can create a [ContextListener](https://github.com/littlektframework/littlekt/blob/master/core/src/commonMain/kotlin/com/lehaine/littlekt/ContextListener.kt) which requires `Context` when constructing.  To see how we can do the check out the [[creating your first application | First application]] page.

## Context
As stated above, the context contains all the references to the actual "meat" of LittleKt. The `Context` itself is just an interface that is implemented for each target platform. Through the access we can poll for input, add input processors, access the virtual file system, load assets through resources, store data, and even determine what platform it is currently running on run.

By design, LittleKt uses [dependency injection](https://en.wikipedia.org/wiki/Dependency_injection) pattern for everything we can make use of. LittleKt avoids singletons and global states. If we want to access the context in a class then we would need to ensure we pass down the reference of the said context to the required class. This may seem awkward if you never have used it but this makes sure the follows the separation of concern, decoupling classes, code reuse, and readability. LittleKt does not make use of any dependency injection framework.

## Context Listener
When a context is built is expects a context listener in order to initialize and begin rendering. By creating a `ContextListener` and passing it into the `LittleKtApp` a new context will be intialized with the specified listener. This allows the listener to gain access to the context instance as well as the context managing the specified listener by calling its lifecycle methods.

### Lifecycle

A listener contains a few lifecycle methods:
`resume()`:  **currently not implemented. For mobile future state**
`pause()`: **currently not implemented. For mobile future state**
`render()`: called by the context. Reports the last frames delta time.
`dispose()`: called when the listener is being disposed by the context. Dispose any assets, textures, etc here.



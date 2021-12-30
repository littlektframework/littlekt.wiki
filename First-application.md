This tutorial assumes the initial project setup has already been completed. If not check out [[Initial setup]].

For this tutorial we will be using the `JVM` target for our testing. Ensure there is a `jvmMain` module already created.

# Context

The first thing when creating a new LittleKt application is to create a `Context`. The context is the gateway into everything LittleKt has to offer. Each target may take slightly different parameters when creating a new `Context` but fortunately there is a method that we can make use of to make it easy.

```Kotlin
// Under jvmMain/kotlin/my/game

fun main(args: Array<String>) {
    createLittleKtApp {
        width = 960
        height = 540
        vSync = true
        title = "My First LittleKt App"
    }.start {
        // TODO
    }
}
```
Polling refers to checking the state of an input device. It is an easy way to check and process user input and will most likely suffice for most simple games.

## Polling anything

The `Context` object provides an `Input` that can be used to poll the current state of mouse, keyboards, and gamepads. The input can be accessed by the `context.input` property. To shorten it even more, a `ContextListener` delegates to the `Context` by default and allows us to access it just by the `input` property.

### Polling mouse/touch
There are a number of methods that are provided by polling the input. 

To get the coordinates of the mouse we can do the following:

```Kotlin
val x = input.x
val y = input.y
```

Once touch input is provided, we can grab coordinates of a specific pointer / finger:

```Kotlin
val x = input.getX(Pointer.POINTER2)
val y = input.getY(Pointer.POINTER2)
```

#### Pressure
We can find the amount of pressure applied one a pointer which returns a value between `0` and `1`:

```Kotlin
val pressure = input.getPressure(Pointer.POINTER1)
```

To determine which buttons are pressed on desktop:

```Kotlin
val leftPressed = input.isTouched(Pointer.POINTER1)
val rightPressed = input.isTouched(Pointer.POINTER2)
```

### Polling Keyboard

Polling the keyboard is very simple and the `Input` class provides a bunch of util methods to make it easy.

Determine if a key is currently being pressed:

```Kotlin
val down = input.isKeyPressed(Key.S)
```

Determine if a key was just pressed within the past frame:
```Kotlin
val down = input.isKeyJustPressed(Key.S)
```

Determine if a key was just released with the past frame:
```Kotlin
val justReleased = input.isKeyJustReleased(Key.S)
```

`Input` provides a bunch more of similar methods as the ones above for determining if multiple keys are pressed, not pressed, or any of them are pressed. Check out [input](https://github.com/littlektframework/littlekt/blob/a97f8a04857006d2b74216c138c4b31156ea8433/core/src/commonMain/kotlin/com/lehaine/littlekt/input/Input.kt#L286) interface.
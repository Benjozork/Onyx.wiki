The underlying logic beneath the Onyx client is explained here.  

## Game states
Onyx handles game states using the `OnyxGame`, `GameManager` and `ScreenManager` classes.
There are currently two different states:  

## GameScreen
Manages the screen and logic while the player is playing a level.
### GameScreenManager
Static class that allows access to `GameScreen`'s various elements; all methods throw an `IllegalArgumentException` if the `ScreenManager#getCurrentScreen()` does not return `GameScreen`.

## MenuScreen
Displays the game's various menus while the player is navigating through them, and is not in a level.

## GameManager
`GameManager` is a static class that provides multiple elements (`SpriteBatches`, `ShapeRenderers` and `OrthographicCameras`) to different parts of the code.

## ScreenManager
`GameManager` is a static class that provides`Screens` to different parts of the code.

## Drawables  
`Drawable` is a central class that is extended by every class that draws something on the screen directly. It has `x / y` position vectors and hitbox management. It also takes care of position, velocity and acceleration vectors, and even sets the `angle` field depending on the velocity vector's direction.

## Entities
The `Entity` class, which extends `Drawable`, only serves for the sake of identification and filtering.
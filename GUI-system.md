Here is the documentation for the OnyxGUI system.

## UIElement
Displayed on the screen during a `MenuState`. Extends `Drawable`. Has a `dimension` vector.

## UIContainer
Contains `UIElements`. Initializes, updates and draws them.

## Action
Run by an `UIElement` whenever an action occurs. Has an `identifier` String, a `Runnable`, and an `ActionEvent`.
### ActionEvent
Enum that defines the event an `Action` must listen to.  

Values:  
    `CLICKED,`  
    `HOVERED,`  
    `VALUE_CHANGED,`  
    `DISABLED,`  
    `ENABLED`  

## TextComponent
Defines what an `UIElement` should display as text. Has a `text` String, a `FreeTypeFontParameter` and a `fontPath` String.
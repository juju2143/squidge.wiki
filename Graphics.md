This module provides graphics. Mostly a wrapper around SDL.

```js
import { Graphics } from "./gfx.so";
```

# Methods

## new Graphics(_[width, height, [title]]_)

Initializes a new graphics class.

```js
var gfx = new Graphics(1024, 768, "My new app");
```

## initialize(_[flags]_)

Initializes the video subsystem and creates a new window.

```js
gfx.initialize();
```

## addEventListener(event, callback)

Registers _callback_ when _event_ fires.

```js
function onquit(e)
{
    console.log("Bye!")
}
gfx.addEventListener("quit", onquit);
```

## on(event, callback)

Alias for `addEventListener`.

## removeEventListener(event)

Removes the callback for _event_.

## off(event)

Alias for `removeEventListener`.

## delay(ms)

Blocks for _ms_ milliseconds.

## quit()

Quits the video subsystem and closes the window.

Note: It's usually called by the garbage collector when the script quits so you don't have to call it explicitely.

## pollEvent()

Polls for pending events and fires any corresponding callback registered with `addEventListener` if there's any.

## waitEvent(_[timeout]_)

Blocks for pending events and fires any corresponding callback registered with `addEventListener` if there's any.

## update()

Updates the window.

## rgb(r, g, b, _[a]_)

## fillrect(_[x, y, w, h]_, color)

# Members

## width

Gets or sets window width.

## height

Gets or sets window height.

## title

Gets or sets window title.

# Events

## keydown

## keyup

## mousemove

## mousedown

## mouseup

## mousewheel

## quit
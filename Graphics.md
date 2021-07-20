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
## on(event, callback)

## removeEventListener(event)
## off(event)

## delay(ms)

## quit()

## pollEvent()

## waitEvent(_[timeout]_)

## update()

## rgb(r, g, b, _[a]_)

## fillrect(_[x, y, w, h]_, color)

# Members

## width

## height

## title

# Events

## keydown

## keyup

## mousemove

## mousedown

## mouseup

## mousewheel

## quit
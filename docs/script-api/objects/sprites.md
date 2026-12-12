# Sprites

Pictures made by scripts. A sprite is made from a picture: first get the picture (from a file, or made of one color), then make the sprite and put it on a camera with addObject. Pictures are handles (strings like "image#1"), not the pictures themselves. Everything made is released when the song ends.

## Pictures

## `getImageFromPath(path: string)` { #getimagefrompath }

Loads a picture of the assets folder (mods' assets too): the path is relative to assets, e.g. "images/flash.png". The same path again gives the same handle. Returns the picture's handle (nil: no such picture).

## `makeGraphic(width: number, height: number, r: number, g: number, b: number)` { #makegraphic }

Makes a picture of one color, width x height px (1 to 4096), colors 0 to 1. Returns its handle.

## `getImageSize(image: string)` { #getimagesize }

Returns two numbers: the picture's width and height in px (nil: no such picture).

## Sprites

## `createSprite(name: string, image: string, x: number, y: number, width: number, height: number)` { #createsprite }

Makes a sprite named name with the picture stretched over width x height, its top left corner at x, y. It isn't seen until it's put on a camera with addObject. The name must not be taken. Returns true if it was made.

A 1x1 picture from makeGraphic stretched by createSprite makes a rectangle of any size, e.g. a flash over the whole screen:

```lua
local white = makeGraphic(1, 1, 1, 1, 1)
createSprite("flash", white, 0, 0, screenWidth, screenHeight)
addObject("flash", "hud")
```

## `setSpriteFlipX(name: string, flip: boolean)` { #setspriteflipx }

Sets horizontal flipping for a plain Sprite. Returns true on success, false for a missing object or another object class.

## `getSpriteFlipX(name: string)` { #getspriteflipx }

Returns whether a plain Sprite is horizontally flipped, or nil for a missing object or another object class.

## `setSpriteFlipY(name: string, flip: boolean)` { #setspriteflipy }

Sets vertical flipping for a plain Sprite. Returns true on success, false for a missing object or another object class.

## `getSpriteFlipY(name: string)` { #getspriteflipy }

Returns whether a plain Sprite is vertically flipped, or nil for a missing object or another object class.

## `setSpriteScrollFactor(name: string, x: number, y: number)` { #setspritescrollfactor }

Sets how much a script-created sprite follows the camera's movement (1: all of it, 0: none). Returns false if the name is not a sprite.

## `getSpriteScrollFactorX(name: string)` { #getspritescrollfactorx }

Returns a plain Sprite's horizontal scroll factor (1 by default), or nil for a missing object or another class.

## `setSpriteScrollFactorX(name: string, x: number)` { #setspritescrollfactorx }

Sets a plain Sprite's horizontal scroll factor without changing its vertical factor. 1 follows the camera fully; 0 does not follow it. Returns true on success, false for a missing object or another class.

## `getSpriteScrollFactorY(name: string)` { #getspritescrollfactory }

Returns a plain Sprite's vertical scroll factor (1 by default), or nil for a missing object or another class.

## `setSpriteScrollFactorY(name: string, y: number)` { #setspritescrollfactory }

Sets a plain Sprite's vertical scroll factor without changing its horizontal factor. 1 follows the camera fully; 0 does not follow it. Returns true on success, false for a missing object or another class.

## Animated sprites

## `createAnimatedSprite(name: string, image: string, xmlPath: string, prefix: string, x: number [pixels], y: number [pixels], fps: number [frames/second] (optional), looped: boolean (optional))` { #createanimatedsprite }

Creates an animated sprite from an image handle returned by getImageFromPath and a Sparrow XML atlas. xmlPath is relative to assets/; prefix selects frame names ending in a number, sorted by that number. x and y are its top-left position. fps is optional (24 by default); looped is optional (false by default). The animation starts at its first frame. Add the object to a camera with addObject. Returns true on success, false if the atlas or matching frames cannot be loaded. A duplicate object name or invalid argument raises an error.

## `setSpriteAnimationPrefix(name: string, prefix: string)` { #setspriteanimationprefix }

Assigns the named object's animPrefix field. Use it for an animated object whose animation selection uses that field. It does not load another atlas or create animations. The current implementation returns nil after assignment, false when the object is missing; it does not validate prefix or the object class.

## Blending

## `setSpriteBlendMode(name: string, mode: string)` { #setspriteblendmode }

Sets blending for a plain or animated sprite. mode is "alpha", "add", "subtract", "multiply", "lighten", "darken", "screen" or "replace". Returns true on success, false for another object type or a missing object. An unsupported mode raises an error. Each sprite restores the previous graphics blend mode after drawing.

## `getSpriteBlendMode(name: string)` { #getspriteblendmode }

Returns a plain or animated sprite's blend mode ("alpha" by default), or nil for another object type or a missing object.

## Animation playback

See Objects / Animation for playObjectAnimation. createAnimatedSprite registers its selected prefix as an animation name.

## Other

Once made, a sprite is an object like any other: all the Object-Universal Functions work with it. Use destroyObject to remove it.

Video objects and playback controls are documented separately in Objects / Videos. Flip and sprite-specific scroll-factor functions accept plain Sprite objects only; use setObjectScrollFactor for animated sprites and other supported objects.

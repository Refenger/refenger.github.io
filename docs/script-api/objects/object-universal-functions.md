# Object-Universal Functions

Those are functions that work with any object of the song: characters, strums, strum rows, stage pictures, the health bar, cameras, sprites and texts made by scripts. An object is found by its name. Every function returns false or nil when there's no object with that name.

## Groups

The numeric object-value setters/getters and playObjectAnimation accept a group's name with # before it instead of a single name ("#strums", "#characters"). Numeric setters then change every object of the group, and numeric getters return the value of its first object. Other functions, including color, anchor, scroll-factor and layer functions, require an individual object name unless their entry explicitly says otherwise.

## Modifiers

Object values (position, scale, angle, alpha, color) are never set directly. Every value is made of modifiers: "base" (what the object had before any script changed it) and other modifiers added to it in the order they were made. The object's value is the base plus all of the modifiers.  
Each script has its own modifier, so scripts don't overwrite each other's changes. Leave the modifier argument out to use your script's own modifier, give a name to use (or make) another one, or give "base" to change the base itself.  
Example: the base x is 100, your script sets x to 50, another script sets x to -20. The object stands at 100 + 50 - 20 = 130.

## Position, scale, angle, alpha

## `setObjectX(name: string, x: number, modifier: string (optional))` { #setobjectx }

Sets a modifier of the object's x position (px). Returns true if there was such an object.

## `getObjectX(name: string, modifier: string (optional))` { #getobjectx }

Returns the object's x position (px): the base plus all the modifiers. With a modifier given, returns only that modifier's part.

## `setObjectY(name: string, y: number, modifier: string (optional))` { #setobjecty }

Sets a modifier of the object's y position (px). Returns true if there was such an object.

## `getObjectY(name: string, modifier: string (optional))` { #getobjecty }

Returns the object's y position (px): the base plus all the modifiers. With a modifier given, returns only that modifier's part.

## `setObjectScaleX(name: string, scaleX: number, modifier: string (optional))` { #setobjectscalex }

Sets a modifier of the object's horizontal scale. The base scale is 1, so a modifier of 0.5 makes the object 1.5 times wider. Returns true if there was such an object.

## `getObjectScaleX(name: string, modifier: string (optional))` { #getobjectscalex }

Returns the object's horizontal scale: the base plus all the modifiers. With a modifier given, returns only that modifier's part.

## `setObjectScaleY(name: string, scaleY: number, modifier: string (optional))` { #setobjectscaley }

Sets a modifier of the object's vertical scale. The base scale is 1, so a modifier of 0.5 makes the object 1.5 times taller. Returns true if there was such an object.

## `getObjectScaleY(name: string, modifier: string (optional))` { #getobjectscaley }

Returns the object's vertical scale: the base plus all the modifiers. With a modifier given, returns only that modifier's part.

## `setObjectAngle(name: string, angle: number, modifier: string (optional))` { #setobjectangle }

Sets a modifier of the object's angle (degrees, clockwise). The object turns around its anchor. Returns true if there was such an object.

## `getObjectAngle(name: string, modifier: string (optional))` { #getobjectangle }

Returns the object's angle (degrees, clockwise): the base plus all the modifiers. With a modifier given, returns only that modifier's part.

## `setObjectAlpha(name: string, alpha: number, modifier: string (optional))` { #setobjectalpha }

Sets a modifier of the object's opacity (0 invisible, 1 opaque). Returns true if there was such an object.

## `getObjectAlpha(name: string, modifier: string (optional))` { #getobjectalpha }

Returns the object's opacity (0 invisible, 1 opaque): the base plus all the modifiers. With a modifier given, returns only that modifier's part.

## Color

## `setObjectColor(name: string, r: number, g: number, b: number, modifier: string (optional))` { #setobjectcolor }

Sets a modifier of the object's color tint. Colors are 0 to 1, the base is white (1, 1, 1): the object as it is. Returns true if there was such an object.

## `getObjectColor(name: string, modifier: string (optional))` { #getobjectcolor }

Returns three numbers: the object's r, g, b tint (0 to 1). With a modifier given, returns only that modifier's part.

## Modifiers

## `getModifiers(name: string)` { #getmodifiers }

Returns a table of the names of the object's modifiers: "base" first, then the others in the order they were made.

## `removeObjectModifier(name: string, modifier: string (optional))` { #removeobjectmodifier }

Removes a modifier from the object (your script's own if none is given): its part of every value is gone. The base can't be removed. Returns true if there was such an object.

## Size and anchor

## `getObjectWidth(name: string)` { #getobjectwidth }

Returns the object's width as it's drawn: its box (a character's hitbox) times its horizontal scale.

## `getObjectHeight(name: string)` { #getobjectheight }

Returns the object's height as it's drawn: its box (a character's hitbox) times its vertical scale.

## `setObjectAnchor(name: string, anchorX: number, anchorY: number)` { #setobjectanchor }

Sets the point the object turns (and a sprite is scaled) around, 0 to 1 of its box: 0, 0 is the top left corner, 0.5, 0.5 the middle. Set directly, not through modifiers. Returns true if there was such an object.

## `getObjectAnchorX(name: string)` { #getobjectanchorx }

Returns the object's horizontal anchor (0 to 1).

## `getObjectAnchorY(name: string)` { #getobjectanchory }

Returns the object's vertical anchor (0 to 1).

## `setObjectScrollFactor(name: string, x: number, y: number)` { #setobjectscrollfactor }

Sets how much of the camera's movement the object follows: 1 moves with the stage, 0 stays in place on the screen, values between make it look farther away. Returns true if there was such an object.

## Cameras and layers

## `addObject(name: string, camera: string)` { #addobject }

Puts the object on a camera ("camGame", "hud" or "other"), over everything already there. An object on another camera is moved. Sprites and texts made by scripts aren't seen until they're added. Returns true if it could be done.

## `layerObjectUnder(name: string, other: string)` { #layerobjectunder }

Moves the object right under another object. Both must be on the same camera. Returns true if it could be done.

## `layerObjectAbove(name: string, other: string)` { #layerobjectabove }

Moves the object right over another object. Both must be on the same camera. Returns true if it could be done.

## `layerObjectFirst(name: string)` { #layerobjectfirst }

Moves the object under everything on its camera. Returns true if it could be done.

## `layerObjectLast(name: string)` { #layerobjectlast }

Moves the object over everything on its camera. Returns true if it could be done.

## `destroyObject(name: string)` { #destroyobject }

Removes the object: it's taken off its camera and its name isn't found any more. A strum row takes its strums with it. Cameras can't be destroyed. Returns true if there was such an object.

## Shaders

See Shaders for addShader, setShader and removeShader, shader discovery, and shared or per-object values.

## Names and groups

## `getObjectNames()` { #getobjectnames }

Returns a table of the names of every object of the song, sorted.

## `createObjectGroup(group: string, names: table)` { #createobjectgroup }

Makes a group (or makes it again) of objects by their names. A name in the list can be a group's (#name): all of its objects are added. Each object is added once. Returns how many objects the group has.

## `getObjectGroup(group: string)` { #getobjectgroup }

Returns a table of the names of the group's objects (the group's name with or without #).

## `getObjectGroups()` { #getobjectgroups }

Returns a table of the names of every group, sorted.

## Visibility, dimensions and drawing

## `getObjectVisible(name)` / `setObjectVisible(name, visible)` { #getobjectvisible }

Reads or sets whether the object is drawn. Hiding keeps its alpha, layer and updates intact. The setter returns true if the object exists.

## `getObjectSize(name)` / `setObjectSize(name, width, height)` { #getobjectsize }

Gets width and height in unscaled pixels. Both dimensions must be positive. On sprites and videos this changes the drawing box, and on animated characters it changes the hitbox. The setter returns false for unsupported objects.

## `getObjectClipRect(name)` / `setObjectClipRect(name, x, y, width, height)` { #getobjectcliprect }

Reads or sets a clip for a sprite, animation, video or script text. x and y are offsets from the object's position in its parent's axes. The transformed rectangle is clipped to its screen-space bounding box. Omit the rectangle to clear it. A missing clip returns nil.

## `getObjectBlendMode(name)` / `setObjectBlendMode(name, mode)` { #getobjectblendmode }

Supports sprites, animated sprites, videos and script text. Modes are alpha, add, subtract, multiply, lighten, darken, screen and replace. Default is alpha.

## Reading parallax and layers

## `getObjectScrollFactorX(name)` / `getObjectScrollFactorY(name)` { #getobjectscrollfactorx }

Returns the object's horizontal or vertical parallax multiplier. Defaults to 1.

## `getObjectParent(name)` / `getObjectLayer(name)` { #getobjectparent }

Returns the named parent or the object's 1-based position in its parent's draw order. A missing parent or layer returns nil.

## `setObjectLayer(name, index)` { #setobjectlayer }

Moves the object within its current parent. 1 is the back and an index beyond the end moves it to the front. Returns false if the object has no layer.

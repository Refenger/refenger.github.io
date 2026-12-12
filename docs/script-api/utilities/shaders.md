# Shaders

Shaders are folders of assets/shaders (a shader.frag and a data.json with its values). They're put on objects with addShader, setShader and removeShader. The functions below change the shaders' values.

## Applying shaders to objects

## `addShader(name: string, shader: string)` { #addshader }

Adds a shader (a folder of assets/shaders) to the object. A camera can have several shaders, drawn one after another; any other object has one, which is replaced. Returns true if it could be done (false also when the shaders setting turns that shader off).

## `setShader(name: string, shader: string)` { #setshader }

Sets the object's only shader: a camera's other shaders are removed. Returns true if it could be done.

## `removeShader(name: string, shader: string (optional))` { #removeshader }

Removes a shader from the object, or every shader it has if none is given. Returns true if there was such an object.

## How values work

A song has one copy of each shader it uses. Objects share that shader instance, but a value can be overridden for a named object; without an object name, the shared value is used. Values are the base plus all modifiers. Unlike the object functions, shader functions have no own modifier for each script: without a modifier name the base itself is changed.

If a shader has a iTime value, it gets the song's time in seconds every frame by itself.

A shader that the shaders setting turns off (too heavy, or shaders off) is as if it didn't exist: adding it does nothing and its values are nil.

## Functions

## `getShaders()` { #getshaders }

Returns a table of the names of every shader there is.

## `getShaderKeys(shader: string)` { #getshaderkeys }

Returns a table of the keys of the shader's values, in the order of its data.json.

## `setShaderValue(shader: string, key: string, value: number, modifier: string (optional), object: string (optional))` { #setshadervalue }

Sets a modifier of one of the shader's values (no modifier or "base": the base). A modifier that isn't there yet is made. If object is named, the value is set only for that object; otherwise it is shared. Returns true if the shader has that value.

## `getShaderValue(shader: string, key: string, modifier: string (optional), object: string (optional))` { #getshadervalue }

Returns one of the shader's values: the base plus all of its modifiers, or only the modifier given. When object is named, returns that object's effective value. Nil: no such shader or value.

## `removeShaderModifier(shader: string, modifier: string, object: string (optional))` { #removeshadermodifier }

Removes a modifier of the shader, shared or only for the named object.

The shader value events have an Object field. Enter the object's name (for example, boyfriend) to change only that object's values; leave it empty to keep the shared value.

## Rewinding

When the song is rewound, every shader's values go back to their defaults and the shaders put by events are removed. The events up to the new position set them again.

# Cameras

The cameras the song is drawn with. Everything on the stage is on camGame, the interface (strums, notes, the health bar) is on hud, and script-added overlays can go on other. A camera's position, zoom and angle are made by its camera modifiers (below), not by the object values. Cameras can have several shaders at once, drawn one after another. Cameras can't be destroyed or moved to another camera.

## Names

camGame - the stage: the characters, the stage pictures, the rating popup (unless it's set to the hud)  
hud - the interface: the strums and the notes, the health bar, the texts, the countdown  
other - a transparent overlay above hud, for script-added objects only

## Group

\#cameras - all three cameras

## Camera modifiers

A camera's x, y, zoom and angle are made by its modifiers in their order: "base" (the stage's camera), then each of the others with its operation: "add" adds its values, "mul" multiplies by them. The system modifiers are "base", "focus" (add: the camera following the characters) and "bump" (mul: the zoom bumps on the beat). Scripts can add their own.

## `getCameraModifiers(camera: string)` { #getcameramodifiers }

Returns a table of the names of the camera's modifiers, in their order.

## `addCameraModifier(camera: string, modifier: string, op: string)` { #addcameramodifier }

Adds a modifier to the camera, after the others. op is "add" or "mul". Its values start at what changes nothing (0 for add, 1 for mul). Returns true if it was added (false if the name is taken or a system one's).

## `removeCameraModifier(camera: string, modifier: string)` { #removecameramodifier }

Removes a modifier the scripts added. Returns true if it was removed.

## `setCameraModifier(camera: string, modifier: string, value: string, v: number)` { #setcameramodifier }

Sets one value of a camera modifier: value is "x", "y", "zoom" or "angle". Returns true if there was such a modifier.

## `getCameraModifier(camera: string, modifier: string, value: string)` { #getcameramodifier }

Returns one value of a camera modifier (nil: no such modifier).

## Focus and movement

## `focusCamera(camera: string, object: string, center: boolean, time: number, style: string, easeIn: boolean, easeOut: boolean)` { #focuscamera }

Turns the camera to an object, or to a camera point (its name with #: "#start"). center: true looks at the middle of the object's box, false looks at it as at a character (with its camera offset). The camera gets there over time seconds with the easing (style: an easing style, see Easing; 0 seconds: at once). Returns true if there was such an object or point.

## `setCameraBumpRhythm(camera: string, every: number, strength: number, time: number)` { #setcamerabumprhythm }

Sets the camera's bump on the beat from now on: every that many beats, the zoom bumped by strength, back over time seconds. Strength 0 turns the bumps off; called with only the camera, the chart's rhythm comes back. Returns true if it could be done.

## `setCameraFollowSpeed(camera: string, speed: number)` { #setcamerafollowspeed }

Sets how fast the camera follows its focus. Called with only the camera, the speed is the usual again. Returns true if it could be done.

## Camera points

Named places on the stage a camera can be turned to with focusCamera ("#name"). The point "start" is where the game camera is when the song starts, it's always there.

## `setCameraPoint(name: string, x: number, y: number)` { #setcamerapoint }

Makes (or moves) a camera point at x, y on the stage. Returns true if it could be done ("start" can't be changed).

## `getCameraPoint(name: string)` { #getcamerapoint }

Returns two numbers: the point's x and y (nil: no such point).

## Other

All the Object-Universal Functions work with them too.

## `getCameraFocus(camera)` { #getcamerafocus }

Returns a new array of character object names currently targeted by the camera. Includes automatic chart focus and scripted character focus. A camera point, a non-character target or no current target gives an empty array.

## `getCameraX(camera)` / `getCameraY(camera)` / `getCameraZoom(camera)` / `getCameraAngle(camera)` { #getcamerax }

Returns the camera's latest evaluated transform after its modifiers. X and Y are in pixels, zoom is a multiplier and angle is in degrees. Changes to a modifier are reflected on the next camera update.

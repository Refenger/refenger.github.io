# Character Properties

Runtime settings for an individual named stage character (dad, boyfriend, dad1, etc.). Changes affect this instance only, never its asset files or other copies. After switchCharacter, properties come from the replacement character. Object animation speed/pause functions also accept other animated objects.

## Shared rules

Each get/set pair below expands to two functions: getCharacterOffsetX(name) and setCharacterOffsetX(name, value), for example. Getters return the current value; setters return true. Missing/unsupported objects or animations return nil for getters and false for setters. Invalid argument types, non-finite numbers and invalid ranges raise an error. Names refer to individual objects, not groups. All pixels are in unscaled local units; frame indices start at 0. No getter returns internal mutable tables.

## Character

getCharacterOffsetX / setCharacterOffsetX — Horizontal placement offset; moves the instance by the difference.

getCharacterOffsetY / setCharacterOffsetY — Vertical placement offset; moves the instance by the difference.

getCharacterHitboxWidth / setCharacterHitboxWidth — Hitbox width, at least 1 pixel.

getCharacterHitboxHeight / setCharacterHitboxHeight — Hitbox height, at least 1 pixel.

getCharacterCameraX / setCharacterCameraX — Horizontal camera-focus offset.

getCharacterCameraY / setCharacterCameraY — Vertical camera-focus offset.

getCharacterZoomOnFocus / setCharacterZoomOnFocus — Positive focus-zoom multiplier.

getCharacterFlipX / setCharacterFlipX — Horizontal reflection (boolean).

getCharacterFlipY / setCharacterFlipY — Vertical reflection (boolean).

getCharacterShadowEnabled / setCharacterShadowEnabled — Floor-shadow visibility (boolean); requires stage lighting/shadows.

getCharacterShadowOffsetX / setCharacterShadowOffsetX — Horizontal floor-shadow offset.

getCharacterShadowOffsetY / setCharacterShadowOffsetY — Vertical floor-shadow offset.

getCharacterIconScaleX / setCharacterIconScaleX — Horizontal HUD icon scale, at least 0.

getCharacterIconScaleY / setCharacterIconScaleY — Vertical HUD icon scale, at least 0.

Focus-related setters refresh the automatic camera plan. Flip setters do not rewrite animation offsets; artwork is reflected by the renderer. These setters update the live instance and its runtime metadata.

## Icon

getCharacterIconColor(name) returns r, g, b in 0..1.  
setCharacterIconColor(name, r, g, b) takes three values in 0..1 and updates the HUD bar gradient.  
setCharacterIcon(name, pngPath, xmlPath) replaces the HUD icon with an asset PNG and optional XML. Paths are relative to the game's virtual filesystem (including enabled mods); absolute paths and .. are rejected. Omit xmlPath for a static icon strip. XML must have a valid idle animation or the character's configured idle role. Returns false if loading/validation fails, preserving the previous icon. Icon setters also work before the HUD is built. A disabled health bar is not recreated.

## Animations

These pairs take (name, animation) for getters and (name, animation, value) for setters. animation is the registered sheet name, including any prefix. They update this instance's sheet. The active animation retains its frame when FPS changes. Gameplay characters still play once regardless of Looped.

getCharacterAnimationFPS / setCharacterAnimationFPS — frames/second.

getCharacterAnimationLooped / setCharacterAnimationLooped — boolean.

getCharacterAnimationOffsetX / setCharacterAnimationOffsetX — pixels.

getCharacterAnimationOffsetY / setCharacterAnimationOffsetY — pixels.

getCharacterAnimationHoldFrom / setCharacterAnimationHoldFrom — 0-based.

getCharacterAnimationHoldTo / setCharacterAnimationHoldTo — 0-based.

getCharacterAnimationDirectionalOffsetX / setCharacterAnimationDirectionalOffsetX — pixels.

getCharacterAnimationDirectionalOffsetY / setCharacterAnimationDirectionalOffsetY — pixels.

FPS must be positive. HoldFrom/To are floored and clamped to the animation's frames. Directional offsets require Directional Camera to be enabled and the character to be in focus.

getCharacterAnimationNames(name) returns a new alphabetically sorted list.  
getCharacterAnimationFrameCount(name, animation) returns its frame count, including 0 for an empty animation.

## Frame offsets

getCharacterFrameOffsetX(name, animation, frame)  
getCharacterFrameOffsetY(name, animation, frame)  
setCharacterFrameOffsetX(name, animation, frame, value)  
setCharacterFrameOffsetY(name, animation, frame, value)  
Read/write XML frameX/frameY in pixels. frame must be a non-negative integer. An unavailable frame returns nil/false; it is not clamped. Shared atlas images remain unchanged for other instances.

## Playback

getObjectAnimationSpeed(name) / setObjectAnimationSpeed(name, value)  
Animation-speed multiplier, at least 0; default 1. Does not change song speed.  
getObjectAnimationPaused(name) / setObjectAnimationPaused(name, paused)  
Boolean playback pause. Keeps the current frame and does not stop song audio. Explicit frame seeking remains available while paused.

See Animation for current-animation queries, frame seeking and end callbacks. Existing Object-Universal Functions control position, scale, angle and alpha.

## `getCharacterAnimationHoldLooped(name, animation)` / `setCharacterAnimationHoldLooped(name, animation, looped)` { #getcharacteranimationholdlooped }

Reads or changes the character animation's hold-loop flag. Default is true. When false, a held sustain stops advancing at HoldTo and can continue after release.

## `getCharacterHoldFrame(name)` { #getcharacterholdframe }

Returns the 0-based displayed frame while the character is singing a currently held sustain, or nil otherwise.

## `isObjectAnimationComplete(name)` { #isobjectanimationcomplete }

Returns true after the current non-looping animation has displayed its last frame for its full duration, false while it is still playing or looping, or nil for an unsupported object.

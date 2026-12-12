# Animation

Animation controls for named scene objects. See Sprites for creating animated sprites and selecting their atlas prefix. Ghosts require a sprite sheet with the requested animation.

## `playObjectAnimation(name: string, animation: string, force: boolean, idle: boolean, frame: number (optional))` { #playobjectanimation }

Plays an animation on a character, animated stage picture or compatible animated sprite. animation is its registered animation name (a character's main.json animation name, or the prefix registered by createAnimatedSprite). force: start it again even if it's playing; idle: go back to the animation named "idle" when it's over, if one exists (gameplay characters wait for the next eligible beat); frame: start from that frame (0 is the first). A group's name (#name) plays it on each of its objects. Returns true if the object has that animation, false otherwise.

Gameplay character animations play once regardless of looped. Ordinary idle restarts on the shared two-beat grid (8 steps) only after its full duration has elapsed. Singing and miss poses remain on their last frame until that grid permits idle. Animated stage sprites and editor previews keep their normal looping behavior.

## `getObjectPlayingAnimation(name)` { #getobjectplayinganimation }

Returns the actual current animation name of a named animated object, including left/right selection after reflection. Returns nil for a missing or unsupported object.

## `getObjectPlayingAnimationFrame(name)` { #getobjectplayinganimationframe }

Returns the current frame index, starting at 0. Returns nil when the object has no displayed animation frame.

## `setObjectPlayingAnimationFrame(name, frame)` { #setobjectplayinganimationframe }

Immediately seeks the current animation to frame (0-based), clamped to its frame range; fractional indices are rounded down. Keeps the same animation and playback/pause state. Returns true on success, false for a missing or unsupported object or an empty animation. Does not fire an end callback during the seek itself.

## `setObjectOnAnimationEnd(name, callback)` { #setobjectonanimationend }

Installs a persistent callback function for the named animated object: callback(name, animation). Called once per playback when a non-looping animation reaches its last frame, matching the engine's animation-end timing. Gameplay characters play once even if their animation has looped enabled. Looping stage animations do not trigger this callback. The callback survives playObjectAnimation and switchCharacter and may start another animation. It does not replace the engine's return-to-idle callback. Pass nil to remove it. Only one script callback is stored per object; installing another replaces it. Errors are caught and printed. Returns false for a missing or unsupported object, true on success. These four functions require an individual object name, not a group.

Example: setObjectOnAnimationEnd("dad", function(name, animation) if animation == "intro" then endSongCutscene() end end)

## `ghostObject(name: string, animation: string, alpha: number, time: number, rise: number)` { #ghostobject }

Leaves a ghost of the character: a copy of it on a pose (the last frame of the animation) behind it, fading out over time seconds. alpha: how opaque it starts (times the character's own), rise: px it floats up as it fades (negative: down). Returns true if it could be done.

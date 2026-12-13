# Stages

## `switchStage(stageName: string)` { #switchstage }

Replaces the current stage with assets/stages/&lt;stageName&gt;. Its stage layers and stage script are loaded, and characters are placed on matching points in the new stage. Returns false if the stage is not found.

Call stage and character switching functions from onEvent when they must be reproduced after the song is sought. On a seek, the original scene is restored and lane events up to the target time are replayed in order.

## RTX light sources

Light IDs are strings. Sources loaded from the stage have IDs such as stage:1 and stage:2, assigned from their original order. An ID stays the same when another source is removed. Reserve the stage: prefix for these sources.

Edits apply to the current stage during the song and are discarded when switching stages. They do not change stage.json. Put initial setup in create or createPost and timed changes in onEvent to reproduce them on seek. The shaders and multiple-light options still control how sources are rendered.

## `getLights()` { #getlights }

Returns an array of the current light IDs.

## `hasLight(id)` { #haslight }

Returns whether the ID exists.

## `addLight(id, x, y)` { #addlight }

Creates a white light at a position in stage pixels. Its initial strength is 1, quality is 0.5, ambient is 0.45, and it casts a black floor shadow with opacity 0.5 and length 0.3. Returns false if the ID is already in use or starts with stage:.

## `removeLight(id)` { #removelight }

Removes the source, including its effect on lighting and shadows. Returns false if the ID is missing.

Setters return true on success and false if the ID is missing. Getters return nil for a missing ID.

## `getLightPosition(id)` / `setLightPosition(id, x, y)` { #getlightposition }

Reads or sets both coordinates in stage pixels. The getter returns x, y.

## `getLightX(id)` / `setLightX(id, x)` { #getlightx }

## `getLightY(id)` / `setLightY(id, y)` { #getlighty }

Reads or sets one coordinate in stage pixels.

## `getLightColor(id)` / `setLightColor(id, r, g, b)` { #getlightcolor }

Reads or sets the light color. RGB channels are 0..1. The getter returns r, g, b.

## `getLightStrength(id)` / `setLightStrength(id, strength)` { #getlightstrength }

Reads or sets the strength of the colored light (0..10).

## `getLightQuality(id)` / `setLightQuality(id, quality)` { #getlightquality }

Reads or sets the quality of the colored light (0..1). Higher values smooth the lighting bands.

## `getLightAmbient(id)` / `setLightAmbient(id, ambient)` { #getlightambient }

Reads or sets the brightness of the character's unlit side (0..1).

## `getLightCastShadow(id)` / `setLightCastShadow(id, enabled)` { #getlightcastshadow }

Reads or sets whether the source casts a floor shadow (boolean). For each character, the nearest light controls its floor shadow. The character's own shadow toggle also applies.

## `getLightShadowColor(id)` / `setLightShadowColor(id, r, g, b)` { #getlightshadowcolor }

Reads or sets the shadow color. RGB channels are 0..1. The getter returns r, g, b.

## `getLightShadowOpacity(id)` / `setLightShadowOpacity(id, opacity)` { #getlightshadowopacity }

Reads or sets floor shadow opacity (0..1).

## `getLightShadowLength(id)` / `setLightShadowLength(id, length)` { #getlightshadowlength }

Reads or sets floor shadow length relative to character height (0..3).

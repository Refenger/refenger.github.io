# Fonts

Named fonts for script-created text objects, the gameplay HUD and text measurement. Every script has its own registry: two scripts can both create a font named "body" without replacing each other's font. These functions are also available in menu scripts, even when there is no song. They return names and values, never native Font objects.

Unless an entry says otherwise, font getters return nil for an unknown name. Names must be non-empty strings. All measurements use the registered size, in virtual pixels, excluding text-object position, border, alignment and scale. To measure an existing object with its effective size, use getTextDimensions in Objects / Texts.

## Creating and finding fonts

## `createFont(name, path, size [pixels])` { #createfont }

Registers a TrueType/OpenType font under a non-empty name in this script. path is relative to assets/ ("fonts/MyFont.ttf"); "assets/fonts/MyFont.ttf" also works and enabled mods are resolved normally. A nil path uses assets/fonts/Tektur-Bold.ttf. size must be finite and positive, at most 4096; it is rounded to an integer, minimum 1. Returns true on success, or false and an error message for a duplicate name, unreadable file or unsupported font. Invalid names, paths and sizes raise an error.

## `destroyFont(name)` { #destroyfont }

Unregisters a font name. Returns true if it existed, false otherwise. Texts and fallback lists already using that font retain it and keep working; resources are collected when nothing retains them. Reusing the name creates an independent font and does not change old bindings.

## `fontExists(name)` { #fontexists }

Returns whether this script has a font registered under name.

## `getFonts()` { #getfonts }

Returns a new, sorted list of this script's registered font names.

## `getFontPath(font)` { #getfontpath }

Returns the registered asset path, including assets/, or nil for an unknown font.

## `getFontSize(font)` { #getfontsize }

Returns the integer size in pixels used when the font was created. This is a rasterization size, not the actual line height; use getFontHeight for that. Per-text size overrides do not change it.

## Font metrics

## `getFontHeight(font)` { #getfontheight }

Returns one line's font height in pixels at the registered size, before applying the line-height multiplier.

## `getFontAscent(font)` { #getfontascent }

Returns the ascent reported by the font, in pixels above its baseline.

## `getFontDescent(font)` { #getfontdescent }

Returns the descent reported by the font, in pixels. Its sign is preserved from LÖVE; it can be negative.

## `getFontBaseline(font)` { #getfontbaseline }

Returns the baseline position reported by the font, in pixels.

## `getFontKerning(font, left, right)` { #getfontkerning }

Returns the kerning adjustment in pixels between left and right. Each argument must be exactly one UTF-8 character. The adjustment can be negative. Text-width measurements already include native kerning.

## `fontHasGlyphs(font, text)` { #fonthasglyphs }

Returns LÖVE's glyph-availability check for the supplied text. This is useful before displaying user-entered or localized strings. Returns nil for an unknown font.

## Text measurement and wrapping

## `getFontTextWidth(font, text)` { #getfonttextwidth }

Returns the unwrapped text width in pixels, measured by the registered font. Explicit newlines are allowed; the widest line determines the width.

## `getFontTextHeight(font, text, width [pixels])` { #getfonttextheight }

Returns the layout height in pixels, including explicit newlines and line spacing. Optional width wraps the text into that width. Without width, only explicit newlines split lines. Even empty text occupies one line.

## `getFontTextSize(font, text, width [pixels])` { #getfonttextsize }

Returns two numbers: the measured text width and height in pixels. Optional width enables wrapping. The measured width is the widest resulting line, not necessarily the supplied limit. Height is fontHeight * (1 + (lineCount - 1) * lineHeightMultiplier).

## `getFontWrap(font, text, width [pixels])` { #getfontwrap }

Returns two values: the widest wrapped line's width in pixels, and a new array of line strings. width is required, finite and positive. Uses native LÖVE word wrapping.

## Spacing and filtering

## `setFontLineHeight(font, height [multiplier])` { #setfontlineheight }

Sets the distance between successive line origins relative to the font height: 1 is normal, 1.5 is one and a half lines. height must be finite and positive. Applies to this font's bound texts and cached text sizes. Returns true on success, false for an unknown font.

## `getFontLineHeight(font)` { #getfontlineheight }

Returns the line-height multiplier (normally 1).

## `setFontFilter(font, min, mag)` { #setfontfilter }

Sets the texture filters used for this font's glyphs. min and mag are "linear" or "nearest"; mag is optional and defaults to min. Applies to bound texts at every cached size. Returns true on success, false for an unknown font.

## `getFontFilter(font)` { #getfontfilter }

Returns two strings: the minification and magnification filters.

## Fallback fonts

## `setFontFallbacks(font, fallbacks)` { #setfontfallbacks }

Sets a direct fallback list in lookup order. fallbacks is a consecutive array of other font names registered in this script; an empty array clears it. Fallbacks are rasterized at the primary font's requested text size. Missing names, repeated fonts and cycles return false and an error message without changing the old list. Returns true on success, false for an unknown primary font.

## `getFontFallbacks(font)` { #getfontfallbacks }

Returns a new array of the assigned fallback names in order, or nil for an unknown font. Previously bound fallback fonts remain usable after their names are unregistered.

## Example

```lua
function createPost()
    createFont("body", "fonts/Tektur-Regular.ttf", 32)
    setFontLineHeight("body", 1.2)
    createText("caption", "Hello from a custom font", 100, 100, 600, 32, "left")
    setTextFont("caption", "body")
    addObject("caption", "hud")
    local width, height = getTextDimensions("caption")
end
```

## Gameplay HUD

## `setHudFont(font)` { #sethudfont }

Sets the current song HUD font: score, misses, accuracy, grade/FC and song timer. font is a name registered with createFont in this script; its registered size is used for all HUD text. Can be called in create or createPost, before the HUD exists, or during gameplay. Keeps live values, colors and animations. Overrides individual ScoreText/TimeText fonts while active. Passing nil removes the HUD override and restores their individual or built-in fonts. Returns true on success, false outside a song/preview or for an unknown font. The selection survives destroyFont and is reset when a song is loaded. Does not change sprite-based countdown/rating graphics, script-created texts or menu UI.

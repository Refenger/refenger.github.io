# Texts

Text objects made by scripts. Like sprites, a text isn't seen until it's put on a camera with addObject. Its color is set with setObjectColor.

## `createText(name: string, text: string, x: number, y: number, width: number, size: number, align: string (optional))` { #createtext }

Makes a text named name: its top left corner at x, y, in a line width px wide (longer text wraps), letters size px high. align is "center" (if not given), "left" or "right". It has a black outline 2 px wide. The name must not be taken. Returns true if it was made.

## `setText(name: string, text: string)` { #settext }

Changes the text's words. Returns true if it's a text object.

## `getText(name: string)` { #gettext }

Returns the text object's words. Nil: no such text object.

## `setTextBorder(name: string, size: number, r: number, g: number, b: number)` { #settextborder }

Sets the text's outline: its width in px (0: none) and its color (0 to 1). Returns true if it's a text object.

## Font, size and alignment

See Fonts for creation, font metrics, wrapping, filtering and fallback fonts. Use setHudFont (Fonts / Gameplay HUD) to change the whole HUD, including from createPost before its objects exist. Individual HUD object calls require the object to already exist. setTextFont, getTextFont, setTextSize and getTextSize also support the built-in ScoreText and TimeText HUD objects. ScoreText applies the selected font to both labels and values, retaining its live statistics, colors and animations. Other text functions below require script-created Text objects. These object functions require an active song (or its modchart preview) and a supported named text object; they do not act on menu UI labels.

## `setTextFont(name, font)` { #settextfont }

Assigns a font registered by this script to a Text, ScoreText or TimeText object. It starts at the font's registered size and clears any previous per-text size override. Passing nil restores the built-in Tektur Bold font at the current text size. Returns true on success, false for an unknown font, missing object or another object class. The object retains the font even if its registry name is later destroyed.

## `getTextFont(name)` { #gettextfont }

Returns the assigned font's registered name. Returns nil for the built-in font, a missing object or another object class. The name can belong to the script that assigned it; it is not automatically registered in other scripts.

## `setTextSize(name, size [pixels])` { #settextsize }

Sets this text's size without changing the registered font or other texts using it. size is finite and positive, at most 4096; it is rounded to an integer. Returns true on success, false for a missing object or another class.

## `getTextSize(name)` { #gettextsize }

Returns this text's effective base font size in pixels, before scaleY, or nil for a missing/non-text object.

## `setTextAlign(name, align)` { #settextalign }

Sets horizontal alignment within the object's width: "left", "center" or "right". Invalid alignment raises an error. Returns true on success, false for a missing/non-text object.

## `getTextAlign(name)` { #gettextalign }

Returns the alignment string, or nil for a missing/non-text object.

## `getTextDimensions(name)` { #gettextdimensions }

Returns the actual text block's width and height in virtual pixels using its selected font, per-text size, current scaleY, line spacing, explicit newlines and wrapping at the object's width. Excludes the outline and position. The result describes the text layout, not the object's bounding box; alignment positions that layout inside the object width. Returns nil for a missing/non-text object.

## Other

Once made, a text is an object like any other: all the Object-Universal Functions work with it. Use destroyObject to remove it.

## `getTextBorder(name)` { #gettextborder }

Returns border size in pixels, then r, g and b (0 to 1) for script text. Returns nil for other names.

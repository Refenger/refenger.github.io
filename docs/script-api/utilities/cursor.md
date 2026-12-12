# Cursor

Available in song and menu scripts. The cursor has two states: "normal" (arrow) and "hover" (over interactive elements). Settings are shared by scripts in the current screen; the last change wins. Switching to another screen restores the engine cursors and automatic visibility.

## `showCursor()` { #showcursor }

Forces the cursor to be visible, including during gameplay.

## `hideCursor()` { #hidecursor }

Forces the cursor to be hidden, including in menus and pause.

## `setCursorVisible(visible)` { #setcursorvisible }

true shows the cursor; false hides it. nil restores automatic visibility: hidden during gameplay, visible in pause, dialogs and menus. Applied on the next update.

## `isCursorVisible()` { #iscursorvisible }

Returns the forced visibility, if set; otherwise the current native cursor visibility.

## `setCustomCursor(state, path, hotspotX [pixels], hotspotY [pixels])` { #setcustomcursor }

Replaces one state, "normal" or "hover", with an image. path is relative to assets/; an assets/ prefix is also accepted. Enabled mods are resolved normally. Transparent PNG is recommended. The hotspot is the exact point used for clicking, measured from the image's top-left corner in native image pixels. Both coordinates default to 0 and must be non-negative integers within the image. Cursor images use their native size rather than the virtual 1920x1080 scale. Returns true on success, or false and an error message if the image cannot be loaded or the operating system rejects it. Invalid states, paths or coordinate types raise an error. A failed replacement keeps the previous cursor.

## `resetCursor(state)` { #resetcursor }

Restores the engine cursor for "normal" or "hover". Omit state to restore both. Does not change visibility; use setCursorVisible(nil) to restore automatic visibility.

## Example

setCustomCursor("normal", "cursors/arrow.png", 4, 4)  
setCustomCursor("hover", "cursors/hand.png", 15, 4)  
showCursor()

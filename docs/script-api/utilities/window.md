# Game Window

Available in song and menu scripts. Changes affect the real application window and remain until another script changes them or the application exits. Sizes and positions use native window coordinates, not the virtual 1920x1080 canvas. Fullscreen and borderless windows may hide their decorations or ignore placement requests.

## `setWindowColor(color, borderColor, textColor)` { #setwindowcolor }

Sets the system title-bar color, optional border color and optional title text color. Colors are hex strings, for example "#17171D" or "FFAA55". The border defaults to the title-bar color; text defaults to #E7E7ED. Windows only: custom colors require Windows 11 support. Returns true if all three attributes were accepted, false otherwise. On older Windows the standard dark theme remains available, but exact colors may be unsupported. Does not change the rendered game background. Requested colors are reapplied when the window is resized.

## `resetWindowColor()` { #resetwindowcolor }

Restores the window palette chosen in Miscellaneous settings, using the engine's dark palette by default. Returns whether the native dark theme or caption color was accepted.

## `setWindowTitle(title)` { #setwindowtitle }

Changes the system window title. title must be a string.

## `getWindowTitle()` { #getwindowtitle }

Returns the current title string.

## `setWindowIcon(path)` { #setwindowicon }

Loads an icon image from assets/. The assets/ prefix is optional; enabled mod overrides are supported. Use a transparent square PNG. Returns true on success, or false and an error message if loading fails. Invalid paths raise an error. The operating system decides where and at what sizes to display the icon.

## `setWindowSize(width [pixels], height [pixels])` { #setwindowsize }

Changes the window's client-area size while preserving the existing window flags. Both arguments must be positive integers. Returns whether the change succeeded. Updates the engine's scaling to the new size. The operating system may enforce minimum or fullscreen dimensions.

## `getWindowSize()` { #getwindowsize }

Returns width, height of the current window, excluding its title bar and border.

## `setWindowPosition(x [pixels], y [pixels], display)` { #setwindowposition }

Moves the window relative to the selected display. x and y must be finite integers; negative positions are allowed. display is an optional display index starting at 1; omitted means the current display. Decorations are included in the operating system's position measurement.

## `getWindowPosition()` { #getwindowposition }

Returns x, y, display for the current window position.

## Example

setWindowTitle("My song")  
setWindowIcon("icons/my-song.png")  
setWindowColor("#17171D", "#70371F", "#FFA65A")  
setWindowSize(1280, 720)  
setWindowPosition(100, 80)

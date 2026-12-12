# Units and Coordinates

The units the Script API uses.

## Time

milliseconds - songPos, songLength, crochet, stepCrochet, a note's time, length and offset, event.time, onSeek's position  
seconds - update's dt, the time arguments of functions (focusCamera, ghostObject, setCameraBumpRhythm), event values of type time  
steps - curStep, getStep, event.step, onStep's step, easeModifier's length

A step is a quarter of a beat, a section is 16 steps (4 beats). How long a step is depends on the BPM: stepCrochet.

## Screen and cameras

The game's screen is always 1920 x 1080 (screenWidth, screenHeight), whatever the window's size: everything is scaled to the window.

hud - screen coordinates: 0, 0 is the top left corner of the screen, 1920, 1080 the bottom right  
other - the same screen coordinates as hud; its transparent camera is drawn above hud  
camGame - stage coordinates: the stage's own, the camera moves and zooms over them

An object's x, y is its top left corner. Its scroll factor sets how much of the camera's movement it follows.

## Values

angle - degrees, clockwise  
scale - 1 is the usual size  
alpha - 0 invisible, 1 opaque  
color - 0 to 1 for each of r, g, b  
health - 0 to 100  
accuracy - percent, 0 to 100

## Fonts

Font sizes and text metrics are virtual pixels, before the window's screen scaling. Font size selects rasterization size; getFontHeight reports actual font height. Line height is a multiplier, not pixels. Kerning is a signed pixel adjustment. getFontTextSize measures at the registered font size; getTextDimensions uses the text object's effective font size and scaleY.

# Errors and Debugging

An error in a script never stops the game: the engine prints it and goes on.

## Errors

in the script's main code - the script isn't loaded at all; the message is [Script] &lt;file&gt;:&lt;line&gt;: &lt;error&gt;  
in a callback - that call of the callback is skipped, the next ones still happen; the message is [Script] &lt;callback&gt;: &lt;error&gt;  
in a required module - the require call raises the error in the script that called it

Engine functions raise an error when they get arguments of a wrong type (a name that isn't a string, a value that isn't a number). A name of an object that doesn't exist isn't an error: the function returns false or nil.

## Script Console

Enable Developer Mode and press 8 during a song to open the Script Console. It shows recent script errors, including errors raised while the song was loading. Use the mouse wheel to scroll the log.

Enter runs a Lua expression or statement on the current song through the Script API. The console displays returned values and output from print calls typed there. Variables you define in the console stay available for the current song. Escape closes the console. The song keeps running while the console is open.

## print

print writes to the console. The console is seen when the game is run with lovec.exe (LÖVE with a console); the built game has no console window.

# Mod Menus

A mod can replace the game's menus with its own: a main menu, a song selection, weeks, settings, anything. Its scripts are in the mod's menu scripts folder: main.lua is run, and it requires the rest from the same folder.

## Entering and leaving

A mod with menu scripts/main.lua gets an Enter button in the game's mod menu (the mod is turned on if it isn't). From then on the mod's scripts draw everything and get every key and click, until they call exitMod or start a song. After a song (or a week) the menu is loaded again, and create gets what happened.

Ctrl + Shift + Escape always leaves the mod's menu, even if its scripts went wrong.

## Callbacks

## `create(data: table)` { #create }

Called when the menu is entered. data.reason: "enter" (from the mod menu), "song" (back from a song), "week" (back from a week), "options" (back from the game's settings), "cancel" (a song's loading was cancelled). data.result: how the song or the week went (see below).

## `update(dt: number)` { #update }

Called every frame. dt: the time since the last frame in seconds.

## `draw()` { #draw }

Called every frame to draw the menu with love.graphics, on the game's 1920 x 1080 screen (scaled to the window). The color starts white, the font the game's.

## `keypressed(key: string, scancode: string)` { #keypressed }

A key pressed (the game's volume keys still work).

## `keyreleased(key: string, scancode: string)` { #keyreleased }

A key released.

## `textinput(text: string)` { #textinput }

Text typed (for text fields).

## `mousepressed(x: number, y: number, button: number)` { #mousepressed }

A mouse button pressed. x, y on the 1920 x 1080 screen; button 1 left, 2 right, 3 middle.

## `mousereleased(x: number, y: number, button: number)` { #mousereleased }

A mouse button released.

## `mousemoved(x: number, y: number)` { #mousemoved }

The mouse moved.

## `wheelmoved(x: number, y: number)` { #wheelmoved }

The mouse wheel turned (y &gt; 0: up).

## Results

A song's result: {song, difficulty, completed (the song was played to its end), score, misses, accuracy (percent), maxCombo, botplay (botplay was on)}.

A week's result: {songs (each song's result, in order), completed (every song was), score and misses (added up), accuracy (the songs' average)}.

## Playing

## `playSong(song: string, difficulty: string, settings: table (optional))` { #playsong }

 &lt;menu scripts only&gt;  
Plays a song on a chart (its file name without .json). settings: {playRate (0.25 to 10), mode (a game mode's key), asOpponent}. A song without botplay shows the game's results screen first, then the menu comes back. Returns false if there's no such song or chart.

## `playWeek(songs: table, difficulty: string or table, settings: table (optional))` { #playweek }

 &lt;menu scripts only&gt;  
Plays the songs one after another. difficulty: one chart's name for every song, or a list with one for each. Dying plays the song again; leaving a song ends the week. No results screen between the songs. Returns false if a song or a chart isn't there.

## Menus

## `openOptions()` { #openoptions }

 &lt;menu scripts only&gt;  
Opens the game's settings. Leaving them comes back to the mod's menu (data.reason "options").

## `exitMod()` { #exitmod }

 &lt;menu scripts only&gt;  
Leaves the mod: back to the game's mod menu.

## Input

## `getMousePosition()` { #getmouseposition }

 &lt;menu scripts only&gt;  
Returns the mouse's x, y on the 1920 x 1080 screen.

## `isKeyDown(key: string, ...)` { #iskeydown }

 &lt;menu scripts only&gt;  
Returns true if the key (or any of the keys given) is held.

## Music

## `playMusic(path: string, loop: boolean (optional), volume: number (optional))` { #playmusic }

 &lt;menu scripts only&gt;  
Plays a music file of the game ("assets/music/freakyMenu.ogg", the mod's own laid over), looped unless loop is false, at volume (0 to 1) of the game's volume. The same file again keeps it playing. It keeps playing while the menu is (also through the game's settings) and stops when a song starts or the mod is left. Returns false if the file can't be played.

## `stopMusic()` { #stopmusic }

 &lt;menu scripts only&gt;  
Stops the music.

## `setMusicVolume(volume: number)` { #setmusicvolume }

 &lt;menu scripts only&gt;  
Sets the music's volume (0 to 1 of the game's volume).

## Other

Menu scripts have everything other scripts have (see Lua Environment, Files and Data). The song functions return nothing useful there: there's no song.

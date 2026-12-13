# Characters

The characters standing on the stage. Each one is named after the stage point it stands on, not after the character itself, so scripts work whoever stands there.

## Names

&lt;point&gt; - the character on that stage point: dad, boyfriend, girlfriend...  
&lt;point&gt;&lt;n&gt; - several characters on one point: numbered from 1 in the order they're placed (dad1, dad2)

The global variable playerCharacter has the name of the player's character.

## Group

\#characters - every character

## Animation

See Objects / Animation for playObjectAnimation and ghostObject, including restarting, returning to idle and starting frames.

## `createCharacterClone(name, character, x, y)` { #createcharacterclone }

Creates an independent character instance named name from assets/characters/&lt;character&gt;. Loads and caches the character sheet when needed, including characters absent from the chart. x and y are the unscaled world position of the hitbox's top-left corner, in pixels; asset scale, flips and animation offsets are retained. Starts idle, or the first available animation if idle is absent. Returns true on success, false outside a song/preview or if the asset cannot be loaded. A duplicate object name raises an error.

Creation registers the object in #characters but does not put it on a camera. Call addObject(name, "camGame") to show it. It is not assigned to a stage point or note lane and does not change automatic focus, HUD icons or existing characters. Object and Character Properties APIs can control it independently. destroyObject removes it. Loaded textures are reused and released with the song.

```lua
createCharacterClone("extraBF", "BF", 600, 400)
addObject("extraBF", "camGame")
```

## `switchCharacter(existingCharacterName: string, newCharacterName: string)` { #switchcharacter }

Replaces the character's sprite sheet while keeping its stage-point name and chart slot. The new character is placed on the same stage point. Returns false if either character cannot be found. Lane events that call this function are replayed when seeking.

## Death character

See Health for setDeadCharacter and getDeadCharacter. They select a character asset for game over, not a character object on the stage.

## Other

All the Object-Universal Functions work with them too.

## `getSingingCharacters()` { #getsingingcharacters }

Returns a new array of character object names displaying left, down, up or right, including registered animation prefixes. A singing pose held on its final frame counts until the animation changes. Miss poses are excluded. For a note's assigned singers, see getNoteSingers in Notes.

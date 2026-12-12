# Files and Data

Functions every script has: reading the game's files, JSON, the player's settings, the mod's own saved values, songs and mods.

## The script's mod

## `getModFolder()` { #getmodfolder }

Returns the name of the folder of the mod the script is from (nil for the engine's own scripts).

## `getModName()` { #getmodname }

Returns the mod's name as its mod.json gives it.

## `getEngineVersion()` { #getengineversion }

Returns the engine's version, e.g. "1.8".

## `getMods()` { #getmods }

Returns a table of every mod: {folder, name, enabled, hasMenu} each.

## Files

Paths are of the game's files as the game reads them: the enabled mods' laid over the engine's ("songs/Synergy/meta.json", "assets/menu/Logo.png"). A mod's own files can also be named directly: "mods/&lt;mod&gt;/...". Paths with .. or absolute paths aren't allowed.

## `fileExists(path: string)` { #fileexists }

Returns true if there's a file or a folder there.

## `isFolder(path: string)` { #isfolder }

Returns true if it's a folder.

## `listFiles(path: string)` { #listfiles }

Returns a table of the names of the files and folders in a folder, sorted.

## `readFile(path: string)` { #readfile }

Returns the file's text (nil: no such file).

## `readJson(path: string)` { #readjson }

Reads a JSON file: returns its table (nil and an error message if it can't be read).

## `jsonDecode(text: string)` { #jsondecode }

Returns the table of a JSON text (nil and an error message if it isn't JSON).

## `jsonEncode(value: any, pretty: boolean (optional))` { #jsonencode }

Returns the value as JSON text; pretty: on several lines, indented.

## Settings

The player's settings of the game, by their keys ("downscroll", "volume", "shaders", "language"...).

## `getOption(key: string)` { #getoption }

Returns the setting's value (a copy, for tables).

## `setOption(key: string, value: any)` { #setoption }

Changes a setting and saves the settings. Only settings of one value (a number, a string, true / false) can be changed, to a value of the same type; numbers are kept in their range (volume and noteBGalpha 0 to 1, fpsLimit 60 to 600), shaders is "max" / "mid" / "min", popupCamera "game" / "hud". fullscreen, vsync and discordRPC are applied at once. Returns true if it was changed.

## `getOptionKeys()` { #getoptionkeys }

Returns a table of the keys of the settings that setOption can change, sorted.

## `getLanguages()` { #getlanguages }

Returns a table of the game's languages ("EN", "RU"...), sorted: the values setOption("language", ...) takes. A new language is used by the menus opened after the change.

## `getKeyBinds(keyCount: number)` { #getkeybinds }

Returns a table of the keys of a layout (keyCount lanes: 4 for 4K), left to right: the keys' scancodes, as the game's keybinds menu sets them.

## `setKeyBinds(keyCount: number, keys: table)` { #setkeybinds }

Sets the keys of a layout and saves the settings. keys: keyCount scancodes (the scancode keypressed gets), left to right. Returns false if there aren't keyCount of them or one is there twice.

## Saved data

A mod's own values, kept on the player's computer between games (in the save directory: mod data/&lt;mod&gt;.json). Every mod has its own: the same key in two mods are two values.

## `saveData(key: string, value: any)` { #savedata }

Saves a value: a number, a string, a boolean or a table of them. Written at once.

## `loadData(key: string, default: any (optional))` { #loaddata }

Returns a saved value (a copy), or default if there's none.

## `deleteData(key: string)` { #deletedata }

Removes a saved value.

## Songs

A song is {name, mod (the mod's name), color ("rrggbb"), icon (a character's name), iconPath (its icon.png, nil if it has none), bpm, difficulties = {{file, name, color}, ...}}. The difficulties are in the order of the song's meta.json; file is what playSong takes.

## `getSongs(mod: string (optional))` { #getsongs }

Returns the songs of a mod (by its folder's name; the script's own mod if not given), sorted by name.

## `getAllSongs()` { #getallsongs }

Returns the songs of every enabled mod, sorted by name.

## `getSongInfo(name: string)` { #getsonginfo }

Returns one song by its name (nil: no such song, or it has no charts).

## `getGameModes()` { #getgamemodes }

Returns the game modes a song can be played in: {key, name} each, in their order (name in the game's language).

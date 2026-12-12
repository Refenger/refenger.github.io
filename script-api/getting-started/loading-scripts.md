# Loading Scripts

Scripts are loaded from these paths of a mod:

- songs/&lt;current song&gt;/scripts/main.lua
- assets/global scripts/&lt;any name&gt;.lua
- global scripts/&lt;any name&gt;.lua (legacy location)
- assets/local scripts/&lt;any name&gt;.lua (only songs from this mod)
- local scripts/&lt;any name&gt;.lua (only songs from this mod)
- assets/notetypes/&lt;loaded notetype&gt;/scripts/main.lua
- assets/events/&lt;loaded event&gt;/scripts/main.lua
- menu scripts/main.lua (a mod's own menu, see Mod Menus)

## Loading more

To load (require) more scripts in aforementioned scripts use require(path). Where path is relative to the folder the main.lua script is in. Scripts in folders inside this folder will also work.

## Global scripts

Every .lua file right in assets/global scripts or the legacy root-level global scripts folder of a mod is run with every song, each as a script of its own (in the order of their names). The folders inside global scripts aren't run: the scripts in them are only loaded by the global scripts with require, with paths relative to the global scripts folder (require("helpers.util") loads global scripts/helpers/util.lua).  
The global scripts of every enabled mod are put together into one folder: two mods with a file of the same name, only one of the two is run.  
When both locations contain the same filename, assets/global scripts takes precedence and that filename runs once. Each script requires modules relative to its own folder.

## Local scripts

Every .lua file directly inside a mod's local scripts or assets/local scripts folder runs only in songs owned by that mod. Other enabled mods' local scripts are not loaded. A song edited in My Saves keeps its original mod's local scripts when that mod is enabled; a song belonging only to My Saves uses its local scripts.  
Files run in alphabetical order, after the global scripts, with the same Script API and callbacks (including note and event callbacks). Each script has its own environment and can require modules relative to its own folder. Subfolders are not run automatically. If both locations contain the same filename, assets/local scripts wins. A global and a local script with the same filename both run independently.

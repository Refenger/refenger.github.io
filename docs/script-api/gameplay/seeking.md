# Seeking

Seeking is the song being moved to another time: rewound or fast-forwarded. It happens in developer mode (key 6), in the chart editor's camera setup and in the Modchart editor, never in a usual play.

## What the engine does

1. The notes from the new position on are queued again (they spawn again: onNoteSpawn).  
2. The characters go back to their idle animation.  
3. The cameras go where the camera plan has them; the scripts' camera focus, bump rhythm and follow speed are reset.  
4. onSeek(position) is called.  
5. What the events made is undone: their groups, their camera layers and the objects they destroyed or made, their shaders, their camera points, the scroll speeds. Every shader's values go back to their defaults.  
6. The events up to the new position happen again, in order (onEvent).

## What stays

What scripts made or changed outside of events stays as it is: sprites and texts, object values set through modifiers, the script's own variables. A script that keeps such things for a time of the song should undo them in onSeek.

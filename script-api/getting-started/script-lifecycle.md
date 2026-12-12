# Script Lifecycle

What happens to scripts from the song's loading to its end, in order.

## Loading

1. The song's script (songs/&lt;song&gt;/scripts/main.lua) is loaded: its main code runs. Then the global scripts, followed by the song mod's local scripts, each group in alphabetical order.  
2. The scripts of the note types the chart uses are loaded.  
3. The scripts of the events on the lane of events are loaded (other events' scripts are loaded when a script calls them for the first time).  
4. The stage is loaded.  
5. create() - nothing is made yet: only the cameras exist.  
6. The stage pictures, the characters, the strums and the interface are made and named.  
7. createPost() - everything exists.  
8. The events at the song's start (time 0 or before) happen: onEvent.

## The song

During the countdown: update(dt) every frame.  
While the song plays, every frame:

- onStep(step) for each new step (several in one frame if the frame was long)
- onNoteSpawn for the notes coming on the screen (about 2 seconds before their time)
- onNoteHit, onOpponentNoteHit, onNoteMiss as the notes are played
- onEvent for the events reached
- update(dt)
And at any time: keypressed(key), keyreleased(key).

## Death

onGameOver() when the player dies, onGameOverConfirm() when they choose to retry. A retry loads the song again: every script starts over.

## When nothing is called

While the game is paused, on the death screen (except the two callbacks above), while the song is being rewound (only onSeek) and after the song ends. Keys taken by the game (Escape, the pause key) don't reach the scripts.

## Order of the scripts

A callback goes to the stage's script, then the song's, then the global scripts, then the song mod's local scripts, then the note types', then the events'. The note callbacks go to the song's script, the global scripts, the song mod's local scripts and every loaded note-type script (for all note types). Explicitly filter with getNoteType(note) when needed.

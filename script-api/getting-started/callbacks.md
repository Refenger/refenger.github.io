# Callbacks

Those are functions inside your scripts called by the game.

## Declaring the callbacks

```lua
function <callback name>(arguments)
    -- your code
end
```

## `create()` { #create }

Called right after entering the PlayState. No stage, characters, notes etc. are loaded yet.

## `createPost()` { #createpost }

Called after PlayState is fully loaded. Stage, characters, notes etc. are loaded.

## `update(deltaTime: number)` { #update }

Called every frame while the song is playing. deltaTime is the time between the previous frame and current frame in seconds. Use it for movement and tweening so they won't be FPS-based.

## `onStep(currentStep: number)` { #onstep }

Called every new step. currentStep is a whole step number; a beat contains four steps.

## `onSeek(seekPosition: number)` { #onseek }

Called when the song is fast-forwarded or rewound. seekPosition is in milliseconds.

## `keypressed(key: string)` { #keypressed }

Called on any keyboard key press.

## `keyreleased(key)` { #keyreleased }

Called when a keyboard key is released. key is a LÖVE key name; unlike menu callbacks, this callback does not receive scancode.

## `onNoteSpawn(note: string)` { #onnotespawn }

Called when a note is spawned. The note value is it's name, to get the note's data use note-specific functions.

## `onNoteHit(note: string)` { #onnotehit }

Called when a note is hit on any lane: by the player, botplay or the opponent. note is its name; use getNotePlayer(note) to check whether the lane is controlled by the player. Opponent hits additionally call onOpponentNoteHit after this callback.

## `onNoteMiss(note: string)` { #onnotemiss }

Called when a note is missed. The note value is it's name, to get the note's data use note-specific functions.

## `onOpponentNoteHit(note: string)` { #onopponentnotehit }

Called after onNoteHit for a hit on an opponent-controlled lane. note is its name; use the note-specific functions to read its data.

## `onGameOver()` { #ongameover }

Called when the player dies.

## `onGameOverConfirm()` { #ongameoverconfirm }

Called when the player chooses to retry after dying.

## `onEvent(event: table)` { #onevent }

Called when an event is called. The event argument is a table containing all the event data:

```json
{
    name: string,
    time: number in milliseconds,
    step: number,
    column: number,
    values: table
}
```

To get a specific value use it's key from the event data.json: event.values.&lt;key&gt;

All four note callbacks are broadcast to every loaded note-type script, not only the script matching getNoteType(note).

## `onTimerComplete(name)` { #ontimercomplete }

Called only in the owning script when one of its timers finishes, unless setTimerOnComplete assigns an individual handler. name is the timer name. See Timers for pause/speed behavior and timer control.

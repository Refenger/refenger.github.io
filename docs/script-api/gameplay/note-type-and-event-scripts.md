# Note Type and Event Scripts

Besides the song's script and the global scripts, note types and events can have scripts of their own.

## Note types

assets/notetypes/&lt;type&gt;/scripts/main.lua. One script for all the notes of that type. It's loaded only if the chart has notes of the type.

Each loaded note-type script receives onNoteSpawn, onNoteHit, onOpponentNoteHit and onNoteMiss for every note, regardless of type or lane. To limit an effect to its own type, check getNoteType(note) explicitly and return for other types. Loading still requires at least one note of that type in the chart.

## Events

assets/events/&lt;event&gt;/scripts/main.lua. One script for all the events of that name. It's loaded when the song has the event on its lane of events, or when a script calls the event for the first time (it gets the callbacks from then on).

It gets every callback the song's script gets, but onEvent only for its own event.

## Their own environment

Like every script, each has its own global variables and its own modifier of the objects' values, and can require scripts of its own folder.

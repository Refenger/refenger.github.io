# Notes

The note callbacks (onNoteSpawn, onNoteHit, onNoteMiss, onOpponentNoteHit) get a note's name, not the note itself. Its data is read with the functions below.

## Names

Note&lt;lane&gt;_&lt;n&gt; - the n-th note of the lane (from 1, in the chart's order), e.g. Note2_15. A note keeps its name when the song is rewound or restarted.  
Note&lt;lane&gt;_&lt;n&gt;_&lt;part&gt; - in the Endless mode the song's parts repeat: the part's number is added

The data of a note is known from its first callback (usually onNoteSpawn) until the song ends. Notes aren't objects: the object functions don't work with their names.

## Functions

## `getUnspawnedNotes()` { #getunspawnednotes }

Returns a new flat array of all queued note heads across the song's lanes, including deferred notes in modchart previews. Sorted by time, then lane, retaining lane order for equal times. Each entry contains the chart note's data (id, time, sLen, type, singers, noAnimation, invisible and any custom fields that exist) plus name and lane (1-based). id remains 0-based; time and sLen are in milliseconds. sLen is the queued chart length before the 66 ms shortening on spawn. Dynamic/endless notes use their actual queued time and length. Notes not yet appended by Endless mode are not included.

Returned entries and nested tables are copies: editing them does not change the chart or live notes. Read fields directly; getNote... getters do not register future notes just because this function was called. name and lane are runtime metadata and override custom fields with those names.

## `getSpawnedNotes()` { #getspawnednotes }

Returns a new array of active logical note names, across lanes in lane order. Use the existing getNote... functions to read their data. Each long note appears once; its name stays included while its sustain body or end is still active, even after its head is hit. Removed notes are not included. No note objects are exposed.

Both functions return an empty array outside a song/modchart preview and represent a snapshot at the moment of the call. Prefer createPost or later; queues may not exist during create.

## `getNoteType(name: string)` { #getnotetype }

Returns the note's type: the name of its note type (a string), or 0 for a usual note.

## `getNoteLane(name: string)` { #getnotelane }

Returns the number of the note's lane (strum row), from 1.

## `getNoteColumn(name: string)` { #getnotecolumn }

Returns the note's column in its lane, from 1 (left to right).

## `getNoteKeyCount(name: string)` { #getnotekeycount }

Returns how many keys the note's lane has.

## `getNoteTime(name: string)` { #getnotetime }

Returns the note's time in milliseconds.

## `getNoteLength(name: string)` { #getnotelength }

Returns how long the note is held in milliseconds (0: not a long note).

## `getNotePlayer(name: string)` { #getnoteplayer }

Returns true if the note is the player's: on a lane the player plays (or botplay plays for them).

## `getNoteOffset(name: string)` { #getnoteoffset }

Returns how early the note was hit in milliseconds (negative: late). Nil until it's hit.

Every function returns nil when there's no note with that name.

## Runtime note editing

Use names from getUnspawnedNotes or getSpawnedNotes. Edits affect the current play session's queue and active notes, including their sustain parts. After a seek the queue is rebuilt from the chart. Reapply changes in onSeek when needed. The chart files remain unchanged.

## `getNoteSingers(name)` { #getnotesingers }

Returns a new array of assigned character object names, using the lane's defaults and the note type's animation rules. Hit callbacks receive the assignment captured for that hit. Returns an empty array for disabled animations or an unavailable note.

## `setNoteColumn(name, column)` / `setNoteTime(name, time)` { #setnotecolumn }

Moves a queued note or an active head and its sustain to a 1-based column or a non-negative time in milliseconds. Returns false if the target is occupied, the head is unavailable, or the column is outside the layout.

## `setNoteType(name, type)` / `setNoteSingers(name, characterNames)` { #setnotetype }

Changes a queued or active head. Type is 0 for a normal note or a registered note type name. Note type scripts are loaded from the original chart. Singers is an array of object names from the lane's stage point. An empty array restores the lane's defaults. A missing head or invalid assignment returns false.

## `addNote(lane, column, time, length, type, characterNames)` { #addnote }

Queues a note and returns its name. Lane and column are 1-based. Time and optional sustain length are in milliseconds. Type and singers are optional and default to normal with the lane's assigned singers. An unavailable lane or occupied target returns nil. Properties are ready for the normal onNoteSpawn callback.

## `removeNote(name)` { #removenote }

Removes a queued head or an active logical note, including any remaining sustain. Returns false when no such note remains.

# Strums

A strum is one receptor of a lane: the arrow the notes fly to. Its notes follow it: moving, turning or fading a strum does the same to its notes.

## Names

Strum&lt;n&gt; - every strum of the song, from 1: the first lane's strums first, then the next lane's go on (with two 4-key lanes: Strum1-Strum4 the first lane, Strum5-Strum8 the second)

## Group

\#strums - every strum

## `setObjectNoteAngle(name: string, noteAngle: number, modifier: string (optional))` { #setobjectnoteangle }

Sets a modifier of the angle of the strum's notes' heads (degrees): the notes turn, their way doesn't change. Returns true if there was such an object.

## `getObjectNoteAngle(name: string, modifier: string (optional))` { #getobjectnoteangle }

Returns the angle of the strum's notes' heads (degrees).

## `setObjectDirection(name: string, direction: number, modifier: string (optional))` { #setobjectdirection }

Sets a modifier of the direction the strum's notes come from (degrees). The base is the usual way: 90, or 270 with downscroll; a modifier of 180 makes the notes come from the other side, 90 from a side. Returns true if there was such an object.

## `getObjectDirection(name: string, modifier: string (optional))` { #getobjectdirection }

Returns the direction the strum's notes come from (degrees).

## Other

All the Object-Universal Functions work with them too.

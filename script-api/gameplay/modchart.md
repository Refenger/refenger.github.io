# Modchart

Modifiers that bend where the strums and their notes are drawn. Scripts add them to the song's modchart (the song's modchart.json, or a new one) and set or ease their values over the song. A modifier with value 0 does nothing.

## Lanes and playfields

A modifier works on some strum rows (row: a row's number, or "all"), on some of their lanes (lane: a lane's number from 1, a list like "1,3", or "all") and on some playfields (playfield, the same way). Left out, each is "all".

Playfields: every strum row can be drawn several times. Each copy is moved by its own modifiers; playfield 1 is the row itself, the one played.

## Long notes

The body repeats its texture at its natural height; the end remains a separate sprite. Holding a note clips the body without stretching or sliding the remaining repeats. Script modifiers and GPU Modifier tracks deform the repeated strip along the note path; the chart timing and hit windows stay unchanged. Scroll speed changes the visible length, while the strum scale sets the size of each repeat.

## Functions

## `addModifier(name: string, kind: string, row: number or string (optional), lane: number or string (optional), playfield: number or string (optional))` { #addmodifier }

Adds a modifier of a kind (see Kinds) named name. Returns true if it was added (false: an unknown kind, or the name is taken).

## `setModifier(name: string, value: number, sub: string (optional))` { #setmodifier }

Sets the modifier's value (or one of its sub values) from the song's current step. Returns true if there was such a modifier.

## `easeModifier(name: string, value: number, steps: number, ease: string (optional), sub: string (optional))` { #easemodifier }

Eases the modifier's value (or a sub value) from where it is to value, over that many steps from the current step. ease: a style with In / Out after it ("sineOut"; "sine" if not given). Returns true if there was such a modifier.

## `getModifier(name: string, sub: string (optional))` { #getmodifier }

Returns the modifier's value (or a sub value) now. Nil: no such modifier.

## `setPlayfields(count: number)` { #setplayfields }

Sets how many times each strum row is drawn (1: once, no copies). Returns true if it could be done.

## `getPlayfields()` { #getplayfields }

Returns how many times each strum row is drawn.

## `getModchartValue(key: string)` { #getmodchartvalue }

Returns a value of the song's modchart.xml (made by the Modchart editor) now: a row of its timeline by the name the editor shows, "&lt;item&gt;.&lt;property&gt;" ("x.value", "bloom.strength"). Nil: no such row, or the song has no modchart.xml. With middlescroll on, the song's middlescroll modchart is read instead: modchart-middlescroll.xml (or modchart-middlescroll-&lt;difficulty&gt;.xml); the usual one isn't used then.

## Kinds

What a value of 1 does (a lane's width is the unit of movement):

x, y - moved by px  
drunkX, drunkY - a wave along the notes' way, each lane a little later; the strums with it  
tipsyX, tipsyY - the strums (and their notes) wobbling, each lane its own way  
reverse - the scroll turned over: the strums on the other side, the notes coming the other way  
speed - the notes twice as fast  
boost, brake - the notes coming in faster / slower near the strums  
confusion - everything turned by degrees  
noteAngle - the notes only turned by degrees  
stealth - everything see-through (1: gone)  
noteStealth - the notes only see-through  
mini - smaller (1: half)  
scale, scaleX, scaleY - bigger (1: twice)  
beatX, beatY - a jolt on every beat, fading till the next, the side turning over each beat  
invert - lanes swapped in pairs (1 with 2, 3 with 4...)  
flip - the row mirrored (the first lane with the last)

## Sub values

drunkX, drunkY, tipsyX, tipsyY - speed - how fast it moves (1 if not set)

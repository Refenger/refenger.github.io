# Strum Rows

A strum row is a lane of the chart as a whole: all of its strums together. Moving, scaling, turning or fading a strum row does the same to all of its strums (and their notes) around the row's middle. The values of a strum row are added on top of its strums' own values.

## Names

StrumRow&lt;n&gt; - the n-th lane of the chart, from 1: StrumRow1, StrumRow2...

## Group

\#strumrows - every strum row

\#StrumRow1, #StrumRow2, and so on - the individual strums in that row in lane order. Use this group in the Index field of Set Strum X/Y and Sway Strum X/Y to keep per-strum motion with any key count.

## Values

x, y - how far the row is moved from its place  
scaleX, scaleY - the row's scale, around its middle (the strums move apart and grow)  
angle - the row turned around its middle  
alpha - the row's opacity, times its strums' own

## `setObjectInterval(name: string, interval: number, modifier: string (optional))` { #setobjectinterval }

Sets a modifier of the strum row's interval: px added between each two of its strums (negative: closer together). Returns true if there was such an object.

## `getObjectInterval(name: string, modifier: string (optional))` { #getobjectinterval }

Returns the strum row's interval (px between its strums, added to the usual).

setObjectNoteAngle and getObjectNoteAngle also apply to a row, adding to each strum's note-head rotation. Their signatures are in Objects / Strums.

## Scroll speed

## `setScrollSpeed(row: number, speed: number)` { #setscrollspeed }

Sets the scroll speed of a lane (row: its number, from 1, as in StrumRow&lt;n&gt;). When the song is rewound, the chart's speed comes back. Returns true if there was such a lane.

## `getScrollSpeed(row: number)` { #getscrollspeed }

Returns the lane's scroll speed (nil: no such lane).

## Other

All the Object-Universal Functions work with them too.

# Easing

Easing turns time into progress: how something moves from its start to its end. It's used by ease, by focusCamera, by modchart functions and by events.

## `ease(style: string, easeIn: boolean, easeOut: boolean, t: number)` { #ease }

Returns the progress (0 to 1) at time t (0 to 1) with the easing. easeIn: slow at the start, easeOut: slow at the end, both: slow at both ends, neither: no easing (the progress is t). Back and elastic go past 1 and come back.

## Styles

linear - no easing  
sine - the softest curve  
quad - a little stronger  
cubic - stronger  
quart - stronger still  
quint - the strongest of the powers  
expo - very sharp  
circ - a circle's quarter  
back - goes a little past the end (or before the start) and comes back  
elastic - springs around the end  
bounce - bounces at the end

## In other functions

Functions that take a style and In / Out as separate arguments (focusCamera) work like ease. The modchart's easeModifier takes them as one string: the style with In, Out or nothing after it ("sineIn", "quadOut", "cubic" for both).

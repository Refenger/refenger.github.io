# Health

Health and its gain/loss rules belong to the active song. These functions are available to song, stage, global, note-type and event scripts. Outside a song, setters return false and getDeadCharacter returns nil. See Global Variables for the current values.

## Health bar

## `setHealth(value: number [0..100])` { #sethealth }

Sets the current health, clamped to 0..100. Returns true while a song is active.

## `addHealth(value: number [health points])` { #addhealth }

Adds health points, clamping the resulting health to 0..100. Negative values remove health. Returns true while a song is active.

## Gain and loss multipliers

## `setHealthGainMultiplier(value: number)` { #sethealthgainmultiplier }

Sets the multiplier for health gained from hits and holds. 1 is normal, 0 disables that gain; negative values are clamped to 0. The current value is healthGainMultiplier. Returns true while a song is active.

## `setMissPenaltyMultiplier(value: number)` { #setmisspenaltymultiplier }

Sets the multiplier for health lost from missed notes. 1 is normal, 0 disables that penalty; negative values are clamped to 0. The current value is missPenaltyMultiplier. Returns true while a song is active.

## Death character

## `setDeadCharacter(name: string)` { #setdeadcharacter }

Selects the death character by its asset name under assets/characters, not by a stage object name. Returns false if the character asset is missing or cannot be loaded, otherwise true.

## `getDeadCharacter()` { #getdeadcharacter }

Returns the selected death character's asset name, or nil outside a song.

## Seeking

Health, multiplier and death-character changes made by lane events are restored and replayed when seeking. Put timeline-dependent changes in onEvent so the same events can reconstruct them. Assigning the global variables does not call these functions: their values are refreshed before the next callback.

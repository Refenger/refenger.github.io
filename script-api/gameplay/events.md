# Events

Events are folders of assets/events (a data.json and a script). They're put on the chart editor's lane of events, or called by scripts. When an event happens, onEvent is called.

## Who gets onEvent

The event's own script gets onEvent for its own event only. Every other script (the song's, the global and local scripts, the stage's, the note types') gets onEvent for every event.

## The event table

{

    name: string - the event's name
    time: number - in milliseconds
    step: number - the song's step at that time
    column: number - its column on the lane of events, from 1 (0 for an event called by a script)
    values: table - its values by their keys

}

values has every value of the event's data.json: the ones not set have their defaults. A value of type time is always in seconds. If the event's object value is a group ("#name"), onEvent is called once for each object of the group, with values.object that object's name.

## Functions

## `triggerEvent(name: string, values: table (optional))` { #triggerevent }

Makes an event happen now: its script (and every other script) gets onEvent. values: the values by their keys, the ones not given get their defaults; a time value is in seconds. Events called from inside events can go 16 deep at most. Returns true if there is such an event with a script.

## `getEventArguments(name: string)` { #geteventarguments }

Returns a copy of the event's values as its data.json has them: a table of {key, name, type, default, ...} for each value. Nil: no such event.

## The song's lane events

Lane events are addressed by a handle, a stable positive integer for the current song session. It is not the event's array position or its id (the id is the event lane's column and can repeat). Handles are returned by addLaneEvent and included in each snapshot from getLaneEvents. Handles are reassigned when the song is loaded again.

## `getLaneEvents()` { #getlaneevents }

Returns a chronological array of event snapshots: handle, event, time (ms), id, values, units. Snapshots are copies; change an event with setLaneEventProperty.

## `getLaneEvent(handle: number)` { #getlaneevent }

Returns a copy of that event, or nil if its handle is no longer valid.

## `addLaneEvent(name: string, time: number (optional; milliseconds), values: table (optional))` { #addlaneevent }

Adds an event to the current song's timeline and returns its handle; nil if the event or its script is unavailable, the values don't match its data.json, or its time is before now. An omitted time means the current song position. Unspecified values use data.json defaults. Time-valued entries in values are seconds, as in triggerEvent.

## `setLaneEventProperty(handle: number, property: string, value)` { #setlaneeventproperty }

Changes one event field: "time" (ms, not before now), "event" (a valid event name), "values.&lt;key&gt;" (a field declared by that event), or "units.&lt;key&gt;" ("steps", "seconds", or nil to use seconds). Returns false for a missing handle or invalid change. A time-valued entry defaults to seconds; set its unit to "steps" to make it step-based.

## `removeLaneEvent(handle: number)` { #removelaneevent }

Removes that event from the current song's timeline. Returns false if the handle is invalid.

Changes are runtime-only and last until the song is loaded again. Added and edited events participate in timeline playback and seeking; removal is permanent for the current play session. Keep the handle returned by addLaneEvent if the script will edit or remove that event later.

Example:

```lua
local handle = addLaneEvent("Set Health", songPos + 1000, {health = 75})
if handle then
    local event = getLaneEvent(handle)
    setLaneEventProperty(handle, "values.health", 50)
end
```

## data.json

{

    "name": "My Event",
    "description": "What it does.",
    "values": [
        {"key": "strength", "name": "Strength", "type": "number", "default": 1}
    ]

}

Types of values: string, number, choice (a string, one of its "options"), bool, ease (an easing style), time (seconds, or steps in the editor; scripts always get seconds).

The Shaders group includes Tween Shader Property: it animates one uniform from its start value to its end value, without changing the shader's other values. Its Object field targets one object's shader values; when empty, the shared values are changed. Its time can be set in seconds or steps. Set, Bump, Shake, and Sway shader events also have this field.

The Utility group includes Create Text (makes and places a named text object on a camera) and Set Object Text (changes its text and restores the previous text when rewinding).

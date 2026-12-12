# Lua Functions

Basic functions explicitly exposed by ScriptAPI.environment. Standard libraries are listed in Lua Environment. Errors inside engine callbacks are handled as described in Errors and Debugging.

## `assert(value, message)` { #assert }

Returns its arguments when value is truthy; otherwise raises an error. message is optional.

## `error(message, level)` { #error }

Raises an error; level optionally selects the stack level reported.

## `ipairs(t)` { #ipairs }

Iterates consecutive integer keys starting at 1, stopping at the first nil.

## `next(t, key)` { #next }

Returns the next key and value in a table. Omit key to start; order is unspecified.

## `pairs(t)` { #pairs }

Iterates a table's keys and values in unspecified order.

## `pcall(f, ...)` { #pcall }

Calls f with protected error handling; returns success followed by results or the error.

## `xpcall(f, handler)` { #xpcall }

Calls f with an error handler; returns success followed by results or the handled error.

## `select(index, ...)` { #select }

Returns arguments from index onward, or the argument count when index is "#".

## `tonumber(value, base)` { #tonumber }

Converts a value to a number, or returns nil. base is optional.

## `tostring(value)` { #tostring }

Converts a value to a string.

## `type(value)` { #type }

Returns its Lua type name.

## `unpack(t, first, last)` { #unpack }

Returns table entries as multiple values; first defaults to 1 and last to the table length.

## `rawequal(a, b)` { #rawequal }

Compares values without invoking an equality metamethod.

## `rawget(t, key)` { #rawget }

Reads a table entry without invoking __index.

## `rawset(t, key, value)` { #rawset }

Writes a table entry without invoking __newindex; returns t.

## `setmetatable(t, mt)` { #setmetatable }

Sets a table's metatable and returns the table; protected metatables cannot be replaced.

## `getmetatable(value)` { #getmetatable }

Returns the value's metatable, or nil. This environment always returns nil for strings.

## `print(...)` { #print }

Writes values to the game's console/log.

## `require(name)` { #require }

Loads a Lua module from this script's own folder. Dotted names select subfolders. Absolute paths and parent traversal are rejected. Modules are cached per script; their code shares the script's environment.

## Time library

## `os.time(t)` { #os-time }

Returns a timestamp in seconds for the optional date table t; with no table, returns the current system time.

## `os.clock()` { #os-clock }

Returns approximate CPU time used by the process, in seconds.

## `os.date(format, time [Unix seconds])` { #os-date }

Formats a timestamp, or the current time if time is omitted. format is optional; "*t" returns a date table.

## `os.difftime(t2 [Unix seconds], t1 [Unix seconds])` { #os-difftime }

Returns the difference t2 - t1 in seconds.

# Lua Environment

Scripts run in Lua 5.1 (LuaJIT) in an environment of their own: they get the engine's functions, copied standard-library tables and the full love table. This is a separate script environment, not a security sandbox: love.filesystem and the other LÖVE APIs remain available. The restricted file helpers and require validate their own paths.

## Basic functions

assert, error, ipairs, next, pairs, pcall, xpcall, select, tonumber, tostring, type, unpack, rawequal, rawget, rawset, setmetatable, getmetatable (nil for strings), print, require (scripts of the script's own folder only), _VERSION, _G (the script's own environment).

## Environment variables

_VERSION: string - the Lua language version reported by the runtime.  
_G: table - this script's environment, not the engine's global table. Required modules use the same environment.

Individual basic-function signatures and behavior are in Lua Functions. The math, string, table, coroutine, utf8 and bit tables are shallow copies of the runtime libraries; their exact members follow the bundled runtime. The love table is shared directly with the engine.

## Libraries

math - the whole library  
string - the whole library  
table - the whole library  
coroutine - the whole library  
utf8 - the whole library  
bit - LuaJIT's bit operations  
os - only time, clock, date, difftime  
love - LÖVE 11.5, the whole of it

## Not there

load, loadstring, dofile, loadfile, setfenv, getfenv, collectgarbage, module, io, debug, package, and the rest of os (execute, remove, rename, exit, getenv...).

## Each script on its own

Every script (the song's, each global script, each note type's, each event's) has its own environment: its global variables aren't seen by the other scripts. The modules it requires share its environment.  
A stage's script.lua (an older kind of stage script) runs outside of this environment, with the whole game's Lua.

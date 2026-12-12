# Timers

Named one-shot timers owned by the script that creates them. Different scripts may use the same name independently. Available in songs and modchart previews; timers are discarded on song reload/exit.

## Clock and common rules

Every time value is in seconds of song time: at 2x speed a 1-second timer finishes in 0.5 real seconds. Timers freeze during pause, death, timeline seeking and intro/outro video screens. They run during the countdown and scripted intro cutscene, even while songPos is stationary. Seeking does not rewind or fast-forward timer values. Video generation uses the same fixed-step clock.

Names must be non-empty strings. Durations must be finite and greater than 0. Time setters accept finite non-negative numbers. Setters/control functions return true on success and false for a missing timer or outside a song; getters return nil for a missing timer. Invalid arguments raise an error. Reaching the duration stops a timer, marks it finished and calls its handler once. Handlers run before the script update(dt) callback, with current Script API globals.

## `createTimer(name, duration, start)` { #createtimer }

Creates a timer at elapsed time 0. start=true starts it immediately; omitted/false leaves it stopped. Returns false if this script already owns that name.

## `startTimer(name)` { #starttimer }

Continues a stopped timer. A finished timer restarts from 0. Starting an already running timer leaves its time unchanged.

## `stopTimer(name)` { #stoptimer }

Pauses the timer without clearing its elapsed time.

## `resetTimer(name, start)` { #resettimer }

Clears elapsed time and the finished flag. start=true runs it again; otherwise it stays stopped. Duration and handler are preserved.

## `destroyTimer(name)` { #destroytimer }

Removes the timer; its name can be reused. No completion callback is fired.

## `timerExists(name)` { #timerexists }

Returns whether this script owns a timer of that name.

## `isTimerRunning(name) / isTimerFinished(name)` { #istimerrunning }

Returns the corresponding boolean state. A manually stopped timer is not automatically considered finished.

## `getTimerTime(name) / setTimerTime(name, time)` { #gettimertime }

Reads/writes elapsed time. Values above the duration are clamped. Setting time clears the finished flag and preserves the running state. If running and set to the end, completion fires on the next timer update, not inside the setter.

## `getTimerDuration(name) / setTimerDuration(name, duration)` { #gettimerduration }

Reads/writes the duration. Changing it preserves the running state and elapsed time (clamped to the new duration), and clears the finished flag.

## `getTimerRemaining(name)` { #gettimerremaining }

Returns duration minus elapsed time, never below 0.

## `setTimerOnComplete(name, callback)` { #settimeroncomplete }

Assigns callback(name) to this timer. It replaces the default onTimerComplete callback for that timer; nil restores the default. The handler may restart, reset or destroy timers. Timers created inside it begin updating on the next frame. Callback errors are caught and printed.

## `onTimerComplete(name)` { #ontimercomplete }

Optional callback in the owning script (also supported in its returned exports table). Called when its timer finishes and no individual handler is assigned. Other scripts do not receive this notification.

## Example

```lua
function createPost()
    createTimer("intro", 2, true)
end
```

```lua
function onTimerComplete(name)
    if name == "intro" then
        endSongCutscene()
    end
end
```

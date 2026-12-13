# Song Functions

## `endSongCutscene()` { #endsongcutscene }

Ends the chart's scripted intro cutscene and starts the normal countdown. Enable Chart &gt; Other settings &gt; Has cutscene in the chart editor (hasCutscene in chart JSON). Until this function is called, song time, audio, note input, automatic singing, beat callbacks and chart events wait; scene animations, tweens and script update(dt) callbacks keep running. Use createPost() to set up the scene, then update(dt), timers or animation callbacks to finish it. Returns true once when ending an active cutscene, false otherwise; repeated calls do not restart the countdown. If an intro video is still playing, the countdown waits for it too. Camera/modchart preview and starting from the editor's current position bypass this cutscene. Ordinary playtesting from the beginning includes it.

Example: in createPost(), set a local elapsed variable to 0 and start character animations; in update(dt), add dt to elapsed and call endSongCutscene() when the scene is finished. With Has cutscene enabled, a script must call this function or the song will keep waiting.

Functions that tell where the song is. Most of it is in the global variables too (songPos, curStep, songBPM...), but the functions give the step and the beat with their fractions.

## `getSongPosition()` { #getsongposition }

Returns the song's position in milliseconds (the same as songPos).

## `getStep()` { #getstep }

Returns the song's position in steps, with its fraction (curStep is the whole number).

## `getBeat()` { #getbeat }

Returns the song's position in beats (4 steps each), with its fraction (curBeat is the whole number).

## `getBpm()` { #getbpm }

Returns the song's BPM at the current position (the same as songBPM).

## `getPlaybackRate()` { #getplaybackrate }

Returns the song's playback rate (the same as songPlayRate).

Outside of a song they return 0 (getPlaybackRate: 1).

## `seekSong(position [milliseconds])` { #seeksong }

Seeks the active song to an absolute timeline position, clamped to its duration. Updates audio, notes, events and onSeek callbacks. Returns false outside an active song. position must be finite. Seeking disables result saving. Do not call from onSeek.

## `setPlaybackRate(rate)` { #setplaybackrate }

Sets gameplay speed and audio pitch together, from 0.25 to 10. A successful change disqualifies the run from song records. Endless and an already-running video export retain their own timeline and return false for a rate change.

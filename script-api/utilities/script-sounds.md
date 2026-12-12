# Script Sounds

Additional audio files owned by the current song. Paths are relative to assets (for example sounds/Music.mp3). Enabled mods are resolved normally. Sounds pause with the game and navigation, follow song speed and master volume, and stop/release on leaving or restarting the song. These sources are for live playback; generated video audio currently includes the song tracks only.

## `createSound(name, path)` { #createsound }

Loads a streamed audio source. Replaces an existing sound with the same name only after loading succeeds. Returns true, or false and an error. Supports the audio formats LÖVE can decode.

## `playSound(name, position)` { #playsound }

Plays or resumes the sound. Optional position is in seconds inside the file. Returns whether the operation succeeded.

## `pauseSound(name)` { #pausesound }

Pauses the sound without rewinding it. Returns whether it exists.

## `stopSound(name)` { #stopsound }

Stops and rewinds the sound. Returns whether it exists.

## `seekSound(name, position)` { #seeksound }

Moves to position seconds inside the file without changing playback state. Returns whether the operation succeeded. Negative positions and positions at or beyond the file end are rejected.

## `setSoundVolume(name, volume)` { #setsoundvolume }

Sets a nonnegative volume multiplier. Effective volume is master volume multiplied by this value. Returns whether it succeeded.

## `getSoundTime(name)` { #getsoundtime }

Returns the position in seconds, or nil if missing.

## `getSoundDuration(name)` { #getsoundduration }

Returns the full file duration in seconds, or nil if missing.

## `isSoundPlaying(name)` { #issoundplaying }

Returns whether the source is currently playing.

## `destroySound(name)` { #destroysound }

Stops and releases a named source. Returns whether it existed.

## `getSoundSpectrum(name, count, position)` { #getsoundspectrum }

Returns count frequency bands from 20 Hz to 20 kHz, logarithmically spaced where FFT resolution permits, with disjoint FFT bins for each band, each from 0 to 1. count defaults to 64 and can be 1..256. Optional position is in seconds inside the file; by default the source's playback position is used. Values describe the source audio before volume multipliers. Only a small streamed audio window is decoded. Analysis resources are released on stop, destroy or when another sound is analysed. Returns nil and an error on failure.

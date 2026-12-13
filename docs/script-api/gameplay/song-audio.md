# Song Audio

Read decoded audio from the active song in gameplay or the Modchart Editor. Analysis does not change playback, volume or pitch. All positions and windows use milliseconds of the original song timeline, so songPos works at any playback rate and after seeking. Missing tracks or no active song return nil and an error message, except preloadSongAudio returns false and an error message. Invalid arguments raise an error.

track defaults to "Inst"; "Voices" and "Opponent" are also supported. The current difficulty's audio override is preferred, then the ordinary track, using the engine's mod resolution and OGG/MP3/WAV support. There is no automatic fallback between tracks. channel defaults to 0 (average all channels); 1..channels selects a single channel. Mono averaging can cancel opposite-phase stereo signals. position defaults to songPos. Samples outside the song are zero. Arrays are new Lua tables indexed from 1.

## Loading and metadata

## `preloadSongAudio(track)` { #preloadsongaudio }

Returns true on success. Decodes and caches the entire selected track once, shared by scripts in the current song. All analysis functions load it lazily too. Call in createPost to avoid decoding during gameplay. Long tracks consume memory proportional to their uncompressed PCM size. Repeated calls reuse the cache. Playback sources are unchanged.

## `releaseSongAudio(track)` { #releasesongaudio }

Releases a cached track; omitted track releases all cached analysis tracks. Returns whether anything was released. The next query decodes it again. The engine releases analysis data when leaving gameplay.

## `getSongAudioInfo(track)` { #getsongaudioinfo }

Returns a table with sampleRate (Hz), channels, sampleCount (frames per channel), duration (milliseconds) and bitDepth (bits per sample).

## Time-domain waveform and volume

## `getSongSample(track, position [milliseconds], channel)` { #getsongsample }

Returns one signed PCM sample in -1..1. Position is rounded down to a sample frame. This is instantaneous amplitude, not volume.

## `getSongWaveform(track, count, window [milliseconds], position [milliseconds], channel)` { #getsongwaveform }

Returns count peak amplitudes in 0..1 across a window centered on position, ordered from earliest to latest. Each bin is the maximum absolute sample in its interval. Defaults: count=24, window=100. count must be an integer in 1..2048; window must be positive, .01..10000. Windows shorter than count sample frames are expanded to count frames. Useful for waveform bars; no smoothing is applied.

## `getSongRMS(track, window [milliseconds], position [milliseconds], channel)` { #getsongrms }

Returns root mean square amplitude in 0..1 over a centered window; useful for average loudness and pulsing objects. window defaults to 50 and accepts .01..10000. At least one sample frame is analyzed. Zero padding at track boundaries is included in the average.

## `getSongPeak(track, window [milliseconds], position [milliseconds], channel)` { #getsongpeak }

Returns maximum absolute amplitude in 0..1 over the same centered window as getSongRMS. Defaults and limits are identical.

## Frequency-domain spectrum

## `getSongSpectrum(track, count, position [milliseconds], channel)` { #getsongspectrum }

Returns count frequency bands from 20 Hz to min(20000 Hz, Nyquist), ordered low to high and logarithmically spaced where FFT resolution permits. Each band uses separate FFT bins. count defaults to 24 and must be an integer in 1..256. Uses a centered Hann-window FFT of at least 1024 frames, expanded when needed to give every band its own bins, taking the strongest bin per band. Values are normalized logarithmic amplitudes in 0..1 with a -65 dB floor, not signed samples or physical loudness. No temporal smoothing is applied. Unlike waveform bins, these bins represent frequencies, not moments in time.

## Waveform bars example

Preload in createPost. Updating 20-40 times per second is usually enough. Anchor each bar at its bottom or adjust its Y when changing its height. Smooth the returned values in your own script; reset smoothing in onSeek if needed.

```lua
local wave = getSongWaveform("Inst", 24, 120)
if wave then
    for i = 1, #wave do
        local height = math.max(.001, wave[i] * 1.5)
        setObjectScaleY("bar" .. i, height, "base")
        setObjectY("bar" .. i, 725 - 274 * height, "base")
    end
end
```

## `getSongTrackVolume(track)` / `setSongTrackVolume(track, volume)` { #getsongtrackvolume }

Reads or changes the script gain multiplier (0 to 1) for Inst, Voices or Opponent. Default is 1. This multiplies the game's volume and preview mixer, and misses can still temporarily mute Voices. Missing tracks return nil from the getter and false from the setter. Video export uses the gains present when export starts.

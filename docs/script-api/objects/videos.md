# Videos

Script-created video objects. Positions and dimensions are pixels in the parent camera. Videos pause with the game and during song seeking; seeking the song does not automatically seek the video. Use onSeek(position) and seekVideo(name, position / 1000) to follow the song timeline.

## `createVideo(name: string, path: string, x: number, y: number, width: number (optional), height: number (optional), volume: number (optional))` { #createvideo }

Loads a video from inside assets (mods' assets too), e.g. "assets/videos/intro.ogv". It is paused when created; use playVideo to start it. If width and height are omitted, the video's original size is used; when only one is given, the other keeps the video's aspect ratio. volume is 0..1 and defaults to 1. Returns true if the file could be loaded. LÖVE supports Ogg Theora video; unsupported files are reported in the log.

addObject("intro", "camGame")  
playVideo("intro")

## `playVideo(name: string)` { #playvideo }

Starts or resumes a video. Returns true on success, false for a missing video.

## `pauseVideo(name: string)` { #pausevideo }

Pauses a video at its current position. Returns true on success, false for a missing video.

## `stopVideo(name: string)` { #stopvideo }

Pauses and rewinds a video to its beginning. Returns true on success, false for a missing video.

## `seekVideo(name: string, seconds: number)` { #seekvideo }

Seeks a video to seconds (not milliseconds). seconds must be non-negative. On success it forwards LÖVE Video:seek's return value (normally nil); false for a missing video or a non-video object.

## `getVideoTime(name: string)` { #getvideotime }

Returns a video's current position in seconds, or nil for a missing video.

## `setVideoVolume(name: string, volume: number)` { #setvideovolume }

Sets video volume from 0 to 1, multiplied by the game's master volume. Returns false for a missing video or a video with no audio track.

## `getVideoVolume(name: string)` { #getvideovolume }

Returns a video's volume from 0 to 1, or nil for a missing video.

## `isVideoPlaying(name: string)` { #isvideoplaying }

Returns whether a video is playing; false for a missing video or a non-video object.

## `setVideoLooping(name: string, loop: boolean)` { #setvideolooping }

Sets whether a video repeats when it ends. loop is a boolean; the default is false. Returns true on success, false for a missing video.

Videos are objects like sprites: add them to a camera with addObject, then move, scale, color, alpha and apply shaders using the Object-Universal Functions. The file is released with the song.

# Global Variables

Those are variables that the game defines for all scripts. They are updated right before every callback is called. If your script defines a variable with the same name, it will be overwritten. These values are snapshots, not setters; use the functions in Health to change health and its multipliers.

## Song position

songPos: number - song position in milliseconds  
curStep: number - song position in steps (a whole number)  
curBeat: number - song position in beats, 4 steps each (a whole number)  
curSection: number - song position in sections, 16 steps each (a whole number)

## Tempo

songBPM: number - the song's BPM at the current position (follows BPM changes)  
songPlayRate: number - the song's playback rate (1 is normal speed)  
crochet: number - length of one beat in milliseconds at the current BPM  
stepCrochet: number - length of one step in milliseconds at the current BPM

## Song info

songName: string - the song's name (its folder name)  
songDifficulty: string - the chart being played (its file name without .json, e.g. "hard")  
songLength: number - the song's length in milliseconds  
songMod: string - the name of the mod the song comes from

## Player stats

health: number - the player's health, 0 to 100  
healthGainMultiplier: number - multiplier for health gained from hits and holds (1 normal, 0 no gain)  
missPenaltyMultiplier: number - multiplier for health lost from missed notes (1 normal, 0 no penalty)  
score: number - the player's score  
misses: number - how many notes the player has missed  
combo: number - the current combo  
accuracy: number - the player's accuracy in percent, 0 to 100 (0 before any note is judged)

## Game state

botplay: boolean - whether botplay is on  
asOpponent: boolean - whether the player plays as the opponent  
gameMode: string - the game mode picked in the song selection ("normal", "zen", ...)  
playerCharacter: string - the object name of the player's character (e.g. "boyfriend"), can be used with object functions

## Settings

downscroll: boolean - whether downscroll is on  
middlescroll: boolean - whether middlescroll is on (the player's lanes in the middle, the others far off the screen)  
scrollSpeed: number - the scroll speed of the player's lane  
modchartsEnabled: boolean - whether modcharts are on in the settings  
shadersLevel: string - the shaders setting: "max" (all), "mid" (no heavy shaders) or "min" (no shaders)

## Screen

screenWidth: number - the game's screen width, always 1920 (whatever the window size)  
screenHeight: number - the game's screen height, always 1080 (whatever the window size)

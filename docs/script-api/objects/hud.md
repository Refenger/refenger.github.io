# HUD

The parts of the interface. The health bar's parts (HealthBar, the icons, ScoreText, TimeText) have x and y as how far each is moved from its usual place, so 0 is where it normally is.

## Names

HealthBar - the health bar (the icons on it move with it)  
PlayerIcon - the player's icon on the health bar  
PlayerIcon&lt;n&gt; - several characters on the player's side: their icons, numbered from 1 (the first one is on the bar's line)  
OpponentIcon - the opponent's icon on the health bar  
OpponentIcon&lt;n&gt; - several characters on the opponent's side: numbered from 1  
ScoreText - the line of misses, score and accuracy  
TimeText - the time left of the song  
Countdown - the countdown before the song (ready, set, go)  
RatingPopup - the judgements, combo and timing popping up on a hit (on camGame or hud, as the settings say)

## Groups

\#hud - the health bar, its icons, the texts and the countdown  
\#popup - the rating popup

## Functions

They have no functions of their own. Use the Object-Universal Functions to move, scale, turn, fade or tint them.

## Health values

See Health for setHealth, addHealth and the gain/loss multipliers. Moving or hiding HealthBar changes its appearance; health is controlled separately.

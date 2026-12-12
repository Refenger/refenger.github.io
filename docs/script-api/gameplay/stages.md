# Stages

## `switchStage(stageName: string)` { #switchstage }

Replaces the current stage with assets/stages/&lt;stageName&gt;. Its stage layers and stage script are loaded, and characters are placed on matching points in the new stage. Returns false if the stage is not found.

Call stage and character switching functions from onEvent when they must be reproduced after the song is sought. On a seek, the original scene is restored and lane events up to the target time are replayed in order.

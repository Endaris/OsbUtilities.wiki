You will receive an ExcessiveCommandCountWarning for all sprites that have an excessive amount of commands in relation to their command density.

This warning does exclusively target a performance consideration. Unlike other warnings there doesn't have to be nothing wrong with the sprite and its commands on a technical level.

### Background

osu! processes all commands of all active sprites at any given time. 

If a sprite with many commands is active for a long time it will contribute with many commands over a long duration of time. 

If you had two sprites instead with each lasting one half of the the active time and having one half of the commands, these two sprites will - combined - only contribute half as many commands over that same long duration of time.

This means that the effective load of a sprite with many commands can be reduced by splitting it into many sprites with less commands.

This warning serves as an indicator when you should consider splitting a sprite. The minimum Warning Level this appears at is Warning Level 2.

### Splitting the sprite
The way you should go about splitting the sprite depends on whether the sprite also has a FadeOutWarning or not.

If the sprite has a FadeOutWarning you should attempt to split the sprite into one sprite for each of its visible periods to reduce the active time even further.

If the sprite does not have a FadeOutWarning and you're using storybrew you can set the `CommandSplitThreshold` property of the sprite to the desired amount of commands. Storybrew will then attempt to split the commands among multiple sprites without causing visual changes. Note that this will only work if you have no conflicting commands and no triggercommands on the sprite.
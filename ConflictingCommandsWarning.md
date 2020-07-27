You will receive a ConflictingCommandsWarning for each command of a sprite that overlaps in time with a prior command of the same type.

Additionally you will also receive a ConflictingCommandsWarning of the highest level if a sprite has both 2d Move commands and 1d axis MoveX/MoveY commands. While they _can_ actually work together, it is never recommended to do so.

The warning level is calculated based on how much they overlap and how much % of the second command's execution are obstructed by the first command. The Warning Level is fixed to 4 for commands with the same start and end time.

### Sample

```
Sprite,Background,TopCentre,"SB\pix.png",0,0
V,0,129557,129607,2.6,23,2.6,23.7
V,0,129580,129630,2.6,23.7,2.6,32.8
V,0,129603,129653,2.6,32.8,2.6,25.5
V,0,129626,129676,2.6,25.5,2.6,38.1
V,0,129649,129699,2.6,38.1,2.6,37.4
```

Each command overlaps with the previous one. This usually leads to jittery and non-smooth changes for scale and V scale commands, teleports for movement commands and similar imaginable effects for other commands.

Similar to the RedundantTransformationWarning, this is also a warning that can appear in bulk at lower warning levels to indicate that a script is borked.


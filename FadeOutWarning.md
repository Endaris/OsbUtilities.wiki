You will receive a FadeOutWarning for all sprites that are invisible for an extended duration of their active time. Ideally the invisible time is 0 for all sprites.

The invisible in ms is calculated as follows:
```
(Last end time of all commands) - (First start time of all commands) - (Sum of all visible periods)
```

The warning level is calculated based on how long the invisible time is in total and how much time it makes up relative to the total active time of the sprite. Invisible sprites unnecessarily inflate the number of commands osu! needs to process. Sprites that are invisible at some point can also easily be split up into separate sprites, effectively reducing the amount of commands osu! needs to parse at a time. There can be various good reasons why sprites have to be invisible for some time. For this reason the warning level only escalates to higher levels once a certain threshold of its active time is passed. 

### Sample
Example:
```
Sprite,Foreground,Centre,"sb\g.png",0,0
 F,0,292015,,0.2236971
 C,0,292015,,255,109,43
 F,0,292015,292215,0,0.2236971
 M,0,292015,297159,207.7931,480,232.7931,17
 S,0,292015,297159,1.630606,1.281388
 R,0,292015,297159,0,6.283185
 P,0,292015,324940,A
 F,0,296159,297159,0.2236971,0
 F,0,310681,310881,0,0.2236971
 M,0,310681,316180,441.9575,480,435.9575,-33
 S,0,310681,316180,1.465531,1.609621
 R,0,310681,316180,0,6.283185
 F,0,315180,316180,0.2236971,0
 F,0,320348,320548,0,0.2236971
 M,0,320348,324940,598.2498,480,605.2498,-14
 S,0,320348,324940,1.102487,1.765255
 R,0,320348,324940,0,6.283185
 F,0,323940,324940,0.2236971,0
```
The sprite becomes invisible at 297159 and is unused until 310681. The same happens at 316180 and lasts until 320348.

The invisible time is `324940 - 292015 - (297159 - 292015 + 316180 - 310681 + 324940 - 320348) = 17690`. This makes up about 54% of the active time of the sprite and results in a Warning Level of 2. At 80% and above it would evaluate to Warning Level 5.

### Sample Fix

The sprite can be split into 3 sprites according to its visible time:
```
Sprite,Foreground,Centre,"sb\g.png",0,0
 F,0,292015,,0.2236971
 C,0,292015,,255,109,43
 F,0,292015,292215,0,0.2236971
 M,0,292015,297159,207.7931,480,232.7931,17
 S,0,292015,297159,1.630606,1.281388
 R,0,292015,297159,0,6.283185
 P,0,292015,297159,A
 F,0,296159,297159,0.2236971,0
Sprite,Foreground,Centre,"sb\g.png",0,0
 C,0,310681,,255,109,43
 F,0,310681,310881,0,0.2236971
 M,0,310681,316180,441.9575,480,435.9575,-33
 S,0,310681,316180,1.465531,1.609621
 R,0,310681,316180,0,6.283185
 P,0,310681,316180,A
 F,0,315180,316180,0.2236971,0
Sprite,Foreground,Centre,"sb\g.png",0,0
 C,0,320348,,255,109,43
 F,0,320348,320548,0,0.2236971
 M,0,320348,324940,598.2498,480,605.2498,-14
 S,0,320348,324940,1.102487,1.765255
 R,0,320348,324940,0,6.283185
 P,0,320348,324940,A
 F,0,323940,324940,0.2236971,0
```

Even though additional color and parameter commands need to be added, the total amount of commands osu! needs to process at any point in time is reduced. Only the commands of active sprites will be processed and the three sprites are never active at the same time.

### False positives

False positives typically only occur when a FadeOutWarning is paired with a low-level ProlongedActivityWarning and a command with an Easing:

```
Sprite,Background,Centre,"sb\flowey2.png",0,0
 F,2,307587,307637,0,1
 S,2,307587,307637,0.1,0.12
 C,0,307587,308387,64,255,63,243,65,255
 F,1,307637,308387,1,0
 S,1,307637,308387,0.12,0.2
 P,0,307637,308387,A
 M,19,307637,309137,412,121,318,135
 R,19,307637,309137,8.509709,3.953277
```

In this case the last Move and Rotate commands surpass the visible time of the sprite. Because of the easing, changing the endtime and endvalue would result in a different movement. For this reason the endtime cannot be reduced and the invisible time is necessary to achieve the desired visuals.

Furthermore all sprites that don't have any commands will get flagged with a level 5 FadeOutWarning. When the original background is added to the .osb in order to remove it but has no commands attached it will result in a false positive..
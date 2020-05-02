You will receive a ProlongedActivityWarning for all sprites that have commands before the start of their first visibility and past the end of their last visibility. 

The prolonged activity in ms is calculated as follows:
```
(Last end time of all commands) - (First start time of all commands) - ((Last end time of all fade commands) - (First start time of all fade commands))
```
Implicit fades are included in the calculation for the fade commands.
Ideally the prolonged activity is 0 for all sprites. 

The warning level is calculated based on how long the prolonged activity is in total and how much time it makes up relative to the total active time of the sprite. The warning level escalates to high levels quickly as sprite activity is one of the metrics most relevant for performance.

### Sample
Example:
```
Sprite,Background,TopCentre,"SB\pix.png",0,0
 M,5,8995,14008,541,82.33974,556,91
 M,5,14008,19021,556,91,541,99.66026
 M,5,19021,24034,541,99.66026,541,82.33974
 F,0,23165,,0.4
 C,0,23165,,0,0,0
 M,5,24034,29047,541,82.33974,556,91
 V,10,24035,24325,2,0,2,24
 M,5,29047,34060,556,91,541,99.66026
 M,5,34060,39073,541,99.66026,541,82.33974
 F,0,34731,,0
```

The sprite fades in for the first time at 23165. Commands before that cause the sprite to be active for a longer time than necessary. At least the first 2 movement commands should get removed and the third one should ideally start later.

The sprite fades out for the last time at 34731. Commands that last beyond that cause the sprite to be active for a longer time than necessary. The effect of the last movement command is only visible for a fraction of time. It should be checked whether it is possible to end it early to minimize the prolonged active time.

The prolonged activity of this sprite is `(39073 - 8995) - (34731 - 23165) = 18514`. As this makes up more than half the active time of the sprite, this would evaluate to a warning level of 5.


### False positives
You might often receive this kind of warning on low warning levels for sprites that use loops. 

Example:
```
Sprite,Foreground,Centre,"sb\lyrics\_024.png",0,0
 L,162170,4
  M,33,0,127,319.75,260.5,319.75,259
  M,33,127,254,320.75,259.5,319.25,259.5
  M,33,254,381,320.75,259.5,319.25,259.5
  M,33,381,508,319.75,259.5
  M,33,508,635,319.75,260.5,319.75,259
  M,33,635,762,320.75,259.5,319.25,259.5
  M,33,762,889,320.75,259.5,319.25,259.5
  M,33,889,1016,320.75,260.5,319.25,259
  M,33,1016,1143,320.75,259.5,319.25,259.5
  M,33,1143,1270,320.75,259.5,319.25,259.5
 F,0,162170,162370,0,1
 V,0,162370,,0.5,0.5
 F,0,164200,164400,1,0
 V,0,164200,164400,0.5,0.5,1,0
```
The endtime of the loop does not exceed the last fade out time of the sprite by more than the duration of one loop and the loop extends the active time by less than a second. In cases like this the warning level will always be low and the warning can be safely ignored.


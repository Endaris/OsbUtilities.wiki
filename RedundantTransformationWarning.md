You will receive a RedundantTransformationWarning for every command in a sprite that sets the value of the command to the same value it already had before. This warning is fixed at Warning Level 2 as redundant commands are obsolete and should thus be avoided according to the ranking criteria at time of writing.

Example:
```
Sprite,Background,Centre,"SB\pix.png",0,0
 F,0,0,1000,0,1
 F,0,1000,2000,1
 F,0,2000,3000,1,0
```

Cases like the one above can easily and often occur in both scripted storyboards and storyboards done with the design editor. They can generally be ignored.

This warning only becomes relevant when it appears several times on the same sprite. It can indicate that commands are added inside a loop when they should be added outside the loop instead or that the sprite should be checked for its state before adding commands. It will show up in bulk for cases like this:

```
Animation,Foreground,BottomRight,"sb\guyA\square.png",320,240,1,150,LoopForever
S,0,216110,,0.5
P,0,216110,,H
M,0,216110,216155,117,410
M,0,216155,216200,117,410
M,0,216200,216245,117,410
M,0,216245,216290,117,410
M,0,216290,216335,117,410
M,0,216335,216380,117,410
M,0,216380,216425,117,410,117,326
M,0,216425,216470,117,326
M,0,216470,216515,117,326
M,0,216515,216560,117,326
M,0,216560,216605,117,326
M,0,216605,216650,117,326
M,0,216650,216695,117,326
M,0,216695,216740,117,326
M,0,216740,216785,117,326
M,0,216785,216830,117,326
M,0,216830,216875,117,326,117,410
M,0,216875,216920,117,410
M,0,216920,216965,117,410
M,0,216965,217010,117,410
```

In this example the sprite was simulating a platformer, jumping up and down between platforms that scrolled in from the side. Instead of checking whether the sprite had to move in the first place, the sprite always got moved to where it was supposed to be regardless of its state, resulting in many many redundant commands.

Due to its special nature it can be worthwhile to particularly search for this warning as it can be easily missed when one is only looking for high warning levels.
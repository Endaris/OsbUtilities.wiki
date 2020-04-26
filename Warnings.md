### Dealing with warnings
Warnings are created independently for each visual element (Sprite, Animation) in the storyboard and they always come with a specific reference to a line in your .osb file. Use a text editor that comes with line numbers such as Notepad++ to inspect your storyboard.

Warnings are always insensitive to context. This means present warnings for the element aren't considered. As a result you will see often see many redundant warnings and sometimes even different warnings for the same line. Use the amount of warnings of a category in combination with the warning level to get an idea how severe an issue might be.

### Warning Level
Warnings come with a warning level that is supposed to give you a rough idea how bad an issue is. Warning levels currently range from 0 to 5 with 0 being most likely harmless and 5 being most likely severe.

Note that the warning level for each warning is calculated or set based on developer bias and does not represent an accurate value that you can truly rely on.

Some warnings will never show up with a high warning level, for example the `RedundantTransformationWarning`. The reason for that is that one redundant command on its own cannot be considered a big problem. This is why you should always check how often a certain warning shows up, even for smaller warning levels, because in big numbers it might be a big problem after all.
### Dealing with warnings
Warnings are created independently for each visual element (Sprite, Animation) in the storyboard and they always come with a specific reference to a line in your .osb file. Use a text editor that comes with line numbers and a line-jump feature such as Notepad++ to inspect your storyboard.

Warnings are always insensitive to context. This means present warnings for the element aren't considered. As a result you will often see many redundant warnings and sometimes even different warnings for the same line. Use the amount of warnings of a category in combination with the warning level to get an idea how severe an issue might be.

### Warning Level
Warnings come with a warning level that is supposed to give you a rough idea how bad an issue is. Warning levels currently range from 0 to 5 with 0 being most likely harmless and 5 being most likely "somewhat" severe.

Note that the warning level for each warning is calculated or set based on developer bias and does not represent an accurate value that you can truly rely on.

While a warning level of 5 showing up is probably bad, a storyboard that has warnings of this level can still be perfectly rankable. Always assess warnings based on their quantity across a sprite, its asset and the entire storyboard to find out whether the warnings relate to an actual problem. Similarly, high quantities of the same lower level warning will also hint at a problem being present, especially for [ConflictingCommandsWarning](https://github.com/Endaris/OsbUtilities/wiki/ConflictingCommandsWarning) and [RedundantTransformationWarning](https://github.com/Endaris/OsbUtilities/wiki/RedundantTransformationWarning).
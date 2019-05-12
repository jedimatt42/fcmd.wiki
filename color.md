## Syntax

`color <F> [B]`

## Description

Sets the color for text on the screen.

`F` - The foreground color

`B` - optional. The background color

In 9918 40 column mode, all characters on the screen share a single color attribute register. Changing the colors changes all characters and the border immediately.

In F18A 80 column extended attribute mode, there is a color attribute for each character. The color command changes the 'current' color attribute for the next text that will be display. It also changes the border color immediately.

## Examples

In 80 column mode to clear the screen and set the text color, it is best to set color first, then clear the screen so that all the whitespace takes on the new color attributes.

```
[1100.DSK1.]
$ color 1 7

[1100.DSK1.]
$ cls
```

You can use color in scripts to highlight parts of your output.

```
color 15 1
cls
color 1 15
echo /n [Warning]
color 15 1
echo Something to look at
```



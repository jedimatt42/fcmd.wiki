## Syntax

`echo [/n] [text]`

## Description

`/n` - optional. Suppress printing newline character after displaying text.

`text` - optional. Text to display. May contain spaces.

Output text to the terminal display. The terminal display understands ANSI CSI codes. The Force Command pre-process phase expands variables and interprets `\e` as `ESC` or ascii code 27. This allows embedding ANSI CSI codes in echo statements.

See the [internet](https://www.google.com/search?q=ansi+csi+sequences) for documentation on ANSI CSI codes.

## Examples

Simply text

```
[1100.DSK1.]
$ echo Hello There!
Hello There!
```

Move to the top row on the screen (1) and column 22. Then display a greeting

```
echo /n \e[1;22H
echo Greetings!
```

Display the value of a variable

```
echo $(VARNAME)
```


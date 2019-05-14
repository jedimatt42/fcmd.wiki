## Syntax

`type [/ansi] <filepath>`

## Description

Display the contents of a DISPLAY type file to the terminal screen.

`/ansi` - Open the file in FIXED mode, do not output additional newline character for each record, and stop if CTRL-Z character is encountered.

`filepath` - Name of file in current directory, or full path to file to display.

By default the file is opened in DISPLAY VARIABLE record format. No restriction is placed on the record length. Each record is copied to the terminal, and a newline is emitted. 

DISPLAY FIXED files are supported using the /ansi option. 

## Examples

Display a foreign ANSI file hosted on a web server

```
[1000.TIPI.]
$ type /ansi PI.HTTPS://someart.com/ANSI.txt
```

Display a README file from a floppy

```
[1100.DSK1.]
$ type README
```
## Syntax

`dir [/w] [path]`

## Description

list the contents of a directory. 

`/w`   - optional. Format listing into simple columns of file names

`path` - optional. Full or relative path to directory or file pattern.
         Wildcard '*' may be at beginning or end of name but not both.
         Examples: DSK1.*BAS, DSK1.MUNCHM*, TELN*, *S

The column output mode displays only the filenames, and adapts to 40 or 80 column screen mode automatically.

Normal output mode lists a somewhat traditional TI catalog file, with drive information including volume name, and drive usage, followed by files details.

File details include the 10 character name, file type, record length (if appropriate) and logical sector count.

File type abbreviations:
* `DIS` - Display (ascii data records)
* `INT` - Internal (binary data records)
* `VAR` - Variable record lengthDisplay type files are abbreviated `DIS`
Display type files are abbreviated `DIS`

* `FIX` - Fixed record length
* `PROGRAM` - Memory image dump
* `DIR` - Directory

## Examples

To list the current directory

```
[1100.DSK1.]
$ dir
```

To list DSK1 on an alternate device

```
[1100.DSK1.]
$ dir 1000.DSK1.
```




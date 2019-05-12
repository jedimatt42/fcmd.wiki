## Syntax

`copy <filename> <path>`

## Description

`filename` - name of file to copy

`path` - destination directory to copy to

Copy a single file from the current working directory to the target path.

Note: unlike MSDOS, you currently cannot specify a new name for the file, so the destination path must be a directory.

## Examples

To copy a file QUEST from DSK1. to a TOD folder on TIPI

```
[1000.TIPI.]
$ cd 1100.DSK1.

[1100.DSK1.]
$ copy QUEST TIPI.TOD.
```

## Syntax

`copy <fileset> <path>`

## Description

`fileset` - Path and file pattern for source files to copy.
            Wildcard `'*'` may be at beginning or end of name but not both.
            Examples: `DSK1.*BAS`, `DSK1.MUNCHM*`, `TELN*`, `*S`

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

## Syntax

`cd <path>|..`

## Description

Change the current working directory. 

`<path>` may be relative to the current directory, or a fully qualified path. 

If in a subdirectory, `cd ..` will return to the immediate parent directory. 

## Examples

Change from TIPI.GAMES back to TIPI.

```
[1000.TIPI.GAMES]
$ cd ..

[1000.TIPI.]
$
```
or
```
[1000.TIPI.GAMES]
$ cd TIPI.

[1000.TIPI.]
$
```

Sometimes you have more than one device with the same name in your system. For instance, you might have DSK1. mapped on the TIPI to a folder, and a floppy in your TI Floppy Disk Memory system.  To set the current working directory to your floppy use a crubase to qualify the path.

```
[1000.DSK1.]
$ cd 1100.DSK1.

[1100.DSK1.]
$
```

If a path is not crubase qualified then the device with the lowest crubase is selected.

```
[1100.DSK1.]
$ cd DSK1.

[1000.DSK1.]
$
```




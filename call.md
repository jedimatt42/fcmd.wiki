## Syntax: 

`call <filepath>`

## Description

Runs a script.

`<filepath>` may be the name of a file in the current working directory, or a fully qualified path starting with the device path.

Scripts should be in DISPLAY VARIABLE 80 format.  Commands and prompts are not displayed when run from scripts. Scripts may call other scripts. Special commands `goto` and defining labels are only supported in scripts.

Special file: `AUTOCMD` - First drive will be scanned for existance of `AUTOCMD`. If present it will run.
Some behavior changes when `AUTOCMD` is found:
 * startup banner is suppressed.
 * initial `tipibeeps` sound is suppressed.

## Examples

Run the script DSK1.MENU

```
[1100.DSK1.]
$ call MENU
```

Run a native txt (MENU.TXT) file from a directory on TIPI as a script

```
[1000.TIPI.]
$ call TIPI.SCRIPTS.MENU/TXT
```

Run a native txt file script hosted on a web server

```
[1800.IDE1.]
call PI.HTTPS://myserver.com/bestscriptever.txt`
```

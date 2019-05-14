## Syntax

`tipimap [/c] [auto (on|off)] [<drive> [<path>]]`

## Description

Manage the TIPI DSK and URI mapping configuration. 

`/c` - clear a given mapping
`drive` - the name of the mapping to display or update
`path` - the value when setting a mapping

Intended to be useful in scripts to set mappings appropriate for specific applications. 

## Examples

To display all your mappings

```
[1000.TIPI.]
$ tipimap
DSK1 => TIPI.FUN.
DSK3 => TIPI.BACKUPS.
URI1 => PI.HTTPS://somwhere.great.com/
```

To clear the URI1 mapping

```
[1000.TIPI.]
$ tipimap /c URI1.
```

To set a URI mapping

```
[1000.TIPI.]
$ tipimap URI1 HTTPS://somewhere.great.com/
```

To turn on auto mapping when a PROGRAM image is loaded from a directory

```
[1000.TIPI.]
$ tipimap auto on
```

In a ARTIST script to make launching TI Artist easier

```
tipimap DSK1 TIPI.DISKS.INCSEBOT.
tipimap DSK2 TIPI.IMAGES.
fg99 TIXB_G
```


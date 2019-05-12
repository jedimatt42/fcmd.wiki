## Syntax

`checksum <file>`

## Description

16 bit checksum of a file in the current directory

Useful for verifying copy results from untested devices.

## Examples

```
[1800.TIPI.]
$ checksum TREASURE
checksum: FC4A

[1800.TIPI.]
$ copy TREASURE WDS1.

[1800.TIPI.]
$ cd WDS1.

[1000.WDS1.]
$ checksum TREASURE
checksum: FC4A
```


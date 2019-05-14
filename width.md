## Syntax

`width (40|80)`

## Description

Change the display mode between TMS9918 40 column mode, or F18A extended attribute 80 column mode.

Force Command will detect the best display mode available on startup and select it by default.

Attempting to switch to 80 column mode without an F18A will be rejected.

## Examples

```
[1100.DSK1.]
$ width 40
```

```
[1100.DSK1.]
$ width 80
```
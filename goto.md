## Syntax

`goto <label>`

## Description

Jump to the line following a label in a script.

`label` - the label name in the script to jump to. The name does not include the colon used when declaring a label. Names must be alpha numeric and are limited to 10 characters.

Labels may be defined before or after goto statements that use them.

## Examples

```
LONE:
echo At LONE
readkey K
if $K == 2 then goto LTWO
goto LONE
LTWO:
echo Made it to LTWO
```
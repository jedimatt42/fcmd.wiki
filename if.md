## Syntax

`if [not] <lvalue> == <rvalue> then <command>`

## Description

Run command if the condition is true.

`not` - optional. Negates the conditional expression.

`lvalue` - first string to compare

`rvalue` - second string to compare

`command` - command to run.

The conditional statement will execute the command if `lvalue` and `rvalue` match exactly. Or, when including `not` the command wil be run if `lvalue` and `rvalue` do not match.

## Examples

```
BEGIN:
readkey K
if $(K) == 1 then goto LONE
if $(K) == 2 then load $(SOMEFILE)
if not $(K) == Q then goto BEGIN
```

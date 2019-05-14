## Syntax

`readkey <varname>`

## Description

Set the given variable to the value of the next key pressed by the user.

`varname` - Name of the variable to store keypress into.

The variable will hold the single character string value of the key. If the user presses 1, then the variable will hold the string `1`

Upper and lower case letters are distinguished, however the behavior for ALT and CTRL keys is undefined.

## Examples

If the user presses 'L' with shift or the capslock on: 

```
[1100.DSK1.]
$ readkey KEY

[1100.DSK1.]
$ env
KEY=L
```
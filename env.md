## Syntax

`env`

## Description

Displays a list of currently set variable names and their values.

Variable names are case sensitive and are limited to 10 characters and the names must contain only alpha-numeric characters `[a-zA-Z0-9]`. The value of a variable is limited to 80 characters.

Variables can be set using the assignment operator `=`

`<name> = <value>`

```
PLAYER1=Fred Flinstone
```

## Examples

Set a variable and then see it in the list of variables, with possibly some other variables 
already defined.

```
[1100.DSK1.]
$ TESTVAR=Hello World

[1100.DSK1.]
$ env
GAMES=TIPI.GAMES.EA5
TESTVAR=Hello World
K=1
```
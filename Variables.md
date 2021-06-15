# Force Command Environment Variables

## System Variables

### CLOCK

Set the device for reading date and time.

`CLOCK` may be set to one of the following values:

* PI.CLOCK - TIPI network time
* CLOCK - Corcomp compatible clock
* IDE.TIME - IDE controller running Fred Kaal's DSR
* MBP - MBP and MBPII real time clock boards

An attempt is made to auto-detect the clock on startup. If it succeeds, the
`CLOCK` variable will be set. If you have more than one clock, this may still
be overridden by setting the variable.

Note: MBP/MBPII is limited, and does not track current year.

### PATH

Define the search path for scripts and executables used when the given command is not a built-in command.

Path entries are separated by a semicolon `;` and should be full devicename and directory paths ending in a period. Force Command paths with crubase prefix is also supported.

(Update: the trailing `.` period is now optional.)

```
PATH=DSK5.;TIPI.BIN.;TIPI.FC.BIN;1000.DSK4.;
```

### PROMPT

Allows customization of interactive command prompt. Various escape codes allow substitution of specific values.

| Code | Description |
| ---- | ----------- |
| \c | crubase followed by a '.'
| \p | drive and directory (includes trailing '.')
| \b | backspace
| \g | greater than symbol '>' (this is escaped in MS-DOS cause they support redirects... maybe someday I will too)
| \n | new line
| \r | pipe `|` (cause MS-DOS supports process redirects... maybe late 2021 for me)
| \s | space ' '
| \t | 12 hour clock with am/pm (hint if you don't want the AM PM, use 2 backspaces)

Example:

```
PROMPT=\p\g
```

produces a prompt like:

```
DSK1.>
```

If not set, the prompt behaves like it is set to `[\c\p]\n$\s`, which looks like:

```
[1100.DSK1.]
$
```

### XBMOD

Control module loaded by XB command. See [XB](Commands#run-xb-program) for usage details.

### XBADDR

Control module entry point for XB command. See [XB](Commands#run-xb-program) for usage details.

# Force Command API

Force Command exposes many useful ROM routines to extension programs, so that they may act something like a BIOS. Programs using these routines can participate in the current 80 or 40 column screen setup, and cooperate with the force command system.

There are example programs and build systems in the repository [jedimatt42/fcmd](https://github.com/jedimatt42/fcmd/examples).

## Calling API Functions

The API uses the tms9900-gcc calling convention. In this convention, parameters are passed in the current workspace as R1 through R5, and return values are found in R1.

R10 is the common gcc stack pointer. It can be shared or your function can save and restore it before returning.

R11 is the return address back into Force Command.

The entry point and bank switching addresses are stored in a table in bank 0 of the cartridge ROM.

Starting at bank 0, address 0x6080.

The first entry is a trampoline function name FC_SYS. This is passed the table entry address of the desired API call as R0. Then called with the parameters in subsequent registers. This function handles the cartridge rom bank switching requirement and indirection to get to the requested API function, calls it, and then restores back to bank 0 and returns to the calling program.R

A wrapper macro has been created for tms9900-gcc, along with symbol names for each of the API function index values, so calling an API function is just like calling any other function in gcc. For instance, the following accesses the TPUTS function passing "Hello World and a newline to print to the terminal:

```C
  fc_tputs("Hello World\n");
```

In assembly, this would be

```tms9900
FC_SYS      EQU >6080
FC_TPUTS    EQU >6086

HELWOR      TEXT 'Hello World\n'
            BYTE 0
            EVEN

;... call the tputs function
            LI R0, FC_TPUTS    ; load target API function
            LI R1, HELWOR      ; param1 points to Hello World data
            LI R9, FC_SYS      ; load api trampoline
            BL *R9             ; call api trampoline
```

Assembly Note: all registers are used and consumed by the gcc calling convention. If your caller requires preserving specific register values, then you need to store them yourself.

## fc_display_info - fetch display characteristics from system

Signature: `void fc_display_info(struct DisplayInformation * info)`

Reads from the system the details about the display.

types:

DisplayInformation:

- int isPal - 1 == console is a 50hz system, 0 == console is 60hz wrt VDP interrupt.
- int vdp_type - indicate VDP processor type:
  - 0xF18A == Matthew Hagerty's F18A,
  - 0x9958 == Yamaha Y9958,
  - 0x9938 == Yamaha Y9938,
  - 0x9918 == TMS9918, TMS9918A, TMS9928, TMS9929
- int displayWidth - 40 or 80 column display
- int displayHeight - 24, 26, or 30 row display

## fc_getstr - read string from terminal input

Signature `void fc_getstr(char* var, int limit, int backspace)`

Read text input from user. The cursor appears at the current screen location.

- char* var - the buffer to receive user input into. If index 0 of the buffer is not 0, then the buffer is displayed for editing.
- int limit - the maximum length of the buffer `var`
- int backspace - if 0, the left arrow moves without erasing. if 1, left arrow acts as backspace.

## fc_tputc - write single character to terminal

Signature: `void fc_tputc(int c)`

Output a single character to the ANSI soft terminal. See section [ANSI Terminal](#ansi-terminal) for details on how terminal interprets characters.

- int c - character to display - byte value in LSB

## fc_tputs - write string to terminal

Signature `void fc_tputs(const char* str)`

Output the sequence of characters in the null terminated c-string 'str'. See section [ANSI Terminal](#ansi-terminal) for details on how terminal interprets characters.

- const char* str - address of 0 terminated byte sequence to display

## ANSI Terminal

Enhanced screen output capabilities exist by utilizing standard ANSI display sequences to manipulate color (if using supported F18A display hardware), display location, and special characters from IBM terminal graphics or formally codepage-437 character set.

Common ANSI commands include but are not limited to:

- change color: `0x27 '[' '3' '0' ';' '1' '0' '6' 'm'`
- move cursor to top left corner: `0x27 '[' '1' ; '1' 'H'`
- clear screen: `0x27 '[' '2' 'J'`


## TODO: Add all the api calls.

# Executables

## Command executables

Command executables are program images designed to co-operate with the environment setup by Force Command. Force Command API will be available to these executables so they can use the same terminal input/output and leverage the disk io and other features built into Force Command.

They should be AORG 0xA000 binaries, and can use the upper 24K memory expansion fully.

The 6 byte program header is different:

Force Command may itself use SAMS, so executables must cooperate by allocating pages through the API. Both load types, `Simple Image` and `SAMS Image` will allocate loaded pages into SAMS. If SAMS is not present, or not enough pages remain, then `SAMS Image` programs will fail to load.

### Executable Image Loading

The first word flags the file as a Force Command program. It must have the value: 0xFCFC
The second word (not implemented yet) should be set to the number of sequential SAMS 4K pages to load. If this is 0x0000, then 6 pages are allocated and filled into the upper memory expansion. If no SAMS is present, then those 6 pages are already there by virtue of the stock 32k expansion.
The third word is the return flag. If the value is 0xFCFC then Force Command will *not* reset the screen when the program returns.
The fourth word is the start address. Force Command will branch and link `BL` to this address. Register usage is the same for Simple Image Load Type. This address must be within the first 6 SAMS pages, as mapped into the upper 24K, so between 0xA000 and 0xFFFF.

Note: the header is loaded into 0xA000 along with the rest of the executable binary.

| register | purpose                                     |
| -------- | ------------------------------------------- |
| R1       | address of command arguments, & return code |
| R10      | gcc stack                                   |
| R11      | return address to Force Command             |
| WP       | 0x8300                                      |

Executables may use any of workspace 0x8300. Disk IO routines internal for ForceCommand will also use scratchpad >8320 - >832F for additional info pointer in Level 2 IO routines. 0x83A0 to 0x83AA are also used by DSR calls. GPLWS 0x83E0 - 0x83FF may also be used by some Force Command routines.

Upon return to Force Command, an executable must return to the address in R11 when the command was entered. R10, the stack pointer, must be equal to the same value on entry as well.

### Executable Memory usage

If only 32K expansion memory is available, then only one executable program may be loaded, meaning the API `fc_exec` may not be used to run other executables.
Only executables with a SAMS page count of 0 will be executed.

If SAMS is present, then executables may load other executables with the `fc_exec` command. When this happens, new pages are allocated, and mapped in. When the executable returns to Force Command or a prior executable the pages are freed, and the previous set of pages are mapped back in.

If the executable sets the SAMS page request flag, then the specified number of 4k pages will be loaded into SAMS sequentially from the executable file. When complete, the flag will be updated to hold the base page number. This will be used when calling functions declared for bank switching. Use the following macro to declare a function:

`FC_SAMS_BANKED(bank_id, returntype, function_name, param_signature, param_list)`

or 

`FC_SAMS_VOIDBANKED(bank_id, function_name, param_signature, param_list)`

Example:

```c
FC_SAMS_BANKED(0, int, refresh_title_screen, (int bgcolor, int fgcolor), (bgcolor, fgcolor));
```

An inline wrapper will be created to use for banked switch calls, or the optimizer will remove the overhead if calling from the same bank.

```c
int refresh_title_screen(int bgcolor, int fgcolor);
```

Your actual function should be declared with the `FC_SAMS` macro that puts a bank based prefix on the function name.

Bank switching will use a trampoline routine in the cartridge rom bank 0. Calling the functions
with the `bank_` prefix will allow normal calling. You will have to define MYBANK in your calling context so the call can capture what bank to return to when the routine is done.

These routines will assume that the code in the executable is designed to load as overlay from `>A000 - >BFFF`, an 8K chunk. When paging, 2 consecutive pages will be mapped. >C000 -> >FFFF are left untouched. 

SAMS executables should link `.text` segments/code into `>A000 - >BFFF`, `.data` and `.bss` segments should be linked into the remaining 16k at `>C000`. The loader will complete with the first 2 pages mapped into `>A000`, and the last 4 pages mapped into `>C000`

# PATH

Commands are searched for binary files PROGRAM images in disks and directories denoted by the PATH environment variable.

For example, a path defined as `DSK5`, `TIPI.FC`, and `IDE1.BIN` joined with semicolons `;` would look like:

```bash
PATH=DSK5;TIPI.FC;IDE1.BIN;
```

Programs are searched for left to right through the directories in the PATH.

## API

The indirection handle for the API will be placed in lower expansion memory at 0x2000. You can call Force Command API functions by placing the arguments sequentially in registers from R1 up to however many arguments are required. R10 should be set to a stack pointer that can be used by the functions. When called, an executable inherits a valid value for R10. Set R0 to the index of the API to call, and `BL @>2000`.

See examples folder for API guidance by language.

For GCC, there are inline function stubs that can be included and then called. For TMS9900 assembly, there is an equates file that can be included with COPY, and examples of how to make calls.

( Gotta start somewhere )

## VDP Memory Map

In 80x30 F18A mode, Force Command utilizes extended color attributes, and some fast scroll code for the F18A.

| Address | Size in bytes | Description         |
| ------- | ------------- | ------------------- |
| 0x0000  | 0x0960        | Image table         |
| 0x0960  | 0x00A0        | /free space-------/ |
| 0x0A00  | 0x0100        | Sprite table        |
| 0x0800  | 0x0800        | Sprite patterns     |
| 0x1000  | 0x0800        | Pattern table       |
| 0x1800  | 0x0960        | Color attributes    |
| 0x2160  | varies        | /free stack ------/ |
| 0x3FF8  | 0x0008        | Nanopeb stats       |
| 0x4000  | 0x0034        | Fast scroll routine |

Note: sprite pattern overlaps with sprite table, and image table. You can use the tail
end of the sprite pattern without conflict. Table entries 20 - 39 and 60 - 255 may be used.

Depending on your disk devices, there may be VDP stack allocations from 0x4000 downward.

In 40 Column mode:

| Address | Size in bytes | Description         |
| ------- | ------------- | ------------------- |
| 0x0000  | 0x03C0        | Image table         |
| 0x03C0  | 0x0440        | /free space-------/ |
| 0x0800  | 0x0800        | Pattern table       |
| 0x1000  | varies        | /free stack ------/ |
| 0x3FF8  | 0x0008        | Nanopeb stats       |
| 0x4000  | 0x0034        | Fast scroll routine |

9938/58 80x26.5 mode:

| Address | Size in bytes | Description         |
| ------- | ------------- | ------------------- |
| 0x0000  | 0x0870        | Image table         |
| 0x0870  | 0x0790        | /free space-------/ |
| 0x1000  | 0x0800        | Pattern table       |
| 0x1800  | varies        | /free stack ------/ |
| 0x3FF8  | 0x0008        | Nanopeb stats       |
| 0x4000  | 0x0034        | Fast scroll routine |

IO Buffers

* lvl2 IO buffer and IO buffer merge -> IO buffer
* IO Buffer holds 17 sectors or 0x1100 bytes.
* locations are common for 40 and 80 column modes.

| Address | Size in bytes | Description         |
| ------- | ------------- | ------------------- |
| 0x2160  | 0x010A        | PAB                 |
| 0x2300  | 0x0100        | IO name buffer      |
| 0x2400  | 0x1100        | IO Buffer           |
| 0x3500  | 0x0100        | redo buffer         |
| 0x3600  | varies        | /free stack ------/ |

Note: VDP RAM redo buffer is only used if no SAMS is present

## CPU RAM Memory Map

Force Command resides in Cartridge ROM space and the RAM usage varies if SAMS is present.

32K Systems:

| Address | Size in bytes | Description              |
| ------- | ------------- | ------------------------ |
| 0x2000  | 0x0400        | System global variables  |
| 0x2400+ | varies        | Environment Variables    |
| -0x3FFF | varies        | System stack             |
| 0xA000  | 90(temporary) | command line edit buffer |
| 0xA000  | varies        | executable space         |

If SAMS is available, then a 4K page is used at 0xA000 for command history. This is paged out when executables are loaded.
Also when SAMS is available, executables are loaded into SAMS pages sequentially. Additional SAMS pages may be allocated by the executable.

SAMS page map:

| Page | Address       | Purpose                    |
| 0    | 0x2000        | Force Command runtime data |
| 1    | 0x3000        | Force Command stack        |
| 2,3  | 0xB000-0xCFFF | command history            |
| 4    | 0xA000        | command line edit buffer   |
| 4-9  | 0XA000-0xFFFF | ED file buffer             |
| 4+   | 0xA000        | executable space           |

The command line editor, and ED command free their pages when not active. The command line editor is not active between pressing ENTER and prompting again for another command.

Note, when the LOAD, FG99, or XB commands are used to run a legacy EA5 program, the standard SAMS mapping is set.

EA5 SAMS map:

| Page | Address |
| 2    | 0x2000  |
| 3    | 0x3000  |
| 10   | 0xA000  |
| 11   | 0xB000  |
| 12   | 0xC000  |
| 13   | 0xD000  |
| 14   | 0xE000  |
| 15   | 0xF000  |

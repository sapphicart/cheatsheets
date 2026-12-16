# WinDbg Cheatsheet

WinDbg is the Windows Native Debugger. Listing some commands to make our life easier while debugging. 

_Command letters are written in bold to make them easy to remember._

## Basic commands:

Reload symbols:

```
.reload
.reload /f
```
Stop the running process with **q**uit:

```
q
```
Restart the running program:
```
.restart
```
Make the execution **g**o:
```
g
```

## Breakpoint commands:

Set **b**reak**p**oint at the program entry (this will most likely call a library function instead of `main()` itself):
```
bp $exentry
```
Set **b**reak**p**oint at a specific function entry:
```
bp Fibber!main
```
Show defined breakpoints with **b**reak**point **l**ist:
```
bl
```
Remove breakpoints with **b**reakpoint **c**lear:
```
bc <breakpoint number given by bl>

bc 2
```
Setting **b**reak on **a**ccess:
```
ba <access type> <data size> <address>

ba w 4 000000000014fdf4

access type == w (write)
data size == 4 (bytes)
address == memory loc
```
Hardware break on **e**xecute:
```
ba e 1 0000000140001050
```
If future symbol is known, set a **b**reak **u**ndefined:
```
bu KmdfHelloWorld!DriverEntry
```

Enable and Disable breakpoint with **b**reakpoint **e**nable and **d**isable:
```
be <breakpoint number given by bl>
bd <breakpoint number given by bl>
```

## Set Exception family of commands:
Used to break when a particular event occurs. Break on module load with **s**et e**x**ception **l**oa**d** or ignore with **s**et e**x**ception **i**gnore:
```
sxe ld
sxi
```
`sxe` commands takes option parameters e.g. print information about the last event that occured:
```
sxe -c ".lastevent" ld
```
Don't stop execution, just notify us:
```
sxe -c "lastevent ; g" ld
```

## View and modify registers:

View **r**egisters:
```
r rax, rsp, bl, r11d
```
Modify **r**egisters:
```
r rax = 0xbeef, rbx = 0xdeadfacebeefd00d, bl = 0x0f
```

## View memory:

View a specific point in memory with **d**isplay family of commands:

| Command | Display |
|---------|---------|
| `da`    | ASCII characters|
| `db`    | Byte values and ASCII characters|
| `dc`    | Double-word values (4-bytes) and ASCII characters|
| `dd`    | Double-word values|
| `dD`    | Double-precision floating-point numbers (8-bytes)|
| `df`    | Single-precision floating-point numbers (4-bytes)|
| `dp`    | Pointer-sized values|
| `dq`    | Quad-word values|
| `du`    | Unicode characters|
| `dw`    | Word values (2-bytes)|
| `dW`    | Word values (2-bytes) and ASCII characters|
| `dyb`   | Binary values and byte values|
| `dyd`   | Binary values and double-word values (4-bytes)|  

```
db <address> L<number>

db rsp L6
```
View local variables with **d**isplay **v**ariable:
```
dv 
```
View structure with **d**isplay **t**ype:
```
dt <structure type>
dt nt!_EPROCESS

dt -r<recursive depth> <structure type> 
dt -r2 nt!_EPROCESS

dt <structure type> <address>
dt nt!_EPROCESS ffffb38b26516340
```
Modify memory with **e**dit:

| Command | Display |
|---------|---------|
| `ea`    | ASCII string (not NULL terminated)|
| `eb`    | Byte values|
| `ed`    | Double-word values|
| `eD`    | Double-precision floating-point numbers (8-bytes)|
| `ef`    | Single-precision floating-point numbers (4-bytes)|
| `ep`    | Pointer-sized values|
| `eq`    | Quad-word values|
| `eu`    | Unicode string (not NULL terminated)|
| `ew`    | Word values (2-bytes)|
| `eza`   | NULL-terminated ASCII string|
| `ezu`   | NULL-terminated Unicode string| 
```
> eb rsp 0x11 0x22 0x33 0x44
> db rsp L4
0x11 0x22 0x33 0x44
```

## Stack commands:
Get stac**k** backtrace:
```
k
```

## Stepping into, over, and out:
Take a single ste**p** over the call instructions, similar to `ni` in GDB:
```
p

p <number of instructions to step over>
p 5

pa <address or symbol to step to>
```
Step into or **t**race into the instructions, similar to `si` in GDB:
```
t

t <number of instructions to step into>
t 5

ta <address or symbol to trace into>
```

Step out or **g**o **u**p the function, similar to `fini` in GDB:
```
gu
```

## List modules:
View loaded modules with **l**ist **m**odules:
```
lm

// userspace only
lm u

// kernel space only
lm k

// filesystem path
lm f

// combine the above and **s**ort alphabetically
lm ksmf

// verbose output
lm ksmv

// list module an address belongs to
lm a address
```

## Load and unload plugins:
```
!load <full_path_to_plugin_module>
!unload <full_path_to_plugin_module>
```

# Kernel only commands
## Change process context

Display current process:
```
!process -1 [flags]
!process -1 0
```
List all processes:
```
!process 0 [flags] [exe name]
```
Search for the process context based on PID:
```
!process [PID] [flags]
```
Change process context to target executable:
```
.process /i /r /p ["PROCESS" address from !process output]
```


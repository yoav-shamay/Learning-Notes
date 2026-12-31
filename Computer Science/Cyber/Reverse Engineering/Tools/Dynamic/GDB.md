## Running binary
- `run` - run without extra breakpoint
- `run arg1 < in_file > out_file` - acts like a binary execution in terminal in terms of arguments and redirections
- `starti` - start and break immediately on entry.
- `start` - start and break on main (if symbols exist)
## Setting Breakpoint
`break <loc>` - set breakpoint at `loc`
`break <loc> if <cond>` - conditional breakpoint
## Deleting Breakpoints
- `info break` - list breakpoints and their number
- `del <num>` - delete breakpoint numbered `num`
## Specifying location
`break method_name`
`break *0x1234`
`break *(method_name + offset)`
## Getting values
show directly: `print` or `p`
get at the address `x`
To reference register add `$` before its name like `$rbp`
### Format Specifiers
Note that `p` doesn't support size specification, only format
`x/xg address` - hex, 8 byte
`x/sb` - string
`x/4xb`  - hex, bytes, 4 subsequent
## Viewing stack return address
use the `info frame` command to see where rip is saved (and what's rbp is)
## Jumping to a location
## Setting Values
`set varname = 1`
`set {int}0xaddress = 1`
`set $rsi = "123456789000"` - automatically allocates a string (using `malloc`) and puts a pointer
## Stepping and Continuing
- `si` - step single instruction, going into calls, like Step Into.
- `ni` - step single instruction without going into `call`.
- `continue` (or `c`) - continue until hitting a breakpoint (or program ends).
- `finish` (or `fin`) - go to just after the current function finishes. Prints the return value of the function.
- `until` (or `u`) - Basically step that skips loops. Continue running until an instruction after this instruction (in the current function) is reached.
- `until <loc> / u <loc>` - steps until reaching `loc` or the current function returns. Will only trigger on location in the same stack frame. Basically like a tmeporary breakpoint at `loc` and continue, but will only work in the current function.
- `advance <loc>` - same as `until <loc>` but will work even if the location isn't in the current function (but will still stop when the current function returns)
## Modifying program flow
- `jump <loc>` - jumps to `loc` and continues
- `return / return <expression>` - returns from the current function, optionally setting `expression` as the return value (basically saves it in rax)
- `call (int)func_name(param1, param2, param3)` (`int` is the return type) - calls a function and continues
## Getting binary / libc base addresses
- Use `info proc mappings` to see maps of libc / process. Binary base address is first number
- ASLR is disabled by default, so the PIE binary base address is usually `0x555555554000`
- pwndbg: `$rebase(0x1234)` = binary base + `0x1234`.
- pwndbg: `piebase` to get binary base
## Assigning variables
Useful for assigning a variable for usage in expressions, such as binary base address.
`set $var = value`
## Catching Syscalls
- `catch syscall` (all syscalls)
- `catch syscall openat` (one syscall)
- `catch syscall 0` (by number)
- `catch syscall read write` (multiple types)
Will stop twice for every syscall - one time immediately before its execution (allows to edit parameters) and one immediately after (allows to edit return value)

The syscall number is in `orig_rax`.

In order to cancel the syscall, change the number to `-1` (invalid syscall number, this will change rax to -38 (-ENOSYS) but do nothing)

You can change the return value after the syscall runs in `rax`.
## Watchpoint
`watch <expression>`
Watching at address: `watch *(int *)(0xaddress)`
If you do `watch -l *(int *)($rbp - 0x24)` it will evaluate it once and always watch the evaluated address, which can be useful to use register's current values in the expression.
## Layouts
- pwndbg - `layout pwndbg` - includes disassembly, registers, stack all at one screen
- `layout asm` - shows disassembly in addition to command lines
- Exit layout using Ctrl + X + A
## Searching for text in memory
- `find <start>, <end>, <string>` (including null terminator)
- `find/b <start>, <end>, 0x12, 0x13` (hex values of charactesr)
## Better UIs
- GEF: https://github.com/hugsy/gef
- pwndbg (generally stronger for pwn and decompiler integration). Requires running with `pwndbg`.
## Stdio in a different terminal
In a different terminal, run `tty` to get the path
In GDB run `set inferior-tty /dev/pts/<x>`.
## IDA syncing
In IDA, press `Ctrl + Shift + D` for DI server
Press `Alt + Shift + S` for ret-sync and enable Hex-Rays sync
In pwndbg: `source ~/ida-link.gdb` after running IDA 
After process restarts, run `sync`
After renaming or retyping in IDA, run `di sync`
### di
Works only with pwndbg and IDA pro
Allows using decompilation symbols and see decompilation from pwndbg.
Additional features:
- `di jump` - move IDA cursor to current instruction
#### Manual connection (already in script)
- In IDA, press `Ctrl + Shift + D` to start server
- `di setpath ./binary` 
- `di connect`
### ret-sync
Allows following gdb in IDA, and setting breakpoints / stepping
Features:
- (custom) Debugger toolbar that controls GDB
- (custom) Ctrl + Alt + J or right click -> set PC - set PC to current line
- F2 or right click -> set breakpoint - place a breakpoint at current line
- F10 in IDA - `ni`
- F11 in IDA - `si`
- Alt + F5 in IDA - `continue`
- F2 - set breakpoint at cursor
#### Manual connection (already in script)
- In IDA, press `Alt + Shift + S` to start server
- `source ~/ret-sync/ext-gdb/sync.py`
- `sync` after running
### Setup (once)
On pwndbg: run `di install ida`
If wanting to integrate with windows IDA, copy everything from the printed `Source: ` directory to `%APPDATA%/Hex-Rays/IDA Pro/plugins` (create directory if doesn't exist)
Then clone `bootleg/ret-sync` at `~/ret-sync`.
For an ida 9.0-compatible version:
```bash
git clone https://github.com/bootleg/ret-sync.git ~/ret-sync
cd ~/ret-sync
git checkout 'b561963^'
```
Copy `~/ret-sync/ext-ida/*` to `%APPDATA%/Hex-Rays/IDA Pro/plugins` 
Create combined script at `~/ida-link.gdb`
```gdb
source ~/ret-sync/ext_gdb/sync.py
starti
python
import gdb
import os
import shlex
pid = gdb.selected_inferior().pid
exe = os.readlink(f"/proc/{pid}/exe")
gdb.execute("di setpath " + shlex.quote(exe))
end
di connect
sync
```
Also on my custom ret-sync setup, I added the following features:
- Add a toolbar that allows using actions without keybinds
- merging IDA and GDB breakpoints with automatic reapplying
- Setting RIP to an IDA line
- Some fixes and behavior improvements
- TODO proper IDA + gdb interaction, from within the IDA? like viewing registers, running commands, everything. Keep DI as plugin/dependency - polished

TODO gdb plugin with quick formatting to copy as python array for printing, and quick writing of a byte sequence / array
Before starting please [set up environment](https://github.com/xtenzQ/Uni-Infosec/wiki/Setup)

I also recommend to use [X86 Disassembly Wikibook](https://en.wikibooks.org/wiki/X86_Disassembly/Functions_and_Stack_Frames) as additional literature.

## Example

Create new `ex1.c` file and put in code below:
```C
#include <stdio.h>
void main() {
   int x;
   x=30;
   printf("x is %d\n", x);
}
```
Compile it with following commands and execute it.
> Don't compile it with `-m32` under x64 OS!
```
$ gcc -o ex1 ex1.c
```
Using `objdump` command get ASM code for `main` function:
```
$ objdump -D -M intel ex1 > ex1.txt
$ vi ex1.txt
/main
```
`main` function code:
```Assembly
 0000000000001139 <main>:
     1139:   55                      push   rbp
     113a:   48 89 e5                mov    rbp,rsp
     113d:   48 83 ec 10             sub    rsp,0x10
     1141:   c7 45 fc 1e 00 00 00    mov    DWORD PTR [rbp-0x4],0x1e
     1148:   8b 45 fc                mov    eax,DWORD PTR [rbp-0x4]
     114b:   89 c6                   mov    esi,eax
     114d:   48 8d 3d b0 0e 00 00    lea    rdi,[rip+0xeb0]        # 2004 <_IO_stdin_used+0x4>
     1154:   b8 00 00 00 00          mov    eax,0x0
     1159:   e8 d2 fe ff ff          call   1030 <printf@plt>
     115e:   90                      nop
     115f:   c9                      leave
     1160:   c3                      ret
     1161:   66 2e 0f 1f 84 00 00    nop    WORD PTR cs:[rax+rax*1+0x0]
     1168:   00 00 00
     116b:   0f 1f 44 00 00          nop    DWORD PTR [rax+rax*1+0x0]
```

Let's have a look at the code:

| # | Command | Description |
| -- | ------- | ----------- |
| 1 | `push rbp` | save the value of `rbp` |
| 2 | `mov rbp, rsp` | `rbp` now points to the top of the stack |
| 3 | `sub rsp, 0x10` | space allocated on the stack for the variable `x` |
| 4 | `mov DWORD PTR [rbp-0x4], 0x1e` | move `30` (`0x1e`) to 4-byte memory space at address of `rbp-0x4` |
| 5 | `mov eax, DWORD PTR [rbp-0x4]` | move value `30` from memory address `rbp-0x4` to `eax` register" | |
| 6 | `esi,eax` | remove space for local variables, by reverting esp to its old value |
| 7 | `lea rdi,[rip+0xeb0] # 2004 <_IO_stdin_used+0x4>` | | |
| 8 | `mov eax,0x0` | | |
| 9 | `call 1030 <printf@plt>` | | |
| 10 | `nop` | | |
| 11 | `leave` | | |
| 12 | `ret` | | |

## Some moments

### `int x; x = 30`

These operators matches ASM code at `0x1141` address. It takes HEX representation of value `30` (`0x1e`) and moves it to 4 byte (DWORD) memory cell at `[rbp-0x4]` address:
```Assembly
1141:   c7 45 fc 1e 00 00 00    mov    DWORD PTR [rbp-0x4],0x1e
```
And then the value available at `[rbp-0x4]` address is moved to `eax` register:
```Assembly
1148:   8b 45 fc                mov    eax,DWORD PTR [rbp-0x4]
```

### `printf()` function

String is stored by `0x2004` address according to this code line:
```Assembly
114d:   48 8d 3d b0 0e 00 00    lea    rdi,[rip+0xeb0]        # 2004 <_IO_stdin_used+0x4>
```
Let's jump to address `0x2004` in code:
```Assembly
0000000000002000 <_IO_stdin_used>:
     2000:   01 00                   add    DWORD PTR [rax],eax
     2002:   02 00                   add    al,BYTE PTR [rax]
     2004:   78 20                   js     2026 <__GNU_EH_FRAME_HDR+0x16>
     2006:   69 73 20 25 64 0a 00    imul   esi,DWORD PTR [rbx+0x20],0xa6425
```
We can see `78 20 69 73 20 25 64 0a 00` and if we put it in [HEX to ASCII converter](https://www.rapidtables.com/convert/number/hex-to-ascii.html) we will get `x is %d` string
```Assembly
0000000000001030 <printf@plt>:
     1030:   ff 25 e2 2f 00 00       jmp    QWORD PTR [rip+0x2fe2]        # 4018 <printf@GLIBC_2.2.5>
     1036:   68 00 00 00 00          push   0x0
     103b:   e9 e0 ff ff ff          jmp    1020 <.plt>
```
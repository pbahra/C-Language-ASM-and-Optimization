# GCC Optimization Analysis: hexdump.c

## What the Program Does

`hexdump.c` reads a binary file and prints it in a readable format. Each line shows the offset in hex, 16 bytes of data in hex, and the same bytes as ASCII characters, with a period replacing any non-printable character.

## How to Build

```bash
gcc -O0 -S -o hexdumpO0.s hexdump.c
gcc -O1 -S -o hexdumpO1.s hexdump.c
gcc -O3 -S -o hexdumpO3.s hexdump.c
```

To test the output, compile an executable and run it on a file:

```bash
gcc -O0 -o hexdumpO0 hexdump.c
./hexdumpO0 binary.out
```

The executables built at all three levels produce identical output.

## -O0 (No Optimization)

At `-O0`, GCC generated 267 lines of assembly across 3 separate functions. Every local variable, such as loop counters, is stored in memory and reloaded on every iteration instead of staying in a register.

The `isprint()` function internally calls `__ctype_b_loc()` to get a character table. At `-O0`, this happens once per character in the loop, which is very wasteful.

The total stack used across all three frames is about 144 bytes. This level is the easiest to debug but the slowest to run.

## -O1 (Basic Optimization)

At `-O1`, GCC generated 206 lines of assembly. All three functions were merged into one, which eliminated the overhead of separate function calls.

Loop counters and frequently used values now stay in registers instead of being written to memory on every iteration.

The `__ctype_b_loc()` call is now hoisted out of the loop, so it is called once before the loop starts instead of once per character.

The stack dropped from 144 bytes to 72 bytes because everything is in one unified frame. This is where the biggest improvements happened.

## -O3 (Aggressive Optimization)

At `-O3`, GCC generated 214 lines of assembly, which is very close to `-O1`. The main addition is that loops are padded to start on a 16-byte boundary in memory, which helps the CPU fetch instructions faster. There are also some minor instruction-scheduling tweaks.

`-O3` does not add much over `-O1` because this program spends most of its time waiting on `fread`, `printf`, and `putchar`, which are library functions the compiler cannot optimize. The stack stays at 72 bytes, the same as `-O1`.

## Conclusion

In my opinion, the biggest improvement came from going from `-O0` to `-O1`, where function inlining, register allocation, and moving the `__ctype_b_loc()` call outside the loop made the most difference. Going from `-O1` to `-O3` added very little because the bottleneck is I/O, not computation.

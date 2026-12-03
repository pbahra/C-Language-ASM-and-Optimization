# Hex Dump Utility & GCC Optimization Analysis

A command-line hex dump tool written in C, plus a study of how GCC translates the same program into x86-64 assembly at three optimization levels (`-O0`, `-O1`, `-O3`).

## Overview

Binary files can't be read in a text editor. This tool prints any file as rows of hex bytes alongside their ASCII equivalents, similar to `hexdump -C` or `xxd`. That makes it easy to inspect file headers, spot corrupted data, or see exactly what a program wrote to disk.

The second half of the project looks at what the compiler does with the code. I compiled the same source at three optimization levels and compared the generated assembly line by line to see which optimizations GCC applies and how much each level actually helps.

## Technologies

- **C** (C99)
- **GCC** for compiling and generating assembly with `-S`
- **x86-64 assembly** (AT&T syntax), for the analysis
- **Linux** command line

## Features

- Prints each line as a hex byte offset, 16 bytes in hex, and those bytes as ASCII
- Shows non-printable bytes as `.` so the ASCII column stays readable
- Pads the last partial line so the columns stay aligned
- Handles errors: prints a usage message when given the wrong number of arguments, and reports when a file can't be opened or read
- Avoids undefined behavior by casting bytes to `unsigned char` before calling `isprint()`
- Uses a fixed-size buffer on the stack, so there is no dynamic memory to leak

## Build & Run

Requires GCC on Linux or macOS (or WSL on Windows).

```bash
git clone https://github.com/pbahra/C-Language-ASM-and-Optimization.git
cd C-Language-ASM-and-Optimization
gcc -O0 -o hexdump hexdump.c
./hexdump <file>
```

To regenerate the assembly for each optimization level:

```bash
gcc -O0 -S -o hexdumpO0.s hexdump.c
gcc -O1 -S -o hexdumpO1.s hexdump.c
gcc -O3 -S -o hexdumpO3.s hexdump.c
```

## Example Output

```text
$ ./hexdump sample.bin
00000000 48 65 6c 6c 6f 2c 20 47 69 74 48 75 62 21 0a 00 |Hello, GitHub!..|
00000010 01 02 ff 20 62 69 6e 61 72 79 20 62 79 74 65 73 |... binary bytes|
00000020 0a                                              |.|

$ ./hexdump
Usage: ./hexdump <filename>

$ ./hexdump missing.txt
hexdump: cannot open 'missing.txt'
```

## Optimization Findings

| Level | Assembly lines | Stack usage | Main changes |
|-------|---------------|-------------|--------------|
| `-O0` | 267 | ~144 bytes | 3 separate functions; variables reloaded from memory every iteration; `__ctype_b_loc()` called once per character |
| `-O1` | 206 | 72 bytes | Functions inlined into one; values kept in registers; `__ctype_b_loc()` hoisted out of the loop |
| `-O3` | 214 | 72 bytes | Loops aligned to 16-byte boundaries; minor instruction scheduling |

**Takeaway:** Almost all the improvement came from going from `-O0` to `-O1`. `-O3` added very little because the program is I/O-bound: most of its time is spent in `fread`, `printf`, and `putchar`, which the compiler can't optimize.

The full write-up is in [analysis.md](analysis.md).

## Testing

There is no automated test suite. I tested the program manually:

- Compiled the program at `-O0`, `-O1`, and `-O3` and confirmed all three produce identical output on the same input file
- Tried edge cases: an empty file (prints nothing), a file whose length isn't a multiple of 16, a missing file, and the wrong number of arguments
- Compiled with `gcc -Wall -Wextra`, which produced no warnings

## What I Learned

Reading the generated assembly showed me that the biggest wins come from basic optimizations like inlining, register allocation, and moving repeated work out of loops. Aggressive optimization flags matter much less when a program's bottleneck is I/O rather than computation.

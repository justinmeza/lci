# lci

lci is a [LOLCODE](http://lolcode.org) interpreter written in C and is designed
to be correct, portable, fast, and precisely documented.

- **Correct**: Every effort has been made to test lci's conformance to the
  LOLCODE language specification. Unit tests come packaged with the lci source
  code.

- **Portable**: lci follows the widely ported ANSI C specification allowing it
  to compile on a broad range of systems.

- **Fast**: Programs are compiled to bytecode and, where their types can be
  pinned down, on to machine code. See [Performance](#performance).

- **Precisely documented**: lci uses Doxygen to generate literate code
  documentation, browsable here.

This project's homepage is at http://lolcode.org.  For help, visit
http://groups.google.com/group/lci-general.  To report a bug, go to
http://github.com/justinmeza/lci/issues.

Created and maintained by Justin J. Meza (http://justinmeza.com).

> Looking for the LOLCODE 1.3 spec implementation? See the
> [`v1.3` tag](https://github.com/justinmeza/lci/tree/v1.3).

## Installation

### Prerequisites

1. [CMake](http://www.cmake.org) (if using a Linux distro with package
   management, CMake should be in your repositories).

2. Python, for the test driver. Python 3 is preferred; the build looks for
   `python3`, then `python`.

### The Easy Way (Linux / macOS)

Run the install script:

```
$ ./install.py -h          # show install options
$ ./install.py             # install to default prefix
$ ./install.py --prefix="/home/foo/opt"  # custom prefix
```

### The Manual Way (Linux / macOS)

```
$ cmake .                  # configure
$ make                     # build
$ make install             # install
$ ctest                    # run tests (optional)
$ make docs                # build docs (optional)
```

To enable memory testing:

```
$ cmake -DPERFORM_MEM_TESTS:BOOL=ON .
```

## Performance

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/benchmarks-dark.png">
  <img src="assets/benchmarks.png" alt="Run time of six LOLCODE benchmarks under lci before and after the execution engine, lulz, and CPython." width="100%">
</picture>

Measured on an Apple M2 Max, best of several runs, process start-up included.
"Tree-walking" is lci as it was before the execution engine described below;
[lulz](https://github.com/MonliH/lulz) 0.1.1 compiles LOLCODE to Lua and runs it
on LuaJIT; the CPython column runs an equivalent Python program, as
[lulz's own benchmark](https://github.com/MonliH/lulz/tree/master/perfs) does.

| benchmark | lci, tree-walking | lci, VM + JIT | speed-up | lulz 0.1.1 | CPython 3.14 |
|---|--:|--:|--:|--:|--:|
| hello world | 1.9 ms | 1.9 ms | 1x | 2.6 ms | 17.8 ms |
| fib(30) | 1,682.4 ms | 5.4 ms | 309x | 17.5 ms | 105.1 ms |
| ackermann(3,7) | 3,745.9 ms | 4.7 ms | 789x | 5.7 ms | 44.7 ms |
| loop 5M | 1,531.8 ms | 65.7 ms | 23x | n/a | 378.5 ms |
| string build 20k | 189.1 ms | 91.3 ms | 2x | n/a | 22.5 ms |
| BF interpreter | 19.4 ms | 9.2 ms | 2x | n/a | n/a |

For scale, the same fib(30) written in C and compiled with `-O2` takes 5.0 ms on
this machine. `n/a` means the implementation does not accept a construct the
program uses: lulz 0.1.1 does not implement `IM IN YR ... UPPIN YR` loops,
`SMOOSH`, or `SMALLR OF`/`BIGGR OF`. String building is the one benchmark lci
loses: `SMOOSH` copies the whole string each time round the loop, where CPython
grows its buffer in place.

### How it runs a program

A program passes through as many of three stages as it can, and drops back a
stage whenever the next one cannot represent what it needs to do. All three
share one set of semantics, one representation of values, and one kind of scope
object, so a procedure running in one stage can call a procedure running in
another.

1. **A tree-walking interpreter** (`interpreter.c`) still defines what every
   construct means, and still runs anything the other two stages decline —
   bindings to C libraries among them.

2. **A register machine** (`vm.c`) compiles the parse tree into bytecode once,
   resolving names to registers or to scope slots ahead of time. LOLCODE is
   dynamically scoped — a function called with `I IZ` runs with its caller's
   scope as its parent — so a whole-program analysis first works out which names
   no procedure ever reads from outside the one that declares them. Only those
   become registers. A construct the analysis does not recognise leaves every
   name in its scope object, so adding to the language costs speed rather than
   correctness.

3. **A code generator** (`jit.c`) compiles a procedure to AArch64 or x86-64
   machine code when a dataflow pass can prove that every value it handles is an
   integer or a boolean. Knowing the types statically means the generated code
   carries no tags, allocates nothing, and tests nothing at run time; the one
   check happens on entry, where a caller whose arguments do not match falls back
   to stage 2. Targets other than those two, and systems that refuse to make
   memory executable, run stages 1 and 2.

Deep recursion is reported rather than run into the ground: all three stages
check the remaining stack and stop with "Recursion too deep".

Three environment variables help when working on the engine:

| variable | effect |
|---|---|
| `LCI_NOJIT=1` | skip stage 3 and run everything on the register machine |
| `LCI_DUMP=1` | print each procedure's bytecode, and whether it reached stage 3 |
| `LCI_DUMP_ASM=<file>` | write the generated machine code out for a disassembler |

## Standard Library

lci includes a binding system that exposes C libraries to LOLCODE via
`CAN HAS <library>?`. Four libraries are available:

### STDIO — File I/O

```
CAN HAS STDIO?
```

| Function | Arguments | Description |
|----------|-----------|-------------|
| `STDIO'Z OPEN` | filename, mode | Open a file (`"r"`, `"w"`, etc.) |
| `STDIO'Z LUK` | file, length | Read up to *length* bytes |
| `STDIO'Z SCRIBBEL` | file, data | Write a string to a file |
| `STDIO'Z CLOSE` | file | Close a file handle |
| `STDIO'Z DIAF` | file | Check for file error (returns TROOF) |
| `STDIO'Z AGEIN` | file | Rewind to the beginning of a file |

**Example — read a file:**

```lolcode
HAI 1.4
  CAN HAS STDIO?

  I HAS A file ITZ STDIO'Z OPEN "hello.txt" AN "r"
  I HAS A contents ITZ STDIO'Z LUK file AN 1024
  VISIBLE contents
  STDIO'Z CLOSE file
KTHXBYE
```

### SOCKS — Networking

```
CAN HAS SOCKS?
```

| Function | Arguments | Description |
|----------|-----------|-------------|
| `SOCKS'Z RESOLV` | addr | DNS lookup, returns IP string |
| `SOCKS'Z BIND` | addr, port | Open a TCP socket (use `"ANY"` for all interfaces) |
| `SOCKS'Z LISTN` | local | Accept an incoming connection |
| `SOCKS'Z KONN` | local, addr, port | Connect to a remote host |
| `SOCKS'Z CLOSE` | local | Close a socket |
| `SOCKS'Z PUT` | local, remote, data | Send data, returns bytes sent |
| `SOCKS'Z GET` | local, remote, amount | Receive up to *amount* bytes |

**Example — simple TCP server:**

```lolcode
HAI 1.4
  CAN HAS SOCKS?

  I HAS A srv ITZ SOCKS'Z BIND "ANY" AN 8080
  I HAS A client ITZ SOCKS'Z LISTN srv
  I HAS A msg ITZ SOCKS'Z GET srv AN client AN 1024
  VISIBLE msg
  SOCKS'Z PUT srv AN client AN "KTHXBAI"
  SOCKS'Z CLOSE srv
KTHXBYE
```

### STRING — String Operations

```
CAN HAS STRING?
```

| Function | Arguments | Description |
|----------|-----------|-------------|
| `STRING'Z LEN` | string | Return the length of a string |
| `STRING'Z AT` | string, position | Return the character at a 0-based index |

**Example:**

```lolcode
HAI 1.4
  CAN HAS STRING?

  I HAS A word ITZ "LOLCODE"
  VISIBLE I IZ STRING'Z LEN YR word MKAY        BTW 7
  VISIBLE I IZ STRING'Z AT YR word AN YR 0 MKAY BTW L
KTHXBYE
```

### STDLIB — Utilities

```
CAN HAS STDLIB?
```

| Function | Arguments | Description |
|----------|-----------|-------------|
| `STDLIB'Z MIX` | seed | Seed the random number generator |
| `STDLIB'Z BLOW` | max | Return a random integer in [0, max) |

**Example:**

```lolcode
HAI 1.4
  CAN HAS STDLIB?

  STDLIB'Z MIX 42
  VISIBLE I IZ STDLIB'Z BLOW YR 100 MKAY   BTW random number 0-99
KTHXBYE
```

## BRAINZ — Neural Networks

The BRAINZ library provides a character-level transformer language model,
implemented entirely in C with automatic differentiation. It is designed
for training small models directly from LOLCODE.

```
CAN HAS BRAINZ?
```

### API

| Function | Arguments | Description |
|----------|-----------|-------------|
| `BRAINZ'Z KREEAYT` | config | Create a model from a config string |
| `BRAINZ'Z STUDEE` | model, text, lr | Run one training step, returns loss |
| `BRAINZ'Z SPEEK` | model, prompt, len, temp | Generate text from a prompt |
| `BRAINZ'Z SAVE` | model, filename | Save model weights to disk |
| `BRAINZ'Z LOAD` | filename | Load a model from disk |
| `BRAINZ'Z KTHXBAI` | model | Free model memory |

### Model Architecture

- **Transformer** with token + positional embeddings, causal self-attention,
  pre-norm layer normalization, and a two-layer FFN per block
- **Defaults**: 4 layers, 4 heads, 128-dim hidden, 512-dim FFN, 128-token
  vocab (ASCII), 64-token context window
- **Optimizer**: Adam with gradient clipping (max norm 1.0)
- **Tokenizer**: Character-level (byte ↔ token ID)

Config string keys: `layers`, `heads`, `hidden`, `ff`, `vocab`, `ctx`.

### Example — train a tiny model

```lolcode
HAI 1.4
  CAN HAS BRAINZ?
  CAN HAS STDLIB?

  BTW seed RNG
  I IZ STDLIB'Z MIX YR 1337 MKAY

  BTW create a small model
  I HAS A mdl ITZ I IZ BRAINZ'Z KREEAYT YR "layers=2,heads=2,hidden=64,ff=256,ctx=32" MKAY

  BTW training loop
  I HAS A step ITZ 0
  IM IN YR loop UPPIN YR step TIL BOTH SAEM step AN 500
    I HAS A loss ITZ I IZ BRAINZ'Z STUDEE YR mdl AN YR "HAI WORLD KTHXBYE" AN YR 0.001 MKAY
    BOTH SAEM MOD OF step AN 100 AN 0, O RLY?
      YA RLY, VISIBLE "step " AN step AN " loss " AN loss
    OIC
  IM OUTTA YR loop

  BTW generate
  I HAS A out ITZ I IZ BRAINZ'Z SPEEK YR mdl AN YR "HAI" AN YR 20 AN YR 0.8 MKAY
  VISIBLE out

  BTW save and cleanup
  I IZ BRAINZ'Z SAVE YR mdl AN YR "model.brainz" MKAY
  I IZ BRAINZ'Z KTHXBAI YR mdl MKAY
KTHXBYE
```

BRAINZ also exposes low-level tensor operations (`TENSUR`, `TIEMZ`, `MOAR`,
`RELU`, `SOFT`, `BAKWARDZ`, `GETNUMBR`, `SHAEP`) for custom model
architectures.

For a full-scale LOLCODE language model project built on BRAINZ, see
[lollm](https://github.com/justinmeza/lollm).

## License

Copyright (C) 2010-2015 Justin J. Meza

This program is free software: you can redistribute it and/or modify it under
the terms of the GNU General Public License as published by the Free Software
Foundation, either version 3 of the License, or (at your option) any later
version.

This program is distributed in the hope that it will be useful, but WITHOUT ANY
WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR A
PARTICULAR PURPOSE.  See the GNU General Public License for more details.

You should have received a copy of the GNU General Public License along with
this program.  If not, see <http://www.gnu.org/licenses/>.

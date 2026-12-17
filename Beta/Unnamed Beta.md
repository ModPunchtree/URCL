![URCL Logo.](src/URCL_Logo.png)![File icon for .urcl files.](src/URCL_File_Icon.png)

# **URCL UNNAMED BETA**
**OFFICIAL DOCUMENTATION**

**Written by Ben Aitken (Mod Punchtree) - 15<sup>th</sup> Dec 2026**

# **ABSTRACT**
> [!TIP]
> *URCL stands for: Universal Reduced Computer Language*

URCL is a simple universal intermediate language. It is designed to be as similar as possible to common RISC assembly in order to make it as easy as possible to translate to any specific assembly language. This documentation will go into greater depth than the old Google Sheet documentation.

# **CONTENTS**
* [Abstract](#abstract)
* [Contents](#contents)
* [Introduction](#introduction)
    * [Links](#links)
* [Overview](#overview)
    * [Source Files](#source-files)
        * [URCL Source Files](#urcl-source-files)
    * [General Syntax](#general-syntax)
        * [General Layout](#general-layout)
        * [Prefixes](#prefixes)
        * [Comments](#comments)
        * [Macros](#macros)
        * [Numbers](#numbers)
        * [Relative Numbers](#relative-numbers-1)
        * [Floating Point Numbers](#floating-point-numbers)
        * [Defined Immediate Values](#defined-immediate-values)
        * [ASCII Characters](#ascii-characters)
        * [Whitespace](#whitespace)
    * [Zero Register](#zero-register)
    * [Headers](#headers)
        * [CPU Word Length](#cpu-word-length)
        * [Minimum Number of Registers](#minimum-number-of-registers)
        * [Minimum Heap Space](#minimum-heap-space)
        * [Minimum Call Stack Size](#minimum-call-stack-size)
        * [Minimum Data Stack Size](#minimum-data-stack-size)
    * [Define Words](#define-words)
        * [Define Word Definition](#define-word-definition)
        * [Define Word Usage](#define-word-usage)
        * [ROM Word](#rom-word)
    * [Labels](#labels)
        * [Label Definition](#label-definition)
        * [Label Usage](#label-usage)
    * [Memory Map](#memory-map)
        * [Heap](#heap)
        * [Call Stack](#call-stack)
        * [Data Stack](#data-stack)
* [Instructions](#instructions)
    * [Instruction Tiers](#instruction-tiers)
    * [Basic Instructions](#basic-instructions)
        * [ADD](#add--add)
        * [RSH](#rsh--right-shift)
        * [LOD](#lod--load)
        * [STR](#str--store)
        * [BGE](#bge--branch-if-greater-than-or-equal)
        * [NOR](#nor--bitwise-nor)
        * [SUB](#sub--subtract)
        * [JMP](#jmp--jump)
        * [MOV](#mov--move)
        * [NOP](#nop--no-operation)
        * [IMM](#imm--immediate)
        * [PSH](#psh--push)
        * [POP](#pop--pop)
        * [CAL](#cal--call)
        * [RET](#ret--return)
        * [LSH](#lsh--left-shift)
        * [INC](#inc--increment)
        * [DEC](#dec--decrement)
        * [NEG](#neg--negate)
        * [AND](#and--bitwise-and)
        * [OR](#or--bitwise-or)
        * [NOT](#not--bitwise-not)
        * [XNOR](#xnor--bitwise-xnor)
        * [XOR](#xor--bitwise-xor)
        * [NAND](#nand--bitwise-nand)
        * [BRL](#brl--branch-if-less-than)
        * [BRG](#brg--branch-if-greater-than)
        * [BRE](#bre--branch-if-equal-to)
        * [BNE](#bne--branch-if-not-equal-to)
        * [BOD](#bod--branch-if-odd)
        * [BEV](#bev--branch-if-even)
        * [BLE](#ble--branch-if-less-than-or-equal-to)
        * [BRZ](#brz--branch-if-zero)
        * [BNZ](#bnz--branch-if-not-zero)
        * [BRN](#brn--branch-if-negative)
        * [BRP](#brp--branch-if-positive)
        * [HLT](#hlt--halt)
        * [CPY](#cpy--copy)
        * [BRC](#brc--branch-if-carry)
        * [BNC](#bnc--branch-if-no-carry)
    * [Complex Instructions](#complex-instructions)
        * [MLT](#mlt--multiply)
        * [DIV](#div--division)
        * [MOD](#mod--modulus)
        * [BSR](#bsr--barrel-shift-right)
        * [BSL](#bsl--barrel-shift-left)
        * [SRS](#srs--signed-right-shift)
        * [BSS](#bss--barrel-shift-right-signed)
        * [SETE](#sete--set-if-equal-to)
        * [SETNE](#setne--set-if-not-equal-to)
        * [SETG](#setg--set-if-greater-than)
        * [SETL](#setl--set-if-less-than)
        * [SETGE](#setge--set-if-greater-than-or-equal-to)
        * [SETLE](#setle--set-if-less-than-or-equal-to)
        * [SETC](#setc--set-if-carry)
        * [SETNC](#setnc--set-if-no-carry)
        * [LLOD](#llod--list-load)
        * [LSTR](#lstr--list-store)
        * [SDIV](#sdiv--signed-division)
        * [SBRL](#sbrl--signed-branch-if-less-than)
        * [SBRG](#sbrg--signed-branch-if-greater-than)
        * [SBLE](#sble--signed-branch-if-less-than-or-equal-to)
        * [SBGE](#sbge--signed-branch-if-greater-than-or-equal-to)
        * [SSETL](#ssetl--signed-set-if-less-than)
        * [SSETG](#ssetg--signed-set-if-greater-than)
        * [SSETLE](#ssetle--signed-set-if-less-than-or-equal-to)
        * [SSETGE](#ssetge--signed-set-if-greater-than-or-equal-to)
        * [ABS](#abs--absolute-value)
        * [MEMCPY](#memcpy--memory-copy)
        * [UMLT](#umlt--upper-multiplication)
        * [SUMLT](#sumlt--signed-upper-multiplication)
    * [Untranslatable Instructions](#untranslatable-instructions)
        * [IN](#in--in)
        * [OUT](#out--out)
        * [ITOF](#itof--integer-to-float)
        * [FTOI](#ftoi--float-to-integer-floor)
        * [FRTOI](#frtoi--float-to-integer-nearest)
        * [FADD](#fadd--float-addition)
        * [FSUB](#fsub--float-subtraction)
        * [FMLT](#fmlt--float-multiplication)
        * [FDIV](#fdiv--float-division)
        * [FSQRT](#fsqrt--float-square-root)
        * [FABS](#fabs--float-absolute)
* [Instruction Translations](#instruction-translations)
    * [Basic Instruction Translations](#basic-instruction-translations)
    * [Complex Instruction Translations](#complex-instruction-translations)
* [Ports](#ports-1)
* [Code Faults](#code-faults)
    * [Pre-Runtime Faults](#pre-runtime-faults)
        * [Invalid Number of Operands](#invalid-number-of-operands)
        * [Invalid Operand Types](#invalid-operand-types)
        * [Unrecognised Identifier](#unrecognised-identifier)
        * [Unsupported Number of Registers](#unsupported-number-of-registers)
        * [Unsupported Heap Size](#unsupported-heap-size)
        * [Unsupported Call Stack Size](#unsupported-call-stack-size)
        * [Unsupported Data Stack Size](#unsupported-data-stack-size)
        * [Invalid Label Name](#invalid-label-name)
        * [Duplicate Label Definition](#duplicate-label-definition)
    * [Runtime Faults](#runtime-faults)
        * [Non-Instruction Execution](#non-instruction-execution)
        * [Call Stack Underflow](#call-stack-underflow)
        * [Data Stack Underflow](#data-stack-underflow)
        * [Call Stack Overflow](#call-stack-overflow)
        * [Data Stack Overflow](#data-stack-overflow)
        * [Invalid RAM Location](#invalid-ram-location)
* [Interpreting URCL](#interpreting-urcl)
    * [Bitwise Representation](#bitwise-representation)
* [Example Programs](#example-programs)
    * [Simple Fibonacci](#simple-fibonacci)
    * [FizzBuzz](#fizzbuzz)
    * [Bubble Sort](#bubble-sort)
* [Acknowledgements](#acknowledgements)
    * [Biggest Contributors](#biggest-contributors)

# **INTRODUCTION**
URCL first started with Minecraft CPUs and has also been called the Universal Redstone Computer Language. However, applications for URCL are not limited to only Minecraft, as it can be applied to a wide range of CPUs with any ISA (Instruction Set Architecture).

CPUs which are compatible with URCL can make use of the tools built for URCL. These tools include emulators and high-level language compilers. Programs which are written in URCL can also be shared between any other URCL compatible CPU regardless of the ISAs of the CPUs.

## **Links**
**URCL Official Documentation Repository:**

<https://github.com/ModPunchtree/URCL>

> [!TIP]
> *Go here to find the most up to date version of the official URCL documentation.*

**URCL Discord:**
<https://discord.gg/Nv8jzWg5j8>

**URCX Emulator:**
<https://github.com/BramOtte/urcl-explorer>

> [!TIP]
> *This is a URCL emulator that runs directly in the browser.*

# **OVERVIEW**
## **Source Files**
### ***URCL Source Files***
All URCL code should be contained in ".urcl" files. These are plain text files. The name of the file can be any string of letters, numbers, and underscore.

> [!TIP]
> *To edit URCL code it is recommended that VSCode is used along with the "URCL & B Syntax Highlighter" extension by RedCMD on the VSCode marketplace.*

> [!TIP]
> *To directly emulate URCL code it is recommended that the URCX Emulator by Bram is used. URCX can be found here: [https://github.com/BramOtte/urcl-explorer](https://github.com/BramOtte/urcl-explorer), or it can be accessed using the URCX discord bot in the #urcl-bot channel in the URCL Discord server.*

## **General Syntax**
### ***General Layout***
All URCL instructions contain an Identifier as well as Sources and a Destination. The Identifier is simply the name of the instruction. Sources specify where data should be fetched from, and the Destination specifies where the result of the instruction should be written to.

URCL instructions generally follow a three operand format. This means that there are three or fewer operands in each instruction.

In written form, the instructions take the format:

```urcl
Identifier Destination Source1 Source2
```

For example:

```urcl
ADD R1 R2 R3
```

> [!TIP]
> *Add the contents of register 2 to the contents of register 3. Then write the result into register 1.*

All URCL instructions are atomic and are fully self-contained.

Atomic means that instructions are executed one at a time sequentially, and the next instruction does not start until the previous has finished.

Self-contained means that each instruction can be executed without any external information outside of the sources specified by the instruction itself. This means that the exact same instruction will always do the exact same thing regardless of the current state of the CPU.

URCL instructions are designed to be translated one at a time into the target CPU's assembly.

This means that any URCL program can be translated easily, provided each instruction has an equivalent translation on the target CPU.

> [!TIP]
> *URCL uses a load-store architecture, which means that values must be loaded from the RAM into the registers in order to be used. Then the results may be stored back into the RAM.*

### ***Prefixes***
There are prefixes for general purpose registers, memory, labels, relative numbers, and ports.

**Grammar Cheat Sheet (token lookup table):**

| Prefix | Meaning | Example |
| :-: | :-: | :-: |
| `R` / `$` | General purpose register | `R1`, `$1` |
| `M` / `#` | Heap memory address (relative to `M0`) | `M0`, `#5` |
| `.` | Label | `.test` |
| `~+` / `~-` | Relative number (offset from the current instruction) | `~+2`, `~-5` |
| `%` | Port | `%TEXT`, `%PIXEL` |
| `@` | Defined immediate value / macro | `@BITS`, `@MAX` |
| `' '` | ASCII character (7-bit value) | `'C'` = 67 |
| `0x` / `0b` / `0o` | Base 16 / base 2 / base 8 number (no prefix = base 10) | `0x5`, `0b101`, `0o7` |

#### *Registers*
Registers are prefixed with either `R` or `$`.

For example:
`R1` or `$1` refer to general purpose register 1.

#### *Memory*
Memory locations are prefixed with either `M` or `#`.

For example:
`M0` or `#0` refer to memory location 0.

> [!NOTE]
> "Memory" here does not refer to the entire RAM space; it only refers to the Heap, which is described later in the Memory Map section.

> [!TIP]
> *If memory locations are used in an instruction which is not LOD, STR, LLOD or LSTR then it gets translated to an immediate value which points to that memory location.*

#### *Labels*
Labels are prefixed with **`.`**.

For example:
`.test` refers to the label called "test".

#### *Relative Numbers*
Relative Numbers are prefixed with `~+` or `~-`.

For example:
`~+2` is a relative number that is positive 2.

> [!NOTE]
> A relative value of `~+0` or `~-0` refers to the address of the current instruction. Relative values must be converted into labels before being translated.

#### *Ports*
Ports are prefixed with `%`. For example:

`%TEXT` refers to a port called "TEXT".

### ***Comments***
Comments in URCL are the same as comments in C. Line comments are denoted using `//`. Multi-line comments are denoted using `/*` and `*/`.

For example:

```urcl
// this comment is a line comment.

/*
this comment
is a multi-line
comment.
*/
```

### ***Macros***
All macros are prepended with `@`.

For example:

```urcl
@DEFINE TEST 2
```

> [!TIP]
> *Individual macros are not defined in URCL as they are completely up to the particular URCL interpreter to define. This is to enable different interpreters to define macros to suit their own needs.*

### ***Numbers***
Numbers that have no prefix are in base 10, such as a number used as an immediate value. For example:

`IMM R1 5` in this example the `5` is being used as an immediate value and it has no prefix so it will be interpreted as being in base 10.

Base 16 and base 2 numbers can also be used but they must be prepended with 0x and 0b respectively. For example:

`IMM R1 0x5` the `0x5` will be interpreted as a base 16 value.

`IMM R1 0b101` the `0b101` will be interpreted as a base 2 value.

> [!TIP]
> *The example instructions in the previous 3 examples all load an immediate value of 5 into register 1.*

Base 8 numbers are prefixed with 0o. Numbers that are prefixed with 0 will be treated as base 10 numbers.

> [!TIP]
> *Base 8 numbers are rarely used, so check they are supported by the target before using them.*

### ***Relative Numbers***
Relative numbers are used to specify the address of an instruction, relative to the current instruction. These values are prefixed with a `~+` or a `~-`.

For example: `JMP ~+5`

The `~+5` refers to the URCL instruction 5 ahead of the current instruction.

> [!NOTE]
> A relative value of `~+0` or `~-0` refers to the address of the current instruction.

> [!NOTE]
> Relative values must be converted into labels before being translated. This is because the translations may be a different number of instructions from the URCL.

### ***Floating Point Numbers***
All numbers that contain a radix point are treated as floating point numbers.

For example:
`6.9` or `-3.14` or `+7.5` or `0xA.B`

Floating point numbers can be positive or negative using a `+` or `-` prefix. The absence of either prefix means the number is positive.

> [!TIP]
> *0xA.B is the equivalent of 10.6875 in base 10. The absence of the base prefix on a number means it is base 10.*

The exact floating point format used by the target CPU is not defined by the URCL documentation. This means the target CPU may choose to use whatever format it wants.

> [!TIP]
> *Simpler target CPUs might not support any kind of floating point format. Do not use floating point numbers in a URCL program if the target CPU cannot handle them.*

Since the floating point format is entirely up to the target CPU - the range and accuracy of the floating point values will vary between different target CPUs. Beware that this may cause the exact same program to behave a little differently on different target CPUs.

> [!TIP]
> *The definition of floating points is purposely kept vague so that target CPUs can handle them in a way that is most optimal for them. Target CPUs with different word sizes and different floating point hardware will likely handle the same floating point values in a URCL program differently.*

> [!TIP]
> *Beware that different target CPUs may handle floating point calculation errors (such as division by zero or negative square root) differently.*

### ***Defined Immediate Values***
Defined immediate values are values which are directly translated into an immediate value before translating the URCL code into the target assembly. All defined immediate values are prepended with a `@`.

The following table contains all the defined immediate values:

| **Defined Immediate Value** | **Full Name** | **Value** |
| :-: | :-: | :-: |
| `@BITS` | Bits | Equal to the value of the BITS header |
| `@MINREG` | Minimum registers | Equal to the value of the MINREG header |
| `@MINHEAP` | Minimum heap | Equal to the value of the MINHEAP header |
| `@MINCALLSTACK` | Minimum Call Stack | Equal to the value of the MINCALLSTACK header |
| `@MINDATASTACK` | Minimum Data Stack | Equal to the value of the MINDATASTACK header |
| `@CALLSTACK` | Call Stack | Equal to the actual size of the call stack in words (this is specific to the target CPU instead of the URCL program) |
| `@DATASTACK` | Data Stack | Equal to the actual size of the data stack in words (this is specific to the target CPU instead of the URCL program) |
| `@HEAP` | Heap | Equal to the actual size of the heap on the target in words (this is specific to the target CPU instead of the URCL program) |
| `@MSB` | Most significant bit | Equal to a binary value with only the most significant bit active (128 in an 8 bit program) |
| `@SMSB` | Signed most significant bit | Equal to a binary value with only the second most significant bit active (64 in an 8 bit program) |
| `@MAX` | Maximum | Equal to a binary value with all bits active (255 in an 8 bit program) |
| `@SMAX` | Signed maximum | Equal to a binary value with all bits active except the most significant bit (127 in an 8 bit program) |
| `@UHALF` | Upper half | Equal to a binary value with all bits greater than or equal to 2^(BITS/2) active (240 in an 8 bit program) |
| `@LHALF` | Lower half | Equal to a binary value with all bits less than 2^(BITS/2) active (15 in an 8 bit program) |

> [!TIP]
> *For odd number bit widths, the Lower half will contain the middle bit and the Upper half will not.*

### ***ASCII Characters***
ASCII characters in the code must be enclosed using `'`. These characters are directly translated into an immediate value (based on 7 bit ASCII) before being translated from URCL code into the target assembly.

For example:
`'C'` would become an immediate value of 67.
`'5'` would become an immediate value of 53.

When translating characters into immediate values, refer to:
<https://montcs.bloomu.edu/Information/Encodings/ascii-7.html>

### ***Whitespace***
All groups of spaces in URCL are treated as a single space. This means that multiple spaces can be used, and code can be indented however much the programmer wants while still being valid.

However, newlines are important as these mark where one instruction ends and the next begins. This means that multiple instructions cannot be put on the same line. Empty lines will be ignored though, meaning the programmer can have as many empty lines in between their instructions as they like.

> [!TIP]
> *The whitespace should be used to make the code as legible as possible.*

## **Zero Register**
The zero register is a register that cannot be overwritten and always reads 0. The zero register is referred to in the same way as any other general purpose register. So, `R0` and `$0` both refer to register zero.

If the zero register is specified as a source operand in an instruction, then it is the same as using an immediate value of zero.

If the zero register is specified as the destination operand in an instruction, then the output of the instruction is simply discarded.

> [!TIP]
> *In most circumstances it is advisable that the zero register is never used as a destination as this is the same as doing nothing in most instructions.*

## **Headers**
Headers contain information which tells the URCL interpreter the required specific parameters for running a program. The headers can also allow you to see if a program is compatible with a target CPU.

### ***CPU Word Length***
URCL assumes that the target CPU uses the same word length for everything. This means that an 8 bit CPU can have a maximum of 256 memory locations, 256 general purpose registers and any value larger than 8 bits in the code would be truncated to make it 8 bits.

The word length is specified on a per-program basis. This means that every URCL program must specify the word length it runs at. This is done using the `BITS` header. For example:

`BITS 8` or `BITS == 8` this specifies that the word length must be exactly 8 bits for this program.

`BITS >= 8` this specifies that the word length can be 8 or more bits.

`BITS <= 8` this specifies that the word length can be 8 or fewer bits.

> [!TIP]
> *Most programs will only run at a single word length, so >= and <= are rarely used outside of libraries.*

> [!TIP]
> *If the BITS header is missing, then the program should be assumed to be 8 bit.*

> [!TIP]
> *If the BITS header is missing the "==" or ">=" or "<=" then it is assumed to be "==". So "BITS 8" is the same as "BITS == 8".*

### ***Minimum Number of Registers***
The number of registers that can be used in URCL is fixed and each program needs to specify the minimum number of general purpose registers it requires. This is done using the MINREG header.

For example:
`MINREG 4` this specifies that this program requires a minimum of 4 general purpose registers which means that any CPU with at least 4 general purpose registers can run the program, provided it meets all other requirements.

> [!TIP]
> *If the MINREG header is missing, then the assumed value is 8.*

### ***Minimum Heap Space***
The minimum number of words of heap space a program needs is specified using the `MINHEAP` header.

For example:
`MINHEAP 16` this specifies that this program needs 16 words of heap space to run.

> [!TIP]
> *Note that the Heap does not refer to the entire RAM space. The Heap is described in more detail in the Memory Map section.*

> [!TIP]
> *If the MINHEAP header is missing, then the assumed value is 16.*

### ***Minimum Call Stack Size***
Programs can specify the minimum number of words that the call stack must be able to hold in order to run a program. This is done using the `MINCALLSTACK` header.

For example:
`MINCALLSTACK 32` specifies that the call stack must be able to hold at least 32 values to run this program.

> [!TIP]
> *If the MINCALLSTACK header is missing, then the assumed value is 8.*

### ***Minimum Data Stack Size***
Programs can specify the minimum number of words that the data stack must be able to hold in order to run a program. This is done using the `MINDATASTACK` header.

For example:
`MINDATASTACK 32` specifies that the data stack must be able to hold at least 32 values to run this program.

> [!TIP]
> *If the MINDATASTACK header is missing, then the assumed value is 8.*

> [!TIP]
> *Headers can be located anywhere within a URCL program, but they should be at the very top to make it clearer to anyone reading the code.*

## **Define Words**
Define words are predefined values that exist inside the RAM space. These values can freely be read and written to in the same way as any other value in the heap.

These are useful for storing predefined arrays, strings, or lookup tables within a URCL program.

### ***Define Word Definition***
Defined words are created by writing `DW` followed by a value. The value must be able to fit in a single word (so, the value must be between 0 and 255 in an 8 bit program).

For example:

```urcl
DW 0x45
```

This defines a value of "0x45" directly inside the RAM which the URCL program can use.

Arrays of values can also be defined by writing `DW` followed by an array of values enclosed with square braces `[` and `]`.

For example:

```urcl
DW [0 1 2 3]
```

This defines 4 sequential values. The first is 0, the second is 1, the third is 2 and the final value is 3.

The above example is identical to:

```urcl
DW 0
DW 1
DW 2
DW 3
```

Where each value inside of the array is a single, separate defined value.

> [!TIP]
> *Note that the order the values in the array are defined, starts with the first item in the array. The order must not be changed when translating to the target.*

> [!TIP]
> *Defined values that are in series (such as an array) must be stored in adjacent RAM address values in the target CPU. This is so that any value in the array can be accessed by adding its index to the address of the first value.*

### ***Define Word Usage***
Defined words can be pointed to using relative values or labels.

For example:

```urcl
.test2
    DW 0x45
```

The label `.test2` points to the defined value of `0x45`.

Values inside an array can be accessed by adding the array index to the address value of the first item in the array.

For example:

```urcl
.test3
    DW 0
    DW 1
```

The second defined value (1) can be accessed by adding 1 to the `.test3` label, then reading or writing to that address. So:

```urcl
LLOD R1 .test3 1
```

This will load the value located at the address value pointed to by `.test3` plus one, into register one.

### ***ROM Word***
Similar to DW values - ROM Words are predefined values that exist inside of the memory space where the URCL program is stored. These values can freely be read in the same way as any other value in the heap - but they **cannot** be written to.

These are useful for storing predefined constant arrays, constant strings, or constant lookup tables within a URCL program which do not change during run time.

ROM Words are written in exactly the same way as DW values.

For example:

```urcl
RW 0x45
```

This defines a value of "0x45" inside of the memory which the URCL program can read but cannot write to.

RW values support arrays using `[` and `]` and they can have labels point towards them in the exact same way as DW values.

> [!TIP]
> *Attempting to write to RW values is undefined behaviour. Different target CPUs may react differently if this is done.*

> [!TIP]
> *Some target CPUs may choose to implement RW values as values in the RAM. Although this means they are technically writeable - this is still unsupported and undefined behaviour.*

> [!TIP]
> *Beware - target CPUs may store RW data in a different location to DW data. So **do not** mix DW and RW values inside of arrays of data, as it may end up being in an incorrect order.*

> [!TIP]
> *Ideally RW values should be used for storage of large read only data, such as texture data, level data or lookup tables. Often target CPUs have more ROM space than RAM space and the ROM space may be faster than the RAM - so use RW values where possible.*

## **Labels**
Labels point towards a particular memory or instruction location. Labels in URCL work similar to labels in most assembly languages.

### ***Label Definition***
Labels are defined by writing `.` followed by the name of the label on a line. That label then points to the instruction or data contained in the next line. The label name must be unique and can be made of a string of letters, numbers and underscore.

For example:

```urcl
.test
    ADD R1 R2 R3
```

This defines the label "test", and this label points to the instruction: `ADD R1 R2 R3`.

Labels can also point to data as defined values.

For example:

```urcl
.test2
    DW 0x45
```

This defines the label "test2", and this points to the defined value "0x45" which is located at a unique and distinct location inside the RAM.

> [!TIP]
> *DW means "Define Word" and it is used to put one word of data into the instructions.*

> [!TIP]
> *Since DW values are located in the instructions there is a risk of executing these as instructions. This should be avoided as this can cause undefined behaviour in the target CPU. This particular fault is defined as "Non-Instruction Execution".*

### ***Label Usage***
Once defined, labels can be used in the code as source operands. They act the same as immediate values as a label is simply an immediate value which points to the address it was defined at. For example:

`JMP .test` which branches to the location of the label "test".

> [!TIP]
> *Labels are converted to immediate values after being translated to the target CPU's assembly code. This means that they can be translated in the exact same way as an immediate value would.*

`ADD R1 .test 1` which adds 1 to the location of the label "test".

> [!TIP]
> *Since the size of the instructions on the target CPU can be bigger than one word, adding 1 to a label which points at an instruction does not make that label point to the next instruction. Labels can only be added to or subtracted from if that label points to DW values as these are guaranteed to occupy 1 word per value, regardless of the target CPU.*

## **Memory Map**
![URCL memory map for the working RAM.](src/Memory_Map.png)

**Text summary of the RAM layout:**

```text
      RUN RAM                            RUN ROM
-------------------                -------------------
    Top of RAM                         Top of RAM
+-----------------+                +-----------------+
|     Stack       |                |     Stack       |
|   (call/data)   |                |   (call/data)   |
+-----------------+                +-----------------+
        |  stack grows down                |  stack grows down
        v                                  v
        ^
        |  heap grows up
+-----------------+                        ^
|      Heap       |                        |  heap grows up
|  (M0 = start)   |                +-----------------+
+-----------------+                |      Heap       |
|    DW values    |                |  (M0 = start)   |
+-----------------+                +-----------------+
| Executable Prog |                |    DW values    |
+-----------------+                +-----------------+
RAM location 0                     RAM location 0
```

| Region | RUN RAM | RUN ROM | Notes |
| :-: | :-: | :-: | :-: |
| Executable program | Lowest region, at RAM location 0 | In a separate ROM | Present only if the target stores the program in RAM |
| DW values | Above the program | Lowest region, at RAM location 0 | One word per defined value; addresses may be offset by an index |
| Heap | Above the DW values, grows upwards | Above the DW values, grows upwards | `M0`/`#0` points to the start of the Heap; `M0 + X` is any heap address |
| Stack(s) | Top of RAM, grows downwards | Top of RAM, grows downwards | Call stack and data stack are independent; the exact layout is unique to the target CPU |

> [!NOTE]
> The executable program, call stack and data stack may or may not exist in the RAM, depending on how the target CPU chooses to run the URCL program.

- Normal memory values in URCL programs should be prepended with `M` or `#`.
- Normal memory values in URCL programs do not use an absolute RAM address; instead they are relative to the start of the Heap.
- `M0` points to the start of the Heap.
- A memory address given without an `M` or `#` prefix is treated as a literal address.
- Literal addresses are specific to a target CPU. So avoid using them if a program is intended to work on more than one CPU.

The RAM layout depends on the instruction storage architecture of the target CPU. From the perspective of the URCL programmer they are identical so long as the URCL program stays within the valid heap space.

### ***Heap***
The heap starts at the lowest available location after DW values and the space that the program itself occupies (in the case where the program is stored in the same RAM space). Then the heap in both cases expands upwards.

The Heap is where M and # prepended values point to.

> [!TIP]
> *There is no limit to the size of the Heap, other than the total size of the RAM.*

The literal RAM address of `M` or `#` prepended values require an offset to be added. The offset is equal to the location of `M0`. So, the location of `MX` is `M0 + X` which applies to any heap address.

> [!TIP]
> *Knowing the location of M0 is important when translating URCL to the target CPU's assembly.*

### ***Call Stack***
The call stack exists outside the heap space used by the program.

> [!TIP]
> *The call stack may exist inside the same RAM as the heap on target CPUs that do not have a hardware call stack.*

The call stack is a LIFO stack and it stores the return addresses from `CAL` instructions. The call stack can only be interacted with using the `CAL` and `RET` instructions.

> [!TIP]
> *Call stack overflows and underflows are undefined behaviour. Avoid doing this as the outcome will be entirely dependent on the target CPU and will likely break the program.*

### ***Data Stack***
The data stack exists outside the heap space used by the program.

> [!TIP]
> *The data stack may exist inside the same RAM as the heap on target CPUs that do not have a hardware data stack.*

The data stack is a LIFO stack and it stores any type of data pushed onto it with `PSH` instructions. The data stack can only be interacted with using the `PSH` and `POP` instructions.

> [!TIP]
> *Data stack overflows and underflows are undefined behaviour. Avoid doing this as the outcome will be entirely dependent on the target CPU and will likely break the program.*

> [!TIP]
> *Note that the call stack and data stack are 100% independent of each other. So operations on one stack should never affect the other stack.*

# **INSTRUCTIONS**
> [!NOTE]
> This section defines all of the instructions within URCL.

There are two main categories of instructions. These are "Basic" and "Complex". There are also "Core" instructions which are a specific subset of the Basic instructions which are the minimum instructions required for a CPU to be 100% compatible with URCL.

All Complex instructions can be translated to Basic instructions and all Basic instructions can be translated to Core instructions. This means that if a target CPU can translate the Core instructions it can translate all URCL instructions.

Note that all instructions are unsigned, unless otherwise stated.

## **Instruction Tiers**
> [!TIP]
> *A CPU must be able to translate all 11 Core instructions to be compatible with URCL.*

* **Core** - 11 instructions (`ADD`, `RSH`, `LOD`, `STR`, `BGE`, `NOR`, `IMM`, `PSH`, `POP`, `CAL`, `RET`). Core tier supports register operands only (plus immediates for `IMM`).
* **Basic** - 40 instructions. All Core instructions appear here once, with the additional operand types listed in their single entry below.
* **Complex** - 30 instructions, listed separately below.
* **Untranslatable** - 11 instructions which cannot be translated to other instructions.

## **Basic Instructions**
These are relatively simple instructions that can be translated into core instructions if needed. There are 40 basic instructions, of which 11 are Core. Each instruction is defined exactly once, with its Tier badge and the Core tier operand restrictions noted inline.

### `ADD` - Add
* **Tier:** Core (register operands only) / Basic (supports immediates)
* **Syntax:** `ADD <Dst> <Src1> <Src2>`
* **Operation:** `Dst = Src1 + Src2` (wraps modulo 2^BITS)
* **Operands (Basic):** Register, Register, Register | Register, Register, Immediate | Register, Immediate, Register | Register, Immediate, Immediate
* **Operands (Core):** Register, Register, Register

```urcl
ADD R1 R1 R2
```

This instruction adds the value in register 2 to the value in register 1, then it stores the result into register 1.

```urcl
ADD R3 3 5
```

This instruction adds the immediate value of 3 to the immediate value of 5 and stores the result (8) into register 3. *(Basic tier only.)*

### `RSH` - Right shift
* **Tier:** Core (register operands only) / Basic (supports immediates)
* **Syntax:** `RSH <Dst> <Src1>`
* **Operation:** `Dst = Src1 >> 1` (unsigned, non-cyclic; lowest bit is lost)
* **Operands (Basic):** Register, Register | Register, Immediate
* **Operands (Core):** Register, Register

```urcl
RSH R1 R1
```

This instruction right shifts the value in register 1, then it stores the result into register 1.

```urcl
RSH R3 3
```

This instruction right shifts the immediate value of 3 and stores the result (1) into register 3. *(Basic tier only.)*

### `LOD` - Load
* **Tier:** Core (register pointer only) / Basic (supports RAM addresses and immediates)
* **Syntax:** `LOD <Dst> <Src1>`
* **Operation:** `Dst = RAM[Src1]`
* **Operands (Basic):** Register, Register (Pointer) | Register, RAM Address (Relative, e.g. `M2`) | Register, RAM Address (Literal, e.g. `1`)
* **Operands (Core):** Register, Register (Pointer)

```urcl
LOD R1 R1
```

This instruction copies the RAM value addressed by the value in register 1, then it stores the result into register 1.

```urcl
LOD R3 3
```

This instruction copies the RAM value addressed by an immediate value of 3 and stores the result into register 3. *(Basic tier only.)*

### `STR` - Store
* **Tier:** Core (register pointer only) / Basic (supports RAM addresses and immediates)
* **Syntax:** `STR <Dst> <Src1>`
* **Operation:** `RAM[Dst] = Src1`
* **Operands (Basic):** Register (Pointer), Register | RAM Address (Relative), Register | RAM Address (Literal), Register | RAM Address (Relative), Immediate | RAM Address (Literal), Immediate | Register (Pointer), Immediate
* **Operands (Core):** Register (Pointer), Register

```urcl
STR R1 R1
```

This instruction copies the value in register 1 into the RAM value addressed by the value in register 1.

```urcl
STR 3 R3
```

This instruction copies the value in register 3 into the RAM value addressed by an immediate value of 3. *(Basic tier only.)*

### `BGE` - Branch if Greater Than or Equal
* **Tier:** Core (register operands only) / Basic (supports immediates)
* **Syntax:** `BGE <Dst> <Src1> <Src2>`
* **Operation:** `if (unsigned)Src1 >= (unsigned)Src2 then PC = Dst`
* **Operands (Basic):** Register, Register, Register | Register, Register, Immediate | Register, Immediate, Register | Immediate, Register, Register | Immediate, Register, Immediate | Immediate, Immediate, Register
* **Operands (Core):** Register, Register, Register

```urcl
BGE R1 R3 R2
```

This instruction branches to the instruction pointed to by the value in register 1 if the value in register 3 is greater than or equal to the value in register 2.

```urcl
BGE .foo R1 5
```

This instruction branches to the instruction pointed to by the label "foo" if the value in register 1 is greater than or equal to the immediate value of 5. *(Basic tier only.)*

### `NOR` - Bitwise NOR
* **Tier:** Core (register operands only) / Basic (supports immediates)
* **Syntax:** `NOR <Dst> <Src1> <Src2>`
* **Operation:** `Dst = ~(Src1 | Src2)`
* **Operands (Basic):** Register, Register, Register | Register, Register, Immediate | Register, Immediate, Register
* **Operands (Core):** Register, Register, Register

```urcl
NOR R1 R1 R2
```

This instruction does a bitwise NOR of the value in register 1 and the value in register 2, then it stores the result into register 1.

```urcl
NOR R3 3 R2
```

This instruction does a bitwise NOR of the immediate value of 3 and the value in register 2 and stores the result into register 3. *(Basic tier only.)*

### `IMM` - Immediate
* **Tier:** Core
* **Syntax:** `IMM <Dst> <Immediate>`
* **Operation:** `Dst = Immediate`
* **Operands:** Register, Immediate

```urcl
IMM R3 5
```

This instruction copies the immediate value 5 and stores it into register 3.

> [!TIP]
> *Since MOV also accepts immediates, MOV can always be used in place of IMM. But using IMM when loading immediates is preferred as it makes the code clearer to the reader. MOV allows immediates because this makes compiling to URCL a little easier.*

### `PSH` - Push
* **Tier:** Core (register operand only) / Basic (supports immediates)
* **Syntax:** `PSH <Src1>`
* **Operation:** `DataStack.push(Src1)`
* **Operands (Basic):** Register | Immediate
* **Operands (Core):** Register

```urcl
PSH R1
```

This instruction pushes the value in register 1 onto the data stack.

```urcl
PSH .test
```

This instruction pushes the address of the label `.test` onto the data stack. *(Basic tier only.)*

### `POP` - Pop
* **Tier:** Core
* **Syntax:** `POP <Dst>`
* **Operation:** `Dst = DataStack.pop()`
* **Operands:** Register

```urcl
POP R1
```

This instruction pops from the data stack into register 1.

### `CAL` - Call
* **Tier:** Core (register operand only) / Basic (supports immediates)
* **Syntax:** `CAL <Src1>`
* **Operation:** `CallStack.push(PC + 1); PC = Src1`
* **Operands (Basic):** Register | Immediate
* **Operands (Core):** Register

```urcl
CAL R1
```

This instruction pushes the address of the next instruction onto the call stack then it branches to the instruction pointed to by the value in register 1.

```urcl
CAL .test
```

This instruction pushes the address of the next instruction onto the call stack then it branches to the instruction pointed to by the label `.test`. *(Basic tier only.)*

### `RET` - Return
* **Tier:** Core
* **Syntax:** `RET`
* **Operation:** `PC = CallStack.pop()`
* **Operands:** None (0 operands)

```urcl
RET
```

This instruction pops a value from the call stack then it branches to that address.

> [!TIP]
> *The value at the top of the call stack must be a valid address of an instruction for RET to work. Otherwise, a "Non-Instruction Execution" or "Call Stack Underflow" fault may occur.*

### `SUB` - Subtract
* **Tier:** Basic
* **Syntax:** `SUB <Dst> <Src1> <Src2>`
* **Operation:** `Dst = Src1 - Src2` (wraps modulo 2^BITS)
* **Operands:** Register, Register, Register | Register, Register, Immediate | Register, Immediate, Register | Register, Immediate, Immediate

```urcl
SUB R1 R1 R2
```

This instruction subtracts the value in register 2 from the value in register 1, then it stores the result into register 1.

```urcl
SUB R3 3 5
```

This instruction subtracts the immediate value of 5 from the immediate value of 3 and stores the result (-2 in two's complement) into register 3.

> [!NOTE]
> Negative numbers use two's complement. So, `-2` on an 8-bit CPU is `254`.

### `JMP` - Jump
* **Tier:** Basic
* **Syntax:** `JMP <Dst>`
* **Operation:** `PC = Dst`
* **Operands:** Immediate | Register

```urcl
JMP .test
```

This instruction jumps to the instruction addressed by the label "test".

```urcl
JMP R1
```

This instruction jumps to the instruction addressed by the value in register 1.

### `MOV` - Move
* **Tier:** Basic
* **Syntax:** `MOV <Dst> <Src1>`
* **Operation:** `Dst = Src1`
* **Operands:** Register, Register | Register, Immediate

```urcl
MOV R1 R2
```

This instruction copies the value in register 2, then it stores it into register 1.

```urcl
MOV R3 M5
```

This instruction copies the address of memory location 5 (as an immediate value) and stores it into register 3.

> [!TIP]
> *Note that if a memory address is used in a location where an immediate would normally go, it is converted into an immediate value which points to the address of that memory location. So, the M5 here is converted to the literal RAM address of memory location 5 in the Heap.*

### `NOP` - No operation
* **Tier:** Basic
* **Syntax:** `NOP`
* **Operation:** *(none)*
* **Operands:** None (0 operands)

```urcl
NOP
```

This instruction does nothing.

> [!TIP]
> *NOP should never be used in the majority of URCL programs since there is no point to making the target CPU do nothing if every instruction is atomic. Note that there are no read before write hazards in URCL and branching occurs instantly.*

### `LSH` - Left shift
* **Tier:** Basic
* **Syntax:** `LSH <Dst> <Src1>`
* **Operation:** `Dst = Src1 << 1` (unsigned, non-cyclic; uppermost bit is lost)
* **Operands:** Register, Register | Register, Immediate

```urcl
LSH R1 R1
```

This instruction left shifts the value in register 1, then it stores the result into register 1.

```urcl
LSH R3 3
```

This instruction left shifts the immediate value of 3 and stores the result (6) into register 3.

### `INC` - Increment
* **Tier:** Basic
* **Syntax:** `INC <Dst> <Src1>`
* **Operation:** `Dst = Src1 + 1`
* **Operands:** Register, Register | Register, Immediate

```urcl
INC R1 R2
```

This instruction adds 1 to the value in register 2, then it stores it into register 1.

```urcl
INC R3 .foo
```

This instruction adds 1 to the address of the label "foo" and stores it into register 3.

> [!TIP]
> *Since the size of the instructions on the target CPU can be bigger than one word, adding 1 to a label which points at an instruction does not make that label point to the next instruction. Labels should only be added to or subtracted from if that label points to DW values as these are guaranteed to occupy 1 word per value regardless of the target CPU.*

### `DEC` - Decrement
* **Tier:** Basic
* **Syntax:** `DEC <Dst> <Src1>`
* **Operation:** `Dst = Src1 - 1`
* **Operands:** Register, Register | Register, Immediate

```urcl
DEC R1 R2
```

This instruction subtracts 1 from the value in register 2, then it stores it into register 1.

```urcl
DEC R3 .foo
```

This instruction subtracts 1 from the address of the label "foo" and stores it into register 3.

### `NEG` - Negate
* **Tier:** Basic
* **Syntax:** `NEG <Dst> <Src1>`
* **Operation:** `Dst = -Src1` (two's complement)
* **Operands:** Register, Register | Register, Immediate

```urcl
NEG R1 R2
```

This instruction calculates the two's complement of the value in register 2 and stores the result into register 1.

```urcl
NEG R3 5
```

This instruction calculates the two's complement of the immediate value 5 and stores the result (-5) into register 3.

### `AND` - Bitwise AND
* **Tier:** Basic
* **Syntax:** `AND <Dst> <Src1> <Src2>`
* **Operation:** `Dst = Src1 & Src2`
* **Operands:** Register, Register, Register | Register, Register, Immediate | Register, Immediate, Register

```urcl
AND R1 R1 R2
```

This instruction does a bitwise AND of the value in register 1 and the value in register 2, then it stores the result into register 1.

```urcl
AND R3 3 R2
```

This instruction does a bitwise AND of the immediate value of 3 and the value in register 2 and stores the result into register 3.

### `OR` - Bitwise OR
* **Tier:** Basic
* **Syntax:** `OR <Dst> <Src1> <Src2>`
* **Operation:** `Dst = Src1 | Src2`
* **Operands:** Register, Register, Register | Register, Register, Immediate | Register, Immediate, Register

```urcl
OR R1 R1 R2
```

This instruction does a bitwise OR of the value in register 1 and the value in register 2, then it stores the result into register 1.

```urcl
OR R3 3 R2
```

This instruction does a bitwise OR of the immediate value of 3 and the value in register 2 and stores the result into register 3.

### `NOT` - Bitwise NOT
* **Tier:** Basic
* **Syntax:** `NOT <Dst> <Src1>`
* **Operation:** `Dst = ~Src1`
* **Operands:** Register, Register | Register, Immediate

```urcl
NOT R1 R1
```

This instruction does a bitwise NOT of the value in register 1, then it stores the result into register 1.

```urcl
NOT R3 3
```

This instruction does a bitwise NOT of the immediate value of 3 and stores the result into register 3.

> [!TIP]
> *On an 8 bit CPU the result of NOT of 3 would be 252.*

### `XNOR` - Bitwise XNOR
* **Tier:** Basic
* **Syntax:** `XNOR <Dst> <Src1> <Src2>`
* **Operation:** `Dst = ~(Src1 ^ Src2)`
* **Operands:** Register, Register, Register | Register, Register, Immediate | Register, Immediate, Register

```urcl
XNOR R1 R1 R2
```

This instruction does a bitwise XNOR of the value in register 1 and the value in register 2, then it stores the result into register 1.

```urcl
XNOR R3 3 R2
```

This instruction does a bitwise XNOR of the immediate value 3 and the value in register 2 and stores the result into register 3.

### `XOR` - Bitwise XOR
* **Tier:** Basic
* **Syntax:** `XOR <Dst> <Src1> <Src2>`
* **Operation:** `Dst = Src1 ^ Src2`
* **Operands:** Register, Register, Register | Register, Register, Immediate | Register, Immediate, Register

```urcl
XOR R1 R1 R2
```

This instruction does a bitwise XOR of the value in register 1 and the value in register 2, then it stores the result into register 1.

```urcl
XOR R3 3 R2
```

This instruction does a bitwise XOR of the immediate value 3 and the value in register 2 and stores the result into register 3.

### `NAND` - Bitwise NAND
* **Tier:** Basic
* **Syntax:** `NAND <Dst> <Src1> <Src2>`
* **Operation:** `Dst = ~(Src1 & Src2)`
* **Operands:** Register, Register, Register | Register, Register, Immediate | Register, Immediate, Register

```urcl
NAND R1 R1 R2
```

This instruction does a bitwise NAND of the value in register 1 and the value in register 2, then it stores the result into register 1.

```urcl
NAND R3 3 R2
```

This instruction does a bitwise NAND of the immediate value of 3 and the value in register 2 and stores the result into register 3.

### `BRL` - Branch if Less Than
* **Tier:** Basic
* **Syntax:** `BRL <Dst> <Src1> <Src2>`
* **Operation:** `if (unsigned)Src1 < (unsigned)Src2 then PC = Dst`
* **Operands:** Immediate, Register, Register | Immediate, Register, Immediate | Immediate, Immediate, Register | Register, Register, Register | Register, Register, Immediate | Register, Immediate, Register

```urcl
BRL R1 5 R2
```

This instruction branches to the instruction pointed to by the value in register 1 if the immediate value of 5 is less than the value in register 2.

```urcl
BRL .foo R1 5
```

This instruction branches to the instruction pointed to by the label "foo" if the value in register 1 is less than the immediate value of 5.

### `BRG` - Branch if Greater Than
* **Tier:** Basic
* **Syntax:** `BRG <Dst> <Src1> <Src2>`
* **Operation:** `if (unsigned)Src1 > (unsigned)Src2 then PC = Dst`
* **Operands:** Immediate, Register, Register | Immediate, Register, Immediate | Immediate, Immediate, Register | Register, Register, Register | Register, Register, Immediate | Register, Immediate, Register

```urcl
BRG R1 5 R2
```

This instruction branches to the instruction pointed to by the value in register 1 if the immediate value of 5 is greater than the value in register 2.

```urcl
BRG .foo R1 5
```

This instruction branches to the instruction pointed to by the label "foo" if the value in register 1 is greater than the immediate value of 5.

### `BRE` - Branch if Equal To
* **Tier:** Basic
* **Syntax:** `BRE <Dst> <Src1> <Src2>`
* **Operation:** `if Src1 == Src2 then PC = Dst`
* **Operands:** Immediate, Register, Register | Immediate, Register, Immediate | Immediate, Immediate, Register | Register, Register, Register | Register, Register, Immediate | Register, Immediate, Register

```urcl
BRE R1 5 R2
```

This instruction branches to the instruction pointed to by the value in register 1 if the immediate value of 5 is equal to the value in register 2.

```urcl
BRE .foo R1 5
```

This instruction branches to the instruction pointed to by the label "foo" if the value in register 1 is equal to the immediate value of 5.

### `BNE` - Branch if Not Equal To
* **Tier:** Basic
* **Syntax:** `BNE <Dst> <Src1> <Src2>`
* **Operation:** `if Src1 != Src2 then PC = Dst`
* **Operands:** Immediate, Register, Register | Immediate, Register, Immediate | Immediate, Immediate, Register | Register, Register, Register | Register, Register, Immediate | Register, Immediate, Register

```urcl
BNE R1 5 R2
```

This instruction branches to the instruction pointed to by the value in register 1 if the immediate value of 5 is not equal to the value in register 2.

```urcl
BNE .foo R1 5
```

This instruction branches to the instruction pointed to by the label "foo" if the value in register 1 is not equal to the immediate value of 5.

### `BOD` - Branch if Odd
* **Tier:** Basic
* **Syntax:** `BOD <Dst> <Src1>`
* **Operation:** `if (Src1 & 1) then PC = Dst`
* **Operands:** Immediate, Register | Register, Register

```urcl
BOD R1 R2
```

This instruction branches to the instruction pointed to by the value in register 1 if the value in register 2 is odd.

```urcl
BOD .foo R1
```

This instruction branches to the instruction pointed to by the label "foo" if the value in register 1 is odd.

### `BEV` - Branch if Even
* **Tier:** Basic
* **Syntax:** `BEV <Dst> <Src1>`
* **Operation:** `if not (Src1 & 1) then PC = Dst`
* **Operands:** Immediate, Register | Register, Register

```urcl
BEV R1 R2
```

This instruction branches to the instruction pointed to by the value in register 1 if the value in register 2 is even.

```urcl
BEV .foo R1
```

This instruction branches to the instruction pointed to by the label "foo" if the value in register 1 is even.

### `BLE` - Branch if Less Than or Equal To
* **Tier:** Basic
* **Syntax:** `BLE <Dst> <Src1> <Src2>`
* **Operation:** `if (unsigned)Src1 <= (unsigned)Src2 then PC = Dst`
* **Operands:** Immediate, Register, Register | Immediate, Register, Immediate | Immediate, Immediate, Register | Register, Register, Register | Register, Register, Immediate | Register, Immediate, Register

```urcl
BLE R1 5 R2
```

This instruction branches to the instruction pointed to by the value in register 1 if the immediate value of 5 is less than or equal to the value in register 2.

```urcl
BLE .foo R1 5
```

This instruction branches to the instruction pointed to by the label "foo" if the value in register 1 is less than or equal to the immediate value of 5.

### `BRZ` - Branch if Zero
* **Tier:** Basic
* **Syntax:** `BRZ <Dst> <Src1>`
* **Operation:** `if Src1 == 0 then PC = Dst`
* **Operands:** Immediate, Register | Register, Register

```urcl
BRZ R1 R2
```

This instruction branches to the instruction pointed to by the value in register 1 if the value in register 2 is equal to zero.

```urcl
BRZ .foo R1
```

This instruction branches to the instruction pointed to by the label "foo" if the value in register 1 is equal to zero.

### `BNZ` - Branch if Not Zero
* **Tier:** Basic
* **Syntax:** `BNZ <Dst> <Src1>`
* **Operation:** `if Src1 != 0 then PC = Dst`
* **Operands:** Immediate, Register | Register, Register

```urcl
BNZ R1 R2
```

This instruction branches to the instruction pointed to by the value in register 1 if the value in register 2 is not equal to zero.

```urcl
BNZ .foo R1
```

This instruction branches to the instruction pointed to by the label "foo" if the value in register 1 is not equal to zero.

### `BRN` - Branch if Negative
* **Tier:** Basic
* **Syntax:** `BRN <Dst> <Src1>`
* **Operation:** `if Src1 has the most significant bit active (signed / two's complement) then PC = Dst`
* **Operands:** Immediate, Register | Register, Register

```urcl
BRN R1 R2
```

This instruction branches to the instruction pointed to by the value in register 1 if the value in register 2 is negative.

```urcl
BRN .foo R1
```

This instruction branches to the instruction pointed to by the label "foo" if the value in register 1 is negative.

### `BRP` - Branch if Positive
* **Tier:** Basic
* **Syntax:** `BRP <Dst> <Src1>`
* **Operation:** `if Src1 has the most significant bit inactive (signed / two's complement, i.e. positive or zero) then PC = Dst`
* **Operands:** Immediate, Register | Register, Register

```urcl
BRP R1 R2
```

This instruction branches to the instruction pointed to by the value in register 1 if the value in register 2 is positive.

```urcl
BRP .foo R1
```

This instruction branches to the instruction pointed to by the label "foo" if the value in register 1 is positive.

### `HLT` - Halt
* **Tier:** Basic
* **Syntax:** `HLT`
* **Operation:** `Halt the CPU`
* **Operands:** None (0 operands)

```urcl
HLT
```

This instruction halts the target CPU.

> [!TIP]
> *This marks the end of a program. Once halted, the target CPU will need to be manually reset to run again.*

### `CPY` - Copy
* **Tier:** Basic
* **Syntax:** `CPY <Dst> <Src1>`
* **Operation:** `RAM[Dst] = RAM[Src1]`
* **Operands:** RAM Address (Relative), RAM Address (Relative) | RAM Address (Relative), RAM Address (Literal) | RAM Address (Relative), Register (Pointer) | RAM Address (Literal), RAM Address (Relative) | RAM Address (Literal), RAM Address (Literal) | RAM Address (Literal), Register (Pointer) | Register (Pointer), RAM Address (Relative) | Register (Pointer), RAM Address (Literal) | Register (Pointer), Register (Pointer)

```urcl
CPY M3 3
```

This instruction copies the RAM value addressed by an immediate value of 3 and stores the result into memory location 3.

```urcl
CPY R2 R1
```

This instruction copies the RAM value addressed by the value in register 1, then stores it into the RAM value addressed by the value in register 2.

> [!TIP]
> *This instruction should be used when moving values around in the RAM. This instruction allows for potentially shorter or faster translations than that of the equivalent LOD followed by a STR instruction.*

### `BRC` - Branch if Carry
* **Tier:** Basic
* **Syntax:** `BRC <Dst> <Src1> <Src2>`
* **Operation:** `if (Src1 + Src2) overflows the word then PC = Dst` (the sum is discarded)
* **Operands:** Immediate, Register, Register | Immediate, Register, Immediate | Immediate, Immediate, Register | Register, Register, Register | Register, Register, Immediate | Register, Immediate, Register

```urcl
BRC R1 5 R2
```

This instruction branches to the instruction pointed to by the value in register 1 if the immediate value of 5 added to the value in register 2 activates the carry flag.

```urcl
BRC .foo R1 5
```

This instruction branches to the instruction pointed to by the label "foo" if the value in register 1 added to the immediate value of 5 activates the carry flag.

### `BNC` - Branch if No Carry
* **Tier:** Basic
* **Syntax:** `BNC <Dst> <Src1> <Src2>`
* **Operation:** `if (Src1 + Src2) does not overflow the word then PC = Dst` (the sum is discarded)
* **Operands:** Immediate, Register, Register | Immediate, Register, Immediate | Immediate, Immediate, Register | Register, Register, Register | Register, Register, Immediate | Register, Immediate, Register

```urcl
BNC R1 5 R2
```

This instruction branches to the instruction pointed to by the value in register 1 if the immediate value of 5 added to the value in register 2 does not activate the carry flag.

```urcl
BNC .foo R1 5
```

This instruction branches to the instruction pointed to by the label "foo" if the value in register 1 added to the immediate value of 5 does not activate the carry flag.

## **Complex Instructions**
These are instructions which are typically more difficult to translate directly to a target CPU's assembly. These instructions can be translated into equivalent Basic and Core instructions if they cannot be directly translated.

There are 30 complex instructions.

### `MLT` - Multiply
* **Tier:** Complex
* **Syntax:** `MLT <Dst> <Src1> <Src2>`
* **Operation:** `Dst = (Src1 * Src2) mod 2^BITS` (lower half of the double-width product)
* **Operands:** Register, Register, Register | Register, Register, Immediate | Register, Immediate, Register

```urcl
MLT R1 R1 R2
```

This instruction multiplies the value in register 1 with the value in register 2, then it stores the result into register 1.

```urcl
MLT R3 3 R2
```

This instruction multiplies the immediate value of 3 with the value in register 2 and stores the result into register 3.

> [!TIP]
> *MLT returns the result truncated to the same number of bits as the word length (i.e. the value of the BITS header). In a BITS 8 program, multiplying two values results in a 16 bit value. So MLT returns the lower 8 bits of the 16 bit result.*

### `DIV` - Division
* **Tier:** Complex
* **Syntax:** `DIV <Dst> <Src1> <Src2>`
* **Operation:** `Dst = floor(unsigned Src1 / unsigned Src2)` (towards zero)
* **Operands:** Register, Register, Register | Register, Register, Immediate | Register, Immediate, Register

```urcl
DIV R1 R1 R2
```

This instruction divides the value in register 1 by the value in register 2, then it stores the result into register 1.

```urcl
DIV R3 5 R2
```

This instruction divides the immediate value of 5 by the value in register 2 and stores the result into register 3.

> [!TIP]
> *This is integer division. So, the result is rounded down (towards zero) to the nearest integer. Note that this is unsigned.*

> [!TIP]
> *Unsigned division by zero results in @MAX and continues without error. But avoid relying on this behaviour if you want your program to work on all target CPUs.*

### `MOD` - Modulus
* **Tier:** Complex
* **Syntax:** `MOD <Dst> <Src1> <Src2>`
* **Operation:** `Dst = unsigned Src1 % unsigned Src2`
* **Operands:** Register, Register, Register | Register, Register, Immediate | Register, Immediate, Register

```urcl
MOD R1 R1 R2
```

This instruction calculates the remainder left after the value in register 1 is divided by the value in register 2, then it stores the result into register 1.

```urcl
MOD R3 5 R2
```

This instruction calculates the remainder left after the immediate value of 5 is divided by the value in register 2 and stores the result into register 3.

> [!TIP]
> *This uses integer division. So, the dividend is rounded down (towards zero) to the nearest integer, leaving the remainder as the result. Note that this is unsigned.*

> [!TIP]
> *Mod of zero gives the dividend as the answer and continues without error. But avoid relying on this behaviour if you want your program to work on all target CPUs*

### `BSR` - Barrel shift right
* **Tier:** Complex
* **Syntax:** `BSR <Dst> <Src1> <Src2>`
* **Operation:** `Dst = unsigned Src1 >> Src2` (non-cyclic; shifted-out bits are lost)
* **Operands:** Register, Register, Register | Register, Register, Immediate | Register, Immediate, Register

```urcl
BSR R1 R1 R2
```

This instruction right shifts the value in register 1 a number of times equal to the value in register 2. Then it stores the result into register 1.

```urcl
BSR R3 3 R2
```

This instruction right shifts the immediate value of 3 a number of times equal to the value in register 2. Then it stores the result into register 3.

### `BSL` - Barrel shift left
* **Tier:** Complex
* **Syntax:** `BSL <Dst> <Src1> <Src2>`
* **Operation:** `Dst = Src1 << Src2` (non-cyclic; shifted-out bits are lost)
* **Operands:** Register, Register, Register | Register, Register, Immediate | Register, Immediate, Register

```urcl
BSL R1 R1 R2
```

This instruction left shifts the value in register 1 a number of times equal to the value in register 2. Then it stores the result into register 1.

```urcl
BSL R3 3 R2
```

This instruction left shifts the immediate value of 3 a number of times equal to the value in register 2. Then it stores the result into register 3.

### `SRS` - Signed right shift
* **Tier:** Complex
* **Syntax:** `SRS <Dst> <Src1>`
* **Operation:** `Dst = signed Src1 >> 1` (sign bit extended; non-cyclic; lowest bit lost)
* **Operands:** Register, Register | Register, Immediate

```urcl
SRS R1 R1
```

This instruction does a signed right shift of the value in register 1, then it stores the result into register 1.

```urcl
SRS R3 3
```

This instruction does a signed right shift of the immediate value of 3 and stores the result into register 3.

### `BSS` - Barrel shift right signed
* **Tier:** Complex
* **Syntax:** `BSS <Dst> <Src1> <Src2>`
* **Operation:** `Dst = signed Src1 >> Src2` (sign bit extended; non-cyclic; shifted-out bits lost)
* **Operands:** Register, Register, Register | Register, Register, Immediate | Register, Immediate, Register

```urcl
BSS R1 R1 R2
```

This instruction does a signed right shift of the value in register 1 a number of times equal to the value in register 2. Then it stores the result into register 1.

```urcl
BSS R3 3 R2
```

This instruction does a signed right shift of the immediate value of 3 a number of times equal to the value in register 2. Then it stores the result into register 3.

### `SETE` - Set if equal to
* **Tier:** Complex
* **Syntax:** `SETE <Dst> <Src1> <Src2>`
* **Operation:** `Dst = (Src1 == Src2) ? @MAX : 0`
* **Operands:** Register, Register, Register | Register, Register, Immediate | Register, Immediate, Register

```urcl
SETE R1 R1 R2
```

This instruction will write all 1's into register 1 if the value in register 1 is equal to the value in register 2, otherwise it will write 0 into register 1.

```urcl
SETE R2 R1 5
```

This instruction will write all 1's into register 2 if the value in register 1 is equal to the immediate value of 5, otherwise it will write 0 into register 2.

> [!TIP]
> *All 1's in binary on an 8 bit CPU is 255.*

### `SETNE` - Set if not equal to
* **Tier:** Complex
* **Syntax:** `SETNE <Dst> <Src1> <Src2>`
* **Operation:** `Dst = (Src1 != Src2) ? @MAX : 0`
* **Operands:** Register, Register, Register | Register, Register, Immediate | Register, Immediate, Register

```urcl
SETNE R1 R1 R2
```

This instruction will write all 1's into register 1 if the value in register 1 is not equal to the value in register 2, otherwise it will write 0 into register 1.

```urcl
SETNE R2 R1 5
```

This instruction will write all 1's into register 2 if the value in register 1 is not equal to the immediate value of 5, otherwise it will write 0 into register 2.

### `SETG` - Set if greater than
* **Tier:** Complex
* **Syntax:** `SETG <Dst> <Src1> <Src2>`
* **Operation:** `Dst = ((unsigned)Src1 > (unsigned)Src2) ? @MAX : 0`
* **Operands:** Register, Register, Register | Register, Register, Immediate | Register, Immediate, Register

```urcl
SETG R1 R1 R2
```

This instruction will write all 1's into register 1 if the value in register 1 is greater than the value in register 2, otherwise it will write 0 into register 1.

```urcl
SETG R2 R1 5
```

This instruction will write all 1's into register 2 if the value in register 1 is greater than the immediate value of 5, otherwise it will write 0 into register 2.

### `SETL` - Set if less than
* **Tier:** Complex
* **Syntax:** `SETL <Dst> <Src1> <Src2>`
* **Operation:** `Dst = ((unsigned)Src1 < (unsigned)Src2) ? @MAX : 0`
* **Operands:** Register, Register, Register | Register, Register, Immediate | Register, Immediate, Register

```urcl
SETL R1 R1 R2
```

This instruction will write all 1's into register 1 if the value in register 1 is less than the value in register 2, otherwise it will write 0 into register 1.

```urcl
SETL R2 R1 5
```

This instruction will write all 1's into register 2 if the value in register 1 is less than the immediate value of 5, otherwise it will write 0 into register 2.

### `SETGE` - Set if greater than or equal to
* **Tier:** Complex
* **Syntax:** `SETGE <Dst> <Src1> <Src2>`
* **Operation:** `Dst = ((unsigned)Src1 >= (unsigned)Src2) ? @MAX : 0`
* **Operands:** Register, Register, Register | Register, Register, Immediate | Register, Immediate, Register

```urcl
SETGE R1 R1 R2
```

This instruction will write all 1's into register 1 if the value in register 1 is greater than or equal to the value in register 2, otherwise it will write 0 into register 1.

```urcl
SETGE R2 R1 5
```

This instruction will write all 1's into register 2 if the value in register 1 is greater than or equal to the immediate value of 5, otherwise it will write 0 into register 2.

### `SETLE` - Set if less than or equal to
* **Tier:** Complex
* **Syntax:** `SETLE <Dst> <Src1> <Src2>`
* **Operation:** `Dst = ((unsigned)Src1 <= (unsigned)Src2) ? @MAX : 0`
* **Operands:** Register, Register, Register | Register, Register, Immediate | Register, Immediate, Register

```urcl
SETLE R1 R1 R2
```

This instruction will write all 1's into register 1 if the value in register 1 is less than or equal to the value in register 2, otherwise it will write 0 into register 1.

```urcl
SETLE R2 R1 5
```

This instruction will write all 1's into register 2 if the value in register 1 is less than or equal to the immediate value of 5, otherwise it will write 0 into register 2.

### `SETC` - Set if carry
* **Tier:** Complex
* **Syntax:** `SETC <Dst> <Src1> <Src2>`
* **Operation:** `Dst = ((Src1 + Src2) overflows the word) ? @MAX : 0` (the sum is discarded)
* **Operands:** Register, Register, Register | Register, Register, Immediate | Register, Immediate, Register

```urcl
SETC R1 R1 R2
```

This instruction will write all 1's into register 1 if the value in register 1 added to the value in register 2 activates the carry flag, otherwise it will write 0 into register 1.

```urcl
SETC R2 R1 5
```

This instruction will write all 1's into register 2 if the value in register 1 added to the immediate value of 5 activates the carry flag, otherwise it will write 0 into register 2.

### `SETNC` - Set if no carry
* **Tier:** Complex
* **Syntax:** `SETNC <Dst> <Src1> <Src2>`
* **Operation:** `Dst = ((Src1 + Src2) does not overflow the word) ? @MAX : 0` (the sum is discarded)
* **Operands:** Register, Register, Register | Register, Register, Immediate | Register, Immediate, Register

```urcl
SETNC R1 R1 R2
```

This instruction will write all 1's into register 1 if the value in register 1 added to the value in register 2 does not activate the carry flag, otherwise it will write 0 into register 1.

```urcl
SETNC R2 R1 5
```

This instruction will write all 1's into register 2 if the value in register 1 added to the immediate value of 5 does not activate the carry flag, otherwise it will write 0 into register 2.

### `LLOD` - List load
* **Tier:** Complex
* **Syntax:** `LLOD <Dst> <Base> <Offset>`
* **Operation:** `Dst = RAM[Base + Offset]`
* **Operands:** Register, Register, Register | Register, Register, Immediate | Register, Immediate, Register | Register, Immediate, Immediate

```urcl
LLOD R1 R1 R2
```

This instruction copies a value from the RAM at a specific address. This address is the value in register 1 added to the value in register 2. Then it stores the result into register 1.

```urcl
LLOD R3 .foo 5
```

This instruction copies a value from the RAM at a specific address. This address is the address of the label "foo" added to the offset of an immediate value of 5. Then it stores the result into register 3.

### `LSTR` - List store
* **Tier:** Complex
* **Syntax:** `LSTR <Base> <Offset> <Src>`
* **Operation:** `RAM[Base + Offset] = Src`
* **Operands:** Register, Register, Register | Register, Register, Immediate | Register, Immediate, Register | Register, Immediate, Immediate | Immediate, Register, Register | Immediate, Register, Immediate | Immediate, Immediate, Register | Immediate, Immediate, Immediate

```urcl
LSTR R1 R2 R3
```

This instruction writes the value in register 3 into the RAM at a specific address. This address is the value in register 1 added to the value in register 2.

```urcl
LSTR .foo 5 R3
```

This instruction writes the value in register 3 into the RAM at a specific address. This address is the address of the label "foo" added to an immediate value of 5.

### `SDIV` - Signed division
* **Tier:** Complex
* **Syntax:** `SDIV <Dst> <Src1> <Src2>`
* **Operation:** `Dst = signed Src1 / signed Src2` (rounded towards zero)
* **Operands:** Register, Register, Register | Register, Register, Immediate | Register, Immediate, Register

```urcl
SDIV R1 R1 R2
```

This instruction divides the value in register 1 by the value in register 2, then it stores the result into register 1.

```urcl
SDIV R3 -5 R2
```

This instruction divides the immediate value of -5 by the value in register 2 and stores the result into register 3.

> [!TIP]
> *This is integer division. So, the result is rounded towards zero (down if the result is positive, up if the result is negative) to the nearest integer.*

### `SBRL` - Signed branch if less than
* **Tier:** Complex
* **Syntax:** `SBRL <Dst> <Src1> <Src2>`
* **Operation:** `if (signed)Src1 < (signed)Src2 then PC = Dst`
* **Operands:** Immediate, Register, Register | Immediate, Register, Immediate | Immediate, Immediate, Register | Register, Register, Register | Register, Register, Immediate | Register, Immediate, Register

```urcl
SBRL R1 5 R2
```

This instruction branches to the instruction pointed to by the value in register 1 if the immediate value of 5 is less than the value in register 2.

```urcl
SBRL .foo R1 -5
```

This instruction branches to the instruction pointed to by the label "foo" if the value in register 1 is less than the immediate value of -5.

### `SBRG` - Signed branch if greater than
* **Tier:** Complex
* **Syntax:** `SBRG <Dst> <Src1> <Src2>`
* **Operation:** `if (signed)Src1 > (signed)Src2 then PC = Dst`
* **Operands:** Immediate, Register, Register | Immediate, Register, Immediate | Immediate, Immediate, Register | Register, Register, Register | Register, Register, Immediate | Register, Immediate, Register

```urcl
SBRG R1 5 R2
```

This instruction branches to the instruction pointed to by the value in register 1 if the immediate value of 5 is greater than the value in register 2.

```urcl
SBRG .foo R1 -5
```

This instruction branches to the instruction pointed to by the label "foo" if the value in register 1 is greater than the immediate value of -5.

### `SBLE` - Signed branch if less than or equal to
* **Tier:** Complex
* **Syntax:** `SBLE <Dst> <Src1> <Src2>`
* **Operation:** `if (signed)Src1 <= (signed)Src2 then PC = Dst`
* **Operands:** Immediate, Register, Register | Immediate, Register, Immediate | Immediate, Immediate, Register | Register, Register, Register | Register, Register, Immediate | Register, Immediate, Register

```urcl
SBLE R1 5 R2
```

This instruction branches to the instruction pointed to by the value in register 1 if the immediate value of 5 is less than or equal to the value in register 2.

```urcl
SBLE .foo R1 -5
```

This instruction branches to the instruction pointed to by the label "foo" if the value in register 1 is less than or equal to the immediate value of -5.

### `SBGE` - Signed branch if greater than or equal to
* **Tier:** Complex
* **Syntax:** `SBGE <Dst> <Src1> <Src2>`
* **Operation:** `if (signed)Src1 >= (signed)Src2 then PC = Dst`
* **Operands:** Immediate, Register, Register | Immediate, Register, Immediate | Immediate, Immediate, Register | Register, Register, Register | Register, Register, Immediate | Register, Immediate, Register

```urcl
SBGE R1 5 R2
```

This instruction branches to the instruction pointed to by the value in register 1 if the immediate value of 5 is greater than or equal to the value in register 2.

```urcl
SBGE .foo R1 -5
```

This instruction branches to the instruction pointed to by the label "foo" if the value in register 1 is greater than or equal to the immediate value of -5.

### `SSETL` - Signed set if less than
* **Tier:** Complex
* **Syntax:** `SSETL <Dst> <Src1> <Src2>`
* **Operation:** `Dst = ((signed)Src1 < (signed)Src2) ? @MAX : 0`
* **Operands:** Register, Register, Register | Register, Register, Immediate | Register, Immediate, Register

```urcl
SSETL R1 R1 R2
```

This instruction will write all 1's into register 1 if the value in register 1 is less than the value in register 2, otherwise it will write 0 into register 1.

```urcl
SSETL R2 R1 5
```

This instruction will write all 1's into register 2 if the value in register 1 is less than the immediate value of 5, otherwise it will write 0 into register 2.

### `SSETG` - Signed set if greater than
* **Tier:** Complex
* **Syntax:** `SSETG <Dst> <Src1> <Src2>`
* **Operation:** `Dst = ((signed)Src1 > (signed)Src2) ? @MAX : 0`
* **Operands:** Register, Register, Register | Register, Register, Immediate | Register, Immediate, Register

```urcl
SSETG R1 R1 R2
```

This instruction will write all 1's into register 1 if the value in register 1 is greater than the value in register 2, otherwise it will write 0 into register 1.

```urcl
SSETG R2 R1 5
```

This instruction will write all 1's into register 2 if the value in register 1 is greater than the immediate value of 5, otherwise it will write 0 into register 2.

### `SSETLE` - Signed set if less than or equal to
* **Tier:** Complex
* **Syntax:** `SSETLE <Dst> <Src1> <Src2>`
* **Operation:** `Dst = ((signed)Src1 <= (signed)Src2) ? @MAX : 0`
* **Operands:** Register, Register, Register | Register, Register, Immediate | Register, Immediate, Register

```urcl
SSETLE R1 R1 R2
```

This instruction will write all 1's into register 1 if the value in register 1 is less than or equal to the value in register 2, otherwise it will write 0 into register 1.

```urcl
SSETLE R2 R1 5
```

This instruction will write all 1's into register 2 if the value in register 1 is less than or equal to the immediate value of 5, otherwise it will write 0 into register 2.

### `SSETGE` - Signed set if greater than or equal to
* **Tier:** Complex
* **Syntax:** `SSETGE <Dst> <Src1> <Src2>`
* **Operation:** `Dst = ((signed)Src1 >= (signed)Src2) ? @MAX : 0`
* **Operands:** Register, Register, Register | Register, Register, Immediate | Register, Immediate, Register

```urcl
SSETGE R1 R1 R2
```

This instruction will write all 1's into register 1 if the value in register 1 is greater than or equal to the value in register 2, otherwise it will write 0 into register 1.

```urcl
SSETGE R2 R1 5
```

This instruction will write all 1's into register 2 if the value in register 1 is greater than or equal to the immediate value of 5, otherwise it will write 0 into register 2.

### `ABS` - Absolute value
* **Tier:** Complex
* **Syntax:** `ABS <Dst> <Src1>`
* **Operation:** `Dst = (Src1 negative, i.e. topmost bit active) ? -Src1 : Src1`
* **Operands:** Register, Register | Register, Immediate

```urcl
ABS R1 R2
```

This instruction calculates the absolute value of the number in register 2 and stores the result into register 1.

```urcl
ABS R3 -5
```

This instruction calculates the absolute value of the immediate value -5 and stores the result (5) into register 3.

### `MEMCPY` - Memory Copy
* **Tier:** Complex
* **Syntax:** `MEMCPY <Dst> <Src1> <Length>`
* **Operation:** `for i in 0..Length-1: RAM[Dst + i] = RAM[Src1 + i]`
* **Operands:** Register, Register, Register | Register, Register, Immediate | Register, Immediate, Register | Register, Immediate, Immediate | Immediate, Register, Register | Immediate, Register, Immediate | Immediate, Immediate, Register | Immediate, Immediate, Immediate

```urcl
MEMCPY R1 R2 R3
```

This instruction will copy an array of data that has a length of the value in register 3, from the address in register 2 to the address in register 1.

```urcl
MEMCPY M65 M0 5
```

This instruction will copy an array of data that is 5 words long from address M0 to address M65.

> [!TIP]
> *This is the same as a CPY instruction except it copies a group of data instead of only a single word.*

### `UMLT` - Upper Multiplication
* **Tier:** Complex
* **Syntax:** `UMLT <Dst> <Src1> <Src2>`
* **Operation:** `Dst = upper half of (unsigned Src1 * unsigned Src2)`
* **Operands:** Register, Register, Register | Register, Register, Immediate | Register, Immediate, Register

```urcl
UMLT R1 R2 R3
```

This instruction multiplies the value in register 2 with the value in register 3, then writes the upper half of the answer into register 1.

```urcl
UMLT R1 R2 5
```

This instruction multiplies the value in register 2 with the immediate value 5, then writes the upper half of the answer into register 1.

> [!TIP]
> *Multiplication of two base 2 numbers results in a value that occupies up to double the number of bits to represent. This instruction returns the upper half of that answer instead of the lower half which is what MLT does. In a BITS 8 program, multiplying two values results in a 16 bit value. UMLT returns the upper 8 bits of the 16 bit result. Note that this is unsigned.*

### `SUMLT` - Signed Upper Multiplication
* **Tier:** Complex
* **Syntax:** `SUMLT <Dst> <Src1> <Src2>`
* **Operation:** `Dst = upper half of (signed Src1 * signed Src2)`
* **Operands:** Register, Register, Register | Register, Register, Immediate | Register, Immediate, Register

```urcl
SUMLT R1 R2 R3
```

This instruction multiplies the signed value in register 2 with the signed value in register 3, then writes the upper half of the answer into register 1.

```urcl
SUMLT R1 R2 5
```

This instruction multiplies the signed value in register 2 with the signed immediate value 5, then writes the upper half of the answer into register 1.

> [!TIP]
> *Multiplication of two base 2 numbers results in a value that occupies up to double the number of bits to represent. This instruction returns the upper half of that answer instead of the lower half which is what MLT does. In a BITS 8 program, multiplying two values results in a 16 bit value. SUMLT returns the upper 8 bits of the 16 bit result. Note that this is signed.*

## **Untranslatable Instructions**
These instructions cannot be translated into other URCL instructions and must be directly supported by the target CPU in order for a URCL program using these to be ran.

These include instructions that do not have translations yet, the I/O instructions, as well as other more complex hardware specific instructions.

> [!TIP]
> *If a target CPU defines its own custom instructions as an extension to the base URCL instructions, those instructions will likely fall into this category.*

### `IN` - In
* **Tier:** Untranslatable
* **Syntax:** `IN <Port> <Dst1> [<Dst2> ...]`
* **Operation:** `Read from the port and write the result into the destination registers`
* **Operands:** 1 or more operands, entirely dependent on the port being used. Port, Register [Register ...]

```urcl
IN %RNG R1
```

This instruction reads from the port "RNG" (which is defined in the port documentation as a random number generator) and the result is written into register 1.

```urcl
IN %MOUSE_COORD R1 R2
```

This instruction reads from the port "MOUSE_COORD" (which is **not** defined in the port documentation so it should be defined somewhere by the programmer), and the result is written into both register 1 and register 2.

> [!TIP]
> *Specific ports are defined in the Ports section. Ports can also be made up and do not have to follow the official documentation. In this case the programmer should define what is meant by each port if it is not obvious. A simple comment in the code is usually fine.*

### `OUT` - Out
* **Tier:** Untranslatable
* **Syntax:** `OUT <Port> <Src1> [<Src2> ...]`
* **Operation:** `Write the values to the port`
* **Operands:** 1 or more operands, entirely dependent on the port being used. Port, Register | Port, Immediate | Port, Register, Register

```urcl
OUT %RNG R1
```

This instruction reads the value in register 1 and writes it into the port "RNG" (which is defined in the port documentation as a random number generator).

```urcl
OUT %PIXEL R1 R2 R3
```

This instruction reads the values in registers 1, 2 and 3, then it writes them into port "PIXEL".

### `ITOF` - Integer To Float
* **Tier:** Untranslatable
* **Syntax:** `ITOF <Dst> <Src1>`
* **Operation:** `Dst = float(Signed integer Src1)`
* **Operands:** Register, Register | Register, Immediate

```urcl
ITOF R1 R2
```

This instruction reads the value in register 2 and converts it to a floating point format (of the target's choosing). Then it stores the result into register 1.

```urcl
ITOF R3 5
```

This instruction takes the immediate value 5 and converts it to a floating point format. Then writes it into register 3.

> [!TIP]
> *Note that the exact floating point format used is not defined. This means that the target may choose to use whatever format that is most suitable for them. Beware that floating point instructions may act slightly differently depending on how the target handles floats.*

### `FTOI` - Float To Integer (floor)
* **Tier:** Untranslatable
* **Syntax:** `FTOI <Dst> <Src1>`
* **Operation:** `Dst = floor(Signed integer of float Src1)`
* **Operands:** Register, Register | Register, Immediate

```urcl
FTOI R1 R2
```

This instruction reads the value in register 2 and converts from floating point format to a signed integer by rounding the float down. Then it stores the result into register 1.

```urcl
FTOI R3 6.9
```

This instruction takes the floating point value of 6.9 (as an immediate value) and converts it to a signed integer by rounding the float down. Then writes it into register 3.

> [!TIP]
> *The float is floored before converting to a signed integer. So 6.9 as a float is converted to 6 instead of 7. Different targets may have float formats with different ranges and accuracies which can lead to the program acting differently across those targets.*

### `FRTOI` - Float To Integer (nearest)
* **Tier:** Untranslatable
* **Syntax:** `FRTOI <Dst> <Src1>`
* **Operation:** `Dst = round(Signed integer of float Src1)`
* **Operands:** Register, Register | Register, Immediate

```urcl
FRTOI R1 R2
```

This instruction reads the value in register 2 and converts from floating point format to a signed integer by rounding to the nearest integer. Then it stores the result into register 1.

```urcl
FRTOI R3 6.9
```

This instruction takes the floating point value of 6.9 (as an immediate value) and converts it to a signed integer by rounding to the nearest integer. Then writes it into register 3.

> [!TIP]
> *The float is rounded before converting to a signed integer. So 6.9 as a float is converted to 7.*

### `FADD` - Float Addition
* **Tier:** Untranslatable
* **Syntax:** `FADD <Dst> <Src1> <Src2>`
* **Operation:** `Dst = Src1 + Src2` (both interpreted as floats)
* **Operands:** Register, Register, Register | Register, Register, Immediate | Register, Immediate, Register | Register, Immediate, Immediate

```urcl
FADD R1 R2 R3
```

This instruction reads the values in register 2 and register 3. Then it adds them together and stores the result into register 1.

```urcl
FADD R3 R4 6.9
```

This instruction reads the value in register 4 and takes the floating point value of 6.9 (as an immediate value). Then it adds them together and stores the result into register 3.

### `FSUB` - Float Subtraction
* **Tier:** Untranslatable
* **Syntax:** `FSUB <Dst> <Src1> <Src2>`
* **Operation:** `Dst = Src1 - Src2` (both interpreted as floats)
* **Operands:** Register, Register, Register | Register, Register, Immediate | Register, Immediate, Register | Register, Immediate, Immediate

```urcl
FSUB R1 R2 R3
```

This instruction subtracts the value in register 3 from register 2. Then it stores the result into register 1.

```urcl
FSUB R3 R4 6.9
```

This instruction subtracts the floating point value of 6.9 (as an immediate value) from the value in register 4. Then it stores the result into register 3.

### `FMLT` - Float Multiplication
* **Tier:** Untranslatable
* **Syntax:** `FMLT <Dst> <Src1> <Src2>`
* **Operation:** `Dst = Src1 * Src2` (both interpreted as floats)
* **Operands:** Register, Register, Register | Register, Register, Immediate | Register, Immediate, Register | Register, Immediate, Immediate

```urcl
FMLT R1 R2 R3
```

This instruction reads the values in register 2 and register 3. Then it multiplies them together and stores the result into register 1.

```urcl
FMLT R3 R4 6.9
```

This instruction reads the value in register 4 and takes the floating point value of 6.9 (as an immediate value). Then it multiplies them together and stores the result into register 3.

### `FDIV` - Float Division
* **Tier:** Untranslatable
* **Syntax:** `FDIV <Dst> <Src1> <Src2>`
* **Operation:** `Dst = Src1 / Src2` (both interpreted as floats)
* **Operands:** Register, Register, Register | Register, Register, Immediate | Register, Immediate, Register | Register, Immediate, Immediate

```urcl
FDIV R1 R2 R3
```

This instruction divides the values in register 2 by the value in register 3. Then it stores the result into register 1.

```urcl
FDIV R3 R4 6.9
```

This instruction divides the value in register 4 by the floating point value of 6.9 (as an immediate value). Then it stores the result into register 3.

> [!TIP]
> *The behaviour of division by zero is entirely dependent on the target CPU. Different target CPUs may handle division by zero differently.*

### `FSQRT` - Float Square Root
* **Tier:** Untranslatable
* **Syntax:** `FSQRT <Dst> <Src1>`
* **Operation:** `Dst = sqrt(Src1)` (interpreted as a float)
* **Operands:** Register, Register | Register, Immediate

```urcl
FSQRT R1 R2
```

This instruction reads the value in register 2 and square roots it. Then it stores the result into register 1.

```urcl
FSQRT R3 6.9
```

This instruction takes the floating point value of 6.9 (as an immediate value) and square roots it. Then writes it into register 3.

> [!TIP]
> *The behaviour of square rooting a negative number is entirely dependent on the target CPU. Different target CPUs may handle negative square root differently.*

### `FABS` - Float Absolute
* **Tier:** Untranslatable
* **Syntax:** `FABS <Dst> <Src1>`
* **Operation:** `Dst = |Src1|` (interpreted as a float)
* **Operands:** Register, Register | Register, Immediate

```urcl
FABS R1 R2
```

This instruction reads the value in register 2, then stores the positive version of it into register 1.

```urcl
FABS R3 6.9
```

This instruction takes the floating point value of 6.9 (as an immediate value), then stores the positive version of it into register 3.

# **INSTRUCTION TRANSLATIONS**
All Basic instructions can be translated into Core instructions and all Complex instructions can be translated into Basic and Core instructions.

This section covers the translations for each instruction.

> [!TIP]
> *In this section "\<A\>" refers to the first operand, "\<B\>" refers to the second operand and "\<C\>" refers to the third operand.*

> [!TIP]
> *There are multiple translations for different operands. Each with specific conditions where that translation is valid. So, of the translations where the conditions are met, the shortest translation should be used.*

> [!TIP]
> *All relative values must be converted into labels before translating. This is to prevent relative values from being broken as the translations are usually longer than one instruction.*

> [!TIP]
> *Beware that most of the Basic translations require temporary registers. Ensure the target CPU has enough temporary registers available before converting.*

## **Basic Instruction Translations**
### `ADD`
| **Operand 1 \<A\>** | **Operand 2 \<B\>** | **Operand 3 \<C\>** | **Condition** | **Translation** |
| :-: | :-: | :-: | :-: | :-: |
| Register | Register | Register | Any | None |
| Register | Register | Immediate | A temporary register is required | `IMM <tempREG> <C>`<br>`ADD <A> <B> <tempREG>` |
| Register | Immediate | Register | A temporary register is required | `IMM <tempREG> <B>`<br>`ADD <A> <tempREG> <C>` |
| Register | Immediate | Immediate | Two temporary registers are required | `IMM <tempREG1> <B>`<br>`IMM <tempREG2> <C>`<br>`ADD <A> <tempREG1> <tempREG2>` |

### `RSH`
| **Operand 1 \<A\>** | **Operand 2 \<B\>** | **Condition** | **Translation** |
| :-: | :-: | :-: | :-: |
| Register | Register | Any | None |
| Register | Immediate | A temporary register is required | `IMM <tempREG> <B>`<br>`RSH <A> <tempREG>` |

### `LOD`
| **Operand 1 \<A\>** | **Operand 2 \<B\>** | **Condition** | **Translation** |
| :-: | :-: | :-: | :-: |
| Register | Register | Any | None |
| Register | Immediate | A temporary register is required | `IMM <tempREG> <B>`<br>`LOD <A> <tempREG>` |

### `STR`
| **Operand 1 \<A\>** | **Operand 2 \<B\>** | **Condition** | **Translation** |
| :-: | :-: | :-: | :-: |
| Register | Register | Any | None |
| Register | Immediate | A temporary register is required | `IMM <tempREG> <B>`<br>`STR <A> <tempREG>` |
| Immediate | Register | A temporary register is required | `IMM <tempREG> <A>`<br>`STR <tempREG> <B>` |
| Immediate | Immediate | Two temporary registers are required | `IMM <tempREG1> <A>`<br>`IMM <tempREG2> <B>`<br>`STR <tempREG1> <tempREG2>` |

### `BGE`
| **Operand 1 \<A\>** | **Operand 2 \<B\>** | **Operand 3 \<C\>** | **Condition** | **Translation** |
| :-: | :-: | :-: | :-: | :-: |
| Register | Register | Register | Any | None |
| Register | Register | Immediate | A temporary register is required | `IMM <tempREG> <C>`<br>`BGE <A> <B> <tempREG>` |
| Register | Immediate | Register | A temporary register is required | `IMM <tempREG> <B>`<br>`BGE <A> <tempREG> <C>` |
| Immediate | Register | Register | A temporary register is required | `IMM <tempREG> <A>`<br>`BGE <tempREG> <B> <C>` |
| Immediate | Register | Immediate | Two temporary registers are required | `IMM <tempREG1> <A>`<br>`IMM <tempREG2> <C>`<br>`BGE <tempREG1> <B> <tempREG2>` |
| Immediate | Immediate | Register | Two temporary registers are required | `IMM <tempREG1> <A>`<br>`IMM <tempREG2> <B>`<br>`BGE <tempREG1> <tempREG2> <C>` |

### `NOR`
| **Operand 1 \<A\>** | **Operand 2 \<B\>** | **Operand 3 \<C\>** | **Condition** | **Translation** |
| :-: | :-: | :-: | :-: | :-: |
| Register | Register | Register | Any | None |
| Register | Register | Immediate | A temporary register is required | `IMM <tempREG> <C>`<br>`NOR <A> <B> <tempREG>` |
| Register | Immediate | Register | A temporary register is required | `IMM <tempREG> <B>`<br>`NOR <A> <tempREG> <C>` |

### `SUB`
> [!TIP]
> *If the Operand types are not specified, then the translation applies to all possible combinations of operand types.*

| **Condition** | **Translation** |
| :-: | :-: |
| \<B\> is the same as \<C\> | `MOV <A> R0` |
| \<A\> is distinct from \<B\> | `NOT <A> <C>`<br>`ADD <A> <A> <B>`<br>`INC <A> <A>` |
| \<A\> is distinct from \<C\> and \<C\> is a register | `NOT <C> <C>`<br>`ADD <A> <B> <C>`<br>`INC <A> <A>`<br>`NOT <C> <C>` |
| \<A\> is not R1 | `PSH R1`<br>`NOT R1 <C>`<br>`ADD <A> <B> R1`<br>`INC <A> <A>`<br>`POP R1` |
| \<A\> is not R2 | `PSH R2`<br>`NOT R2 <C>`<br>`ADD <A> <B> R2`<br>`INC <A> <A>`<br>`POP R2` |

### `JMP`
| **Condition** | **Translation** |
| :-: | :-: |
| Any | `BGE <A> R0 R0` |

### `MOV`
| **Condition** | **Translation** |
| :-: | :-: |
| Any | `ADD <A> <B> R0` |

### `NOP`
| **Condition** | **Translation** |
| :-: | :-: |
| Any | `MOV R0 R0` |

### `IMM`
| **Condition** | **Translation** |
| :-: | :-: |
| Any | `ADD <A> <B> R0` |

### `LSH`
| **Condition** | **Translation** |
| :-: | :-: |
| Any | `ADD <A> <B> <B>` |

### `INC`
| **Condition** | **Translation** |
| :-: | :-: |
| Any | `ADD <A> <B> 1` |

### `DEC`
| **Condition** | **Translation** |
| :-: | :-: |
| Any | `ADD <A> <B> @MAX` |

> [!TIP]
> *Some of the translations include instructions that are in the same category as the original instruction. If this is the case, then the code will need further translation if the goal is to lower the tier of instructions.*

### `NEG`
| **Condition** | **Translation** |
| :-: | :-: |
| Any | `NOT <A> <B>`<br>`INC <A> <A>` |

### `AND`
| **Condition** | **Translation** |
| :-: | :-: |
| \<B\> is the same as \<C\> | `MOV <A> <C>` |
| \<A\> is distinct from \<C\> and \<C\> is a register | `NOT <A> <B>`<br>`NOT <C> <C>`<br>`NOR <A> <A> <C>`<br>`NOT <C> <C>` |
| \<A\> is distinct from \<B\> and \<B\> is a register | `NOT <B> <B>`<br>`NOT <A> <C>`<br>`NOR <A> <A> <B>`<br>`NOT <B> <B>` |
| \<A\> is distinct from R1 or R2 | `PSH R1`<br>`PSH R2`<br>`NOT R1 <B>`<br>`NOT R2 <C>`<br>`NOR <A> R1 R2`<br>`POP R2`<br>`POP R1` |
| \<A\> is distinct from R3 or R4 | `PSH R3`<br>`PSH R4`<br>`NOT R3 <B>`<br>`NOT R4 <C>`<br>`NOR <A> R3 R4`<br>`POP R4`<br>`POP R3` |

### `OR`
| **Condition** | **Translation** |
| :-: | :-: |
| Any | `NOR <A> <B> <C>`<br>`NOT <A> <A>` |

### `NOT`
| **Condition** | **Translation** |
| :-: | :-: |
| Any | `NOR <A> <B> R0` |

### `XNOR`
| **Condition** | **Translation** |
| :-: | :-: |
| \<B\> is the same as \<C\> | `IMM <A> @MAX` |
| \<A\> is distinct from R1 | `PSH R1`<br>`AND R1 <B> <C>`<br>`NOR <A> <B> <C>`<br>`OR <A> <A> R1`<br>`POP R1` |
| \<A\> is distinct from R2 | `PSH R2`<br>`AND R2 <B> <C>`<br>`NOR <A> <B> <C>`<br>`OR <A> <A> R2`<br>`POP R2` |

### `XOR`
| **Condition** | **Translation** |
| :-: | :-: |
| \<B\> is the same as \<C\> | `MOV <A> R0` |
| \<A\> is distinct from R1 | `PSH R1`<br>`AND R1 <B> <C>`<br>`NOR <A> <B> <C>`<br>`NOR <A> <A> R1`<br>`POP R1` |
| \<A\> is distinct from R2 | `PSH R2`<br>`AND R2 <B> <C>`<br>`NOR <A> <B> <C>`<br>`NOR <A> <A> R2`<br>`POP R2` |

### `NAND`
| **Condition** | **Translation** |
| :-: | :-: |
| \<B\> is the same as \<C\> | `NOT <A> <B>` |
| \<A\> is distinct from \<C\> and \<C\> is a register | `NOT <A> <B>`<br>`NOT <C> <C>`<br>`NOR <A> <A> <C>`<br>`NOT <C> <C>`<br>`NOT <A> <A>` |
| \<A\> is distinct from \<B\> and \<B\> is a register | `NOT <B> <B>`<br>`NOT <A> <C>`<br>`NOR <A> <A> <B>`<br>`NOT <B> <B>`<br>`NOT <A> <A>` |
| \<A\> is distinct from R1 | `PSH R1`<br>`NOT R1 <B>`<br>`NOT <A> <C>`<br>`NOR <A> <A> R1`<br>`POP R1`<br>`NOT <A> <A>` |
| \<A\> is distinct from R2 | `PSH R2`<br>`NOT R2 <B>`<br>`NOT <A> <C>`<br>`NOR <A> <A> R2`<br>`POP R2`<br>`NOT <A> <A>` |

### `BRL`
| **Condition** | **Translation** |
| :-: | :-: |
| Any | `BGE ~+2 <B> <C>`<br>`JMP <A>` |

### `BRG`
| **Condition** | **Translation** |
| :-: | :-: |
| Any | `BGE ~+2 <C> <B>`<br>`JMP <A>` |

### `BRE`
| **Condition** | **Translation** |
| :-: | :-: |
| Any | `BGE ~+2 <B> <C>`<br>`JMP ~+4`<br>`BGE ~+2 <C> <B>`<br>`JMP ~+2`<br>`JMP <A>` |

### `BNE`
| **Condition** | **Translation** |
| :-: | :-: |
| Any | `BGE ~+2 <B> <C>`<br>`JMP <A>`<br>`BGE ~+2 <C> <B>`<br>`JMP <A>` |

### `BOD`
| **Condition** | **Translation** |
| :-: | :-: |
| Any | `PSH R1`<br>`AND R1 <B> 1`<br>`BGE ~+3 R1 1`<br>`POP R1`<br>`JMP ~+3`<br>`POP R1`<br>`JMP <A>` |

### `BEV`
| **Condition** | **Translation** |
| :-: | :-: |
| Any | `PSH R1`<br>`AND R1 <B> 1`<br>`BGE ~+3 R1 1`<br>`POP R1`<br>`JMP <A>`<br>`POP R1` |

### `BLE`
| **Condition** | **Translation** |
| :-: | :-: |
| Any | `BGE <A> <C> <B>` |

### `BRZ`
| **Condition** | **Translation** |
| :-: | :-: |
| Any | `BGE ~+2 <B> 1`<br>`JMP <A>` |

### `BNZ`
| **Condition** | **Translation** |
| :-: | :-: |
| Any | `BGE <A> <B> 1` |

### `BRN`
| **Condition** | **Translation** |
| :-: | :-: |
| Any | `BGE <A> <B> @MSB` |

### `BRP`
| **Condition** | **Translation** |
| :-: | :-: |
| Any | `BGE ~+2 <B> @MSB`<br>`JMP <A>` |

### `HLT`
| **Condition** | **Translation** |
| :-: | :-: |
| Any | `JMP ~+0` |

### `CPY`
| **Condition** | **Translation** |
| :-: | :-: |
| A temporary register is required | `LOD <tempREG> <B>`<br>`STR <A> <tempREG>` |
| \<A\> is distinct from R1 | `PSH R1`<br>`LOD R1 <B>`<br>`STR <A> R1`<br>`POP R1` |
| \<A\> is distinct from R2 | `PSH R2`<br>`LOD R2 <B>`<br>`STR <A> R2`<br>`POP R2` |

### `BRC`
| **Condition** | **Translation** |
| :-: | :-: |
| A temporary register is required | `ADD <tempREG> <B> <C>`<br>`BRL <A> <tempREG> <B>`<br>`BRL <A> <tempREG> <C>` |

### `BNC`
| **Condition** | **Translation** |
| :-: | :-: |
| A temporary register is required | `ADD <tempREG> <B> <C>`<br>`BRL ~+3 <tempREG> <B>`<br>`BRL ~+2 <tempREG> <C>`<br>`JMP <A>` |

## **Complex Instruction Translations**
### `MLT`
| **Condition** | **Extra Information** | **Translation** |
| :-: | :-: | :-: |
| \<A\> is distinct from R1 and \<A\> is distinct from R2 | Shift and Add | `PSH R1`<br>`PSH R2`<br>`MOV R1 <B>`<br>`MOV R2 <C>`<br>`MOV <A> R0`<br>`BEV ~+2 R2`<br>`ADD <A> <A> R1`<br>`RSH R2 R2`<br>`LSH R1 R1`<br>`BNZ ~-4 R2`<br>`POP R2`<br>`POP R1` |
| \<A\> is distinct from R3 and \<A\> is distinct from R4 | Shift and Add | `PSH R3`<br>`PSH R4`<br>`MOV R3 <B>`<br>`MOV R4 <C>`<br>`MOV <A> R0`<br>`BEV ~+2 R4`<br>`ADD <A> <A> R3`<br>`RSH R4 R4`<br>`LSH R3 R3`<br>`BNZ ~-4 R4`<br>`POP R4`<br>`POP R3` |
| \<A\> is distinct from R1 and \<A\> is distinct from R2 | Repeated Addition | `PSH R1`<br>`PSH R2`<br>`MOV R1 <C>`<br>`MOV R2 <B>`<br>`MOV <A> R0`<br>`BRZ ~+4 R1`<br>`DEC R1 R1`<br>`ADD <A> <A> R2`<br>`BNZ ~-2 R1`<br>`POP R2`<br>`POP R1` |
| \<A\> is distinct from R3 and \<A\> is distinct from R4 | Repeated Addition | `PSH R3`<br>`PSH R4`<br>`MOV R3 <C>`<br>`MOV R4 <B>`<br>`MOV <A> R0`<br>`BRZ ~+4 R3`<br>`DEC R3 R3`<br>`ADD <A> <A> R4`<br>`BNZ ~-2 R3`<br>`POP R4`<br>`POP R3` |

### `DIV`
| **Condition** | **Extra Information** | **Translation** |
| :-: | :-: | :-: |
| \<A\> is distinct from R1 and \<A\> is distinct from \<C\> | Repeated Subtraction | `BRL ~+9 <B> <C>`<br>`PSH R1`<br>`MOV R1 <B>`<br>`MOV <A> R0`<br>`INC <A> <A>`<br>`SUB R1 R1 <C>`<br>`BGE ~-2 R1 <C>`<br>`POP R1`<br>`JMP ~+2`<br>`MOV <A> R0` |
| \<A\> is distinct from R2 and \<A\> is distinct from \<C\> | Repeated Subtraction | `BRL ~+9 <B> <C>`<br>`PSH R2`<br>`MOV R2 <B>`<br>`MOV <A> R0`<br>`INC <A> <A>`<br>`SUB R2 R2 <C>`<br>`BGE ~-2 R2 <C>`<br>`POP R2`<br>`JMP ~+2`<br>`MOV <A> R0` |
| \<A\> is distinct from R1 and \<A\> is distinct from R2 | Repeated Subtraction | `BRL ~+13 <B> <C>`<br>`PSH R1`<br>`PSH R2`<br>`MOV R1 <B>`<br>`MOV R2 <C>`<br>`MOV <A> R0`<br>`INC <A> <A>`<br>`SUB R1 R1 R2`<br>`BGE ~-2 R1 R2`<br>`POP R2`<br>`POP R1`<br>`JMP ~+2`<br>`MOV <A> R0` |
| \<A\> is distinct from R3 and \<A\> is distinct from R4 | Repeated Subtraction | `BRL ~+13 <B> <C>`<br>`PSH R3`<br>`PSH R4`<br>`MOV R3 <B>`<br>`MOV R4 <C>`<br>`MOV <A> R0`<br>`INC <A> <A>`<br>`SUB R3 R3 R4`<br>`BGE ~-2 R3 R4`<br>`POP R4`<br>`POP R3`<br>`JMP ~+2`<br>`MOV <A> R0` |

### `MOD`
| **Condition** | **Extra Information** | **Translation** |
| :-: | :-: | :-: |
| \<A\> is distinct from \<C\> | Repeated Subtraction | `MOV <A> <B>`<br>`BRL ~+3 <A> <C>`<br>`SUB <A> <A> <C>`<br>`JMP ~-2` |
| \<A\> is distinct from R1 and \<B\> is distinct from R1 | Repeated Subtraction | `PSH R1`<br>`MOV R1 <C>`<br>`MOV <A> <B>`<br>`BRL ~+3 <A> R1`<br>`SUB <A> <A> R1`<br>`JMP ~-2`<br>`POP R1` |
| \<A\> is distinct from R2 and \<B\> is distinct from R2 | Repeated Subtraction | `PSH R2`<br>`MOV R2 <C>`<br>`MOV <A> <B>`<br>`BRL ~+3 <A> R2`<br>`SUB <A> <A> R2`<br>`JMP ~-2`<br>`POP R2` |
| \<A\> is distinct from R3 and \<B\> is distinct from R3 | Repeated Subtraction | `PSH R3`<br>`MOV R3 <C>`<br>`MOV <A> <B>`<br>`BRL ~+3 <A> R3`<br>`SUB <A> <A> R3`<br>`JMP ~-2`<br>`POP R3` |

### `BSR`
| **Condition** | **Translation** |
| :-: | :-: |
| \<A\> is distinct from R1 and \<B\> is distinct from R1 | `PSH R1`<br>`MOV R1 <C>`<br>`MOV <A> <B>`<br>`BRZ ~+4 R1`<br>`RSH <A> <A>`<br>`DEC R1 R1`<br>`JMP ~-3`<br>`POP R1` |
| \<A\> is distinct from R2 and \<B\> is distinct from R2 | `PSH R2`<br>`MOV R2 <C>`<br>`MOV <A> <B>`<br>`BRZ ~+4 R2`<br>`RSH <A> <A>`<br>`DEC R2 R2`<br>`JMP ~-3`<br>`POP R2` |
| \<A\> is distinct from R3 and \<B\> is distinct from R3 | `PSH R3`<br>`MOV R3 <C>`<br>`MOV <A> <B>`<br>`BRZ ~+4 R3`<br>`RSH <A> <A>`<br>`DEC R3 R3`<br>`JMP ~-3`<br>`POP R3` |

### `BSL`
| **Condition** | **Translation** |
| :-: | :-: |
| \<A\> is distinct from R1 and \<B\> is distinct from R1 | `PSH R1`<br>`MOV R1 <C>`<br>`MOV <A> <B>`<br>`BRZ ~+4 R1`<br>`LSH <A> <A>`<br>`DEC R1 R1`<br>`JMP ~-3`<br>`POP R1` |
| \<A\> is distinct from R2 and \<B\> is distinct from R2 | `PSH R2`<br>`MOV R2 <C>`<br>`MOV <A> <B>`<br>`BRZ ~+4 R2`<br>`LSH <A> <A>`<br>`DEC R2 R2`<br>`JMP ~-3`<br>`POP R2` |
| \<A\> is distinct from R3 and \<B\> is distinct from R3 | `PSH R3`<br>`MOV R3 <C>`<br>`MOV <A> <B>`<br>`BRZ ~+4 R3`<br>`LSH <A> <A>`<br>`DEC R3 R3`<br>`JMP ~-3`<br>`POP R3` |

### `SRS`
| **Condition** | **Translation** |
| :-: | :-: |
| Any | `BRN ~+3 <B>`<br>`RSH <A> <B>`<br>`JMP ~+3`<br>`RSH <A> <B>`<br>`ADD <A> <A> @MSB` |

### `BSS`
| **Condition** | **Translation** |
| :-: | :-: |
| \<A\> is distinct from R1 and \<B\> is distinct from R1 | `PSH R1`<br>`MOV R1 <C>`<br>`MOV <A> <B>`<br>`BRZ ~+4 R1`<br>`SRS <A> <A>`<br>`DEC R1 R1`<br>`JMP ~-3`<br>`POP R1` |
| \<A\> is distinct from R2 and \<B\> is distinct from R2 | `PSH R2`<br>`MOV R2 <C>`<br>`MOV <A> <B>`<br>`BRZ ~+4 R2`<br>`SRS <A> <A>`<br>`DEC R2 R2`<br>`JMP ~-3`<br>`POP R2` |
| \<A\> is distinct from R3 and \<B\> is distinct from R3 | `PSH R3`<br>`MOV R3 <C>`<br>`MOV <A> <B>`<br>`BRZ ~+4 R3`<br>`SRS <A> <A>`<br>`DEC R3 R3`<br>`JMP ~-3`<br>`POP R3` |

### `SETE`
| **Condition** | **Translation** |
| :-: | :-: |
| Any | `BRE ~+3 <B> <C>`<br>`MOV <A> R0`<br>`JMP ~+2`<br>`IMM <A> -1` |

### `SETNE`
| **Condition** | **Translation** |
| :-: | :-: |
| Any | `BNE ~+3 <B> <C>`<br>`MOV <A> R0`<br>`JMP ~+2`<br>`IMM <A> -1` |

### `SETG`
| **Condition** | **Translation** |
| :-: | :-: |
| Any | `BRG ~+3 <B> <C>`<br>`MOV <A> R0`<br>`JMP ~+2`<br>`IMM <A> -1` |

### `SETL`
| **Condition** | **Translation** |
| :-: | :-: |
| Any | `BRL ~+3 <B> <C>`<br>`MOV <A> R0`<br>`JMP ~+2`<br>`IMM <A> -1` |

### `SETGE`
| **Condition** | **Translation** |
| :-: | :-: |
| Any | `BGE ~+3 <B> <C>`<br>`MOV <A> R0`<br>`JMP ~+2`<br>`IMM <A> -1` |

### `SETLE`
| **Condition** | **Translation** |
| :-: | :-: |
| Any | `BLE ~+3 <B> <C>`<br>`MOV <A> R0`<br>`JMP ~+2`<br>`IMM <A> -1` |

### `SETC`
| **Condition** | **Translation** |
| :-: | :-: |
| A temporary register is required | `MOV <tempREG> <B>`<br>`BRG ~+2 <B> <C>`<br>`MOV <tempREG> <C>`<br>`ADD <A> <B> <C>`<br>`SETL <A> <A> <tempREG>` |
| \<A\> is distinct from R1 and \<B\> is distinct from R1 and \<C\> is distinct from R1 | `PSH R1`<br>`MOV R1 <B>`<br>`BRG ~+2 <B> <C>`<br>`MOV R1 <C>`<br>`ADD <A> <B> <C>`<br>`SETL <A> <A> R1`<br>`POP R1` |
| \<A\> is distinct from R2 and \<B\> is distinct from R2 and \<C\> is distinct from R2 | `PSH R2`<br>`MOV R2 <B>`<br>`BRG ~+2 <B> <C>`<br>`MOV R2 <C>`<br>`ADD <A> <B> <C>`<br>`SETL <A> <A> R2`<br>`POP R2` |
| \<A\> is distinct from R3 and \<B\> is distinct from R3 and \<C\> is distinct from R3 | `PSH R3`<br>`MOV R3 <B>`<br>`BRG ~+2 <B> <C>`<br>`MOV R3 <C>`<br>`ADD <A> <B> <C>`<br>`SETL <A> <A> R3`<br>`POP R3` |
| \<A\> is distinct from R4 and \<B\> is distinct from R4 and \<C\> is distinct from R4 | `PSH R4`<br>`MOV R4 <B>`<br>`BRG ~+2 <B> <C>`<br>`MOV R4 <C>`<br>`ADD <A> <B> <C>`<br>`SETL <A> <A> R4`<br>`POP R4` |

### `SETNC`
| **Condition** | **Translation** |
| :-: | :-: |
| A temporary register is required | `MOV <tempREG> <B>`<br>`BRG ~+2 <B> <C>`<br>`MOV <tempREG> <C>`<br>`ADD <A> <B> <C>`<br>`SETGE <A> <A> <tempREG>` |
| \<A\> is distinct from R1 and \<B\> is distinct from R1 and \<C\> is distinct from R1 | `PSH R1`<br>`MOV R1 <B>`<br>`BRG ~+2 <B> <C>`<br>`MOV R1 <C>`<br>`ADD <A> <B> <C>`<br>`SETGE <A> <A> R1`<br>`POP R1` |
| \<A\> is distinct from R2 and \<B\> is distinct from R2 and \<C\> is distinct from R2 | `PSH R2`<br>`MOV R2 <B>`<br>`BRG ~+2 <B> <C>`<br>`MOV R2 <C>`<br>`ADD <A> <B> <C>`<br>`SETGE <A> <A> R2`<br>`POP R2` |
| \<A\> is distinct from R3 and \<B\> is distinct from R3 and \<C\> is distinct from R3 | `PSH R3`<br>`MOV R3 <B>`<br>`BRG ~+2 <B> <C>`<br>`MOV R3 <C>`<br>`ADD <A> <B> <C>`<br>`SETGE <A> <A> R3`<br>`POP R3` |
| \<A\> is distinct from R4 and \<B\> is distinct from R4 and \<C\> is distinct from R4 | `PSH R4`<br>`MOV R4 <B>`<br>`BRG ~+2 <B> <C>`<br>`MOV R4 <C>`<br>`ADD <A> <B> <C>`<br>`SETGE <A> <A> R4`<br>`POP R4` |

### `LLOD`
| **Condition** | **Translation** |
| :-: | :-: |
| Any | `ADD <A> <B> <C>`<br>`LOD <A> <A>` |

### `LSTR`
| **Condition** | **Translation** |
| :-: | :-: |
| A temporary register is required | `ADD <tempREG> <A> <B>`<br>`STR <tempREG> <C>` |
| \<C\> is distinct from R1 | `PSH R1`<br>`ADD R1 <A> <B>`<br>`STR R1 <C>`<br>`POP R1` |
| \<C\> is distinct from R2 | `PSH R2`<br>`ADD R2 <A> <B>`<br>`STR R2 <C>`<br>`POP R2` |

### `SDIV`
| **Condition** | **Translation** |
| :-: | :-: |
| Three temporary registers are required | `IMM <tempREG1> 0`<br>`MOV <tempREG2> <B>`<br>`BRP ~+3 <B>`<br>`NEG <tempREG2> <B>`<br>`IMM <tempREG1> @MSB`<br>`MOV <tempREG3> <C>`<br>`BRP ~+3 <C>`<br>`NEG <tempREG3> <C>`<br>`ADD <tempREG1> <tempREG1> @MSB`<br>`DIV <A> <tempREG2> <tempREG3>`<br>`BRP ~+2 <A>`<br>`NEG <A> <A>` |

### `SBRL`
| **Condition** | **Translation** |
| :-: | :-: |
| Two temporary registers are required | `MOV <tempREG1> <B>`<br>`BRP ~+2 <B>`<br>`ADD <tempREG1> <B> @MSB`<br>`MOV <tempREG2> <C>`<br>`BRP ~+2 <C>`<br>`ADD <tempREG2> <C> @MSB`<br>`BRL <A> <tempREG1> <tempREG2>` |

### `SBRG`
| **Condition** | **Translation** |
| :-: | :-: |
| Two temporary registers are required | `MOV <tempREG1> <B>`<br>`BRP ~+2 <B>`<br>`ADD <tempREG1> <B> @MSB`<br>`MOV <tempREG2> <C>`<br>`BRP ~+2 <C>`<br>`ADD <tempREG2> <C> @MSB`<br>`BRG <A> <tempREG1> <tempREG2>` |

### `SBLE`
| **Condition** | **Translation** |
| :-: | :-: |
| Two temporary registers are required | `MOV <tempREG1> <B>`<br>`BRP ~+2 <B>`<br>`ADD <tempREG1> <B> @MSB`<br>`MOV <tempREG2> <C>`<br>`BRP ~+2 <C>`<br>`ADD <tempREG2> <C> @MSB`<br>`BLE <A> <tempREG1> <tempREG2>` |

### `SBGE`
| **Condition** | **Translation** |
| :-: | :-: |
| Two temporary registers are required | `MOV <tempREG1> <B>`<br>`BRP ~+2 <B>`<br>`ADD <tempREG1> <B> @MSB`<br>`MOV <tempREG2> <C>`<br>`BRP ~+2 <C>`<br>`ADD <tempREG2> <C> @MSB`<br>`BGE <A> <tempREG1> <tempREG2>` |

### `SSETL`
| **Condition** | **Translation** |
| :-: | :-: |
| Two temporary registers are required | `MOV <tempREG1> <B>`<br>`BRP ~+2 <B>`<br>`ADD <tempREG1> <B> @MSB`<br>`MOV <tempREG2> <C>`<br>`BRP ~+2 <C>`<br>`ADD <tempREG2> <C> @MSB`<br>`SETL <A> <tempREG1> <tempREG2>` |

### `SSETG`
| **Condition** | **Translation** |
| :-: | :-: |
| Two temporary registers are required | `MOV <tempREG1> <B>`<br>`BRP ~+2 <B>`<br>`ADD <tempREG1> <B> @MSB`<br>`MOV <tempREG2> <C>`<br>`BRP ~+2 <C>`<br>`ADD <tempREG2> <C> @MSB`<br>`SETG <A> <tempREG1> <tempREG2>` |

### `SSETLE`
| **Condition** | **Translation** |
| :-: | :-: |
| Two temporary registers are required | `MOV <tempREG1> <B>`<br>`BRP ~+2 <B>`<br>`ADD <tempREG1> <B> @MSB`<br>`MOV <tempREG2> <C>`<br>`BRP ~+2 <C>`<br>`ADD <tempREG2> <C> @MSB`<br>`SETLE <A> <tempREG1> <tempREG2>` |

### `SSETGE`
| **Condition** | **Translation** |
| :-: | :-: |
| Two temporary registers are required | `MOV <tempREG1> <B>`<br>`BRP ~+2 <B>`<br>`ADD <tempREG1> <B> @MSB`<br>`MOV <tempREG2> <C>`<br>`BRP ~+2 <C>`<br>`ADD <tempREG2> <C> @MSB`<br>`SETGE <A> <tempREG1> <tempREG2>` |

### `ABS`
| **Condition** | **Translation** |
| :-: | :-: |
| Any | `MOV <A> <B>`<br>`BRP ~+2 <A>`<br>`NEG <A> <A>` |

### `MEMCPY`
| **Condition** | **Translation** |
| :-: | :-: |
| Four temporary registers are required | `BRZ ~+10 <C>`<br>`MOV <tempREG1> <A>`<br>`MOV <tempREG2> <B>`<br>`MOV <tempREG3> <C>`<br>`LOD <tempREG4> <tempREG2>`<br>`STR <tempREG1> <tempREG4>`<br>`INC <tempREG1> <tempREG1>`<br>`INC <tempREG2> <tempREG2>`<br>`DEC <tempREG3> <tempREG3>`<br>`BNZ ~-5 <tempREG3>` |

### `UMLT`
| **Condition** | **Translation** |
| :-: | :-: |
| Four temporary registers are required | `MOV <tempREG1> <B>`<br>`MOV <tempREG2> <C>`<br>`MOV <A> R0`<br>`MOV <tempREG3> R0`<br>`MOV <tempREG4> R0`<br>`BEV ~+5 <tempREG2>`<br>`BNC ~+2 <tempREG3> <tempREG1>`<br>`ADD <A> <A> 1`<br>`ADD <tempREG3> <tempREG3> <tempREG1>`<br>`ADD <A> <A> <tempREG4>`<br>`RSH <tempREG2> <tempREG2>`<br>`LSH <tempREG4> <tempREG4>`<br>`BRP ~+2 <tempREG1>`<br>`INC <tempREG4> <tempREG4>`<br>`LSH <tempREG1> <tempREG1>`<br>`BNZ ~-10 <tempREG2>` |

### `SUMLT`
| **Condition** | **Translation** |
| :-: | :-: |
| Five temporary registers are required | `MOV <tempREG5> R0`<br>`MOV <tempREG2> R0`<br>`MOV <tempREG4> R0`<br>`MOV <tempREG1> <B>`<br>`BRP ~+2 <B>`<br>`NOT <tempREG2> <tempREG2>`<br>`MOV <tempREG3> <C>`<br>`BRP ~+2 <C>`<br>`NOT <tempREG4> <tempREG4>`<br>`MOV <A> R0`<br>`BEV ~+5 <tempREG1>`<br>`BNC ~+2 <tempREG5> <tempREG3>`<br>`ADD <A> <A> 1`<br>`ADD <tempREG5> <tempREG5> <tempREG3>`<br>`ADD <A> <A> <tempREG4>`<br>`RSH <tempREG1> <tempREG1>`<br>`BEV ~+2 <tempREG2>`<br>`ADD <tempREG1> <tempREG1> @MSB`<br>`RSH <tempREG2> <tempREG2>`<br>`LSH <tempREG4> <tempREG4>`<br>`BRP ~+2 <tempREG3>`<br>`INC <tempREG4> <tempREG4>`<br>`LSH <tempREG3> <tempREG3>`<br>`BNZ ~-13 <tempREG1>`<br>`BNZ ~-14 <tempREG2>` |

# **PORTS**
The official port table lists 56 named ports alongside 7 reserved slots.

The word length of the value of each port is equal to the word length of the CPU.

Ports can be written to or read from using the I/O instructions as appropriate.

> [!TIP]
> *Official ports do not need to be defined by the programmer.*

> [!TIP]
> *The programmer may invent their own ports. In that case the programmer should define what each port means, ideally with a comment in the code.*

| **Type** | **Number of Inputs/Outputs** | **Alias (Port Name)** | **Full Name** | **Input Notes/Usage** | **Output Notes/Usage** | **Valid Inputs** |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| General | 1 | `%CPUBUS` | CPU Bus | - | - | Number |
| General | 1 | `%TEXT` | Text IO | Generic text input | Generic text output | Number, Character |
| General | 1 | `%NUMB` | Numeric IO | Generic number input | Generic number output | Number |
| General | 1 | `%SPECIAL` | Special | User Defined | User Defined | - |
| General | 1 | `%PROFILE` | Profile | Tells current Profile | Sets Profile | Number |
| General | 1 | `%COLORMODE` | Colour mode | Returns the current colour mode | Sets the colour mode (beware this is specific to the target CPU) | Colour Mode |
| Graphics | 1 | `%X` | Display X | Returns the display width | Sets the X coordinate | Number |
| Graphics | 1 | `%Y` | Display Y | Returns the display height | Sets the Y coordinate | Number |
| Graphics | 1 | `%COLOR` | Colour | Reads the colour at `%X`, `%Y` into a register (from the currently writeable part of the screen) | Draws a pixel of the specified colour at `%X`, `%Y` (on the currently writeable part of the screen) | Colour |
| Graphics | 3 | `%PIXEL` | Draw Pixel | N/a | Draws a pixel on screen. The first input is the X coord, the second input is the Y coord, and the final input is the colour of the pixel to be drawn. | Number, Number, Colour |
| Graphics | 5 | `%LINE` | Draw Line | N/a | Draws a line on screen. The two inputs are the first (X, Y) coord, the next two inputs are the second (X, Y) coord, and the final input is the colour of the line to be drawn. | Number, Number, Number, Number, Colour |
| Graphics | 1 | `%FREEZE` | Freeze | N/a | Freezes the visible part of the screen. Reading and writing to the screen still works but does not visually update the screen. | Any |
| Graphics | 1 | `%UNFREEZE` | Unfreeze | N/a | Unfreezes the visible part of the screen. The visual screen now shows what the screen contains. | Any |
| Graphics | 1 | `%CLEAR` | Clear | N/a | Clears the screen. This does not unfreeze the screen if it is frozen. | Any |
| Graphics | 1 | `%GSPECIAL` | Graphics Special | User Defined | User Defined | - |
| Text | 1 | `%ASCII8` | 8-Bit ASCII | Takes in an 8-Bit ASCII character | Displays an 8-bit ASCII character | Number, Character |
| Text | 1 | `%CHAR5` | 5-Bit Char | Takes in a 5-bit character | Displays a 5 bit character | Number, Character |
| Text | 1 | `%CHAR6` | 6-Bit Char | Takes in a 6-bit character | Displays a 6 bit character | Number, Character |
| Text | 1 | `%ASCII7` | 7-Bit ASCII | Takes in a 7-Bit ASCII character | Displays a 7-bit ASCII character | Number, Character |
| Text | 1 | `%UTF8` | UTF-8 | Takes in a UTF-8 character (1-4 bytes) | Displays a UTF-8 character | Number, Character |
| Text | 1 | *Reserved* | - | - | - | - |
| Text | 1 | *Reserved* | - | - | - | - |
| Text | 1 | `%TSPECIAL` | Text Special | User Defined | User Defined | - |
| Numbers | 1 | `%INT` | Signed Integer | Takes in a signed integer | Displays a signed integer | Number |
| Numbers | 1 | `%UINT` | Unsigned Integer | Takes in an unsigned integer | Displays an unsigned integer | Number |
| Numbers | 1 | `%BIN` | Binary | Takes in a binary number | Displays a binary number | Number |
| Numbers | 1 | `%HEX` | Hexadecimal | Takes in a hexadecimal number | Displays a hexadecimal number | Number |
| Numbers | 1 | `%FLOAT` | Floating Point Number | Takes in a floating-point number | Displays a floating-point number | Number |
| Numbers | 1 | `%FIXED` | Fixed Point Number | Takes in a fixed-point number | Displays a fixed-point number | Number |
| Numbers | 1 | *Reserved* | - | - | - | - |
| Numbers | 1 | `%N-SPECIAL` | Numbers Special | User Defined | User Defined | - |
| Storage | 1 | `%ADDR` | Address | Tells address | Sets address | Number |
| Storage | 1 | `%BUS` | Bus | Reads the data at the address | Writes data to that address | Number |
| Storage | 1 | `%PAGE` | Page | Reads the page number | Sets the page number | Number |
| Storage | 1 | *Reserved* | - | - | - | - |
| Storage | 1 | *Reserved* | - | - | - | - |
| Storage | 1 | *Reserved* | - | - | - | - |
| Storage | 1 | *Reserved* | - | - | - | - |
| Storage | 1 | `%SSPECIAL` | Storage Special | User Defined | User Defined | - |
| Miscellaneous | 1 | `%RNG` | RNG Device | Reads a random number | Sets a seed or device specific value | Number |
| Miscellaneous | 1 | `%NOTE` | Note | Reads sound device pitch | Sets sound device pitch | Number, Note |
| Miscellaneous | 1 | `%INSTR` | Instrument | Reads sound device instrument | Sets sound device instrument | Number, Instrument |
| Miscellaneous | 1 | `%NLEG` | Note length | Device specific | Sets sound device note length and plays that note (in tenths?) | Number |
| Miscellaneous | 1 | `%WAIT` | Wait | Returns 1 after the wait period | Sets wait period (in tenths of seconds) | Number |
| Miscellaneous | 1 | `%NADDR` | Network Address | Reads the current address | Sets the network address | Number |
| Miscellaneous | 1 | `%DATA` | Network Data | Reads network data | Sends network data | Number |
| Miscellaneous | 1 | `%MSPECIAL` | Miscellaneous Special | User Defined | User Defined | - |
| User defined | 1 | `%UD1` | User Defined | User Defined | User Defined | - |
| User defined | 1 | `%UD2` | User Defined | User Defined | User Defined | - |
| User defined | 1 | `%UD3` | User Defined | User Defined | User Defined | - |
| User defined | 1 | `%UD4` | User Defined | User Defined | User Defined | - |
| User defined | 1 | `%UD5` | User Defined | User Defined | User Defined | - |
| User defined | 1 | `%UD6` | User Defined | User Defined | User Defined | - |
| User defined | 1 | `%UD7` | User Defined | User Defined | User Defined | - |
| User defined | 1 | `%UD8` | User Defined | User Defined | User Defined | - |
| User defined | 1 | `%UD9` | User Defined | User Defined | User Defined | - |
| User defined | 1 | `%UD10` | User Defined | User Defined | User Defined | - |
| User defined | 1 | `%UD11` | User Defined | User Defined | User Defined | - |
| User defined | 1 | `%UD12` | User Defined | User Defined | User Defined | - |
| User defined | 1 | `%UD13` | User Defined | User Defined | User Defined | - |
| User defined | 1 | `%UD14` | User Defined | User Defined | User Defined | - |
| User defined | 1 | `%UD15` | User Defined | User Defined | User Defined | - |
| User defined | 1 | `%UD16` | User Defined | User Defined | User Defined | - |

# **CODE FAULTS**
> [!TIP]
> *This section contains most common faults and the most likely causes as well as possible solutions.*

Faults within the code can be detected using a URCL emulator.

It is important to test for and fix these faults before deploying the code onto a target CPU. The code is unable to detect these errors itself when deployed.

## **Pre-Runtime Faults**
These are faults which can be detected before running the code.

> [!TIP]
> *These faults can be detected by static analysis before execution, such as part of a generic URCL code optimiser.*

### ***Invalid Number of Operands***
| **Potential Cause** | **Potential Fix** |
| :-: | :-: |
| Too many operands were given for an instruction. | Rewrite the instruction in question, making sure that the number of operands match the expected value given in the Instruction section. |
| Too few operands were given for an instruction. | Rewrite the instruction in question, making sure that the number of operands match the expected value given in the Instruction section. |

### ***Invalid Operand Types***
| **Potential Cause** | **Potential Fix** |
| :-: | :-: |
| The types of operands that were given for an instruction are not in the valid operand types which are listed in the Instruction section. | Rewrite the instruction in question, making sure that the types are valid as per the operand type tables provided in the Instruction section. |

### ***Unrecognised Identifier***
| **Potential Cause** | **Potential Fix** |
| :-: | :-: |
| Invalid instruction name. | Rewrite the instruction in question, making sure that the name is spelt exactly as given in the Instruction section. |
| Invalid operand name. | Rewrite the operand in question, making sure that the operands have the correct prefix if required. These are specified in the Prefix section. |
| Comment that has not been marked as a comment. | Add `//` or `/*` and `*/` as appropriate to the comment. |
| Invalid header name. | Rewrite the header in question, making sure that the name is spelt exactly as given in the Header section. |
| Label without prefix. | Add the prefix `.` to the label in question. |

### ***Unsupported Number of Registers***
| **Potential Cause** | **Potential Fix** |
| :-: | :-: |
| The value of MINREG is higher than 2 to the power of CPU Word Length. (256 on an 8 bit CPU) | Lower the number of registers the program requires by using the Heap and Data Stack or increase the word length. This may require rewriting large parts of the program. |
| The program uses a register which is larger than the value set in the MINREG header. | Increase the value of the MINREG header to match the minimum required by the program. |

### ***Unsupported Heap Size***
| **Potential Cause** | **Potential Fix** |
| :-: | :-: |
| The value of MINHEAP is higher than 2 to the power of CPU Word Length. (256 on an 8 bit CPU) | Lower the number of words of heap the program requires or increase the word length. This may require rewriting large parts of the program. |

### ***Unsupported Call Stack Size***
| **Potential Cause** | **Potential Fix** |
| :-: | :-: |
| The value of MINCALLSTACK is too high for the target CPU. | Lower the number of call stack values the program requires or change target CPUs. This may require rewriting large parts of the program. |

### ***Unsupported Data Stack Size***
| **Potential Cause** | **Potential Fix** |
| :-: | :-: |
| The value of MINDATASTACK is too high for the target CPU. | Lower the number of data stack values the program requires or change target CPUs. This may require rewriting large parts of the program. |

### ***Invalid Label Name***
| **Potential Cause** | **Potential Fix** |
| :-: | :-: |
| Label name contains invalid characters. | Rename the label in question, making sure that the label name consists of only letters, numbers, and underscore. |

### ***Duplicate Label Definition***
| **Potential Cause** | **Potential Fix** |
| :-: | :-: |
| The same label is defined multiple times. | Remove or rename one of the label definitions. Each label should only be defined once. |

## **Runtime Faults**
These are faults which can only be detected by running the code.

### ***Non-Instruction Execution***
| **Potential Cause** | **Potential Fix** |
| :-: | :-: |
| Branched to a value which does not point towards an instruction. | Rewrite the code in question to make sure the branch address always points to a valid instruction. |
| The program attempted to branch to a DW or RW value. | If this is unintentional - rewrite the branch in question to branch to a valid instruction label. |

### ***Call Stack Underflow***
| **Potential Cause** | **Potential Fix** |
| :-: | :-: |
| Executing a `RET` instruction while the call stack is empty. | Rewrite code to ensure the `RET` instruction is only ran after a `CAL` instruction. |

### ***Data Stack Underflow***
| **Potential Cause** | **Potential Fix** |
| :-: | :-: |
| Executing a `POP` instruction while the data stack is empty. | Rewrite code to ensure the `POP` instruction is only ran after a `PSH` instruction. |

### ***Call Stack Overflow***
| **Potential Cause** | **Potential Fix** |
| :-: | :-: |
| The call stack exceeds the available size on the target CPU. | Rewrite code to ensure the call stack does not get too big or change the target CPU. |
| The call stack exceeds the MINCALLSTACK size. | If this is unintentional - rewrite code to ensure the call stack does not get too big or increase the values of the MINCALLSTACK header. |

### ***Data Stack Overflow***
| **Potential Cause** | **Potential Fix** |
| :-: | :-: |
| The data stack exceeds the available size on the target CPU. | Rewrite code to ensure the data stack does not get too big or change the target CPU. |
| The data stack exceeds the MINDATASTACK size. | If this is unintentional - rewrite code to ensure the data stack does not get too big or increase the values of the MINDATASTACK header. |

### ***Invalid RAM Location***
| **Potential Cause** | **Potential Fix** |
| :-: | :-: |
| Attempted to write to a RAM location which does not exist. | Rewrite code to ensure that invalid RAM addresses are not written to or increase the value of the MINHEAP header to include that RAM address. |
| Attempted to read from a RAM location which does not exist. | Rewrite code to ensure that invalid RAM addresses are not read from or increase the value of the MINHEAP header to include that RAM address. |

# **INTERPRETING URCL**
Due to how simple it is to translate from URCL to a target CPU's assembly, it is possible to store the raw URCL code on the target CPU and get the CPU to interpret and translate the code itself during execution.

This is a lot slower than running compiled code but can offer some advantages, such as being able to modify the instructions more easily during execution.

## **Bitwise Representation**
There are several different ways to represent URCL code, some of which are given here.

Each operand requires one full word length, and the operand type must be stored separately.

There are only two types that an operand can be, and the exact pair of types depend on the instruction. This means that the operand type can be represented using a single bit for each operand.

There are 81 instructions in the Core, Basic and Complex tiers. This means that 7 bits are required to be able to represent them all.

> [!TIP]
> *To represent just the Core instructions, only 4 bits are required.*

This means that 2 to 5 words are required to represent each instruction. The exact number depends on how many operands the instruction has.

The first 2 words represent the instruction and the operand types. Then the remaining 0 to 3 words represent the number of operands.

On an 8 bit CPU this could look like:

| **Word** | **Contents** | **Meaning** |
| :-: | :-: | :-: |
| First Word | `AAAAAAA B` | A = Instruction, B = Operand 1 type (7 bits for the instruction, 1 bit for the first operand type) |
| Second Word | `CD XXXXXX` | C and D = Operand 2 and Operand 3 types |
| Third Word | `EEEEEEEE` | E = Operand 1 |
| Fourth Word | `FFFFFFFF` | F = Operand 2 |
| Fifth Word | `GGGGGGGG` | G = Operand 3 |

> [!TIP]
> *Each letter represents 1 bit within each word.*

A 4 Byte version can be done with 8 bits which has fewer unused bits, but only if the number of instructions is cut down to 32. This means that all the Complex and some of the Basic instructions must be removed to make it work with only 5 bits for the instruction:

| **Word** | **Contents** | **Meaning** |
| :-: | :-: | :-: |
| First Word | `AAAAA BCD` | A = Instruction, B, C and D = Operand types |
| Second Word | `EEEEEEEE` | E = Operand 1 |
| Third Word | `FFFFFFFF` | F = Operand 2 |
| Fourth Word | `GGGGGGGG` | G = Operand 3 |

Since there are only 243 possible combinations of instructions and operand types (81 instructions with 3 possible operand type combinations), the operand types can be combined with the instructions to fit in one byte. This will, however, make it harder to interpret the instruction.

| **Word** | **Contents** | **Meaning** |
| :-: | :-: | :-: |
| First Word | `AAAAAAAA` | Instruction and operand types combined |
| Second Word | `BBBBBBBB` | Operand 1 |
| Third Word | `CCCCCCCC` | Operand 2 |
| Fourth Word | `DDDDDDDD` | Operand 3 |

On a 16 bit CPU it could look like:

| **Word** | **Contents** | **Meaning** |
| :-: | :-: | :-: |
| First Word | `AAAAAAA BCD XXXXXXX` | A = Instruction, B, C and D = Operand types, X = Unused |
| Second Word | `EEEEEEEEEEEEEEEE` | E = Operand 1 |
| Third Word | `FFFFFFFFFFFFFFFF` | F = Operand 2 |
| Fourth Word | `GGGGGGGGGGGGGGGG` | G = Operand 3 |

Lastly, on a 4 bit CPU if only the Core and a couple of the Basic instructions were kept, it could look like:

| **Word** | **Contents** | **Meaning** |
| :-: | :-: | :-: |
| First Word | `AAAA` | A = Instruction |
| Second Word | `BCD X` | B, C and D = Operand types, X = Unused |
| Third Word | `EEEE` | E = Operand 1 |
| Fourth Word | `FFFF` | F = Operand 2 |
| Fifth Word | `GGGG` | G = Operand 3 |

# **EXAMPLE PROGRAMS**
## **Simple Fibonacci**
```urcl
BITS 8
MINREG 2
MINHEAP 0
MINCALLSTACK 0
MINDATASTACK 0

IMM R1 0
IMM R2 1
.loop
    ADD R1 R1 R2
    ADD R2 R1 R2
    JMP .loop
```

> [!TIP]
> *This program has no escape condition so it will keep going forever.*

> [!TIP]
> *This program does not output the answers.*

## **FizzBuzz**
```urcl
BITS == 8
MINREG 4
MINHEAP 0
MINCALLSTACK 0
MINDATASTACK 0

.setup
    IMM R1 0        // current value = 0
    IMM R2 3        // fizz counter = 3
    IMM R3 5        // buzz counter = 5

.loop
    OUT %TEXT '\n'   // draw a new line character to the char display
    INC R1 R1
    IMM R4 0        // R4 is used to tell if fizz activated
    DEC R2 R2
    BRZ .fizz R2    // branch to .fizz if fizz counter == 0

.return
    DEC R3 R3
    BRZ .buzz R3    // branch to .buzz if buzz counter == 0
    BNZ .loop R4    // branch to .loop if R4 != 0
    OUT %NUMB R1    // draw current value to the char display
    JMP .loop

.fizz
    IMM R4 1        // R4 = 1
    OUT %TEXT 'F'   // draw "FIZZ" on the char display
    OUT %TEXT 'I'
    OUT %TEXT 'Z'
    OUT %TEXT 'Z'
    IMM R2 3        // fizz counter = 3
    JMP .return

.buzz
    OUT %TEXT 'B'   // draw "BUZZ" on the char display
    OUT %TEXT 'U'
    OUT %TEXT 'Z'
    OUT %TEXT 'Z'
    IMM R3 5        // buzz counter = 5
    JMP .loop
```

> [!TIP]
> *This program starts at 1 and it increments this value once per loop. It prints out "FIZZ" if the value is divisible by 3, "BUZZ" if the value is divisible by 5, "FIZZBUZZ" if the value is divisible by both 3 and 5 or the original value if not divisible by 3 or 5.*

> [!TIP]
> *This program has no escape condition so it will keep going forever.*

## **Bubble Sort**
```urcl
BITS == 8
MINREG 5
MINHEAP 5
MINCALLSTACK 0
MINDATASTACK 0

.setup
    MOV R2 M0                      // R2 = list pointer
.rng
    IN %RNG R1                     // R1 = random number
    STR R2 R1
    INC R2 R2
    OUT %TEXT '\n'
    OUT %NUMB R1
    BNE .rng R2 5                  // stop when 5 numbers have been generated
.main
    MOV R5 R0                      // R5 = switch check
    DEC R3 R0                      // R3 = low pointer
    MOV R4 R0                      // R4 = high pointer
.loop
    INC R3 R3                      // R3 += 1
    INC R4 R4                      // R4 += 1
    LOD R1 R3                      // R1 = low value
    LOD R2 R4                      // R2 = high value
    BRL .switch R2 R1              // go to .switch if high less than low
    BNE .loop R4 4                 // branch to .loop if not at end of list
    BRE .main R5 1                 // loop again if any switches occurred
.out
    MOV R1 R0                      // R1 = pointer for printing outputs
.outLoop
    LOD R2 R1
    OUT %TEXT '\n'
    OUT %NUMB R2
    INC R1 R1
    BNE .outLoop R1 5              // loop until all 5 values are printed
    HLT
.switch
    IMM R5 1                       // set switch check
    STR R3 R2
    STR R4 R1
    BNE .loop R4 4                 // branch to .loop if not at end of list
    JMP .main                      // loop again
```

> [!TIP]
> *This program generates a list of 5 random numbers and prints them. Then it sorts the numbers using a bubble sort algorithm; afterwards it prints the sorted list.*

More example programs can be found in the URCL Discord which is linked in the Links section.

# **ACKNOWLEDGEMENTS**
URCL would not have been possible without all of the URCL community contributing towards it. The community has contributed by voting on every part of the language, testing the language on real CPUs, creating tools such as emulators and compilers, writing many URCL programs and more.

## **Biggest Contributors**
| Name | Discord/Minecraft Username | Contributions |
| :-: | :-: | :-: |
| Ben Aitken | Mod Punchtree / ModPunchtree | Founder of URCL. Created the Flagless fork. Wrote the Google Sheet documentation. Designed the MPU6, MPU7, MPU8 and IRIS CPUs. Ran the polls that shaped the language. Built the emulators. Wrote the B to URCL compiler. Wrote the generic URCL optimiser. Built the Discord bot. Wrote the old PDF documentation and the new Markdown documentation. |
| Haku | - | Built a translator tool and an emulator. |
| Kuggo | Kuggo | Founder of URCL. Wrote the math and string libraries. Ran a poll. |
| Lucida Dragon | - | Ran FlapStacks. Built URCL.NET. Wrote the VSCode syntax highlighter. Built a Discord bot. |
| Big Gay Lady | IAmLesbian | Founder of URCL. Managed the Discord server. Ran polls. Made the logo. |
| Verlio_H | - | Founder of URCL. Wrote the URCL OS. Wrote the ports documentation. Wrote the complex numbers library. |
| Tuke | - | Wrote the URCL OS. Wrote the ports documentation. Wrote a compiler. |
| sammyuri | sammyuri | Ran URCL on several CPUs. |
| GLS | GamingLiamStudios | Attempted a C to URCL compiler. |
| Qwerasd | - | Built an emulator. |
| Tape | TapeDispenser69 | Built a Scratch emulator. Attempted the URCL OS. Whined about Flagless. |
| Bram | - | Built the URCX Emulator. Built the URCX bot. |
| RedCMD | RedCMD | Wrote the VSCode syntax highlight extension. |
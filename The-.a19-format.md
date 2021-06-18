# Writing in a19
a19 is a plaintext format with a near-1:1 correlation between the source code and binary machine code that the ASM-19 processor executes.

## Keywords
### ASM-19 instructions
All ASM-19 instructions are covered by the a19 format. For specific information about each instruction, see the [behavior documentation.](https://github.com/abledbody/ASM-19-for-Rust/wiki/Behavior#instructions-behaviors)

Each instruction is written as follows:

```ADD A 10```

First, the name of the instruction, followed by whitespace, followed by any operands, each separated by whitespace. Keywords are all case-insensitive, but the standard is to capitalize all instructions and registers.

All registers are referred to by their abbreviated names, which you can find in the [encoding documentation.](https://github.com/abledbody/ASM-19-for-Rust/wiki/Encoding#operand-types)

Literals can be expressed as decimal numbers ```14```, hexadecimal numbers ```0xE```, or binary numbers ```0b1110```.

From-Memory references are indicated using square brackets ```[A]```. Offsets are included with + or -, followed by the number or register. ```[A-C+10]```. Literal offsets must come after any registers in the reference.

### Assembler instructions
The a19 format also supports 4 additional keywords that let you encode data into the ROM, as well as keep things organized.

| Instruction | Operands                | Description                                                                                                                                                                                               |
|-------------|-------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| CONST       | Identifier, Literal     | Indicates that whenever the identifier is used, it should be treated as the literal number                                                                                                                |
| MARK        | Identifier              | Creates a constant with the address of the next instruction or data written in the file.                                                                                                                  |
| DATA        | Any number of literals  | Encodes each literal to the ROM in sequence to the next available address.                                                                                                                                |
| DSTR        | String, Optional octet. | Encodes, as extended ASCII, each character from a string in quotes ```"Like this"```, in sequence, to the next available address. Optionally encodes a number into the last eight bits of every character |

## Identifiers
Identifiers are constant values that get replaced with a literal number at assembly time, and can be any string of letters, numbers, underscores, and periods, that does not start with a number.

There are two ways to define an identifier: Using ```CONST```, which defines the value directly, and using ```MARK```, which defines the value by the address of the next instruction or piece of data. Values of ```MARK```ed identifiers can only be known at assembly-time, as they can change based on context.

## Standards
These are merely formatting suggestions, and are not enforced by the assembler.
* Keywords, registers, and hexadecimal numbers are written in ```UPPERCASE```
* Constants are written in ```SCREAMING_SNAKE_CASE```
* Markers for executable instructions are written in ```Camel_Snake_Case```
* Markers for different points in the same function are written as the function, followed by the sub-function, separated by a period, like so: ```Check_Bucket.Is_Full```
* Markers for data are written in ```snake_case```
* Markers for related points of data are written as the group's name, followed by the specific data's name, like so: ```player_pos.x```
* Each line should consist of a single instruction, with each operand separated by tabs.
* After each ```MARK```, an extra tab should be added before each instruction, until the set of instructions relating to the ```MARK``` is finished.
# ASM-19 Machine Behavior

The ASM-19 processor reads binary encoded instructions from memory.

During each clock cycle the instruction at the address stored in the `PP` register is executed.

All instructions (except `JMP, CALL, JG, JNG, JL, JNL, JE, JNE`) increase the `PP` register by the length of the instruction after their execution.

## Integer overflows

Whenever an arithmetic operation is made on integer values, and the result is out of the possible number range, the result will simply be wrapped. This behavior is subject to change in the future.

## Operands

Operands are the arguments for instructions. They can be a register, a literal value, or a memory reference.

### Register operands

The instruction is encoded with the ID of the register it will use. These do not occupy any space in memory, as there are separate instructions for each combination of registers.

### Literal values

A literal 16-bit value.

### Memory references

A memory reference includes a register, and an offset.
During the machine execution, the memory reference is parsed and converted into a literal value whenever the instruction is executed, the instruction behavior treats the memory reference as a literal value, and cannot know that it was a memory reference.

> **Only** the **first** operand of any instruction can be a memory reference.

#### Single register memory references

These are composed of a register and a literal offset in the range `[-4096, 4096]` (12-bits signed).

The address reference is replaced by the value of the register summed with the offset. 16-bit integer overflow behavior can happen here.

#### 2 registers memory references

These are composed of 2 registers, an addition or subtraction sign between the registers, and a literal offset in the range `[-128, 127]` (8-bit signed).

The address reference is replaced by the value of the first register, added to/subtracted from the second register, then summed with the offset, during the two operations a 16-bit integer overflow can occur.

## Operands by their usage

Operands are used in different ways by the instructions:

### Destination operands

- **If register**: The instruction does its operation on the register. For example, the `ADD` instruction adds to the value in the register.

- **If literal value or memory reference**: The instruction does its operation on the value at the memory address specified by the literal value.

### Source operands

- **If register**: The value in the register is used by the instruction.

- **If literal value or memory reference**: The literal value is used by the instruction. A specific address is not accessed in this situation.

### Address operands

The operand in this case specifies a memory address.

- **If register**: The memory address will be the value inside the register.

- **If literal value or memory reference**: The memory address will be the literal value.

## Instructions behaviors

### Arithmetic instructions

| Instruction name | First operand type | Second operand type | Behavior |
| ---------------- | ------------------ | ------------------- | -------- |
| NEG | destination | - | Inverses the value sign (NOTs, and then adds 1) `destination *= -1` |
| ADD | destination | source | `destination += source` |
| SUB | destination | source | `destination -= source` |
| MUL | destination | source | `destination *= source` |
| DIV | destination | source | `destination \= source` |
| MOD | destination | source | `destination %= source` |
| SMUL | destination | source | (Signed) `destination *= source` |
| SDIV | destination | source | (Signed) `destination \= source` |
| SMOD | destination | source | (Signed) `destination %= source` |

> `DIV, MOD, SDIV, SMOD` will halt the processor if `source` had the value of `0`!

### Logic instructions

| Instruction name | First operand type | Second operand type | Behavior |
| ---------------- | ------------------ | ------------------- | -------- |
| NOT | destination | - | Inverse the destination bits (XOR with `0xFFFF`) |
| AND | destination | source | `destination &= source` |
| OR | destination | source | `destination |= source` |
| XOR | destination | source | `destination ^= source` |
| SHL | destination | source | `destination <<= source` |
| SHR | destination | source | `destination >>= source` |
| SAR | destination | source | `destination >>>= source` (Arithmetic shift right) |

### Control instructions

| Instruction name | First operand type | Second operand type | Behavior |
| ---------------- | ------------------ | ------------------- | -------- |
| CMP | destination | source | Calculates `destination - source`, clamps the value between `-32768` and `32767`, and stores the signed result in register `T` |
| JMP | address | - | Unconditional jump to the instruction at the given location (Sets the `PP` register without increasing it by the `JMP` instruction length) |
| JG | address | - | Jump if greater (if `destination` is greater than `source`) (`destination > source`) (`T > 0`) |
| JNG | address | - | Jump if not greater (`destination <= source`) (`T <= 0`) |
| JL | address | - | Jump if less (`destination < source`) (`T < 0`) |
| JNL | address | - | Jump if not less (`destination >= source`) (`T >= 0`) |
| JE | address | - | Jump if equal (`destination == source`) (`T == 0`) |
| JNE | address | - | Jump if not equal (`destination != source`) (`T != 0`) |

### Transfer instructions

| Instruction name | First operand type | Second operand type | Behavior |
| ---------------- | ------------------ | ------------------- | -------- |
| SET | destination | source | `destination := source` |
| GET | address | destination | `destination := memory[address]` |
| SWAP | destination | source | Swap the 2 values `destination := source & source := destination` |

### Stack instructions

| Instruction name | First operand type | Second operand type | Behavior |
| ---------------- | ------------------ | ------------------- | -------- |
| PUSH | source | - | Adds the value of `source` to the address in `SP`, and increments `SP` |
| POP | destination | - | Decrements `SP` and then sets `destination` to the value at the address that is now in `SP` |
| CALL | address | - | `PUSH`es the value of `PP`, and jumps to `address` |
| RET | - | - | `POP`s an address, and jumps to it. The address is discarded. |
| VPUSH | source | - | Adds the value of `source` to the address in `VP`, and increments `VP` |
| VPOP | destination | - | Decrements `VP` and then sets `destination` to the value at the address that is now in `VP` |

### Miscellaneous instructions

| Instruction name | First operand type | Second operand type | Behavior |
| ---------------- | ------------------ | ------------------- | -------- |
| NOP | - | - | Does nothing except let the `PP` increment. |
| HALT | - | - | Halts the machine. |
| EXTI | source | - | Selects the active machine extension, `0` for no extension. |

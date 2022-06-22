The ByteFrost computer uses a RISC-inspired instruction set. Currently, it is designed to have a maximum of 32 different opcodes (hence opcodes take 5 bits in an instruction). Each instruction is composed of 2 bytes.

Each instruction must specify the opcode to be used (the opcode goes in the 5 least-significant bits of the first byte of an instruction), and can specify a destination register, a maximum of two source registers, and / or an immediate. There are other variations specific to particular instructions, but these are the general constraints. To simplify hardware implementation, the instructions are structured as similar to each other as possible - for instance, the location of the destination register will always be in bits 6 and 7 of the overall instruction. 

Here are two general instruction skeletons that illustrates this structure:

| 15 14 | 13 12 | 11 10 9 8 | 7 6 | 5 | 4 3 2 1 0 |
| ---   | ---   |  ---      | --- |---| ---       |
| Rs2   | Rs1   | X X X X   | Rd  | X | Opcode    |

| 15 14  13 12  11 10 9 8 | 7 6 | 5 | 4 3 2 1 0 |
| ---  | --- |---| ---       |
| 8-bit immediate  | Rd  | X | Opcode    |


A list of currently implemented instructions follows:

| Opcode | Instruction | Use             | Assembly Syntax | Structure    |
| ---    | ---         | ---             | ---             | ---          |
| 0      | NOP         | No operation    | `NOP`             | 0x00 0x00    |
| 1      | BRK         | Halts operation | `BRK`             | 0x01 0x00    |
| 2      | ALU         | Use ALU to modify values in two input registers<br>and store output in a register | `(ALU function) Rd, Rs1, Rs2` | [Rd X 00010] [Rs2 Rs1 Function select] |
| 3      | LDR         | Load immediate value to a register | `LDR Rd, #Imm` | [Rd X 00011] [ 8-bit immediate] |
| 4      | MOV         | Copy value in one register to another | `MOV Rd, Rs1` | [Rd X 00100] [XX Rs1 XXXX] |
| 5      | Branch immediate | Conditionally sets program counter<br>to an immediate value | `(Branch condition) #Imm` | [Condition Opcode] [8-bit immediate] |
| 6      | ALU immediate | Use ALU taking the value of a source<br>register and an immediate, then setting the source register to the new value
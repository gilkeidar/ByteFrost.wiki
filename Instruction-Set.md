The ByteFrost computer uses a RISC-inspired instruction set. Currently, it is designed to have a maximum of 32 different opcodes (hence opcodes take 5 bits in an instruction). Each instruction is composed of 2 bytes.

Each instruction must specify the opcode to be used (the opcode goes in the 5 least-significant bits of the first byte of an instruction), and can specify a destination register, a maximum of two source registers, and / or an immediate. There are other variations specific to particular instructions, but these are the general constraints. To simplify hardware implementation, the instructions are structured as similar to each other as possible - for instance, the location of the destination register (`Rd`) will always be in bits 6 and 7 of the overall instruction. 

Here are two general instruction skeletons that illustrates this structure:

| 15 14 | 13 12 | 11 10 9 8 | 7 6 | 5 | 4 3 2 1 0 |
| ---   | ---   |  ---      | --- |---| ---       |
| Rs2   | Rs1   | X X X X   | Rd  | X | Opcode    |

| 15 14  13 12  11 10 9 8 | 7 6 | 5 | 4 3 2 1 0 |
|        ---              | --- |---| ---       |
|     8-bit immediate     | Rd  | X | Opcode    |


A list of currently implemented instructions follows:

| Opcode | Instruction | Use             | Assembly Syntax | Sets Flags | Structure    |
| ---    | ---         | ---             | ---             | ---        | ---          |
| 0      | NOP         | No operation    | `NOP`           | No         | 0x00 0x00    |
| 1      | BRK         | Halts operation | `BRK`           | No         | 0x01 0x00    |
| 2      | ALU         | Use ALU to modify values in two input registers<br>and store output in a register | `(ALU function) Rd, Rs1, Rs2` | Yes | [Rd X 00010] [Rs2 Rs1 Function select] |
| 3      | LDR         | Load immediate value to a register | `LDR Rd, #Imm` | No | [Rd X 00011] [ 8-bit immediate] |
| 4      | MOV         | Copy value in one register to another | `MOV Rd, Rs1` | No | [Rd X 00100] [XX Rs1 XXXX] |
| 5      | Branch immediate | Conditionally sets program counter<br>to an immediate value | `(Branch condition) #Imm` | No | [Condition 00101] [8-bit immediate] |
| 6      | ALU immediate | Use ALU taking the value of a source<br>register and an immediate, then setting the<br>source register to the new value | `(ALU function) Rd, #Imm` | Yes | [Rd X 00110] [4-bit immediate Function select] |
| 7      | Branch relative | Conditionally adds an immediate value to<br>the program counter and sets the program<br>counter to the new value | `(Branch condition) +/-Imm` | No | [Condition 00111] [8-bit immediate] |
| 8      | OUT     | Prints value of a register to the display<br>(can print the int value as is or the ASCII character) | `OUT Rs1, A/I` | No | [XX A/I 01000] [XX Rs1 XXXX] |
| 9      | -       | Not used | | | |
| A      | -       | Not used | | |  |
| B      | -       | Not used | | |  |
| C      | -       | Not used | | |  |
| D      | OUT immediate | Prints an immediate value to the display<br>(can print the int value as is or the ASCII character) | `OUT #Imm, A/I` | No | [XX A/I 01101] [8-bit immediate] |
| E      | PUSH    | Store a value in a register to the stack and increment stack pointer | `PUSH Rs1` | No | [XXX 01110] [XX Rs1 XXXX] |
| F      | POP     | Decrement stack pointer and retrieve value from the stack to a register | `POP Rd` | No| [Rd X 01111] [XXXX XXXX] |
| 10     | JSR     | Jump to subroutine (store next program address on the stack)         | `JSR #Imm` | No | [XXX 10000] [8-bit immediate] |
| 11     | RTS     | Return from subroutine (load PC with return address on the stack)    | `RTS`      | No | [XXX 10001] [XXXX XXXX] |
| 12     | TEST    | Use ALU to modify values in two input registers<br>but doesn't save output<br>(used to update flags) | `COMP Rs1, Rs2` | Yes | [XXX 10010] [Rs2 Rs1 Function select] |
| 13     | TEST immediate | Use ALU to modify values in an input register and <br>immediate but doesn't save output<br>(used to updated flags) | `COMP Rs1, #Imm` or `TST Rs1` | Yes | [XXX 10011] [4-bit immediate Function select] | 
| 14-15  | LDW    | Load a byte from an address pointer plus a signed offset (Opcode 14: PC, SP; Opcode 15: DP, BP) |`LDW Rd, %DP, #Offset` | No | [Rd ARSrc[1] 1010  ARsrc[0]][Signed Offset] |
| 16-17  | SDW    | Store a byte to an address pointer plus a signed offset (Opcode 16: PC, SP; Opcode 17: DP, BP) | `SDW Rs, %DP, #Offset` | No | [Rs ARSrc[1] 1011  ARsrc[0]][Signed Offset] |
| 18-19 | MAA     | Copy Address pointer to another address pointer plus a signed offset (Opcode 18: Source PC, SP; Opcode 19: Source DP, BP) | `MAA %DP, %BP, #Offset` | No | [ARDest ARSrc[1] 1100 ARsrc[0] ][Signed Offset] |

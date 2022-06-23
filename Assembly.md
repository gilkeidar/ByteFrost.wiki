ByteFrost Assembly language offers some abstraction above the ByteFrost instruction set. Note that there are some differences between the two, as well as overloaded instruction names.

## Register File

| Assembly Instruction | Use | Syntax | Instruction it's based on | Differences from instruction set |
| ---                  | --- | ---    | ---                       |---                               |
| LDR | Loads register with immediate value | `LDR Rd, #Imm` | LDR, opcode 3 | No difference |
| MOV | Copy value of one register and store in another | `MOV Rd, Rs` | MOV, opcode 4 | No difference |


## ALU
ALU instructions have two variants based on opcodes 2 and 6 of the instruction set. This is reflected in assembly as overloading ALU function names with two accepted parameter sequences: `(function) Rd, Rs1, Rs2` and `(function) Rd, #Imm`.

The first takes the values of `Rs1` and `Rs2` as inputs to the ALU and stores the result of the ALU function in `Rd`. The second takes the value of `Rd` and the immediate value `#Imm` as inputs to the ALU and stores the result in `Rd`.

> Note: In practice, `(function) Rd, #Imm` operates as `(function Rd, Rd, #Imm

| Assembly Instruction | Use | Syntax | Instruction it's based on | Differences from instruction set |
| ---                  | --- | ---    | ---                       |---                               |

## Branching

## Memory

## Miscellaneous 

| Assembly Instruction | Use | Syntax | Instruction it's based on | Differences from instruction set |
| ---                  | --- | ---    | ---                       |---                               |
| NOP | No operation | `NOP` | NOP, opcode 0 | No difference |
| BRK | Halt operation | `BRK` | BRK, opcode 1 | No difference |
| **ALU** | ALU instructions | `(ALU function) Rd, Rs1, Rs2` | ALU, opcode 2 | |
| OR | Bitwise OR | `OR Rd, Rs1, Rs2` | ALU, opcode 2 | OR function has specified assembly instruction |
| AND | Bitwise AND | `AND Rd, Rs1, Rs2` | ALU, opcode 2 | AND function has specified assembly instruction |
| XOR | Bitwise XOR | `XOR Rd, Rs1, Rs2` | ALU, opcode 2 | XOR function has specified assembly instruction |
| NOT | Bitwise NOT | `NOT Rd, Rs1, Rs2` | ALU, opcode 2 | NOT function has specified assembly instruction |
| ADD | Adds values of two registers | `ADD Rd, Rs1, Rs2` | ALU, opcode 2 | ADD function has specified assembly instruction |
| SUB | Subtracts value of one register from another | `SUB Rd, Rs1, Rs2` | ALU, opcode 2 | SUB function has specified assembly instruction |
| ASL | Arithmetic shift left by 1 bit | `ASL Rd, Rs1, Rs2` | ALU, opcode 2 | ASL function has specified assembly instruction |
| ROL | Rotate left by 1 bit using carry | `ROL Rd, Rs1, Rs2` | ALU, opcode 2 | ROL function has specified assembly instruction |
| LSR | Logical shift right by 1 bit | `LSR Rd, Rs1, Rs2` | ALU, opcode 2 | LSR function has specified assembly instruction |
| ASR | Arithmetic shift right by 1 bit | `ASR Rd, Rs1, Rs2` | ALU, opcode 2 | ASR function has specified assembly instruction |
| ROR | Rotate right by 1 bit using carry | `ROR Rd, Rs1, Rs2` | ALU, opcode 2 | ROR function has specified assembly instruction |
| ADC | Adds values of two registers and carry | `ADC Rd, Rs1, Rs2` | ALU, opcode 2 | ADC function has specified assembly instruction |
| SBC | Subtracts value of one register from another and adds carry | `SBC Rd, Rs1, Rs2` | ALU, opcode 2 | SBC function has specified assembly instruction |

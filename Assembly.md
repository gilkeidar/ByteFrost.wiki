ByteFrost Assembly language offers some abstraction above the ByteFrost instruction set. Note that there are some differences between the two, as well as overloaded instruction names.

## Register File

| Assembly Instruction | Use | Syntax | Instruction it's based on | Differences from instruction set |
| ---                  | --- | ---    | ---                       |---                               |
| LDR | Loads register with immediate value | `LDR Rd, #Imm` | LDR, opcode 3 | No difference |
| MOV | Copy value of one register and store in another | `MOV Rd, Rs` | MOV, opcode 4 | No difference |


## ALU
ALU instructions have two variants based on opcodes 2 and 6 of the instruction set. This is reflected in assembly as overloading ALU function names with two accepted parameter sequences: `(function) Rd, Rs1, Rs2` and `(function) Rd, #Imm`.

The first takes the values of `Rs1` and `Rs2` as inputs to the ALU and stores the result of the ALU function in `Rd`. The second takes the value of `Rd` and the immediate value `#Imm` as inputs to the ALU and stores the result in `Rd`.

> Note: In practice, `(function) Rd, #Imm` operates as `(function) Rd, Rd, #Imm`, meaning `Rd` is used as the first argument and `#Imm` as the second argument. This is important for some ALU functions where order matters, such as `SUB`. Also, note that the immediate value `#Imm` is a **4-bit immediate**, not an 8-bit immediate.

| Assembly Instruction | Use | Syntax | Alternate syntax | Instruction it's based on | Differences from instruction set |
| ---                  | --- | ---    | --- | ---                       |---                               |
| OR | Bitwise OR | `OR Rd, Rs1, Rs2` | `OR Rd, #Imm`| ALU, opcode 2 or 6 (for alternate syntax)| OR function has specified assembly instruction |
| AND | Bitwise AND | `AND Rd, Rs1, Rs2` | `AND Rd, #Imm`| ALU, opcode 2 or 6 (for alternate syntax)| AND function has specified assembly instruction |
| XOR | Bitwise XOR | `XOR Rd, Rs1, Rs2` | `XOR Rd, #Imm`| ALU, opcode 2 or 6 (for alternate syntax)| XOR function has specified assembly instruction |
| NOT | Bitwise NOT | `NOT Rd, Rs1, Rs2` | `NOT Rd, #Imm`| ALU, opcode 2 or 6 (for alternate syntax)| NOT function has specified assembly instruction |
| ADD | Adds values of two registers | `ADD Rd, Rs1, Rs2` | `ADD Rd, #Imm`| ALU, opcode 2 or 6 (for alternate syntax)| ADD function has specified assembly instruction |
| SUB | Subtracts value of one register from another | `SUB Rd, Rs1, Rs2` | `SUB Rd, #Imm`| ALU, opcode 2 or 6 (for alternate syntax)| SUB function has specified assembly instruction |
| ASL | Arithmetic shift left by 1 bit | `ASL Rd, Rs1, Rs2` | `ASL Rd, #Imm`| ALU, opcode 2 or 6 (for alternate syntax) | ASL function has specified assembly instruction |
| ROL | Rotate left by 1 bit using carry | `ROL Rd, Rs1, Rs2` | `ROL Rd, #Imm`| ALU, opcode 2 or 6 (for alternate syntax)| ROL function has specified assembly instruction |
| LSR | Logical shift right by 1 bit | `LSR Rd, Rs1, Rs2` | `LSR Rd, #Imm`| ALU, opcode 2 or 6 (for alternate syntax)| LSR function has specified assembly instruction |
| ASR | Arithmetic shift right by 1 bit | `ASR Rd, Rs1, Rs2` | `ASR Rd, #Imm`| ALU, opcode 2 or 6 (for alternate syntax)| ASR function has specified assembly instruction |
| ROR | Rotate right by 1 bit using carry | `ROR Rd, Rs1, Rs2` | `ROR Rd, #Imm`| ALU, opcode 2 or 6 (for alternate syntax)| ROR function has specified assembly instruction |
| ADC | Adds values of two registers and carry | `ADC Rd, Rs1, Rs2` | `ADC Rd, #Imm`| ALU, opcode 2 or 6 (for alternate syntax)| ADC function has specified assembly instruction |
| SBC | Subtracts value of one register from another and adds carry | `SBC Rd, Rs1, Rs2` | `SBC Rd, #Imm`| ALU, opcode 2 or 6 (for alternate syntax)| SBC function has specified assembly instruction |

## Branching
Like ALU assembly instructions, branching instruction names are overloaded to reflect absolute and relative branch instructions in the instruction set, opcodes 5 and 7, respectively. Hence the two supported parameter sequences are `(Condition) #Imm` for absolute branching and `(Condition) +/-Imm` for relative branching.

Absolute branching example: `BEQ #5` - this will set the current line to 5 if the zero flag is high.

Relative branching example: `BEQ -2` - this will set the current line to the current line minus 2 if the zero flag is high.

> **Important Note:** Assembly instructions *do* differ here from the instruction set by that the specified immediate in assembly code is actually 1 larger than the compiled immediate. In absolute branching, the reason is that the line number in a text-editor is 1-indexed, while the program counter is 0-indexed. In relative branching, this is because after a relative branch instruction, the program counter is still incremented. So for instance, intuitively `JMP -1` should go to the previous line, but if implemented as is, this will actually keep the PC in place as the PC is incremented automatically to fetch the next instruction, so the compiled immediate will be -2 to achieve the same effect.

| Assembly Instruction | Use | Syntax | Alternate syntax |
| --- | --- | --- | --- |


## Memory

## Miscellaneous 

| Assembly Instruction | Use | Syntax | Instruction it's based on | Differences from instruction set |
| ---                  | --- | ---    | ---                       |---                               |
| NOP | No operation | `NOP` | NOP, opcode 0 | No difference |
| BRK | Halt operation | `BRK` | BRK, opcode 1 | No difference |

# Single-Cycle MIPS Processor

**Languages:** English | [Català](README.ca.md)

A 32-bit, single-cycle MIPS-style processor implemented independently in TkGate for the Computer Structure course at Universitat Rovira i Virgili (URV, 2025/2026).

The project demonstrates datapath and control design, microprogrammed instruction decoding, custom instruction extensions, memory-mapped I/O, and logic-level synchronization. It executes an instruction in one clock cycle and supports a base ISA, the custom `xorni` and `paddm` instructions, and TTY input/output.

## Technical Highlights

- 32-bit datapath with a 32-entry register file and separate instruction and data memories
- Microprogrammed control unit driven by `inst.mem` and `funct.mem`
- Base MIPS operations plus custom `xorni` and `paddm` instructions
- Memory-mapped TTY communication with RTS input detection
- Hierarchical 32-bit carry-select adder and modular ALU implementation
- Single-clock design with an additional logic-delay path for memory synchronization
- Dedicated `.mem` programs and `.gss` scripts for ISA, arithmetic, I/O, and list-processing tests

**Relevant files:** [CPU.v](CPU.v), [ALU.v](ALU.v), [Adder.v](Adder.v), [GenRetard.v](GenRetard.v)

## Contents

- [Architecture](#architecture)
- [Instruction Set](#instruction-set)
- [Extended Instructions](#extended-instructions)
- [TTY Input and Output](#tty-input-and-output)
- [Project Files](#project-files)
- [Running Tests](#running-tests)
- [Configuration and Constraints](#configuration-and-constraints)
- [Implementation Details](#implementation-details)

## Architecture

The design has two main units:

- **Datapath:** program counter, instruction memory, 32-entry 32-bit register file, arithmetic logic unit, data memory, and branch logic.
- **Control unit:** microprogrammed using `inst.mem` and `funct.mem`. It generates signals including `RegDst`, `Branch`, `Jump`, `MemRead`, `MemToReg`, `ALUCtrl`, `ALUOp`, `MemWrite`, `ALUSrc`, and `RegWrite`.

```text
Instruction Memory -> Fetch -> Instruction / Opcode
                                  |
                                  v
                         Microprogram Control
                                  |
Datapath: PC -> Registers <-> ALU <-> Data Memory
                    |          |
                    +---- PC / Branch / Jump logic
```

The instruction and data memories are separate and can be loaded independently. Both use 32-bit words. Because the memory is word-addressed, the PC advances by 1 for the next instruction rather than by 4.

## Instruction Set

| Type | Instruction | Operation |
|---|---|---|
| R | `add rd, rs, rt` | `rd = rs + rt` |
| R | `sub rd, rs, rt` | `rd = rs - rt` |
| R | `and rd, rs, rt` | `rd = rs AND rt` |
| R | `or rd, rs, rt` | `rd = rs OR rt` |
| R | `slt rd, rs, rt` | `rd = 1` if `rs < rt`; otherwise `rd = 0` |
| I | `lw rt, imm(rs)` | `rt = Memory[rs + imm]` |
| I | `sw rt, imm(rs)` | `Memory[rs + imm] = rt` |
| I | `beq rs, rt, imm` | If `rs == rt`, branch to `PC + 1 + sign_extend(imm)` |
| J | `j imm` | Jump to address `imm` |

The base instruction encodings are:

| Instruction | Opcode | Function |
|---|---:|---:|
| `add` | `0x00` | `0x20` |
| `sub` | `0x00` | `0x22` |
| `and` | `0x00` | `0x24` |
| `or` | `0x00` | `0x25` |
| `slt` | `0x00` | `0x2A` |
| `lw` | `0x23` | - |
| `sw` | `0x2B` | - |
| `beq` | `0x04` | - |
| `j` | `0x02` | - |

## Extended Instructions

### XORNI

```assembly
xorni $a, $b, imm16
```

Operation:

```text
$a = $b XOR (~sign_extend(imm16))
```

The instruction uses opcode `0x1F`. The datapath and control unit were extended to route the result to the register file.

### PADDM

```assembly
paddm $a, label($b)
```

If the original value of `$a` is strictly positive:

```text
$a = $a + Memory[$b + label]
```

The instruction uses opcode `0x2F` and checks the sign and value of `$a` before enabling the register-file write.

## TTY Input and Output

When `lw` or `sw` uses label `0xFFFF`, the processor redirects the access to the TkGate TTY:

```assembly
lw $a, 0xFFFF($zero)
sw $a, 0xFFFF($zero)
```

- **Read:** returns the ASCII character in the low 8 bits and places the `RTS` signal in bit 8 (`PortTTY[0] | RTS << 8`).
- **Write:** sends the low 8 bits of the source register to the TTY.
- **Input detection:** software can check the RTS/key-available bit.

For any other label, `lw` and `sw` retain their normal memory behavior.

## Project Files

| File | Description |
|---|---|
| `CPU.v` | Main processor circuit, datapath, and control unit |
| `ALU.v` | ALU prototype and supporting modules |
| `Adder.v` | Custom adders and arithmetic modules |
| `GenRetard.v` | Delay module used for circuit synchronization |
| `inst.mem` | Control microprogram indexed by instruction opcode |
| `funct.mem` | Control microprogram indexed by R-type function |
| `*.mem` | Memory images and test programs |
| `*.gss` | TkGate loading and execution scripts |

## Running Tests

Requirements:

1. TkGate 1.8.7 or a compatible version.
2. Open `CPU.v` as the main circuit.
3. Run the corresponding `.gss` script in TkGate.

Each script loads the program into instruction and data memory, loads `inst.mem` and `funct.mem`, and initializes the clock. For example, `script_echo.gss` loads `echo.mem`, `inst.mem`, and `funct.mem`.

| Script | Program / purpose |
|---|---|
| `script.gss`, `script2.gss` | Basic tests and multiplication |
| `script_xorni.gss` | `xorni` test |
| `script_paddm.gss`, `script_paddm1.gss` | `paddm` tests |
| `script_echo.gss` | TTY echo |
| `script_prova_tty.gss` | TTY output test |
| `script_prova_tty_propia.gss` | Custom TTY message and echo |
| `script_prova_sumatori_llista.gss` | List traversal and summation |

The `.mem` files contain instruction and data words in hexadecimal. Program addresses start at `0x0`; test data is commonly placed from address `0x64`.

### Suggested Manual Test

1. Reset the circuit and check that the PC returns to `0`.
2. Load a `.mem` image.
3. Advance clock cycles and observe the PC, instruction, and results.
4. Check register-file and data-memory values.
5. For TTY tests, check both input/output and the RTS signal.

### Verification Coverage

| Area | Test program | What is exercised |
|---|---|---|
| Base ISA | `script.gss`, `script2.gss` | Arithmetic, logic, memory access, branches, jumps, and multiplication |
| `xorni` | `script_xorni.gss` | Custom opcode decoding and immediate XOR operation |
| `paddm` | `script_paddm.gss`, `script_paddm1.gss` | Conditional positive-value accumulation with memory data |
| TTY echo/output | `script_echo.gss`, `script_prova_tty.gss` | Memory-mapped character input, output, and RTS handling |
| Custom TTY behavior | `script_prova_tty_propia.gss` | TTY message output and character echo |
| List processing | `script_prova_sumatori_llista.gss` | Sequential memory traversal and list summation |

## Configuration and Constraints

### General Requirements

- The project is implemented in **TkGate**.
- The processor is a **single-cycle MIPS-based design**, executing one instruction per clock cycle.
- It has separate datapath and control units.
- Instruction and data memories are separate components.
- Instructions and addresses are 32 bits wide.
- The register file contains **32 registers**, selected by 5-bit signals.
- Memories are word-addressed. The PC advances by one instruction address rather than by 4.

### Clock and Delay Constraints

- There must be **one global clock signal** to activate sequential components.
- The actual clock waveform must not be changed; neither the high nor low phase duration may be altered.
- The default delays of TkGate logic components and modules must not be changed.
- Any synchronization adjustment must use additional components or signals without changing the original component delays.
- Hardware-cost and cycle-time comparisons apply only to complete, functional implementations.

### Control Unit

- The control unit must be **microprogrammed**; a purely hardwired control unit is not permitted.
- It receives the instruction opcode and, when needed, the function field, then generates the processor control signals.
- The expected design separates main control and ALU control, although they may be combined in one module if the required behavior is preserved.
- `PCSrc` is not a control-unit output; it is generated from datapath signals and results.
- `inst.mem` contains the microprogram indexed by opcode, and `funct.mem` contains the microprogram indexed by function.
- The microprogram must specify whether each control signal is enabled or disabled for each instruction type, including don't-care cases.

### Required Implementation

- Implement all base instructions: `add`, `sub`, `and`, `or`, `slt`, `lw`, `sw`, `beq`, and `j`.
- Add the custom instructions `xorni` and `paddm` using the encodings documented above.
- Implement memory-mapped TTY I/O when the `label` field is `0xFFFF`.
- Preserve normal `lw` and `sw` behavior for all other label values.
- Test the base instruction set together and include at least one custom test for the extensions and TTY.
- Use switches, DIP switches, LEDs, and displays where useful to observe and debug circuit behavior.

## Implementation Details

The design uses custom modules to implement the ALU and synchronize memory access. The following modules are particularly relevant.

### 32-bit Adder: `Adder32b`

`Adder32b` divides the operands into two 16-bit halves and uses a **carry-select** architecture:

```text
A[31:0] ─┬─ A[15:0]  ─┐
         └─ A[31:16] ─┤
                       ├─ Adder32b ─> S[31:0]
B[31:0] ─┬─ B[15:0]  ─┤
         └─ B[31:16] ─┘
                       └─ c_out
```

1. `A[15:0]` and `B[15:0]` enter an `Adder16b` with `c_in`.
2. This block produces `S[15:0]` and the carry `c15` from the lower half.
3. The upper half is calculated twice, once assuming a carry-in of 0 and once assuming a carry-in of 1.
4. A multiplexer selects the correct upper sum and final carry according to the actual value of `c15`.

Both upper-half possibilities are calculated while the lower-half carry is being determined. `c_out` is the carry out of the 32-bit addition, while `c_in` allows the adder to be used in chained operations.

`Adder16b` applies the same principle to 8-bit blocks. These blocks use 1-bit adders and logic gates to generate sum and carry values. The circuit includes the `CPA1bF` and `CPA1bM` 1-bit adder variants.

The adder is shared by operations that require addition and by datapath address calculations. For subtraction, the ALU supplies the complement of an operand and sets the carry-in appropriately.

### Word Reduction with `OPTAND32b`

`OPTAND32b` calculates the AND reduction of all 32 bits:

```text
s = A[31] AND A[30] AND ... AND A[1] AND A[0]
```

The output is 1 only when every input bit is 1. This differs from a bitwise AND between two 32-bit words, which produces a 32-bit result.

The implementation is hierarchical:

```text
A[31:16] -> OPTAND16b -\
                        AND -> s
A[15:0]  -> OPTAND16b -/
```

Each `OPTAND16b` is divided into four `OPTAND4b` blocks. Each 4-bit block produces an intermediate result that is combined by the higher-level blocks.

This structure can check whether an entire word is all ones and reuses 4-bit blocks. The module is instantiated in the processor alongside other comparison and condition logic.

### Word Reduction with `OPTOR32b`

`OPTOR32b` calculates the OR reduction of a 32-bit word:

```text
s = A[31] OR A[30] OR ... OR A[1] OR A[0]
```

The result is 1 when any input bit is 1, and 0 only when all bits are 0. It is the OR counterpart to `OPTAND32b`.

The hierarchy is:

```text
A[31:16] -> OPTOR16b -\
                       OR -> s
A[15:0]  -> OPTOR16b -/
```

`OPTOR16b` divides its input into two 8-bit blocks, and `OPTOR8b` divides those into 4-bit blocks. `OPTOR4b` is the base block. In the processor, `OPTOR32b` is used by `CMPNUM` to detect zero and, together with the sign bit and other signals, derive negative and positive conditions.

### ALU Result Selection: `RSelect`

`RSelect` implements the ALU's final result selector. ALU operations are calculated in parallel, and the module selects the result corresponding to `opt[3:0]`.

| `opt` | Input | Operation |
|---:|---|---|
| `0000` | `D0` | AND |
| `0001` | `D1` | OR |
| `0010` | `D2` | Addition |
| `0101` | `D5` | XOR / XORNI |
| `0110` | `D6` | Subtraction |
| `0111` | `D7` | SLT |

`RSelect` decodes each `opt` value and enables the corresponding `bufif1` output. The other candidates remain disabled, so only the selected result drives `OUTPUT0`.

The ALU also generates an independent `z` output. It applies `OPTOR32b` to the subtraction result; if that result is zero, the reduction output is 0 and the final inversion makes `z = 1`.

### Delay and Synchronization: `Retard179`

`Retard179` is a custom logic delay module used to adjust when the data memory receives its clock. It does not modify the global clock or the default delays of the original logic components.

```text
global clock -> Retard179 -> memory clock
```

It is neither a register nor a new oscillator. The module creates a long combinational path using a large gate network and zero-valued signals. The name `179` identifies this particular module version and its intended delay.

The module has input `a` and output `s`, which preserves the input's logical value after propagation through the path. Internally, it uses an XOR gate with many inputs tied to zero and one input connected to `a`. Since XOR with zero leaves the value unchanged, the output follows `a` after the physical delay.

In the processor, the module synchronizes memory reads and writes without changing the global clock's high or low duration. In `CPU.v`, `w46` is the clock reference entering `Retard179`; its output `w29` is connected to the data-memory `clk` input.

The distinction is:

- **Global clock:** activates the register file and other sequential elements.
- **Delayed memory path:** gives the address and data time to stabilize before the RAM observes the memory operation.

This approach works within the assignment constraint that the original TkGate gate delays and clock durations must not be modified.

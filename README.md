# Enhanced 8-bit Basic Computer

A complete 8-bit stored-program computer, designed in [Logisim-evolution](https://github.com/logisim-evolution/logisim-evolution). It has a common bus, a hardwired control unit, status flags and interrupt-driven I/O. The design is based on M. Morris Mano's basic computer.

![Main circuit after running the add program](docs/images/main_circuit.png)

## Specifications

| Item | Value |
|---|---|
| Word size | 8 bits |
| Memory | 16 x 8 RAM |
| Instructions | 25, with direct and indirect addressing |
| Control | Hardwired |
| Bus | 8-bit common bus, built with a multiplexer |
| ALU | 8-bit ADD and AND |
| Flags | Z, N, C, V, IEN, FGI, FGO |
| I/O | 4-bit input, 4-bit output, input interrupt |
| Speed | 4 to 7 clock cycles per instruction, 3 for the interrupt cycle |

## Architecture

![Architecture](docs/images/architecture.png)

Everything is in one file, `Enhanced_8bit_Computer.circ`:

| Circuit | Function |
|---|---|
| `main` | Connects all the units |
| `Control_Unit` | Sequence counter, decoders and control gates |
| `Register_bank` | AR, PC, DR, AC, IR and TR |
| `Register_8bit` | 8-bit register |
| `ALU_8bit` | ADD and AND, with carry and overflow |
| `AC_LOGIC` | Selects the next AC value and flags |
| `COMMON_BUS` | Selects which source drives the bus |
| `Memory` | 16 x 8 RAM |
| `IO_UNIT` | INPR, OUTR, FGI and FGO |
| `Flag_Register` | Z, N, C, V and IEN |

<details>
<summary>Control unit schematic</summary>

![Control unit](docs/images/control_unit.png)

</details>

<details>
<summary>ALU schematic</summary>

![ALU](docs/images/alu.png)

</details>

<details>
<summary>Instruction and interrupt cycle flowchart</summary>

![Flowchart](docs/images/flowchart.png)

</details>

## Instruction set

Memory-reference format: bit 7 = `I`, bits 6-4 = opcode, bits 3-0 = address. `I = 0` is direct and `I = 1` is indirect.

| Instruction | Direct | Indirect | Operation | Cycles |
|---|---|---|---|---|
| AND | `0x` | `8x` | AC ← AC AND M | 6 |
| ADD | `1x` | `9x` | AC ← AC + M | 6 |
| LDA | `2x` | `Ax` | AC ← M | 6 |
| STA | `3x` | `Bx` | M ← AC | 5 |
| BUN | `4x` | `Cx` | Branch | 5 |
| BSA | `5x` | `Dx` | Branch and save return address | 7 |
| ISZ | `6x` | `Ex` | Increment M, skip if zero | 7 |

Register-reference and I/O instructions take 4 cycles.

| Hex | Name | Operation | Hex | Name | Operation |
|---|---|---|---|---|---|
| `70` | CLA | Clear AC | `79` | SZA | Skip if Z = 1 |
| `71` | CLE | Clear carry | `7A` | SZE | Skip if C = 0 |
| `72` | CMA | Complement AC | `7B` | HLT | Halt |
| `73` | CME | Complement carry | `F0` | INP | AC ← INPR |
| `74` | CIR | Rotate right through C | `F1` | OUT | OUTR ← AC(3-0) |
| `75` | CIL | Rotate left through C | `F2` | SKI | Skip if FGI = 1 |
| `76` | INC | Increment AC | `F3` | SKO | Skip if FGO = 1 |
| `77` | SPA | Skip if N = 0 | `F4` | ION | Interrupts on |
| `78` | SNA | Skip if N = 1 | `F5` | IOF | Interrupts off |

## Running it

You need Logisim-evolution 5.1.0, the version used to build and test the design.

1. Open `Enhanced_8bit_Computer.circ`.
2. In `main`, right-click the `Memory` block and choose **View Memory**.
3. Right-click the RAM, choose **Load Image...** and pick a file from `programs/`.
4. Go back to `main` and start the clock.

Load the program again whenever you reopen the file or reset the simulation, because Logisim does not save RAM contents.

| Program | What it does |
|---|---|
| `add.txt` | Adds 4 + 5, outputs 9, stores it in address 15 and halts |
| `sensor_interrupt.txt` | On each input interrupt, reads the input, adds 5 and outputs the result |
| `fan_controller.txt` | Turns the fan on (`OUTPUT` = 1) when the reading is 10 or more |

For the interrupt programs, set `INPUT_DATA`, then hold `LD_INPR` at 1 for one clock cycle.

The add program can also be run from the command line:

```
java -jar logisim-evolution-5.1.0-all.jar Enhanced_8bit_Computer.circ --tty table,halt --load programs/add.txt
```

## Interrupts

When `IEN` and `FGI` are both 1, the current instruction finishes first. The return address is then saved in address 0, interrupts are turned off, and execution continues at address 1. `ION` followed by `BUN 0` indirect (`C0`) returns from the service routine.

![Interrupt waveform](docs/images/interrupt_waveform.png)

## Verification

| Test | Result |
|---|---|
| ALU, every ADD and AND operand pair | 131,072 of 131,072 correct |
| Random programs compared with a software model | 14,432 instructions and 922 interrupt cycles, all correct |
| Fan controller, all 16 input values | Off for 0-9, on for 10-15 |

The test scripts are not included in this repository.

## Limitations

- Programs and data share 16 bytes.
- The design is verified by simulation only. It has not been built in hardware.
- There is no sleep mode, so the clock keeps running while the computer waits for an interrupt.

## Reference

M. M. Mano, *Computer System Architecture*, 3rd ed., Prentice Hall, 1993.

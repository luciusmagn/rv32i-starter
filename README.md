# RV32I

Implement a simplified RV32I emulator in `src/main.rs`. Define your own instruction enum. Decode each fetched word into that enum and execute the decoded instruction using pattern matching.

Submit `main.rs` and any additional Rust source files you need.

## Input

Read the input from standard input. The first token is a decimal program count `t` (`1 <= t <= 100`). For each program,
read a decimal word count `n` (`0 <= n <= 16384`). Then read `n` instruction words. Each word has exactly eight hexadecimal
digits without a `0x` prefix. Accept either letter case. Tokens are separated by whitespace. The input format is valid.
Instruction words may contain unsupported encodings.

## Machine

Start each program with 32 zeroed 32-bit registers, `pc = 0`, and 65,536 zeroed bytes of memory. Read `x0` as zero and discard writes to it. Put the
input words in memory in little-endian order, starting at address zero. If a store changes an instruction word, fetch the changed word.

Use the [RV32I instruction semantics and encodings](https://docs.riscv.org/reference/isa/v20260120/unpriv/rv32.html). Apply these rules:

- Wrap arithmetic and address calculations modulo 2^32. For signed operations, interpret register values as two’s-complement `i32` values.
- Advance `pc` by four unless the instruction changes it. Add branch and `JAL` offsets to the current `pc`. For `JAL` and `JALR`, write `pc + 4` to the destination register. For `JALR`, clear bit zero of the target address. Read source operands before writing the destination register, even if `JALR` uses the same register for both.
- For register shifts, use the lowest five bits of the shift count. Sign-extend ordinary 12-bit immediates, including the immediate for `SLTIU`.
- Byte, halfword and word accesses require alignment to 1, 2 and 4 bytes, respectively. All accessed bytes must be inside memory. Sign-extend `LB` and `LH` results. Zero-extend `LBU` and `LHU` results. Check addresses even for loads into `x0`.
- Treat `FENCE`, `FENCE.I`, `ECALL` and `EBREAK` as no-ops. For opcode `0x0f`, accept `funct3` values 0 and 1 and ignore the other fields. For opcode `0x73`, only accept the words `00000073` and `00100073`.
- Report an instruction error if you fetch any other unsupported encoding. Unreachable words dont need to be valid instructions.

At each fetch, follow these steps in order:

1. If `pc == 4*n`, finish successfully. This includes empty programs.
2. If `pc` is not divisible by four or lies outside `[0, 4*n)`, report a PC error. Apply this check to jump and branch targets at the next fetch.
3. If 100,000 instructions have already executed, report a limit error.
4. Fetch, decode and execute the next instruction.

If an instruction fails, stop that program and continue with the next program.

## Encoding reference

Register fields are `rd = word[11:7]`, `rs1 = word[19:15]`, and `rs2 = word[24:20]`. The opcode is `word[6:0]`, `funct3` is `word[14:12]`, and `funct7` is `word[31:25]`. Braces denote concatenated bit fields. `sext` denotes sign extension to 32 bits.

| Immediate | Bit fields                                                |
|-----------|-----------------------------------------------------------|
| I         | `sext(word[31:20])`                                       |
| S         | `sext({word[31:25], word[11:7]})`                         |
| B         | `sext({word[31], word[7], word[30:25], word[11:8], 0})`   |
| U         | `{word[31:12], twelve zero bits}`                         |
| J         | `sext({word[31], word[19:12], word[20], word[30:21], 0})` |

Opcode and function values in this table are hexadecimal.

| Instructions                              | Opcode | Function fields                                                                   |
|-------------------------------------------|--------|-----------------------------------------------------------------------------------|
| `ADD SUB SLL SLT SLTU XOR SRL SRA OR AND` | `33`   | `funct3`: `0 0 1 2 3 4 5 5 6 7`; `funct7` is `20` for `SUB`/`SRA`, otherwise `00` |
| `ADDI SLTI SLTIU XORI ORI ANDI`           | `13`   | `funct3`: `0 2 3 4 6 7`; I-immediate                                              |
| `SLLI SRLI SRAI`                          | `13`   | `funct3`: `1 5 5`; `funct7`: `00 00 20`; shift count in bits `[24:20]`            |
| `LB LH LW LBU LHU`                        | `03`   | `funct3`: `0 1 2 4 5`; I-immediate                                                |
| `SB SH SW`                                | `23`   | `funct3`: `0 1 2`; S-immediate                                                    |
| `BEQ BNE BLT BGE BLTU BGEU`               | `63`   | `funct3`: `0 1 4 5 6 7`; B-immediate                                              |
| `LUI`                                     | `37`   | U-immediate                                                                       |
| `AUIPC`                                   | `17`   | U-immediate, added to the current `pc`                                            |
| `JAL`                                     | `6f`   | J-immediate                                                                       |
| `JALR`                                    | `67`   | `funct3 = 0`; I-immediate                                                         |
| `FENCE FENCE.I`                           | `0f`   | `funct3`: `0 1`; no-op                                                            |
| `ECALL EBREAK`                            | `73`   | Exact words given above; no-op                                                    |

## Output

Print one line per program. On success, print `OK`. For every nonzero register from `x1` through `x31`, append ` xN=hhhhhhhh` in increasing register order. Use a decimal register number and exactly eight lowercase hexadecimal digits for the value. If all registers are zero, print `OK` by itself.

On failure, print one of these lines, without a register dump:

- `ERROR INSTRUCTION hhhhhhhh`: an unsupported instruction at this `pc`.
- `ERROR MEMORY hhhhhhhh`: an unaligned or out-of-range load/store at this `pc`.
- `ERROR PC hhhhhhhh`: this attempted instruction address is invalid.
- `ERROR LIMIT hhhhhhhh`: the address of the next instruction if the program would exceed the execution limit.

Every address in an error line has exactly eight lowercase hexadecimal digits. A memory error reports the instruction address, not the data address.

## Examples

The numbered `.in` and `.out` files in `examples/` contain the inputs and expected outputs below. After you implement the emulator, you can check the first example with:

```sh
cargo run --quiet < examples/01.in | diff -u examples/01.out -
```

### 1. Addition and x0

Input:

```text
1
4
00500093 00700113 002081b3 06300013
```

Expected output:

```text
OK x1=00000005 x2=00000007 x3=0000000c
```

### 2. Wrapping and signed comparisons

Input:

```text
1
6
fff00093 00100113 002081b3 0020a233 0020b2b3 fff03313
```

Expected output:

```text
OK x1=ffffffff x2=00000001 x4=00000001 x6=00000001
```

### 3. Logical and arithmetic shifts

Input:

```text
1
7
800000b7 01f00113 0020d1b3 4020d233 002112b3 4040d313
0040d393
```

Expected output:

```text
OK x1=80000000 x2=0000001f x3=00000001 x4=ffffffff x5=80000000 x6=f8000000 x7=08000000
```

### 4. Loop: sum from 1 to 5

Input:

```text
1
5
00500093 00000113 00110133 fff08093 fe009ce3
```

Expected output:

```text
OK x2=0000000f
```

### 5. Call and return

Input:

```text
1
5
00700513 008000ef 00c0006f 00550513 00008067
```

Expected output:

```text
OK x1=00000008 x10=0000000c
```

### 6. Little-endian memory and signed loads

Input:

```text
1
10
10000093 fff00113 00208023 00008183 0000c203 00209123
00209283 0020d303 0020a223 0040a383
```

Expected output:

```text
OK x1=00000100 x2=ffffffff x3=ffffffff x4=000000ff x5=ffffffff x6=0000ffff x7=ffffffff
```

### 7. Upper immediates and the current PC

Input:

```text
1
4
00001097 00000117 123451b7 67818193
```

Expected output:

```text
OK x1=00001000 x2=00000004 x3=12345678
```

### 8. Fence and environment no-ops

Input:

```text
1
6
00100093 0ff0000f 0000100f 00000073 00100073 00108093
```

Expected output:

```text
OK x1=00000002
```

### 9. Unsupported instruction

Input:

```text
1
1
ffffffff
```

Expected output:

```text
ERROR INSTRUCTION 00000000
```

### 10. Unaligned load

Input:

```text
1
1
00202083
```

Expected output:

```text
ERROR MEMORY 00000000
```

### 11. Unaligned jump target

Input:

```text
1
1
0020006f
```

Expected output:

```text
ERROR PC 00000002
```

### 12. Infinite loop

Input:

```text
1
1
0000006f
```

Expected output:

```text
ERROR LIMIT 00000000
```

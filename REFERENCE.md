# x86_64 ELF Reference

Byte-level specification of the ELF format, instruction encodings, and conventions used by slop-assembly to produce valid x86_64 Linux executables.

## ELF Binary Structure

slop-assembly produces minimal executables with no section headers. The binary consists of:

1. **120-byte header** — 64-byte ELF header + 56-byte program header
2. **Code + data** — machine code blocks concatenated sequentially

### ELF Header (64 bytes)

| Offset | Size | Field | Value | Purpose |
|--------|------|-------|-------|---------|
| 0x00 | 16 | e_ident | `7f 45 4c 46 02 01 01 00` + 8 pad bytes | Magic, 64-bit, little-endian |
| 0x10 | 2 | e_type | `02 00` | ET_EXEC |
| 0x12 | 2 | e_machine | `3e 00` | EM_X86_64 |
| 0x14 | 4 | e_version | `01 00 00 00` | EV_CURRENT |
| 0x18 | 8 | e_entry | `78 00 40 00 00 00 00 00` | Entry at 0x400078 |
| 0x20 | 8 | e_phoff | `40 00 00 00 00 00 00 00` | Program headers at offset 64 |
| 0x28 | 8 | e_shoff | `00 00 00 00 00 00 00 00` | No section headers |
| 0x30 | 4 | e_flags | `00 00 00 00` | No flags |
| 0x34 | 2 | e_ehsize | `40 00` | 64 bytes |
| 0x36 | 2 | e_phentsize | `38 00` | 56 bytes |
| 0x38 | 2 | e_phnum | `01 00` | 1 program header |
| 0x3a | 2 | e_shentsize | `00 00` | 0 |
| 0x3c | 2 | e_shnum | `00 00` | 0 |
| 0x3e | 2 | e_shstrndx | `00 00` | 0 |

### Program Header (56 bytes, at offset 0x40)

| Offset | Size | Field | Value | Purpose |
|--------|------|-------|-------|---------|
| 0x40 | 4 | p_type | `01 00 00 00` | PT_LOAD |
| 0x44 | 4 | p_flags | `05 00 00 00` | PF_R \| PF_X |
| 0x48 | 8 | p_offset | `00 00 00 00 00 00 00 00` | File offset 0 |
| 0x50 | 8 | p_vaddr | `00 00 40 00 00 00 00 00` | Load at 0x400000 |
| 0x58 | 8 | p_paddr | `00 00 40 00 00 00 00 00` | Physical addr 0x400000 |
| 0x60 | 8 | p_filesz | varies (LE64) | Total file size |
| 0x68 | 8 | p_memsz | same as p_filesz | Equal for RX binaries |
| 0x70 | 8 | p_align | `00 10 00 00 00 00 00 00` | 4096-byte alignment |

Only `p_filesz` and `p_memsz` need per-binary adjustment. For RWX binaries (writable buffers), `p_flags` becomes `07 00 00 00` and `p_memsz > p_filesz`.

## Instruction Encodings

### Register Encoding (3-bit, ModRM fields)

```
000 = rax    001 = rcx    010 = rdx    011 = rbx
100 = rsp    101 = rbp    110 = rsi    111 = rdi
```

### MOV reg64, imm32 (7 bytes)

```
48 c7 [ModRM] [imm32 LE]
ModRM = 0xc0 | reg
```

### MOV reg64, reg64 (3 bytes)

```
48 89 [ModRM]
ModRM = (src<<3) | dst
```

### LEA reg64, [rip+disp32] (7 bytes)

```
48 8d [ModRM] [disp32 LE]
ModRM: rax=0x05, rcx=0x0d, rdx=0x15, rbx=0x1d, rbp=0x2d, rsi=0x35, rdi=0x3d
disp = target_address - (instruction_address + 7)
```

### XOR reg64, reg64 (3 bytes)

```
48 31 [ModRM]
ModRM = (reg<<3) | reg
```

### INC reg64 (3 bytes)

```
48 ff [0xc0|reg]
```

### DEC reg64 (3 bytes)

```
48 ff [0xc8|reg]
```

### ADD reg64, imm8 (4 bytes)

```
48 83 [0xc0|reg] [imm8]
```

### SUB reg64, imm8 (4 bytes)

```
48 83 [0xe8|reg] [imm8]
```

### CMP reg64, imm8 (4 bytes)

```
48 83 [0xf8|reg] [imm8]
```

### CMP reg64, imm32 (7 bytes)

```
48 81 [0xf8|reg] [imm32 LE]
```

### TEST reg64, reg64 (3 bytes)

```
48 85 [ModRM]
Same encoding as XOR.
```

### XOR rdx, rdx + DIV reg (6 bytes)

```
48 31 d2          xor rdx, rdx
48 f7 [0xf0|reg]  div reg
```
Result: rax = quotient, rdx = remainder. Clobbers rax.

### SYSCALL (2 bytes)

```
0f 05
```

### JMP rel8 (2 bytes)

```
eb [rel8]
rel8 = target - (jmp_addr + 2)
```

### JMP rel32 (5 bytes)

```
e9 [rel32 LE]
rel32 = target - (jmp_addr + 5)
```

### Jcc rel32 (6 bytes)

```
0f [opcode] [rel32 LE]
```

Condition opcode mapping (second byte of 2-byte opcode):

| Mnemonic | Opcode | Condition |
|----------|--------|-----------|
| je | 0x84 | equal / zero (ZF=1) |
| jne | 0x85 | not equal (ZF=0) |
| jb | 0x82 | below / carry (CF=1) |
| jbe | 0x86 | below or equal (CF=1 or ZF=1) |
| ja | 0x87 | above (CF=0 and ZF=0) |
| jae | 0x83 | above or equal / no carry (CF=0) |
| jl | 0x8c | less (SF≠OF) |
| jle | 0x8e | less or equal (ZF=1 or SF≠OF) |
| jg | 0x8f | greater (ZF=0 and SF=OF) |
| jge | 0x8d | greater or equal (SF=OF) |

rel32 = target - (jcc_addr + 6)

## Linux x86_64 Syscall Convention

| Number | Name | Args |
|--------|------|------|
| 0 | read | rdi=fd, rsi=buf, rdx=count |
| 1 | write | rdi=fd, rsi=buf, rdx=count |
| 60 | exit | rdi=exit_code |
| 231 | exit_group | rdi=exit_code |

Syscall number in `rax`, args in `rdi`/`rsi`/`rdx`/`r10`/`r8`/`r9`. Returns result in `rax`. Clobbers `rcx` and `r11`. All other registers (including `rbx`, `rbp`, `r12`-`r15`) are preserved.

## Composite Block Layouts

### Print String Block

The most complex block embeds string data inline after the syscall instructions.

#### Short variant (string ≤ 127 bytes): `jmp rel8`

| Offset | Instruction | Bytes |
|--------|------------|-------|
| +0 | `mov rax, 1` | 7 |
| +7 | `mov rdi, fd` | 7 |
| +14 | `lea rsi, [rip+11]` | 7 |
| +21 | `mov rdx, len` | 7 |
| +28 | `syscall` | 2 |
| +30 | `jmp rel8 (len)` | 2 |
| +32 | string data | N |

LEA displacement: `disp = 11` (data starts at +32, LEA ends at +21, so `32 - 21 = 11`)
JMP rel8 offset: `len` (skip over N bytes of string data)

#### Long variant (string > 127 bytes): `jmp rel32`

| Offset | Instruction | Bytes |
|--------|------------|-------|
| +0 | `mov rax, 1` | 7 |
| +7 | `mov rdi, fd` | 7 |
| +14 | `lea rsi, [rip+14]` | 7 |
| +21 | `mov rdx, len` | 7 |
| +28 | `syscall` | 2 |
| +30 | `jmp rel32 (len)` | 5 |
| +35 | string data | N |

LEA displacement: `disp = 14` (data starts at +35, LEA ends at +21, so `35 - 21 = 14`)
JMP rel32 offset: `len`

### Read String Block (55 bytes)

Reads from fd into BSS buffer, strips trailing newline. Requires RWX segment.

| Offset | Instruction | Bytes | Description |
|--------|------------|-------|-------------|
| +0 | `mov rax, 0` | 7 | sys_read |
| +7 | `mov rdi, fd` | 7 | file descriptor |
| +14 | `lea rsi, [rip+buf]` | 7 | pointer to BSS buffer (patched) |
| +21 | `mov rdx, 255` | 7 | max read count |
| +28 | `syscall` | 2 | |
| +30 | `mov rbx, rax` | 3 | save byte count |
| +33 | `test rax, rax` | 3 | check if read anything |
| +36 | `jg +5` | 2 | skip zero path |
| +38 | `xor rbx, rbx` | 3 | zero count if no data |
| +41 | `jmp +12` | 2 | skip to done |
| +43 | `dec rax` | 3 | rax = count-1 |
| +46 | `cmp byte [rsi+rax], 0x0a` | 4 | check for newline |
| +50 | `jne +3` | 2 | skip if not newline |
| +52 | `dec rbx` | 3 | strip newline from count |

LEA patch offset: 17 (disp32 at bytes 17-20). Patched at assembly time to point to BSS buffer.
Result: `rbx` = stripped length, `rsi` = buffer pointer. BSS buffer is 256 bytes at end of segment.

### Write Back Block (26 bytes)

Writes BSS buffer using rbx as length (set by Read string). Requires RWX segment.

| Offset | Instruction | Bytes | Description |
|--------|------------|-------|-------------|
| +0 | `mov rax, 1` | 7 | sys_write |
| +7 | `mov rdi, fd` | 7 | file descriptor |
| +14 | `lea rsi, [rip+buf]` | 7 | pointer to BSS buffer (patched) |
| +21 | `mov rdx, rbx` | 3 | length from Read string |
| +24 | `syscall` | 2 | |

LEA patch offset: 17. Patched at assembly time to point to BSS buffer.

### JMP to Block (5 bytes)

```
e9 [rel32 LE]
```

`rel32 = target_virtual_addr - (instruction_virtual_addr + 5)`
Patched at assembly time after all block offsets are computed.

### Conditional JMP to Block (6 bytes)

```
0f [opcode] [rel32 LE]
```

`rel32 = target_virtual_addr - (instruction_virtual_addr + 6)`

Opcode depends on condition (see Jcc table above). Patched at assembly time.

## Patching System

Two types of patches are applied at assembly time after all block byte offsets are known:

### Jump Patch

Blocks with `jumpPatch: {offsetInBlock, size}` have a relative displacement field that must be patched. The displacement is calculated as:

```
rel32 = target_virtual_addr - (instruction_end_virtual_addr)
```

Where `instruction_end_virtual_addr = 0x400078 + blockOffset + offsetInBlock + size`.

- **JMP to block**: `offsetInBlock: 1, size: 4` — patches bytes 1-4 of the 5-byte `jmp rel32`
- **Conditional jmp**: `offsetInBlock: 2, size: 4` — patches bytes 2-5 of the 6-byte `jcc rel32`

### LEA Patch (RWX blocks)

Blocks with `leaPatchOffset` and `needsRWX: true` have their LEA displacement patched to point at the BSS buffer address:

```
disp32 = bufferAddr - (0x400078 + blockOffset + leaPatchOffset + 4)
```

The BSS buffer starts immediately after all code bytes, at virtual address `0x400078 + totalCodeBytes`.

- **Read string**: `leaPatchOffset: 17` — patches bytes 17-20 of `lea rsi, [rip+disp]`
- **Write back**: `leaPatchOffset: 17` — patches bytes 17-20 of `lea rsi, [rip+disp]`
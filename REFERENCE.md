# x86_64 ELF Reference

Byte-level specification of the ELF format, instruction encodings, and conventions used by slop-blocks-assembly to produce valid x86_64 Linux executables.

## ELF Binary Structure

slop-blocks-assembly produces minimal executables with no section headers. The binary consists of:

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

### AND reg64, imm32 (7 bytes)

```
48 81 [0xe0|reg] [imm32 LE]
```

### OR reg64, imm32 (7 bytes)

```
48 81 [0xc8|reg] [imm32 LE]
```

### SHR reg64, imm8 (4 bytes)

```
48 c1 [0xe8|reg] [imm8]
```

### CMP byte [reg+offset], imm8 (4 bytes, or 5 bytes if reg=rsp)

```
80 [0x78|reg] [offset] [imm8]    ; general case
80 3c 24 [offset] [imm8]         ; rsp base (SIB byte)
```

### MOVABS reg64, imm64 (10 bytes)

```
48 [0xb8|reg] [imm64 LE]
```

Loads a 64-bit immediate (or address) into a register. Essential for X11 resource IDs that exceed 2^31.

### MOVZX reg64, byte [reg+offset] (5 bytes, or 6 if reg=rsp)

```
48 0f b6 [0x40|dst<<3|base] [offset]    ; general case
48 0f b6 [0x44|dst<<3] 24 [offset]      ; rsp base (SIB)
```

Zero-extends byte to 64-bit register.

### MOV reg64, dword [reg+offset] (4 bytes, or 5 if reg=rsp)

```
8b [0x40|dst<<3|base] [offset]          ; general case
8b [0x44|dst<<3] 24 [offset]            ; rsp base (SIB)
```

No REX.W prefix — moves 32 bits, zero-extends to 64.

### LEA reg64, [rip+buf] (7 bytes)

```
48 8d [ModRM] [0,0,0,0]
```

ModRM values: rax=0x05, rcx=0x0d, rdx=0x15, rbx=0x1d, rbp=0x2d, rsi=0x35, rdi=0x3d

The `disp32` at bytes 3-6 is patched at assembly time to point to the BSS buffer address. Requires RWX segment.

### MOV dword [reg+offset], reg (4 bytes, or 5 if base=rsp)

```
89 [0x40|(src<<3)|base] [offset]    ; general case
89 [0x44|(src<<3)] 24 [offset]      ; rsp base (SIB)
```

No REX.W prefix — stores lower 32 bits of `src` register to memory at `[base+offset]`. Essential for patching X11 request packets with parsed values (e.g., root window ID).

### MOV byte [reg+offset], imm8 (4 bytes, or 5 if base=rsp)

```
c6 [0x40|base] [offset] [imm8]     ; general case
c6 44 24 [offset] [imm8]            ; rsp base (SIB)
```

Stores immediate byte to memory at `[base+offset]`.

### SHL reg64, imm8 (4 bytes)

```
48 c1 [0xe0|reg] [imm8]
```

Shift register left by N bits. Used for combining bytes into larger values (e.g., X11 reply field parsing).

### OR reg64, reg64 (3 bytes)

```
48 09 [0xc0|(src<<3)|dst]
```

OR source register into destination: `dst |= src`. Used for combining parsed byte values.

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
| 41 | socket | rdi=domain, rsi=type, rdx=protocol |
| 42 | connect | rdi=sockfd, rsi=addr, rdx=addrlen |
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

### Syscall Socket (30 bytes)

Creates a socket. Returns fd in `rax`.

| Offset | Instruction | Bytes | Description |
|--------|------------|-------|-------------|
| +0 | `mov rax, 41` | 7 | sys_socket |
| +7 | `mov rdi, DOMAIN` | 7 | AF_UNIX=1, AF_INET=2, AF_INET6=10 |
| +14 | `mov rsi, TYPE` | 7 | SOCK_STREAM=1, SOCK_DGRAM=2 |
| +21 | `mov rdx, 0` | 7 | protocol = 0 |
| +28 | `syscall` | 2 | |

### Connect (UNIX) (25+N or 28+N bytes)

Connects a socket. `rdi` must be set to fd before this block. Embeds `sockaddr_un` inline.

**Short variant** (addrlen ≤ 127): code `25B` + `eb XX` + data

| Offset | Instruction | Bytes | Description |
|--------|------------|-------|-------------|
| +0 | `mov rax, 42` | 7 | sys_connect |
| +7 | `lea rsi, [rip+11]` | 7 | pointer to sockaddr_un |
| +14 | `mov rdx, ADDRLEN` | 7 | |
| +21 | `syscall` | 2 | |
| +23 | `jmp rel8` | 2 | skip data |
| +25 | sockaddr_un data | N | |

LEA displacement = 11. sockaddr_un = `\x01\x00` + path + `\x00`.

**Long variant** (addrlen > 127): code `28B` + `e9 XXXXXXXX` + data (LEA displacement = 14).

### Create Window (58+N or 61+N bytes)

Composite: socket(AF_UNIX, SOCK_STREAM, 0) → mov rdi, rax → connect(fd, sockaddr_un, addrlen). Embeds `sockaddr_un` inline.

**Short variant** (saData.length ≤ 127):

| Offset | Instruction | Bytes | Description |
|--------|------------|-------|-------------|
| +0 | `mov rax, 41` | 7 | sys_socket |
| +7 | `mov rdi, 1` | 7 | AF_UNIX |
| +14 | `mov rsi, 1` | 7 | SOCK_STREAM |
| +21 | `mov rdx, 0` | 7 | protocol |
| +28 | `syscall` | 2 | rax = fd |
| +30 | `mov rdi, rax` | 3 | save fd |
| +33 | `mov rax, 42` | 7 | sys_connect |
| +40 | `lea rsi, [rip+11]` | 7 | pointer to sockaddr_un |
| +47 | `mov rdx, ADDRLEN` | 7 | |
| +54 | `syscall` | 2 | |
| +56 | `jmp rel8` | 2 | skip data |
| +58 | sockaddr_un data | N | |

LEA displacement = 11. **Long variant** (saData.length > 127): 61B code, LEA displacement = 14.

### Read Raw Block (30 bytes)

Reads N raw bytes from fd into BSS buffer. No newline stripping. Requires RWX segment.

| Offset | Instruction | Bytes | Description |
|--------|------------|-------|-------------|
| +0 | `mov rax, 0` | 7 | sys_read |
| +7 | `mov rdi, FD` | 7 | file descriptor |
| +14 | `lea rsi, [rip+buf]` | 7 | pointer to BSS buffer (patched) |
| +21 | `mov rdx, COUNT` | 7 | max read count |
| +28 | `syscall` | 2 | |

LEA patch offset: 17. Patched at assembly time to point to BSS buffer.
Result: `rax` = bytes read, `rsi` = buffer pointer.

### Write Bytes Block (32+N or 35+N bytes)

Writes raw hex data to fd. Same structure as Print string but data comes from hex input.

#### Short variant (data ≤ 127 bytes):

| Offset | Instruction | Bytes | Description |
|--------|------------|-------|-------------|
| +0 | `mov rax, 1` | 7 | sys_write |
| +7 | `mov rdi, FD` | 7 | file descriptor |
| +14 | `lea rsi, [rip+11]` | 7 | pointer to data |
| +21 | `mov rdx, LEN` | 7 | byte count |
| +28 | `syscall` | 2 | |
| +30 | `jmp rel8 (LEN)` | 2 | skip data |
| +32 | data bytes | N | |

#### Long variant (data > 127 bytes):

Same as Print string long variant. LEA displacement = 14.

### Hex Data Block (variable)

Embeds raw hex bytes directly. No code, pure data.

Input: hex string like `01000040` or `0x0100 0040`.

### Dword LE Block (4 bytes)

Embeds a 32-bit value as 4 little-endian bytes.

```
[val&0xff] [(val>>8)&0xff] [(val>>16)&0xff] [(val>>24)&0xff]
```

### Loop (dec+jnz) (9 bytes)

Composite block: decrement register, jump back if not zero. Place at end of loop body.

```
Offset  Instruction              Bytes  Description
+0      dec REG                   3      decrement counter
+3      jnz rel32                 6      jump if not zero (patched)
```

Encoding: `48 ff [0xc8|reg] 0f 85 [rel32]`

Jump patch offset: `{offsetInBlock: 5, size: 4}` — patches bytes 5-8 of the `jnz rel32` instruction.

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
- **Read raw**: `leaPatchOffset: 17` — patches bytes 17-20 of `lea rsi, [rip+disp]`
- **LEA buf**: `leaPatchOffset: 3` — patches bytes 3-6 of `lea reg, [rip+disp]`
- **Read raw (fd←rdi)**: `leaPatchOffset: 10` — patches bytes 10-13 of `lea rsi, [rip+disp]`

### X11 Building Blocks

The following blocks were added specifically for constructing X11 protocol interactions:

### LEA buf (7 bytes)

Loads the BSS buffer address into a register using RIP-relative addressing. Requires RWX segment.

| Offset | Instruction | Bytes | Description |
|--------|------------|-------|-------------|
| +0 | `lea reg, [rip+buf]` | 7 | load buffer address (patched) |

LEA patch offset: 3. ModRM depends on register (see LEA encoding above). Essential for X11: getting the buffer address to parse reply data and construct request packets.

### Store dword (4 bytes, or 5 if base=rsp)

Stores 32-bit register value to memory at `[base+offset]`. Critical for patching X11 request packets with runtime-parsed values (e.g., root window ID).

```
89 [0x40|(src<<3)|base] [offset]     ; general case — stores lower 32 bits of src
89 [0x44|(src<<3)] 24 [offset]       ; rsp base (SIB)
```

No REX.W prefix — writes exactly 4 bytes to memory.

### Store byte immediate (4 bytes, or 5 if base=rsp)

Stores an immediate byte to memory at `[base+offset]`.

```
c6 [0x40|base] [offset] [imm8]       ; general case
c6 44 24 [offset] [imm8]             ; rsp base (SIB)
```

### Read raw (fd←rdi) (23 bytes)

Reads N raw bytes from fd in rdi into BSS buffer. The caller must set rdi to the file descriptor before this block. Requires RWX segment.

| Offset | Instruction | Bytes | Description |
|--------|------------|-------|-------------|
| +0 | `mov rax, 0` | 7 | sys_read |
| +7 | `lea rsi, [rip+buf]` | 7 | pointer to BSS buffer (patched) |
| +14 | `mov rdx, COUNT` | 7 | max read count |
| +21 | `syscall` | 2 | |

LEA patch offset: 10. Result: `rax` = bytes read, `rsi` = buffer pointer.

### Write bytes (fd←rdi) (25+N or 28+N bytes)

Writes raw hex data to fd in rdi. The caller must set rdi to the file descriptor before this block. Same structure as Write bytes but without `mov rdi, FD`.

#### Short variant (data ≤ 127 bytes):

| Offset | Instruction | Bytes | Description |
|--------|------------|-------|-------------|
| +0 | `mov rax, 1` | 7 | sys_write |
| +7 | `lea rsi, [rip+11]` | 7 | pointer to data |
| +14 | `mov rdx, LEN` | 7 | byte count |
| +21 | `syscall` | 2 | |
| +23 | `jmp rel8 (LEN)` | 2 | skip data |
| +25 | data bytes | N | |

LEA displacement = 11.

#### Long variant (data > 127 bytes):

LEA displacement = 14. Same structure as long Write bytes with 5-byte `jmp rel32`.
<p align="center">
  <img src="icon.svg" alt="slop-assembly" width="96" height="96">
</p>

<h1 align="center">slop-assembly</h1>

<p align="center">
  Block-based x86_64 ELF assembler in the browser.<br>
  No compiler. No assembler. No linker. Just blocks.
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="License"></a>
  <img src="https://img.shields.io/badge/platform-Linux%20x86__64-orange" alt="Platform">
  <img src="https://img.shields.io/badge/dependencies-zero-green" alt="Dependencies">
</p>

---

## Usage

1. Open [`blocks.html`](blocks.html) in a browser
2. Click blocks from the palette to add them to the canvas
3. Configure parameters (registers, values, strings)
4. Click **Assemble**
5. **Download** the binary or **Copy as printf** to get a shell one-liner

```bash
chmod +x program
./program
```

**Requirements:** A Linux x86_64 system to run the output. The editor itself runs anywhere.

## Blocks

**Syscalls**

| Block | Description | Size |
|-------|-------------|------|
| Exit (imm) | Exit with hardcoded code | 16B |
| Exit (rdi) | Exit with code from rdi | 9B |
| Print string | Write string to fd | 32+N |
| Syscall write | Raw `write(fd, buf, len)` | 30B |

**Register**

| Block | Description | Size |
|-------|-------------|------|
| MOV imm | Load immediate into register | 7B |
| MOV reg | Copy register to register | 3B |
| XOR zero | Zero a register | 3B |
| INC | Increment register | 3B |
| DEC | Decrement register | 3B |

**Arithmetic / Compare / Data**

| Block | Description | Size |
|-------|-------------|------|
| ADD imm | Add imm8 to register | 4B |
| SUB imm | Subtract imm8 from register | 4B |
| CMP imm | Compare register with imm8 | 4B |
| TEST zero | Test register for zero | 3B |
| String data | Embed raw string bytes | var |

## Presets

| Name | Blocks | Output |
|------|--------|--------|
| Exit(42) | `exit_imm(42)` | Exits with code 42 |
| Hello World | `write_string(1, "Hello, World!\n")` + `exit_imm(0)` | Prints text, exits 0 |
| 1+1=2 | `xor(rax)` + `inc(rax)`×2 + `mov(rdi,rax)` + `write_string(1, "2\n")` + `exit_imm(2)` | Prints "2", exits 2 |

## How It Works

Each block emits raw x86_64 machine code bytes. Blocks are concatenated after a 120-byte ELF header (64-byte ELF header + 56-byte PT_LOAD program header). **Print string** blocks use `lea rsi, [rip+N]` for RIP-relative addressing with an inline `jmp` to skip over the embedded string data. The result is a minimal, statically-linked ELF executable — no section headers, no linker, no assembler.

See [REFERENCE.md](REFERENCE.md) for the full byte-level specification.

## License

[MIT](LICENSE)
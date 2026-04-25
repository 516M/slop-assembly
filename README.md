<p align="center">
  <img src="icon.svg" alt="slop-assembly icon" width="128" height="128"><br>
  <strong>slop-assembly</strong>
</p>

<p align="center">
  Block-based GUI editor for assembling x86_64 ELF binaries from scratch.
</p>

---

**slop-assembly** lets you compose minimal Linux x86_64 executables by snapping together building blocks — no compiler, assembler, or linker required. Each block emits raw machine code bytes, and the editor handles ELF headers, RIP-relative addressing, and inline data layout for you.

The entire tool is a single HTML file with zero dependencies. Open it in any browser, drag blocks onto the canvas, tweak parameters, and download a valid executable.

## Features

- **13 block types** across 5 categories: syscalls, register ops, arithmetic, comparisons, and data
- **Real ELF generation** — produces valid x86_64 Linux executables with proper headers
- **Inline data with automatic `jmp` skip** — strings embedded directly in the instruction stream with computed jumps
- **3 built-in presets**: exit(42), Hello World, 1+1=2
- **Hex dump** with color-coded header, code, and data regions
- **Disassembly preview** showing assembly notation per block
- **Download binary** or **copy as `printf` command** for shell-script workflows
- **Zero dependencies** — runs entirely client-side in any modern browser

## Quick Start

Open `blocks.html` in a browser. Click blocks from the palette on the left to add them to the assembly canvas. Configure parameters (register names, values, strings), then click **Assemble** to generate the binary.

Verify on a Linux x86_64 system:

```bash
# Copy the printf command from the editor, or download the binary
chmod +x program
./program
```

## Block Reference

| Category | Block | Description |
|----------|-------|-------------|
| Syscall | Exit (imm) | Exit with immediate code |
| Syscall | Exit (rdi) | Exit with code from rdi register |
| Syscall | Print string | Write string to fd via `sys_write` |
| Syscall | Syscall write | Raw `write(fd, buf, len)` — rsi must be set |
| Register | MOV imm | Move immediate to register (7 bytes) |
| Register | MOV reg | Move register to register (3 bytes) |
| Register | XOR zero | Zero a register via `xor reg, reg` (3 bytes) |
| Register | INC | Increment register (3 bytes) |
| Register | DEC | Decrement register (3 bytes) |
| Arithmetic | ADD imm | Add sign-extended imm8 to register (4 bytes) |
| Arithmetic | SUB imm | Subtract sign-extended imm8 from register (4 bytes) |
| Compare | CMP imm | Compare register with imm8 (4 bytes) |
| Compare | TEST zero | Test register for zero (3 bytes) |
| Data | String data | Embed raw string bytes in the binary |

## How It Works

1. Each block generates a fixed sequence of x86_64 machine code bytes
2. **Print string** blocks use `lea rsi, [rip+N]` for RIP-relative data access, followed by a short or near jump to skip over the inline string data
3. All blocks are concatenated after a 120-byte ELF header (64-byte ELF header + 56-byte program header)
4. The entry point is always `0x400078` — the byte immediately following the headers
5. The resulting binary uses a single `PT_LOAD` segment with `PF_R|PF_X` permissions (read + execute)

The editor uses the same handcrafted-ELF techniques documented in the project's reference materials. See [REFERENCE.md](REFERENCE.md) for the full byte-level specification.

## Files

| File | Description |
|------|-------------|
| `blocks.html` | The block editor — self-contained HTML/CSS/JS |
| `icon.svg` | Project icon (grey wrench with brown spillage) |
| `REFERENCE.md` | x86_64 ELF and instruction encoding reference |
| `LICENSE` | MIT license |

## AI Disclosure

This project was built with [opencode](https://github.com/anomalyco/opencode) using the GLM-5.1 model. See [SLOP.md](SLOP.md) for details.

## License

MIT. See [LICENSE](LICENSE).
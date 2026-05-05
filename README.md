<p align="center">
  <img src="icon.svg" alt="slop-blocks-assembly" width="120" height="120">
</p>

<h1 align="center">slop-blocks-assembly</h1>

<p align="center">
  Block-based x86_64 ELF assembler — in your browser.<br>
  No compiler. No assembler. No linker. Just blocks.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-Linux%20x86__64-orange?style=for-the-badge" alt="Platform">
  <img src="https://img.shields.io/badge/dependencies-zero-green?style=for-the-badge" alt="Dependencies">
  <img src="https://img.shields.io/badge/output-ELF%20binary-blue?style=for-the-badge" alt="Output">
</p>

---

## Features

- **Visual Assembly** — Drag blocks from the palette to build programs
- **Live Hex Dump** — See your binary assemble in real-time
- **Zero Dependencies** — Pure HTML/CSS/JS, runs anywhere
- **Shell Export** — Copy as `printf` one-liner or download raw ELF

---

## Quick Start

```bash
# 1. Open blocks.html in your browser
# 2. Drag blocks onto the canvas
# 3. Click Download to get your binary
# 4. Run it

chmod +x program
./program
```

---

## Block Categories

| Category | Description |
|----------|-------------|
| **Syscalls** | Exit, read, write, socket operations |
| **Register** | MOV, XOR, INC, DEC |
| **Arithmetic** | ADD, SUB, DIV |
| **Compare** | CMP, TEST |
| **Control Flow** | JMP, conditional jumps |
| **Data** | String literals |
| **Composite** | Pre-built patterns (windows, loops) |

---

## Presets

| Name | Description |
|------|-------------|
| Hello World | Print text and exit |
| Echo Input | Read stdin, echo back |
| Stderr | Write to stderr |
| Countdown | Loop with counter |
| X11 Window | Create a black X11 window |

---

## Requirements

- **Linux x86_64** to run the output binaries
- The editor itself runs in any modern browser

---

## How It Works

Each block emits raw x86_64 machine code. Blocks are concatenated after a 120-byte ELF header (64-byte ELF header + 56-byte PT_LOAD program header).

- **Print string** uses `lea rsi, [rip+N]` for RIP-relative addressing
- **Read/Write** blocks use a 256-byte BSS buffer at the segment end
- **Jumps** use rel32 patched after block offsets are computed

The result: a minimal, statically-linked ELF executable — no section headers, no linker, no assembler.

See [REFERENCE.md](REFERENCE.md) for the full byte-level specification.
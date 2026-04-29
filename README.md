<p align="center">
  <img src="icon.svg" alt="slop-assembly" width="96" height="96">
</p>

<h1 align="center">slop-assembly</h1>

<p align="center">
  Block-based x86_64 ELF assembler in the browser.<br>
  No compiler. No assembler. No linker. Just blocks.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-Linux%20x86__64-orange" alt="Platform">
  <img src="https://img.shields.io/badge/dependencies-zero-green" alt="Dependencies">
</p>

---

## Usage

1. Open [`blocks.html`](blocks.html) in a browser
2. Click blocks from the palette to add them to the canvas
3. Configure parameters (registers, values, strings)
4. The binary is assembled automatically and shown in the hex dump
5. **Download** the binary or **Copy as printf** to get a shell one-liner

**Selection system:** Check the boxes next to blocks to select them. A toolbar appears with Copy, Cut, Paste, Delete, Select All, and Deselect All.

```bash
chmod +x program
./program
```

**Requirements:** A Linux x86_64 system to run the output. The editor itself runs anywhere.

## Blocks

**Syscalls**

| Block | Description | Size | RWX |
|-------|-------------|------|-----|
| Exit (imm) | Exit with hardcoded code | 16B | |
| Exit (rdi) | Exit with code from rdi | 9B | |
| Print string | Write string to fd | 32+N | |
| Syscall write | Raw `write(fd, buf, len)` | 30B | |
| Read string | Read from fd into BSS buffer, strip newline. Sets rbx=len, rsi=buf | 55B | yes |
| Write back | Write BSS buffer using rbx as length | 26B | yes |

**Register**

| Block | Description | Size |
|-------|-------------|------|
| MOV imm | Load immediate into register | 7B |
| MOV reg | Copy register to register | 3B |
| XOR zero | Zero a register | 3B |
| INC | Increment register | 3B |
| DEC | Decrement register | 3B |

**Arithmetic**

| Block | Description | Size |
|-------|-------------|------|
| ADD imm | Add imm8 to register | 4B |
| SUB imm | Subtract imm8 from register | 4B |
| DIV reg | `xor rdx,rdx` + `div reg`. Quotient in rax, remainder in rdx | 6B |

**Compare**

| Block | Description | Size |
|-------|-------------|------|
| CMP imm8 | Compare register with imm8 | 4B |
| CMP imm32 | Compare register with 32-bit immediate | 7B |
| TEST zero | Test register for zero | 3B |

**Control Flow**

| Block | Description | Size |
|-------|-------------|------|
| JMP to # | Unconditional jump to block number (rel32) | 5B |
| Conditional jmp | Jump to block if condition met (je, jne, jg, jge, jl, jle, jb, jbe, ja, jae) | 6B |

**Data**

| Block | Description | Size |
|-------|-------------|------|
| String data | Embed raw string bytes | var |

**Composite**

| Block | Description | Size | RWX |
|-------|-------------|------|-----|
| Create window | Socket + connect UNIX domain | 58+N | |
| X11 CreateWindow | Build/send CreateWindow request. Expects rdi=fd, root_reg=root, visual_reg=visual | 99B | yes |
| Loop (dec+jnz) | Decrement register and jump back if not zero | 9B | |

## Presets

| Name | Blocks | Output |
|------|--------|--------|
| Exit(42) | `exit_imm(42)` | Exits with code 42 |
| Hello World | `write_string(1, "Hello, World!\n")` + `exit_imm(0)` | Prints text, exits 0 |
| Multi-write | `write_string(1, "Hello, ")` + `write_string(1, "World!\n")` + `exit_imm(0)` | Two writes concatenated |
| Stderr | `write_string(2, "Error!\n")` + `exit_imm(1)` | Prints to stderr, exits 1 |
| 1+1=2 | `xor(rax)` + `inc(rax)`×2 + `mov(rdi,rax)` + `write_string(1, "2\n")` + `exit_imm(2)` | Prints "2", exits 2 |
| Arith exit(7) | `xor(rax)` + `inc(rax)` + `add(rax,6)` + `sub(rax,1)` + `mov(rdi,rax)` + `exit_reg()` | Exits with code 6 (0+1+6-1) |
| 42/6 exit(7) | `mov(rax,42)` + `mov(rbx,6)` + `div(rbx)` + `mov(rdi,rax)` + `exit_reg()` | Exits with code 7 (42/6) |
| Echo Input | `write_string("Type something: ")` + `read_string(fd=0)` + `write_back(fd=1)` + `exit_imm(0)` | Reads stdin, echoes back |
| Echo + newline | `write_string("Input: ")` + `read_string(fd=0)` + `write_back(fd=1)` + `write_string(1, "\n")` + `exit_imm(0)` | Echo with trailing newline |
| Countdown | `mov(rbx,3)` + loop: `write_string(1, "!\n")` + `sub(rbx,1)` + `cmp(rbx,0)` + `jne(loop)` + `exit(0)` | Prints "!" 3 times |
| CMP skip | `mov(rax,100)` + `cmp(rax,100)` + `je(exit_eq)` + `write_string(1, "ne\n")` + `exit(1)` + `exit_eq: write_string(1, "eq\n")` + `exit(0)` | Prints "eq" (100==100) |
| X11 Window | `create_window(...)` + `write_bytes_dyn` + `read_raw_dyn` + `load_dword`×2 + `x11_create_window(...)` + `write_bytes_dyn` + event loop + `exit(0)` | Creates black X11 window, waits for keypress |

## X11 Window Preset

The **X11 Window** preset creates a 400×300 black window that stays open until you press any key.

### Requirements

- **Linux x86_64** system
- **X11 server** running (check `echo $DISPLAY`)
- If no X server is running, install and start one:
  ```bash
  # Debian/Ubuntu
  sudo apt-get install xvfb
  Xvfb :99 -screen 0 640x480x24 &
  export DISPLAY=:99
  
  # Or use an existing X session (check `echo $DISPLAY`)
  ```

### How it works

1. **Connects** to `/tmp/.X11-unix/X0` (or your `$DISPLAY`)
2. **Handshake** — sends X11 setup request, reads server reply
3. **Extracts** root window ID and visual ID from reply
4. **Creates** window with black background (`bg_pixel=0`)
5. **Maps** window (makes it visible)
6. **Event loop** — blocks waiting for X11 events, exits on KeyPress

### Troubleshooting

- **"Broken pipe" or immediate exit**: No X server running. Start Xvfb or run from a graphical session.
- **"Connection refused"**: Wrong display socket. Check `ls /tmp/.X11-unix/` and edit the `create_window` block path.
- **"Protocol version mismatch"**: The X server rejected the version. Some X11 servers may require specific authentication or version negotiation.
- **"Window doesn't appear"**: The window manager might not handle it. Try running with a simple WM or Xvfb.
- **SIGPIPE errors**: X server closed the connection. This can happen if the window creation request is malformed or the server rejects the request. Check the window_id, root window, and visual ID values.

### X11 Protocol Notes

The X11 protocol uses little-endian byte order by default ('l' = 0x6c). Key opcodes:
- CreateWindow: opcode 1
- MapWindow: opcode 8

Window IDs and resource IDs are CARD32 values stored in little-endian order.

### Testing

Use the included test scripts to verify your setup:

```bash
# Test X11 protocol implementation
./test_x11_preset.sh

# Test your generated binary
./test_x11_window.sh ./program
```

### Verified Protocol Offsets

Tested with Xvfb and typical Xorg setups. X11 Setup Reply structure:
- **8-byte header** + **32-byte base setup** + **screen info**

| Field | Offset from buffer | Description |
|-------|-------------------|-------------|
| Root window | 40 (32+8) | First screen's root window ID |
| Default colormap | 44 (32+12) | Default colormap ID |
| White pixel | 48 (32+16) | White pixel value |
| Black pixel | 52 (32+20) | Black pixel value |
| Root depth | 72 (32+40) | Bits per plane |
| Root visual | 76 (32+44) | Default visual ID |

Note: Offsets 40 and 88 are from the **buffer start**, not from the reply start. The load_dword instructions use these offsets directly on the rsi buffer pointer.

## How It Works

Each block emits raw x86_64 machine code bytes. Blocks are concatenated after a 120-byte ELF header (64-byte ELF header + 56-byte PT_LOAD program header). **Print string** blocks use `lea rsi, [rip+N]` for RIP-relative addressing with an inline `jmp` to skip over the embedded string data. **Read string** and **Write back** blocks use RIP-relative LEA patched at assembly time to point at a 256-byte BSS buffer at the end of the segment. **Jump** blocks use rel32 patched after all block offsets are computed. The result is a minimal, statically-linked ELF executable — no section headers, no linker, no assembler.

See [REFERENCE.md](REFERENCE.md) for the full byte-level specification.
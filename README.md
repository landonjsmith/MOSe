# MOSe

**Pronounced "Mossy"**

A cycle-accurate 6502 and 65C02 CPU emulator written in JavaScript.

Originally developed as the CPU core for the [HoneyCrisp Emulator](https://github.com/landonjsmith/honeycrisp),
MOSe is now available for general-purpose use in building 6502-based system emulators.

MOSe 2.0 emulates four processors:

| Variant    | Processor                    | Used in                                    |
|------------|------------------------------|--------------------------------------------|
| `'6502'`   | NMOS 6502 (default)          | Apple-1, Apple ][, ][ Plus, NES, C64, Atari |
| `'65c02'`  | CMOS 65C02 (GTE/NCR/Synertek) | Enhanced Apple //e, Apple //c              |
| `'r65c02'` | Rockwell R65C02              | Many single-board and embedded designs     |
| `'w65c02'` | WDC W65C02S                  | Modern 65C02 builds, homebrew computers    |

## Quick Start

```javascript
// Create a CPU instance with 64KB RAM (default)
const cpu = new mose(64);

// Load some code
cpu.write(0x0600, 0xA9); // LDA #$42
cpu.write(0x0601, 0x42);

// Set program counter and execute
cpu.PC = 0x0600;
cpu.step();              // returns 2 (cycles)

console.log(cpu.A);      // 0x42
```

To emulate a 65C02 instead:

```javascript
const cpu = new mose({ ram: 64, variant: '65c02' });
```

## API Reference

### Constructor

```javascript
const cpu = new mose(ramSizeKB = 64)
const cpu = new mose({ ram, variant, read, write, magic })
```

Creates a new CPU instance. Passing a number works exactly as in MOSe 1.x and creates an NMOS 6502 with that much RAM.

| Option    | Description                                                                 |
|-----------|-----------------------------------------------------------------------------|
| `ram`     | RAM size in kilobytes: 4, 8, 16, 32, 48 or 64 (default: 64)                 |
| `variant` | `'6502'`, `'65c02'`, `'r65c02'` or `'w65c02'` (default: `'6502'`)           |
| `read`    | Optional `(addr) => byte` function for your own memory map                  |
| `write`   | Optional `(addr, value) => void` function for your own memory map           |
| `magic`   | The constant used by the unstable NMOS opcodes XAA and LXA (default: `$EE`) |

```javascript
const cpu = new mose(16);                                   // 16KB NMOS 6502
const cpu = new mose({ ram: 48, variant: '65c02' });        // 48KB 65C02
const cpu = new mose({ variant: 'w65c02', read, write });   // WDC 65C02 on your own bus
```

### Methods

#### Execution

- `step()` - Execute one instruction, returns cycles taken
- `runCycles(target)` - Execute instructions for at least `target` cycles, returns cycles run
- `reset()` - Reset the CPU, load PC from the reset vector ($FFFC-$FFFD)
- `powerOn()` - Clear the registers and reset, as at power-up (S ends at $FD)
- `triggerBreak()` - Stop a `runCycles()` loop after the current instruction
- `setVariant(name)` - Switch processor at any time

#### Interrupts

- `triggerNMI()` - Trigger a Non-Maskable Interrupt (processed on next step)
- `irq(asserted)` - Raise or release the IRQ line
- `setIRQ(source, asserted)` - Shared IRQ line: each device (0-31) holds its own request

#### Memory Access

- `read(addr)` - Read byte from memory address
- `write(addr, value)` - Write byte to memory address
- `load(addr, bytes)` - Copy an array of bytes into memory

#### Stack Operations

- `push(value)` - Push byte onto stack
- `pop()` - Pop byte from stack

#### Status Register

- `getStatus()` / `P` - Get status register as byte
- `setStatus(value)` / `P = value` - Set status register from byte
- `setZN(value)` - Set Zero and Negative flags based on value

#### Save States

- `getState()` - Returns the registers, cycle count, variant and halt state as an object
- `setState(state)` - Restores a state returned by `getState()`

#### Disassembly

- `disassemble(pc)` - Disassemble the instruction at `pc` using the current variant
- `mose.disassemble(peek, pc, variant)` - Disassemble from any memory source

```javascript
const line = cpu.disassemble(0x0300);
console.log(line.text);   // "LDA ($06)"
// also: line.bytes ("B2 06"), line.len, line.mnemonic, line.operand, line.target
```

### Registers

Direct access to CPU registers:

- `A` - Accumulator
- `X` - X register
- `Y` - Y register
- `PC` - Program Counter
- `S` - Stack Pointer

### Status Flags

- `C` - Carry flag
- `Z` - Zero flag
- `I` - Interrupt Disable flag
- `D` - Decimal Mode flag
- `B` - Break flag
- `V` - Overflow flag
- `N` - Negative flag

### Execution State

- `cycles` - Cycles taken by last instruction
- `totalCycles` - Total cycles executed
- `opcode` - Last executed opcode
- `variant` - Current processor variant
- `ramSize` - Configured RAM size in KB
- `jammed` - NMOS only: a JAM opcode has halted the CPU until reset
- `waiting` - W65C02S only: WAI is waiting for an interrupt
- `stopped` - W65C02S only: STP has halted the CPU until reset

### Hooks

- `onCycles(cycles)` - Called after every `step()` with the cycles it took
- `onJam(opcode, address)` - Called when a JAM opcode halts an NMOS 6502

### Configuration

- `emulateIndirectJMPBug` - Enable/disable the 6502 JMP ($xxFF) hardware bug (default: true on the 6502, false on the 65C02 family)

## Example: Running a Simple Program

```javascript
const cpu = new mose(64);

// Load a program that adds two numbers
cpu.load(0x0600, [
  0xA9, 0x05,           // LDA #$05
  0x69, 0x03,           // ADC #$03
  0x8D, 0x00, 0x02,     // STA $0200
  0x00                  // BRK
]);

// Set reset vector to point to the program
cpu.write(0xFFFC, 0x00);
cpu.write(0xFFFD, 0x06);

// Power on and run until BRK
cpu.powerOn();
do {
  cpu.step();
} while (cpu.opcode !== 0x00);

console.log(`Result: ${cpu.read(0x0200)}`);      // 8
console.log(`Total cycles: ${cpu.totalCycles}`); // 22
```

## Example: Using Decimal Mode

```javascript
const cpu = new mose(64);

cpu.load(0x0600, [
  0xF8,                 // SED       ; Set decimal mode
  0xA9, 0x09,           // LDA #$09  ; Load 9 (BCD)
  0x69, 0x01,           // ADC #$01  ; Add 1 (BCD)
  0x8D, 0x00, 0x02,     // STA $0200 ; Store result
  0xD8,                 // CLD       ; Clear decimal mode
  0x00                  // BRK
]);
cpu.write(0xFFFC, 0x00);
cpu.write(0xFFFD, 0x06);

cpu.powerOn();
do {
  cpu.step();
} while (cpu.opcode !== 0x00);

console.log(`BCD Result: ${cpu.read(0x0200).toString(16)}`); // 10
```

Decimal mode matches each processor: the NMOS 6502 sets N, V and Z from the binary result, while the 65C02
family sets them from the decimal result and takes one extra cycle.

## Example: Handling NMI

```javascript
const cpu = new mose(64);

// NMI handler at $8000
cpu.load(0x8000, [
  0xA9, 0xFF,           // LDA #$FF
  0x8D, 0x00, 0x02,     // STA $0200
  0x40                  // RTI
]);
cpu.write(0xFFFA, 0x00);
cpu.write(0xFFFB, 0x80);

// Main program
cpu.load(0x0600, [
  0xA9, 0x00,           // LDA #$00
  0x8D, 0x00, 0x02,     // STA $0200
  0xEA,                 // NOP
  0xEA,                 // NOP
  0x00                  // BRK
]);
cpu.write(0xFFFC, 0x00);
cpu.write(0xFFFD, 0x06);

cpu.powerOn();
cpu.step(); // LDA
cpu.step(); // STA

cpu.triggerNMI();
cpu.step(); // NMI entry (7 cycles), PC = $8000
cpu.step(); // LDA #$FF
cpu.step(); // STA $0200

console.log(`Result: ${cpu.read(0x0200).toString(16)}`); // ff (set by NMI handler)
```

## Example: 65C02 Instructions

```javascript
const cpu = new mose({ variant: '65c02' });

cpu.load(0x0600, [
  0xA9, 0x81,           // LDA #$81
  0x8D, 0x00, 0x02,     // STA $0200
  0x9C, 0x01, 0x02,     // STZ $0201   ; 65C02: store zero
  0xDA,                 // PHX         ; 65C02: push X
  0xFA,                 // PLX         ; 65C02: pull X
  0x80, 0xFE            // BRA *       ; 65C02: branch always
]);
cpu.PC = 0x0600;
```

The Rockwell and WDC variants add `RMB`, `SMB`, `BBR` and `BBS`, and the WDC variant adds `WAI` and `STP`.

## Building System Emulators

MOSe is designed as an emulation core.
It handles CPU operations, but you'll need to add system-specific hardware to create a complete emulator.

**Examples of systems you can build:**

- **Apple-1** - Proven with [HoneyCrisp Emulator](https://github.com/landonjsmith/honeycrisp) (add 6820 PIA, terminal I/O)
- **Apple II** - Add video, keyboard, and disk I/O (use `'65c02'` for the enhanced //e)
- **NES** - Add PPU, APU, and memory mappers
- **Commodore 64** - Add VIC-II, SID, and CIA chips
- **Atari 2600** - Add TIA and RIOT chips

Every bus access in MOSe takes exactly one cycle and happens at the same point as on the real processor,
including the dummy reads and writes. Memory-mapped hardware that reacts to reads, such as the Apple II's soft
switches or the C64's CIA registers, therefore sees the same sequence of accesses as it would on real hardware.

### Memory-Mapped I/O Example

```javascript
class MySystem {
  constructor() {
    this.ram = new Uint8Array(65536);
    this.ioPort = 0x00;

    this.cpu = new mose({
      read: (addr) => {
        if (addr === 0xD000) return this.ioPort;   // I/O port
        return this.ram[addr];
      },
      write: (addr, val) => {
        if (addr === 0xD000) {
          this.ioPort = val;
          console.log(`I/O Port: ${val}`);
          return;
        }
        this.ram[addr] = val;
      }
    });
  }
}
```

Replacing `cpu.read` and `cpu.write` after construction, as in MOSe 1.x, also still works.

## Features

### Complete Instruction Sets

- **6502:** All 151 official opcodes, and all 105 undocumented opcodes: LAX, SAX, DCP, ISC, SLO, RLA, SRE, RRA, ANC, ALR, ARR, AXS, XAA, LXA, LAS, TAS, SHA, SHX, SHY, the NOP variants and JAM
- **65C02:** BRA, STZ, TSB, TRB, PHX, PHY, PLX, PLY, INC A, DEC A, BIT #imm/zp,X/abs,X, JMP (abs,X), and the (zp) addressing mode; every undefined opcode is a NOP of the correct size and timing
- **R65C02 / W65C02S:** RMB0-7, SMB0-7, BBR0-7, BBS0-7
- **W65C02S:** WAI and STP

### Accuracy Features

- Cycle-exact timing: every bus cycle, including dummy reads and writes, at the right address
- Decimal mode (BCD) arithmetic with the correct flags for each processor
- NMI, shared level-sensitive IRQ, and RESET with their real cycle sequences
- JMP ($xxFF) hardware bug on the 6502, fixed on the 65C02
- Read-modify-write double writes on the 6502, and the 65C02's re-read instead
- JAM, WAI and STP halt states

### Testing & Validation

MOSe 2.0 passes:

- **Tom Harte's SingleStepTests** (10,000 tests per opcode, checking registers, memory and every bus cycle):
  - 6502: all 256 opcodes; the 12 JAM opcodes match in registers and memory (on real hardware they read the bus forever, so their cycle traces cannot be compared)
  - Synertek 65C02, Rockwell R65C02 and WDC W65C02S: every opcode in each set
- **Klaus Dormann's functional tests:**
  - 6502 functional test: all four variants
  - 65C02 extended opcodes test: Rockwell and WDC variants

The test runners are in the `tests` folder:

```bash
node tests/smoke.js                                          # quick self-test
node tests/dormann.js 6502 6502_functional_test.bin 3469     # Klaus Dormann's test
node tests/harte.js 65c02 path/to/65x02/synertek65c02/v1     # Tom Harte's tests
```

## Upgrading from MOSe 1.x

- `new mose(ramSizeKB)` works unchanged and gives an NMOS 6502.
- `instructionMap` and `cycleTable` have been removed; timing now comes from the bus cycles themselves.
- `runTest()`, `runTestSuite()` and `runFunctionalTest()` have moved out of the core into the scripts in `tests`.
- `reset()` now follows the real sequence: S decreases by 3 and the CPU takes 7 cycles. Use `powerOn()` for a cold start.
- On the 65C02 family, BRK, IRQ, NMI and RESET clear the decimal flag.

## Installation

```bash
# Clone the repository
git clone https://github.com/landonjsmith/MOSe.git

# Or download the latest release
# https://github.com/landonjsmith/MOSe/releases
```

## Compatibility

- **Browsers** - Works in all modern browsers (ES6+)
- **Node.js** - Compatible with Node.js 12+ (CommonJS export included)
- **Bundlers** - Works with Webpack, Rollup, Vite, etc.

## License

MIT License - See [LICENSE](LICENSE) file for details

## Credits

Developed by Landon J. Smith

Special thanks to Klaus Dormann for the 6502 and 65C02 functional test suites, and to Tom Harte for the
SingleStepTests.

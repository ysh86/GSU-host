# GSU-host v1.4.1

Pico (RP2040) firmware that drives a real Super FX cartridge as a
stand-alone processor. The Pico plays the S-CPU: it loads a program into the
cart RAM, starts the GSU and serves its system calls (exit, read, write, fstat)
over USB serial. The sister project for the SA-1 is
[SA-1-host](https://github.com/ysh86/SA-1-host).

**Status:** runs on a GSU-1 cart (board 1CA6B-01) and on a MARIO chip (MC1) cart
(1C0N). On a GSU-2 cart (1CB5B-01) the diagnostic build passes; the monitor has
not been run there. `CHANGELOG.md` lists the changes per version.

**Licence.** MIT (`LICENSE`).

## Build

    export PICO_SDK_PATH=/path/to/pico-sdk
    mkdir build && cd build && cmake .. && make
    # copy gsu_host.uf2 to the Pico in BOOTSEL mode

Options, for example `cmake -DCMAKE_C_FLAGS=-DGSU_DIAG=1 ..`:

| Option | Effect |
|--------|--------|
| `-DGSU_DIAG=1` | diagnostic build (see "Diagnostics"); use it first on new wiring |
| `-DGSU_MEASURE=1` | times the bus and 1000000 nop system calls (`-DMEASURE_COUNT=n`), prints the result and halts |
| `-DGSU_WATCHDOG_MS=500` | prints `TIMEOUT` every 500 ms while the GSU runs (off by default: the text would end up in the program's output) |

The clock and the multiplier speed are set at run time (`c`, `m`, see "Monitor").

## MARIO chip (MC1, VCR=01)

The firmware detects the MC1 from VCR=01. Programs for it must follow these rules:

- **Use 10.7 MHz** (`c 0`, the default). At 21.4 MHz longer programs run away.
- **Put at least two instructions between a RAM write (STB, STW) and STOP.** With
  none or one the chip hangs.
- **Do not write R14.** A program that did ran old code after its first system
  call. Use R12, R13 or RAM.
- **Avoid loops that mix multiplies with other instructions.** Some of them hang
  the chip (16 x `MULT ; NOP`, for example); runs of identical multiplies are fine.
- Code that the host writes into the cache only works inside the 16-byte block
  that ran last. The loader takes care of this: programs run from cart RAM.

The 1C0N board also needs an external clock, see "Wiring". The GSU-1 has none of
these limits.

## Wiring (5 V cart <-> 3.3 V Pico: level shifters required)

**Boards and chips** (three inspected carts)

| Cart | PCB | Chip | External clock | A23 (pin 48) | /ROMSEL (pin 49) |
|------|-----|------|----------------|--------------|------------------|
| Star Fox (JP) | 1C0N | MARIO chip 1 (MC1, VCR=01) | needed (on SYSTEM CLK, pin 1) | not connected | connected |
| Wild Trax (JP) | 1CA6B-01 | GSU-1A (VCR=04) | not needed | not connected | not connected |
| Yoshi's Island (JP) | 1CB5B-01 | GSU-2 (VCR=04) | not needed | connected | not connected |

The GSU-1A is called GSU-1 elsewhere in this README. One wiring serves all three boards.

**Pin map.** The cartridge's 62-pin edge connector. Pins 01-31 are on the front of the cartridge and
32-62 on the back; the two pins in one row face each other. **GPn** is a Pico pin, through a level shifter;
**Low (GND)** is wired to ground; **open** is not connected.

| Front | Signal | Connection | | Back | Signal | Connection |
|---|---|---|---|---|---|---|
| 01 | SYSTEM CLK | open (1C0N: 21.477 MHz clock) | | 32 | /WRAMSEL | open |
| 02 | EXPAND | open | | 33 | REFRESH | open |
| 03 | PA6 | open | | 34 | PA7 | open |
| 04 | /PRD | open | | 35 | /PWR | open |
| 05 | GND | GND | | 36 | GND | GND |
| 06 | A11 | **GP22** | | 37 | A12 | **GP23** |
| 07 | A10 | **GP21** | | 38 | A13 | **GP24** |
| 08 | A9 | **GP9** | | 39 | A14 | **GP25** |
| 09 | A8 | **GP8** | | 40 | A15 | **GP28** |
| 10 | A7 | **GP7** | | 41 | A16 | Low (GND) |
| 11 | A6 | **GP6** | | 42 | A17 | Low (GND) |
| 12 | A5 | **GP5** | | 43 | A18 | Low (GND) |
| 13 | A4 | **GP4** | | 44 | A19 | Low (GND) |
| 14 | A3 | **GP3** | | 45 | A20 | **GP26** |
| 15 | A2 | **GP2** | | 46 | A21 | **GP26** |
| 16 | A1 | **GP1** | | 47 | A22 | **GP26** |
| 17 | A0 | **GP0** | | 48 | A23 | Low (GND) |
| 18 | /IRQ | open | | 49 | /ROMSEL | **GP27** |
| 19 | D0 | **GP10** | | 50 | D4 | **GP14** |
| 20 | D1 | **GP11** | | 51 | D5 | **GP15** |
| 21 | D2 | **GP12** | | 52 | D6 | **GP16** |
| 22 | D3 | **GP13** | | 53 | D7 | **GP17** |
| 23 | /RD | **GP18** | | 54 | /WR | **GP19** |
| 24 | CIC data 1 | open | | 55 | CIC data 2 | open |
| 25 | CIC reset | open | | 56 | CIC CLK | open |
| 26 | /RESET | **GP20** | | 57 | PHI2 | open |
| 27 | +5 V | +5 V | | 58 | +5 V | +5 V |
| 28 | PA0 | open | | 59 | PA1 | open |
| 29 | PA2 | open | | 60 | PA3 | open |
| 30 | PA4 | open | | 61 | PA5 | open |
| 31 | Audio L | open | | 62 | Audio R | open |

Notes:

- GND (05, 36) is shared with the Pico. +5 V (27, 58) is the cart's supply.
- 1C0N only: pin 01 needs a 21.477 MHz oscillator module (5 V). The other boards have the oscillator on the
  cart. The Pico makes no clock.
- GP26 drives three pins, A20, A21 and A22, joined.
- GP26, GP27 and GP28 are only used by the monitor's bank $70 dump (see "Monitor"). Without it they can be
  wired to fixed levels instead: A20-A22 and A15 Low, /ROMSEL High.

## Startup text, then binary

After reset the firmware prints a line such as

    GSU host v1.4.1: VCR=01 SFR=0000 CLK=10.7MHz MODE=loader

with the version register, the status flags, the clock the host selects
(`CLK` is the value the firmware writes to CLSR; CLSR cannot be read back) and
the build mode (`loader`, `measure` or `diag`).

In the default (`loader`) build the firmware then enters the monitor
(`mon> `) and does not start the GSU. Type `l` (or send `l\r`) to load the
loader; it prints `READY\r\n`. `i` prints the banner line again, so a PC app
that connects after the reset can still read the clock. The measure build has
no monitor at start: it starts the GSU and prints `READY\r\n` right away.

Everything after `READY\r\n` is the raw byte stream of the GSU program's
read/write syscalls. A PC app should read lines until `READY`.

## RAM loader (default)

The loader starts in two stages, the same on every chip. The firmware puts a
15-byte stage-1 program (`boot_prog`, one cache line) in the GSU instruction
cache, presets R1, R2, R4, R8, and starts it. Stage 1 reads the first
`sizeof loader_prog` (80) read syscalls, which the firmware serves from its own
copy of the loader, stores them in cart RAM at $0000-$004F with STB and
LJMPs to $70:0000. The 65-byte loader then runs from RAM (the cache fills from
RAM on misses). Send, little endian, after `READY`:

| Bytes   | Meaning |
|---------|---------|
| 2       | load address in cart RAM (RAM bank 0 = $70) |
| 2       | entry address (jumped to after loading) |
| 2       | payload length, at least 1 |
| len     | payload |

The loader reads each byte with the read syscall, stores it with STB, then
runs LJMP to bank $70 at the entry address. The loaded program keeps using
the same syscalls through STOP. Notes:

- **Convention: load and enter at $0200.** Use $0050-$01FF as scratch RAM
  for variables: `LMS Rn,(yy)` and `SMS (yy),Rn` reach $0000-$01FE with 2-byte
  instructions (address = yy x 2), so yy = $28 and up. Its contents at start
  are undefined (the previous run's data), so write a variable before reading
  it. **Never write $0000-$004F:** that is where the loader stays, and on the
  MC1 `l` after a program has run restarts the loader from there (see below).
  $0200 is also above the loader, so one binary runs on every chip.
- **Start the program with `CACHE` (`$02`).** The loader jumps with LJMP from
  $004E, which leaves CBR=$0040; without `CACHE` only $0200-$023F of the program is
  cached and everything after it runs at ROM/RAM speed (about 3 cycles per
  byte). `CACHE` makes the window $0200-$03FF (see "Multiplier speed").
- Assemble the payload for the address you load it at. Load and entry
  addresses are independent, so data can sit below the code.
- On the MC1, `l` after a program has run (from the monitor after an exit) does
  not run stage 1 again: the MC1 keeps the cache window and cache lines of the
  program that ran and ignores host writes to them. The firmware starts the
  loader that is still in RAM at $0000 directly, with PBR=$70. This only works
  if the program left $0000-$004F alone; otherwise reset the board. The GSU-1 and
  GSU-2 run stage 1 again every time.
- The loader itself sits in cart RAM at $0000-$004F while it runs, so load
  the program at $0050 or above (by the convention above, $0200). Loading
  over $0000-$004F overwrites the running loader.
- Length is limited by the cart's RAM size (commonly 32 KB or 64 KB), and
  the loader does not check it.
- Speed: roughly 60 KB/s (calculated from the measured bus times).
- The loader assumes RAMBR = 0 (bank $70) after reset and that SCMR gives
  the GSU the RAM (RAN/RON), which the firmware sets.

## System calls

The GSU program sets R3 (low byte) to the op and executes STOP. The host
sees GO cleared, services the call, and resumes by rewriting R15. The numbers
follow Unix (exit 1, read 3, write 4, fstat 28, times 43; i386 numbering) where there is a
counterpart.

| R3 | Name   | R0 low byte                                              |
|----|--------|----------------------------------------------------------|
| 0  | nop    | unchanged (host does nothing; used by the measurement build) |
| 1  | exit   | control returns to the Pico: it prints `EXIT R15=xxxx` and enters the monitor |
| 3  | read   | out: next byte from USB serial (blocks until available)  |
| 4  | write  | in: byte sent to USB serial                              |
| 28 | fstat  | out: bit0 = RDRF (RX byte available), bit1 = TDRE (TX can accept a byte) |
| 43 | times  | reserved, not implemented (`BAD OP 2B`)                   |

An unknown number prints `BAD OP xx R15=xxxx` and enters the monitor (`r` shows
the registers; `g` and `t` are refused, `l` loads a program).

Always put a NOP (`$01`) after STOP: it is a dummy that resume normally skips, but
it may be executed (see "STOP behaviour"). One system call takes about 12 us (nop)
to 16 us (read).

The status bits follow the low two bits of a 6850 ACIA status register.
Bits 7..2 are returned as 0. TDRE is "USB connected and the CDC write FIFO
has room" (set USE_TUD_TX_STATUS to 0 to use "USB connected" only).
The read and fstat results are written to R0 as a zero-extended 16-bit value
(the high byte is cleared); the write syscall uses only the low byte of R0.

Resume rewrites R15 with the value it already holds (low byte, then high
byte; the high-byte write sets GO). This works for code at any address.

## Monitor (exit syscall) and RAM window

The monitor is also the first thing the default build shows after reset (`d`, `r`
and `i` work, `g` does not until a program has run; `l` starts the loader).

A GSU program that runs `IBT R3,#1; STOP` (syscall 1, exit) stops and hands
control to the Pico. The firmware prints `\r\nEXIT R15=xxxx\r\n` (R15 as left by
STOP, i.e. the STOP address + 2), then a `mon> ` prompt. From here the stream
is text again: a PC app has to treat the `EXIT` line as the end of the binary
stream (it cannot be told apart from program data, so for programs that use
exit, send a marker of your own just before it if you need to be sure).
Numbers are hex. `d` prints 16 bytes per row, rows aligned to 16, and leaves
blank the bytes outside the requested range. An `eaddr` past the end of the
readable range (see `d`) is cut off there.

| Command | Action |
|---------|--------|
| `d` | dump 256 bytes of cart RAM after the last dump (the first time from 0000) |
| `d saddr` | dump 256 bytes from `saddr` |
| `d saddr,eaddr` | dump `saddr` <= a <= `eaddr` (inclusive); addresses 0000-1FFF through the $6000 window, 0000-FFFF through bank $70 (see `b`) |
| `b` / `b 0` / `b 1` | how `d` reads the RAM: `b` = auto (bank $70 on the MC1, the $6000 window on the others; the default), `b 0` = $6000 window (8 KB), `b 1` = bank $70 (64 KB, needs GP26-GP28 wired, see below) |
| `r` | R0-R15, SFR, PBR, CBR (PBR and CBR read as `n/a` on the MC1, where they are not readable) |
| `g` | resume the GSU after the exit, as if it were any other syscall (not possible before the first `l`) |
| `t` | like `g`, and at the next exit also print the elapsed time: `time 12.345 ms (GSU run 12.100 ms, 34 syscalls)`: wall time from the resume to the exit (it includes waiting for USB in read and write syscalls), the time the GSU itself ran, and the number of syscalls. To time only the program, let it exit once at its start, load, then `t` to the final exit (the loading time is not counted). `l` does not start a timer |
| `l` | load: boot the loader (prints `READY`, then send a program); also reloads after an exit |
| `c 0` / `c 1` | GSU clock 10.7 MHz (default) / 21.4 MHz; applied at the next `l`, or at `g` after an exit if it changed (CFGR/CLSR are written only when the value changed); refused while `m 1` is set |
| `m 0` / `m 1` | multiplier standard (default) / high speed (CFGR.MS0); applied at the next `l` or `g` (same rule); refused while the clock is 21.4 MHz |
| `i` | print the banner line again (VCR, SFR, current CLK, MODE, MS0) |
| `?` | help |

The settings are not saved: after a reset the defaults (10.7 MHz, standard
multiplier) are back, so type `c` and `m` again before `l` if you want something
else. A warning is printed for `c 1` on the MC1, which runs away at 21.4 MHz in
longer programs.

How `d` reads the cart RAM (only while the GSU is stopped, with SCMR.RAN=0):

- **The $6000 window** (`b 0`): $6000-$7FFF in bank $00 (A13=A14=1) shows the
  first 8 KB. It works on the GSU-1 and GSU-2; the MC1 shows no RAM there.
- **Bank $70** (`b 1`, the default on the MC1): A20-A22 High (GP26), /ROMSEL Low
  (GP27), A15 from GP28, so offsets 0000-FFFF (64 KB) are reachable; a smaller RAM
  is mirrored. The three pins are switched only while `d` reads. Confirmed on the
  MC1 and the GSU-1. On a board without these wires the dump does not show the RAM
  (without GP28 only the lower 32 KB are distinct).

Quick check after loading a program: call exit, then `d 0,4F` should show the
loader's bytes (`A3 03 00 01 11 B0 9E A3 ...`) at the start of RAM. A minimal program for this
is `IBT R3,#1; STOP; NOP; BRA` back (7 bytes at $0200, so every `g` returns to the
monitor): type `l`, wait for `READY`, send `00 02 00 02 07 00 A3 01 00 01 05 FA 01`, then use `d`.

## Host register rules (from fullsnes, GSU-n chapter)

- **R0-R15 writes are latched.** A write to the even address (LSB) only sets
  LATCH; the write to the odd address (MSB) applies LSB=LATCH and MSB=data. A
  register changes only on its MSB write, so always write LSB first, then MSB.
  The firmware does this in `gsu_reg16_write()`.
- **A write to R15's MSB (301Fh) sets GO** and starts the GSU.
- **While GO=1, only SFR, SCMR and VCR may be accessed.** SFR can be read and
  written while running. The firmware only polls SFR while the GSU runs (and
  the monitor only reads RAM while it is stopped).
- **Loading the cache:** write SFR=0000h (GO=0) first; that forces CBR=0 and
  marks every line empty. Then write the code in 16-byte lines; writing a
  line's last byte marks it valid. CBR is read-only for the host.

## STOP behaviour (from fullsnes, GSU-n chapter)

- STOP sets SFR.GO=0 and SFR.IRQ=1 (even with IRQ masked in CFGR) and leaves
  R15 = STOP address + 2. There is no delay slot: the byte after STOP is
  prefetched but not executed, so it is a dummy and resume skips it.
  On the MC1, R15 was seen as STOP + 1 when the STOP is at an even address, and
  then resume may execute that byte: always put a NOP ($01) there.
- Branches and jumps do have a delay slot: the byte after them executes
  before control moves to the target (the loader's LJMP is followed by NOP).
- STOP does not empty the code cache. The cache is cleared by CACHE, LJMP,
  or a host write of GO=0 to SFR (which also sets CBR=0). The firmware never
  writes SFR with GO=0 after loading the program.
- On the MC1 a STOP right after a RAM write can hang (see "MARIO chip"). The GSU-1
  is not affected.

## Echo demo

A 21-byte program for the loader (load and entry `$0200`): it waits until
RDRF is set (fstat syscall), reads a byte, adds 1, and writes it back, so
each character you type returns as character + 1. Type `l`, wait for `READY`,
then send the stream `00 02 00 02 15 00` + the bytes below. Typing `123`
returns `234`. Bytes, `$0200`:
`A3 1C 00 01 3E 71 09 F8 01 A3 03 00 01 D0 A3 04 00 01 05 EC 01`.

## Diagnostics (`-DGSU_DIAG=1`)

Build with `cmake -DCMAKE_C_FLAGS=-DGSU_DIAG=1 ..`. It takes precedence over
the other modes. After reset it prints PASS/FAIL lines over USB serial, then
waits for a key to run again:

1. VCR, SFR, CBR readout.
2. SFR flag bits (1-4) write/readback, then R0-R13 write/readback patterns, one unique value per register (address
   lines), and the latched-write rule.
3. Cache write/readback, $3100-$32FF (a mismatch alone does not prove a fault
   if the cache is not host-readable; test 4 decides).
4. Start test: `IBT R1,#5A; STOP; IBT R2,#77; STOP`, run once with the normal
   CFGR/CLSR and once with both 0, checking GO, R1, R2, R15 and the resume.
   These short tests pass at any clock speed.
5. Clock check: times a 65535-iteration cache loop with CLSR=00 and CLSR=01
   and prints the ratio (about 2.0 if the 21 MHz mode works, about 1.0 if
   the chip ignores CLSR). CLSR is write-only, so timing is the only check.
6. Cache line tests: small programs run from line 1 only, from line 31, across
   the line 0/1 boundary, and with a STOP at the start of a line followed by a
   resume mid-line. The MC1 fails most of these.
7. Last-block test (the MC1's cache behaviour, see "MARIO chip").
8. Cart RAM window ($6000-$7FFF, A10-A14): what the GSU stores must be readable
   through the window, what the host writes must read back and reach the GSU. In 8.1
   a `*` marks a floating bus. Aliased blocks in 8.3 point at a stuck or swapped
   A10-A12 wire. The GSU-1 and GSU-2 pass; the MC1 fails 8.2-8.5 because its RAM is
   not in this window.

Reading the result: step 2 failing points at the bus (level shifter direction,
data lines, /WR timing); step 2 passing but step 4 failing points at GO not
starting, the cart clock or the A10-A14 levels; step 4 passing only with
CFGR/CLSR = 0 points at the clock configuration.

## Multiplier speed

Cycles per instruction from the cache, measured on the GSU-1A in runs of identical
instructions (ALT1 included):

| Clock | MS0 | MULT | UMULT | FMULT | LMULT |
|-------|-----|------|-------|-------|-------|
| 10.7 MHz (`c 0`) | 0 (`m 0`) | 1 | 3 | 8 | 9 |
| 10.7 MHz (`c 0`) | 1 (`m 1`) | 1 | 2 | 4 | 5 |
| 21.4 MHz (`c 1`) | 0 | 1 | 3 | 8 | 9 |

So use `c 1` on the GSU-1 and GSU-2; `m 1` only helps at 10.7 MHz (the two cannot be
combined). The MC1 ignores MS0. These numbers need a program that starts with
`CACHE`, see "RAM loader".

## Sources

- SNES cartridge connector pinout (SNESdev Wiki): https://snes.nesdev.org/wiki/Cartridge_connector
- Fullsnes (Nocash SNES Specs), SNES Cart GSU-n chapters: https://problemkaputt.de/fullsnes.htm
- Super FX instruction set table (Yoshi's Island disassembly wiki): https://github.com/brunovalads/yoshisisland-disassembly/wiki/Super-FX-Instruction-Set
- rmstdope/neser PR 3205 (cache clearing conditions): https://github.com/rmstdope/neser/pull/3205
- sp00nznet/LakeSnes PR 2 (byte after a jump runs first): https://github.com/sp00nznet/LakeSnes/pull/2

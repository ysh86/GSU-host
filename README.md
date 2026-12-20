# GSU-host v1.5.0

Pico (RP2040) firmware that drives a real Super FX cartridge as a
stand-alone processor. The Pico plays the S-CPU: it loads a program into the
cart RAM, starts the GSU and serves its system calls (exit, read, write, fstat)
over USB serial. The sister project for the SA-1 is
[SA-1-host](https://github.com/ysh86/SA-1-host).

**Status:** runs on a GSU-1 cart (board 1CA6B-01) and on a MARIO chip (MC1) cart
(1C0N). On a GSU-2 cart (1CB5B-01) the bus and the cart RAM have been tested,
but not the monitor. `CHANGELOG.md` lists the changes per version.

**Licence.** MIT (`LICENSE`).

## Build

    export PICO_SDK_PATH=/path/to/pico-sdk
    mkdir build && cd build && cmake .. && make
    # copy gsu_host.uf2 to the Pico in BOOTSEL mode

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

The 1C0N board also needs the clock on pin 1, see "Wiring". The GSU-1 has none of
these limits.

## Wiring (5 V cart <-> 3.3 V Pico: level shifters required)

**Boards and chips** (three inspected carts)

| Cart | PCB | Chip | External clock | A23 (pin 48) | /ROMSEL (pin 49) |
|------|-----|------|----------------|--------------|------------------|
| Star Fox (JP) | 1C0N | MARIO chip 1 (MC1, VCR=01) | needed (on SYSTEM CLK, pin 1; the Pico makes it) | not connected | connected |
| Wild Trax (JP) | 1CA6B-01 | GSU-1A (VCR=04) | not needed | not connected | not connected |
| Yoshi's Island (JP) | 1CB5B-01 | GSU-2 (VCR=04) | not needed | connected | not connected |

The GSU-1A is called GSU-1 elsewhere in this README. One wiring serves all three boards.

**Pin map.** The cartridge's 62-pin edge connector. Pins 01-31 are on the front of the cartridge and
32-62 on the back; the two pins in one row face each other. **GPn** is a Pico pin, through a level shifter;
**Low (GND)** is wired to ground; **open** is not connected.

| Front | Signal | Connection | | Back | Signal | Connection |
|---|---|---|---|---|---|---|
| 01 | SYSTEM CLK | **GP25** | | 32 | /WRAMSEL | open |
| 02 | EXPAND | open | | 33 | REFRESH | open |
| 03 | PA6 | open | | 34 | PA7 | open |
| 04 | /PRD | open | | 35 | /PWR | open |
| 05 | GND | GND | | 36 | GND | GND |
| 06 | A11 | **GP22** | | 37 | A12 | **GP28** |
| 07 | A10 | **GP27** | | 38 | A13 | **GP24** |
| 08 | A9 | **GP9** | | 39 | A14 | **GP21** |
| 09 | A8 | **GP8** | | 40 | A15 | **GP23** |
| 10 | A7 | **GP7** | | 41 | A16 | Low (GND) |
| 11 | A6 | **GP6** | | 42 | A17 | Low (GND) |
| 12 | A5 | **GP5** | | 43 | A18 | Low (GND) |
| 13 | A4 | **GP4** | | 44 | A19 | Low (GND) |
| 14 | A3 | **GP3** | | 45 | A20 | **GP26** |
| 15 | A2 | **GP2** | | 46 | A21 | **GP26** |
| 16 | A1 | **GP1** | | 47 | A22 | **GP26** |
| 17 | A0 | **GP0** | | 48 | A23 | Low (GND) |
| 18 | /IRQ | open | | 49 | /ROMSEL | **GP29** |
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
- Pin 01 (SYSTEM CLK) comes from the Pico: 129 MHz / 6 = 21.5 MHz on GP25. Use a fast level shifter for it
  (a 74AHCT-class buffer, not an auto-direction one). If an oscillator module is connected to pin 01, remove it.
  Only the 1C0N board uses this clock; the others have the oscillator on the cart and pin 01 is not connected.
- GP26 drives three pins, A20, A21 and A22, joined.
- GP23, GP26 and GP29 are only used by the monitor's bank $70 dump (see "Monitor"). Without it A15 and A20-A22
  can be wired Low and /ROMSEL High instead.
- **Changed in 1.5.0** (GP25, GP27 and GP28 are now as in SA-1-host): A10, A12, A14, A15 and /ROMSEL moved, and
  pin 01 is new. Firmware and wiring must match: do not run 1.5.0 on the old wiring or the other way round.

## Loading and running

After reset the Pico prints a banner and enters the monitor. Monitor `l` prints `READY`, then send
(all little endian):

```
addr(2)    cart RAM address to load at (bank $70). Convention: $0200
entry(2)   address to start at. Convention: $0200
len(2)     payload bytes, >= 1 (not checked against the cart's RAM size)
payload
```

After `READY` the output is whatever the program writes, until it exits.

RAM map (convention): `$0000-$004F` the loader, which stays there (**never write it**: the MC1 needs it for the
next `l`), `$0050-$01FF` variables (undefined at start; `LMS`/`SMS` reach them with 2-byte instructions),
`$0200` and up code and data.

A program must begin with `CACHE` (`$02`). Without it only the first 64 bytes at `$0200` run from the cache and
the rest runs at RAM speed, about three times slower.

Quick check: type `l`, wait for `READY` and send `00 02 00 02 07 00 A3 01 00 01 05 FA 01`. This 7-byte program
(`IBT R3,#1; STOP; NOP; BRA` back) only exits to the monitor, again after every `g`. Then `d 0,4F` should show the
loader's bytes (`A3 03 00 01 11 B0 9E A3 ...`) at the start of RAM.

## System calls

The GSU program sets R3 (low byte) to the op and executes STOP. The host
sees GO cleared, services the call, and resumes by rewriting R15. The numbers
follow Unix (exit 1, read 3, write 4, fstat 28, times 43; i386 numbering) where there is a
counterpart.

| R3 | Name   | R0 low byte                                              |
|----|--------|----------------------------------------------------------|
| 0  | nop    | unchanged (the host does nothing) |
| 1  | exit   | control returns to the Pico: it prints `EXIT R15=xxxx` and enters the monitor |
| 3  | read   | out: next byte from USB serial (blocks until available)  |
| 4  | write  | in: byte sent to USB serial                              |
| 28 | fstat  | out: bit0 = RDRF (RX byte available), bit1 = TDRE (TX can accept a byte) |
| 43 | times  | reserved, not implemented (`BAD OP 2B`)                   |

An unknown number prints `BAD OP xx R15=xxxx` and enters the monitor (`r` shows
the registers; `g` and `t` are refused, `l` loads a program).

Always put a NOP (`$01`) after STOP: it is a dummy that resume normally skips, but
it may be executed. The byte after a branch or jump is always executed, before the
jump. One system call takes about 12 us (nop) to 16 us (read).

The status bits follow the low two bits of a 6850 ACIA status register.
Bits 7..2 are returned as 0. TDRE is "USB connected and the CDC write FIFO
has room".
The read and fstat results are written to R0 as a zero-extended 16-bit value
(the high byte is cleared); the write syscall uses only the low byte of R0.

Resume rewrites R15 with the value it already holds (low byte, then high
byte; the high-byte write sets GO). This works for code at any address.

### Example

Echo: each character you type comes back + 1 (`123` gives `234`). It loads and starts at `$0200`.

```
loop:   ibt   r3,#28  ; A3 1C  fstat
        stop          ; 00     the Pico answers in R0
        nop           ; 01     dummy after STOP
        and   #1      ; 3E 71  RDRF: has a byte arrived?
        beq   loop    ; 09 F8
        nop           ; 01     delay slot: runs before the branch
        ibt   r3,#3   ; A3 03  read: R0 = the byte
        stop          ; 00
        nop           ; 01
        inc   r0      ; D0
        ibt   r3,#4   ; A3 04  write R0
        stop          ; 00
        nop           ; 01
        bra   loop    ; 05 EC
        nop           ; 01     delay slot
```

To run it, type `l`, wait for `READY` and send `00 02 00 02 15 00`, then the 21 bytes above. It fits in the
first 64 bytes, so it does without `CACHE`.

## Monitor

Text over USB serial; numbers are hex. The firmware starts in the monitor, and a program returns to it with the
exit system call (`EXIT R15=xxxx`). `?` lists the commands.

| Command | Effect |
|---------|--------|
| `l` | load a program and run it (see "Loading and running") |
| `g`, `t` | resume after an exit; `t` also prints, at the next exit, `time 12.345 ms (GSU run 12.100 ms, 34 syscalls)`: the wall time (it includes waiting for USB), the time the GSU itself ran, and the syscall count. To time only the program, let it exit once at its start. `l` does not start a timer |
| `d [saddr[,eaddr]]` | dump cart RAM (see "RAM window"); without an address it goes on after the last dump |
| `c 0`, `c 1` | GSU clock 10.7 MHz (default) or 21.4 MHz, from the next `l` or `g`. Not 21.4 MHz on the MC1 |
| `m 0`, `m 1` | multiplier standard (default) or high speed, from the next `l` or `g`. Only for 10.7 MHz on the GSU-1 and GSU-2 (refused with `c 1`, which speeds up everything) |
| `i`, `?` | banner, help |

Debugging:

| Command | Effect |
|---------|--------|
| `r` | R0-R15, SFR, PBR, CBR (PBR and CBR are not readable on the MC1) |
| `b`, `b 0`, `b 1` | how `d` reads the RAM: automatic (default), the $6000 window, or bank $70 |

`c`, `m` and `b` are back at their defaults after a reset.

### RAM window

How `d` reads the cart RAM (only while the GSU is stopped, with SCMR.RAN=0):

- **The $6000 window** (`b 0`): $6000-$7FFF in bank $00 (A13=A14=1) shows the
  first 8 KB. It works on the GSU-1 and GSU-2; the MC1 shows no RAM there.
- **Bank $70** (`b 1`, the default on the MC1): A20-A22 High (GP26), /ROMSEL Low
  (GP29), A15 from GP23, so offsets 0000-FFFF (64 KB) are reachable; a smaller RAM
  is mirrored. The three pins are switched only while `d` reads. Confirmed on the
  MC1 and the GSU-1. On a board without these wires the dump does not show the RAM
  (without GP23 only the lower 32 KB are distinct).

## Sources

- SNES cartridge connector pinout (SNESdev Wiki): https://snes.nesdev.org/wiki/Cartridge_connector
- Fullsnes (Nocash SNES Specs), SNES Cart GSU-n chapters: https://problemkaputt.de/fullsnes.htm
- Super FX instruction set table (Yoshi's Island disassembly wiki): https://github.com/brunovalads/yoshisisland-disassembly/wiki/Super-FX-Instruction-Set
- rmstdope/neser PR 3205 (cache clearing conditions): https://github.com/rmstdope/neser/pull/3205
- sp00nznet/LakeSnes PR 2 (byte after a jump runs first): https://github.com/sp00nznet/LakeSnes/pull/2

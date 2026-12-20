# Changelog

## 1.5.0
- **Breaking: new wiring**, closer to SA-1-host. A10 = GP27, A12 = GP28, A14 = GP21, A15 = GP23, /ROMSEL = GP29
  (A11, A13 and A20-A22 stay on GP22, GP24 and GP26).
- The Pico makes the cart's SYSTEM CLK (21.5 MHz, GP25 to pin 1): the 1C0N board no longer needs an oscillator
  module. The Pico runs at 129 MHz.
- System calls take about half the time (nop 6.8 us, was 12.2): the bus delay is 32 cycles, was 64.
- Tested on all three boards; the monitor and the high-speed multiplier (`m 1`) are now confirmed on the GSU-2 too.
- README: the MC1 rules about R14 and mixed multiply loops were wrong. The real causes are a multiply opcode at
  `$xxxE` and a STOP at `$xxxF`.

## 1.4.2
- Documentation only: shorter README (how to use it), with an annotated echo example. The firmware is the same as 1.4.1.
- Fixed in the README: the pin map shows GP26 (A20-A22) and GP27 (/ROMSEL), in use since 1.4.0.
- Always put a NOP after STOP: on the MC1 the byte after it may be executed.
- Added: LICENSE (MIT).

## 1.4.1
- GP28 drives A15 (cart pin 40, was GND): the bank $70 dump reads the whole 64 KB.
- Fixed: the dump loop's 16-bit row counter would have wrapped at $FFF0.

## 1.4.0
- GP26 (A20-A22) and GP27 (/ROMSEL): `d` reads the cart RAM through bank $70, which makes it work on the MC1.
  `b` selects the path. Boards without the new wires still work, except for that mode.
- `?` prints one command per line.

## 1.3.1
- Documentation only: programs must start with `CACHE` ($02); cached multiplier timings.

## 1.3.0
- **Breaking:** the status system call is now `fstat`, number 28 (was 2). Number 43 (`times`) is reserved.
- `t`: timed resume. An unknown system call prints `BAD OP` and enters the monitor.

## 1.2.2
- Fixed: `l` after a program had run did not reload on the MC1.
- `$0000-$004F` holds the loader and must not be written by programs.

## 1.2.1
- `g` applies a changed clock (`c`) or multiplier (`m`) setting.

## 1.2.0
- Debug monitor and the exit system call; cart RAM window (A10-A14 on GP21-GP25); one loader for every chip.
- **Breaking:** the system call number is in R3 (was R1) and follows Unix; the GSU clock defaults to 10.7 MHz.

## 1.1.0
- Programs load and start at `$0200` by convention (was `$0100`).

## 1.0.0
- First complete version: register window, cache loading, system calls over USB serial, RAM loader, MC1 support.

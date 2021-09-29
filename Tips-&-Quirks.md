# 68K interrupts & RV bit = 1

All 68000 interrupts must be prohibited during the period that the RV bit = 1.

[32X Technical Bulletin #9 - 68K interrupts & RV bit = 1 - [1994-09-23]](https://github.com/viciious/32XDK/blob/main/bulletins/32X%20Technical%20Bulletin%20%239%20-%2068K%20interrupts%20%26%20RV%20bit%20%3D%201%20-%20%5B1994-09-23%5D.pdf)

# VDP Auto Fill and SDRAM access

The SH2's cannot access SDRAM while the auto fill is executing. In practice, this means the following:
- only one SH2 can use the filler
- MUST run from cart
- not access SDRAM while the fill is in progress
- the other SH2 must not access SDRAM during that time as well

# Bus conflicts between the two SH2's

Simultaneously writing to the same location in SDRAM from both CPUs will most likely lock up the system due to bus conflict.

# Hardware division

The hardware division unit can work in parallel with the rest of the CPU.

When a read or write instruction is issued while the division unit is operating, the read or write instruction is continuously extended until the operation ends. This means that instructions that do not access the division unit can be parallel-processed.

For 64:32 bit division, the quotient is accessible from two registers: DVDNT and DVDNTL
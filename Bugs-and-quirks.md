# SH-2

## Unified interrupt handler

Toshiyasu Morita, Programming the 32x FAQ

>The early revisions of the 32x use the 2.5 cut of the SH2, which has a problem with interrupts. Specifically, if a low priority interrupt occurs, and within a 3-cycle window a higher priority interrupt occurs, then the 2.5 revision of the SH2 will jump to the low priority interrupt vector and lose the high priority interrupt. The SR will still be set to the number of the higher priority interrupt, however.

>The first half of the unified interrupt handler is to vector all the interrupts to a common routine, which checks the SR for the proper proper interrupt to handle. In this way, the higher priority interrupt is serviced first, which is the correct behavior.

>The second component of the unified interrupt handler is the free-running timer's output is tied to the least significant bit of the interrupt request lines, which toggles the least significant bit of the interrupt request lines. If the interrupt request level is nonzero this will cause it to bounce between odd/even which effectively "retriggers" the interrupt, so the low-priority interrupt will be serviced.

>To mask interrupts on the 32x you must put a "2" into the SR - putting a zero will allow the free-running timer to trigger interrupts, since it toggles the least significant bit of the interrupt request lines, which causes it to generate interrupt 0 and interrupt 1 requests continuously which will cause a degradation of CPU performance.

## Miscellaneous

Tom Forsyth, programmer

> I worked for Sega Europe as a summer job during university - Chris Newcombe ran that group and knew me from working at Microprose together. I went up to Leeds(?) to... I've forgotten the name of the company now... to help them shake out the assembler/debugger toolchain.

> There I got a few very simple triangle-rendering routines working. Overall it was a really nice debugging environment. As long as you ignored the Megadrive part it was a lovely simple machine - two SH2 CPUs, a simple 256-colour framebuffer, and that was about it.

> It was called "Mars" at the time - as the little brother to "Saturn". Of course they changed that later. The initial dev kit was a simple single board with everything on it - the Genesis and Mars bits all as one board, and some memory to emulate a ROM. Hook it up to a PC and go.

> Whereas when we got the Saturn dev kits, it was a girder box about two feet in each dimension with an absolute mess of boards in it. Ferociously complex machine. I left the other folks to that, stuck with my Mars.

> Earliest thing I remember running was the Virtua Racing port. It was so smooth - just a lovely thing to play. I wrote a bunch of flat-shaded and textured triangle rendering routines and did a bunch of performance testing.

> I think that was also my first presentation at a dev conference as well. I did a session on low-level optimisation. The SH2s had odd pipelining
where one multiply cost 3 clocks, but if you started a second multiply it only cost 2 clocks more. So you got 2 multiplies in 5 clocks.

> So to explain this I wrote some code on-screen, compiled, ran the test, to show coloured scanlines (old-school demo coder style) and you could clearly see the performance delta.

> People came up to me afterwards and said how bizarre it was to see someone coding live on-stage at a dev conference. In retrospect it was only because the tools were so reliable that it was a sane thing to do!

> I also remember getting a dump of the Doom codebase and being asked if I could squeeze any more perf out of it, since I was the performance expert. I tried a whole bunch of things, but I didn't manage to make it any faster - it was pretty nice code already.

### FRT Bumping

In the schematics, FTOA (FRTimer Output A) is connected directly to /IRL0 (on both CPUs). The FRT int is disabled, but the FRT is running with it set to set or clear the timer compare output when compare register A matches the FRT counter. The register is set to 1. It is also set to clear the FRT counter when the compare is equal. So the FRT is always running - counting up to 1, then setting/clearing FTOA, and clearing the counter, then counting up to 1 again.

The interrupt code toggles the bit in the FRT that tells it to set or clear FTOA. So FTOA is toggled hi/low every 1 count - and the FRT clock is set to Fs/8. So every 16 clock cycles, FTOA will toggle on/off once. This will change /IRL0 every 16 clock cycles. This is why every interrupt uses two levels - one is the real interrupt level, and the other is to allow FTOA to bump the int 16 clock cycles later.

So no FRT int occurs, but rather an IRL int occurs, then 16 clock cycles later, and IRL+1 int occurs... and continues to occur every 16
cycles until the system processes the IRL int that originally occured. You need to keep the int mask high enough to ignore level 1 ints or the cpu will get interrupted every 16 clock cycles by the FRT bump.

## FRT Initialization

Initialization of the free run timer must be done whether or not interrupt is used in coping with SH2 interrupt.

[Free running timer initialization - [1994-09-23]](https://github.com/viciious/32XDK/blob/main/bulletins/32X%20Technical%20Bulletin%20%2310%20-%20Free%20run%20timer%20initialization%20-%20%5B1994-09-23%5D.pdf)

## Interrupt Problems on the 32X

When two or more types of interrupts are used by the SH2, an interrupt of the same level may be acknowledged twice consecutively in relation to the occurrence of a single interrupt.

### Example

[[https://github.com/viciious/32XDK/blob/main/images/tech_27.png|alt=tech_27.png]]

### Explanation

When the CMD INT occurs, the SH2 acknowledges the interrupt (recognized as level 8) and starts to process it.  However, if a V-INT occurs before the SR is masked, the SH2 processes the V-INT instead since it has higher priority than the currently masked level (in this case, 8).  Moreover, the FRT is set and the V-INT is cleared during this process, changing the external interrupt level as a result.

After the V-INT is processed, processing on the previously acknowledged CMD INT begins again. However, if the FRT output value changes before the SR is masked, the SH2 will judge that a higher priority level interrupt has occurred than the currently masked level (in this case level 8).  As a result, the SH2 begins to process a CMD INT (acknowledged as level 9) instead. After this CMD INT is processed, the SH2 will process the CMD INT acknowledged as a level 8 interrupt once again. This means that processing on the CMD INT will occur twice, even though it actually occurred once.  Refer to the interrupt handler in the bulletin (This code can also be found in the 32X Hardware Manual Supplement 2).

(Note: this problem only occurs on the 32X.  It does not occur on the Saturn.)

[32X Technical Bulletin #27 - SH2 Interrupt Problems on the 32X - [1994-12-08]](https://github.com/viciious/32XDK/blob/main/bulletins/32X%20Technical%20Bulletin%20%2327%20-%20SH2%20Interrupt%20Problems%20on%20the%2032X%20-%20%5B1994-12-08%5D.pdf)

## Bus conflicts between the two SH2's

Simultaneously writing to the same location in SDRAM from both CPUs will most likely lock up the system due to bus conflict.

# 68000

## 68000 interrupts & RV bit = 1

All 68000 interrupts must be prohibited during the period that the RV bit = 1.

[32X Technical Bulletin #9 - 68K interrupts & RV bit = 1 - [1994-09-23]](https://github.com/viciious/32XDK/blob/main/bulletins/32X%20Technical%20Bulletin%20%239%20-%2068K%20interrupts%20%26%20RV%20bit%20%3D%201%20-%20%5B1994-09-23%5D.pdf)

## About ROM read when RV=1 
The following address data not normally read When RV=1: 
* $1070 - $1073 (4 bytes)
* $2070 - $2073 (4 bytes)
* $3070 - $3073 (4 bytes)

Total of 12 bytes 

# Z80

32X Technical Notes:

15. (supposedly fixed) Z80 writes to $84000-$9FFFFF and $A15100-$A153FF will lock the 68000. Writes to MD work RAM and PSG are allowed.
22. The Z80 bank shift register must not be set to $000000-$3FFFFF or $840000-$9FFFFF. The 68000 may get inconsistent data, and the 32X registers may become corrupted.

# General

## Interrupt handlers

As a rule of thumb, all interrupt handlers on both SH-2's and the 68K must run from RAM.

## Word-RAM-to-VRAM-capture-DMA

When a CD is used, Word-RAM-to-VRAM-capture-DMA has a problem in the timing of data fetch, and since data becomes undefined, it can not be used.

# SuperVDP

## Shift bit precaution

The shift bit becomes invalid when the lower byte of the base address set in the line table is $FF. Therefore, make sure the lower byte in the table is not $FF when using shift.

[32X Technical Bulletin #14 - VDP shift bit precaution - [1994-09-23]](https://github.com/viciious/32XDK/blob/main/bulletins/32X%20Technical%20Bulletin%20%2314%20-%20VDP%20shift%20bit%20precaution%20-%20%5B1994-09-23%5D.pdf)

## Auto Fill and DRAM (VRAM) access

The SH2's cannot access DRAM (VRAM) while the auto fill is executing. In practice, this means the following:
- only one SH2 can use the filler
- MUST run from cart
- not access DRAM while the fill is in progress
- the other SH2 must not access DRAM during that time as well

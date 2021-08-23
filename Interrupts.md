## Unified interrupt handler

Toshiyasu Morita, Programming the 32x FAQ
`The early revisions of the 32x use the 2.5 cut of the SH2, which has a problem with interrupts. Specifically, if a low priority interrupt occurs, and within a 3-cycle window a higher priority interrupt occurs, then the 2.5 revision of the SH2 will jump to the low priority interrupt vector and lose the high priority interrupt. The SR will still be set to the number of the higher priority interrupt, however.`

`The first half of the unified interrupt handler is to vector all the interrupts to a common routine, which checks the SR for the proper proper interrupt to handle. In this way, the higher priority interrupt is serviced first, which is the correct behavior.`

`The second component of the unified interrupt handler is the free-running timer's output is tied to the least significant bit of the interrupt request lines, which toggles the least significant bit of the interrupt request lines. If the interrupt request level is nonzero this will cause it to bounce between odd/even which effectively "retriggers" the interrupt, so the low-priority interrupt will be serviced.`

`To mask interrupts on the 32x you must put a "2" into the SR - putting a zero will allow the free-running timer to trigger interrupts, since it toggles the least significant bit of the interrupt request lines, which causes it to generate interrupt 0 and interrupt 1 requests continuously which will cause a degradation of CPU performance.`


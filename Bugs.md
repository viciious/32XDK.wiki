# About ROM read when RV=1 
The following address data not normally read When RV=1: 
* $1070 - $1073 (4 bytes)
* $2070 - $2073 (4 bytes)
* $3070 - $3073 (4 bytes)

Total of 12 bytes 

* Word-RAM-to-VRAM-capture-DMA

When a CD is used, Word-RAM-to-VRAM-capture-DMA has a problem in the timing of data fetch, and since data becomes undefined, it can not be used.

* Screen shift register

In the 32X VDP, the shift bit becomes invalid when die lower byte of the base address set in the line table is $FF. Therefore, make sure the lower byte in the table is not $FF when using shift. 
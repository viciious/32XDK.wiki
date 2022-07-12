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

# Writing to the framebuffer

Be aware that writing bytes of zero (0x00) to the framebuffer does *NOTHING*. Writing words of zero (0x0000) works.

The overwrite region ignores zero-byte writes for both bytes and words. To summarize:
- writing 0x00 is ignored
- writing 0x0000 is ignored
- writing 0x00ff or 0xff00 ignores the first byte and the second byte respectively

# The advantages of using the RLE video mode

If your engine is optimized for flat polygons, it probably would be faster than the other modes since you'd generally be doing a single write as opposed to several writes for each raster line of the polygon.

# Interrupt handlers

As a rule of thumb, all interrupt handlers on both SH-2's must run from SDRAM.

# Updating the palette

You should only update the palette portion of VRAM (aka CRAM) in the vertical interrupt handler and _if and only if_ the VDP access bit is 1.

```
static volatile const char *new_palette;

void pri_vbi_handler(void)
{
    mars_vblank_count++;

    if (new_palette)
    {
        int i;
        volatile unsigned short *palette = &MARS_CRAM;

        if ((MARS_SYS_INTMSK & MARS_SH2_ACCESS_VDP) == 0)
		    return;

        for (i = 0; i < 256; i++)
        {
             palette[i] = COLOR(new_palette[0] >> 3, new_palette[1] >> 3, new_palette[2] >> 3);
             new_palette += 3;
        }

        new_palette = NULL;
    }
}

void Hw32xSetPalette(const char *palette)
{
    new_palette = palette;
}

```
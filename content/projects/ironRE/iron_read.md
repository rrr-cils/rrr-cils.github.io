---
title: "IronRE_ad - Seizing the means of Program Counting (For Great Learning)"
date: 2026-12-20T20:34:34-04:00
draft: false
description: ""
---

So, turning the [iron into a mass storage device](/firmware/firmware_sharpens_iron) due to the lack of firmware validation was a clever move that enabled us to read the firmware, bootloader, configuration...but I was looking for a more hardware-focused approach. Turns out, there are [many](https://a1exdandy.me/slides/offzone2023-gigavulnerability.pdf).

Heading into this I knew that the Iron had [SWD pads](/ironRE/ironRE_0) and I could talk to it and read some stuff:

![](/images/iliketoprobeitprobeit.jpg)

```
  > mdw 0xe0042000
  0xe0042000: 22344017
```
but...not the main flash:

```
 > mdw 0x08000000 2
   Failed to read memory at 0x08000004
```

This [chip](/images/02_chip.jpg) is configured with its L1 (RDP1) protection and downgrading to L0 triggers a mass erase. However, we are allowed to r/w registers...including PC.

So...basically the gadget idea from the slides linked above.

1. Connect under reset to debug as soon as possible and catch the early boot sequence
2. Step through watching the registers to identify some instruction sequence that is reading from memory in a way we can use (register-based address)
3. Re-use that read gadget with addresses of our choosing

After a bit of single-stepping, I see:

```
pc=0x08003300  r0=0x40007000      // r0 holds a pointer to PWR base (according to the .svd) 
pc=0x08003302  r0=0x00000400      // after stepping once, r0 is now seemingly dereferenced
```

*LDR r0, [r0]*? Gadget acquired.

Several minutes later I had all the interesting bits I wanted.

Along the way, and afterwards I became aware of faster gadgets and [other approaches]

To finish up with this one, this chip did not prevent code from executing from SRAM, so I tried out the reader shellcode stub approach:

```
   0:	6803      	ldr	r3, [r0, #0]
   2:	600b      	str	r3, [r1, #0]
   4:	3004      	adds	r0, #4
   6:	3104      	adds	r1, #4
   8:	3a01      	subs	r2, #1
   a:	d1f9      	bne.n	0x0
   c:	be00      	bkpt	0x0000
   e:	be00      	bkpt	0x0000
```

quite fast and good. Another set of tools in the toolbox.
---
title: "IronRE - Finding tiny SWD with blueTag (even though it's already labeled)"
date: 2026-12-11T17:04:49-04:00
draft: false
description: "Disassembling the FNIRSI HS-02B and saying hello via SWD"
---

Anti-disassembly has taken on a whole new meaning for me. It feels more personal in the hardware world. I expect it from malware devs, that's the game we play, but from the company I bought a product from? Hmm.

Anyway, some googling, broken tools (RIP halberd spudger), cuts, and a new MVP emerges:

*St. Jimmy's fine work*
![st. jimmy](/images/0_jimmy.jpg)

{{<gallery>}}
![](/images/01_chip.jpg)
![](/images/02_chip.jpg)
![](/images/03_pads.jpg)
{{</gallery>}}

Ignoring the silkscreen answer key, I approched these pads as though they were unknown (for learning's sake) and metered around a little bit using the USB-C shell as GND (which is apparently fairly reliable).

{{<gallery>}}
![](/images/04_probe.jpg)
![](/images/05_swdprobe.jpg)
![](/images/06_swdprobe.jpg)
{{</gallery>}}

With the [probes](https://sensepeek.com/product/pcbite-kit-with-4x-sq10-probes-and-test-wires/) in place, it was [BusPirate](https://docs.buspirate.com/docs/overview/hardware/) time to untangle the mysteries of these pads (and learn to use BusPirate some more)


```
HiZ> m

Mode selection
...
 12. JTAG
...

x to exit > 12

Mode: JTAG

JTAG> W 3.3

...
JTAG> bluetag swd -c 4

Number of channels set to: 4
     Progress: [##################################################] 100.00%

     [  Pinout  ]  SWDIO=IO1 SWCLK=IO2

     [ Device 0 ]  0x2BA01477 (mfg: 'ARM Ltd', part: 0xba01, ver: 0x2)

```

nice.

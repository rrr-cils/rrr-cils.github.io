---
title: "Controlling the Core - A needlessly solderless approach to Glitching an AirTag for fun, and SWD access" 
date: 2026-12-15
draft: false
description: "Voltage Fault Injecting the AirTag's nRF52832 to Re-enable SWD Debug Access"
---

After proving the concept (to myself) that a Pico running [debugprobe](https://github.com/raspberrypi/debugprobe) with some hands-free probes was a perfectly viable approach to SWD debuggery:

![](/images/00_pico_swd.jpg#50)

I turned my attention to the SWDIO and SWCLK [test points](https://github.com/colinoflynn/airtag-re) on my [AirTag](/projects/airtag/hellotag/). I was ready for even smaller test points, and even more precarious hands-free probing:

![](/images/04_airtag.jpg)

There was just one problem:

```
  Info : CMSIS-DAP: SWD supported
  Info : CMSIS-DAP: Atomic commands supported
  Info : CMSIS-DAP: Test domain timer supported
  Info : CMSIS-DAP: FW Version = 2.0.0
  Info : CMSIS-DAP: Interface Initialised (SWD)
  Info : SWCLK/TCK = 0 SWDIO/TMS = 0 TDI = 0 TDO = 0 nTRST = 0 nRESET = 1
  Info : CMSIS-DAP: Interface ready
  Info : clock speed 3000 kHz
  Info : SWD DPIDR 0x2ba01477 DPv1
  Error: [nrf52.cpu] Could not find MEM-AP to control the core
  Error: [nrf52.cpu] Examination failed
  ****** WARNING ******
  nRF52 device has AP lock engaged (see UICR APPROTECT register).
  Debug access is denied.
```
Of course, I knew this already:

![tag-5](/images/tag-5.jpg)

This was my final exam on voltage fault injection 101, and despite the kind RHme2 authors hyping me up claiming `y0U_m4ster3d_FI!` upon [solving Fiasco](/labs/cwnano-utils/), I needed to achieve this on a real world target.

Luckily for me, those before me had dropped a ladder down behind them:

* [The Hardware Hacking Handbook](https://nostarch.com/hardwarehacking)
* [nRF52 Debug Resurrection (APPROTECT Bypass) Part 1](https://limitedresults.com/results/nrf52-debug-resurrection-approtect-bypass)
* [airtag-re](https://github.com/colinoflynn/airtag-re)
* [DEF CON 29 - Thomas Roth - Hacking the Apple AirTags](https://www.youtube.com/watch?v=paxErRRsrTU)

So there was a blueprint for success and sometimes, just knowing that a solution exists is enough to help you persist until you win. The concept is fairly simple, but connecting all the dots on the real hardware in front of you and discovering the parameters that work specifically for your rig is, for me, still a large gap to cross. So the problem was interesting.

By this point, I'd grown quite fond of the Nano, and it just seemed right that I should bring it along to the real world with me. Could the nRF52832 be its limit? I didn't think so. I also didn't think soldering was strictly necessary...but maybe it's simply been too long since the last soulslike and I must find ~~pain~~ challenge somewhere.


The DUT, undergoing...testing:

![](/images/06_airtag.jpg)

Something just feels a little evil about this...hmm.

So if you didn't read the blog or watch the video linked above, the sum of it is that by cutting power to the CPU core's voltage rail at a specific point in time, you can cause the processor to branch incorrectly and enable debugging despite its configuration to the contrary. The difficult work of figuring out when that moment is, and how to apply that to the AirTag specifically was already done by the researchers I linked to above. This meant that I simply had to identify that moment and cut the power just right using my own rig and tools.


It so happens that the Nano's 50k samples once again were enough to see all we needed to see.

![](/images/boot.png)

Squinting at this power trace, which I am pleased to know is an important hardware hacking skill, it looked like (based on LimitedResults' blog linked above) I wanted to aim at 3.5ish ms...just somewhere a bit before the big burst of activity. Using the Pico as a debugprobe and power supply (also powercycler) for the AirTag, the Nano would fire a glitch at an offset from the trigger signal of the nRF's main voltage rail coming up after boot, then check if the debugging session was established and ask the Pico to powercycle if not.

![](/images/11_airtag.jpg)

It took some experimentation and a good deal of sanity checks and troubleshooting to confirm my rig was capable of doing the right stuff. From there, some more experimentation to find interesting glitch width and offsets, and the glitching campaign was underway:

```
Error: [nrf52.cpu] Could not find MEM-AP to control the core
Error: [nrf52.cpu] Could not find MEM-AP to control the core
Error: [nrf52.cpu] Could not find MEM-AP to control the core
Error: [nrf52.cpu] Could not find MEM-AP to control the core
Error: [nrf52.cpu] Could not find MEM-AP to control the core
Error: [nrf52.cpu] Could not find MEM-AP to control the core
Error: [nrf52.cpu] Could not find MEM-AP to control the core
Error: [nrf52.cpu] Could not find MEM-AP to control the core
Error: [nrf52.cpu] Could not find MEM-AP to control the core
```

I must *control the core*

```
Error: [nrf52.cpu] Could not find MEM-AP to control the core
Error: [nrf52.cpu] Could not find MEM-AP to control the core
Error: [nrf52.cpu] Could not find MEM-AP to control the core
Error: [nrf52.cpu] Could not find MEM-AP to control the core
```

Finally, after rolling the dice enough times:

```
Error: [nrf52.cpu] Could not find MEM-AP to control the core
Error: [nrf52.cpu] Could not find MEM-AP to control the core
GLITCH_OK 0x20000400
```

```
Open On-Chip Debugger
> mdw 0x10000100 5
0x10000100: 00052832 41414531 00002002 00000040 00000200
```
I controlled the core!!! 🥳

That felt way better than I thought it would. I poked around my newly acquired firmware just a little bit, and wondered what the next experiment might be.
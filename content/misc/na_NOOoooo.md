---
title: "Na NOOoooo!!! - performing a targetboardectomy"
date: 2026-11-28
draft: false
description: "STM32 Chip is dead, long live ATMega328p"
---

While working my way through the Rhme2 labs, a strange thing started happening. Even though I'd forgotten to power on the bench PSU, I was UARTing with the target chip anyway. Odd. Then I noticed that I was unable to reproduce even basic steps I'd taken previously in my glitching attempts and the nano was very hot to the touch. It seems that in my excitement and haste at now having header pins on my nano (soldering 101 in progress), I must have messed up the wiring and shorted something.

*Side note: The solderless setup is quite simple. Simply use a stiff, heavy USB cable to hold the nano in the air at just the right angle and height such that the breadboard's jumper wires' will to unbend makes good enough contact with the edge of the holes where header pins should be.*

I probed it around a little bit with the multimeter, then tried to flash the STM32 to no avail. I knew what I had to do. 

A few slices from a utility knife, some bent header pins, and the targetboardectomy was complete. 

![nah, no target](/images/na_no_target.jpg)

My beloved ChipWhisperer-Nano instantly felt better and we went back to attacking the 328p:

![go to bread](/images/phone-bench-setup.jpg)

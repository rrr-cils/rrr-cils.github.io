---
title: "cwnano utils...for Voltage Fault Injection and Side Channel Analysis (on Rhme2 challenges)"
date: 2026-12-08T15:45:04-04:00
draft: false
description: "A toolkit for solving Rhme2 fault injection and side channel analysis challenges"
---


Many safeguard trips, make some mistakes, and CAPS LOCK instructions (berations...is that a word? beratements?) later...and cwnano-utils exists. But maybe it shouldn't. It is an absolute abomination that no one should ever study or use. So I decline to provide the many token slop as it has net negative value on its own and I would not want to put that out there without context.

The idea was that there are a lot of re-usable ideas and boilerplate that sucks to keep wrestling with so I had claude create a new API that wraps the [ChipWhisperer API](https://github.com/newaetech/chipwhisperer) and provides CLI tools to make it easy to do common things without having to write scripts. I also had it create 'recipe' docs that outline a methodology/process and how that maps to the tooling and its features. What it actually became was a weird mix of the various solution scripts we'd cooked up during the initial solves and the cw API.

Overall, not successful.

However, to arrive that that non-success state...I had to learn a lot. I'll attempt to summarize.


### The Basic ATMega328p <--> Nano Breadboard Setup
| ATMega328p Pin | Name | CW-Nano Pin | Name | Purpose |
| :---: | :--- | :---: | :---: | :--- 
| 1 | RESET | 5 | RST | Nano can reset the target |
| 2 | RX | 12 | IO2 (TX)  | UART |
| 2 | RX | 16 | IO4 (Trigger) | Used to arm the glitcher | 
| 3 | TX | 14 | IO1 (RX) | UART |
| 7 | VCC | JP1-2 | GLITCH | Crowbar VFI |
| 7 | VCC | JP2-2 | MEAS | Power trace captures |
| 9 | XTAL1 | 6 | HS2 | Give the 328p a clock |

![go to bread](/images/phone-bench-setup.jpg)

I ran this all at 3.3V and 150mA and also added a 10kΩ pull-up resistor on the 328p's RESET pin to keep things stable.

```
This works under the following conditions:
* 23° climate controlled room
* ~40m ASL
* 20cm and 10cm jumper wires
* waxing gibbous moon (maybe?)

...and whatever other variables might matter. Still figuring it out.

There were some sanity checks I performed first in an overly complicated buspirate ICSP way (hello buspirate world) to make sure it would be possible to glitch this chip at all (brown out detection and other configs specified in the fuse bytes).
```


For fault injection challenges, I had the most success with a 100Ω resistor in series with the PSU, and for side channel analysis tasks I replaced this with a 10Ω shunt resistor.


With that setup, I bested the FI challenges thusly:

Fiesta:
* No timing needed since the challenge is simply one infinite loop to break out of, so the first step was to sweep the repeat (width) to find the ones that cause interesting behaviours and not just resets or nothing. In the final breadboard rig described above, this value was 5
* Simply kept firing the crowbar until the flag popped out.

![fiesta win](/images/fiesta_flag.jpg)

Fine tuning:
* A little of scoping confirmed the logical assumption that the code to glitch is shortly after the user finished inputting the password. This is where the IO4 trigger wiring came into play.
* Used the trigger pin to arm the glitcher upon sending the last byte of input to target program. The Nano only supports using GPOI4 on a rising edge as a trigger, but that's enough here.
* Simply kept firing the crowbar glitch at the known good width (5) and swept offsets from the armed glitcher until the flag popped out.

Fiasco:
* Basically...the same thing as fine tuning. There was a little bit of troubleshooting/learning step early on where I kept getting weird output when sweeping the offsets and deduced that I wanted to find another offset that had interesting behaviour at smaller offsets. Swept those earlier widths until the flag popped out.


The side channel analysis tasks are a work in progress (Piece of scake, Still not scary, Scalate). I have solutions for the first two but I don't yet understand them. Welcome to 2026. The problem is that they're basically statistics and cryptanalysis problems. Between the chipwhisperer API and having claude work on boilerplate/re-usable command line tools...the only thing I really did here was play around with JP2-2 MEAS pin on the nano to get power traces based on the LED (the 328p's pin 19) and the TX as a trigger as in the FI challenges. All of this to work with the nano's 50k capture sample limit that can not be offset from the trigger. I just didn't want to bother setting up the MSO for what seemed like a simple CTF challenge. Luckily, the power trace of interest can be captured within the nano's limited window, so claude and the cw api were able to math the traces I captured and give me some flags.

Really, it's my fault for trying to work ahead of where I am in the Hardware Hacker's Handbook. I'll come back to these after some more reading, and this time...I'll write some boilerplate, and learn more for it. At least, I was able to understand and solve the aforementioned textbook's Chapter 9 labs which only required simple power analysis.

---
title: "Solving RHme2 Hardware CTF challenges...10 years late"
date: 2026-12-07T13:22:17-04:00
draft: false
description: "CTF and textbook labs setup"
---

I've been working my way through the [The Hardware Hacking Handbook](https://nostarch.com/hardwarehacking). Another excellent book from no starch press.

It was a rough start for someone new to the hardware/electronics world, but it's 2026 and every book now comes with an interactive personal tutor and so when I read, I also start up a claude code session that follows along so I can ask questions ("on pg 123...it looks like the figure shows x but I thought the book just explained that y..."). It is excellent at this.

The book provides some labs for practice, though I've yet to find another book that meets the bar that [Practical Malware Analysis](https://nostarch.com/malware) set, and so I'm supplementing this with some CTF challenges from [Rhme2](https://github.com/Keysight/Rhme-2016), a hardware-focused CTF that ran 10 years ago. The challenges span a range of categories, but I am most interested in the fault injection, and side channel analysis tasks. Writeups exist, and after the CTF ended the organizers uploaded the challenge binaries (some with source code) to github, so I had claude create the following folder structure for each challenge:

```
##_challenge/
├── PROGRESS.md          # status of the solution attempt
├── solving/             # my workspace when solving a challenge
│   ├── description.txt  # the challenge description text the organizers provided
│   ├── <name>.hex       # the challenge firmware
└── solution/            # claude's answer key folder
    ├── SOLUTION.md      # the solution and process
    ├── sources/         # public writeups
    └── src/             # challenge source code
```

The idea is that claude knows the ground truth from having read the public writeups and source code (or reversed the binary where source wasn't available). So when I work through a challenge, if I get stuck I can ask for a nudge or hint in the right direction. The problem is that anthtropic's overly aggressive classifiers block Opus 5.5 from being useful here, and Opus 4.8 doesn't know how to nudge or hint without spoiling so I have to be very explicit and careful with how I sanity check my approach and try to get unstuck. I should probably move on to some abilterated model, or local setup at this point but in a way it's kind of nice having a less reliable, less capable model as it gives me more reason to pause before reaching for an easy button...and that's where a lot of the learning happens.

The parts and equipment:

* Electronics starter kit components (breadboard, jumper wires, resistors, etc.)
* ATMega328p (from an UNO clone)
* ChipWhisperer-Nano
* Bench PSU
* [Chip programmer](/firmware/xgecko76) 
* Mixed-Signal Oscilloscope
* Multimeter

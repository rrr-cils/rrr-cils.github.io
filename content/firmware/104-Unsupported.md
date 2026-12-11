---
title: "104 Unsupported - settling an old flash chip allowlist grudge with hot air and a gecko"
date: 2026-11-15
draft: false
description: "104-Unsupported wireless network device detected."
---

Some time ago, I made a career pivot and started studying computer stuff at a community college aiming at working my way up some IT ladder perhaps. In the course of my studies, I became incredibly fascinated with the whole security angle to all of this.

Drawn in by the shiny 'hacking' of things idea (which I had not tinkered with since sending AIM messages with huge font sizes was a thing...and if you know what I'm talking about then...I hope you joined my geocities webring), I started digging into and acquiring all kinds of tools and PDFs to steer in a pentesting type of direction. 

I hit a limitation with the wireless card on my laptop. It apparently had some qualms about entering a promiscuous mode, but my older laptop did not. Simple solution, isn't it? So I swapped the cards, and my newer laptop was happy...but the older one...

**104-Unsupported wireless network device detected.**

Hmm...

A bit of googling, and the path was clear, so I set out to make this hardware swap more supported. Having just learned that reverse engineering software was even a thing at all, my attempts to add this support (i.e., find the right branch to flip) were unsuccessful. I carried on with at least one cooperative laptop, and the details of the failed operation were lost to time.

Many years later, an Atten ST-862D arrives in the mail...an essential piece of kit for the aspiring hardware hacker, as I understand it. I instantly knew what my hello hot air and [gecko](/firmware/xgecko76/) world would look like:


![atten](/images/dv6-atten.jpg)

![chip](/images/dv6-flash-removed.jpg)

![gecko](/images/dv6-chip-in-t76.jpg)

![oops](/images/dv6-mystery-byte.png)

well, that's weird...

anyway...

![bastards](/images/dv6-ghidra-5.png)

![after](/images/dv6-ghidra-4.png)


---
title: "hello air tag"
date: 2026-12-09T18:53:43-04:00
draft: false
description: "Disassembly, hardware edition"
---

At the beginning of this year, I moved and as part of that I bought an AirTag to essentially get a shipping tracker on my stuff. I ordered it online, didn't think much of it...and now we're here.

I have an AirTag and a desire to tinker with/RE hardware.

In the course of studying voltage fault injections and hardware hacking in general, I came across a youtube video that talked about doing exactly that on [AirTags](https://youtu.be/_E0PWQvW-14). Neat...but it's from 2021, so I'm sure that the AirTag that I purchased in 2026 is...


![a2187](/images/a2187.jpg)

Interesting!

It was surprisingly difficult to open up and remove the PCB, but thanks to the cautionary tales in the aforementioned video about how fragile these things were, I was very careful and through the power of microscopy, some tools, and google, I found a way.

It was neat to see the various approaches people took, and I ended up doing my own version. I gained an appreciation for this early phase of the process as a reverse engineering task itself. It involves tool use, knowledge, working with incomplete information, educated guessing, formulating hypotheses, exercising creativity, problem solving, and achieving some definite successful end state after much pain and stubborness. I guess sometimes it could be just a few screws and maybe AirTag PCB removal is just a somewhat tricky target but in general it seems that taking things apart, non-destructively is actually a non-trivial part of a hardware hackers skillset, as was evident from the various sources all having some comment about breaking a thing or two along the way....except for one [Canadian hacker](https://github.com/colinoflynn/airtag-re), such clean work.

My approach largely consisted of a utility knife, the smallest flathead tip in the [ifixit tool kit](https://www.ifixit.com/en-ca/products/pro-tech-toolkit), and the (black knight) [halberd spudger](https://www.ifixit.com/en-ca/products/halberd-spudger) from said toolkit. That thing is sweet!


![tag-1](/images/tag-1.jpg)
![tag-2](/images/tag-2.jpg)
![tag-3](/images/tag-3.jpg)
![tag-4](/images/tag-4.jpg)

...

![tag-5](/images/tag-5.jpg)

ah...too bad. surely a chip [manufactured in 2025](https://docs.nordicsemi.com/r/bundle/ps_nrf52832/page/ordering_info.html) wouldn't still be [a vulnerable version](https://nrfconnectdocs.nordicsemi.com/pdf/IN/in_133_v2.0.pdf)...

[![ohmyclaude](/images/uptoandincluding.png)]

this could be fun...
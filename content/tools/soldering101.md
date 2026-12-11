---
title: "soldering 101"
date: 2026-12-10T21:16:49-04:00
draft: false
description: "Building a foundation and having great skills"
---

For the beginner, approaching the hardware world presents many barriers. These include:
* Setting up a bench with a variety tools to perform tasks that you don't yet understand
* Building up some foundational electronics knowledge
* Gaining an understanding of how to learn/manuver/connect dots and find and interpret information (schematics, datasheets, manufacturer docs and SDKs, etc, etc) in this space
* Applying the tools and knowledge to a physical thing in front of you
* Accepting the ludicrous speeds, outrageous temperatures, archaic interfaces, and weird corners of the internet you find where only 3 other people in the world are talking about a given thing

Each one of these could be an entire series of posts, but this site is more biographical than tutorialal. So we can skip all the many hours I spent digging into each one of these rabbit holes. All those talks you see about how it's a misconception that there is a high barrier to entry for IoT hacking etc...I think these people have forgotten how overwhelming, abstract, deep, and multifaceted the very first view into this world can be. It seems to me that either many of these things came naturally to them, or they've spent so long building up all the necessary context that they now see a simple whole and a 'hey look how easy this 20 second task is' demonstration, while trivial to them, can be absolutely unapproachable as you sit there with a breadboard on your desk and try to make sense of the rows and columns and the groove in the middle and what it all means to some tiny mulitcolor thing that...is just one microstep on your way to helloing this world. Oh, you don't have a breadboard yet? Add it to the shopping list. Don't forget a multimeter, the right one of course...cause all these specs make sense and it's easy to know ahead of time what you'll require for the tasks ahead of you. I could go on, but I won't...so...

In my gear/tool research I started binge watching [repair tech channels on youtube](https://www.youtube.com/@nanofixca) and it was really cool and very educational. But, as smooth as that tech was at performing electronics surgery, I knew that the reality for me would start off a little rougher than that.

I also knew that I couldn't keep living like this:

![contact](/images/sidenote.jpg)

What you see here are some early attempts at solving some fault injection CTF challenges, and you'll notice that the ChipWhisperer-Nano that is performing the attack is able to do so because the jumper wires from the breadboard yearn to extend and that creates enough contact with the edge of the Nano's plated holes. The jumper wires are not strong enough, however, to hold the Nano itself...that's the job of the thick, sturdy USB cable that desires to untwist in such a way that it holds the Nano up and at the right angle.

The problem was that soldering was scary, I did not want to damage the Nano by bringing it in contact with my [spooky soldering iron](/firmware/firmware_sharpens_iron.md). So between this immediate need, anticipating future need for soldering and hot air gun skills to do hardware hacking stuff, I started leveling up my soldering and desoldering skills from 0.

### Hourglass (+50 XP)

Hourglass through hole practice kit. It started out kinda rough, but it got better and the whole thing worked by the end.
{{< gallery >}}
![](/images/1_0.jpg)
![](/images/1_1.jpg)
![](/images/1_2.jpg)
![](/images/1_3.jpg)
![](/images/1_4.jpg)
![](/images/1_5.png)
{{< /gallery >}}
### Repairing a repair (+10 XP)

My ultrasonic cleaner had stopped working one day. Armed with non-zero electronics and soldering knowledge, I figured I might be able to fix it. I probed it around a little bit, metered around a little bit, and discovered a short. It just required some cleaning to clear, but in the proces I tore the wire connecting the on button to the board. Luckily, I knew how to solder now...sort of...

{{< gallery >}}
![](/images/2_0.jpg)
![](/images/2_1.jpg)
![](/images/2_2.jpg)
![](/images/2_3.jpg)
{{< /gallery >}}

### Scavenging a dv6 (+50 XP)

Scavenge all the things with the power of hot air! The large ports (HDMI, Ethernet) were really difficult to remove but now I feel at least a little competent at removing the smaller things.
{{< gallery >}}
![](/images/3_0.jpg)
![](/images/3_1.jpg)
![](/images/3_2.jpg)
{{< /gallery >}}

### Nano Header Pins (+10 XP)

The Nano grows some header pins. This went smoothly, I actually enjoyed the process.

{{< gallery >}}
![](/images/4_0.jpg)
![](/images/4_1.jpg)
{{< /gallery >}}


### SMD (+100 XP)

0805, 0603, 0402, and even QFP48. Tinning one pad to tack one side down, tinning both pads and using the hot air, drag soldering, I added some tricks to my bag.
{{< gallery >}}
![](/images/5_0.jpg)
![](/images/5_1.jpg)
![](/images/5_2.jpg)
{{< /gallery >}}


This kind of tinkering is actually quite enjoyable and after I wrap up the SMD kit, I'll be ready for my first soldering [boss fight](https://github.com/newaetech/chipshouter-picoemp)
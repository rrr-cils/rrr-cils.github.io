---
title: "Firmware Sharpens Iron - Mass Storage Soldering Iron"
date: 2026-11-01
draft: false
description: "Turning a soldering iron into a mass storage device"
---

So I ordered a FNIRSI HS-02B to kick off my hardware tinkering journey. It seemed like a reasonable choice, anticipating some microsoldering in my future. While waiting for it to arrive, I started looking around and found some discussion about it in an open-source firmware project for soldering irons [IronOS](https://github.com/Ralim/IronOS/discussions/1935#discussioncomment-17865219).

Very interesting...

There were a lot of fun things in that discussion, but this one in particular caught my eye:

![Mass Storage Iron](/images/msd_post.png)

Being that we were all on github, in a discussion about open source firmware, it seemed strange to me that the 'brave' would be invited to run some closed source firmware. 

Long story short, it turns out to be a modified version of the mass storage device example in the [chip manufacturer's SDK](https://nsing.com.sg/product/General/cortexm4/N32L403/). PanKleszcz turned the iron into a tiny Mass Storage Device as a convenient interface for reading that device's memory. Neat.

Feeling festive (it was just after halloween), and not feeling like a software dev (I'm not) my next move was to vibe code a spooky version of this Mass Storage Iron based on the SDK code:

{{< gallery >}}
![scaredy cat](/images/iron-spooky-cat.jpg)

![scaredy cat gif](/images/iron-cat.gif)

![jack-o-lantern gif](/images/iron-jack-o-lantern.gif)
{{< /gallery >}}

Hacky vibe code [here](https://github.com/rrr-cils/Mass-Storage-Iron)

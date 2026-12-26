---
title: "SHOUTING at Chips - Helloing the EM Fault Injection World with a PicoEMP"
date: 2026-12-25
draft: false
description: "Electromagnetic Fault Injection Solution to an RHme2 FI Challenge"
---

After a little more [soldering practice](/tools/soldering101), I felt ready to explore an open hardware project...the [ChipSHOUTER PicoEMP](https://github.com/newaetech/chipshouter-picoemp). Believing I had the skills to assemble it, there was just one question left: Is there a chance the ~~track could bend~~ tool can do power analysis?

![](/images/not_listening.png)

No, not [that question](https://www.youtube.com/watch?v=nB5arJi-tVE&lc=Ugzcuem0vpezIg8iAul4AaABAg). What a ridiculous question. The question is...can I successfully inject an ELECTROMAGNETIC fault into a real chip AFTER successfully assembling it?

*Step 0: Build*

I build the thing, some reflowing...a trace repair, 0603 LED replacement (soldered the wrong colour on....rageguy.fuuuuuu).
{{<gallery>}}
![](/images/00-emp.jpg)
![](/images/21-emp.jpg)
![](/images/22-emp.jpg)
![](/images/25-emp.jpg)
![](/images/24-emp.jpg)
![](/images/26-emp.jpg)
![](/images/02-emp.jpg)
![](/images/27-emp.jpg)
![](/images/28-emp.jpg)
![](/images/33-emp.jpg)
![](/images/37-emp.jpg)
![](/images/04-emp.jpg)
![](/images/07-emp.jpg)
![](/images/09-emp.jpg)

{{</gallery>}}


*Step 1: Debug*

I try to debug why it won't defeat the infinite loop [easy FI challenge](https://github.com/Keysight/Rhme-2016/blob/master/challenges/binaries/fiesta/fiesta.hex) I flashed onto the ATMega328p. Is the pulse even firing? I measure the pulse with a loop:

{{<gallery>}}
![](/images/13-emp.jpg)
![](/images/14-emp.png)
{{</gallery>}}

*Step 2: Win*

It works...so I keep clicking that PULSE button...different angles, different spots...until:

{{<gallery>}}
![](/images/18-emp.jpg)
![](/images/17-emp.png)
![](/images/16-emp.png)
{{</gallery>}}

*Step 3: Win Again*

But...why the angle?

{{<gallery>}}
![](/images/19-emp.png)
![](/images/20-emp.jpg)
{{</gallery>}}

Hmm...I think the chip's plastic cover is perhaps a bit too thick and angling it more on its side essentially took advantage of the exposed leads? Hmm...doesn't matter SUCCESSFUL EMFI!! 🥳
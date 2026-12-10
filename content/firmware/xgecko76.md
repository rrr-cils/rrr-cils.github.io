---
title: "XGecko76 - improving the XGecu firmware"
date: 2026-11-11
draft: false
description: "How to train your gecko"
---

It seemed to me, from reading around and watching youtube videos, that a chip programmer was a very nice tool to have for hardware hacking. Enter the [XGecu](https://xgecu.myshopify.com/)

Good luck trying not to call it an XGecko. 

But you do have good luck, you're here and you've discovered that there's no need for you to fight this battle alone...and especially not on Windows.

See, the manufacturer has only provided software for Windows (Xgpro) and the firmware update mechanism is some opaque file fed into some .exe from some random company that provides firmware updates and docs via mediafire links! I don't like that.

Luckily, there exists [minipro](https://gitlab.com/DavidGriffith/minipro), an open source alternative that we can run on *nix to use our geckos. This didn't solve the opaque firmware update problem though.

I started poking at the firmware update file and at face value it looked a bit tricky as the file had somewhat high entropy. But maybe there was a pattern somewhere that we could use.

There was. Using some of the knowledge from the minipro repo, how the manufacturer had done things for some [older devices](https://github.com/radiomanV/TL866/tree/master/FirmwareDumper), and other versions of the firmware update files, I scraped and claude my way to freedom for my gecko:

```
$ lsusb | grep Gecko
Bus 002 Device 006: ID a466:1a86 Haikou Xingong Electronics Co.,Ltd XGecko T76
```

now you can [too](https://github.com/rrr-cils/XGecko76)

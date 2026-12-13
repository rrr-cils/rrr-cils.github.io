---
title: "Camera firmware adventures featuring UART"
date: 2026-12-13T10:06:29-04:00
draft: false
description: "Extracting a uImage over UART, the overly complicated way"
---


Somebody posted a teardown for a device, a microscope camera, that they'd tinkered with over UART. It was the very same one that I had on the microscope in front of me. It seemed like fun and a good learning experience, so it began.

{{<gallery>}}
![](/images/00_camera.jpg)
![](/images/01_camera.jpg)
{{</gallery>}}

I grabbed the vendor's firmware update file, a simple update.bin, that didn't look like anything in particular but I noticed that it ended with many 0x5a bytes. I tested the idea that it was a single-byte XOR and indeed it was. I poked around a little bit but this is really more about learning the hardware side of things, so I hooked up a BusPirate with some pins in the probe cables just loosely sitting through the holes. Maybe not the best approach, but it worked. I wanted to take the least risky/destructive approach possible. I set up BusPirate in bridge mode and found myself at a login prompt already, so I power-cycled to try to get a shell before the Linux stuff happened but U-Boot was uncooperative:

```
Hit any key to stop autoboot:  0
```

but it turns out that just mashing buttons during boot is, in U-Boot's world, actually faster than a 0 second bootdelay.

I tried setting the init=/bin/sh bootargs to get a shell, but I guess that's not really how this one is set up. Playing around with the commands available and the boot log info, I saw a way forward:

```
hisilicon # nand read 0x22000000 0x200000 0x800

NAND read: device 0 offset 0x200000, size 0x800
 2048 bytes read: OK
hisilicon # md.b 0x22000000 0x40
22000000: 27 05 19 56 8f 51 a1 3d 68 94 a9 34 00 42 f4 c8    '..V.Q.=h..4.B..
22000010: 22 00 80 00 22 00 80 00 1b d5 38 78 05 02 02 00    "...".....8x....
22000020: 4c 69 6e 75 78 2d 34 2e 31 39 2e 39 30 00 00 00    Linux-4.19.90...
22000030: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00    ................
```

Ok...so...what if...I send the entire uImage hexdump over UART, convert it to back to bytes. Did it work Yes. Is it ugly? Very yes.

I wanted more though, I wanted to login. So I extracted /etc/passwd from the image it then had JtR take a crack at it. 

Brute force alone was not enough, and even though the suffix was in the default wordlist, it required a non-standard prefix. Seeding a wordlist with the extracted firmware script strings did the trick.
---
title: "Why Are My Frames Low? 7 Common Causes of Low FPS and How to Fix Them"
date: 2026-11-23
description: "Low FPS on a gaming PC is often a simple fix. Check the monitor cable, refresh rate, RAM settings, drivers, heat, and power mode before you buy new parts."
draft: false
categories: ["Troubleshooting"]
tags: ["Low FPS", "Gaming PC", "Performance", "Drivers", "RAM", "Troubleshooting"]
---

**Short answer: low frames usually come from a setting or a setup mistake, not a dead part.** Check the easy stuff first. Is the monitor plugged into the graphics card? Is the refresh rate set right? Is your RAM running at its rated speed? Are your drivers current? Is the PC too hot? Fix those before you spend money on upgrades.

"Why are my frames low?" is one of the questions I get most around Fort Collins, Loveland, Greeley, and Windsor. Most of the time, the PC is fine. Something is just set up wrong. Here's what I check, in order.

## 1. The monitor cable is in the wrong port

This one is really common, and it's free to fix. A desktop with a graphics card has two sets of video ports. Some are on the motherboard. The others are on the graphics card, lower down on the back of the PC.

If your monitor plugs into the motherboard, the game can run on the weak graphics built into the CPU. [MAINGEAR's support page](https://help.maingear.com/article/29-where-do-i-plug-in-my-monitor) says this can give you very choppy frame rates, or no picture at all. [PNY says the same thing](https://pnysupport.freshdesk.com/support/solutions/articles/43000499587-do-i-need-to-connect-my-monitor-to-the-gpu-or-the-motherboard-). Move the cable to a port on the graphics card.

## 2. Your monitor is stuck at 60Hz

Say you bought a 144Hz monitor. Windows might still run it at 60Hz. Then the game can feel slow even when the PC is fast.

[Microsoft's guide](https://support.microsoft.com/en-us/windows/hardware/display-graphics/change-the-refresh-rate-on-your-monitor-in-windows) shows where to fix it:

1. Open Start.
2. Go to Settings, then System, then Display.
3. Open Advanced display.
4. Pick the highest rate next to "Choose a refresh rate."

Don't see a higher rate? Check the cable. Update your graphics driver too.

## 3. Your RAM is running slow

New RAM often runs below its rated speed until you turn on XMP (Intel) or EXPO (AMD) in the BIOS. [NZXT's support article](https://support.nzxt.com/hc/en-us/articles/43548922919195-How-do-I-enable-AMD-EXPO-or-Intel-XMP-on-my-Gaming-PC-Asus) says turning it on tends to raise average FPS by 4 to 10 percent, depending on the game. NZXT also says the bigger win is fewer stutters.

Check Task Manager too. Open the Performance tab and click Memory. It shows "Speed" and "Slots used." Two sticks usually work better than one. I covered this in my post on [checking a prebuilt PC](/blog/is-this-prebuilt-a-good-deal/).

## 4. Old drivers or an old game version

[Intel](https://www.intel.com/content/www/us/en/gaming/resources/how-to-fix-your-low-frame-rate.html) and [Dell](https://www.dell.com/support/kbdoc/en-us/000123108/maximizing-your-gaming-performance) both put this near the top of their lists. Dell calls old drivers one of the most common causes of poor game performance and stutter. Get the newest graphics driver from NVIDIA, AMD, or Intel. Then update Windows and the game.

## 5. Your settings are too high for your hardware

Intel says the most common reason for low FPS is game settings that ask too much of your hardware. Start with the heavy ones. Intel names shadows, reflections, and lighting. Ray tracing is another big one.

Dell also points to upscalers like NVIDIA DLSS, AMD FSR, and Intel XeSS. They can raise frame rates a lot in games that support them, and the game still looks close to the same.

Here's a quick way to see what's holding you back. Play the game with Task Manager open on a second screen, or check it right after. Is the GPU near 100 percent? Then lower the graphics settings. Is the GPU well below that while one CPU core stays busy? Then the CPU is the limit. [This guide from Gaming PC Guru](https://gamingpcguru.com/how-to-fix-low-fps-on-a-gaming-pc-where-to-look-first/) walks through that check.

## 6. Too much running in the background

Browsers, launchers, RGB apps, and auto-updates all use part of your PC. Intel and Dell both say to close background apps before you play. Press Ctrl+Shift+Esc to open Task Manager. Close what you don't need.

## 7. Heat and power settings

Does the game start fine, then slow down after 10 or 20 minutes? That can be heat. Hot parts slow themselves down to stay safe. Dust in the fans and filters makes this worse. Clean them out with compressed air while the PC is off.

Also check the power mode. Dell says to pick the right performance mode. In Windows, go to Settings, then System, then Power (it's "Power & battery" on a laptop). Set Power mode to Best performance. On a gaming laptop, plug it in when you play.

## When it's time to upgrade

Did you try all of this and the frames are still low? Then your hardware might just be behind for that game. Intel says a faster CPU, more RAM, or a newer graphics card can help. Check the game's recommended specs before you buy anything. Make sure the new part fits your power supply and your motherboard. If your PC still uses DDR3, read my post on [whether DDR3 is worth buying](/blog/is-ddr3-worth-buying/) first.

## My take

Don't buy parts first. Most low-frame problems I see come from a cable, a setting, a driver, or dust. Those take minutes to fix. Go down this list in order, and change one thing at a time so you know what helped.

Still stuck? I can check your PC, clean it out, and find the real problem. [Tune-up or standard repair: Starting at $60](/services/).

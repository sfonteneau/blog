---
title: "Intel AC 7265 and Livebox 7: When a 2015 Driver Saves the Day"
date: "2026-11-28"
slug: "intel-ac-7265-livebox-7-packet-loss"
lang: "en"
key: "intel-ac-7265-livebox-7"
---

Hi everyone,

A little while ago, I picked up a few PCs to give them a second life: replacing their hard drives with SSDs and moving them to Windows 11.

Some of them already had Wi-Fi issues, though I wasn’t quite sure why. So I started over with a clean installation. Everything worked perfectly at my place.

Except that once I returned the PCs to their users, the Wi-Fi problems became much more widespread.

The strangest part was that the machines remained connected to Wi-Fi. But a simple ping to the gateway could take **up to 3 seconds**, assuming the packet wasn’t lost altogether. I even observed packet loss of around 70%.

So I picked the PCs up again, brought them home… and suddenly everything worked!

After a few trips back and forth, I finally found the common factor: a **Livebox 7** router and an **Intel Dual Band Wireless-AC 7265 Wi-Fi adapter (revision C, REV_48)**.

My old Livebox 5 worked perfectly. So did the Wi-Fi hotspot on my Fairphone 6. And other devices worked just fine on the new Livebox.

## A few hours of troubleshooting later…

I went through pretty much every advanced setting in the Intel driver: the 2.4 GHz and 5 GHz bands, channel widths, 802.11a/b/g/n/ac modes, roaming aggressiveness, RTS/CTS protection, packet coalescing, U-APSD, power management, and so on.

I also tested several drivers from the 18.x branch, including the last one available for this revision, **18.33.17.1**. No luck.

At this point, I was using ChatGPT quite a bit. We went back and forth a lot, tried different settings, dug through forums and even tried a small community fix from GitHub.

Eventually, running out of ideas, I told it something along the lines of: “Right, now you figure it out and find me a solution!”

That’s when it dug up two discussions from 2016 on the Intel forums:

- [Wireless-AC 7265 issue when connecting](https://community.intel.com/t5/Wireless/Wireless-AC-7265-issue-when-connecting/td-p/474335): a 7265 user had fixed connection problems by reverting to driver 17.15.0.5.
- [AC 7260 frequent ping spikes](https://community.intel.com/t/ac-7260-frequent-ping-spikes/27848?page=4): users of a closely related adapter reported latency spikes with 18.x drivers and improvements after going back to the 17.x branch.

The symptoms weren’t exactly the same, but at least it was a new lead.

So ChatGPT suggested, without much confidence, that I try the same downgrade.

## And… it works!

The driver that fixed my issue was **17.15.0.5, dated February 22, 2015**.

Yes, a driver from 2015, already available for Windows 7 and even older than the 18.33.11.2 driver that Windows 11 was automatically installing on my machines!

To install it, I had to go through Windows Device Manager manually: **Update driver → Browse my computer for drivers → Let me pick from a list of available drivers → Have Disk**, then select the compatible INF file (`Netwbw02.inf`).

This version can still be found, for example, in this [old Dell package for Windows 7 64-bit](https://www.dell.com/support/home/en-us/drivers/driversdetails?driverid=kmdp9).

And just like that, no more packet loss or latency spikes. Most importantly, **no changes to the Livebox configuration**.

I don’t know exactly what changed between the 17.x and 18.x driver branches. It looks like an interoperability issue exposed by the newer Livebox, but I haven’t identified the precise mechanism.

So it took an eleven-year-old driver to get a Wi-Fi adapter working properly on Windows 11 with a latest-generation router!

I’m leaving this here in the hope that it saves someone else as much troubleshooting time as possible :)

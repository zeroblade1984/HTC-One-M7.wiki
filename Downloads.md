## Changelog and Downloads
Section for Downloads and Changelog
All downloads from here are in a Universal Anykernel installer format, Means you have to be **S-OFF** to be able to use it(I would assume that majority of flashers are **S-OFF**).

***
## 06-01-2015
* GCC5 support
* Cherry picked updates from HTC GPE 5.1 source dump
* Built using new GCC5.1.1 Toolchain footprint
* Config dump from Sense and GPE

Grab both builds**(NPR and WPR)** here: [:package:](http://sourceforge.net/projects/xceedxcelerate/files/)<br>

## 03-23-2015
* Minor updates to Ondemand
* Add new CPU frequency relation by @stratosk
* Updates to WIFI Driver to further enhance the DTIM tweak
* Quiet Binder

Grab both builds**(NPR and WPR)** here: [:package:](http://sourceforge.net/projects/xceedxcelerate/files/)<br>

## 03-02-2015
* HTC One Developer Edition source updates

Grab both builds**(NPR and WPR)** here: [:package:](https://s.basketbuild.com/devs/kairi_zeroblade/M7)<br>

## 02-24-2015
* Configuration updates
* Some reverts to GPU driver

Grab both builds**(NPR and WPR)** here: [:package:](https://s.basketbuild.com/devs/kairi_zeroblade/M7)<br>

## 02-20-2015
* Configuration updates
* Make Hotplug start earlier
* Add another step for Overclocking
* ARM cmp_page macro support from LG Electronics

Grab both builds**(NPR and WPR)** here: [:package:](https://s.basketbuild.com/devs/kairi_zeroblade/M7)<br>

## 02-13-2015
* Testing GPU throttling
* ARM AES Crypto support

Grab both builds**(NPR and WPR)** here: [:package:](https://s.basketbuild.com/devs/kairi_zeroblade/M7)<br>

## 01-22-2015
* Proper device config for LP-Sense
* fixed Installer issues
* Hotplug builds will have "Hotplug always enabled"

Grab both builds**(NPR and WPR)** here: [:package:](https://s.basketbuild.com/devs/kairi_zeroblade/M7)<br>

## 01-16-2015
* New Year = New Installer format
* Added 1.9Ghz OC for PVS0
* Removed a few stuff
* Fixes from flar2's wake wakey stuff

Grab both builds**(NPR and WPR)** here: [:package:](https://s.basketbuild.com/devs/kairi_zeroblade/M7)<br>

## 12-25-2014
* **Lollipop GPE and Sense 4.4.3 releases** (check proper branch for commits)
* Reverted patches from 3.4.105 down to 3.4.11 (Someone needly bads attention)
* Ondemand fixes
* Wifi driver patches from Broadcom(via CAF repository)
* Patch up Conservative from AOSP upstream and some pre-defined values from @myfluxi
* Limit error message output from ext4 FS drivers
* Fixed some bubu's on Synapse
* Lollipop: Applied Gruesomewolf's fix for button backlight..

Grab both builds**(NPR and WPR)** here: [:package:](https://s.basketbuild.com/devs/kairi_zeroblade/M7)<br>

## 12-15-2014
* **Lollipop GPE and Sense 4.4.3 releases** (check proper branch for commits)
* Patched to 3.4.105 upstream Linux from kernel.org
* Compilation fixes/Bug fixes

Grab both builds**(NPR and WPR)** here: [:package:](https://s.basketbuild.com/devs/kairi_zeroblade/M7)<br>

## 12-09-2014
* **Lollipop GPE**(check under lollipop-5 branch)
* Reverted K-Exec patch set..
* Added M7 lollipop kernel configuration..

Grab both builds**(NPR and WPR)** here: [:package:](https://s.basketbuild.com/devs/kairi_zeroblade/M7)<br>

## 12-09-2014
* **Sense 4.4.3/4.4.4**
* Updates to Ondemand..
* Grabbed a few patches from the lollipop source drop..
* Reverted K-Exec patch as this might be causing the random reboot issues for my kernel..
* New downloads location(Basketbuild)

Grab both builds**(NPR and WPR)** here: [:package:](https://s.basketbuild.com/devs/kairi_zeroblade/M7)<br>

## 12-07-2014
* Initial Lollipop support(source is under lollipop-5 branch)
* Same feature set from my Kitkat kernels

**NPR(HP) Builds:** [:package:](https://copy.com/xrNTTMqhPQluBoA8)<br>
**WPR(MPD) Builds:** [:package:](https://copy.com/HyE8CuPugx1aWqTt)<br>

## 11-18-2014
* Ondemand serializations and fixups
* Revert of the NVIDIA patches
* Added 128mhz GPU frequency step
* Added 48khz playback to driver
* MSM Watchdog cleanup
* A few fixes to Synapse UI

**NPR(HP) Builds:** [:package:](https://copy.com/xrNTTMqhPQluBoA8)<br>
**WPR(MPD) Builds:** [:package:](https://copy.com/HyE8CuPugx1aWqTt)<br>

## 10-25-2014
* Ondemand cleanup
* NVIDIA Patches
* Removed Faux Sound control(placebo)
* Removed BLX as it has been giving me weird battery read-out issues
* Updated Toolchain 4.9.2(10-16-2014) and other components
* Synapse refactored some stuff

**MPD Builds:**<br>
M7 International 4.4.3 package:[:package:](https://copy.com/0ss0ZhLv8b3IFEiD)<br>
M7_VZW 4.4.3 package:[:package:](https://copy.com/2lgHZtGkPEIbrkAX)<br>
M7_SPR 4.4.3 package:[:package:](https://copy.com/1DfXBuYyzmFcFEnL)<br>
M7 GPE package:[:package:](https://copy.com/qP1X1PDSX6jMPU6v)<br>

**HP Builds:**<br>
M7 International 4.4.3 package:[:package:](https://copy.com/0RjBH6AdSZjKDF8e)<br>
M7_VZW 4.4.3 package:[:package:](https://copy.com/Bhu3vgZazCLzbAS0)<br>
M7_SPR 4.4.3 package:[:package:](https://copy.com/hJJ13DQldSTXZFn8)<br>
M7 GPE package:[:package:](https://copy.com/gUaRCZsKHuAzD4jH)<br>

## 10-12-2014
* Ondemand cleanup
* Introduction of Power efficient workqueues
* Voltage control cleanup and a few minor adjustments to code
* 2 builds with different flavors to choose from(HP and MPD)

**MPD Builds:**<br>
M7 International 4.4.3 package:[:package:](https://copy.com/NcPVzqhAcmkEzwad)<br>
M7_VZW 4.4.3 package:[:package:](https://copy.com/SwxBMcHrWQdNRARu)<br>
M7_SPR 4.4.3 package:[:package:](https://copy.com/VM02wN2j1VXObY4e)<br>
M7 GPE package:[:package:](https://copy.com/FACHcfkLAPYCPFRQ)<br>

**HP Builds:**<br>
M7 International 4.4.3 package:[:package:](https://copy.com/VyUTKyt2VByv2RxF)<br>
M7_VZW 4.4.3 package:[:package:](https://copy.com/83mb3MXAjrtcBYZB)<br>
M7_SPR 4.4.3 package:[:package:](https://copy.com/468x1y9PSQSgBJ1J)<br>
M7 GPE package:[:package:](https://copy.com/RkBwFSqFKFAUvd6h)<br>

## 10-02-2014
* Fixes to L2M interface..
* Will now use mpdecision binary(for now) til i can check what is causing the weird stat issue..
* It is **MANDATORY** to flash reset kernel first so that we can get back mpdecision functions running..

M7 International 4.4.3 package:[:package:](https://copy.com/t47qCtKqjUVZOsle)<br>
M7_VZW 4.4.3 package:[:package:](https://copy.com/aRiMvebQreRj6BOj)<br>
M7_SPR 4.4.3 package:[:package:](https://copy.com/AmyVcHW1fesOmjCU)<br>
M7 GPE package:[:package:](https://copy.com/ySDVtrFO7jD7zX3N)<br>

## 10-02-2014
* Rebased to the Official 4.4.3 source from HTCDev..
* Cleaned up some codes..
* The same as usual..
* This build focuses more on Battery life rather than performance..

M7 International 4.4.3 package:[:package:](https://copy.com/iiAPnO7bZEokO7Jg)<br>
M7_VZW 4.4.3 package:[:package:](https://copy.com/xrijcH2tZkHGNfvC)<br>
M7_SPR 4.4.3 package:[:package:](https://copy.com/FRjXgkydjqJZuFnN)<br>
M7 GPE package:[:package:](https://copy.com/asWIHFgNzoH1cofD)<br>

## 9-10-2014
* Few fixes(missing stuff)
* Added **BLX**(Work-in-progress) port by @savoca..this is for those lazy people who leave their phones charging overnight. **Do read** the description of this feature on Synapse in order to work properly.
* Added **Sound Control** from @faux123 
* Refactored Voltage tuning as people might be confused on what values to set/use.
* Remove deprecated stuff
* Futex patches
* Initial release for **GPE**, this build is just the same as the Sense 6 4.4.3 build just no CPU Overclocking(I find no reason to do so as GPE builds are way smoother at the same time it does not have power saving mode like Sense ROM's does, this defeats the purpose of it being a Vanilla and Best battery saving ROM)
* Added Profiles support to Synapse and as well as the ability to dump logcats, dmesg, and last_kmsg to aid me in troubleshooting stuff when you guys fubar something up(no more excuses to not include any logs when having issues) logs can be found on your sdcard under the name of "Synapse"
* From now on Development will focus on GPE and Sense 4.4.3 builds

M7 International 4.4.3 package:[:package:](https://copy.com/pTFgfwTxpDwu)<br>
M7_VZW 4.4.3 package:[:package:](https://copy.com/wGh3zEOud7UF)<br>
M7_SPR 4.4.3 package:[:package:](https://copy.com/OihNQH07Z7uT)<br>
M7 GPE package:[:package:](https://copy.com/ThkiauSAxhqc)<br>

## 9-1-2014
* A few fixes..
* Revised some UI for Synapse configuration..
* Update LZO to upstream..
* Added support to VZW and SPR builds..

M7 International 4.4.2 package:[:package:](https://copy.com/qhJIJuSM84Zr)<br>
M7 International 4.4.3 package:[:package:](https://copy.com/nl4T0TNSdv2n)<br>

M7_VZW 4.4.2 package:[:package:](https://copy.com/Ol4R3g716Ieq)<br>
M7_VZW 4.4.3 package:[:package:](https://copy.com/0mcwQ3O9J9Bt)<br>

M7_SPR 4.4.2 package:[:package:](https://copy.com/0iZpKA3KNoS8)<br>
M7_SPR 4.4.3 package:[:package:](https://copy.com/ivXMNgtgT88E)<br>

## 8-27-2014
* Added wake gestures..
* A few kernel patches..
* Added back 1.9Ghz to PVS0..
* Anykernel format..

link for 4.4.2 Sense 6: [:package:](https://docs.google.com/file/d/0B_3BNlXOVtO5ejdBTDg4eDVmUUk)<br>
link for 4.4.3 Sense 6: [:package:](https://docs.google.com/file/d/0B_3BNlXOVtO5bVJ2V1BDcjVPNE0)<br>

## 8-23-2014
* Pilot release for M7-4.4.3
* Anykernel format..

link: [:package:](https://docs.google.com/file/d/0B_3BNlXOVtO5RzVTRzRSTWZGb3M)<br>

## 8-21-2014
* Pilot release for M7..
* Anykernel Installer format..

link: [:package:](http://d-h.st/QH1)<br>
Alternate link: [:package:](https://docs.google.com/file/d/0B_3BNlXOVtO5dGMzbTZTNjkwazA)<br>




















[back to home](https://github.com/zeroblade1984/HTC-One-M7/wiki)
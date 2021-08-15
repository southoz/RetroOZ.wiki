### Images
**RetroOZ WIP 0.50 - 2.53GB**

* Mega - https://mega.nz/file/B3InHazC#1eVL1i6F5DZuV9atNKFB6uUVfRFJjg9apsN4gVx0t50
* Onedrive - https://1drv.ms/u/s!Ag5nl1V4mxXqhMJenNThCHVJuy4Ylw?e=goStLR

### Updates
* 0.50 Update for 0.49 [Odroid Forum](https://forum.odroid.com/viewtopic.php?p=332827#p332827)
* 0.49 Update for 0.48 [Odroid Forum](https://forum.odroid.com/viewtopic.php?p=329452#p329452)
* 0.48 Update for 0.47 [Odroid Forum](https://forum.odroid.com/viewtopic.php?p=329269#p329269)
* 0.47 Update for 0.46 [Odroid Forum](https://forum.odroid.com/viewtopic.php?p=328920#p328920)
* 0.46 Update for 0.45 [Odroid Forum](https://forum.odroid.com/viewtopic.php?p=328804#p328804)
* 0.45 Update for 0.44 [Odroid Forum](https://forum.odroid.com/viewtopic.php?p=328571#p328571)
* 0.44 Update for 0.43 [Odroid Forum](https://forum.odroid.com/viewtopic.php?p=327423#p327423)
* 0.43 Update for 0.42 [Odroid Forum](https://forum.odroid.com/viewtopic.php?p=326991#p326991)
* 0.42 Update for 0.41 [Odroid Forum](https://forum.odroid.com/viewtopic.php?p=326825#p326825)
* 0.41 Update for 0.40 [Odroid Forum](https://forum.odroid.com/viewtopic.php?p=326429#p326429)
* 0.40 Update for 0.39 [Odroid Forum](https://forum.odroid.com/viewtopic.php?p=326307#p326307)
* 0.39 Update for 0.38 [Odroid Forum](https://forum.odroid.com/viewtopic.php?p=325929#p325929)
* 0.38 Update for 0.37 [Odroid Forum](https://forum.odroid.com/viewtopic.php?p=325886#p325886)
* 0.37 Update for 0.36 [Odroid Forum](https://forum.odroid.com/viewtopic.php?p=325041#p325041)
* 0.36 Update for 0.34 [Odroid Forum](https://forum.odroid.com/viewtopic.php?p=324885#p324885)
* 0.34 Update for 0.33 [Odroid Forum](https://forum.odroid.com/viewtopic.php?p=324321#p324321)

### Features
* Platform and Ports similar to ArkOS
* FAT32 Partition (expands on First boot after being prompted, can take a few minutes) 
* Overclocking up to 1512Mhz [url]https://forum.odroid.com/viewtopic.php?p=326429#p326429[/url]
* Additional Wireless Adapter Support 
* RetroOZ Synthwave Retro Theme
* Bezels for Console and HandHeld Retroarch Cores
* Shaders for Handheld Retroarch Cores
* Retrorun32 and Retrorun bit for Dreamcast, Atomiswave, Naomi, N64 and Saturn. Dreamcast widescreen hacks and cheats.
* Netplay compatible (Be sure to set joystick number if you are player 2+)

### Sources
* OtherCrashOverride - [url]https://github.com/OtherCrashOverride[/url]
* Hard Kernel - [url]https://github.com/hardkernel[/url]
* christianhaitian - [url]https://github.com/christianhaitian[/url]
* slaaminger - [url]https://github.com/slaminger[/url]
* Kris Henriksen - [url]https://github.com/krishenriksen[/url]
* mupen64plus - [url]https://github.com/mupen64plus[/url]
* ScummVM - [url]https://github.com/scummvm[/url]
* Rubberduckycooly - [url]https://github.com/Rubberduckycooly/[/url]
* yquake2 - [url]https://github.com/yquake2/yquake2[/url]
* Synthwave Music - Gravity - [url]https://www.youtube.com/watch?v=D8gHFd1Slfo&t=485s[/url]

*Note the majority of the software is compiled modified with the adaption of the go2 library display headers provided by OtherCrashOverride - https://github.com/OtherCrashOverride/libgo2

### Instructions
In General, most of the requirements and instructions are the same as ArkOS. I recommend the following.
*  Russ's videos (RetroGameCorps) at https://www.youtube.com/channel/UCoZQiN0o7f36H7PaW4fVhFw
*  Russ's website https://retrogamecorps.com/rg351/
*  Christians Wiki - https://github.com/christianhaitian/arkos/wiki
*  /roms/ports/gamelist.xml is a good example of using videos, images and marquees. 
 
### Bios Files
 - Christians Wiki - https://github.com/christianhaitian/arkos/wiki/ArkOS-Emulators-and-Ports-information


### The List
* Move Sleep from SDL 13 to SDL 12
* Skyscraper Support 
* PPSSPP Go Controls and PPSSPP Controls in General. - https://forum.odroid.com/viewtopic.php?p=326851&sid=e0dbf4514a350952b99880ac90843c60#p326851
* Swap LZDoom select and cancel menu buttons.
* Map DPad to Left Stick in BOR.
* Update Retroarch to 1.9.1/3
* OTA Updates
* File Manager - DingusCommander compiled with controls popup menu not being displayed
* Web Interface
* Save game locations.

### Under Review
* Add Rom hacks to emulationstation (Suggestion is to use categories and manually inject hacks).
> * Genesis Hacks
> * Gameboy Hacks
> * Gameboy Color Hacks
> * Gamegear Hacks
> * Gameboy Advance Hacks
> * Nintendo NES Hacks
> * SNES Hacks 

### Issues
* When there is a large number of video snaps there will be a few second pause on boot as there are indexed for the screensaver
* Rare- No Audio  (restart emulation)
* Rare - Plymouth continue in background after emulationstation has loaded - generally caused by disk scans
* Bug with the realtek rtl8821CU driver - [url]https://github.com/brektrou/rtl8821CU/issues/23[/url] - Tripped using a wireless mesh with a Single SSID and multiple BBSIDs (reboot)
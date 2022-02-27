# RetroOZ for OGS, OGA, RGB10Max and RGB10Max2

Thanks to:
* Baco for his work on EmulationStation and his kernel tweaks
* Christian for his work on ArkOS and Portmaster
* DiegoFnz for his work on the RGB10Max 2
* Johnny on Flame for his work on Portmaster
* OtherCrashOverride for the Base OS
* Slaminger for his work on TheRA
* Russ and Chicken for the great videos! [Onions are awesome!](https://retrogamecorps.com/)

### Images
**RetroOZ WIP 0.60 - 5.2GB**
* Mega - TBA
* Onedrive - TBA

### Features
* Platform and Ports similar to ArkOS
* exFAT Partition (expands on First boot after being prompted, can take a few minutes) 
* Overclocking up to 1512Mhz [url]https://forum.odroid.com/viewtopic.php?p=326429#p326429[/url]
* Additional Wireless Adapter Support 
* RetroOZ Synthwave Retro Theme
* Bezels for Console and HandHeld Retroarch Cores
* Shaders for Handheld Retroarch Cores
* Retrorun32 and Retrorun bit for Dreamcast, Atomiswave, Naomi, N64 and Saturn. Dreamcast widescreen hacks and cheats.
* Netplay compatible (Be sure to set joystick number if you are player 2+)

### Sources
* Baco - [url]https://github.com/OtherCrashOverride[/url]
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


### Issues
* When there is a large number of video snaps there will be a 10 to 30 second pause on boot as there are indexed for the screensaver
* Rare- No Audio  (restart emulation)
* Rare - Plymouth continue in background after emulationstation has loaded - generally caused by disk scans
* Bug with the realtek rtl8821CU driver - [url]https://github.com/brektrou/rtl8821CU/issues/23[/url] - Tripped using a wireless mesh with a Single SSID and multiple BBSIDs (reboot)
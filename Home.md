# RetroOZ for OGS, OGA, RGB10Max and RGB10Max2
![RetroOZ](https://user-images.githubusercontent.com/20381196/155868200-7a5c8369-ce02-4328-8565-578891520a8e.png)

Thanks to:
* Baco for his work on EmulationStation and his kernel tweaks
* Christian for his work on ArkOS and Portmaster
* DiegoFnz for his work on the RGB10Max 2
* Johnny on Flame for his work on Portmaster and SDL
* OtherCrashOverride for the Base OS
* Slaminger for his work on TheRA
* Russ and Chicken for the great videos! [Onions are awesome!](https://retrogamecorps.com/)

### Images
**RetroOZ WIP 0.60 - 5.2GB**
* [Mega](https://mega.nz/file/974gUaBA#ppFtsB47lFl_clnTnB4cNiANWZviv29h_j8liNj1bEg)
* [Onedrive](https://1drv.ms/u/s!Ag5nl1V4mxXqhMYG6AxEpO9lIw_5gQ?e=IxreTf)

### Features
* Platform and Ports similar to ArkOS
* exFAT Partition (expands on First boot after being prompted, can take a few minutes) 
* [Overclocking up to 1512Mhz](https://github.com/southoz/RetroOZ/wiki/Overclocking)
* Additional Wireless Adapter Support 
* RetroOZ Synthwave Retro Theme
* Bezels for Console and HandHeld Retroarch Cores
* Shaders for Handheld Retroarch Cores
* Retrorun32 and Retrorun bit for Dreamcast, Atomiswave, Naomi, N64 and Saturn. Dreamcast widescreen hacks and cheats.
* Netplay compatible (Be sure to set joystick number if you are player 2+)

### Sources
* Baco - https://github.com/Baco
* OtherCrashOverride - https://github.com/OtherCrashOverride
* Hard Kernel - https://github.com/hardkernel
* christianhaitian - https://github.com/christianhaitian
* slaaminger - https://github.com/slaminger
* Kris Henriksen - https://github.com/krishenriksen
* mupen64plus - https://github.com/mupen64plus
* ScummVM - https://github.com/scummvm
* Rubberduckycooly - https://github.com/Rubberduckycooly
* yquake2 - https://github.com/yquake2/yquake2
* Synthwave Music - Gravity - https://www.youtube.com/watch?v=D8gHFd1Slfo&t=485s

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
* Rare- No Audio  (restart emulation)
* Rare - Plymouth continue in the background after emulationstation has loaded - generally caused by disk scans
* Bug with the realtek rtl8821CU driver - [url]https://github.com/brektrou/rtl8821CU/issues/23[/url] - Tripped using a wireless mesh with a Single SSID and multiple BBSIDs (reboot)
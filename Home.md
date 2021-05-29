Welcome to the RetroOZ wiki!

### RetroOZ WIP 0.48 - 2.27GB
* Mega - https://mega.nz/file/QzIWHBQa#9pr83zKxlf59toRPs_bpAKq8j7y9Kg7AXaXXmOlvcLc 
* Onedrive - TBA

RetroOZ WIP 0.43 - 2.47GB (16GB Image, current hardkernel kernal and graphics binaries.)
* Mega - https://mega.nz/file/UzQhSALZ#Mo5rXeH1blegiAJMAuvGrBnkZnJT49b1dYW7dQfqmzc 

* 0.48 Update for 0.47 [url]https://forum.odroid.com/viewtopic.php?p=329269#p329269[/url]
* 0.47 Update for 0.46 [url]https://forum.odroid.com/viewtopic.php?p=328920#p328920[/url]
* 0.46 Update for 0.45 [url]https://forum.odroid.com/viewtopic.php?p=328804#p328804[/url]
* 0.45 Update for 0.44 [url]https://forum.odroid.com/viewtopic.php?p=328571#p328571[/url]
* 0.44 Update for 0.43 [url]https://forum.odroid.com/viewtopic.php?p=327423#p327423[/url]
* 0.43 Update for 0.42 [url]https://forum.odroid.com/viewtopic.php?p=326991#p326991[/url]
* 0.42 Update for 0.41 [url]https://forum.odroid.com/viewtopic.php?p=326825#p326825[/url]
* 0.41 Update for 0.40 [url]https://forum.odroid.com/viewtopic.php?p=326429#p326429[/url]
* 0.40 Update for 0.39 [url]https://forum.odroid.com/viewtopic.php?p=326307#p326307[/url]
* 0.39 Update for 0.38 [url]https://forum.odroid.com/viewtopic.php?p=325929#p325929[/url]
* 0.38 Update for 0.37 [url]https://forum.odroid.com/viewtopic.php?p=325886#p325886[/url]
* 0.37 Update for 0.36 [url]https://forum.odroid.com/viewtopic.php?p=325041#p325041[/url]
* 0.36 Update for 0.34 [url]https://forum.odroid.com/viewtopic.php?p=324885#p324885[/url]
* 0.34 Update for 0.33 [url]https://forum.odroid.com/viewtopic.php?p=324321#p324321[/url]

-Platform and Ports similar to ArkOS
-FAT32 Partition (expands on First boot after being prompted, can take a few minutes) 
-Overclocking up to 1512Mhz [url]https://forum.odroid.com/viewtopic.php?p=326429#p326429[/url]
-Additional Wireless Adapter Support 
-RetroOZ Synthwave Retro Theme
-Bezels for Console and HandHeld Retroarch Cores
-Shaders for Handheld Retroarch Cores
-Retrorun32 and Retrorun bit for Dreamcast, Atomiswave, Naomi, N64 and Saturn. Dreamcast widescreen hacks and cheats.
-Netplay compatible with ArkOS (Use ArkOS as host)

### Sources Odroid Specific
OtherCrashOverride - [url]https://github.com/OtherCrashOverride[/url]
Hard Kernel - [url]https://github.com/hardkernel[/url]
christianhaitian - [url]https://github.com/christianhaitian[/url]
slaaminger - [url]https://github.com/slaminger[/url]
Kris Henriksen - [url]https://github.com/krishenriksen[/url]

[b]Sources General:[/b]
mupen64plus - [url]https://github.com/mupen64plus[/url]
ScummVM - [url]https://github.com/scummvm[/url]
Rubberduckycooly - [url]https://github.com/Rubberduckycooly/[/url]
yquake2 - [url]https://github.com/yquake2/yquake2[/url]

Synthwave Music - Gravity - [url]https://www.youtube.com/watch?v=D8gHFd1Slfo&t=485s[/url]

*Note the majority of the software is compiled modified with the adaption of the go2 library display headers provided by OtherCrashOverride - https://github.com/OtherCrashOverride/libgo2

[b]Instructions[/b]
In General, most of the requirements and instructions are the same as ArkOS. I recommend the following.
 - Russ's videos (RetroGameCorps) at https://www.youtube.com/channel/UCoZQiN0o7f36H7PaW4fVhFw
 - Russ's website https://retrogamecorps.com/rg351/
 - Christians Wiki - https://github.com/christianhaitian/arkos/wiki
 - /roms/ports/gamelist.xml is a good example of using videos, images and marquees. 
 
[b]Bios Files[/b]
 - Christians Wiki - https://github.com/christianhaitian/arkos/wiki/ArkOS-Emulators-and-Ports-information

[b]Controls[/b]
 - Updated to Odroid-Go Super Gamepad
 - Individual Core / Emulator / Port Controls WIP
[attachment=0]RetroOZ Controls WIP 0.41.pdf[/attachment]


[b]Emulator Notes[/b]
AmigaCD32 - Uses Amiberry and will automatically change out a UAE file for WHDLOAD formatted ROMs vs CD Formatted Roms.
Atari 800 / 5200/ EGS - Updates retroarch.cfg dynamically on emulator start.
Daphne - Label directories as as [Daphne Game Name].daphne eg lair.daphnefor better emulationstation support
Dosbox - Folder name updated to pc 

[b]Ports Notes[/b]
Doom - Shareware Version Included
Duke3D - Shareware Version Included
OpenBor - Open Beats of Rage Included
PICO-8 - Copy the files from the Raspberry Pi version into /roms/pico-8
Quake II - Updated to yquake2 as retroarch was crashing after the quake2 console loaded.
ScummVM - Label Directories as [ScummVM Game Name].scummvm eg tentacle.scummvm for better emulationstation support direct loading after the game has been added to the INI file.
Shovel Knight - Copy the shovelknight folder from the Linux release to /roms/port/ports
Super Mario 64 Port - Use the ArkOS generated files except for the directories "configuration" and "controller"
Wolfenstein 3D - Shareware Version Included

[b]The List[/b]
- Move Sleep from SDL 13 to SDL 12
- Skyscraper Support 
- PPSSPP Go Controls and PPSSPP Controls in General. - [url]https://forum.odroid.com/viewtopic.php?p=326851&sid=e0dbf4514a350952b99880ac90843c60#p326851[/url]
- Swap LZDoom select and cancel menu buttons.
- Map DPad to Left Stick in BOR.
- Update Retroarch to 1.9.1/3
- OTA Updates
- File Manager - DingusCommander compiled with controls popup menu not being displayed
- Web Interface
- Save game locations.

[b]Under Review[/b]
- Add Rom hacks to emulationstation (Suggestion is to use categories and manually inject hacks).
-- Genesis Hacks
-- Gameboy Hacks
-- Gameboy Color Hacks
-- Gamegear Hacks
-- Gameboy Advance Hacks
-- Nintendo NES Hacks
-- SNES Hacks 

[b]Issues[/b]
- When there is a large number of video snaps there will be a few second pause on boot as there are indexed for the screensaver
- Rare- No Audio  (restart emulation)
- Rare - Plymouth continue in background after emulationstation has loaded - generally caused by disk scans
- Bug with the realtek rtl8821CU driver - [url]https://github.com/brektrou/rtl8821CU/issues/23[/url] - Tripped using a wireless mesh with a Single SSID and multiple BBSIDs (reboot)
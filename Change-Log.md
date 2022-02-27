### Update 0.60
- Change ROMs partition from FAT32 to exFAT.
- Update Emulationstation to 2.10.15.2
- Update Retroarch Cores
- Fix missing Retroarch assets

### Update 0.52
- Update Emuationstation to 2.10.14.1 - Thanks to Baco
- Fix ogage reference in device profile
- Update Retroarch to latest 1.10 - Be sure to update the assets Emulators -> retroarch -> Online Updater -> Update Assets
- Update SDL2 64 and 32 bit to 2.0.16 thanks to Johnnyflame
- Fix pcenginecd folder name
- Add m3u to Sharp X68000 in es_systems.cfg
- Add Standalone Saturn Emulator thanks to Christian Shanti and Baco for the packaging
- Fixed control scheme and thanks to new kernel and tdb by DiegoFnz - Thanks Baco for keeping on top of the changes and letting me know about the script issues
- Moonlight Steam example was blank regenerated from Geforce Experience connection

### Update 0.51
- Add Backup and Restore Retroarch Core Configs and Remaps per device from /roms/backup
- Add exFat support
- Add Super Game Boy Support
- Add Streets of Rage Remake - Thanks to Christian
> - Wiki Page https://github.com/southoz/RetroOZ/wiki/Streets-of-Rage-Remake
> - Controls are device-dependent- Reads device variable to set the oga_controls controller type
> - Updated binary tested with 5.2 rev 550 files for best performance, see wiki for details.
- Add Undertale - Thanks to Anberports
> - Wiki Page https://github.com/southoz/RetroOZ/wiki/Undertale
> - Controls are device dependant - Reads device variable to set the oga_controls controller type
- Add Duke II (RigelEngine) - Thanks to jimfaker and lethal_guitar
> - Shareware Version included see https://github.com/lethal-guitar/RigelEngine
- Update Emuationstation to 2.10.8.1 - Thanks to Baco
- Update Blood to use new oga_controls - https://github.com/southoz/RetroOZ/wiki/Blood
- Update and move to Tools USB Mount and Unmount scripts with support for multiple partitions - Thanks to Baco
- Update Retroarch to the latest 1.9.8
- Update Retrorun to include Reicast deadzone and add OGA v1.1 version with Start on Key 17
- Update Timezone script - Thanks to Baco
- Fix AM2R Controls - https://github.com/southoz/RetroOZ/wiki/AM2R
- Fix Amiberry and update to ArkOS amiberry script - Thanks to Christian
- Fix Nintendo Entertainment System and Gameboy Advance in es_systems.cfg
- Fix oga_controls to support
> - joystick drift and support reading of retrooz device variable.
> - exit via select and start hotkeys
- Fix OGS L3 and R3 mapping.
- Fix OGS PPSSPP SDL Key mapping.
- Fix Sonic CD Port speed with SDL Library
- Fix Retroarch and Retroarch32 Save Hotkey
- Remove ES Header and ES Fullscreen Scripts - Use Display Menu within Emulationstation - Thanks to Baco
- Remove Perfnorm Perfmax and Last Launch Log from Emulators - Duplicate from Options -> Advanced

### Update 0.50
- Add Support for OGA Version 1.1 in Emulationstation, Retroarch, Retroarch32, Retrorun, PPSSPP SDL, PPSSPP GO Branding, Volume and Brightness Controls.
-- https://github.com/southoz/RetroOZ/wiki ... vanced-v11 - Sleep is hotkey plus X, sleep did not resume correctly during testing.
-- Options -> Device -> Odroid Go Advanced v1.1
- Add Clear Retroarch and Retroarch32 Core / Content directory configurations.
- Add Retroarch and Retroarch32 Core / Content directory configurations rescue scripts.
- Add Moonlight game streaming with support for Local Servers. https://github.com/moonlight-stream/moo ... etup-Guide
- Add Show Favorites First to Game Collection Menu
- Add VVVVVV Media Thanks to - Thanks to Cisko
- Add Spanish Language extension to Emulationstation - Thanks to Baco and Cisko
- Add Blood Controls Rescue Script.
- Add CrocoDS as Amstrad CPC Core option.
- Add Pokemonmini Emulation
- Add Supervision Emulation
- Add Atari Jaguar Emulation (Not really playable).
- Add .dsk .DSK .cpc and .CPC as Amstrad CPC supported file type.
- Add additional filetype to dosbox
- Add /rom/tools as a symbolic link to /opt/system/Tools for external addons.
- Add Enable and Disabled Retroarch logging under Advanced and moved logs to /roms/logs folder for easy access.
- Add LZDoom rescue script
- Add 351Files - Thanks to Christian
- Add Mount USB (/mnt/usbdrive) to allow copying from USB with 351Files - Thanks to Christian
- Update Retroarch and Retroarch32 cores location to point to ArkoOS core repository.
- Update Plymouth text to RetroOZ for tools that scrape the value to id the distro.
- Update OpenBor script - Thanks to Baco
- Update Return to Castle Wolfenstein autoexec.cfg for increased brightness - Thanks to Musa
- Update Retroarch and Retroarch to 1.9.5
- Update PPSSPP SDL to 1.11.3 with new controller mapping - https://github.com/southoz/RetroOZ/wiki/PSP (reapply device to update).
- Update PPSSPP GO with 30 FPS Hack and new controller mapping - https://github.com/southoz/RetroOZ/wiki/PSP (reapply device to update).
- Update PPSSPP config and save folder location to /roms/psp/ppsspp a symbolic link is created in /home/odroid/.config to being it in line with ArkOS
- Fix Retroarch32 save file and Retroarch save state location to the content folders (will move any new states and save from 0.49 to /roms).
- Fix Emulationstation Systems rescue script - Thanks to Baco
- Fix Deviloution - Needs to be run twice to start, will investigate.
- Fix Some Emulationstation Translations missing in code - Thanks to Baco
- Fix Brightness Displayed in Full-Screen Menu - Thanks to Baco
- Fix Linux Journal filling the Linux partition (source of many issues).
- Fix Retroarch32 Flycast Controller Type (reapply device to update).
- Fix Quake Controls - Thanks to Plaidman (reapply device to update).
- Fix Sleep for OGS and OGS Clone

### Update 0.49
- Add support for "other device" controls in OGAGE Hotkey Daemon, Emulationstation, Retroarch and Retrorun.
- Add retroarch32-wide-hex for Hex edited Widescreen Dreamcast games at 1.78 aspect ratio.
- Add "Rescue" scripts for emulationstation settings, inputs and systems and Retroarch config and core configurations.
- Update Retroarch and Retroarch32 to 1.9.3
- Update Retroarch cores - easyrpg
- Update Retroarch32 cores - flycast, flycast_rumble, handy
- Update Retroarch and Retroarch32 save location to the content directory (existing saves will be moved to /roms and will need to be placed into the correct directory)
- Update Atari Lynx Category to inlcude Retroarch32 Handy Core- fixes graphical issues
- Update OpenBOR script to delete Paks folder on exit.
- Update Rick Dangerous to work with Retroarch 1.9.3
- Fix HalfLife black screen - Working on OGS but "Other Devices" may have issues.

### Update 0.48
- Add retrorun32-wide for widescreen dreamcast. - thanks to Russ for the push in the right direction
- Add English, Japanese, Spanish, French, German and Italian language options for retrorun32 and retrorun32-wide - thanks to Jetup
- Add nxegngine-evo for fullscreen Cavestory - thanks to Desbaratat
- Add FCEUMM NES Emulator - thanks to Maxpain
- Update AM2R deadzone settings to better support RGB10 Max
- Update Blood Controls (finally) - special thanks to Jimfaker
- Fix Sonic Ports performance issue after kernel update - thanks to carlospixel
- Fix Fullscreen Volume Display

### Update 0.47
- Fix Scummvm standalone not loading.
- Fix Hypseus (Daphne) analogue stick mapping thanks to MaxPain
- Add EPICMAX Cody Theme thanks to codyv59 [GitHub](https://github.com/CodyV59)
- Add Full Screen Emulationstation - thanks to Christian [GitHub](https://github.com/christianhaitian)
- Add Support for theme branding, under options, of boot logo, loading and exiting splashes for Retrooz and EPICMAX Cody themes, will default to Retrooz if theme has no branding.
- Add Hydra Castle Labyrinth
- Add Blood - Thanks to Kris and jimfaker for the controls
- Add N64 Retrorun Widescreen for N64 games that work with Retrorun
- Remove unused easyrpg folder and script in ports
- Update Button Axis Threshold from 0.750 to 0.500 in Retroarch to fix fighting games thanks to codyv59.

### Update 0.46
- Add AnberPorts compatibility with OGS versions of oga-controls and rg351p-js2xbox
- Add AM2R
- Add Descent
- Add Descent 2
- Add Maldita Castilla
- Update retrooz theme last played and favourites thanks to CISKO
- Update Return to Castle Wolfenstein Controls to support Zoom and FOV thanks to jimfaker
- Remove ability to start broken Scummvm binary
- Add 7z to PCEngine Extensions thanks to jimfaker

### Update 0.45
- Add PICO-8 (To exit from splore select a downloaded game, press SDL 13, select "Options" and select "Shutdown Pico-8") thanks to onionsaregross aka RetroGameCorps aka work on ArkOS version.
- Add Shovel Knight Treasure Trove thanks to [JohnnyonFlame](https://github.com/JohnnyonFlame) - See Russ's video [Youtube](https://www.youtube.com/watch?v=USL65vAOfbk) only adding the shovelknight folder.
- Add Return to Castle Wolfenstien thanks to wihogfan and [JohnnyonFlame](https://github.com/JohnnyonFlame)
- Add additional extensions to es_systems.cfg thanks to CISKO
- Add Last Game, Favorites and All Games logos for Retrooz Theme
- Add Wide mode for Dreamcast Retrorun32 and Retrorun
- Add Video support to SDL for armhf and arm64 thanks to AreaScout
- Reverted to "broken" Vulkan Video driver and Kernel due to better GLES support.

### Update 0.44
- Add gpSP core as a Retroarch GBA Emulator option.
- Add uae4arm core as a Retroarch32 Amiga option - Testing showed that the compatibility is hit and miss and may require per rom configuration changes.
- Add TIC-80 emulation
- Add LowresNX emulation

### Update 0.43
- Add EasyRPG Support
- Update retrorun and retrorun32 long options to include triggerright and triggerleft
- Updated Kernel with support for RTL8811AU, RTL8821AU and RTL8192EU chipsets
- Fix Amiga Launch Script

### Update 0.42
- Emulationstation screenscraper.fr API key update
- DeviloutionX / Diablo Right Stick Mouse Support
- Retrorun Controls Split L1/L2 R1/R2 as separate options for more granular controls.
> - Move Dreamcast Triggers to Shoulder Buttons
> - Move N64 Z button to Left Sholder and L Button to Left Trigger
> - Map Saturn DPad to Left Stick for better control in 2D Fighters and Shoot em ups
- Super Mario 64 Port gamecontrollers.txt fix.

### Update 0.41
- Add overclocking of CPU up to a maximum frequency of 1512MHz
- Add support for more wireless devices.

### Update 0.40
- Add ogage service for global hotkeys to control brightness, volume, sleep, performance and wifi.
- Add mupen64plus core option for retroarch and retrorun (testing has shown limited compatibility)
- Fix password change script
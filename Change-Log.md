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
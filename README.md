# MM Reloaded

Majora's Mask Reloaded - formerly known as Majora's Mask MLE (Multi-Language Edition) - is a custom version of Nerrel's high quality texture pack MMHD for GLideN64, [Dolphin](https://github.com/GhostlyDark/MM-Reloaded-Dolphin), Recomp (rt64) and 2 Ship 2 Harkinian.

> [!IMPORTANT]
> Release files can be found over at [evilgames.eu](https://evilgames.eu/texture-packs/mm-reloaded.htm) and [GitHub Releases](https://github.com/GhostlyDark/MM-Reloaded/releases/latest).

![](/mm-reloaded.jpg)



## Porting scripts

> [!Tip]
> This repository contains scripts for automated porting of textures to supported platforms. They require bash v4 and a native Linux environment. On Windows, it is recommended to use WSL2 from within the `wsl.localhost` file system. The scripts will also work using MSYS2, but file operations are going to run much slower. Currently available is `2ship.sh`.

Make script executable and run it:

```
chmod u+x 2ship.sh
```

```
./2ship.sh
```

Ported files will be available inside `_build`.



## Texture rescaling

The `mm.tdb` file contains information about the original texture sizes, which can be used by [Bighead's Custom Texture Tool](https://forums.dolphin-emu.org/Thread-custom-texture-tool-ps-v52-5) to rescale them to a new upscale ratio. This way, an HD replacement for a 32x32 texture can be rescaled to 8x the original resolution (256x256), down from however big the given HD texture might be.



## rt64 (Zelda64Recompiled)

Download the `.rtz` file. Launch the game and go into the mods menu. You may drop the file on top of the game window or use the `Install Mods` button.



## GLideN64

> [!NOTE]
> Latest [WIP build](https://github.com/gonetz/GLideN64/releases/github-actions) required. Use `PJ64Legacy-Qt-x86` if Project64 is your emulator of choice.

Pre-compiled `.hts` files are `cache` files and have to be located inside:

- Project64: `Project64/Plugin/GFX/cache`
- RMG: `RMG/Cache/cache`
- mupen64plus:
-- Windows: `%appdata%/mupen64plus/cache`
-- Linux: `~/.cache/mupen64plus/cache`
-- macOS: `~/Library/Application Support/Mupen64plus/cache`
- mupen64plus-nx (RetroArch): `RetroArch/system/Mupen64plus/cache`


**Only for advanced users:** HTS cache can be generated from the source PNG textures:

- Project64: `Project64/Plugin/GFX/hires_texture/ZELDA MAJORA'S MASK`
- RMG: `RMG/Data/hires_texture/ZELDA MAJORA'S MASK`
- mupen64plus:
-- Windows: `%appdata%/mupen64plus/hires_texture/ZELDA MAJORA'S MASK`
-- Linux: `~/.local/share/mupen64plus/hires_texture/ZELDA MAJORA'S MASK`
-- macOS: `~/Library/Application Support/Mupen64plus/hires_texture/ZELDA MAJORA'S MASK`
- mupen64plus-nx (RetroArch): `RetroArch/system/Mupen64plus/hires_texture/ZELDA MAJORA'S MASK`


Required graphics settings (named differently depending on emulator):

- Set texture pack usage: `Use texture pack` | `txHiresEnable` | `Use High-Res textures` to **On**
- Set use of full alpha: `Use full transparencies` | `txHiresFullAlphaChannel` | `Use High-Res Full Alpha Channel` to **On**
- Set use of HTS over HTC: `Use file storage instead of memory cache` | `txHiresTextureFileStorage` | `Use enhanced Hi-Res Storage` to **On**


Optional (but recommended) settings:

- Set cache compression: `Compress texture cache` | `txCacheCompression` | `Use High-Res Texture Cache Compression` to **Off**
- Fix black lines: `Fix black lines between 2D elements: For adjacent 2D elements` | `CorrectTexrectCoords: 1 (Auto)` | `Continuous texrect coords: Auto`
- Set mip-mapping: `Enable N64-style mip-mapping` | `EnableLOD` | `LOD Emulation` to **On**



## Dolphin

> [!NOTE]
> Download a recent [release build](https://dolphin-emu.org/download). DDS textures for playing are highly recommended.

- Click `File --> Open User Folder` and copy the texture folder into `Load/Textures`
- Open `Graphics --> Advanced` and activate `Load Custom Textures`



## Ship of Harkinian

> [!NOTE]
> O2R files go into the `mods` directory. The order in which mods are loaded can be modified by changing file names. Release files have the `alt/` path prepended, which requires unhiding the menu pressing `Escape` and enabling `Use Alternate Assets` while in-game. Alternatively, press `Tab` to toggle the textures.

If you wish to generate ready to use textures from source, you are required to download and run [retro](https://github.com/HarbourMasters/retro/releases/latest).



### Optional: Update manifest.json

This repo contains a `manifest.json`, which may be required to be updated when a new Ghostship build is released.

1. Install Ghostship by generating as many `.o2r` files as possible using supported ROMs. Check the Ghostship readme for supported versions.
2. Using retro, click `Create OTR / O2R --> Replace Textures --> No`, then select all available `.o2r` files at the same time. This will extract the textures from all archives and generates a `manifest.json`.
3. The compiled `manifest.json` needs to be copied into the directory that contains HD textures, mirroring the file structure of the extracted files.



### Optional: Convert textures

1. Inside retro, choose `Create OTR / O2R --> Replace Textures --> Yes` and select the folder containing HD textures.
2. Keep files uncompressed to reduce stuttering. It is recommended to prepend `alt/` before staging textures, which allows assets to be toggled on-the-fly. Click `Stage Textures` to continue.
3. Click `Finalize OTR / O2R` and `Generate OTR / O2R` as the final step.



## Credits

Contributors:

- **Asra:** Custom chests, crates and pots
- **Batts:** Eye drops and prescription icons
- **Bighead:** Golden chest edit
- **Matteoki:** Wii Home Menu textures
- **Pizza:** 3DS Magic Bar, HUD Buttons and text box background
- **Third M:** Custom Link hair textures
- **turpinator:** 3DS style clock decoration (2Ship), Notebook background

Sources:

- [BLUEamnesiac's Artwork](https://www.deviantart.com/blueamnesiac/gallery/30516496/cg-art)
- [Blue Flame Icon](https://www.psdgraphics.com/psd/blue-flame-icon-psd/) (used for custom model Kristin)
- [Darth-Koopa](https://github.com/Darth-Koopa): iQue textures
- [Lii](https://github.com/Lii-117"): OoT hookshot pillar, Child Zelda, Link and Nabooru eyes and more
- [Nerrel's MM N64HD](http://www.emutalk.net/threads/56677-Majora-s-Mask-N64HD-Project)
- [OoT Community Retexture](http://www.emutalk.net/threads/55307-Zelda-Ocarina-of-time-Community-Retexture-Project-V7)
- [tao's Zelda Games Japanese HD Fonts](https://forums.dolphin-emu.org/Thread-zelda-games-japanese-hd-fonts)

Special thanks:

- [Admentus](https://forums.dolphin-emu.org/User-admentus): Providing textures and quality control
- [Nerrel](http://www.emutalk.net/members/116669-Nerrel): Texture pack base

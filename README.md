<h1 align="center">Hi, I'm Kris 👋</h1>
<p align="center">
  <b>Systems Programmer · OSDev Enthusiast · Minecraft Network & Plugin Developer</b><br>
  Daily driving <b>CachyOS Linux</b> · Building bare-metal OSes & drivers in <b>C</b> ⚙️<br>
   <b>RU / UA / ENG</b>
</p>

---

### Tech Stack

**Core Languages**
![C](https://img.shields.io/badge/C-Favorite-00599C?style=flat-square&logo=c&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Lua](https://img.shields.io/badge/Lua-Roblox%20%2F%20GMod-2C2D72?style=flat-square&logo=lua&logoColor=white)

**Reading & Reverse Engineering**
![x86 Assembly](https://img.shields.io/badge/x86%20NASM-Read%20%2F%20Debug-6E4C13?style=flat-square)
![C++](https://img.shields.io/badge/C++-Read%20%2F%20Understand-00599C?style=flat-square&logo=cplusplus&logoColor=white)

**Environment**
![CachyOS](https://img.shields.io/badge/OS-CachyOS%20Linux-00AA88?style=flat-square&logo=linux&logoColor=white)

---

### Featured Projects

#### [overOS](https://github.com/kris-dreemurr-dev/overOS) / devOS — Custom x86-64 Operating System
Bare-metal operating system written in **C** with custom **BIOS & UEFI bootloaders**. Tested on real hardware, capable of running **Minecraft Java Edition (26.3)** and a **Telegram client**, featuring self-written drivers:
* **Intel Haswell (Gen7.5) iGPU** (`src/drivers/igpu.c`): Hardware 2D Blitter (BCS), full 3D pipeline (RCS) with custom Vertex/Pixel shaders, Z-buffer, GEM-like Buffer Objects (BO), GGTT memory management, and dynamic GT frequency scaling.
* **USB Stack** (`src/drivers/usb/`): xHCI, EHCI, and USB Mass Storage (USB-MSC).
* **Networking**: Atheros Wi-Fi (`ar9300` / `ath9k` / `ar9565` in `src/drivers/wifi/`) & Realtek Ethernet (`RTL8168/8111` in `src/modules/net_drv/net_drv.c`).
* **Audio**: Intel HD Audio (`src/modules/audio_drv/audio_drv.c`).
* **Firmware Modding**: Reverse engineering and modifying AMI Megatrends (2014) BIOS/UEFI firmware.

#### Micro-DOS — 16-bit MS-DOS 5.00 & Windows 3.1x Reconstruction *(Coming Soon)*
From-scratch 16-bit Real Mode OS and graphical environment built with **Open Watcom C** & **NASM**, booting from FAT12 floppies and MBR/FAT16 hard drive images:
* **DOS Core**: Custom bootloader, `IO.SYS` / `MICRODOS.SYS` kernel, split resident/transient `COMMAND.COM`, `CONFIG.SYS` / `AUTOEXEC.BAT`, `HIMEM.SYS`, `SMARTDRV.COM`, and classic `.COM`/`.EXE` utilities (`CHKDSK`, `MEM`, `EDIT`, `CUBE3D`, `RAMDUMP`).
* **Windows 3.1x Environment**: `WIN.COM` loader, `WIN310.BIN` core, `VGA.DRV`, `SYSTEM.FON`, `.INI` / `REG.DAT` configuration, and 18+ standalone apps (`WINFILE`, `NOTEPAD`, `PBRUSH`, `WRITE`, `CONTROL`, `DRWATSON`, `CALC`, `SOL`, `MINES`, `REVERSI`, `CARDFILE`, `CHARMAP`, etc.).

#### ⛏️ [MossCraft](https://t.me/Moss_Server) & Minecraft Ecosystem
Owner and lead developer of the **MossCraft** crossplay server:
* **Fountain** *(Custom Geyser Fork)*: Patched NetherNet networking & player world loading, added `BlockDisplay` / `ItemDisplay` entity support, and fixed particle rendering.
* **Moss\* Plugin Suite**: 15+ custom Paper/Bukkit plugins powering the server (`MossClans`, `MossWeapons`, `MossRunes`, `MossACBridge`, `MossBot`, `MossFixs`, `MossSafes`, `MossStations`, `MossMeteorsEVENT`, and more).

---

### Links & Contacts
[![Telegram](https://img.shields.io/badge/Telegram-@kris__dreemurr__irl-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/kris_dreemurr_irl)
![Discord](https://img.shields.io/badge/Discord-krisdreemurr__irl-5865F2?style=for-the-badge&logo=discord&logoColor=white)
[![MossCraft](https://img.shields.io/badge/MossCraft%20Server-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/Moss_Server)

* **Languages:** RU / UA / ENG
* **Telegram:** [@kris_dreemurr_irl](https://t.me/kris_dreemurr_irl)
* **Discord:** `krisdreemurr_irl`

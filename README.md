# REX OS

A hobby operating system for x86 (32-bit), written from scratch in C and NASM assembly. REX OS includes its own bootloader, kernel, filesystem driver, graphical desktop and built-in applications.

> **Status:** Early hobby project (v0.1). It runs in QEMU. It is not an installer and is not intended for real hardware.
>
> **Source code:** This repository distributes the ready-to-run disk image only. Source code is not included.

## Screenshots

Add genuine screenshots captured from REX OS in QEMU to `screenshots/`, then uncomment the links.


![REX OS desktop](screenshots/desktop.png)
![REX OS settings](screenshots/settings.png)



## Features

- **Bootloader and kernel:** Two-stage bootloader, protected mode, paging, memory manager, kernel heap and multitasking with user-mode ELF programs.
- **Graphical desktop:** Window manager, taskbar, start menu, desktop icons with drag and drop, context menus, lock screen and sign-in.
- **Wallpapers:** Choose an image or a plain colour in Settings.
- **Settings app:** Resolution, display scale, refresh rate, wallpaper, 12/24-hour clock, light/dark theme, network status and accounts.
- **Built-in apps:** File Explorer, Terminal, Notepad, Task Manager, Device Manager, Network Manager, Account Manager, App Manager, Database Viewer and About.
- **Filesystem:** FAT32 with long file names on a 1 GB system disk, plus extra drives and USB storage.
- **Hardware support:** PCI, ACPI, IDE, USB (xHCI, keyboard, mouse and mass storage) and RTL8139 network card.
- **Networking with TLS:** Encrypted connections using [BearSSL](https://bearssl.org/) (MIT licence).
- **Accounts and permissions:** User accounts with passwords, per-user home folders and a permission system.

## Download

1. Open the repository's **Releases** page.
2. Download `rex_os_image.zip` from the `REX OS v0.1` release.
3. Extract the ZIP. It should contain `os.img` and release instructions.

If no release is published yet, the disk image is not available for download.

## Run REX OS on Windows using QEMU

### Requirements

- Windows PC with QEMU installed.
- At least 512 MB RAM available for the virtual machine.
- Approximately 3 GB free disk space for the disk images.

### 1. Create two additional virtual disks

Open Command Prompt in the folder containing `os.img` and run these commands once:

```bat
"C:\Program Files\qemu\qemu-img.exe" create -f raw data1.img 1G
"C:\Program Files\qemu\qemu-img.exe" create -f raw data2.img 1G
```

### 2. Start REX OS

```bat
"C:\Program Files\qemu\qemu-system-i386.exe" -m 512M -rtc base=localtime ^
  -vga std -global VGA.vgamem_mb=32 ^
  -drive format=raw,file=os.img,if=ide,index=0,media=disk ^
  -drive format=raw,file=data1.img,if=ide,index=1,media=disk ^
  -drive format=raw,file=data2.img,if=ide,index=2,media=disk ^
  -device qemu-xhci,id=xhci -device usb-kbd -device usb-mouse ^
  -netdev user,id=net0 -device rtl8139,netdev=net0
```

Adjust the QEMU executable paths if QEMU is installed elsewhere. Click inside the QEMU window to capture the mouse; press **Ctrl + Alt + G** to release it.

### Notes

- Files and settings are saved inside `os.img`. Keep an untouched backup if you want to start fresh.
- `data1.img` and `data2.img` are additional writable disks.
- REX OS is experimental. Expect rough edges, incomplete features and occasional crashes.
- Do not use it for important data.

## Repository contents

- `screenshots/` — screenshots from the running OS.
- `docs/installation.md` — QEMU setup notes.
- `docs/features.md` — feature overview.
- `docs/known-issues.md` — verified limitations and bugs.

## Feedback

Please open a GitHub issue and include your QEMU version, host operating system, reproduction steps, expected and actual results, and relevant screenshots or logs.

## Licence and usage

REX OS is © Rafi Ahmad. The disk image may be downloaded and run for personal, non-commercial use. Redistribution, reverse engineering and commercial use are not permitted without permission.

REX OS includes [BearSSL](https://bearssl.org/), distributed under the MIT licence. Third-party components retain their own licences.

## Contact

GitHub: https://github.com/rafi-ahmad

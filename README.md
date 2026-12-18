# REX OS

A hobby operating system for x86 (32-bit), written from scratch in C and NASM assembly. It includes its own bootloader, kernel, filesystem driver, graphical desktop, and apps.

> **Status:** Early hobby project (v0.1). REX OS runs in an emulator (QEMU). It is **not an installer** and is not intended for real hardware.
>
> **Source code:** Closed. This release provides a ready-to-run disk image.
>

<!-- Add your screenshots to a "screenshots" folder in this repo, then uncomment: -->

![Desktop](screenshots/desktop.png)
![Settings](screenshots/settings.png)


## Features

- **Own bootloader and kernel:** Two-stage bootloader, protected mode, paging, memory manager, kernel heap, and multitasking with user-mode programs (ELF).
- **Graphical desktop:** Window manager, taskbar and Start menu, desktop icons with drag and drop, right-click menus, lock screen, and sign-in.
- **Wallpapers:** Choose a picture or a plain colour in Settings.
- **Settings app:** Resolution, display scale, refresh rate, wallpaper, 12/24-hour clock, light/dark theme, network status, and accounts.
- **Built-in apps:** File Explorer, Terminal, Notepad, Task Manager, Device Manager, Network Manager, Account Manager, App Manager, Database Viewer, and About.
- **Filesystem:** FAT32 with long file names, a 1 GB system disk, extra drives, and USB storage.
- **Hardware support:** PCI, ACPI, IDE, USB (xHCI, keyboard, mouse, and mass storage), and RTL8139 network card.
- **Networking with TLS:** Network stack with encrypted connections using [BearSSL](https://bearssl.org/) (MIT licence).
- **Accounts and permissions:** Users with passwords, per-user home folders, and a permission system.

## Download

Download `rex_os_image.zip` from the **[Releases](../../releases)** page and extract it. The archive contains `os.img`, the REX OS system disk.

## Requirements

- Windows 10 or Windows 11 (64-bit).
- QEMU for Windows, including `qemu-img.exe` and `qemu-system-i386.exe`.
- At least 512 MB of RAM available for the virtual machine.
- About 3 GB of free disk space for the images. The disk images are mostly empty.

## Install QEMU on Windows

You can install QEMU using **WinGet** (recommended if it is available) or the **official Windows installer**.

### Option A: Install with WinGet

1. Open PowerShell or Windows Terminal.
2. Check that WinGet is available:

   ```powershell
   winget --version
   ```

3. Install QEMU using its exact package ID:

   ```powershell
   winget install --id SoftwareFreedomConservancy.QEMU -e
   ```

4. Follow any prompts and wait for the installation to finish.

If Windows says `winget` is not recognized, install or update **App Installer** from the Microsoft Store, then open a new terminal and try again. You can also use Option B below.

### Option B: Install with the official Windows installer

1. Open the **[official QEMU download page](https://www.qemu.org/download/#windows)**.
2. Under **Windows**, follow the link to a Windows installer. The QEMU download page identifies the Windows installer builds provided by Stefan Weil.
3. Download the installer suitable for your Windows system and run it.
4. Follow the setup wizard. Keep the default installation folder if possible:
   `C:\Program Files\qemu`
5. Finish the installation.

### Verify the installation in PowerShell

Open a **new PowerShell window** and run:

```powershell
Test-Path "C:\Program Files\qemu\qemu-img.exe"
Test-Path "C:\Program Files\qemu\qemu-system-i386.exe"
```

Both commands should return `True`.

Check the program versions:

```powershell
& "C:\Program Files\qemu\qemu-img.exe" --version
& "C:\Program Files\qemu\qemu-system-i386.exe" --version
```

If your QEMU installation is in a different folder, replace `C:\Program Files\qemu` in the commands below with your actual installation path.

## Run REX OS (Windows PowerShell 5.1)

### 1. Extract the release

Extract `rex_os_image.zip`. Open PowerShell in the extracted folder—the folder containing `os.img`.

For example:

```powershell
Set-Location "$HOME\Downloads\REX-OS-v0.1-Release-Starter"
```

Change the path if you extracted the release somewhere else.

Confirm that the system image exists:

```powershell
Test-Path ".\os.img"
```

It should return `True`.

### 2. Create the two extra drives (one time only)

Run these commands from the release folder:

```powershell
& "C:\Program Files\qemu\qemu-img.exe" create -f raw data1.img 1G
& "C:\Program Files\qemu\qemu-img.exe" create -f raw data2.img 1G
```

These commands create two blank 1 GB virtual disks. You only need to create them once. If the files already exist, do not run the commands again unless you intend to replace those disks.

Check that the disk files exist:

```powershell
Get-Item .\os.img, .\data1.img, .\data2.img
```

### 3. Start REX OS

Run this PowerShell 5.1-compatible command from the same folder:

```powershell
$QemuSystem = "C:\Program Files\qemu\qemu-system-i386.exe"

$QemuArgs = @(
    "-m", "512M",
    "-rtc", "base=localtime",
    "-vga", "std",
    "-global", "VGA.vgamem_mb=32",
    "-drive", "format=raw,file=os.img,if=ide,index=0,media=disk",
    "-drive", "format=raw,file=data1.img,if=ide,index=1,media=disk",
    "-drive", "format=raw,file=data2.img,if=ide,index=2,media=disk",
    "-device", "qemu-xhci,id=xhci",
    "-device", "usb-kbd",
    "-device", "usb-mouse",
    "-netdev", "user,id=net0",
    "-device", "rtl8139,netdev=net0"
)

& $QemuSystem @QemuArgs
```

This uses PowerShell's call operator (`&`) to run QEMU and an argument array to pass the options safely. It avoids the `Unexpected token 'create'` parser error caused by trying to run a quoted executable path without `&`.

### Optional: Add QEMU to PATH

Adding QEMU to your Windows `PATH` lets you run its tools without typing the full installation path.

1. Open **Start** and search for **Edit the system environment variables**.
2. Select **Environment Variables**.
3. Under your user variables, select `Path` and choose **Edit**.
4. Choose **New** and add:
   `C:\Program Files\qemu`
5. Confirm the dialogs and open a new PowerShell window.

You can then check:

```powershell
qemu-img.exe --version
qemu-system-i386.exe --version
```

If you add QEMU to `PATH`, you can also create the disks with:

```powershell
qemu-img.exe create -f raw data1.img 1G
qemu-img.exe create -f raw data2.img 1G
```

## Controls and tips

- Click inside the QEMU window to capture the mouse.
- Press **Ctrl + Alt + G** to release the mouse.
- Open **Settings → Personalization** to change the wallpaper, clock, and theme.
- Open **Settings → Display** to change the resolution, scale, and refresh rate.
- Your files and settings are saved inside `os.img`. Keep a copy of the original image if you want to start fresh.
- Keep `os.img`, `data1.img`, and `data2.img` in the same folder when starting REX OS.

This is a hobby project: expect rough edges and the occasional crash. Feedback is welcome; please open an issue.

## Licence

REX OS is © Rafi Ahmad. The disk image may be downloaded and run for personal, non-commercial use. Redistribution, reverse engineering, and commercial use are not permitted without permission.

This release includes [BearSSL](https://bearssl.org/) (MIT licence, © Thomas Pornin).

## Contact

Rafi Ahmad: [GitHub](https://github.com/rafi-ahmad)

# OpenCore EFI for Dell 7472 Hackintosh

This repository contains an OpenCore EFI configured for a Dell Inspiron 14 7472 laptop running macOS Tahoe. The graphics properties in `config.plist` use device ID `5916`, which corresponds to the Intel UHD Graphics 620 used with the 8th-generation mobile platform, not Skylake HD Graphics 520. Some 7472 configurations also include a discrete NVIDIA GPU, which this EFI may disable through its ACPI table. Confirm the exact CPU and graphics hardware before using or tuning this EFI.

The current configuration includes a `config.plist.sequoia-before-tahoe-2026-09-12.backup` file, which preserves the pre-Tahoe setup for reference or rollback.

## Target System

| Component | Configuration |
| --- | --- |
| Laptop | Dell 7472 |
| Bootloader | OpenCore |
| Target OS | macOS Tahoe |
| Platform | 8th-generation Intel mobile platform (Kaby Lake Refresh) |
| Integrated graphics | Intel UHD Graphics 620 (configured device ID `5916`) |
| SMBIOS | MacBookPro15,2 |
| Audio | AppleALC, layout ID 13 |
| Wi-Fi | Intel Wireless 7265 via AirportItlwm on macOS Tahoe |
| Bluetooth | Intel Bluetooth 7265 |
| Ethernet | Realtek RTL8111 |
| Storage | NVMe, with NVMeFix |

On Tahoe, the EFI uses the experimental [AirportItlwm 2.4.0-alpha Tahoe build](https://github.com/laobamac/itlwm/releases/tag/v2.4.0-alpha) so Wi-Fi is managed through macOS instead of HeliPort. The build is from an archived fork and requires hardware validation; its SHA-256 is `a5d098e6752592435c021aa6e8d08c64ee6aab9f2786660a6c72d7af1218fcf9`. The existing itlwm kext remains enabled only on kernels earlier than Tahoe as a fallback. Only one Wi-Fi kext is loaded for each macOS kernel version.

## Included Support

The EFI enables the following hardware and laptop features through OpenCore, ACPI tables, and kernel extensions:

- Intel UHD Graphics 620 acceleration and framebuffer configuration
- HDMI startup detection through the WhateverGreen `igfxonln=1` boot argument
- Internal display backlight control and brightness hotkeys
- Audio through AppleALC
- Intel Wi-Fi and Bluetooth
- `darkwake=0` is enabled to avoid Bluetooth and other device wake failures after sleep
- Realtek wired Ethernet
- NVMe storage support
- Battery reporting, Dell sensors, ambient light sensor, CPU monitoring, and Super I/O monitoring
- I2C/HID touchpad support and PS/2 keyboard, mouse, and trackpad support
- USB power properties and EC, SBUS, GPI0, MCHC, and CPU power-management SSDTs
- OpenCanopy graphical boot picker and Reset NVRAM entry

This EFI does not include a custom USB port map. Port availability, USB sleep behavior, and related power management therefore have not been verified for every 7472 hardware revision; map the ports on the target laptop before treating USB or sleep behavior as optimized.

## EFI Layout

```text
EFI/
├── BOOT/BOOTx64.efi
└── OC/
	├── ACPI/       # Custom SSDTs for the Dell platform
	├── Drivers/    # OpenRuntime, OpenCanopy, HfsPlus, ResetNvramEntry
	├── Kexts/      # Hardware drivers and feature support
	└── config.plist
```

## Installation

1. Prepare a macOS Tahoe installer USB using Apple's supported method.
2. Mount the USB drive's EFI partition.
3. Copy this repository's `EFI` folder to the root of that partition, replacing its existing `EFI` folder.
4. Configure the BIOS for macOS/OpenCore use, then boot the installer from the OpenCore picker.
5. After macOS is installed, copy the same `EFI` folder to the internal drive's EFI partition.

## Important

- Generate your own SMBIOS values before using iCloud, iMessage, FaceTime, or other Apple services. Do not reuse the serial number, MLB, ROM, or UUID currently stored in `EFI/OC/config.plist`.
- Keep a backup of a known-working EFI before updating macOS, OpenCore, kexts, or BIOS settings.
- This configuration is specific to the hardware listed above. Review ACPI tables, device properties, USB mapping, and kexts before using it on a different Dell model or hardware revision.

## Credits

This EFI uses OpenCore and kexts from the Acidanthera, Voodoo, itlwm, and related Hackintosh communities. Please refer to each project's license and documentation when updating or redistributing their components.

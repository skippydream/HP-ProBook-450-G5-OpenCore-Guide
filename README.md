# HP ProBook 450 G5 (Kaby Lake R) – OpenCore notes

macOS Sequoia 15.8.4 (24H326) · OpenCore 1.0.8 · SMBIOS `MacBookPro15,2`

This repository is **documentation only**: no OpenCore binaries, no kexts, no full `config.plist`.
Build your own EFI with the [Dortania OpenCore Install Guide](https://dortania.github.io/OpenCore-Install-Guide/) (laptop → Kaby Lake section, which covers Kaby Lake R / UHD 620) and use the files and notes here for the parts that are specific to this laptop.

Contents:

| File | What it is |
| --- | --- |
| [`ACPI/SSDT-HP_4x0G5K.dsl`](ACPI/SSDT-HP_4x0G5K.dsl) | Custom SSDT, decompiled source |
| [`ACPI/SSDT-HP_4x0G5K.aml`](ACPI/SSDT-HP_4x0G5K.aml) | Same SSDT, compiled |
| [`config-snippets.plist`](config-snippets.plist) | Only the `ACPI > Add/Patch`, `DeviceProperties` and `boot-args` entries used with it (not a full config) |

## Specs

| Component | Model |
| --- | --- |
| CPU | Intel Core i7-8550U \| 8th Gen (Kaby Lake R) |
| iGPU | Intel UHD Graphics 620 (no dGPU on this unit) |
| RAM | 16 GB DDR4-2400 |
| Storage | Samsung 850 EVO M.2 250 GB (SATA) |
| Display | 15.6" Full HD |
| Audio codec | Realtek ALC256 |
| Ethernet | Realtek RTL8111 (`10EC:8168`) |
| Wi-Fi / BT | Intel Dual Band Wireless-AC 8265 (`8086:24FD`, BT `8087:0A2B`) |
| Trackpad | I2C HID |
| Card reader | Realtek RTS522A (`10EC:522A`) |
| Webcam | HP HD Camera (Chicony) |
| Fingerprint | Validity VFS495 (`138A:003F`) – unsupported |
| BIOS | HP Q85 Ver. 01.31.00 |

## BIOS settings (01.31.00)

- Enable Embedded LAN Controller
- Disable Fast Boot
- Disable Power On when AC Detected
- Disable Power On when Lid is Opened
- Disable Secure Boot
- Disable Legacy Boot
- Enable Turbo Boost
- Enable Hyperthreading
- Enable Multi Processor
- Enable VT-x
- Disable Wake on LAN
- Video Memory Size: 64MB
- Enable Runtime Power Management
- Disable Extended Idle Power States
- Enable Deep Sleep
- Disable Wake when Lid is Opened
- Disable Wake on USB
- Enable Power Control

## What works

- Graphics acceleration (UHD 620)
- Built-in keyboard with function keys, brightness keys
- Trackpad with full gestures (VoodooI2C)
- Audio: internal speakers, headphones, built-in mic
- Wi-Fi (itlwm + HeliPort), Bluetooth, Ethernet
- iMessage / FaceTime
- Webcam
- SD card reader
- Sleep / wake, battery status, CPU power management
- USB 3.0 ports

## What doesn't work / known issues

- AirDrop / Handoff / Continuity (Intel Wi-Fi card)
- Fingerprint reader (Validity VFS495)
- Wi-Fi networks are managed through the HeliPort app (itlwm), not the native Wi-Fi menu
- Hibernation off (`hibernatemode 0`); regular sleep works
- Going to sleep can take ~30 s because of a `wifip2pd` timeout (itlwm)

## Should be working, but not tested

- HDMI video/audio
- USB-C port
- Headset mic on the combo jack

## Kexts

| Kext | Version | Source |
| --- | --- | --- |
| Lilu | 1.7.2 | [acidanthera/Lilu](https://github.com/acidanthera/Lilu) |
| VirtualSMC + SMCBatteryManager, SMCProcessor, SMCLightSensor | 1.3.8 | [acidanthera/VirtualSMC](https://github.com/acidanthera/VirtualSMC) |
| WhateverGreen | 1.7.1 | [acidanthera/WhateverGreen](https://github.com/acidanthera/WhateverGreen) |
| AppleALC | 1.9.8 | [acidanthera/AppleALC](https://github.com/acidanthera/AppleALC) |
| RestrictEvents | 1.1.6 | [acidanthera/RestrictEvents](https://github.com/acidanthera/RestrictEvents) |
| VoodooPS2Controller (+ VoodooPS2Keyboard only) | 2.3.7 | [acidanthera/VoodooPS2](https://github.com/acidanthera/VoodooPS2) |
| BlueToolFixup | 2.7.2 | [acidanthera/BrcmPatchRAM](https://github.com/acidanthera/BrcmPatchRAM) |
| VoodooI2C + VoodooI2CHID | 2.9.1 / 1.0 | [VoodooI2C/VoodooI2C](https://github.com/VoodooI2C/VoodooI2C) |
| ECEnabler | 1.0.6 | [1Revenger1/ECEnabler](https://github.com/1Revenger1/ECEnabler) |
| itlwm | 2.3.0 | [OpenIntelWireless/itlwm](https://github.com/OpenIntelWireless/itlwm) |
| IntelBluetoothFirmware | 2.4.0 | [OpenIntelWireless/IntelBluetoothFirmware](https://github.com/OpenIntelWireless/IntelBluetoothFirmware) |
| RealtekRTL8111 | 3.0.4 | [Mieze/RTL8111_driver_for_OS_X](https://github.com/Mieze/RTL8111_driver_for_OS_X) |
| RealtekCardReader + RealtekCardReaderFriend | 0.9.8 / 1.0.5 | [0xFireWolf/RealtekCardReader](https://github.com/0xFireWolf/RealtekCardReader), [0xFireWolf/RealtekCardReaderFriend](https://github.com/0xFireWolf/RealtekCardReaderFriend) |
| USBPorts | – | Generated for this laptop with [Hackintool](https://github.com/benbaker76/Hackintool), see [USB map](#usb-map) |

Not used on purpose:

- `NVMeFix.kext`: this unit has a SATA SSD. Add it if yours is NVMe.
- `IntelBTPatcher.kext`: caused a kernel panic on Sequoia on this unit.
- The trackpad plugins of VoodooPS2 (the trackpad is I2C, handled by VoodooI2C).

## ACPI

### SSDT-HP_4x0G5K

One combined SSDT instead of the separate Dortania SSDTs. Everything in it is gated by `_OSI ("Darwin")` (directly or through `_STA`), except the `SMCD` device and the `USTP` name, so other OSes are not affected by the rest. What each part does:

| Part | What it does | Dortania equivalent |
| --- | --- | --- |
| `HPTE = 0` | Disables HPET | – |
| `STAS = 1` | Uses the legacy RTC instead of AWAC | SSDT-AWAC |
| `GPEN = 1`, `SDM1 = 0` | GPIO interrupt mode for the I2C trackpad | SSDT-GPI0 |
| `WOLE = 0` | Disables Wake on LAN | – |
| `_PR.PR00._DSM` `plugin-type = 1` | Native CPU power management (XCPM) | SSDT-PLUG |
| `_SB.AC._PRW` | Wake capability for the AC adapter device | – |
| `_SB.SMCD` (`FAN00000`) | Fan RPM, CPU and ambient temperature read from the EC, for monitoring tools that support this device; not required | – |
| `GFX0.PNLF` (`_UID 0x10`) | Backlight device for brightness control | SSDT-PNLF |
| `PCI0.USTP = 1` + `I2C1.TPD0.OSYS = 0x07DC` | I2C trackpad timing / OS check, works with the `USTP → XSTP` rename | – |
| `LPCB.ALS0` | Ambient light sensor device with a fixed 300 lux value, used by SMCLightSensor | SSDT-ALS0 |
| `LPCB.DMAC`, `PCI0.MCHC`, `PCI0.SRAM` | Cosmetic devices present on real Macs | SSDT-SBUS-MCHC (partly) |
| `LPCB.EC` (`ACID0001`) | Fake EC device for macOS | SSDT-EC |
| `PS2K.RMCF` + `_DSM` | VoodooPS2 keyboard config: F-key mapping (special ↔ standard) and HP OEM ID. The "Synaptics TouchPad" entry is unused, the trackpad is I2C | – |
| `_SB.USBX` | USB port power limits (3000 mA sleep/wake) | SSDT-USBX |
| `GPRW` (with rename) | Returns no wake for GPE `0x6D`, fixes instant wake after sleep | GPRW/UPRW instant wake fix |

Source: from [Baio77's EFI](https://github.com/Baio1977/HP-ProBook-450-G5-Kabylake-R), which this setup is based on. Use it only on an HP ProBook 450 G5 / 4x0 G5 with the same ACPI paths (`_SB.PCI0.I2C1.TPD0`, `_SB.PCI0.LPCB.EC0`, `_PR.PR00`): on other machines, build the Dortania SSDTs instead.

### ACPI patches (needed by the SSDT)

| Comment | Find | Replace | Why |
| --- | --- | --- | --- |
| Change Method(GPRW,2,N) to XPRW | `4750525702` | `5850525702` | Renames the OEM `GPRW` so the SSDT version is used |
| Change USTP to XSTP (I2C Patch) | `5553545008` | `5853545008` | Renames the OEM `USTP` so the SSDT value is used |

Both are in [`config-snippets.plist`](config-snippets.plist), ready to copy into `ACPI > Patch`.

## DeviceProperties

`PciRoot(0x0)/Pci(0x2,0x0)` – UHD 620:

| Key | Value | Note |
| --- | --- | --- |
| `AAPL,ig-platform-id` | `00001659` | Dortania's alternative value for HD/UHD 620 |
| `device-id` | `16590000` | Dortania's UHD 620 (Kaby Lake R) spoof |
| `framebuffer-patch-enable` / `framebuffer-stolenmem` / `framebuffer-fbmem` | `01000000` / `00003001` / `00009000` | Dortania's DVMT patch |
| `enable-hdmi-dividers-fix` | `01000000` | WhateverGreen HDMI fix |

`PciRoot(0x0)/Pci(0x1F,0x3)` – audio: `layout-id = 21` (ALC256).

## Deviations from the Dortania guide (Kaby Lake laptop)

| Setting | Dortania | Here | Reason |
| --- | --- | --- | --- |
| SMBIOS | `MacBookPro14,1` | `MacBookPro15,2` | `MacBookPro14,1` is not supported by macOS Sequoia |
| `AAPL,ig-platform-id` | `0000C087` (recommended for KBL-R) | `00001659` | Alternative value listed by Dortania |
| Booter `ProtectMemoryRegions` | YES | NO | Inherited from the base EFI |
| Booter `SyncRuntimePermissions` | NO | YES | Inherited from the base EFI |
| Kernel `CustomSMBIOSGuid` + PlatformInfo `UpdateSMBIOSMode` | NO + `Create` | YES + `Custom` | Inherited from the base EFI |
| Kernel `DisableIoMapper` | YES | NO | Inherited from the base EFI |
| Kernel `DisableRtcChecksum` | NO | YES | Inherited from the base EFI |
| Kernel `LapicKernelPanic` | NO | YES | Dortania: required on HP machines |
| Kernel `XhciPortLimit` | YES | NO | USB ports mapped with USBPorts.kext |
| Misc `SecureBootModel` | `Default` | `Disabled` | Inherited from the base EFI |
| PlatformInfo `SpoofVendor` | YES | NO | Inherited from the base EFI |
| PlatformInfo `SystemMemoryStatus` | `Auto` | `Upgradable` | Inherited from the base EFI |
| UEFI `UnblockFsConnect` | NO | YES | Dortania: needed by HP firmware |
| ACPI | Separate SSDTs | One combined SSDT | See [ACPI](#acpi) |
| `boot-args` | – | `-wegnoegpu` | Not needed on this unit (no dGPU), harmless leftover |

"Inherited from the base EFI" means the value comes from Baio77's config and has been kept because it works on this unit.

## USB map

Generated with Hackintool for SMBIOS `MacBookPro15,2`, controller `XHC`:

| Port | Number | Connector type |
| --- | --- | --- |
| HS01 | 1 | 0 (USB 2 Type-A) |
| HS02 | 2 | 9 (USB-C) |
| HS04 | 4 | 0 (USB 2 Type-A) |
| HS05 | 5 | 0 (USB 2 Type-A) |
| HS06 | 6 | 255 (internal) |
| HS07 | 7 | 255 (internal) |
| HS08 | 8 | 255 (internal) |
| SS02 | 13 | 3 (USB 3 Type-A) |
| SS04 | 15 | 3 (USB 3 Type-A) |

Map your own ports: the kext is tied to the SMBIOS and to your physical ports.

## SMBIOS

Generate your own serial, MLB and SystemUUID with [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) (`MacBookPro15,2`) and use your NIC MAC address for `ROM`, as explained in the Dortania guide.

## Credits

- [Acidanthera](https://github.com/acidanthera): OpenCore, Lilu, WhateverGreen, AppleALC, VirtualSMC, RestrictEvents, VoodooPS2, BrcmPatchRAM
- [Dortania](https://dortania.github.io/OpenCore-Install-Guide/): OpenCore Install Guide
- [OpenIntelWireless](https://github.com/OpenIntelWireless): itlwm, IntelBluetoothFirmware, [HeliPort](https://github.com/OpenIntelWireless/HeliPort)
- [VoodooI2C](https://github.com/VoodooI2C/VoodooI2C) team: VoodooI2C, VoodooI2CHID, VoodooGPIO
- [1Revenger1](https://github.com/1Revenger1/ECEnabler): ECEnabler
- [0xFireWolf](https://github.com/0xFireWolf): RealtekCardReader, RealtekCardReaderFriend
- [Mieze](https://github.com/Mieze/RTL8111_driver_for_OS_X): RealtekRTL8111
- [headkaze](https://github.com/benbaker76/Hackintool): Hackintool
- [CorpNewt](https://github.com/corpnewt/GenSMBIOS): GenSMBIOS
- [Baio77](https://github.com/Baio1977/HP-ProBook-450-G5-Kabylake-R): the original EFI this setup is based on, including `SSDT-HP_4x0G5K` and the I2C trackpad patch

## Disclosure

Updated and documented with the help of Claude (Anthropic) through Claude Code. I directed the work, reviewed every change and tested everything listed as working on my own hardware.

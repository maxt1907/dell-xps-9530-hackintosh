# Dell XPS 15 9530 — OpenCore Hackintosh

## Status

Currently running macOS Tahoe 26.7.3 (build 25G342).
Do not update — the WhateverXe WindowServer/graphics patch is pinned to this exact build.

> No real serial numbers are included. The config.plist ships with placeholder
> SMBIOS values generated with GenSMBIOS — generate your own (SystemSerialNumber,
> MLB, SystemUUID, ROM) for MacBookPro16,2 before using any Apple services.

## Hardware

| Component | Details |
|---|---|
| Model | Dell XPS 15 9530 (2023) |
| CPU | Intel Core i7-13700H (Raptor Lake-H) |
| iGPU | Intel Iris Xe, device ID `0xA7A0` |
| dGPU | NVIDIA RTX 4050 (powered off) |
| Display | 3456×2160 OLED, eDP with **DSC** (Display Stream Compression) |
| WiFi | Intel AX211 (Wifi+Bt)|
| Audio | Realtek ALC 289 |

## What's working

- ✅ Graphics acceleration with Metal 2 on the internal OLED (native 3456×2160 / HiDPI)
- ✅ USB (mapped with USBToolBox)
- ✅ Battery level and charging info
- ✅ Audio support (alcid=93, Mic input currently not working)

## What's not working

- ❌ Stable wireless connection
- ❌ Sleep / wake
- ❌ OLED brightness control (may be fixable with `-wex-edp-auxbl` + SSDT-PNLF — not tested yet)
- ❌ External displays — SST only (one external max, same as real Macs); multiple monitors over the WD19TB (MST) won't work. A single external output is untested.
- ❌ Thunderbolt
- ❌ NVIDIA GPU (no macOS driver)

## Currently in progress (Roadmap)

- Stable wifi/bluetooth support 
## Boot arguments

- `-allow3d -disablegfxfirmware` — required by WhateverXe
- `-wex-edp-keep` — keep the firmware-trained eDP link instead of re-training (set UEFI > Output > Resolution = Max)
- `-wex-edp-dsc` — adopt the firmware's DSC/joiner boot state (this is what fixes the DSC OLED)
- `gfxrst=4` — skip the slow firmware-image copy (~10 s boot pause)

## WhateverXe build

This EFI uses a DSC-capable WhateverXe build from
[vikenzo196/WhateverXe](https://github.com/vikenzo196/WhateverXe), branch `fb-norefresh`
(upstream 0.8.3 built for Raptor Lake-H Iris Xe A7A0 with a DSC OLED over eDP).
Paired with WhateverXe Graphics 0.4.4 and Lilu 1.7.3. AMFI: current builds use
AMFIAnchor + AMFIAnchorInjector; the earlier gb3u.1 build used AMFIPass 1.4.1 Mod —
use whichever your kexts match.

## Credits

- [b00t0x/WhateverXe](https://github.com/b00t0x/WhateverXe) — base (WhateverXe kext + Graphics)
- [vikenzo196/WhateverXe](https://github.com/vikenzo196/WhateverXe) — DSC / eDP work (branch `fb-norefresh`)
- [Acidanthera](https://github.com/acidanthera) — OpenCore, Lilu, VirtualSMC, WhateverGreen, AppleALC
- [OpenIntelWireless](https://github.com/OpenIntelWireless) — itlwm / Intel Wi-Fi
- [USBToolBox](https://github.com/USBToolBox) — USB port mapping
- [laobamac/SimpleHDA](https://github.com/laobamac/SimpleHDA) - Audio support on Tahoe 
## License

Configuration files (config.plist, SSDTs): MIT — see LICENSE.
Bundled components keep their own licenses (OpenCore BSD-2, Lilu / WhateverXe BSD-3, itlwm GPL-2.0, …).

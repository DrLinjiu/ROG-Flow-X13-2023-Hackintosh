# ASUS ROG Flow X13 (2023) — OpenCore EFI for macOS Sequoia/Tahoe

English | [简体中文](README_CN.md)

> ## ⚠️ Warning
>
> **This is not a plug-and-play EFI, and it comes with no warranty.**
>
> - You are expected to be comfortable with **OpenCore Auxiliary Tools (OCAT)** and **ProperTree**,
>   to understand how Hackintosh and OpenCore actually work, and to know how to edit
>   `config.plist` yourself. If you only want to copy files and hope, this EFI is not for you.
> - **Back up every important file before you start.** A bad OpenCore configuration can leave a
>   disk unbootable, and a wrong ACPI patch or device property can hang the firmware.
> - **This EFI has only ever been tested on the author's own laptop.** The model variants listed
>   below, any BIOS revision other than the one in the hardware table, and any other region's
>   configuration are untested guesses.
> - **No liability.** The author accepts no responsibility for data loss, data corruption,
>   hardware damage, voided warranties, or any other consequence of using, misusing or
>   redistributing this EFI. You use it entirely at your own risk.

OpenCore EFI for **ASUS ROG Flow X13 GV302** (Ryzen 9 7940HS / Radeon 780M / RTX 4050/4060/4070 Laptop).
Tested with **macOS Sequoia/Tahoe**.

> ⚠️ **Generate your own SMBIOS before you boot this.** The four identity fields in `OC/config.plist`
> ship as obvious placeholders (`C02XXXXXXXXX` / `XXXXXXXXXXXXXXXXX` / all-zero UUID /
> `11 22 33 44 55 66`). Apple services will not work until you replace them.
> See [Before you boot](#before-you-boot).

---

## Hardware

| Item | Model |
|---|---|
| Laptop | ASUS ROG Flow X13 (2023), board `GV302` |
| CPU | AMD Ryzen 9 7940HS (8C/16T, Zen 4) |
| iGPU | AMD Radeon 780M |
| dGPU | NVIDIA GeForce RTX 4050/4060/4070 Laptop |
| Display | 2560×1600(dGPU) 1920x1200(iGPU Only) |
| Storage | WD SN740 NVMe |
| Wi-Fi | MediaTek MT7922 |
| Bluetooth | MediaTek MT7922 |
| Audio | Realtek ALC294 + **2× Cirrus Logic CS35L41** (I2C smart amps) |
| USB | 1xUSB-A , 2xUSB-C |

This EFI is configured for the **discrete-GPU path**: MUX set to dGPU-direct in Armoury Crate,
NVIDIA driver = [NullMoth](https://github.com/nullmoth/nvidia-macos-driver).

---

### Hardware Specs

2023 ROG Flow X13 has 2 specs and only tested on the first spec：

| Specs | dGPU | Display |
|---|---|---|
| dGPU | RTX 4050/4060/4070 Laptop | 2560×1600 165Hz |
| iGPU Only | Doesn't exist | **1920×1200 120Hz** |

- **iGPU Only Spec**：Must use [Experimental](#experimental) nullarc，and **DO NOT ENABLE** `SMCNvidiaGPU`、**DO NOT USE** NullMoth boot-args. Display 1920×1200 120Hz, HiDPI not tested yet.

---

## Status

**Tested systems**

| macOS | Status | Notes |
|---|---|---|
| Tahoe 26.x | tested | needs `AppleHDA` restored (OCLP or SimpleHDA) |
| Sequoia 15.x | tested | works as shipped, **no OCLP needed** |

**Working**

- Internal display, display brightness (slider / Control Centre)
- Internal speakers + 3.5 mm headphones + microphone
- Keyboard, touchpad
- USB (see `XhciNudge` below), USB-C data
- Wi-Fi + Bluetooth
- Battery, charging state, battery percentage

**Not tested** (maybe not work)

- iGPU-only operation with NullArc
- Sleep / wake over many cycles
- Battery life / power management tuning
- XG Mobile external GPU dock + USB4 external GPU dock
- AirDrop and Handoff — replace new version of AirportMtkWlan
- Touchscreen and stylus (not measured here)

**Known problems**

- **USB4** — not working
- **External display via dGPU** — not working
- **Fn brightness keys in dGPU-direct mode** — see below [Fn Brightness Keys](#fn-brightness-keys)

---

## Before you boot

### 1. BIOS

- **Secure Boot: Disabled**
- **Display mode** (Armoury Crate / BIOS):
  - discrete GPU only → set **`dGPU only`**
  - integrated GPU → set **`Dynamic`**

### 2. Generate your own SMBIOS

Use [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) (or OCAT → PlatformInfo).
The model must be **`MacBookPro16,2`**, then fill these four fields in
`PlatformInfo → Generic`:

| Field | Length | Notes |
|---|---|---|
| `SystemSerialNumber` | 12 chars | use the generated serial |
| `MLB` | 17 chars | board serial |
| `SystemUUID` | 36 chars | leave as all-zero and let OpenCore generate, or paste one |
| `ROM` | 6 bytes | your NIC MAC address as hex |

Never reuse someone else's serial — Apple can and does blacklist duplicated serials.

---

## Experimental

### Integrated GPU: NullArc — **experimental, not recommended**

[NullArc](https://github.com/luuumi-dev/nullarc) is the only way to get Metal on the 780M, and it
did work on this machine, but treat it as experimental:

- **Tahoe only.** NullArc does not work on Sequoia — there the iGPU stays unaccelerated
- It requires `amfi=0x80 amfi_get_out_of_my_way=0x1`, i.e. **system-wide signature enforcement off**
- Acceleration is fragile: after a failed boot the driver can disable itself permanently, and
  recovering needs a full power cycle, not a reboot

To switch this EFI to the iGPU path, change exactly these four things and leave the rest alone:

| Where | Change |
|---|---|
| Armoury Crate / BIOS | display mode → `Dynamic` |
| `DeviceProperties → PciRoot(0x0)/Pci(0x8,0x1)/Pci(0x0,0x0)` | add `device-id` = `00190000` (this EFI ships that node empty) |
| `Kernel → Add` | enable `PhxBringup.kext` **and disable `WhateverGreen.kext`** |
| `boot-args` | **remove `-gfxrst=4`**, **add `phxdebug=1`** |

Why those two edits: `WhateverGreen` claims the framebuffer and fights `PhxAMDFB` for it, and
`-gfxrst=4` is a WhateverGreen-era reset that interferes with NullArc's own GPU handling.
`phxdebug=1` is not optional either — NullArc's `install.sh` refuses to run when it is missing
from `boot-args`, and without it you get no `phxboot` diagnostics.

Then follow NullArc's `install.sh` for the user-space part. Everything else here already matches
a working NullArc install.

### AMD virtualisation

Anything on macOS that leans on **Hypervisor.framework** — Docker Desktop, UTM, VMware, VirtualBox —
is **not supported by this EFI**:

- macOS's virtualisation layer is written for Intel VT-x; on AMD something has to bridge AMD-V / SVM
  into it first
- community work derived from projects like RyzenHV exists, but it is early, and it has to be added
  yourself as a kext or a kernel patch
- this EFI ships **no virtualisation kext and no kernel patch for it**, and none of it was verified on
  this machine

If you want to try it, `SVM Mode` / `AMD-V` must stay **enabled** in BIOS.
**Do not touch the IOMMU toggle for this** — with IOMMU switched off this laptop will not even boot
Windows.

---

## What is unusual in this EFI

### Internal speakers: `CirrusAudioFixup` + a **custom** `VoodooI2C`

The internal speakers on this machine are not wired to the ALC294's analog outputs. They are
driven by **two Cirrus Logic CS35L41 amplifiers on I2C** (`\_SB.I2CD`, addresses `0x40`/`0x41`).
Without a driver for those amps macOS stays silent — headphones work, speakers do not.

- `CirrusAudioFixup.kext` — **v1.2.1**, byte-identical to the official
  [v1.2.1 release](https://github.com/hoaug-tran/CirrusAudioFixup/releases/tag/v1.2.1)
  (`CirrusAudioFixup-1.2.1-RELEASE.zip`; `Contents/MacOS/CirrusAudioFixup` = 1,066,848 B,
  sha256 `c7ff2edc…`). This is the first release that carries the `10431533` board tuning —
  **1.2.0 and older will not work on this machine.**
- `VoodooI2C.kext` — **do not replace this with upstream.** It is built from the `main` branch of
  [hoaug-tran/VoodooI2C](https://github.com/hoaug-tran/VoodooI2C), which adds the
  `VoodooI2CTransferToAddress` bridge that `CirrusAudioFixup` uses. Upstream VoodooI2C (and the
  fork's `master` branch) do not have it; with those builds the amp driver never finishes
  starting and you get silence with **no error message at all**. It is shipped here because that
  fork has no release yet; its `CFBundleVersion` is still `2.9.1`, so the only way to tell the
  builds apart is the symbol:
  `strings VoodooI2C.kext/Contents/MacOS/VoodooI2C | grep VoodooI2CTransferToAddress`
- `alcid=21` is passed in `boot-args` for AppleALC's speaker layout.

If the speakers are silent after an update, check
`ioreg -lw0 -p IOService -r -c CirrusAudioFixup | grep Driver_Verdict` — you want `READY_DSP`.

### Audio: Tahoe needs AppleHDA, Sequoia does not

On **Sequoia**, `AppleHDA.kext` is present and working, AppleALC attaches normally, and the
speakers work with nothing else installed.

On **Tahoe** there is no usable `AppleHDA.kext` for this setup any more, so AppleALC has nothing
to attach to. Pick one:

- Restore `AppleHDA` with [OpenCore Legacy Patcher](https://github.com/dortania/OpenCore-Legacy-Patcher), **or**
- Use [laobamac/SimpleHDA](https://github.com/laobamac/SimpleHDA)

### `XhciNudge.kext`

Fixes the AMD Zen 4 xHCI stall where the keyboard and touchpad report in 2–3 second bursts
instead of continuously. Enabled together with `xhcinudge=1` in `boot-args`.

### `SSDT-ALIBFix.aml` + the `ALIB to XLIB` ACPI patch

The firmware's own AML is broken here: `\_SB.ALIB` is really a 10-argument method inside the AMD
SSDT, while the DSDT declares it as a 2-argument external, so every call logs
`AE_AML_NO_RETURN_VALUE` and USB-C charging state cannot be read.

This EFI fixes it in two halves that **must both stay enabled**:

1. `ACPI → Patch`: rename the firmware's `Method(ALIB, 10)` to `XLIB`
   (`TableSignature = SSDT`, `OemTableId = AmdTable`)
2. `ACPI → Add`: `SSDT-ALIBFix.aml` supplies a harmless `Method(ALIB, 2) { Return(0) }`

`_PSR` still reads the EC's `ACPS` bit and returns it, so battery/AC detection works normally.

### Other components

| Kext | Why |
|---|---|
| `AirportMtkWlanTahoe.kext` / `…Sequoia.kext` | MediaTek MT7922 Wi-Fi, **v2.3.6**, by [Arxusion](https://github.com/Arxusion/AirportMtkWlan) — two builds gated by `MinKernel`/`MaxKernel`. Its bundle id is still `com.flxxxxddd.AirportMtkWlan`, inherited from the original project |
| `SimpleMtkBtFw.kext` / `SimpleMtkBtPatcher.kext` | MT7922 Bluetooth (laobamac) |
| `USBMap.kext` | USB port map for this specific board — **regenerate before reusing on another machine** |
| `SMCNvidiaGPU.kext` | NVIDIA GPU SMC sensors (NullMoth) |
| `AsusSMC.kext` + `BrightnessKeys.kext` | ASUS EC extras, keyboard brightness keys |
| `IntelMKLFixup.kext` | Intel MKL shim for apps that expect it |
| `AMFIPass.kext` | lets AMFI stay partly relaxed without breaking other things |
| `WhateverGreen.kext` | required by the NVIDIA path |

### Fn brightness keys

In **dGPU-direct mode the Fn brightness keys do nothing.** The ACPI brightness methods live under
the iGPU (`\_SB.PCI0.GP17.VGA_.LCD_`), and the iGPU is off in that mode.

Use the Control Centre slider, or map a shortcut in
**System Settings → Keyboard → Keyboard Shortcuts → Display**.

---

## Credits

- [OpenCore](https://github.com/acidanthera/OpenCorePkg) & the Acidanthera kexts
- [NullMoth](https://github.com/nullmoth/nvidia-macos-driver) — NVIDIA driver for this laptop
- [NullArc](https://github.com/luuumi-dev/nullarc) — 780M Metal driver (experimental)
- [hoaug-tran/CirrusAudioFixup](https://github.com/hoaug-tran/CirrusAudioFixup) — CS35L41 smart amps
- [hoaug-tran/VoodooI2C](https://github.com/hoaug-tran/VoodooI2C) — custom build with the addressed-transfer bridge
- [laobamac](https://github.com/laobamac) — SimpleHDA, SimpleMtkBt
- [Arxusion/AirportMtkWlan](https://github.com/Arxusion/AirportMtkWlan) — MediaTek MT7922 Wi-Fi (GPL-3.0)

Each kext keeps its own license; see the `LICENSE` inside every `.kext`.

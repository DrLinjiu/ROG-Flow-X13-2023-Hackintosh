# 第三方组件与许可

本仓库 `EFI/` 目录打包了多个第三方组件。**它们各自保留自己的许可证，本仓库不对它们重新授权。**

如果你只是自己装机使用，这一页可以跳过；如果你要再分发这个 EFI（转发、放进自己的仓库、做成整合包），请先看一下下面的表。

---

## 一句话结论

| 你的用途 | 是否允许 |
|---|---|
| 自己装机 | 可以 |
| 转发给别人 / 写进教程 | 可以，但请保留本文件并注明来源 |
| 卖钱、做付费整合包、随整机加价出售 | **不可以** |

不允许的原因见下面的 PolyForm Noncommercial 组件 —— 本 EFI 打包了其中三个。

---

## 本仓库作者原创的部分

`OC/config.plist`、`README.md`、`README_CN.md`、`LICENSE`、本文件：MIT，见 [LICENSE](LICENSE)。

`ACPI/SSDT-ALIBFix.aml` 与 `ACPI -> Patch` 里的 `ALIB to XLIB` 这一对，思路与实现来自 NullMoth 的 1401，不是原创，属性随 NullMoth 的许可。

---

## 内核扩展（`EFI/OC/Kexts/`）

| 组件 | 上游 | 许可证 |
|---|---|---|
| `Lilu.kext` `VirtualSMC.kext` `SMCBatteryManager.kext` `SMCLightSensor.kext` `AppleALC.kext` `WhateverGreen.kext` `RestrictEvents.kext` `BrightnessKeys.kext` `NVMeFix.kext` | [Acidanthera](https://github.com/acidanthera) | BSD-3-Clause |
| `AMDRyzenCPUPowerManagement.kext` `SMCAMDProcessor.kext` | [trulyspinach/SMCAMDProcessor](https://github.com/trulyspinach/SMCAMDProcessor) | BSD-3-Clause |
| `AsusSMC.kext` | [hieplpvip/AsusSMC](https://github.com/hieplpvip/AsusSMC) | MIT |
| `AMFIPass.kext` `USBToolBox.kext` `UTBMap.kext` `UTBDefault.kext` `USBMap.kext` | [dhinakg](https://github.com/dhinakg) / [USBToolBox/kext](https://github.com/USBToolBox/kext) | 见上游 |
| `AppleMCEReporterDisabler.kext` `BlueToolFixup.kext` | xlnc / Acidanthera | 见上游 |
| `IntelMKLFixup.kext` | [whatdahopper/IntelMKLFixup](https://github.com/whatdahopper/IntelMKLFixup) | 见上游 |
| `VoodooI2C.kext` `VoodooI2CHID.kext` | [alexandred/VoodooI2C](https://github.com/alexandred/VoodooI2C)（本 EFI 为 hoaug-tran fork 的 `main` 分支构建） | **GPL-3.0** |
| `AirportMtkWlanTahoe.kext` `AirportMtkWlanSequoia.kext` | [Arxusion/AirportMtkWlan](https://github.com/Arxusion/AirportMtkWlan) | **GPL-3.0** |
| `CirrusAudioFixup.kext` | [hoaug-tran/CirrusAudioFixup](https://github.com/hoaug-tran/CirrusAudioFixup) | **自定义非商业许可**，原文见包内 `Contents/Resources/LICENSE.cirrus` |
| `SMCNvidiaGPU.kext` `NMKbdBacklight.kext` | [NullMoth](https://github.com/nullmoth/nvidia-macos-driver) | **PolyForm Noncommercial 1.0.0** |
| `PhxBringup.kext` | [NullArc](https://github.com/luuumi-dev/nullarc) | **PolyForm Noncommercial 1.0.0**（部分 MIT / GPL-2.0） |
| `SimpleMtkBtFw.kext` `SimpleMtkBtPatcher.kext` | [laobamac](https://github.com/laobamac) | 见上游 |
| `XhciNudge.kext` | 来源为 mechrevo 无界14Pro 的公开 EFI，作者未标明许可 | **未知** |

## 引导器、驱动与资源

| 组件 | 上游 | 许可证 |
|---|---|---|
| `OC/OpenCore.efi` `BOOT/bootx64.efi` `OpenRuntime.efi` `OpenCanopy.efi` `ResetNvramEntry.efi` `OpenVariableRuntimeDxe.efi` `apfs_aligned.efi` | [acidanthera/OpenCorePkg](https://github.com/acidanthera/OpenCorePkg) | BSD-3-Clause |
| `HfsPlus.efi` | Apple 引导链（third-party redistribution） | 见上游 |
| `OC/Resources/`（图标、字体） | [acidanthera/OcBinaryData](https://github.com/acidanthera/OcBinaryData) | BSD-3-Clause |

---

## 关于 GPL-3.0 的两个组件

`VoodooI2C`（含本 EFI 用的定制构建）与 `AirportMtkWlan` 是 **GPL-3.0**。GPL-3.0 要求分发二进制时同时提供对应源码。

这里的做法是在本文件里给出源码位置，属于常见的简化处理：

- `VoodooI2C.kext` —— 定制构建，含 `VoodooI2CTransferToAddress` 桥接接口，源码来自
  [hoaug-tran/VoodooI2C](https://github.com/hoaug-tran/VoodooI2C) 的 `main` 分支
  （上游为 [alexandred/VoodooI2C](https://github.com/alexandred/VoodooI2C)）
- `AirportMtkWlan*.kext` —— 源码见 [Arxusion/AirportMtkWlan](https://github.com/Arxusion/AirportMtkWlan)
  对应 release `v2.3.6`

如果你要做正式分发（放在公开仓库里长期提供下载），更稳妥的做法是把这两份源码一并放进 release 附件，或在该 release 页面上同时提供源码包链接。

---

## 未确证的许可

下面几个组件我无法从公开信息里确认许可证，表里标成「见上游」或「未知」。如果你要认真分发，请先去上游仓库确认：

- `AMFIPass.kext`、`USBToolBox.kext`、`UTBMap.kext`、`UTBDefault.kext`、`USBMap.kext`（dhinakg / USBToolBox）
- `AppleMCEReporterDisabler.kext`（xlnc）、`BlueToolFixup.kext`（Acidanthera）
- `IntelMKLFixup.kext`（whatdahopper）
- `SimpleMtkBtFw.kext`、`SimpleMtkBtPatcher.kext`（laobamac）
- `XhciNudge.kext` —— **许可未知**，来自 mechrevo 无界14Pro 的公开 EFI，作者未声明

---

## 上游链接汇总

- OpenCore: https://github.com/acidanthera/OpenCorePkg
- Acidanthera kexts: https://github.com/acidanthera
- NullMoth（独显驱动，**未**打包在本仓库，需另行安装）: https://github.com/nullmoth/nvidia-macos-driver
- NullArc（核显 Metal 驱动，实验性）: https://github.com/luuumi-dev/nullarc
- VoodooI2C: https://github.com/alexandred/VoodooI2C
- AirportMtkWlan: https://github.com/Arxusion/AirportMtkWlan
- CirrusAudioFixup: https://github.com/hoaug-tran/CirrusAudioFixup
- AsusSMC: https://github.com/hieplpvip/AsusSMC
- SMCAMDProcessor: https://github.com/trulyspinach/SMCAMDProcessor
- USBToolBox: https://github.com/USBToolBox/kext
- SimpleHDA / SimpleMtkBt: https://github.com/laobamac
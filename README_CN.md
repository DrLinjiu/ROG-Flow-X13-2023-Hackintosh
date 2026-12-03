# 华硕 ROG 幻13（2023）— macOS Sequoia/Tahoe OpenCore EFI

[English](README.md) | 简体中文

> ## ⚠️ 警告
>
> **这不属于开箱即用的 EFI，也不提供任何担保。**
>
> - 你需要**熟练使用 OpenCore Auxiliary Tools（OCAT）和 ProperTree**，了解黑苹果与 OpenCore 的工作原理，并且**会自己修改 `config.plist`**。如果你只打算拷文件碰运气，这份 EFI 不适合你。
> - **动手前请备份所有重要文件。** 一份错误的 OpenCore 配置可以让磁盘无法启动，一个错误的 ACPI 补丁或设备属性可以让固件直接卡死。
> - **这份 EFI 只在作者本人的机器上测试过。** 下面列出的其他机型变体、硬件表之外的 BIOS 版本，以及其他地区的配置，都属于未经验证的推测。
> - **作者不负任何责任。** 因使用、误用或转发本 EFI 造成的任何数据丢失、数据损坏、硬件损坏、保修失效或其他后果，作者一概不承担责任。使用风险由你自行承担。

适用于 **ASUS ROG 幻13 GV302**（Ryzen 9 7940HS / Radeon 780M / RTX 4050/4060/4070 Laptop）的 OpenCore EFI。
实测系统：**macOS Sequoia/Tahoe**。

> ⚠️ **启动前必须先自己生成三码。** 仓库里 `OC/config.plist` 的四个身份字段都是明显的占位符
> （`C02XXXXXXXXX` / `XXXXXXXXXXXXXXXXX` / 全零 UUID / `11 22 33 44 55 66`），不替换的话 iCloud、
> iMessage、App Store 等全部不可用。详见 [动手之前](#动手之前)。

---

## 硬件

| 项目 | 型号 |
|---|---|
| 笔记本 | ASUS ROG 幻13（2023），主板 `GV302` |
| CPU | AMD Ryzen 9 7940HS（8C/16T，Zen 4） |
| 核显 | AMD Radeon 780M |
| 独显 | NVIDIA GeForce RTX 4050/4060/4070 Laptop |
| 内屏 | 2560×1600 165Hz / 1920x1200 120Hz |
| 内存 | 16/32GB LPDDR5 6400MHz |
| 硬盘 | WD SN740 NVMe |
| 无线 | MediaTek MT7922 |
| 蓝牙 | MediaTek MT7922（走 USB） |
| 音频 | Realtek ALC294 + **2 颗 Cirrus Logic CS35L41**（I2C 智能功放） |
| 接口 | 1xXG显卡坞接口（包含USB-C），1xUSB-A ，1xUSB4， 1xMicroSD， 1xHDMI， 1x3.5mm耳机插座 |

这份 EFI 走的是**独显路线**：奥创中心里把显卡模式切成独显直连，NVIDIA 驱动用
[NullMoth](https://github.com/nullmoth/nvidia-macos-driver)。

### 机型变体

这一代幻13 一共出过两个配置，本仓库只在第一行那台上实测过：

| 配置 | 独显 | 内屏 |
|---|---|---|
| GV302（本机） | RTX 4050/4060/4070 Laptop | 2560×1600 165Hz |
| 纯核显版 | 无 | **1920×1200 120Hz** |

- **纯核显版**：必须按 [实验性项目](#实验性项目) 那一节改成核显路线，并且**不要**启用 `SMCNvidiaGPU`、也不要用 NullMoth 那一串 boot-args。屏幕是 1920×1200 120Hz，HiDPI没有测试过。

---

## 状态

**已实测系统**

| 系统 | 状态 | 说明 |
|---|---|---|
| Tahoe 26.x | 已实测 | 需要恢复 `AppleHDA`（OCLP 或 SimpleHDA） |
| Sequoia 15.x | 已实测 | 开箱可用，**不需要 OCLP打补丁** |

**可用**

- 内屏显示、亮度调节（系统滑块 / 控制中心）
- 内置扬声器、3.5 mm 耳机、麦克风
- 键盘、触摸板
- USB（见下面的 `XhciNudge`）、USB-C 数据传输
- Wi-Fi、蓝牙
- 电池、充电状态、电量百分比
- 硬件视频解码（HEVC 可用；独显路线下 H.264 不支持）

**未测试**（可能不工作）

- 纯核显 + NullArc 运行
- 睡眠 / 唤醒的长期稳定性
- 续航、功耗调优
- XG Mobile 显卡坞 + USB4外接显卡
- AirDrop和Handoff —— 可以尝试更换新版本的 AirportMtkWlan ，本人未实测
- 触摸屏与手写笔（本人未实测）

**已知限制**

- **USB4** —— 不可用
- **通过独显输出到外接屏幕** —— 不可用
- **独显直连模式下 Fn 亮度键无效** —— 见下文[Fn亮度键](#fn-亮度键)

---

## 动手之前

### 1. BIOS

- **Secure Boot（安全启动）：关闭**
- **显卡模式**（奥创中心或 BIOS）：
  - 只用独显 → 选 **`仅 dGPU`**（dGPU only）
  - 用核显 → 选 **`动态`**（Dynamic）

### 2. 生成你自己的三码

用 [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS)（或 OCAT 的 PlatformInfo 页），
机型必须是 **`MacBookPro16,2`**，然后把下面四项填进 `PlatformInfo → Generic`：

| 字段 | 长度 | 说明 |
|---|---|---|
| `SystemSerialNumber` | 12 位 | 生成的序列号 |
| `MLB` | 17 位 | 主板序列号 |
| `SystemUUID` | 36 位 | 可以留全零让 OpenCore 自己生成，也可以自己填一个 |
| `ROM` | 6 字节 | 你网卡的 MAC 地址，写成十六进制 |

**千万不要用别人的序列号。** Apple 会封禁被重复使用的序列号，用的人多了会一起失效。

---

## 实验性项目

### 核显：NullArc —— **实验性，不建议使用**

[NullArc](https://github.com/luuumi-dev/nullarc) 是目前 780M 上跑 Metal 的唯一办法，
在这台机器上曾测试可用，但请把它当成实验品：

- **只支持 Tahoe。** NullArc 在 Sequoia 上跑不起来 —— 在 Sequoia 上核显只能无加速运行
- 它要求 `amfi=0x80 amfi_get_out_of_my_way=0x1`，也就是**全系统关闭签名校验**
- 加速很不稳定：一次启动失败后驱动可能永久自我禁用，而且**必须彻底断电**才能恢复，重启没用

要把这份 EFI 改成核显路线，只改下面四处，其余一律不动：

| 位置 | 改成 |
|---|---|
| 奥创中心 / BIOS | 显卡模式 → `动态`（Dynamic） |
| `DeviceProperties → PciRoot(0x0)/Pci(0x8,0x1)/Pci(0x0,0x0)` | 加 `device-id` = `00190000`（这份 EFI 里该节点是空的） |
| `Kernel → Add` | 启用 `PhxBringup.kext`，**并关掉 `WhateverGreen.kext`** |
| `boot-args` | **删掉 `-gfxrst=4`**，**加上 `phxdebug=1`** |

为什么要这么改：`WhateverGreen` 会去抢 framebuffer，和 `PhxAMDFB` 互相冲突；
`-gfxrst=4` 是 WhateverGreen 时代的硬件复位参数，会干扰 NullArc 自己的 GPU 处理；
`phxdebug=1` 也不是可选项 —— NullArc 的 `install.sh` 在 `boot-args` 里找不到它就拒绝执行，
没有它也看不到 `phxboot` 的诊断输出。

然后按 NullArc 的 `install.sh` 装用户态部分。其余配置已经和一份能工作的 NullArc 安装一致。

### AMD 虚拟化

在 macOS 里跑 Docker Desktop、UTM、VMware、VirtualBox 这类**依赖 Hypervisor.framework** 的软件，
这份 EFI **没有做任何支持**：

- macOS 的虚拟化层是按 Intel 的 VT-x 写的，AMD 平台需要额外把 AMD-V / SVM 桥接过去
- 社区有从 RyzenHV 一类项目衍生的方案，但都还很早期，而且要以 kext 或内核补丁的形式自己加
- 这份 EFI 里 **不含任何虚拟化相关的 kext 或补丁**，也没在这台机器上验证过

如果你想试，前提是 BIOS 里 `SVM Mode` / `AMD-V` 保持 **开启**。
**不要为了这个去动 BIOS 的 IOMMU 开关** —— 这台机器关掉 IOMMU 之后连 Windows 都进不去。

---

## 这份 EFI 里几个特殊的部分

### 内置扬声器：`CirrusAudioFixup` + **定制版** `VoodooI2C`

这台机器的内置扬声器并没有接在 ALC294 的模拟输出上，而是由 **两颗挂在 I2C 上的
Cirrus Logic CS35L41 功放**驱动（`\_SB.I2CD`，地址 `0x40` / `0x41`）。
macOS 没有功放驱动时，耳机有声、喇叭完全没声。

- `CirrusAudioFixup.kext` —— **v1.2.1**，与官方
  [v1.2.1 release](https://github.com/hoaug-tran/CirrusAudioFixup/releases/tag/v1.2.1)
  的 `CirrusAudioFixup-1.2.1-RELEASE.zip` **逐字节相同**
  （`Contents/MacOS/CirrusAudioFixup` = 1,066,848 B，sha256 `c7ff2edc…`）。
  这是**第一个**内置 `10431533` 这块板子调音资源的版本 ——
  **1.2.0 及更早在这台机器上不会出声。**
- `VoodooI2C.kext` —— **不要换成上游版本。** 它是
  [hoaug-tran/VoodooI2C](https://github.com/hoaug-tran/VoodooI2C) 的 `main` 分支构建，
  里面多了 `CirrusAudioFixup` 要用的 `VoodooI2CTransferToAddress` 桥接接口。
  上游 VoodooI2C 以及那个 fork 的 `master` 分支都没有它 —— 用那些版本，功放驱动会**永远卡在
  启动阶段，而且一个字的报错都不会有**。
  之所以随 EFI 一起发，是因为那个 fork 至今没有 release；它的 `CFBundleVersion` 仍然是 `2.9.1`，
  和上游一模一样，只能靠符号来分辨：
  `strings VoodooI2C.kext/Contents/MacOS/VoodooI2C | grep VoodooI2CTransferToAddress`
- `boot-args` 里带 `alcid=21`，对应 AppleALC 的扬声器布局。

如果更新后喇叭又没声了，先看这一行：

```bash
ioreg -lw0 -p IOService -r -c CirrusAudioFixup | grep Driver_Verdict
```

正常应该是 `READY_DSP`。

### 音频：Tahoe 要补 AppleHDA，Sequoia 不用

**Sequoia** 自带可用的 `AppleHDA.kext`，AppleALC 可以正常挂载，扬声器开箱即用，不需要额外装任何东西。

**Tahoe** 相反，它已经不再提供可用的 `AppleHDA.kext`，AppleALC 没有可以挂载的对象。二选一：

- 用 [OpenCore Legacy Patcher](https://github.com/dortania/OpenCore-Legacy-Patcher) 打补丁恢复 `AppleHDA`
- 或者用 [laobamac/SimpleHDA](https://github.com/laobamac/SimpleHDA)

### `XhciNudge.kext`

修复 AMD Zen 4 平台上 xHCI 的卡顿问题：键鼠输入不再每隔 2–3 秒一次性上报一批，而是连续的。
需要和 `boot-args` 里的 `xhcinudge=1` 配套使用。

### `SSDT-ALIBFix.aml` + `ALIB to XLIB` 补丁

这台机器的固件 AML 本身是有问题的：`\_SB.ALIB` 在 AMD 的 SSDT 里其实是 **10 个参数**的方法，
而 DSDT 里把它声明成 **2 个参数**的外部方法，于是每一次调用都会报
`AE_AML_NO_RETURN_VALUE`，并且导致 USB-C 充电状态检测不到。

这份 EFI 用**两半**来修，**两半必须同时保持启用**：

1. `ACPI → Patch`：把固件里的 `Method(ALIB, 10)` 改名成 `XLIB`
   （`TableSignature = SSDT`，`OemTableId = AmdTable`）
2. `ACPI → Add`：`SSDT-ALIBFix.aml` 补上一个无害的 `Method(ALIB, 2) { Return(0) }`

`_PSR` 本身仍然会去读 EC 的 `ACPS` 位并原样返回，所以电池 / 电源检测完全正常。

### 其它组件

| kext | 作用 |
|---|---|
| `AirportMtkWlanTahoe.kext` / `…Sequoia.kext` | MT7922 无线网卡，**v2.3.6**，作者 [Arxusion](https://github.com/Arxusion/AirportMtkWlan)；两个版本靠 `MinKernel` / `MaxKernel` 分流。它的 bundle id 仍是 `com.flxxxxddd.AirportMtkWlan`，是沿用原项目的，属正常现象 |
| `SimpleMtkBtFw.kext` / `SimpleMtkBtPatcher.kext` | MT7922 蓝牙（laobamac） |
| `USBMap.kext` |  USB 端口映射 |
| `SMCNvidiaGPU.kext` | 独显的 SMC 传感器（NullMoth） |
| `AsusSMC.kext` + `BrightnessKeys.kext` | 华硕 EC 扩展、键盘亮度键 |
| `IntelMKLFixup.kext` | 给需要 Intel MKL 的程序做兼容垫片 |
| `AMFIPass.kext` | 在不破坏其它功能的前提下部分放宽 AMFI |
| `WhateverGreen.kext` | 占位符 |

### Fn 亮度键

**独显直连模式下，Fn 亮度键没有任何作用。** 因为这套 ACPI 亮度方法挂在核显下面
（`\_SB.PCI0.GP17.VGA_.LCD_`），而独显直连时核显是关闭的。

改用**控制中心**的亮度滑块，或者在
**系统设置 → 键盘 → 键盘快捷键 → 显示器** 里自己映射一组快捷键。

---

## 致谢

- [OpenCore](https://github.com/acidanthera/OpenCorePkg) 与 Acidanthera 系列 kext
- [NullMoth](https://github.com/nullmoth/nvidia-macos-driver) —— 本机独显驱动
- [NullArc](https://github.com/luuumi-dev/nullarc) —— 780M 的 Metal 驱动（实验性）
- [hoaug-tran/CirrusAudioFixup](https://github.com/hoaug-tran/CirrusAudioFixup) —— CS35L41 智能功放
- [hoaug-tran/VoodooI2C](https://github.com/hoaug-tran/VoodooI2C) —— 定制用于CirrusAudioFixup
- [laobamac](https://github.com/laobamac) —— SimpleHDA、SimpleMtkBt
- [Arxusion/AirportMtkWlan](https://github.com/Arxusion/AirportMtkWlan) —— MediaTek MT7922 无线网卡（GPL-3.0）

每个 kext 保留自己的许可证，具体见各 `.kext` 内部的 `LICENSE`。

# Kext 清单与来源

> 版本号取自本机各 kext `Contents/Info.plist` 的 `CFBundleShortVersionString`；未标注版本的为 kext 本身未填版本号。
> 本仓不打包 kext 二进制；下表版本为**本机实测可用版本**，下载请到对应作者 / 官方仓库核对最新版本与兼容性。

## 基础框架 / SMC / 电源

| Kext | 版本 | Bundle Identifier | 作用 | 作者 / 来源 |
|---|---|---|---|---|
| Lilu | 1.7.2 | as.vit9696.Lilu | 内核补丁基础库，多数补丁依赖 | Acidanthera · [acidanthera/Lilu](https://github.com/acidanthera/Lilu) |
| VirtualSMC | 1.3.8 | as.vit9696.VirtualSMC | 仿冒 SMC 控制器 | Acidanthera · [acidanthera/VirtualSMC](https://github.com/acidanthera/VirtualSMC) |
| SMCBatteryManager | 1.3.8 | ru.usrsse2.SMCBatteryManager | 电池电量 / 电源管理 | VirtualSMC 附带 |
| SMCProcessor | 1.3.8 | as.vit9696.SMCProcessor | CPU 温度 / 电源状态 | VirtualSMC 附带 |
| SMCLightSensor | 1.3.8 | ru.usrsse2.SMCLightSensor | 光线传感器 | VirtualSMC 附带 |
| SMCSuperIO | 1.3.8 | ru.joedm.SMCSuperIO | 风扇 / 硬件监测 | VirtualSMC 附带 |
| SMCDellSensors | 1.3.8 | as.lvs1974.SMCDellSensors | 戴尔机器传感器 / 风扇调校 | lvs1974 · [lvs1974/SMCDellSensors](https://github.com/lvs1974/SMCDellSensors) |
| ECEnabler | 1.0.4 | com.1Revenger1.ECEnabler | 嵌入式控制器（EC）读写使能 | 1Revenger1 · [1Revenger1/ECEnabler](https://github.com/1Revenger1/ECEnabler) |
| CpuTscSync | 1.1.0 | org.lvs1974.driver.CpuTscSync | 多核心 TSC 同步 | lvs1974 · [lvs1974/CpuTscSync](https://github.com/lvs1974/CpuTscSync) |
| HibernationFixup | 1.4.9 | as.lvs1974.HibernationFixup | 休眠 / 睡眠唤醒修复 | lvs1974 · [lvs1974/HibernationFixup](https://github.com/lvs1974/HibernationFixup) |

## 显卡 / 声卡 / 存储

| Kext | 版本 | Bundle Identifier | 作用 | 作者 / 来源 |
|---|---|---|---|---|
| WhateverGreen | 1.7.1 | as.vit9696.WhateverGreen | 核显 / 帧缓冲补丁 | Acidanthera · [acidanthera/WhateverGreen](https://github.com/acidanthera/WhateverGreen) |
| AppleALC | 1.9.8 | as.vit9696.AppleALC | 声卡仿冒（ALC225，layout-id 30） | Acidanthera · [acidanthera/AppleALC](https://github.com/acidanthera/AppleALC) |
| NVMeFix | 1.1.1 | org.acidanthera.NVMeFix | NVMe 电源 / 性能修复 | Acidanthera · [acidanthera/NVMeFix](https://github.com/acidanthera/NVMeFix) |

## USB 映射

| Kext | 版本 | Bundle Identifier | 作用 | 作者 / 来源 |
|---|---|---|---|---|
| USBToolBox | — | com.dhinakg.USBToolBox.kext | USB 映射工具框架 | dhinakg · [dhinakg/USBToolBox](https://github.com/dhinakg/USBToolBox) |
| UTBMap | 1.1 | com.dhinakg.USBToolBox.map | 本机 USB 端口映射表 | dhinakg · [dhinakg/USBToolBox](https://github.com/dhinakg/USBToolBox) |

## 无线 / 蓝牙

| Kext | 版本 | Bundle Identifier | 作用 | 作者 / 来源 |
|---|---|---|---|---|
| AirportItlwm-Ventura | 2.3.0 | com.zxystd.AirportItlwm | Intel 无线接入原生 CoreWLAN（**Ventura 专用**） | zxystd · [zxystd/itlwm](https://github.com/zxystd/itlwm) |
| IntelBluetoothFirmware | 2.3.0 | com.zxystd.IntelBluetoothFirmware | Intel 蓝牙固件加载 | zxystd · [zxystd/IntelBluetoothFirmware](https://github.com/zxystd/IntelBluetoothFirmware) |
| IntelBTPatcher | 2.3.0 | com.zxystd.IntelBTPatcher | Intel 蓝牙补丁 | zxystd · [zxystd/IntelBluetoothFirmware](https://github.com/zxystd/IntelBluetoothFirmware) |
| BlueToolFixup | 2.6.8 | as.acidanthera.BlueToolFixup | 蓝牙工具链修复（非博通蓝牙必备） | Acidanthera · [acidanthera/BrcmPatchRAM](https://github.com/acidanthera/BrcmPatchRAM) |

> 备注：同目录曾并存 itlwm.kext，已在本定版中移除；AirportItlwm 与 itlwm 二选一，勿同时启用。

## 输入（触屏 / 笔 / 键盘）

| Kext | 版本 | Bundle Identifier | 作用 | 作者 / 来源 |
|---|---|---|---|---|
| VoodooI2C | 2.6.3 | com.alexandred.VoodooI2C | I2C 触控 / 触屏框架 | alexandred · [alexandred/VoodooI2C](https://github.com/alexandred/VoodooI2C) |
| VoodooI2CServices | 1.0 | com.alexandred.VoodooI2CServices | VoodooI2C 服务插件 | VoodooI2C 附带 |
| VoodooGPIO | 1.1 | org.coolstar.VoodooGPIO | GPIO 支持插件 | VoodooI2C 依赖 |
| VoodooInput | 1.1.0 | me.kishorprins.VoodooInput | 触控输入抽象层 | kishorprins · [kishorprins/VoodooInput](https://github.com/kishorprins/VoodooInput) |
| VoodooI2CHID | 1.0 | com.alexandred.VoodooI2CHID | I2C HID 设备驱动（触屏 / 笔） | alexandred · [alexandred/VoodooI2C](https://github.com/alexandred/VoodooI2C) |
| VoodooPS2Controller | 2.3.5 | as.acidanthera.voodoo.driver.PS2Controller | PS2 键盘 / 鼠标 / 触摸板控制器（本包仅保留键盘插件） | Acidanthera · [acidanthera/VoodooPS2Controller](https://github.com/acidanthera/VoodooPS2Controller) |
| VoodooPS2Keyboard | 2.3.5 | as.acidanthera.voodoo.driver.PS2Keyboard | PS2 键盘驱动 | VoodooPS2Controller 附带 |
| BrightnessKeys | — | as.acidanthera.BrightnessKeys | 亮度调节快捷键 | Acidanthera · [acidanthera/BrightnessKeys](https://github.com/acidanthera/BrightnessKeys) |

## 网卡模拟 / 读卡器 / 其他

| Kext | 版本 | Bundle Identifier | 作用 | 作者 / 来源 |
|---|---|---|---|---|
| NullEthernet | 1.0.6 | org.rehabman.driver.NullEthernet | 无内置网口时模拟内网口（用于激活 / 网络栈） | rehabman 项目（GitHub 按名检索） |
| RealtekCardReader | 0.9.7 | science.firewolf.rtsx | Realtek microSD 读卡器驱动 | 0xFireWolf · [0xFireWolf/RealtekCardReader](https://github.com/0xFireWolf/RealtekCardReader) |
| RealtekCardReaderFriend | 1.0.4 | science.firewolf.rtsf | 读卡器辅助补丁 | 0xFireWolf · [0xFireWolf/RealtekCardReaderFriend](https://github.com/0xFireWolf/RealtekCardReaderFriend) |
| NoTouchID | 1.0.3 | xyz.racermaster.NoTouchID | 屏蔽系统 TouchID 提示（本机无指纹硬件） | NoTouchID 项目（GitHub 按名检索） |
| RestrictEvents | 1.1.6 | as.vit9696.RestrictEvents | 限制机型 / 机型相关事件补丁 | Acidanthera · [acidanthera/RestrictEvents](https://github.com/acidanthera/RestrictEvents) |

## 已剔除 / 未打包（备查）

以下在折腾过程中出现过，但**未包含在本公开包**：

- 无线备选：itlwm.kext；AirportItlwm 的 BigSur / Monterey / Sonoma 版本；博通无线全套（AirportBrcmFixup、BrcmFirmwareData、BrcmPatchRAM3 等）。
- 有线网卡备选：IntelMausi、RealtekRTL8100 / 8111、AtherosE2200Ethernet。
- 输入备选：AlpsHID、VoodooRMI / VoodooSMBus、VoodooI2C ELAN / AtmelMXT / FTE / Synaptics、ApplePS2SmartTouchPad。
- 其他：CPUFriend 全套、Sinetek-rtsx、GenericCardReaderFriend、VerbStub、VoltageShift、ACPIPoller、AMFIPass、RTCMemoryFixup、XHCI-unsupported、IOSkywalkFamily、IO80211FamilyLegacy、AsusSMC、DebugEnhancer、FeatureUnlock、SATA-unsupported、ThunderboltReset、VoodooTSCSync 等。

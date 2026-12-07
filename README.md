# Dell Latitude 5290 **2-in-1（二合一翻转触屏）** 黑苹果 EFI

基于 OpenCore 的 macOS Ventura 引导配置，适用于 **戴尔 Latitude 5290 2-in-1** 翻转触控二合一机型。
本仓库整理自一台实测可用的机器，供同机型同学参考、对照调试。

> 整理日期：2026-12-07　｜　引导器：OpenCore（1.x，具体版本以引导菜单 / OCC 显示为准）
> 系统：macOS Ventura 13.7.8　｜　仿冒机型：MacBookPro15,2

> **本仓为脱敏后的整包 EFI**：含完整 `config.plist`（三码占位）、本机启用的 kext / 驱动 / SSDT 补丁与 OpenCore 资源。
> 注意：`config.plist` 里的序列号 / UUID / MLB / ROM 均为占位符，**必须先按第五节生成并填入自己的三码**才能引导启动；各驱动版本与作者来源见 [`docs/kext-sources.md`](docs/kext-sources.md)。

---

## ⚠️ 先看：这份 EFI 适用谁、不适用谁

**适用：**
- Dell Latitude **5290 2-in-1**（12.3" 1920×1280 翻转触控屏，支持原生手写笔）这一**二合一版本**。

**不要直接照搬：**
- **普通翻盖版 5290**：没有翻转触屏和手写笔，触摸板 / 键盘布局不同，I2C、PS2 驱动组合需要重新甄别。
- 其他 8 代 UHD620 笔记本（8250U / 8350U / 8650U 等）：驱动思路可参考，但**声卡 codec、触屏、ACPI 补丁必须按本机重新核对**，不能整包套用。
- 本配置的无线方案绑定 **Ventura**；升级到 Sonoma / 新版系统前，需更换对应版本的无线 / 蓝牙 kext。

---

## 一、实测机器配置

| 项目 | 配置 |
|---|---|
| 机型 | Dell Latitude 5290 2-in-1（翻转触屏 + 原生笔） |
| CPU | Intel Core i5-8250U @1.60GHz（四核八线程，Kaby Lake Refresh） |
| 内存 | 8GB LPDDR3 1867MHz（板载，不可升级） |
| 核显 | Intel UHD Graphics 620（2048MB 显存） |
| 无线 / 蓝牙 | Intel Wireless-AC 8265（`8086:5916`，戴尔子系统），**机器自带网卡，未另换硬件** |
| 系统 | macOS Ventura 13.7.8 |
| 仿冒机型 | MacBookPro15,2（BoardProduct `Mac-B4831CEBD52A0C4C`） |

### 装机背景
- 从原 Windows 10 双系统过渡安装，**没有改 BIOS，没有遇到 CFG Lock 锁**。
- 若你的机器 BIOS 里有 CFG Lock / Overclocking Lock，需先在 BIOS 关闭或用工具解锁，否则可能无法唤醒 / panic。

---

## 二、功能状态（本机实测）

| 功能 | 状态 | 备注 |
|---|---|---|
| Wi-Fi | ✅ 可用 | 自带 Intel AC8265，AirportItlwm 驱动 |
| 蓝牙 | ✅ 可用 | IntelBluetoothFirmware + BTPatcher + BlueToolFixup |
| 声音（喇叭 / 麦克风） | ✅ 可用 | AppleALC，ALC225，layout-id 30 |
| 键盘 | ✅ 可用 | VoodooPS2Controller（仅键盘插件） |
| 触屏 / 手写笔 | ✅ 可用 | VoodooI2C 全套接管 |
| 亮度调节 | ✅ 可用 | BrightnessKeys |
| 睡眠 / 唤醒 | ✅ 可用 | HibernationFixup |
| microSD 读卡器 | ✅ 可用 | RealtekCardReader + Friend |
| 电池电量显示 | ✅ 可用 | SMCBatteryManager |
| 触摸板 | ➖ 本机无此硬件 | 二合一平板形态，机身无内置触摸板 |
| 指纹 | ➖ 本机硬件无此版本 | NoTouchID 仅用于屏蔽系统 TouchID 提示 |
| **摄像头** | ❌ 不可用（未驱动，已放弃） | 前后双摄均未驱动，请勿在此耗费时间 |

---

## 三、驱动方案与选型理由

### 无线 / 蓝牙
- **留用 AirportItlwm-Ventura**，对接苹果原生 CoreWLAN，系统 Wi-Fi 菜单、AirDrop、接力等原生体验更好。
- **未使用 itlwm**：两者通常二选一；实测 itlwm 在本机未匹配，并存只会增加冲突风险。
- 蓝牙三件：IntelBluetoothFirmware、IntelBTPatcher、BlueToolFixup。
- 提示：AirportItlwm 按 macOS 版本分 kext（BigSur / Monterey / Ventura / Sonoma 不通用），换系统版本要换对应 kext。

### 触屏 / 手写笔 / 键盘
- 触屏 + 手写笔：**VoodooI2C** 全套（Services / GPIO / Input / HID）。
- 键盘：**VoodooPS2Controller**，只保留 Keyboard 插件；鼠标 / 触摸板插件已关闭。

### 显卡
- UHD620 注入：`ig-platform-id 0x1659`，`device-id 0x16590000`。
- framebuffer：stolenmem `0x3001`、fbmem `0x9000`、unifiedmem `0x80`。

### 声卡
- AppleALC 1.9.8，SSDT-ALC225，`alcid=30`。

### 电源 / 传感器
- VirtualSMC + SMCBatteryManager / SMCProcessor / SMCLightSensor / SMCSuperIO / SMCDellSensors、ECEnabler、CpuTscSync、HibernationFixup。

> 各 kext 版本、bundle id 与作者 / 下载来源见 [`docs/kext-sources.md`](docs/kext-sources.md)。

---

## 四、关键配置参数

**boot-args：**
```
kbd_fixdisable=1 -igfxhdmidivs -igfxlspcon alcverbs=1 igfxonln=1 alcdelay=500 alcid=30 alctsel=1 revpatch=cpuname
```

**安全 / 启动**
- SIP（csr-active-config）：`0x03080000`（自定义关闭部分，**不要随意执行 `csrutil enable`** 恢复全开启，可能与现有驱动冲突）。
- SecureBootModel：`None`（Disabled）　｜　Vault：`Optional`。
- Kernel Quirks 开启：AppleCpuPmCfgLock、AppleXcpmCfgLock、DisableIoMapper、DisableLinkeditJettison、PanicNoKextDump、PowerTimeoutKernelPanic、ThirdPartyDrives。
- Booter Quirks 开启：AvoidRuntimeDefrag、EnableSafeModeSlide、EnableWriteUnprotector、ProvideCustomSlide、SetupVirtualMap。
- 启用的 UEFI 驱动：OpenRuntime、OpenHfsPlus、ResetNvramEntry、ToggleSipEntry；OpenCanopy、UsbMouseDxe 未启用。

---

## 五、使用步骤（给后来者）

1. **核对整包资源**：本仓已含本机实测版本的 kext、OpenCore 驱动、SSDT 补丁与工具；如需核对版本或重新下载，按 [`docs/kext-sources.md`](docs/kext-sources.md) 的作者链接获取，目录结构见第七节。
2. **生成你自己的三码**（重要）：
   - 仓库 `config.plist` 里的序列号 / UUID / MLB / ROM 均为占位符（`PUT-YOUR-*`），**不能直接使用**。
   - 用 `macserial` 等工具为本机生成一组全新三码，填入 `config.plist` → `PlatformInfo → Generic`：
     - `SystemSerialNumber`、`SystemUUID`、`MLB`、`ROM`（ROM 一般填本机无线 / 有线网卡 MAC）。
3. 把组装好的 `EFI` 放入 ESP 分区（或引导 U 盘 EFI 目录），BIOS 设为 UEFI 启动，按需关闭安全启动。
4. 安装 / 进入系统后，对照第二节功能表逐项验证；有异常先查对应 kext 是否加载、声卡 layout-id 与显卡 framebuffer 是否匹配。
5. **升级 macOS 前**：先确认无线 / 蓝牙等 kext 是否支持新系统版本，避免升完无法联网。

---

## 六、已知问题与避坑

- **摄像头无法驱动**：二合一前后摄均未工作，本仓库未包含相关驱动，属于已知放弃项。
- **无指纹硬件**：本机配置不带指纹模块；NoTouchID 只是屏蔽系统的 TouchID 提示，并非驱动了指纹。
- **内存板载**：8GB LPDDR3 焊死，无法更换扩容。
- **不要混用其他机型的 kext / SSDT**：仓库已剔除联想、华硕、惠普等跨机型残留表；自行添加时注意甄别来源机型。
- 若遇到睡眠唤醒异常、亮度不生效、声卡无声，优先核对：ACPI 补丁是否齐全、声卡 layout-id、显卡 framebuffer、USB 映射（USBToolBox / UTBMap）。

---

## 七、仓库结构与组装对照

**仓库结构（已含整包 EFI）：**

```
dell-5290-2in1-hackintosh-efi/
├── README.md                 # 本文件
├── docs/
│   └── kext-sources.md       # 各驱动版本 / 标识 / 作者下载来源
└── EFI/
    ├── BOOT/BOOTx64.efi      # OpenCore 启动引导文件
    └── OC/
        ├── config.plist       # 已脱敏配置（三码为占位符）
        ├── ACPI/             # 13 个本机启用的 SSDT 补丁（见下方清单）
        ├── Drivers/          # OpenRuntime / OpenHfsPlus / ResetNvramEntry / ToggleSipEntry 等
        ├── Kexts/             # 定版保留的 32 条驱动（含子插件）
        ├── Resources/         # 启动主题 / 图标 / 语音 / 字体（可用 OpenCore 默认资源替代）
        ├── Tools/             # 排障工具（OpenShell、CleanNvram、CFGLock 等）
        └── OpenCore.efi
```

### 本机启用的 ACPI 补丁清单（13 个，作用按补丁命名与常见用途推断，供核对）

| SSDT | 主要作用 |
|---|---|
| SSDT-ALSD | 环境光传感器声明 |
| SSDT-EC-USBX-LAPTOP | 嵌入式控制器（EC）与 USB 电源管理 |
| SSDT-PNLF | 屏幕背光 / 亮度控制 |
| SSDT-MCHC | 内存控制器设备声明 |
| SSDT-SBUS | SMBus 总线声明 |
| SSDT-RMNE | 模拟以太网设备（配合 NullEthernet） |
| SSDT-DMAC | DMA 控制器声明 |
| SSDT-NameS3-disable | 禁用 S3，使用现代睡眠（S0） |
| SSDT-UPRW | 电源 / 休眠相关设备补丁 |
| SSDT-ALC225 | 声卡 codec 设备注入 |
| SSDT-PrtSc-F13 | PrintScreen 键映射为 F13 |
| SSDT-OCWork-dell | 戴尔机型特定工作补丁 |
| SSDT-XOSI | ACPI 操作系统兼容性表注入（伪装 Windows） |

---

## 八、免责与致谢

- 黑苹果（Hackintosh）为非官方方案，**一切风险与后果由使用者自行承担**；请优先在自己的机器上备份好原系统与数据。
- 本配置基于以下开源项目与驱动作者的成果，版权归原作者所有，详见 `docs/kext-sources.md`：Acidanthera、zxystd、alexandred、lvs1974、dhinakg 等。
- 本仓库不提供 Apple ID、iMessage / FaceTime 激活保证；三码请自行合规生成。

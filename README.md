# Stadia Xbox 手柄固件 / Stadia Xbox Controller Firmware

[中文](#zh) | [English](#en)

<a id="zh"></a>

## 中文

### 下载（v2.3 / v1）

本仓库提供 **v2.3 正式版** 和 **v1 终版**。

> **v2.3 固件严禁商用、转售或用于商业改装，仅限个人研究学习。**

| 文件 | SHA-256 |
|---|---|
| `firmware/v2.3-final.bin` | `50f9bbc3decbc805a8912b709b20ef839e2ec90b769bdc4c2ec40b1aa01e421e` |
| `firmware/v1-final.bin` | `1a8f43c18e1352c909d15aae0d9745cb36ce1b32bdf9376d86ee9ae9871e01b0` |

### 配套工具

| 工具 | 用途 | 链接 |
|---|---|---|
| **熔断工具**<br>Stadia Fuse Tool | 写 `FIELD_RETURN` eFuse，把未熔断的 `SP` 手柄变为 `FR`；仅未熔断手柄需要 | <https://github.com/wxl0055/stadia-fuse-tool> |
| **刷机工具**<br>Stadia Xbox Flasher | 设备状态、固件选择、签名清单校验、刷入流程；不含固件 | <https://github.com/wxl0055/stadia-xbox-flasher> |

- **熔断工具**：Windows 单文件 GUI，内置驱动安装，无需 Python。熔断不可逆；已显示 `FR Blank RT Family` 的手柄不需要再熔断。
- **刷机工具**：Windows 便携 GUI（无需 Python）；校验 v2.3 SHA、要求 FR 状态、自动刷入并等待 `045E:02B2`；不含固件；首次需安装 WinUSB 驱动。

### 使用顺序

1. 看 SDP 产品名：`SP Blank RT Family` = 未熔断；`FR Blank RT Family` = 已熔断。
2. 未熔断：先用 **熔断工具**，确认变为 `FR`。
3. 已熔断：用 **刷机工具** 选择并刷入 v2.3 固件；工具会校验 SHA 和 FR 状态。
4. 刷完确认设备枚举为 `045E:02B2`。

**顺序：先熔断 → 再刷机。**

### 下架说明

v2.0 曾开放下载。后来发现固件被流转到部分手柄商家，用于非授权商业用途；为避免继续扩散，**v2.0 暂时下架**。

**v2.1、v2.2 从未公开**；**v2.3 现已发布，但仅限个人非商业使用**。

### 版本一览

| 版本 | 主要功能 | 状态 |
|---|---|---|
| v1 终版 | Xbox 有线手柄；Windows 7/8/10/11；1000 Hz；双马达；蓝牙；无耳机音频 | 已发布，提供下载 |
| v2.0 | Xbox 有线 + 3.5 mm 耳机音频；Windows 10/11 免驱；蓝牙（仅 Windows）；1000 Hz 有噪声，蓝牙下可能重启 | 曾公开，因固件外流暂时下架 |
| v2.1 | 独立构建起点；设备名适配，iOS / Android 首次识别 | 从未公开 |
| v2.2 | 轮询更稳，行为一致 | 从未公开 |
| **v2.3 正式版** | 有线 + 蓝牙 + 音频 + 双马达 + 1000 Hz + iOS / Android 完美兼容 | **正式版，已发布（严禁商用）** |

### 致谢

v1 的思路源自上游项目 [TommyLiu06/Stadia-Xbox-Firmware](https://github.com/TommyLiu06/Stadia-Xbox-Firmware)。感谢上游在“把 Stadia 手柄改成 Xbox 手柄”方向上的探索和启发。

v1 不是上游代码的简单复制，主要区别：

| 项目 | 上游 | v1 |
|---|---|---|
| 定位 | 思路起点：Xbox 有线 + 蓝牙 | 在上游方向上继续，修复关键体验问题 |
| 1000 Hz | 需手动切档 | 固定 1000 Hz，无需切换 |
| Guide 键 | 切档组合键经过 Guide，可能触发系统浮层 | 移除切档模块，避免泄漏 |
| 刷机 | 仅 Linux | Windows 下即可完成 |
| 音频 | 无 | 无（v2 才加入） |
| 后续 | 上游方案 | v2.1 起独立构建，v2.3 为正式版 |

### v2.0 与 v2.3 的区别

| 项目 | v2.0 | v2.3 |
|---|---|---|
| 定位 | 首个完整版：Xbox 有线 + 3.5 mm 音频 + 蓝牙（仅 Windows） | 完整版的稳定与移动端完善版 |
| 有线 | XInput + 耳机音频 | 同 v2.0 |
| 蓝牙 | 仅 Windows 验证可用；iOS / Android 无法识别使用 | Windows / iOS / Android 完美兼容使用 |
| 1000 Hz | 有噪声 | 彻底修复，稳定 1000 Hz |
| 运行稳定 | 蓝牙下存在重启问题 | 彻底修复，长期稳定 |
| iOS / Android | 无法识别使用 | 完美兼容使用 |
| 公开状态 | 曾公开，现暂时下架 | 已发布，仅限个人非商业使用 |

### v2.3 正式版

**一句话：把 Stadia 手柄变成一只真正的 Xbox 手柄，而且是有线、无线、音频、震动全都给足的那种。**

这不是“改个名字骗驱动”的小把戏，也不是只能有线或只能蓝牙的半套方案。v2.3 是完整形态：插上线就是 Xbox 手柄，拔掉线还是 Xbox 手柄，耳机、震动、iPhone、Android 一个都不少。

#### 你得到什么

| 能力 | 说明 |
|---|---|
| 有线 | Windows 10/11 直接认成 Xbox 手柄，XInput 游戏原生支持，免驱 |
| 音频 | 同一根 USB 线，3.5 mm 耳机/耳麦直接可用，不用外接声卡 |
| 蓝牙 | Windows、iPhone、iPad、Android 完美兼容，按键/摇杆/扳机/震动继续可用 |
| 1000 Hz | 1 ms 级轮询，动作、竞速、格斗都跟手 |
| 双马达 | 有线和蓝牙都能左右独立震 |
| iPhone / iPad | 系统“游戏控制器”原生接管，不是网页映射 |
| 多手柄 | 设备名带硬件后缀，几只一起用不会撞名 |
| 长期稳定 | 长时间游戏依然稳，不是“能亮就算成功” |
| 刷机 | Windows 下即可完成，不用 Linux、不用命令行 |

#### 和常见方案的区别

| 常见方案 | v2.3 |
|---|---|
| 只改个名字，假装成 Xbox | 完整的 Xbox 输入、音频、震动 |
| 只有有线，或者只有蓝牙 | 有线和蓝牙都完整 |
| 音频要外接声卡/转接器 | 同一根 USB 线出音频 |
| 要装驱动、装映射软件 | Windows 10/11 免驱 |
| 只能一只手柄 | 多手柄不撞名 |
| 刷机要 Linux / 命令行 | Windows 下即可完成 |
| 刷完还要折腾 | 插上就用 |

#### 为什么说它是“完整版”

- **不是半成品**：有线、无线、音频、震动、iOS、Android 一次给齐。
- **不是实验品**：v2.3 是正式版，功能已经定型。
- **不是“能用就行”**：1000 Hz、双马达、原生游戏控制器，该有的都有。
- **不是只服务一种设备**：Windows、iPhone、iPad、Android 全都能打。
- **Windows 刷机**：不用 Linux、不用命令行，Windows 下就能刷。

#### 死区数据（v2.3 仍沿用原厂）

v2.3 **没有修改**原厂摇杆死区，stock 与 v2.3-final 的 KVS 默认值相同：

| 项目 | 数值 | 换算 |
|---|---:|---:|
| `JoyMidDzMilli` | 12500 | **12.5%**（内死区）|
| `JoyEndDzMilli` | 5000 | **5.0%**（外死区）|

作为对比，微软 XInput 公开的**应用层默认值**是左摇杆 7849（约 **24%**）、右摇杆 8689（约 **26.5%**）、扳机 30/255（约 **11.8%**）。这些是给游戏过滤输入用的默认值，**不是 Xbox 手柄硬件死区**，游戏可以不用或自己设。

社区常说的 Xbox 硬件死区约 **3.4%**，属于实测/社区数据；微软没有公开统一的硬件死区数值。

结论：

- v2.3 死区偏大不是 v2.3 改出来的，而是继承了原厂 **12.5% + 5.0%**。
- 游戏自身死区较大（20%～25%）时会盖住它；低死区游戏、细瞄、慢推时才会明显。
- 3.4% 可能来自固件 KVS，也可能来自 Windows/驱动层；如果是固件层，它更跟手，但对回中差、磨损的手柄更容易暴露漂移，不建议无条件设为默认。
- 更稳妥的测试档位是 **7%～8%**，3.4% 作为实验档；至少多台手柄、用原始 HID 测试，不要用带游戏死区的游戏判断。

参考：[Microsoft XInput dead zone](https://learn.microsoft.com/en-us/windows/win32/xinput/getting-started-with-xinput#dead-zone)。

#### 两个常见误解

- **移动端不震**：iOS / Android 对第三方蓝牙手柄的震动策略不同，系统不派发时手柄不会震。这是宿主系统的限制，不是手柄输出错误。
- **插线 + 蓝牙同时连，看到两个手柄**：系统把两条链路各认成一个设备，这是双模设备的正常枚举行为；想只看到一个，拔掉其中一条即可。

本仓库提供 v2.3 与 v1 固件；Windows 刷机工具不在本仓库内。

刷机有风险：请先确认设备型号、备份原固件，并自行承担后果。仅限个人研究学习，严禁商用、转售或用于商业改装。

v1 仍按 [LICENSE](LICENSE) 的 MIT 许可；v2.3 按 [LICENSE-v2.3](LICENSE-v2.3) 的非商业许可，严禁商用。

---

<a id="en"></a>

## English

### Download (v2.3 / v1)

This repository provides the **v2.3 official release** and the **v1 final** firmware.

> **v2.3 is strictly non-commercial: commercial use, resale or commercial modification is prohibited. Personal research and study only.**

| File | SHA-256 |
|---|---|
| `firmware/v2.3-final.bin` | `50f9bbc3decbc805a8912b709b20ef839e2ec90b769bdc4c2ec40b1aa01e421e` |
| `firmware/v1-final.bin` | `1a8f43c18e1352c909d15aae0d9745cb36ce1b32bdf9376d86ee9ae9871e01b0` |

### Companion tools

| Tool | Purpose | Link |
|---|---|---|
| **Fuse tool**<br>Stadia Fuse Tool | Writes the `FIELD_RETURN` eFuse, turning an unfused `SP` controller into `FR`; only unfused controllers need it | <https://github.com/wxl0055/stadia-fuse-tool> |
| **Flasher**<br>Stadia Xbox Flasher | Device status, firmware selection, signed-manifest verification, flashing workflow; no firmware bundled | <https://github.com/wxl0055/stadia-xbox-flasher> |

- **Fuse tool**: single-file Windows GUI with built-in driver install; no Python required. The burn is irreversible; controllers already showing `FR Blank RT Family` do not need it.
- **Flasher**: portable Windows GUI (no Python required); checks the v2.3 SHA and FR state, flashes automatically and waits for `045E:02B2`; no firmware bundled; one-time WinUSB driver required.

### Order

1. Check the SDP product name: `SP Blank RT Family` = unfused; `FR Blank RT Family` = fused.
2. If unfused, use the **Fuse tool** first and confirm it becomes `FR`.
3. If already fused, use the **Flasher** to select and flash v2.3; it verifies the SHA and FR state.
4. After flashing, confirm the device enumerates as `045E:02B2`.

**Order: fuse first → then flash.**

### Takedown notice

v2.0 was previously available for download. It was later found that the firmware had been circulated to some controller vendors and used for unauthorized commercial purposes. To prevent further spread, **v2.0 has been temporarily taken down**.

**v2.1 and v2.2 were never publicly released.** **v2.3 is now released for personal, non-commercial use only.**

### Version overview

| Version | Highlights | Status |
|---|---|---|
| v1 final | Wired Xbox controller; Windows 7/8/10/11; 1000 Hz; dual rumble; Bluetooth; no headset audio | Released, available for download |
| v2.0 | Wired Xbox + 3.5 mm headset audio; driver-free on Windows 10/11; Bluetooth (Windows only); noisy 1000 Hz, may reboot over Bluetooth | Previously public, temporarily taken down due to firmware leak |
| v2.1 | Start of independent builds; device-name adaptation, first iOS/Android recognition | Never public |
| v2.2 | More stable polling, consistent behavior | Never public |
| **v2.3 official** | Wired + Bluetooth + audio + dual rumble + 1000 Hz + perfect iOS/Android compatibility | **Official release, available (non-commercial only)** |

### Acknowledgements

The idea behind v1 originated from the upstream project [TommyLiu06/Stadia-Xbox-Firmware](https://github.com/TommyLiu06/Stadia-Xbox-Firmware). Thanks to the upstream project for exploring and inspiring the idea of turning a Stadia controller into an Xbox controller.

v1 is not a simple copy of the upstream code. Main differences:

| Item | Upstream | v1 |
|---|---|---|
| Positioning | Starting point: wired Xbox + Bluetooth | Continues the direction and fixes key experience issues |
| 1000 Hz | Manual mode switch required | Fixed 1000 Hz, no switching |
| Guide button | Mode-switch combo passes through Guide and may trigger a system overlay | Mode-switch module removed to avoid leakage |
| Flashing | Linux only | Can be done on Windows |
| Audio | None | None (added in v2) |
| Evolution | Upstream approach | Independent builds since v2.1; v2.3 is the official release |

### v2.0 vs v2.3

| Item | v2.0 | v2.3 |
|---|---|---|
| Positioning | First complete release: wired Xbox + 3.5 mm audio + Bluetooth (Windows only) | Stability and mobile-completion release |
| Wired | XInput + headset audio | Same as v2.0 |
| Bluetooth | Windows only; iOS/Android cannot recognize or use it | Perfect compatibility across Windows / iOS / Android |
| 1000 Hz | Noisy | Fully fixed, stable 1000 Hz |
| Runtime stability | Reboot issue over Bluetooth | Fully fixed, stable over long sessions |
| iOS / Android | Not recognized or usable | Perfect compatibility |
| Public status | Previously public, currently taken down | Released, personal non-commercial use only |

### v2.3 official release

**In one sentence: turn the Stadia controller into a real Xbox controller — wired, wireless, audio and rumble all included.**

This is not a trick that only renames the device to fool a driver, nor a half-solution that works only over USB or only over Bluetooth. v2.3 is the complete form: plug in and it is an Xbox controller; unplug and it is still an Xbox controller. Headset, rumble, iPhone and Android are all covered.

#### What you get

| Capability | Details |
|---|---|
| Wired | Windows 10/11 recognizes it as an Xbox controller; native XInput support; driver-free |
| Audio | 3.5 mm headset/headphone works over the same USB cable; no external sound card |
| Bluetooth | Perfect compatibility with Windows, iPhone, iPad and Android; buttons/sticks/triggers/rumble remain available |
| 1000 Hz | 1 ms-level polling; responsive in action, racing and fighting games |
| Dual rumble | Independent left/right rumble over both USB and Bluetooth |
| iPhone / iPad | Native system game-controller takeover, not a web mapping |
| Multiple controllers | Device name includes a hardware suffix; no name collisions |
| Long-session stability | Stays stable during long sessions; not just "it powers on" |
| Flashing | Can be done on Windows; no Linux or command line required |

#### How it differs from common solutions

| Common solution | v2.3 |
|---|---|
| Only renames the device to pretend to be Xbox | Complete Xbox input, audio and rumble |
| Wired only, or Bluetooth only | Both wired and Bluetooth are complete |
| Audio requires an external sound card/adapter | Audio over the same USB cable |
| Requires drivers or mapping software | Driver-free on Windows 10/11 |
| Only one controller | Multiple controllers without name collisions |
| Flashing requires Linux / command line | Can be done on Windows |
| Still fiddling after flashing | Plug and play |

#### Why it is the "complete edition"

- **Not half-finished**: wired, wireless, audio, rumble, iOS and Android all at once.
- **Not an experiment**: v2.3 is the official release; features are finalized.
- **Not just "it works"**: 1000 Hz, dual rumble, native game-controller support — everything that matters.
- **Not for one device only**: Windows, iPhone, iPad and Android are all covered.
- **Windows flashing**: no Linux, no command line; flash on Windows.

#### Dead zone (v2.3 keeps the stock values)

v2.3 does **not** modify the stock stick dead zone. The KVS defaults are identical in stock and v2.3-final:

| Item | Value | Meaning |
|---|---:|---:|
| `JoyMidDzMilli` | 12500 | **12.5%** inner dead zone |
| `JoyEndDzMilli` | 5000 | **5.0%** outer dead zone |

For reference, Microsoft XInput's **application-level defaults** are left 7849 (~**24%**), right 8689 (~**26.5%**), trigger 30/255 (~**11.8%**). These are filtering defaults for applications, **not Xbox hardware dead zones**; games may ignore or override them.

The community figure of ~**3.4%** for Xbox hardware is measured/anecdotal; Microsoft does not publish a single hardware dead-zone value.

Conclusion:

- v2.3's large dead zone is inherited from stock **12.5% + 5.0%**, not introduced by v2.3.
- A game dead zone of 20–25% masks it; it shows up in low-dead-zone games, fine aim and slow stick pushes.
- 3.4% may come from firmware KVS or from a Windows/driver layer; at firmware level it feels more responsive but exposes drift on worn or off-center sticks, so it should not be an unconditional default.
- A safer test range is **7–8%**, with 3.4% as an experimental build; test multiple controllers with raw HID input, not a game with its own dead zone.

Reference: [Microsoft XInput dead zone](https://learn.microsoft.com/en-us/windows/win32/xinput/getting-started-with-xinput#dead-zone).

#### Two common misunderstandings

- **No rumble on mobile**: iOS/Android have different policies for third-party Bluetooth controller rumble. If the system does not dispatch it, the controller will not rumble. This is a host-system limitation, not a firmware output error.
- **Two controllers when USB and Bluetooth are connected at the same time**: the system enumerates each link as a separate device. This is normal dual-mode enumeration; unplug one link to see only one.

This repository provides the v2.3 and v1 firmware; the Windows flashing tool is not included.

Flashing carries risk: confirm the device model, back up the original firmware, and proceed at your own risk. For personal research and study only; commercial use, resale, or commercial modification is strictly prohibited.

v1 remains under the MIT license in [LICENSE](LICENSE); v2.3 is under the non-commercial [LICENSE-v2.3](LICENSE-v2.3). Commercial use of v2.3 is prohibited.

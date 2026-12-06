# Alien Tools

本仓库是 [T-Troll/alien-tools](https://github.com/T-Troll/alien-tools) 的简体中文汉化版，`zh-cn` 分支维护中文文档和 Windows GUI 翻译。当前汉化基于上游提交 [`f31abb5`](https://github.com/T-Troll/alien-tools/commit/f31abb5abf41046a43399781f072da6c38fbab25)。项目沿用上游许可证，详见 [LICENSE](LICENSE)。

不再需要 AWCC——这是一组轻量级工具，用于控制 Alienware 系统的灯光、风扇和电源配置：
- [AlienRGB Control](/Doc/alienrgb-gui.md) - 仅约 500 KB 的 AWCC 替代方案。你可以控制系统灯光（包括硬件与软件效果，例如系统参数监控、环境光、声音触控）、风扇、温度、电源设置等更多功能。
- [Alien Monitor](/Doc/alien-mon.md) - 系统监控工具，可检查系统健康状况，并把重要参数显示在托盘图标中。
- [AlienRGB-CLI](/Doc/alienrgb-cli.md) - 通过命令行界面（CLI）修改并查看 Alien 灯光状态。
- [LightFX](/Doc/LightFX.md) - Dell LightFX 库模拟器。使用本项目底层 SDK 支持 Dell API 的所有函数，可用于任何兼容 LightFX/AlienFX 的游戏。
- [AlienFan GUI](/Doc/alienfan-gui.md) - 简单的风扇与电源控制工具。可根据任意系统温度传感器设置风扇参数，切换系统电源模式等。
- [AlienFan-CLI](/Doc/alienfan-cli.md) - 命令行工具，用于从命令行控制风扇（部分系统也支持灯光）以及部分电源设置。
- Alien-Config - 用于备份/恢复/删除工具注册表配置的简单脚本。不带参数运行 `alien-config.cmd` 可查看用法。

## 工作原理

灯光控制工具直接与 USB/ACPI 硬件设备通信，不需要安装其他工具或驱动。

- 速度更快。较旧系统的变更速率最高可达 20 cps，现代系统最高可达 120 cps。
- 更灵活。可以使用不常见的调用设置更大范围的效果和模式。
- 支持灯光分组，可为不同场景创建灯光/风扇配置，并按游戏/应用/电源来源/键盘快捷键切换。

对于风扇和电源控制，与 `SpeedFan`、`HWINFO`、`Dell Fan Control` 等许多工具不同，本项目不直接访问或修改 EC（嵌入式控制器）数据。  
它使用 ACPI BIOS 中的 Alienware 专有函数调用（与 AWCC 使用的方法相同）。

- 更安全。BIOS 仍会监控风扇，在高负载下风扇也不会有停转风险。
- 更通用。大多数 Alienware/Dell G 系列系统使用相同接口。
- 在某些情况下，这是唯一方法。例如 Alienware m15/m17 R1 没有 EC 控制接口。

## 系统要求
- 存在 Alienware 灯光设备或 Alienware ACPI BIOS（用于风扇控制），并且 USB HID 驱动已启用（`alienrgb-cli` 在设备缺失时也能工作，但 Dell LightFX 必须存在）。
- Windows 10 v1903 或更高版本（仅 64 位）。支持 Windows 11。

## 安全与隐私

如果你安装 `4.2.1` 至 `6.4.3.2` 之间的版本，**杀毒软件可能会将项目包识别为病毒**。  
这不是病毒，原因可参见[这里](https://github.com/T-Troll/alien-tools/wiki/Why-antivirus-complain-about-some-alien-tools-components%3F)。请把应用所在目录加入杀毒软件排除列表。

- `alienfan-gui` 和 `alienfan-cli` 始终需要管理员权限（用于与硬件通信）。
- `alienrgb-gui` 在某些情况下需要管理员权限（如果取消 UAC 请求，相关功能会被禁用）：
  - 设置中选择了“禁用 AWCC”（停止 AWCC 服务需要管理员权限）
  - 设置中选择了“使用 BIOS 传感器”（用户账户无法访问 ESIF 值）
  - 设置中选择了“启用风扇控制”（原因与 `alienfan-gui` 相同）
- `alien-mon` 在启用 BIOS 或 Alienware 监控时需要管理员权限（原因与 `alienfan-gui` 相同）。
- `alienrgb-cli` 不需要管理员权限，可在任意权限级别运行。

- 所有工具都不需要网络连接；但如果网络可用，`alienfan-gui`、`alien-mon` 和 `alienrgb-gui` 会连接 GitHub 检查更新。
- 所有工具都不会收集或共享个人数据。硬件检测过程中收集的部分硬件数据不会被共享。

## 安装
- 从[这里](https://github.com/T-Troll/alien-tools/releases)下载最新发行包或安装程序。
- 将压缩包解压到任意目录，或直接运行安装程序。
- 如果使用 .zip 压缩包且系统为 Intel，请把 `DPTF` 文件夹中的文件复制到 `<Windows 文件夹>\System32\drivers\DriverData\Intel\DPTF\dv\`。
- 运行 `alienrgb-gui` 或 `alienrgb-cli probe`，检查并设置灯光名称（不执行此步骤时，灯光控制工具的功能会受限）。
- （可选）`Ambient` 效果模式使用 DirectX 进行屏幕捕获，因此需要从[这里](https://www.microsoft.com/en-us/download/details.aspx?id=35)下载并安装 DirectX。其他模式不需要它；只有打算使用 `Ambient` 效果时才需要安装。
- （可选）对于支持 LightFX 的游戏/应用，可把 `LightFx.dll` 复制到游戏/应用目录，或复制到 `%windir%\System32` 以供所有支持灯光的应用使用。
- （可选）要使用 `alienrgb-cli` 的高级接口，必须安装本项目模拟的 DLL（见上文）或 Alienware LightFX DLL。这些 DLL 会随 Alienware Command Center 自动安装，程序应能自动找到它们。你还应在 AWCC 中启用 Alienfx API：新版 Metro 界面中位于 Settings-Misc，旧版 Desktop 界面中通过右键菜单启用，然后选择“Allow 3rd-party applications”。
- （可选）对于风扇控制，强烈建议设置正确的最大 boost 值。可在任意 GUI 应用中设置，或运行 `alienrgb-cli setover` 命令。
- （可选）可以在运行风扇控制应用前安装并启动 `Libre Hardware Monitor`，以提供更多传感器。

请先阅读[入门指南](https://github.com/T-Troll/alien-tools/wiki/How-to-start-(Beginner's-guide)-for-release-v6.x.x.x)！

## 支持的硬件

灯光控制：几乎所有配备 Alienware 键盘的 Alienware/Dell G 系列笔记本和台式机、部分 Alienware 鼠标、部分 Alienware 键盘，以及 Alienware 显示器（“F”系列除外，即型号末尾字母为 F）。  
风扇控制：现代 Alienware/Dell G 系列笔记本（任意 m 系列、x 系列、Area51m），以及 Aurora R7 及更新型号的台式机。

项目 Wiki 提供[更多细节和已测试设备列表](https://github.com/T-Troll/alien-tools/wiki/Supported-and-tested-devices-list)。  
如果你的灯光设备不受支持，可以[帮助我支持它](https://github.com/T-Troll/alien-tools/wiki/How-to-collect-data-for-the-new-light-device)。  
如果风扇控制遇到问题，请在此处提交 issue，或通过 Discord 支持服务器联系我。

## 灯光系统重置

- 极少数情况下灯光系统可能冻结；此时请关机或休眠系统（部分灯关机后仍可能亮起），断开所有线缆（包括电源适配器），等待约 15 秒（或直到所有灯光熄灭），再重新启动。
- 极少数情况下，如果你使用 Alienware 显示器，`AlienRGB-GUI` 或 `AlienRGB-CLI` 启动时冻结超过 6 秒，请断开显示器的 USB 线，或将显示器设置恢复默认（硬件缺陷）。

## 项目支持与支持本项目

如有任何问题，欢迎加入 Discord [支持服务器](https://discord.gg/XU6UJbN9J5)。

作者不接受任何捐赠，但欢迎分享 Alienware/Dell 硬件用于测试。请通过 Discord 联系我。  
如果你愿意在网上宣传本项目，我也非常感谢！

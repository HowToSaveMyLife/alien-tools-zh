# alienrgb-cli 

`alienrgb-cli` 是用于控制 AlienFX/LightFX 设备的命令行界面。  
默认使用底层访问（USB 驱动）；也可以通过 `high-level` 命令切换到高级 SDK（Alienware LightFX）。

## 用法

不带参数运行 `alienrgb-cli.exe` 可查看帮助。

```
alienrgb-cli.exe [command=option,option,option] ... [command=option,option,option] [loop]
```

可用命令如下：
- `status` 显示 AlienFX 设备 ID、灯光 ID 和状态。底层与高级 SDK 的输出格式不同。
- `setall=r,g,b` 把系统中找到的所有 AlienFX 灯光设置为指定颜色。例如 `setall=255,0,0` 表示红色。底层模式必须先用 `alienfx-probe`/-gui 完成灯光设置才能正确工作！
- `setone=<dev>,<light>,r,g,b` 设置单个灯光的颜色。例如 `setone=0,1,0,0` 表示把设备 #1 的灯光 #2 设为蓝色。
- `setzone=<zone>,r,g,b` 设置指定区域（可用区域见下方列表）的灯光颜色。
- `setaction=<dev>,<light>,<action>,r,g,b[,<action>,r,g,b]` 设置灯光颜色并启用动作。此命令最多可定义 9 个动作；对于不支持 APIv4 的设备，只会使用第一个和最后一个动作。
- `setzoneaction=<zone>,,<action>,r,g,b[,<action>,r,g,b]` 设置区域灯光颜色并启用动作。
- `setpower=<dev>,<light>,r,g,b,r,g,b` 把灯光设置为硬件电源按钮。第一组颜色用于交流电源，第二组用于电池供电。此命令只支持底层 API。
- `settempo=<tempo>[,length]` 设置下一个动作的节奏（0..255）和相位长度（底层模式为 0..255）。
- `setglobal=<dev>,<type>,<mode>[,r,g,b[,r2,g2,b2]]` 设置全局效果模式（v5 和 v8 设备）。
- `setdim=[<dev>,]brightness` 如果提供了设备，则设置设备硬件亮度（变暗）级别（0 到 255，仅底层模式及 API v4-v5）。如果未提供设备，则为后续灯光操作设置软件亮度级别。
- `lowlevel` 后续命令改用底层 API（USB 驱动）。
- `highlevel` 后续命令改用高级 API（Alienware LightFX），前提是该 API 可用。
- `loop` 特殊命令，表示无限重复执行整条命令队列，直到用户中断。即使 AWCC 重置颜色，也可以保持灯光效果。此命令必须放在命令链最后。
- `probe[l][d][,lights][,devID[,lightID]]` 探测系统中的灯光设备，并设置设备和灯光名称。

支持的区域：高级模式为 `left, right, top, bottom, front, rear`；底层模式可为任意区域 ID（可用值见 `status` 输出）。

支持的动作：`pulse, morph（morph 需要两种颜色）、color（禁用动作）`。APIv4 和 APIv8 设备还支持 `breath, spectrum, rainbow`。APIv5 不支持。

支持的全局效果类型：  
APIv5：0 - Color(off)、2 - Breathing、3 - Single-color Wave、4 - Dual-color Wave、8 - Pulse、9 - Mixed Pulse、10 - Night Rider、11 - Laser。  
APIv8：0 - Off、1 - Color 或 Morph、2 - Pulse、3 - Back Morph、7 - Breath、8 - Spectrum、9 - One key（仅按键触发）、10 - Circle out（仅按键触发）、11 - Wave out（仅按键触发）、12 - Right wave（仅按键触发）、13 - Default cyan、14 - Rain Drop（仅按键触发）、15 - Wave、16 - Rainbow wave、17 - Circle wave、18 - Random white（仅按键触发）、19 - Reset to default。  
全局效果模式（仅 APIv8）：1 - 持续效果、2 - 按键触发效果。APIv5 会忽略此值。  
对于 APIv8，颜色数量决定颜色模式：未提供颜色时为 Spectrum；提供一种颜色时为单色；提供两种颜色时为双色。

对于 `probe` 命令，`l` 用于指定灯光数量，`d` 用于指定设备 ID，并可选地指定 lightid。这些参数可以组合使用，也可以省略。  
默认会检查所有设备的前 23 个灯光（键盘设备为 136 个灯光）。

可以通过 `status` 命令查看可用的 “dev”、“light” 和 “zone” ID。对于 “dev” 和 “zone”，超出范围的值会被忽略；对于 “light”，可以使用 0 到 255 之间的任意值。
## `alienfan-cli`

这是一个简单的 CLI 风扇控制工具，功能与 AWCC 相同（实际上现在已经略多一些）。  
对于现代设备，ACPI 调用无法直接控制风扇（但较旧设备可以直接设置风扇百分比），因此只能设置风扇 boost（把 RPM 提升到 BIOS 级别之上）。  
运行 `alienfan-cli [command[=value{,value}] [command...]]`。启动后，程序会检测你的设备，并显示可用风扇数量、温度传感器数量和电源模式数量。

可用命令：
- `rpm[=fanID]` 显示所有风扇或指定风扇的 RPM。
- `maxrpm[=fanID]` 显示 BIOS 定义的最大 RPM，可针对所有风扇或指定风扇。
- `percent[=fanID]` 以最大 RPM 的百分比显示当前风扇转速，可针对所有风扇或指定风扇。
- `temp=[sensorID]` 显示所有温度传感器或指定传感器的名称和数值。
- `unlock` 启用手动风扇控制。
- `getpower` 显示当前电源模式。
- `setpower=<value>` 设置系统定义的电源级别。可用级别会从 ACPI 自动检测。
- `setgpu=<value>` 设置 GPU 功耗限制。可用值为 0（无限制）到 4（最大限制）。
- `setperf=<ac>,<dc>` 为交流供电和电池供电分别设置 CPU 性能加速级别。可用值为 0..4：禁用、启用、激进、高效、高效激进。
- `getfans[=[fanID,]mode]` 显示所有风扇或指定风扇的当前 boost 值。
- `setfans=<fan1>,<fan2>...[,mode]` 设置风扇 RPM boost 级别（0..100，单位为百分比）。Fan1 对应 CPU 风扇，Fan2 对应 GPU 风扇。参数数量必须与程序检测到的风扇数量相同。
- `setover[=fanID[,boost]]` 设置所选风扇的最大 boost 级别（手动或自动）。
- `setgmode=<mode>` 在支持的硬件上开启或关闭 G-mode（性能加速）。1 为开启，0 为关闭。
- `gmode` 显示当前 G-mode 状态（on、off、error——不支持时显示错误）。
- `gettcc` 显示当前 CPU TCC offset 级别。
- `settcc=<value>` 设置 CPU TCC offset（单位为摄氏度）。
- `getxmp` 显示所选内存 XMP 配置（0 为禁用）。
- `setxmp` 设置内存 XMP 配置（0..2，0 为禁用）。
- `dump` 列出所有可用的 Alienware 方法（有助于支持新设备）。

如果系统支持 ACPI 灯光控制，还有 2 个命令可用：
- `setcolor=<id>,r,g,b` 把指定 ID 的灯光设置为所选颜色。ID 取决于系统，可从 0 到 4 尝试。
- `setbrightness=<brightness>` 设置灯光硬件亮度。有效范围为 0（关闭）到 15（最亮）。

FanID 和 SensorID 是从 0 开始的数字，上限为系统检测到的风扇/传感器数量。

`getfans` 和 `setfans` 可以在不同模式下工作。默认根据风扇最大 RPM 计算 boost 值；如果模式为 “raw”，则显示/设置来自 BIOS 的原始 boost 值。

`setover` 命令会探测并设置风扇可达到的最大 boost；如果允许超过 100%，还会检测风扇的最大 RPM。  
不带参数时，会逐一检查系统中的所有风扇；带一个参数时，只检查指定的风扇；带两个参数时，使用第二个参数设置 boost，并只检查该风扇的 RPM。  
**提示：** 在我的系统上，最好在系统空闲时运行此命令（结果更精确）；但对某些系统来说，在全负载状态下运行可能更好，例如运行 Heaven Benchmark 之类的基准测试。请注意，全自动测试需要几分钟，因此基准测试的时长必须足够。

**警告：** 启动本工具前请停止所有风扇控制软件，否则结果会不正确！  
**警告：** 把电源级别设置为非零值可能会禁用手动风扇控制！
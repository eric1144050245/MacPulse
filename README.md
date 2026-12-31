# MacPulse

启动后常驻菜单栏，显示心电图标和温度。单击展开，再点收起，右键可复制下载链接或退出。收起后持续监测。点开面板可以查看 GPU、内存、硬盘、风扇转速、平均负载和近七天用电记录。笔记本还会显示电池循环次数和估计容量。设备未提供的数据会显示为不可用。

## 下载

[最新版下载页](https://github.com/eric1144050245/MacPulse/releases/latest) · [下载 MacPulse 1.3 通用版 ZIP](https://github.com/eric1144050245/MacPulse/releases/download/v1.3/MacPulse-1.3-universal.zip)

适用于 macOS 14 及以上。解压 ZIP，将 MacPulse.app 放入应用程序文件夹。主程序包含 Apple 芯片和 Intel 两种架构，已在一台 M1 Max MacBook Pro 上运行。不同机型提供的传感器有差异，Intel 和其他机型尚未逐一实测。无风扇机型可使用可用的监控功能。

这是独立开发的预览版。应用使用本地签名，安装包未使用 Developer ID 签名，均未经 Apple 公证。macOS 可能阻止打开。下载页提供 SHA256SUMS.txt 供核对文件。请按设备的安全策略决定是否安装。

## 监控与隐私

- 电池容量按估计满充容量与设计容量的比值计算，可能与系统设置的健康度不同。
- 用电量按本地采样功率积分，仅覆盖运行期间可采样的时段。耗电历史保存在用户的应用支持目录。
- 应用读取本机传感器和当前用户的进程负载，再在本机显示。分享按钮分享 GitHub 下载链接。应用不会上传监测记录。
- 硬盘一栏默认使用本机可用的温度信息。若本机另装了兼容的「硬盘健康」应用，可显示它提供的内外接盘温度摘要。[另行下载硬盘健康](https://github.com/eric1144050245/DiskHealth/releases/latest)。

## 可选风扇控制

默认使用系统散热。仅用于监测时无需安装服务。当前版本的可选服务仅面向机型标识 **MacBookPro18,2** 且风扇上限为 5348 / 5776 RPM、温度传感器兼容的机器。可在「系统信息 → 硬件」查看机型标识。其他机型请使用系统散热。

在兼容设备上退出 MacPulse 后，可安装同版本 MacPulse-Fan-MacBookPro18.2.pkg，再打开应用。服务需要管理员权限，安装到系统的 PrivilegedHelperTools 和 LaunchDaemons 目录，负责执行风扇控制。应用与服务按版本配对。单独的安装包已检查内容，尚未在另一台 Mac 完成安装测试。

- 系统自动由 macOS 调节。
- 3A 自动根据持续 CPU、GPU 和任务负荷渐进调速，延迟降速以减少噪声波动。极端高温会全速保护。
- 手动按各风扇最高转速的百分比请求目标。0% 请求停转，硬件可能拒绝。非零低速受硬件下限约束。达到 90°C 全速，低于 85°C 恢复设置。手动停转不适合持续高负载。
- 退出应用或服务失去心跳时，服务尝试恢复系统控制。卸载前请切到系统自动并确认恢复，退出应用。安装过服务的用户可由管理员执行以下命令停用服务，再将对应的两个文件移入废纸篓。

```sh
sudo launchctl bootout system/local.gaomonitor.macpulse.fan
```

服务文件位于 `/Library/PrivilegedHelperTools/local.gaomonitor.macpulse.fan` 和 `/Library/LaunchDaemons/local.gaomonitor.macpulse.fan.plist`。

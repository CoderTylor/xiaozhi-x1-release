# 小智 X1 设备端安装与恢复

版本 `v2026.12.04` 冻结了经实机验证的 GS705B 启动器和原生语音程序 `sair 4.9.6`。安装器识别这一版和已验证的上一对程序，适用于已完成初始改造的同型设备。设备当前的工厂系统、启动链、显示驱动、原厂字体和本地音频服务是运行依赖。

此目录的公开发行包含安装工具、示例清单和许可说明。机器专用的可执行文件、网关地址、受信任的 CA 和自定义媒体放在所有者保管的 `private-payload/`，与公开版分开传输。示例清单只展示结构，实机检查以私有清单、包内 SHA-256 和设备端双程序指纹为准。

## 安装或恢复

Mac、Linux 或 Windows 上准备 Python 3.9 或以上和 Android platform-tools。用可传数据的 USB 线连接已启用 ADB 的 X1。没有其他 USB 设备时使用默认参数。已在电脑上连通并授权的局域网 ADB 设备也可以使用 `--serial` 显式选择。把私有包解压到安装脚本旁边的 `private-payload/`，或通过 `--payload PATH` 指定其目录。

macOS 可双击 `install.command`、`configure.command` 或 `rollback.command`。也可在终端运行相应的 Python 命令。

```sh
python3 x1_device.py check-package
python3 x1_device.py check
python3 x1_device.py install
python3 x1_device.py verify
```

安装前请让 X1 停在亮屏的待机时钟，结束正在进行的对话、计时器和秒表，并确认接下来五分钟没有需要响铃的闹钟。安装器核对实机程序版本、系统指纹、挂载、语音空闲状态和下一闹钟，预留写入及回滚空间，在设备本地保留原程序后才切换。当前版本已经匹配时，`install` 直接结束。原有 Wi‑Fi、城市、闹钟、角色设置和资源继续由设备原地使用。

实机完成校验后重启并验证新启动的程序。`verify` 通过 ADB 核对运行中的两个程序和本地原生语音版本，无需连接云服务。若设备刚启动，等时钟页出现再运行一次。需要撤回时执行 `python3 x1_device.py rollback`。已确认程序启动失败、ADB 仍可用且设备没有活动对话时，可用 `python3 x1_device.py recover` 复原设备本地校验过的上一对程序。两种回滚均依赖设备上已有的匹配副本。

## 云网关配置

`python3 x1_device.py configure` 通过隐藏输入提示接收所有者自己的网关 bearer。自动化可用 `--token-file PATH` 提供已另行保管的单行文件。原有配置在设备原地改名保留。如需恢复，运行 `python3 x1_device.py config-rollback`。

使用冻结二进制时，设备和服务端需继续使用编译时的同一个 WSS 地址、端口和路径。迁移服务但保留原地址时，在服务端使用能由设备现有信任锚验证且 SAN 覆盖该地址的服务端证书和对应私钥。证书链可由所有者保存的原 CA 签发。私有包只带公开信任锚。设备校验主机名及证书链，并依赖正确的 Linux UTC；应保留现有时钟启动环境。

地址或端口变化时，使用合法可用的原工程和 ARM Cortex-A5 soft-float uClibc 工具链重编 `sair`。在 `firmware/voice_core/src/websocket.c` 更新 `VOICE_WSS_PILOT_HOST` 和 `VOICE_WSS_PILOT_PORT`，并在 `firmware/voice_core/src/home_weather.c` 更新 `HOME_WEATHER_HOST`、`HOME_WEATHER_PORT` 和 `HOME_WEATHER_WSS`。原工程的 `firmware/voice_core/build.sh` 和 `firmware/build_ui.sh` 是各自的构建入口。验证目标 CA、SAN 和真机 WSS、天气后生成一份新的私有清单。此二进制快照的异址重建未在本包中验证。

## 本地媒体与版本依据

私有包含 37 个有实机指纹依据的自定义媒体，包括十二个角色闹钟混音、相应的原始闹铃与计时媒体，以及经校验的部分孙哥立绘。运行 `python3 x1_device.py restore-assets` 可补回这些文件中缺失的部分。已存在的文件由设备继续使用。

截至冻结，设备未重新连接以核对完整的角色、开机与唤醒媒体。未获当前版本指纹的素材继续由原设备提供。个人唤醒训练数据及用户录音留在原设备上。该包用于恢复最后验证的应用程序与已归档素材，初始改造和工厂系统依赖应预先就绪。

原生底座在 `xiaozhi-zhiban` 上演进。随附许可文件覆盖项目和已识别的第三方组件，工厂文件由设备原有系统提供。 [xiaozhi-zhiban 上游](https://github.com/moyu929/xiaozhi-zhiban)

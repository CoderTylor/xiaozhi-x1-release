# 小智 X1 双端固化版

**v2026.12.04 · 2026 年 12 月 4 日 · GS705B / Demo_7051H**

这次发布封存了 X1 上的自定义桌面和语音程序，以及 VPS 上配套的 Gemini 网关和 ZipVoice 语音服务。X1 完成首次安装后，开机直接进桌面，连上 Wi‑Fi 就能使用云端问答。日常运行只需要 X1、Wi‑Fi 和 VPS。

## 下载

在 [GitHub Releases](https://github.com/CoderTylor/xiaozhi-x1-release/releases/tag/v2026.12.04) 下载下面的参考包。仓库使用私有权限，浏览器需要登录有访问权限的 GitHub 账号。

| 文件 | 用途 |
| --- | --- |
| `xiaozhi-x1-device-v2026.12.04.tar.gz` | ADB 安装工具、模板和设备端恢复手册 |
| `xiaozhi-x1-cloud-v2026.12.04.tar.gz` | 云端应用、运行配置模板、依赖清单和一键安装工具 |
| `CHECKSUMS.sha256` | 两个压缩包的完整性校验 |

**实际恢复用本地完整包。** 设备运行文件带有当前部署地址，云端运行所需的角色声音素材也单独留在本地。完整包的文件名分别以 `device-local` 和 `cloud-local` 标识。GitHub 参考包加上对应的本地 `private-payload/` 或 `private-assets/` 也可以按各自手册安装。

把压缩包和对应的校验清单放在同一目录。macOS 用 `shasum -a 256 -c CHECKSUMS.sha256`，Linux 用 `sha256sum -c CHECKSUMS.sha256`。本地完整包使用 `CHECKSUMS-LOCAL.sha256`。

## 设备端

在 macOS 或 Linux 上安装 Python 3 和 [Android Platform-Tools](https://developer.android.com/tools/releases/platform-tools)，用 USB 连接 X1。如果当前版本可正常使用，可以直接做 `check` 核对版本。

```bash
umask 077
tar -xzf xiaozhi-x1-device-local-v2026.12.04.tar.gz
cd xiaozhi-x1-device-local-v2026.12.04
python3 x1_device.py check-package
adb devices -l
python3 x1_device.py check
python3 x1_device.py install
python3 x1_device.py verify
```

Mac 上也可以双击包里的 `install.command`。安装工具会先检查 X1 型号和当前程序摘要，把可回退的旧程序保存在设备上，然后重启。已经是本版的设备会报告无需升级。安装后 X1 每次开机自动启动桌面和语音程序。型号和基础版本要求、设备端连接配置、回退命令见 [设备端手册](DEVICE.md)。

## VPS 云端

在 Ubuntu 24.04 LTS x86_64 上解包。安装会校验文件并下载锁定的依赖和模型。第一次运行启动命令时，终端会引导你输入 Gemini API Key、设备与服务器共用的 Bearer Token，以及 X1 信任的 TLS 证书路径。Gemini API Key 和 Bearer Token 输入时不回显。[云端手册](CLOUD.md)

```bash
umask 077
tar -xzf xiaozhi-x1-cloud-local-v2026.12.04.tar.gz
cd xiaozhi-x1-cloud-local-v2026.12.04
sudo ./install.sh
sudo /usr/local/bin/x1-cloud start
sudo /usr/local/bin/x1-cloud status
```

也可以直接用 `sudo ./install.sh --start` 在一次命令里安装、填写并启动。只想先填写时用 `sudo /usr/local/bin/x1-cloud configure`。配置保存在 VPS 的 `/etc/x1-cloud/cloud.env`，需要手填时用 `sudoedit /etc/x1-cloud/cloud.env`。以后用 `sudo /usr/local/bin/x1-cloud start` 启动，`check` 检查运行依赖，`stop` 停止。已启用的服务会在 VPS 重启后自动启动。设备端连接使用 TCP 8443 的 WSS，语音合成 HTTP 服务只监听 VPS 本机。

## 恢复与迁移

- 当前 X1 出厂底包提供内核、系统和底层驱动。设备包更新自定义应用层。恢复原厂底包需要单独保留原厂工具和备份。
- 恢复原 VPS 时，沿用 X1 当前编译的地址、端口和设备信任的 CA。运行配置和证书由你在服务器本地恢复。现有部署若仍占用 8443，先按云端手册做切换，避免两个网关同时监听同一端口。
- 如果 VPS 换了地址，X1 语音程序和桌面天气的受信地址需要重新构建，再写入新服务器的地址和设备信任的 CA。原版设备二进制和云端包仍可用于恢复原部署。
- Gemini API Key、设备 Bearer Token、ADB 授权文件、服务器私钥、设备 Wi‑Fi 凭证、闹钟和会话记录保留在各自设备的本地环境。首次部署时由你重新填写所需配置。

## 版本依据

| 组件 | 冻结依据 |
| --- | --- |
| X1 `launcher` | `799b95868ecc93e9ca9b771b94214499`（MD5） |
| X1 `sair` 4.9.6 | `9a2666e92b329382fd64f8f06508eb99`（MD5） |
| 网关和语音服务 | 运行中的 VPS 白名单快照，包内附逐文件 SHA‑256 |
| 语音资源 | 保留当前孙哥的中英文访谈参考、川普与马斯克语音，以及设备所需的预制音频配置 |

两个归档各自有安装手册和校验清单。模型来源与第三方资源授权说明见各包的对应文档。

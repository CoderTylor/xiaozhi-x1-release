# X1 云端服务

适用于 Ubuntu 22.04 或 24.04 的 x86_64 VPS，建议至少 2 vCPU 和 2 GB 内存。使用独立云端服务即可，日常运行不需要 Mac。设备使用 TLS WebSocket，ZipVoice 只监听 VPS 回环地址。

## 在新 VPS 安装和启动

解压 `xiaozhi-x1-cloud-local-v2026.12.04.tar.gz` 后进入根目录。若使用 GitHub 源码或公开云端包，将另行保存的私有语音包解压到安装脚本旁的 `private-assets/`。直接从源码仓库安装时，先进入 `cloud/`。在包含 `install.sh` 的目录运行：

```bash
sudo ./install.sh
sudo x1-cloud start
```

首次启动会提示输入 Gemini API key，终端不回显输入。设备 token 可输入已有值，按 Enter 则生成新值。也可运行 `sudoedit /etc/x1-cloud/cloud.env`，按名称填写 `GEMINI_API_KEY`、`GATEWAY_DEVICE_TOKEN`、`GATEWAY_TLS_CERT` 和 `GATEWAY_TLS_KEY`。X1 使用相同的 `GATEWAY_DEVICE_TOKEN`，请只在私有会话中复制。文件权限为 `0600`。

网关默认在 `8443` 提供 `/ws` 和 `/home-weather`，默认 TLS 证书链和私钥在 `/etc/x1-cloud/tls/fullchain.pem` 和 `/etc/x1-cloud/tls/privkey.pem`。启动提示可指定其他已有文件，需让 `x1-cloud` 服务账号可读。将证书链和私钥放到默认位置的示例：

```bash
sudo install -o root -g x1-cloud -m 0640 /path/to/your/fullchain.pem /etc/x1-cloud/tls/fullchain.pem
sudo install -o root -g x1-cloud -m 0640 /path/to/your/privkey.pem /etc/x1-cloud/tls/privkey.pem
```

设备访问地址为 `wss://你的证书对应主机名:8443/ws`。证书必须覆盖设备使用的主机名或 IP，设备也须信任签发 CA。复用自签或私有 CA 时，请按设备说明安装 CA 的**公开证书**。云端只需要允许网关端口入站。ZipVoice 的 `18768` 绑定 `127.0.0.1`。换机时先在新 VPS 启动，验证后再修改设备地址和 token。如果 VPS IP 变了，X1 语音路由需要更新，主页天气的编译时 VPS 地址也需按设备说明重新构建发布。若同一 VPS 已有服务占用端口，启动会提示端口冲突。旧服务需由管理员单独处理。

在终端运行 `sudo ./install.sh --start`，可一次完成安装、首次配置和启动。已有完整配置和 TLS 文件时，可加 `--config /secure/path/cloud.env` 直接使用。启动需要通过本机 TTS 健康检查、证书匹配和有认证的 WSS 握手才会报告就绪。该检查不提交语音问答。

## 日常操作

```bash
sudo x1-cloud configure
sudo x1-cloud start
sudo x1-cloud status
sudo x1-cloud stop
sudo x1-cloud check
```

`configure` 只补齐缺少的设置。`start` 在验证就绪后设置开机启动。`stop` 停止当前两个服务。`check` 核对运行依赖和公共模型文件。网关日志可用 `sudo journalctl -u x1-cloud-gateway -n 50` 查看。

安装器会安装系统依赖并按 `requirements.lock` 校验 Linux amd64 的 Python 3.12 轮子哈希。Ubuntu 22.04 没有系统 Python 3.12 时，使用固定发布的便携版。`PUBLIC-ASSETS.json` 固定 ZipVoice、Vocos、英文词表、独立普通话识别、Sonic 和 DB-IP 数据库的来源与校验值。DB-IP 固定版本用于按公网地址粗略建议城市。缺少该数据库时仍可手动选城市并使用天气，但无法自动建议城市。

## 发布包和私有文件

源码中保留 `cloud.env.example`。有效配置、Gemini key、设备 token、服务器证书和私钥由部署者单独管理。私有语音包包含活跃的角色条件参考和设备预合成音频，不包含原始访谈、历史备份、旧设备配置、Wi-Fi 凭据或 TLS 材料。该包仅供有权使用这些参考音频的人在私有环境恢复服务。

`./install.sh --check` 可离线检查打包源码和私有语音包。`./install.sh --prepare-only --prefix /tmp/x1-cloud-check --cache /path/to/cache` 可在 Linux amd64 隔离环境构建程序，不注册系统服务。模型缓存可以包含 `PUBLIC-ASSETS.json` 指定的原始下载文件，或包含它指定的已解包文件结构。两种路径都会核验哈希。

## 第三方素材来源

- 运行时与模型分发见 [Sherpa-ONNX](https://github.com/k2-fsa/sherpa-onnx) 和 [ZipVoice 文档](https://k2-fsa.github.io/sherpa/onnx/tts/zipvoice.html)。ZipVoice 源码使用 Apache-2.0。此版本使用 Emilia 训练的权重，按[模型卡](https://huggingface.co/k2-fsa/ZipVoice#4-license)遵循 CC BY-NC，只能作非商业用途。安装器从上游获取权重。普通话识别来自 [Sherpa 小型在线模型页](https://k2-fsa.github.io/sherpa/onnx/pretrained_models/small-online-models.html)。
- 调速使用 Ubuntu 发行的 [Sonic 0.2.0-13build1](https://packages.ubuntu.com/noble/libsonic0)。
- IP 城市数据由 [DB-IP](https://db-ip.com/db/lite.php) 提供，采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。
- Ubuntu 未提供 Python 3.12 时使用 [Astral Python Standalone 20261201](https://github.com/astral-sh/python-build-standalone/releases/tag/20261201)。

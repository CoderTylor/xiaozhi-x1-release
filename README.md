# 小王 X1 · Gemini / 千问直连

[English](README.en.md) · [5.1.53 发布页](https://github.com/CoderTylor/xiaozhi-x1-release/releases/tag/v5.1.53)

**5.1.53 · 小智 X1（GS705B / Demo_7051H） · 适用于已适配的 5.1.52 设备**

小王直接连接 Gemini 或阿里云千问。回答用哪家、开口用什么声音，可以在设备上分别选。日常只需要 X1、能访问所选 API 的 Wi‑Fi 和自己的密钥。电脑用于 USB 更新，日常无需 Mac 或 VPS 常驻。

## 功能

| 功能 | 用法 |
| --- | --- |
| 问答服务 | 在「设置 → 问答服务」选 Gemini 或千问 Token Plan。支持中英文语音对话。 |
| 播报音色 | 在「设置 → 播报音色」选 Gemini Sulafat、千问龙安灵心或龙安鲁风。可以用 Gemini 回答、千问朗读，也可以反过来。切换从下一轮生效。 |
| 语音操作 | 说「你好小王」或「小王你好」，等待提示后再说。试试「明天早上七点设个闹钟」「设一个二十分钟的倒计时」或「把音量调到百分之五十」。执行后会报实际结果。 |
| 离线工具 | 可以手动设置单次或重复闹钟、计时器和节拍器，也可以打开秒表、待办清单和单位换算。闹钟和倒计时在本机响铃，可点屏幕停铃。 |

待机页可显示时钟、日期和天气。顶部下拉可以调 Wi‑Fi、音量和亮度。主页键打开本机工具。「小王」设置提供性格和本地对话记忆选项。

已有兼容 SD 卡主题库时，闹钟和倒计时可以继续使用原有铃声和画面。没有外部主题时，设备使用本机默认提示。

| 问答服务 | 播报音色 |
| --- | --- |
| ![千问 Token Plan 是当前问答服务](x1-5153-answer-service.png) | ![当前播报音色为龙安灵心，另外可选 Gemini Sulafat 和龙安鲁风](x1-5153-spoken-voice.png) |

## 第一次使用

1. 在设备上连接 Wi‑Fi。从屏幕顶部下拉，进入「设置 → 问答服务」。
2. **Gemini**。点 Gemini 行的「密钥管理」，在三个槽位中选一个，点「设置」填入自己的密钥。保存后点该行，确认显示「当前使用」。[获取 Gemini API Key](https://aistudio.google.com/apikey)
3. **千问**。点「设置密钥」，输入自己的 Token Plan 密钥。它以 `sk-sp-` 开头，千问问答与两款千问音色共用一把。只用千问朗读时，也可以在「播报音色」里点「千问密钥」。[阿里云 Token Plan 说明](https://help.aliyun.com/zh/model-studio/token-plan-speech-synthesis)
4. 分别选择问答服务和播报音色，回到时钟页试一句。选择跨服务组合时，两家都要先填密钥。密钥和选项保存在设备内部，重启后继续使用。

如果时钟还没显示天气，在「设置 → 城市与时间」选一个默认城市。

## USB 更新和回退

从发布页下载 `xiaowang-x1-5.1.53-usb.tar.gz` 和 `CHECKSUMS.sha256`。这是应用层更新包，适用于通过配对校验的 **5.1.52 语音程序和启动器**。原厂机和其他底包需要先完成对应适配。保留设备原有的机内回退档案。

在 macOS 或 Linux 准备 Python 3、`shasum` 和 [ADB Platform-Tools](https://developer.android.com/tools/releases/platform-tools)。用 USB 数据线连接 X1 并保持供电。让它停在时钟页，退出语音对话，结束倒计时和秒表。接下来五分钟内应无闹钟。

先校验下载包。`prepare-recovery.py` 通过 USB 只读备份设备上现有的 5.1.52 语音程序和启动器，并核对指纹。回退文件保存在解包目录。连接多台设备时，在备份和更新命令尾部加 `--serial` 和 `adb devices -l` 显示的 X1 序列号。

```sh
shasum -a 256 -c CHECKSUMS.sha256
tar -xzf xiaowang-x1-5.1.53-usb.tar.gz
cd xiaowang-x1-5.1.53-usb
shasum -a 256 -c SHA256SUMS
adb devices -l
python3 prepare-recovery.py
shasum -a 256 -c BINARY-SHA256SUMS
```

先做语音更新，再做界面更新。每步都等设备回到时钟并开机满 150 秒再继续。

```sh
sh voice/升级.sh check
sh voice/升级.sh apply
# 等待设备重启并稳定后继续
sh launcher/更新界面.sh check
sh launcher/更新界面.sh apply
```

回退时先回退界面，再回退语音。两步之间同样等待设备重启、回到时钟并开机满 150 秒。

```sh
sh launcher/回退界面.sh check
sh launcher/回退界面.sh apply
# 等待设备重启并稳定后继续
sh voice/回退.sh check
sh voice/回退.sh apply
```

如果校验报错，先看设备版本、时钟页和 USB 连接。若脚本在重启后报告验证超时，用同一条脚本的 `verify` 核对结果。

## 隐私

公开的 5.1.53 更新移除了硬编码的旧网关和默认城市。包内提供更新程序、USB 工具和校验清单。旧版回退文件、API 密钥、代理节点、Wi‑Fi 配置、ADB 授权、个人录音、会话记录和 SD 卡主题素材保存在本地。云端问答时，X1 将本轮录音发给所选问答服务，并把需要朗读的文本发给所选播报服务。

桌面巡游使用原创角色。

## 说话方式和提示音

像「2＋2 等于几」这样的轻松问题，小王经常会先答一句，再顺嘴吐槽。闹钟、设置回执和需要认真回答的问题照常说清楚。

唤醒、录音键、连接提示和常用回执可以用云端生成后存在本机的短音频。小王按当前播报音色选缓存，有现成的就直接播。定时提醒的背景铃声和说话声可分别设置。空白设备使用轻提示音，自己的语音缓存按包内 README 安装，重启一次即可。

# Xiaowang X1 · Gemini and Qwen

[简体中文](README.md) · [5.1.53 release](https://github.com/CoderTylor/xiaozhi-x1-release/releases/tag/v5.1.53)

**5.1.53 · Xiaozhi X1 (GS705B / Demo_7051H) · Requires the matching 5.1.52 installation**

Xiaowang connects directly to Gemini or Alibaba Cloud Qwen. Choose who answers and whose voice reads that answer on the X1. For everyday use, you need the X1, Wi‑Fi that can reach the chosen APIs, and your own credentials. A computer is needed for the USB update. The X1 runs on its own afterward, without a Mac or a VPS.

## What you can do

| Feature | How it works |
| --- | --- |
| Choose an answer service | Open **Settings → Answer service** (`问答服务`) and choose Gemini or Qwen Token Plan. Speak to the assistant in Chinese or English. |
| Choose a voice | Under **Settings → Spoken voice** (`播报音色`), select Gemini Sulafat, Qwen Longan Lingxin (`龙安灵心`), or Qwen Longan Lufeng (`龙安鲁风`). A Gemini answer can use a Qwen voice, and a Qwen answer can use Sulafat. Changes take effect on the next turn. |
| Give voice commands | Say “你好小王” or “小王你好” to wake Xiaowang, then wait for the prompt. Try “Set an alarm for 7 tomorrow morning,” “Start a 20-minute timer,” or “Set the volume to 50 percent.” Xiaowang confirms the result after carrying out the action. |
| Use offline tools | Set one-time or repeating alarms from the screen, or open the timer, stopwatch, metronome, checklist, or unit converter. Alarms and timers ring on the X1 and can be stopped from the screen. |

When a compatible theme library is already on an SD card, alarms and timers can use its existing sounds and visuals. The X1 uses its built-in alert when an external theme is unavailable.

| Answer service | Spoken voice |
| --- | --- |
| ![Qwen Token Plan selected as the answer service](x1-5153-answer-service.png) | ![Qwen Longan Lingxin selected, with Gemini Sulafat and Qwen Longan Lufeng also available](x1-5153-spoken-voice.png) |

## First use

1. Connect the X1 to Wi‑Fi. Swipe down from the top of the screen and open **Settings → Answer service** (`问答服务`).
2. **Gemini.** Open **Manage keys** (`密钥管理`) on the Gemini row. Tap **Set** (`设置`) on one of the three slots and enter your key. After saving, tap the slot row to make it active. [Get a Gemini API key](https://aistudio.google.com/apikey)
3. **Qwen.** Tap **Set key** (`设置密钥`) on the Qwen row and enter your Token Plan key. The key starts with `sk-sp-` and is shared by Qwen answers and both Qwen voices. You can also enter it from **Qwen key** (`千问密钥`) in the spoken voice settings. [Alibaba Cloud Token Plan documentation](https://help.aliyun.com/zh/model-studio/token-plan-speech-synthesis)
4. Select an answer service and a voice, return to the clock, and try a question. Enter both keys if you mix services. Your choices and keys are stored on the device and survive a restart.

If the clock has no weather, set a default city under **Settings → City and time** (`城市与时间`).

## USB update and rollback

Download `xiaowang-x1-5.1.53-usb.tar.gz` and `CHECKSUMS.sha256` from the release page. This application-level update requires the **matching 5.1.52 voice program and launcher**. Keep the existing on-device recovery archive. A factory X1 or a different firmware base requires the corresponding adaptation first.

On macOS or Linux, install Python 3, `shasum`, and [ADB Platform-Tools](https://developer.android.com/tools/releases/platform-tools). Connect the X1 with a USB data cable and keep it powered. Return to the clock, end the conversation, and stop any timers and stopwatches. Make sure no alarm is due in the next five minutes.

Verify the archive first. `prepare-recovery.py` reads the installed 5.1.52 voice program and launcher over USB, checks their hashes, and saves local copies for rollback. If more than one device is attached, append `--serial` and the X1 serial from `adb devices -l` to the backup and update commands.

```sh
shasum -a 256 -c CHECKSUMS.sha256
tar -xzf xiaowang-x1-5.1.53-usb.tar.gz
cd xiaowang-x1-5.1.53-usb
shasum -a 256 -c SHA256SUMS
adb devices -l
python3 prepare-recovery.py
shasum -a 256 -c BINARY-SHA256SUMS
```

Update the voice program first, then the launcher. After each reboot, let the X1 return to the clock and reach 150 seconds of uptime before continuing.

```sh
sh voice/升级.sh check
sh voice/升级.sh apply
# Wait for the device to restart and settle before continuing.
sh launcher/更新界面.sh check
sh launcher/更新界面.sh apply
```

To roll back, restore the launcher first and the voice program second. Wait for the clock and 150 seconds of uptime between the two steps.

```sh
sh launcher/回退界面.sh check
sh launcher/回退界面.sh apply
# Wait for the device to restart and settle before continuing.
sh voice/回退.sh check
sh voice/回退.sh apply
```

If the preflight fails, check the installed version, the clock screen, and the USB connection. If verification times out after rebooting, rerun the same script with `verify` to check the result.

## Privacy

The standby screen shows the clock, date and weather. Swipe down for Wi-Fi, volume and brightness. Press Home for the device tools. The Xiao Wang settings include personality and local conversation memory.

The public 5.1.53 build removes the hard-coded legacy gateway and default city. The archive contains the updated programs, USB tools, and checksums. Rollback files, API keys, proxy nodes, Wi‑Fi settings, ADB credentials, personal recordings, conversation history, and SD card themes stay local. For a cloud conversation, the X1 sends that turn’s audio to the selected answer service and sends the text to be spoken to the selected voice service.

The clock animations use original characters.

## Tone and audio cues

Light questions often get a short, dry aside after the answer. Alarms, device confirmations and serious questions get a straight response.

The device can play cloud-generated clips from local storage for wake, the record button, connection errors and other common notices. Clips follow the selected playback voice. Alarm music and the spoken cue are separate. A fresh install uses a soft chime. The README in the USB archive explains how to add your own clips and restart once to load them.

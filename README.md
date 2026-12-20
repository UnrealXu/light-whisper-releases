# 轻语 Whisper · macOS

在 Apple Silicon Mac 上离线听写中文和英文。应用内置 Qwen3-ASR 0.6B 4-bit 模型和 MLX 运行环境，录音时可以看到实时字幕。

## [下载最新版本](https://github.com/UnrealXu/light-whisper-releases/releases/latest)

1. 使用搭载 Apple 芯片、运行 macOS 15 或更高版本的 Mac。在发布页的 Assets 中下载以 AppleSilicon.dmg 结尾的文件。
2. 打开 DMG，将「轻语 Whisper」拖入「应用程序」，从「应用程序」启动。首次使用时按需允许麦克风和辅助功能权限。
3. 在设置中点击「检查更新」。发现新版后选择安装并重启。可以开启每日检查。下载与检查更新均无需登录 GitHub。

1.5.0 及更早版本请先手动安装一次新版。当前发布包使用 Apple Development 签名，未经 Apple 公证，macOS 可能阻止首次启动。请核对发布来源和 SHA256SUMS。应用内更新会在安装前校验签名。

## 来源和许可

本仓库仅分发 macOS 版本和更新文件。基于 [Yipeng Sun 的轻语](https://github.com/sypsyp97/light-whisper) 修改，Copyright (c) 2026 Yipeng Sun。UnrealXu 修改了 Apple Silicon 推理、悬浮字幕、界面与更新流程。应用按 [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) 非商业性使用，详见 LICENSE。请保留署名并注明修改。

[Qwen3-ASR-0.6B](https://huggingface.co/Qwen/Qwen3-ASR-0.6B) 使用 [MLX Community 的 4-bit 量化版本](https://huggingface.co/mlx-community/Qwen3-ASR-0.6B-4bit)，适用 Apache License 2.0，见 Qwen-LICENSE.txt。第三方组件各自适用其许可。

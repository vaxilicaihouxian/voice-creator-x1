---
name: dsh-dots-voiceover
description: 让本机 DeepSeek Harness 用 dots.tts MeanFlow INT8 为定稿旁白配音或更换视频旁白，包含选音、逐句对时、语音质检及混音。可独立调用，接收 astra-dsh-video 的配音交接材料。
---

# 本机 INT8 配音

## 准备

- 使用用户给定的定稿或 Astra 定稿。给视频配音时，取逐句时间窗和含音效、背景音乐的底片。若只有已有旁白的混合音轨，找原工程的伴奏分轨或复现伴奏，再合入新配音。
- 用户指定音色、语速或提供可使用的声音样例时，沿用其要求。用户只说“新闻音色”，或新闻题材的配音未指定音色时，默认使用下方的普通话新闻男声，无需另行确认。
- 其他题材未指定音色时，可按需要确认男声或女声、语速和情绪。用户交由你选时，可在新闻男声、沉稳自然的普通话讲述男声和清晰自然的普通话讲述女声中按题材选用。已有档案直接复用，整片使用同一人声。
- 复用已验证档案时，批量前用一两句短样检查兼容性、读音和语速，无需重新挑声或建档。用户要求试听或挑选时，先交试音。
- DSH 负责合成、对时与混音。逐字沿用定稿。超出时间窗且轻微调速无法解决时，回报句子与时间点，由文稿作者处理。

## 默认音色 · 普通话新闻男声

清晰的中音男声，节奏平稳，适合新闻播报和政策解说。档案取自 dots.tts 本机生成的合成语音。

- 档案路径相对于本技能目录为 `assets/news_male_cn.dtprofile`。用 `--profile` 传入整个档案目录的绝对路径。
- 已验证参数为 MeanFlow INT8、`--language CN --num-steps 4 --seed 7`。语速默认参考 `0.95` 倍保音高调速，可按视频时间窗调整。
- 将档案绝对路径写入 DSH 制作单。若工作区写入策略限制从项目外读取，可将档案复制到项目内后传入对应路径。

## 本机运行方式

用 [dots.tts](https://github.com/studio-dots-ai/dots.tts) 的本机 MLX 实现。已验证组合为 `~/Music/dots-tts-demo/.venv-mf/bin/dots-tts`（`dots-tts-mlx 0.7.0`）和 `~/Music/dots-tts-demo/weights/mf-int8`。用权重 `config.json` 核对 8 位量化和 MeanFlow，读取当前 CLI 的 `--help` 确认参数和默认求解步数。此组合实测 MeanFlow 4 步。环境变化时先验证软件、算法和权重匹配，并试出可解码的 WAV，再批量运行。找不到匹配组合时回报具体缺项。

本机 CLI 使用 `--model`、`--text`、`--num-steps`、`--out-path` 和 `--out-prefix`。参考音用 `--ref-audio` 和 `--ref-text`，或用 `--enroll` 和 `--profile-out` 建档并通过 `--profile` 复用。以当地已安装 CLI 帮助为准。一次批量生成：在同一个进程加载模型一次，复用锁定的声音档案和参数，逐句保存 WAV 及合成参数。

从项目根目录给 DSH 派单。制作单写清定稿、时间窗、选定声音、权重、允许写入的输出目录、是否需要混音及验证条件。

先安装 DeepSeek Harness。随技能提供的 `scripts/dsh-handoff` 支持通过 `DSH_CLI` 指定可执行文件，也能查找 macOS 应用自带的 CLI 或 PATH 中的 `dsh`。凭据用环境变量 `DEEPSEEK_API_KEY` 提供，也可由脚本在本机读取 DSH 已保存的凭据。运行时目录默认每次新建，可用 `DSH_HANDOFF_HOME` 指定私有可写目录；通过 `--session-id` 续跑时沿用原目录。

```bash
skill_dir="${CODEX_HOME:-$HOME/.codex}/skills/dsh-dots-voiceover"
bash "$skill_dir/scripts/dsh-handoff" \
  --json --approval-policy never --permission-mode workspace-write - \
  < voiceover-brief.txt > dsh-voiceover.jsonl 2> dsh-voiceover.err
```

安装在其他位置时，将 `skill_dir` 设置为实际技能目录。核对退出码、非空的 `final.text` 和约定产物。遇到嵌套沙箱问题，保留原始报错并切换到支持该权限模式的调用环境。

## 验收与交付

- 按句核对非空音频、音量、时长和时间窗。轻微超时可保音高调速，禁止截断台词。
- 默认只做一次局部调整。把超时、漏读和确认的误读集中在同一轮处理，只重合成受影响的句子，复核修订句后混音交付。禁止因个别句子或自动转写差异重跑全片。需要改音色或再开一轮时，由用户决定。
- 本机 Whisper 可辅助排查漏读、重读和误读。同音字差异只标记待听，除非有证据表明确实读错。交付说明实际做了哪些检查、哪些疑点尚待试听。
- 交付独立旁白 WAV。需要成片时与伴奏底片混音，使用 FFmpeg 复制视频流并另存新 MP4，核对音视频时长、字幕时间窗和声轨。保留原视频。

---
name: meeting-summary
description: |
  会议录音 → 结构化纪要的全流程 skill。支持 Step ASR 转写、pyannote 说话人分割、声纹实名匹配、LLM 摘要生成。

  触发条件：
  (1) 用户发送会议录音文件（mp3/wav/ogg/opus/m4a/flac）
  (2) 用户说"总结会议"、"会议纪要"、"帮我总结录音"、"meeting summary"
  (3) 用户说"注册声纹"、"记住我的声音"、"enroll voiceprint"
  (4) 用户说"谁在说话"、"识别说话人"、"identify speaker"
  (5) 用户发送音频文件并要求转写、标注说话人

  依赖：
  - StepFun API Key（ASR + LLM）— 申请地址 https://platform.stepfun.com/
  - ffmpeg（音频预处理）
  - Python: numpy, scipy, soundfile, onnxruntime
  - 可选：pyannote.audio（独立 venv，需 PyTorch）
  - 详见 references/setup-guide.md
version: 2.0.0
tags:
  - meeting
  - asr
  - speaker-diarization
  - voiceprint
  - summary
  - transcription
  - step-asr
  - pyannote
---

# Meeting Summary Skill

录音 → 转写 → 说话人分割 → 声纹匹配 → LLM 纪要。编排型 pipeline，每一步有缓存，支持增量处理。

## 依赖与安装

**完整安装指南**：读取 `{baseDir}/references/setup-guide.md`

快速检查清单：
- [ ] ffmpeg 已安装
- [ ] `~/.stepfun_api_key` 已配置（StepFun API Key）
- [ ] `pip3 install numpy scipy soundfile onnxruntime`
- [ ] wespeaker ONNX 模型已下载到 `models/speaker-embedding/`
- [ ] （可选）pyannote venv 已配置，`MEETING_SUMMARY_PYANNOTE_PYTHON` 已设

## Pipeline 流程

```
1. ffmpeg 预处理 → 16kHz 单声道 WAV
2. Step ASR 文件上传 → 全文转写（带缓存）
3. LLM 估计说话人数（基于转写文本）
4. 按固定时长切 chunk → 分析语音占比和 region count
5. 对高信息量 chunk 跑 pyannote diarization（带缓存）
6. 已知声纹实名映射
7. 未知说话人占位为 Speaker_A/B/C
8. LLM 生成结构化 summary + markdown 纪要
```

## 使用方式

### 完整会议处理

```bash
python3 {baseDir}/scripts/meeting-summarize.py \
  --audio /path/to/meeting.m4a \
  --out /tmp/meeting-summary.json \
  --minutes-out /tmp/meeting-summary.md
```

### 指定说话人数 + 人名映射

```bash
python3 {baseDir}/scripts/meeting-summarize.py \
  --audio /path/to/meeting.m4a \
  --num-speakers 4 \
  --speaker-map /tmp/speaker-map.json \
  --out /tmp/meeting-summary.json \
  --minutes-out /tmp/meeting-summary.md
```

speaker-map.json 格式：
```json
{
  "Speaker_A": "张三",
  "Speaker_B": "李四",
  "Speaker_C": "王五",
  "Speaker_D": "赵六"
}
```

### 快速模式（只补关键 chunk）

```bash
python3 {baseDir}/scripts/meeting-summarize.py \
  --audio /path/to/meeting.m4a \
  --max-new-chunks 2 \
  --speaker-map /tmp/speaker-map.json \
  --out /tmp/summary.json \
  --minutes-out /tmp/summary.md
```

### 仅转写

```bash
python3 {baseDir}/scripts/meeting-summarize.py \
  --audio /path/to/meeting.m4a \
  --transcript-only
```

### 带历史纪要做风格参考

```bash
python3 {baseDir}/scripts/meeting-summarize.py \
  --audio /path/to/meeting.m4a \
  --reference /path/to/older-summary.md \
  --out /tmp/summary.json
```

## 声纹管理

```bash
# 注册声纹（3-10秒清晰语音）
python3 {baseDir}/scripts/voiceprint-manager.py enroll --name "Jack" --audio /path/to/voice.wav

# 识别说话人
python3 {baseDir}/scripts/voiceprint-manager.py identify --audio /path/to/audio.wav --json

# 查看已注册声纹
python3 {baseDir}/scripts/voiceprint-manager.py list

# 删除声纹
python3 {baseDir}/scripts/voiceprint-manager.py delete --name "Jack"
```

## OpenClaw Agent 调用策略

### 收到录音要纪要时
1. 跑主脚本，读取输出 JSON
2. 向用户展示 `summary_markdown`
3. 带上 `open_questions`（待确认说话人）和 `confidence_flags`（低置信度警告）
4. 用户确认人名后，用 `--speaker-map` 复跑

### 估人数建议
- 默认 LLM 估人数可能偏低（用 step-flash 时）
- Agent 可以直接分析转写文本，自行判断说话人数，传 `--num-speakers`
- 建议 `max(4, llm_estimate)` 作为保守下限

### 大录音处理
- 30+ 分钟的录音，pyannote CPU 推理很慢
- 推荐用 `--max-new-chunks 2-3` 先出纪要，后续补 chunk
- ASR 和 diarization 都有缓存，改人名/格式不需要重跑

## 输出 JSON 字段

| 字段 | 说明 |
|------|------|
| `audio_file` | 输入音频路径 |
| `speakers` | 说话人列表（含 display_name, source, segment_count, confidence） |
| `segments` | 带说话人标注的文本片段 |
| `transcript` / `full_text` | 完整转写文本 |
| `summary` | 结构化摘要对象（key_points, decisions, action_items, risks） |
| `summary_markdown` | 可读的 markdown 会议纪要 |
| `open_questions` | 待确认事项 |
| `confidence_flags` | 低置信度警告 |
| `speaker_review` | speaker_hint → 最终 speaker 的校对视图 |
| `speaker_count_estimate` | LLM 估人数结果 |
| `diarization_meta` | chunk 计划和优先级信息 |

## 缓存机制

缓存目录：`cache/meeting-summary/`

- **ASR 缓存**：`<audio_hash>--asr--<lang>.json` — 同一音频不重复转写
- **Diarization chunk 缓存**：`<audio_hash>--chunk-diarization--<speakers>--<chunk_idx>--<start>--<end>--<mode>.json`
- 改 speaker-map 或纪要格式时，不需要重跑 ASR 和 diarization

## 已知限制

- pyannote CPU 推理慢（30 分钟音频可能需要 30-60 分钟），推荐 GPU 或 MPS
- StepFun ASR 文件上传有 25MB 限制，超大文件需先压缩
- 声纹匹配阈值 0.50（较保守），新说话人可能被标为 Unknown
- LLM 估人数在口语化/多人插话场景容易低估

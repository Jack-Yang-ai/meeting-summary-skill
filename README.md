# Meeting Summary Skill 🎙️

Meeting recording → structured meeting minutes. Built for [OpenClaw](https://github.com/openclaw/openclaw) agents.

## Features

- **Step ASR** transcription (file upload, cached)
- **pyannote** speaker diarization (chunked, selective, cached)
- **Voiceprint** matching for real-name speaker identification
- **LLM** speaker count estimation + structured summary generation
- **Fast mode**: only process high-priority chunks, get minutes quickly

## Pipeline

```
Audio → ffmpeg preprocess → Step ASR → LLM estimate speakers
     → chunk analysis → selective pyannote diarization
     → voiceprint matching → LLM summary → Markdown minutes
```

## Quick Start

```bash
# Install dependencies
pip3 install numpy scipy soundfile onnxruntime

# Set up StepFun API key (get from https://platform.stepfun.com/)
echo "your-key" > ~/.stepfun_api_key

# Run
python3 scripts/meeting-summarize.py \
  --audio recording.m4a \
  --out /tmp/summary.json \
  --minutes-out /tmp/summary.md
```

## Full Setup

See [references/setup-guide.md](references/setup-guide.md) for complete installation including pyannote, voiceprint models, and all dependencies.

## OpenClaw Installation

```bash
clawhub install meeting-summary
```

## License

MIT

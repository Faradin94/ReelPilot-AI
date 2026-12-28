<p align="center">
  <img src="assets/banners/reelpilot-banner.png" alt="ReelPilot AI — Local video intelligence studio" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11%2F3.12-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Local%20AI-Qwen%202.5-17A673?style=flat-square" alt="Qwen">
  <img src="https://img.shields.io/badge/Speech-Faster--Whisper-4C77C2?style=flat-square" alt="Faster-Whisper">
  <img src="https://img.shields.io/badge/Media-FFmpeg-207A40?style=flat-square&logo=ffmpeg&logoColor=white" alt="FFmpeg">
  <img src="https://img.shields.io/badge/Source-Private-59667A?style=flat-square" alt="Private source">
</p>

# ReelPilot AI 3.0

**A privacy-first AI video automation studio that transforms long recordings into captioned, ready-to-review short-form video drafts — using local AI inference, without paid API calls.**

Portfolio showcase by [Fardin Awati](https://github.com/Faradin94). AI-assisted project development, real local model inference and verified development tests. Proprietary application source is private.

[Product walkthrough](#product-walkthrough) · [Architecture](#architecture) · [Validation](#verified-development-results) · [Commercial use](#commercial-potential) · [Documentation](#documentation)

## Why ReelPilot?

An editor repurposing a podcast or interview has to listen through footage, identify complete and compelling moments, prepare subtitles, reframe the video and repeatedly export deliverables. Cloud AI services can add usage costs and require footage to leave the local machine.

ReelPilot automates the first-draft workflow while keeping editorial control with the user. Speech recognition produces actual timed transcript cues, a compact local language model evaluates candidate moments, and FFmpeg automatically renders clips and captions.

| Local AI | Controlled automation | Delivery |
|---|---|---|
| Faster-Whisper + Qwen | Grounded clip boundaries, validated model output, review/approval | Branded MP4, SRT captions, CSV and JSON |

## Product walkthrough

1. Import an authorized long-form recording and define the audience and clip length.
2. Start the automatic pipeline; local Whisper generates timestamped speech cues.
3. Qwen evaluates grounded candidates and generates titles, hooks, captions and editorial reasons.
4. FFmpeg renders draft reels with synchronized captions and branding.
5. Review clips in context, refine metadata or trims, approve and deliver.

> The browser-based interface is implemented. Live dashboard capture was blocked by a local Chromium crash in the showcase environment; the output evidence below is from real application exports, not UI mockups.

### Actual generated reels

These are the original controlled synthetic spoken-video fixture and actual exported files from the local AI test. They are **not customer footage or designed mockups**.

| Before: original source | After: two captioned vertical drafts |
|:---:|:---:|
| <img src="assets/demo/source-frame.png" width="380" alt="Actual source video frame"> | <img src="assets/demo/reel-01-frame.png" width="155" alt="Actual reel 1 frame with captions"> <img src="assets/demo/reel-02-frame.png" width="155" alt="Actual reel 2 frame with captions"> |
| [Original source MP4](assets/demo/source.mp4) · 67.917 seconds | [Reel 1 MP4](assets/demo/reel-01.mp4) · [Reel 2 MP4](assets/demo/reel-02.mp4) |

**Caption evidence:** [Full recognized transcript](assets/demo/transcript.srt) · [Reel 1 captions](assets/demo/reel-01.srt) · [Reel 2 captions](assets/demo/reel-02.srt).

The test verifies caption timing, output dimensions and retained audio. The examples use vertical fit to preserve all source content; they are not face-tracked crops.

## Architecture

![Local AI workflow](assets/diagrams/architecture.png)

```mermaid
flowchart LR
  A[Authorized local video] --> B[FFmpeg audio extraction]
  B --> C[Faster-Whisper speech recognition]
  C --> D[Timed transcript and candidate windows]
  D --> E[Local Qwen evaluator]
  E --> F[JSON and timestamp validation]
  F --> G[FFmpeg rendering]
  G --> H[Draft MP4 and SRT]
  H --> I[Human review and approval]
  I --> J[Delivery]
```

The private application uses a browser-based studio, loopback Python HTTP service, local project files and JSON persistence. One background worker manages real processing progress. No remote model fallback, customer database or paid API credentials are required.

## AI engineering and implementation

| Capability | Actual implementation |
|---|---|
| Automatic speech recognition | Faster-Whisper, Tiny CPU INT8 tested; word timestamps grouped into cues |
| Local LLM | Qwen2.5 1.5B Instruct, quantized Q4_K_M GGUF, llama-cpp-python |
| Prompt engineering and NLP | Audience-aware editorial evaluation of transcript candidate excerpts |
| Grounding and structured output | Candidate IDs, JSON schema, validated boundaries, score and metadata |
| Workflow automation | Background jobs, persistent project results, explicit review and approval |
| Media pipeline | FFmpeg extraction and H.264/AAC rendering; subtitle overlay and export manifests |
| Privacy controls | Loopback-only service, session token and host/origin validation, local data |
| Offline execution | Model weights downloaded once; inference on CPU, no charged per-use AI API |

The compact LLM supports low-cost execution rather than guaranteeing editorial quality. Model scores are estimates of editorial suitability, not predictions of engagement.

## Verified development results

![Measured test results](assets/diagrams/test-results.png)

| Validation | Recorded result |
|---|---:|
| Unit tests | 14/14 passed |
| Integration checks | 10/10 passed |
| Source duration | 67.917 s |
| Processing time on build machine | 35.55 s |
| Timestamped cues | 25 |
| Controlled-fixture word error rate | 3.61% |
| Generated draft reels | 2 (38.833 s and 24.5 s) |
| Export resolution | 720 × 1280 |
| Network-model calls | 0 in tested inference path |

**Test scope:** controlled synthetic English speech, Linux CPU build environment, two actual local model runs. These results do not predict real customer accuracy or device performance. Windows setup, multilingual performance, production security and real client acceptance remain unverified. Network-model-call count is based on the tested inference path, not a packet capture.

[Detailed testing and evidence](docs/Testing-and-Validation.md) · [Unit log](docs/unit-test-results.txt) · [Integration records](docs/integration-test-results.json) · [End-to-end result](docs/real-local-test-results.json)

## Technical challenges and solutions

- **Fabricated timestamps:** restrict clip selections to grounded transcript candidates rather than arbitrary model timecodes.
- **Variable model output:** validate schema, candidate IDs and scores; reject invalid outputs. Duplicate generic titles can fall back to source-grounded phrasing.
- **Decoder compatibility:** FFmpeg decodes audio to PCM before passing it to the speech model.
- **Caption synchronization:** use recognized word timings and time-relative SRT captions for each output.
- **Review integrity:** automatic rendering produces drafts; explicit human approval remains necessary.
- **Cost and privacy:** CPU-oriented model quantization, no cloud inference or automatic public upload. Local files must still be protected with OS access control and encryption where needed.

## Commercial potential

Target users include podcast producers, agencies, educational teams and independent creators. The potential value is a reduced manual first-draft workload and private handling of authorized footage. Local AI API cost is zero per inference call, but hardware, power, storage, review and support still cost money. Validate actual productivity on representative footage before pricing a service.

## Implemented vs planned

| Implemented | Planned or unverified |
|---|---|
| Local ASR and LLM, automated draft rendering, timestamped subtitles, fit/crop/square/original formats, branded exports and review | Face-aware reframing, more advanced styles, additional model adapters, authorized publishing integrations |
| 14 unit and 10 integration checks, end-to-end actual model run and output verification | Windows acceptance, representative real client benchmarks, multilingual validation, production security audit |

## Documentation

| Document | Focus |
|---|---|
| [Business overview](docs/Business-Overview.md) | Problem, customer and product value |
| [Technical architecture](docs/Technical-Architecture.md) | Components, workflow and security boundaries |
| [AI engineering](docs/AI-Engineering.md) | Models, quantization, prompts and validation |
| [Testing and validation](docs/Testing-and-Validation.md) | Measured evidence and limitations |
| [Commercial use cases](docs/Commercial-Use-Cases.md) | Operating cost and realistic pilot strategy |
| [Roadmap](docs/Roadmap.md) | Implemented vs future capabilities |

## Developer and intellectual property

**Fardin Awati** · [GitHub profile](https://github.com/Faradin94)

This is a public, professional showcase of a private application. No complete source code, installers, model weights, credentials or customer data are distributed here. Authorized demonstrations and commercial licensing discussions are available upon request. Third-party models and dependencies retain their own licenses. See [Copyright](COPYRIGHT.md).

© 2026 Fardin Awati. All rights reserved to the extent applicable.

<p align="center">
  <img src="assets/banners/reelpilot-banner.png" alt="ReelPilot AI — Local video intelligence studio" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11%2F3.12-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Local%20AI-Qwen%202.5-17A673?style=flat-square" alt="Qwen">
  <img src="https://img.shields.io/badge/Speech-Faster--Whisper-4C77C2?style=flat-square" alt="Faster-Whisper">
  <img src="https://img.shields.io/badge/Media-FFmpeg-207A40?style=flat-square&logo=ffmpeg&logoColor=white" alt="FFmpeg">
  <img src="https://img.shields.io/badge/Version-3.1-17A673?style=flat-square" alt="Version 3.1">
  <img src="https://img.shields.io/badge/Privacy-Local--first-59667A?style=flat-square" alt="Local-first privacy">
  <img src="https://img.shields.io/badge/Source-Proprietary-59667A?style=flat-square" alt="Proprietary source">
</p>

# ReelPilot AI 3.1 — Local AI Studio

**A privacy-first AI video automation studio that transforms long recordings into captioned, ready-to-review short-form video drafts — using local AI inference, without paid API calls.**

Portfolio showcase by [Fardin Awati](https://github.com/Faradin94). AI-assisted project development, real local model inference and verified development tests. Proprietary application source is private.

[Visual showcase](#visual-showcase) · [What’s new in 3.1](#whats-new-in-31) · [Product walkthrough](#product-walkthrough) · [Architecture](#architecture) · [Validation](#verified-development-results) · [Documentation](#documentation)

<p align="center">
  <img src="assets/screenshots/04-export-library-delivery-management.png" alt="ReelPilot AI 3.1 Export Library showing completed captioned vertical reels, MP4 and SRT downloads, delivery manifests, storage size, and bulk deletion controls" width="100%">
</p>

<p align="center"><em>ReelPilot AI 3.1 Export Library — completed vertical drafts, captions, delivery manifests and storage-aware export management.</em></p>

## Why ReelPilot?

An editor repurposing a podcast or interview has to listen through footage, identify complete and compelling moments, prepare subtitles, reframe the video and repeatedly export deliverables. Cloud AI services can add usage costs and require footage to leave the local machine.

ReelPilot automates the first-draft workflow while keeping editorial control with the user. Speech recognition produces actual timed transcript cues, a compact local language model evaluates candidate moments, and FFmpeg automatically renders clips and captions.

| Local AI | Controlled automation | Delivery |
|---|---|---|
| Faster-Whisper + Qwen | Grounded clip boundaries, validated model output, review/approval | Branded MP4, SRT captions, CSV/JSON manifests and local storage management |


## Visual showcase

The screenshots below are genuine captures from the ReelPilot AI 3.1 local application. They show the working interface and real project/export state; no interface mockups have been substituted.

### AI Clip Studio — automatic reel generation

Import an authorized long-form video and start the local pipeline from one workspace. ReelPilot coordinates speech recognition, local Qwen analysis and captioned draft rendering without requiring a paid AI API or a manually pasted transcript. The dashboard keeps source status, clip candidates, approvals and exported assets visible throughout the workflow.

**Business value:** creators and editors can move from a long recording to reviewable short-form drafts through one controlled local workflow instead of coordinating separate transcription, analysis, captioning and rendering tools.

<p align="center">
  <img src="assets/screenshots/01-clip-studio-automatic-reel-generation.png" alt="ReelPilot AI 3.1 Clip Studio showing automatic reel generation, local Qwen and Whisper readiness, source video import, workflow metrics, and an empty clip-candidate review panel" width="100%">
</p>

### Analysis workspace — transcription and intelligent clip selection

The analysis workspace lets the operator define the channel, audience, content goal, clip duration range and maximum number of candidates. A timestamped transcript can be produced locally or imported, then evaluated using the offline rules engine, a ChatGPT-assisted JSON workflow, or the local Qwen model. Editorial scores are presented as estimates for review—not as predicted views.

**Business value:** audience-aware candidate selection focuses human review on moments that are more likely to be complete, relevant and usable, while explicit duration and quantity controls keep the output aligned with the publishing brief.

<p align="center">
  <img src="assets/screenshots/02-analysis-workspace-local-transcription.png" alt="ReelPilot AI 3.1 analysis workspace showing audience and content-goal controls, clip duration settings, timestamped transcript input, local transcription, and offline, ChatGPT, and Local AI analysis options" width="100%">
</p>

### Project and storage management

Version 3.1 makes local workspace housekeeping visible and deliberate. Projects display real filesystem storage measurements, ready status and clip counts. Operators can open a project, select multiple projects, or use individual project actions when storage needs to be reclaimed.

**Business value:** large source videos and generated assets can be audited before deletion, reducing the risk of uncontrolled disk growth while keeping project ownership and cleanup decisions with the operator.

<p align="center">
  <img src="assets/screenshots/03-project-storage-management.png" alt="ReelPilot AI 3.1 Projects page showing local project storage measurements, clip counts, ready status, multi-selection, bulk deletion, refresh, and individual project actions" width="100%">
</p>

### Export Library — delivery and export lifecycle management

Completed exports are grouped by batch with progress, total storage size, generated reel previews, duration, caption-cue counts, MP4 downloads, SRT subtitle files and CSV/JSON delivery manifests. Individual reels, selected exports and complete export batches can be managed from the same delivery view.

**Business value:** production teams can review, download, hand over or remove deliverables without searching through unmanaged folders, while manifests preserve a clear record of what was generated.

<p align="center">
  <img src="assets/screenshots/04-export-library-delivery-management.png" alt="ReelPilot AI 3.1 Export Library showing a completed export batch, generated vertical reel previews, MP4 and SRT downloads, caption counts, file sizes, manifests, and individual and bulk deletion controls" width="100%">
</p>

## What’s new in 3.1

ReelPilot AI 3.1 focuses on safe local workspace and storage lifecycle management:

- Individual and bulk project deletion.
- Individual and bulk export deletion.
- Complete export-batch deletion.
- Local storage management across projects and exports.
- Real filesystem storage measurements instead of estimated project sizes.
- Safe temporary-file cleanup.
- Permanent-deletion confirmation before destructive actions.
- Active-processing protection so work in progress is not removed accidentally.

These controls complement the existing local transcription, clip-selection, captioning, rendering, review and delivery workflow. They do not change the product’s local-first privacy model or require a paid AI API.

## Product walkthrough

1. Import an authorized long-form recording and define the audience and clip length.
2. Start the automatic pipeline; local Whisper generates timestamped speech cues.
3. Qwen evaluates grounded candidates and generates titles, hooks, captions and editorial reasons.
4. FFmpeg renders draft reels with synchronized captions and branding.
5. Review clips in context, refine metadata or trims, approve and deliver.
6. Audit project/export storage and remove obsolete work through confirmed, processing-aware deletion controls.

> The interface screenshots above and the generated-reel evidence below come from the real local application and its exports. They are not UI mockups.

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

The private application uses a browser-based studio, loopback Python HTTP service, local project files and JSON persistence. One background worker manages real processing progress. Version 3.1 adds filesystem-backed storage measurement and guarded project/export deletion. No remote model fallback, customer database or paid API credentials are required.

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
| Storage lifecycle | Real filesystem measurements, individual/bulk deletion, batch cleanup, confirmation and active-processing protection |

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
| Local ASR and LLM, automated draft rendering, timestamped subtitles, fit/crop/square/original formats, branded exports, review, project/export storage management and guarded deletion | Face-aware reframing, more advanced styles, additional model adapters, authorized publishing integrations |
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
| [Screenshot index](assets/screenshots/README.md) | Genuine ReelPilot AI 3.1 interface captures and feature descriptions |

## Developer and intellectual property

**Fardin Awati** · [GitHub profile](https://github.com/Faradin94)

This is a public, professional showcase of a private application. No complete source code, installers, model weights, credentials or customer data are distributed here. Authorized demonstrations and commercial licensing discussions are available upon request. Third-party models and dependencies retain their own licenses. See [Copyright](COPYRIGHT.md).

© 2026 Fardin Awati. All rights reserved to the extent applicable.

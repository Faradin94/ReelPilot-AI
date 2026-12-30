[![ReelPilot AI — Turn a recording into captioned clips locally. A 67.917-second synthetic clip processed locally in 35.55 seconds.](overview-card.svg)](#verified-development-results)

![Python](https://img.shields.io/badge/Python-244C78?style=flat&logo=python&logoColor=white) ![Faster-Whisper](https://img.shields.io/badge/Faster--Whisper-00796B?style=flat) ![Qwen2.5](https://img.shields.io/badge/Qwen2.5-5C4BA4?style=flat) ![FFmpeg](https://img.shields.io/badge/FFmpeg-186443?style=flat&logo=ffmpeg&logoColor=white) ![Local CPU](https://img.shields.io/badge/Local_CPU-173E45?style=flat)

**ReelPilot AI 3.1 turns a long recording into captioned video drafts on a local computer.** An editor can trace each suggestion to the transcript, adjust the cut and approve the result before delivery. The local workflow runs without a paid AI API.

[Watch the outputs](#actual-generated-reels) · [Studio tour](#visual-showcase) · [Architecture](#architecture) · [Test evidence](#verified-development-results) · [Documentation](#documentation) · [Access](#developer-and-intellectual-property)

[![ReelPilot 3.1 Export Library with vertical previews, batch storage, captions and delivery options](assets/screenshots/04-export-library-delivery-management.png)](assets/screenshots/04-export-library-delivery-management.png)

*Export Library · An editor can review the video, download its subtitles and inspect the files generated for a batch.*

## Why ReelPilot?

A podcast editor may spend the first pass moving between a transcript, a timeline and an export queue. ReelPilot keeps the original timecodes attached to each suggestion. The editor can go straight to the source and check whether a short clip preserves the speaker’s point.

| Editorial task | What the studio prepares | What the editor checks |
|---|---|---|
| Find a complete answer | Timestamped speech and ranked excerpts | Context, relevance and where to cut |
| Prepare social video | Captioned drafts with optional branding | Framing, spelling and subtitle timing |
| Hand over a batch | MP4, SRT and CSV/JSON delivery records | Approved versions and required files |

## Product walkthrough

1. Import an authorized recording and set the audience, channel, target length and number of candidates.
2. Faster-Whisper transcribes the audio. The application groups word timestamps into caption cues and builds candidate windows.
3. Qwen scores those windows and suggests titles, hooks and editorial reasons. The application checks the returned IDs and boundaries.
4. FFmpeg renders draft clips. Review the source, edit trims or metadata, then approve the deliverables.
5. Download the exports and inspect local storage before removing obsolete work.

### Actual generated reels

**One 67.917-second source produced two vertical drafts.** The source contains synthetic English narration. The frames, MP4 files and subtitles below come from the recorded local test.

[![Source frame from the synthetic spoken-video test](assets/demo/source-frame.png)](assets/demo/source.mp4)

[Watch the original](assets/demo/source.mp4) · [Read the full transcript](assets/demo/transcript.srt)

| Draft 1 · 38.833 s | Draft 2 · 24.5 s |
|:---:|:---:|
| <a href="assets/demo/reel-01.mp4"><img src="assets/demo/reel-01-frame.png" width="200" alt="First vertical draft with captions"></a> | <a href="assets/demo/reel-02.mp4"><img src="assets/demo/reel-02-frame.png" width="200" alt="Second vertical draft with captions"></a> |
| [Watch MP4](assets/demo/reel-01.mp4) · [14 subtitle cues](assets/demo/reel-01.srt) | [Watch MP4](assets/demo/reel-02.mp4) · [10 subtitle cues](assets/demo/reel-02.srt) |

**A detail worth checking.** Draft 1 starts at 28.34 seconds in the source. Open its subtitle file and compare it with the original transcript. The clip uses its own clock, so captions stay aligned after the cut. Both examples use vertical fit to preserve the full source frame.

## Visual showcase

These captures show the local 3.1 application. Select an image to inspect it at full size.

### AI Clip Studio — automatic reel generation

Check model readiness, import footage and track drafts, approvals and exports from the same screen.

[![Clip Studio showing model readiness, video import and candidate review](assets/screenshots/01-clip-studio-automatic-reel-generation.png)](assets/screenshots/01-clip-studio-automatic-reel-generation.png)

### Analysis workspace — transcription and intelligent clip selection

Set a brief and choose local Qwen, offline rules or a separate manual JSON exchange with ChatGPT. The local pipeline has no automatic cloud fallback. Editorial scores help order the review queue. They cannot predict views.

[![Analysis workspace with audience, clip length, transcript and analysis mode controls](assets/screenshots/02-analysis-workspace-local-transcription.png)](assets/screenshots/02-analysis-workspace-local-transcription.png)

### Project and storage management

Inspect measured disk usage, clip counts and project status before selecting work for cleanup.

[![Project list showing file sizes, clip counts, selection and deletion controls](assets/screenshots/03-project-storage-management.png)](assets/screenshots/03-project-storage-management.png)

### Export Library — delivery and export lifecycle management

The [Export Library](assets/screenshots/04-export-library-delivery-management.png) groups drafts by batch. Compare duration, caption counts, preview frames and storage size before handing over files.

## What’s new in 3.1

- Measure project and export sizes directly from the filesystem.
- Remove individual projects, selected exports or entire batches, and clean up temporary files.
- Require confirmation for permanent deletion and protect work that is still processing.

## Architecture

The browser talks to a Python HTTP service on the same machine. A single worker processes jobs while the interface displays progress. Project state lives in JSON alongside local media. This keeps the setup small and limits concurrent processing.

[![Local studio, inference and media pipeline architecture](assets/diagrams/architecture.png)](assets/diagrams/architecture.png)

```mermaid
flowchart TD
  A["Authorized recording"] --> B["FFmpeg audio extraction"]
  B --> C["Faster-Whisper timed cues"]
  C --> D["Candidate windows"]
  D --> E["Local Qwen ranking"]
  E --> F{"Valid IDs and timing?"}
  F -->|No| X["Reject invalid output"]
  F -->|Yes| G["FFmpeg draft and subtitles"]
  G --> H["Editor review"]
  H -->|Approve| I["Deliver MP4, SRT and manifests"]
```

## AI engineering and implementation

| Component | Technology | Design choice |
|---|---|---|
| Studio | HTML, CSS, JavaScript and Python HTTP | Keep preview, review and job status together on one computer |
| Speech | Faster-Whisper Tiny, CPU INT8 | Turn speech into timed words and reusable subtitle cues |
| Ranking | Qwen2.5 1.5B Instruct, Q4_K_M GGUF via llama-cpp-python | Run a compact model locally and constrain selections to known excerpts |
| Validation | JSON, candidate IDs and time ranges | Catch invalid responses before spending time on a render |
| Media | FFmpeg and FFprobe | Encode H.264/AAC and verify dimensions, audio and duration |
| Delivery | MP4, SRT, CSV and JSON | Give editors video, editable captions and a batch manifest |

### Privacy and operating limits

After the initial model downloads, the tested local path runs on CPU. The service binds to loopback and checks session tokens, host and origin. The application stores files locally without encrypting them. Use OS permissions and disk encryption for sensitive media. Review authorization separately before sending transcript content to an external service.

## Verified development results

| Recorded check | Passed | Failed | Evidence |
|---|---:|---:|---|
| Unit tests · timestamps, overlaps, subtitles and model IDs | 14 | 0 | [Unit log](docs/unit-test-results.txt) |
| HTTP integration · streaming, approval, persistence, export and request validation | 10 | 0 | [Integration records](docs/integration-test-results.json) |

[![Development test results on a controlled synthetic recording](assets/diagrams/test-results.png)](assets/diagrams/test-results.png)

In a separate [end-to-end run](docs/real-local-test-results.json), the Linux CPU build machine processed **67.917 seconds in 35.55 seconds**. Faster-Whisper produced 25 cues with a **3.61% word error rate** against 166 reference words. Qwen selected two drafts. FFprobe checked the 720 × 1280 outputs, duration and audio.

These measurements cover synthetic English speech on one machine. The recorded inference path made zero network model calls. This observation comes from the tested path, without a packet capture. The results do not establish performance on customer footage, multilingual audio or other devices. The published checks do not establish coverage of every 3.1 storage control.

## Technical challenges and solutions

| Risk | Control | Trade-off |
|---|---|---|
| A model invents a timecode | Validate candidate IDs, boundaries, schema and scores | Selection quality depends on the original windows |
| A decoder rejects an audio format | FFmpeg decodes to PCM before transcription | Adds a preprocessing step |
| Subtitles drift after trimming | Rebase recognized timestamps to the start of each clip | Speech recognition errors still need review |
| A model repeats generic titles | Fall back to wording from the transcript | An editor may still want a stronger headline |
| A draft loses important context | Keep editorial approval separate from automatic rendering | A person still checks each cut |

## Commercial potential

Podcast teams could pilot interview highlights, agencies could prepare branded batches, and instructors could turn lectures into short explanations. A useful pilot would compare review time, correction counts and accepted clips on the same footage. Hardware, electricity, storage and human review still carry costs.

## Implemented vs planned

| Status | Scope |
|---|---|
| Available in the private application | Local transcription and ranking, captions, fit, fixed crop, square and original formats, branding, approval and storage controls |
| Next validation | Windows setup, browser acceptance, multilingual speech, customer footage and security review |
| Proposed | Face-aware framing, additional caption styles, model adapters and permission-based publishing integrations |

## Documentation

[Business overview](docs/Business-Overview.md) · [Commercial use cases](docs/Commercial-Use-Cases.md) · [Screenshot index](assets/screenshots/README.md)

[Technical architecture](docs/Technical-Architecture.md) · [AI engineering](docs/AI-Engineering.md) · [Testing and validation](docs/Testing-and-Validation.md) · [Roadmap](docs/Roadmap.md)

## Developer and intellectual property

This AI-assisted project shares its test media, results and design publicly. The application source, installers, credentials, model weights and customer data stay outside this repository. Ask for a guided demonstration or a commercial licensing discussion. Third-party models and dependencies retain their own licenses. See [Copyright](COPYRIGHT.md).

---

[Fardin Awati](https://github.com/Faradin94) · Applied AI engineering · India · [LinkedIn](https://www.linkedin.com/in/mr-fardin-a-47b167175) · [Discuss ReelPilot AI](mailto:fardinawati82@gmail.com?subject=ReelPilot%20AI%20walkthrough)

<sub>© 2026 Fardin Awati. Third-party materials retain their original licenses.</sub>

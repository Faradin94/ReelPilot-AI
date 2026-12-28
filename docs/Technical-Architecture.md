# Technical architecture

![High-level architecture](../assets/diagrams/architecture.png)

```mermaid
flowchart LR
  U[Local browser studio] --> L[Loopback Python HTTP service]
  L --> P[Local project files and JSON]
  L --> J[Async single worker]
  J --> A[FFmpeg audio extraction]
  A --> W[Faster Whisper CPU INT8]
  W --> T[Timestamped cues]
  T --> R[Grounded candidate windows]
  R --> Q[Qwen local inference]
  Q --> V[Validate JSON and candidate IDs]
  V --> F[FFmpeg rendering]
  F --> O[MP4 and SRT plus manifests]
  O --> H[Human review and approval]
  H --> L
```

- **Client:** browser interface (HTML, CSS, JavaScript) for project management, video preview, transcript, candidate review and export status.
- **Backend:** Python local HTTP service, asynchronous single-worker job scheduling, persisted project and job state in JSON; source and output files stored locally.
- **Speech:** FFmpeg decodes authorized media to PCM. Faster-Whisper recognizes speech using local INT8 weights and groups word timestamps into subtitle cues.
- **Reasoning:** local Qwen 2.5 1.5B Instruct GGUF Q4_K_M through llama-cpp-python evaluates transcript-grounded candidate windows. Structured outputs are validated before use.
- **Rendering:** FFmpeg generates H.264/AAC clips with caption overlays, optional branding, vertical fit, fixed center crop, square or original proportions; separate SRT, CSV and JSON delivery records. FFprobe checks media properties.
- **Privacy controls:** local-only binds, session token and request origin/host checks. No paid API or remote model fallback. Media is not encrypted by the app; OS access controls and disk encryption are recommended. Not a production security audit.

The diagram deliberately documents component boundaries, not proprietary source code or prompt templates.

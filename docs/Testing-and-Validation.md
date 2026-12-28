# Testing and validation

**Test environment:** Linux build machine, local CPU inference, synthetic English spoken fixture (Flite-generated narration). Recorded development tests; not a benchmark of production footage. The same measured result is available as [JSON](real-local-test-results.json).

![Actual measured test results](../assets/diagrams/test-results.png)

| Check | Observed |
|---|---:|
| Unit tests | 14/14 passed |
| Live HTTP integration checks | 10/10 passed |
| Source length | 67.917 s |
| End-to-end processing | 35.55 s |
| Timestamped speech cues | 25 |
| Reference words | 166 |
| Word error rate | 3.61% |
| Exported drafts | 2 |
| Output size | 720 × 1280 |
| Reel 1 | 38.833 s, 14 caption cues |
| Reel 2 | 24.5 s, 10 caption cues |
| Network-model calls in measured path | 0 |

Real model inference was exercised with Faster-Whisper Tiny INT8 and Qwen2.5 1.5B Q4_K_M running locally. FFprobe verified video dimensions, duration and audio. The export frame was visually inspected. Unit tests covered timestamp parsing and grounding, overlapping clips, subtitles and model ID validation. Integration checks exercised local HTTP, source streaming, upload and state persistence, review/approval, exports, invalid request handling and rejection of the retired paid API.

**Evidence:** [Unit-test log](unit-test-results.txt) · [Integration result records](integration-test-results.json) · [Real-model result](real-local-test-results.json) · [Original spoken test video](../assets/demo/source.mp4) · [Reel 1](../assets/demo/reel-01.mp4) · [Reel 2](../assets/demo/reel-02.mp4) · [Recognized transcript](../assets/demo/transcript.srt).

**Do not generalize:** controlled synthetic speech WER is not customer-footage accuracy; CPU runtime depends on hardware and input. The no-network-model-call claim is based on the tested code path, not a packet-capture audit. Windows execution, multilingual accuracy, production security and real client acceptance remain unverified. No customer traction or revenue is claimed.

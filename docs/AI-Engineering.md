# AI engineering

| Concept | Implementation |
|---|---|
| Speech recognition | Faster-Whisper Tiny INT8 CPU; timestamped transcription from real speech |
| NLP and candidate grounding | Deterministic transcript windows anchored to timestamped cues |
| Local language model | Qwen2.5 1.5B Instruct Q4_K_M, executed through llama-cpp-python |
| Quantization | Compact INT8 speech and Q4_K_M language weights reduce local compute and memory needs |
| Prompt engineering | Task instructions ask the model to evaluate candidate relevance, clarity and editorial hook |
| Structured outputs | JSON schema specifies candidate IDs, title, hook, caption, reason and score |
| Validation | Output IDs, scores, uniqueness and timestamps validated; invalid model output rejected rather than accepted blindly |
| Automation engineering | Single background worker manages extraction, inference, captioning, rendering and actual job progress |
| Human-in-the-loop | Reviewer checks meaning, caption quality, trim and metadata before explicit approval |
| Cost awareness | No usage-based AI API dependency in the local workflow |

The system combines deterministic control and an LLM rather than delegating all decisions to generative AI. The model's scores are editorial judgments, not predictive performance statistics. Small-model metadata can be generic or inaccurate, so review remains central. No training, fine-tuning, face tracking or social-media publishing has been implemented.

## Local model references

- [Faster-Whisper](https://github.com/SYSTRAN/faster-whisper)
- [Qwen2.5 1.5B Instruct GGUF](https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct-GGUF)
- [llama-cpp-python](https://github.com/abetlen/llama-cpp-python)
- [FFmpeg](https://ffmpeg.org/)

Each component retains its upstream license. Model weights and application code are not distributed in this repository.

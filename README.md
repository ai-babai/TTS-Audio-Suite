# GigaAM ASR verification for TTS Audio Suite #389

These receipts cover the GigaAM Multilingual-v2 and v4 CTC integration in ComfyUI 0.27.0. The final candidate is [ab5f6f8](https://github.com/ai-babai/TTS-Audio-Suite/commit/ab5f6f8cf14171adc76961acfc3a4b2b17b704a6).

| Test | What to inspect |
|---|---|
| [Linux, RTX A5000](linux-rtx-a5000.json) | Final revision. Eight prompts exercising CUDA recognition, a CPU-only launch on a CUDA host, word timings from both heads, long-form VAD, silence on an empty cache, unload and reload. |
| [Earlier Linux, RTX 3090](linux-rtx3090.json) | Revision be9d3dc. Fourteen cases including CPU ONNX, a legacy graph, expected ONNX validation error and 14-minute v4 CUDA transcription. |
| [macOS arm64 CPU](macos-prompts.json) | Final revision. Ten prompt comparisons against be9d3dc plus two cold, offline silence runs. |
| [Windows 11 x64 CPU](windows.json) | Final revision. Both graphs exported by Windows Chrome replayed in separate fresh processes on a 4 GiB VM. Russian PyTorch v4 and Bashkir ONNX Multilingual-v2 ran offline. The maintainer’s Windows installation and Windows CUDA remain untested. |
| [Browser run](gigaam-v4-ctc-receipt.json) | Final revision. PyTorch v4 CTC, Russian, CPU FP32 and native word timings connected to Text to SRT Builder. [Canvas](gigaam-v4-ctc-canvas.png) · [Completed job](gigaam-v4-ctc-history.png) |
| [Focused checks](quality.json) | Coverage relative to the ONNX-only PR head, two targeted mutation checks, updated GigaAM functions and existing shared functions. |

On the 48.58-second English recording, both models retain the last phrase. Native Multilingual-v2 word boundaries span the same encoder frame at two cue breaks. This yields 40 ms overlaps between cues 3–4 and 9–10. The official CPU implementation reproduced both boundaries. v4 CTC has no overlapping cues on this recording.

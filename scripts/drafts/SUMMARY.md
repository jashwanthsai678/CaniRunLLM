# Registry candidate scan summary

Nothing under `registry/` was modified. Review each draft below, fill in any `REVIEW` markers, resolve any caveats, then move the entries into `registry/models.json` and the stub into `registry/SOURCES.md` by hand.

## Drafted (22)

- **Qwen2-1.5B-Instruct** (`Qwen/Qwen2-1.5B-Instruct`)
  - CAVEAT: sliding_window=32768 present — context/KV-cache math does not model sliding-window attention and will overestimate memory use (same caveat as Gemma-2).
- **Ministral-3-14B-Instruct-2512-BF16** (`mistralai/Ministral-3-14B-Instruct-2512-BF16`)
- **Ministral-3-8B-Instruct-2512-BF16** (`mistralai/Ministral-3-8B-Instruct-2512-BF16`)
- **Ministral-3-3B-Instruct-2512-BF16** (`mistralai/Ministral-3-3B-Instruct-2512-BF16`)
- **Mistral-Small-4-119B-2603** (`mistralai/Mistral-Small-4-119B-2603`)
- **Mistral-Medium-3.5-128B** (`mistralai/Mistral-Medium-3.5-128B`)
  - CAVEAT: No GGUF file matched for quant(s): Q4_K_M, Q8_0 in unsloth/Mistral-Medium-3.5-128B-GGUF.
- **Ministral-3-14B-Reasoning-2512** (`mistralai/Ministral-3-14B-Reasoning-2512`)
  - CAVEAT: No GGUF file matched for quant(s): Q4_K_M, Q8_0 in FreedomAISVR/Ministral-3-14B-Reasoning-2512-NVFP4-GGUF.
- **Ministral-3-14B-Instruct-2512** (`mistralai/Ministral-3-14B-Instruct-2512`)
- **Ministral-3-8B-Reasoning-2512** (`mistralai/Ministral-3-8B-Reasoning-2512`)
- **Ministral-3-8B-Instruct-2512** (`mistralai/Ministral-3-8B-Instruct-2512`)
- **Ministral-3-3B-Reasoning-2512** (`mistralai/Ministral-3-3B-Reasoning-2512`)
- **Ministral-3-3B-Instruct-2512** (`mistralai/Ministral-3-3B-Instruct-2512`)
- **Devstral-Small-2-24B-Instruct-2512** (`mistralai/Devstral-Small-2-24B-Instruct-2512`)
- **Devstral-2-123B-Instruct-2512** (`mistralai/Devstral-2-123B-Instruct-2512`)
- **Mixtral-8x7B-Instruct-v0.1** (`mistralai/Mixtral-8x7B-Instruct-v0.1`)
  - CAVEAT: MoE architecture detected (found one of ('num_experts', 'num_local_experts', 'num_experts_per_tok', 'moe_intermediate_size')) — this project's formulas assume dense models. Verify before adding.
- **Mistral-7B-Instruct-v0.2** (`mistralai/Mistral-7B-Instruct-v0.2`)
- **Mistral-7B-Instruct-v0.1** (`mistralai/Mistral-7B-Instruct-v0.1`)
  - CAVEAT: sliding_window=4096 present — context/KV-cache math does not model sliding-window attention and will overestimate memory use (same caveat as Gemma-2).
- **Shieldstral-1.0-3B** (`mistralai/Shieldstral-1.0-3B`)
- **Mistral-Small-3.1-24B-Instruct-2503** (`mistralai/Mistral-Small-3.1-24B-Instruct-2503`)
  - CAVEAT: No GGUF file matched for quant(s): Q4_K_M, Q8_0 in WesPro/Mistral-Small-3.1-24B-Instruct-2503-HF-Q6_K-GGUF.
- **Mistral-Small-24B-Instruct-2501** (`mistralai/Mistral-Small-24B-Instruct-2501`)
  - CAVEAT: No GGUF file matched for quant(s): Q4_K_M, Q8_0 in NikolayKozloff/Mistral-Small-24B-Instruct-2501-Q2_K-GGUF.
- **Aion-1.0-Instruct-2.3B** (`microsoft/Aion-1.0-Instruct-2.3B`)
  - CAVEAT: sliding_window=2048 present — context/KV-cache math does not model sliding-window attention and will overestimate memory use (same caveat as Gemma-2).
- **Aion-1.0-Instruct-2.3B-ONNX-WebGPU** (`microsoft/Aion-1.0-Instruct-2.3B-ONNX-WebGPU`)
  - CAVEAT: sliding_window=2048 present — context/KV-cache math does not model sliding-window attention and will overestimate memory use (same caveat as Gemma-2).

## Skipped (16)

- **Mistral-Small-4-119B-2603-eagle** (`mistralai/Mistral-Small-4-119B-2603-eagle`): Failed to fetch config.json for mistralai/Mistral-Small-4-119B-2603-eagle: HTTP 404
- **Leanstral-2603** (`mistralai/Leanstral-2603`): Failed to fetch config.json for mistralai/Leanstral-2603: HTTP 404
- **Leanstral-1.5-119B-A6B** (`mistralai/Leanstral-1.5-119B-A6B`): Failed to fetch config.json for mistralai/Leanstral-1.5-119B-A6B: HTTP 404
- **Mistral-Large-3-675B-Instruct-2512-Eagle** (`mistralai/Mistral-Large-3-675B-Instruct-2512-Eagle`): Failed to fetch config.json for mistralai/Mistral-Large-3-675B-Instruct-2512-Eagle: HTTP 404
- **Mistral-Large-3-675B-Instruct-2512** (`mistralai/Mistral-Large-3-675B-Instruct-2512`): Failed to fetch config.json for mistralai/Mistral-Large-3-675B-Instruct-2512: HTTP 404
- **vermeer-L-esm6B-multiscale** (`microsoft/vermeer-L-esm6B-multiscale`): Failed to fetch config.json for microsoft/vermeer-L-esm6B-multiscale: HTTP 404
- **vermeer-XL** (`microsoft/vermeer-XL`): Failed to fetch config.json for microsoft/vermeer-XL: HTTP 404
- **vermeer-L-CA** (`microsoft/vermeer-L-CA`): Failed to fetch config.json for microsoft/vermeer-L-CA: HTTP 404
- **vermeer-L-AP** (`microsoft/vermeer-L-AP`): Failed to fetch config.json for microsoft/vermeer-L-AP: HTTP 404
- **vermeer-L** (`microsoft/vermeer-L`): Failed to fetch config.json for microsoft/vermeer-L: HTTP 404
- **vermeer-B** (`microsoft/vermeer-B`): Failed to fetch config.json for microsoft/vermeer-B: HTTP 404
- **skala-1.1** (`microsoft/skala-1.1`): Failed to fetch config.json for microsoft/skala-1.1: HTTP 404
- **CogACT2-RoboDojo** (`microsoft/CogACT2-RoboDojo`): Failed to fetch config.json for microsoft/CogACT2-RoboDojo: HTTP 404
- **CogACT2-RoboTwin-CleanRandom** (`microsoft/CogACT2-RoboTwin-CleanRandom`): Failed to fetch config.json for microsoft/CogACT2-RoboTwin-CleanRandom: HTTP 404
- **CogACT2-RoboTwin-Clean** (`microsoft/CogACT2-RoboTwin-Clean`): Failed to fetch config.json for microsoft/CogACT2-RoboTwin-Clean: HTTP 404
- **CogACT2-LIBERO** (`microsoft/CogACT2-LIBERO`): Failed to fetch config.json for microsoft/CogACT2-LIBERO: HTTP 404

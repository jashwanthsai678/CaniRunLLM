# Registry candidate scan summary

Nothing under `registry/` was modified. Review each draft below, fill in any `REVIEW` markers, resolve any caveats, then move the entries into `registry/models.json` and the stub into `registry/SOURCES.md` by hand.

## Drafted (2)

- **cellgemma-e4b** (`google/cellgemma-e4b`)
  - CAVEAT: sliding_window=512 present — context/KV-cache math does not model sliding-window attention and will overestimate memory use (same caveat as Gemma-2).
  - CAVEAT: No GGUF file matched for quant(s): Q4_K_M in galinilin/cellgemma-e4b-GGUF.
- **Aion-1.0-Instruct-2.3B** (`microsoft/Aion-1.0-Instruct-2.3B`)
  - CAVEAT: sliding_window=2048 present — context/KV-cache math does not model sliding-window attention and will overestimate memory use (same caveat as Gemma-2).

## Skipped (4)

- **gnm-v3** (`google/gnm-v3`): Failed to fetch config.json for google/gnm-v3: HTTP 404
- **datagemma-rig-27b-it** (`google/datagemma-rig-27b-it`): google/datagemma-rig-27b-it is gated (401). Needs a public mirror, e.g. an unsloth/ or bartowski/ re-upload, as the repo_id.
- **datagemma-rag-27b-it** (`google/datagemma-rag-27b-it`): google/datagemma-rag-27b-it is gated (401). Needs a public mirror, e.g. an unsloth/ or bartowski/ re-upload, as the repo_id.
- **moge-2-vitl** (`microsoft/moge-2-vitl`): Failed to fetch config.json for microsoft/moge-2-vitl: HTTP 404

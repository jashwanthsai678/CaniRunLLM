## cellgemma-e4b

- `parameters`: REVIEW — not present in config.json, check the model card for google/cellgemma-e4b and fill in manually.
- `context_length`, `num_layers`, `num_kv_heads`, `head_dim`: from `config.json` at https://huggingface.co/google/cellgemma-e4b (num_hidden_layers=42, num_attention_heads=8, num_key_value_heads=2, max_position_embeddings=131072).
- `file_size_bytes`: GGUF artifact sizes from https://huggingface.co/galinilin/cellgemma-e4b-GGUF (Q8_0 = 8.58 GB).
- CAVEAT: sliding_window=512 present — context/KV-cache math does not model sliding-window attention and will overestimate memory use (same caveat as Gemma-2).
- CAVEAT: No GGUF file matched for quant(s): Q4_K_M in galinilin/cellgemma-e4b-GGUF.
- Fetched 2026-12-07 by scripts/draft_all_candidates.py.

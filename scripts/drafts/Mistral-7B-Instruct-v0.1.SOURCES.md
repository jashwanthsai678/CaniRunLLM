## Mistral-7B-Instruct-v0.1

- `parameters`: REVIEW — not present in config.json, check the model card for mistralai/Mistral-7B-Instruct-v0.1 and fill in manually.
- `context_length`, `num_layers`, `num_kv_heads`, `head_dim`: from `config.json` at https://huggingface.co/mistralai/Mistral-7B-Instruct-v0.1 (num_hidden_layers=32, num_attention_heads=32, num_key_value_heads=8, max_position_embeddings=32768).
- `file_size_bytes`: GGUF artifact sizes from https://huggingface.co/TheBloke/Mistral-7B-Instruct-v0.1-GGUF (Q4_K_M = 4.37 GB, Q8_0 = 7.70 GB).
- CAVEAT: sliding_window=4096 present — context/KV-cache math does not model sliding-window attention and will overestimate memory use (same caveat as Gemma-2).
- Fetched 2026-12-07 by scripts/draft_all_candidates.py.

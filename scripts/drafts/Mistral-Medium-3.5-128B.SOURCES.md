## Mistral-Medium-3.5-128B

- `parameters`: REVIEW — not present in config.json, check the model card for mistralai/Mistral-Medium-3.5-128B and fill in manually.
- `context_length`, `num_layers`, `num_kv_heads`, `head_dim`: from `config.json` at https://huggingface.co/mistralai/Mistral-Medium-3.5-128B (num_hidden_layers=None, num_attention_heads=None, num_key_value_heads=None, max_position_embeddings=None).
- `file_size_bytes`: REVIEW — no matching quant files found in unsloth/Mistral-Medium-3.5-128B-GGUF.
- CAVEAT: No GGUF file matched for quant(s): Q4_K_M, Q8_0 in unsloth/Mistral-Medium-3.5-128B-GGUF.
- Fetched 2026-12-07 by scripts/draft_all_candidates.py.

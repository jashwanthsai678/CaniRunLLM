## Mixtral-8x7B-Instruct-v0.1

- `parameters`: REVIEW — not present in config.json, check the model card for mistralai/Mixtral-8x7B-Instruct-v0.1 and fill in manually.
- `context_length`, `num_layers`, `num_kv_heads`, `head_dim`: from `config.json` at https://huggingface.co/mistralai/Mixtral-8x7B-Instruct-v0.1 (num_hidden_layers=32, num_attention_heads=32, num_key_value_heads=8, max_position_embeddings=32768).
- `file_size_bytes`: GGUF artifact sizes from https://huggingface.co/TheBloke/Mixtral-8x7B-Instruct-v0.1-GGUF (Q4_K_M = 26.44 GB, Q8_0 = 49.62 GB).
- CAVEAT: MoE architecture detected (found one of ('num_experts', 'num_local_experts', 'num_experts_per_tok', 'moe_intermediate_size')) — this project's formulas assume dense models. Verify before adding.
- Fetched 2026-12-07 by scripts/draft_all_candidates.py.

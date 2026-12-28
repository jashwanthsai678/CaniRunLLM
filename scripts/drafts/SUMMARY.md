# Registry candidate scan summary

Nothing under `registry/` was modified. Review each draft below, fill in any `REVIEW` markers, resolve any caveats, then move the entries into `registry/models.json` and the stub into `registry/SOURCES.md` by hand.

## Drafted (3)

- **granite-switch-4.1-30b** (`ibm-granite/granite-switch-4.1-30b`)
  - CAVEAT: MoE architecture detected (found one of ('num_experts', 'num_local_experts', 'num_experts_per_tok', 'moe_intermediate_size')) — this project's formulas assume dense models. Verify before adding.
- **granite-switch-4.1-8b** (`ibm-granite/granite-switch-4.1-8b`)
  - CAVEAT: MoE architecture detected (found one of ('num_experts', 'num_local_experts', 'num_experts_per_tok', 'moe_intermediate_size')) — this project's formulas assume dense models. Verify before adding.
  - CAVEAT: No GGUF file matched for quant(s): Q8_0 in batiai/granite-switch-4.1-8b-GGUF.
- **granite-switch-4.2-preview** (`ibm-granite/granite-switch-4.2-preview`)
  - CAVEAT: MoE architecture detected (found one of ('num_experts', 'num_local_experts', 'num_experts_per_tok', 'moe_intermediate_size')) — this project's formulas assume dense models. Verify before adding.

## Skipped (6)

- **gnm-v4** (`google/gnm-v4`): Failed to fetch config.json for google/gnm-v4: HTTP 404
- **glr-v4** (`google/glr-v4`): Failed to fetch config.json for google/glr-v4: HTTP 404
- **gmr-v4** (`google/gmr-v4`): Failed to fetch config.json for google/gmr-v4: HTTP 404
- **gnm-expression-mapper-v4** (`google/gnm-expression-mapper-v4`): Failed to fetch config.json for google/gnm-expression-mapper-v4: HTTP 404
- **NemoChonk-Nano-95B-A7B-Preview** (`unsloth/NemoChonk-Nano-95B-A7B-Preview`): Failed to fetch config.json for unsloth/NemoChonk-Nano-95B-A7B-Preview: HTTP 404
- **granitelib-core-r1.0** (`ibm-granite/granitelib-core-r1.0`): Failed to fetch config.json for ibm-granite/granitelib-core-r1.0: HTTP 404

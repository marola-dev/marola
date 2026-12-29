# Reference log for "marolaGPT no marola.dev"

Every entry in [`MIP-0092-refs.bib`](./MIP-0092-refs.bib) was fetched or read on 2026-11-28,
except where the row says otherwise. This log records what was checked and how, so a reviewer can
repeat the check.

| Key | Status | Checked against | Note |
|---|---|---|---|
| marolaML | verified | github.com/marola-dev/marola-ml | README: 0.1.0 unpublished, 2,44 B, adapter 1 597 440, 4,9 GB, ~10 GB RAM; `finetune/merge_export.py` names the f16/Q4_K_M/Q8_0 outputs |
| marolaMIP0033 | verified | docs/MIPs/MIP-0033-release-0.md | §5.2 is partially implemented; the widget and the chat server are named |
| marolaMIP0055 | verified | docs/MIPs/MIP-0055-vector-store-and-ocean-knowledge-chunking.md | Lucene 10.5.1, the 1 024-dimension cap, the ~60-chunk corpus, the pgvector rejection |
| marolaSite | verified | github.com/marola-dev/marola-site at main | `App.hs`, `RateLimit.hs`, `Csp.hs`, `Security.hs`, `docs/5-hosting.md` |
| ollamaFAQ | verified | docs.ollama.com/faq | binding 127.0.0.1:11434, `OLLAMA_ORIGINS`, `OLLAMA_NUM_PARALLEL`, `OLLAMA_MAX_QUEUE` 512, `OLLAMA_KEEP_ALIVE`, `num_ctx` 4096 |

## Checked on 2026-12-28

- `huggingface.co/h0ffmann/marola-gpt`: the card is marola-gpt 0.3.0, a LoRA adapter (7 348 224
  trainable parameters) on `unsloth/Muse-Glimmer-1.5-30B-unsloth-bnb-4bit`; no GGUF among the files.

## Not checked

- The answer quality of marola-gpt 0.1.0: no GGUF is published, so no run exists.
- The CPU latency of a Q4_K_M 2,44 B model on piabrota3: measured in stage 1, not here.
- The exact Tailscale ACL syntax for two tags on two ports: written in stage 4.

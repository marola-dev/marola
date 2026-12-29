# MIP-0092: marolaGPT on marola.dev — a grounded answer box, served from the maintainer's machine

| | |
|---|---|
| **Status** | Draft |
| **Author** | Matheus Hoffmann |
| **Created** | 2026-11-28 |
| **Phase** | Phase 3 (`docs/PHASES.md`): a serving feature of the site that is already deployed. No cloud resource, no spend, and nothing here moves Phase 1 (the Telegram bot), which stays unbuilt |
| **Related** | MIP-0033 §5.2 (the chat server and the widget this replaces), MIP-0055 (the vector store behind `KnowledgeStore`), MIP-0039 (the deterministic fact guard), MIP-0022 (the safety footer), MIP-0054 (Portuguese first), marola-ml [ADR 0004](https://github.com/marola-dev/marola-ml/blob/main/docs/adr/0004-marola-gpt-sobre-tucano.md), [#398](https://github.com/marola-dev/marola/issues/398) (a Q&A bot over a vector index), [#354](https://github.com/marola-dev/marola/issues/354) (the RAG store) |
| **Effort** | L — a proxy route, session and turn tables and request limits in the site server; a guard in the app; an Ollama model built from a Hugging Face GGUF; a systemd unit on piabrota3 today and a `piabrota/nix-os` module later; the paper beside this MIP |
| **Gain** | `user value` — a visitor asks a question about the sea and gets a short answer with the documents it came from; `community/outreach` — marola's own model, in Portuguese, answering on marola's own site; `cost/ops` — $0 per token, no cloud account, and the machine is already owned |
| **Effort vs Gain** | `do next` for the cited, retrieval-gated v1 (§5); `park` any version where the model answers without a retrieved passage |
| **Depends on** | A GGUF release of marola-gpt on Hugging Face (not published: the repo holds a LoRA adapter, §4.1), a choice of model size and host (§10), piabrota2 and piabrota3 on one tailnet, and MIP-0055 for retrieval quality. None of these blocks building and testing the path locally |
| **Blocked by** | none |
| **Risk** | marola-gpt continues text and its own card says it is "not an assistant"; its current release sits on a 30B base that may not run on the planned host (§4.1). A fluent, confident, wrong sentence shown to someone deciding whether to swim is the whole risk; §5.10 makes every answer retrieval-gated, cited and outside the safety path |

### Readiness

| | |
|---|---|
| **Manually reviewed** | `no` |
| **Written by** | Matheus Hoffmann, with OpenCode (DeepSeek V4.1 Flash) |
| **Tasks** | not yet — after acceptance, one row per stage of §5.11 |
| **Tests** | `ChatSpec`, `ChatStoreSpec` in marola-site; `ChatGuardSpec` and `ChatServerSpec` additions in marola-app; the widget flow and the live checks of §7 |
| **Spec-kit** | none |
| **Issues** | not filed — Draft |

## 1. Summary

marola.dev gets an "ask marola" box. A visitor types a question about the sea, the beach or the
water; the answer is a short paragraph in the page's language, followed by the titles and URLs of
the corpus documents it came from. The model is **marola-gpt**, marola-ml's LoRA,
published on Hugging Face and served by Ollama on the maintainer's desktop, **piabrota3**. The
site's own server is the only public door: it owns the session, the limits, the log and the refusal,
and it never exposes the model host. v1 answers only from the curated corpus, never from the
model's memory, and never gives safety advice.

## 2. Motivation

The pieces exist; none of them is joined to another.

- **The widget is hidden by design.** `chat.js` reads `window.MAROLA_CHAT_ENDPOINT`; the committed
  value is empty and the script returns immediately, so no visitor has ever seen a chat button
  (`marola-site/docs/1-design_chat-widget.md`). MIP-0033 §5.2 built it and left the endpoint to the
  maintainer.
- **The model has no serving path.** marola-ml trains, merges and publishes marola-gpt
  (`finetune/merge_export.py`, `marola-gpt-publish.yml`), and its README says plainly that 0.1.0 is
  "ainda não publicada". The Hugging Face repo answered 200 today with only the 0.0.1 nanoGPT files.
- **The site now has a server, and MIP-0033's design predates it.** marola.dev is served by a
  Haskell server (Warp, SQLite) on piabrota2 with a fixed-window rate limiter, session cookies, a
  JSON request log and a CSP whose `connect-src` is `'self'`. A same-origin `/api/chat` route costs
  no CSP change and reuses all of it; a separate chat subdomain would reuse none.
- **The claim "no LLM" is everywhere.** `marola-site/AGENTS.md` and the README say the site has "no
  LLM". Putting a model behind it changes that sentence, so the change belongs in a MIP, not in a
  quiet config edit.
- **A public demo is the cheapest proof the model is real.** No cloud account, no per-token bill,
  no data leaving the house — the same trade-off MIP-0033 accepted for its chat server, now with a
  limit, a log and a guard.

## 3. User-visible change

Before: no button. After, on the map page and the English map page:

```text
[ Pergunte ao marola ]                         (pt-BR)
[ Ask marola ]                                 (en)

  Você: o que é uma corrente de retorno?
  marola: Uma corrente de retorno é uma faixa estreita de água que corre
  da praia para o mar, com velocidade que pode passar de 2 m/s. Ela não
  puxa a pessoa para baixo; ela a afasta da areia. [1][2]

  Fontes: [1] Correntes de retorno — weather.gov
          [2] Espuma e cor da água — oceanservice.noaa.gov

  Resposta gerada a partir do corpus do marola (marola-gpt). Não é
  orientação de segurança: para o mar de hoje, veja o cartão da praia.
```

Three other terminal states, all visible:

```text
Não encontrei isso no corpus do marola. Tente "corrente de retorno",
"qualidade da água" ou veja https://docs.marola.dev.

O marolaGPT está offline agora. Ele roda na máquina do mantenedor.

Muitas perguntas em pouco tempo. Tente de novo em 4 min.
```

No answer streams in v1: one request, one JSON response, a typing state while it waits (§11).

## 4. Dependencies reviewed

### 4.1 marola-gpt on Hugging Face

`huggingface.co/h0ffmann/marola-gpt` answered **200** on 2026-11-28. The file list is
`model.pt`, `meta.pkl`, `CHECKSUMS`, `README.md`, `LICENSE`; the only tag is `v0.0.1`; the last
modification is 2026-10-15. That is the 0.0.1 nanoGPT, character-level model. The 0.1.0 release is
the Tucano-2b4 LoRA: 2.44 B parameters, an adapter of 1 597 440 trainable parameters (r=8 on
`q_proj`/`v_proj`), merged and converted to f16/Q4_K_M/Q8_0 GGUF by `finetune/merge_export.py`, and
uploaded by `marola-gpt-publish.yml` (marola-ml README and ADR 0004). **No GGUF exists on the Hub
yet**, so publishing one is stage 0 of §5.11.

The card is honest about quality: validation loss 3.0201 against the base's 3.1701, rising after
step 75 when the adapter memorises the 0.1.0 corpus; the base needs about 4.9 GB on disk and
about 10 GB of RAM on CPU. The text "continues" a prompt; the model has no chat template.

**Update, 2026-12-28.** The Hub now holds marola-gpt **0.3.0**, a LoRA adapter (r=8, 7 348 224
trainable parameters) on `unsloth/Muse-Glimmer-1.5-30B-unsloth-bnb-4bit`, and still no GGUF. The
2.44 B figures above describe 0.1.0 and no longer size the host: a 30B model is roughly ten times
larger. Which model to serve, and on what machine, is open (§10).

### 4.2 Ollama

Verified against `docs.ollama.com/faq` on 2026-11-28:

| Fact | Consequence here |
|---|---|
| Binds `127.0.0.1:11434` by default; `OLLAMA_HOST` changes the address | bind the tailnet address only, never `0.0.0.0` on a public interface |
| `OLLAMA_ORIGINS` allows browser origins, default `127.0.0.1`/`0.0.0.0` | defence in depth only: a non-browser client ignores CORS, so it is **not** the access control |
| `OLLAMA_NUM_PARALLEL` (default 1 outside Metal), `OLLAMA_MAX_QUEUE` (512), `OLLAMA_MAX_LOADED_MODELS` | one model, one slot: the queue is the back-pressure that the site's limiter must never let fill |
| `OLLAMA_KEEP_ALIVE` (default 5 min), `num_ctx` (default 4096), `num_predict` | keep the model hot while the box serves; cap the answer length at the request |
| `ollama run hf.co/<user>/<repo>` pulls a standalone GGUF | the only supported way to serve marola-gpt, and why an adapter alone does not work (merge_export.py's docstring) |

### 4.3 The tailnet

marola-site's `ops/br-proxy/` already runs volunteer nodes on Tailscale with a tag-scoped ACL, and
the VPS reaches them that way (#4). The same mechanism connects piabrota2 to piabrota3, so no port
is forwarded and no new account is created.

### 4.4 The site server, which this MIP extends

From `marola-dev/marola-site` at `main` on 2026-11-28:

- `Marola.Server.App`: security headers → request log → exception handler → compression → rate
  limits (`generalPermits = 300`, `strictPermits = 10`, both per 10 minutes and per client) → body
  guard (1 MB) → routes.
- `Marola.Server.RateLimit`: fixed windows in memory, per key, reset on restart.
- `Marola.Server.Config`: `MAROLA_PORT` on `127.0.0.1` only, `MAROLA_DB` SQLite, credentials read
  from files, never the store or the environment.
- `Marola.Csp`: `connect-src 'self'` plus NASA GIBS; adding a third-party chat origin would widen it.
- `Marola.Server.Security`: `X-Forwarded-For` is replaced by nginx, and the contact form already
  compares `Origin` with `Host`.

### 4.5 Retrieval

MIP-0055 already designs the store: Lucene 10.5.1 (Apache-2.0, JVM, HNSW + BM25 in one index) behind
the existing `KnowledgeStore`, with typed chunks (`kind`, `lang`, `beachId`, `safety`, `hash`) and a
golden set that measures recall@k. Its trap is relevant: Lucene's default maximum dimension is 1024,
so the embedder must be `nomic-embed-text` (768) or `bge-m3` (1024), never `llama3.2`'s 3072. The
app already speaks Ollama embeddings through `OllamaEmbedder`.

**Pick:** the app's `KnowledgeStore` (today `FileKnowledgeStore`, then MIP-0055's Lucene) stays the
retrieval layer, in the app on piabrota3. A second store beside it would duplicate the chunker, the
golden set and the guard. §5.7 also records the smallest standalone alternative, for the case where
the app is not in the path.

## 5. Design

### 5.1 Topology

```text
visitor ──https──▶ marola.dev /api/chat        (Haskell server, piabrota2, 127.0.0.1:8095)
                        │  bearer token, tailnet only
                        ▼
                   app --serve-chat            (Scala, piabrota3, tailnet address:8787)
                        │  Ollama HTTP
                        ▼
                   ollama (marola-gpt Q4_K_M + nomic-embed-text)   piabrota3, tailnet only
```

The browser never calls the model host. The site server is the only public surface, and the site
server and the app are the only two that hold the token. Local development replaces piabrota2 and piabrota3 with
`localhost` and changes nothing else.

### 5.2 The public route (`marola-site`)

`POST /api/chat` with `{"question": "…", "lang": "pt-BR" | "en"}`; `GET /api/chat/health`.

- Same origin, so `connect-src 'self'` is unchanged and no cookie attribute changes.
- `Origin`/`Host` checked as the contact form already does; an origin outside the allowlist gets
  `403` before the body is read. The allowlist is `https://marola.dev`,
  `https://marola.piabrota.art` and `http://localhost:<port>` in dev.
- Body ≤ 4 KB on this route (tighter than the existing 1 MB guard), question ≤ 500 characters after trimming, one question per
  request.
- Request limits (below), with their own counters, separate from those of the contact form and the
  login.
- One in-flight request per visitor and session: a second tab shares the `__Host-msess` cookie, so ten tabs still
  make one stream. A second concurrent request gets `429` with `Retry-After`.
- The request carries `lang` through to the app. The upstream call has a 20 s connect/read budget; a timeout is `504`, an unreachable app is `503`
  and the widget hides itself on the next health check.
- The response is `{"answer", "sources": [{"title","url"}], "model", "request_id"}`. `sources` is
  built by the server from the retrieval result, **never parsed from the model's text**.

| Limit | Default |
|---|---|
| Questions per visitor (client address) | 6 per 10 minutes, 30 per day |
| Questions in total | 10 per minute, 200 per day |
| Simultaneous | 1 per visitor; 1 being answered and 3 waiting in total |
| Question length | 500 characters |
| Request body | 4 KB |
| Answer length | 220 tokens (`num_predict`, §5.4) |
| Timeout | app 18 s, site 20 s |

Over a rate or simultaneity limit of the visitor, or a total rate limit, the answer is `429` with
`Retry-After`; a full queue is `503` with `Retry-After`. These are starting values for one small
server, not a formal standard, and are set in the site's config. The counters are in memory, as in
`Marola.Server.RateLimit`, so a restart resets them.

### 5.3 The model service (`marola-app`, on piabrota3)

The app's existing `--serve-chat` (MIP-0033 §5.2) is the service: it wraps the corpus answer with
the safety footer and already exposes `/health` and `/ask`. Changes:

- `MAROLA_LOCAL_LLM_MODEL=marola-gpt`, `MAROLA_LOCAL_LLM_BASE_URL=http://127.0.0.1:11434/v1`.
- `MAROLA_CHAT_TOKEN_FILE` (new): the bearer token the site must present. Unset, the server keeps
  MIP-0033's behaviour (no auth, localhost only) so the local recipe still works.
- `/ask` takes `{"question", "lang"}` and returns each source as `{"title", "url"}`, the same names
  as §5.2.
- The model call times out after 18 s, before the site's 20 s.
- The numeric and URL guard of §5.10 runs here, because only the app has the passage text.
- `MAROLA_CHAT_BIND` (new): `127.0.0.1` by default; `100.x.y.z` on piabrota3.
- `MAROLA_ASK_MIN_SCORE` must actually apply (marola-dev/marola-app#42): below it, the app answers
  the refusal, not the model.
- The answer prompt is the one `--ask` already uses, with the retrieved passages numbered and the
  language of the page; the model gets **no** tool and no history beyond the last turn.

### 5.4 The Ollama model

A `Modelfile` in marola-ml, built and tested there, not in this repo. The tag and the context size
below depend on the model chosen in §10:

```text
FROM hf.co/h0ffmann/marola-gpt:Q4_K_M
PARAMETER temperature 0.2
PARAMETER num_ctx 4096
PARAMETER num_predict 220
PARAMETER stop "\n\nPergunta:"
PARAMETER stop "\n\nQuestion:"
```

`ollama create marola-gpt -f Modelfile.marola-gpt` and `ollama pull nomic-embed-text`. The GGUF tag
is pinned, and the model card records the corpus version and the tag; a redeploy of a new release is
an `ollama pull` of the new tag plus a config change, never a silent `latest`.

marola-gpt is a base model, so the app sends a completion-shaped prompt ending in a marker
(`### Resposta:`) and trims at the next `### `. The MIP does not assume the model follows
instructions.

### 5.5 The "only marola.dev and localhost" rule

Three layers, each of which must hold on its own:

| Layer | Control | What it actually stops |
|---|---|---|
| Network | Ollama and the app bind the tailnet address; the host firewall drops 11434 and 8787 on every other interface; the tailnet ACL allows `tag:marola-site` → `tag:marola-gpt` on those two ports and nothing else | any machine that is not piabrota2, including other tailnet nodes |
| Application | the app requires `Authorization: Bearer <token>` from a root-owned, `0600` credential file (`LoadCredential` on NixOS); the site and the app each read a copy, and nothing else does | a process on piabrota2 that is not the site server |
| Browser | `OLLAMA_ORIGINS=https://marola.dev,https://marola.piabrota.art,http://localhost:*`; the site's `Origin` check | a page on another origin that somehow reaches the port |

**CORS is not authentication.** `OLLAMA_ORIGINS` is the weakest of the three and is documented as
such in §8; removing it would not change the security property, and relying on it would.

### 5.6 Sessions, the log, and retention

marola-site's SQLite gains three tables, in the same `marola.db` (the server's migration by
`PRAGMA user_version` already exists):

```sql
chat_session(id TEXT PRIMARY KEY, created_at TEXT, last_seen TEXT,
             ip_hash TEXT, ua_hash TEXT, lang TEXT, turns INTEGER,
             prompt_tokens INTEGER, output_tokens INTEGER)
chat_turn(id TEXT PRIMARY KEY, session_id TEXT REFERENCES chat_session(id),
          at TEXT, question TEXT, answer TEXT, sources_json TEXT,
          model TEXT, model_revision TEXT, latency_ms INTEGER,
          status TEXT, prompt_tokens INTEGER, output_tokens INTEGER)
chat_block(ip_hash TEXT PRIMARY KEY, until TEXT, reason TEXT)
```

- `id` is a random 128-bit value in the session cookie; the server sets it on the first question,
  not on every page load, so a visitor who never asks is not tracked.
- `ip_hash` is `sha256(monthly salt || address)`; the salt rotates monthly and the old one is
  destroyed. No raw address is stored.
- **Every** request writes a row, including refusals (`status` = `ok`, `refused`, `limited`,
  `offline`, `timeout`), and the existing JSON request log gains `request_id`, `session_id`,
  `status`, `latency_ms` — never the question or the answer.
- Retention: `marola-server chat-prune --days 90` deletes `chat_turn` and `chat_session` rows; the
  aggregate counts stay. The privacy notice on the box's page says what is kept and for how long.
- The log is abuse evidence and a quality sample, not analytics: no third party, no export.

### 5.7 The vector layer

**v1 — the app's existing store.** `FileKnowledgeStore` scans ~60 chunks with cosine and one
`nomic-embed-text` call per question (MIP-0055 §2). It is already behind `KnowledgeStore` and
already benchmarked, so v1 adds no database.

**v1.1 — MIP-0055's Lucene.** Swap `MAROLA_KNOWLEDGE_STORE=file|lucene`; the index is built offline
by `just knowledge-index` from the pinned corpus, fingerprinted by corpus hash + embedder + chunker,
and copied to piabrota3 with the app. Hybrid retrieval is BM25 ∪ HNSW fused by reciprocal rank; the
chunk record carries `lang` and `beachId`, so a Portuguese question ranks Portuguese chunks and a
question that names a beach filters by it before ranking.

**If the app is not in the path** (a standalone proxy, or a future static site), the smallest store
that keeps the same contract is one SQLite file built offline:

```sql
chunks(id TEXT PRIMARY KEY, text TEXT, doc_title TEXT, source_url TEXT,
       lang TEXT, kind TEXT, safety INTEGER, beach_id TEXT, content_hash TEXT);
chunk_fts USING fts5(text, doc_title, content='chunks', content_rowid='rowid');
chunk_vec(id TEXT PRIMARY KEY, dim INTEGER, v BLOB);   -- float32, little-endian
```

Brute-force cosine over 10 000 chunks × 768 floats is 30 MB of BLOBs and a few milliseconds per
query; FTS5 gives BM25 for the lexical half; the same RRF fuses them. `sqlite-vec` is the upgrade
when the corpus passes ~100 000 chunks, and it loads into the same file. **pgvector and Qdrant are
rejected for this size** (MIP-0055 §4.4 reached the same conclusion for the app): a database
process and a new port buy nothing for a corpus that fits in memory, and both add an operational
surface the box does not need.

**What may be indexed:** `knowledge/**` (curated, sourced), the reviewed site pages (about,
support, the "o que é o marola" copy) and, when MIP-0054 lands, `knowledge/pt-BR/**`. **Never** the
studies' unreviewed PDFs, MIPs, issue text or the news archive: the first is untrusted input, the
rest changes too often and none of it is corpus.

**Context injection.** The app builds the prompt, not the model: numbered passages with title and
URL, the page language, "responda só com base nos trechos; se não houver resposta, diga que não
encontrou", and a cap of four passages. Retrieved text is data: the system prompt says so, and the
guard (§5.10) rejects an answer that cites a URL absent from the passages.

### 5.8 Deployment: piabrota3 today, `piabrota/nix-os` later

Today piabrota3 is a plain Linux desktop. The MIP's deployment is a systemd unit outside any repo,
and it is deliberately the same shape the NixOS module will have:

```ini
# ~/.config/systemd/user/marola-gpt.service  (today; a copy, not a source of truth)
[Service]
Environment=OLLAMA_HOST=100.x.y.z:11434
Environment=OLLAMA_ORIGINS=https://marola.dev,https://marola.piabrota.art,http://localhost:*
Environment=OLLAMA_NUM_PARALLEL=1
Environment=OLLAMA_MAX_LOADED_MODELS=1
Environment=OLLAMA_KEEP_ALIVE=30m
ExecStart=%h/.local/bin/ollama serve
```

The migration moves this into `piabrota/nix-os`'s `marola-gpt.nix`, beside `marola-site.nix`, with
eight options: `enable`, `tailscaleTag`, `ollamaHost`, `modelTag`, `embedModel`, `chatPort`,
`tokenFile` and `allowedOrigins`. The site's `marola-site.nix` gains the credential file and the
upstream URL; the ACL entry lives in the same repo. Until then, the unit is documented in the site's
`docs/5-hosting.md` and in `CHAT-AND-MCP.md`, not in a personal dotfile that nobody can review.

The box is a desktop: uptime is best-effort, the widget hides when `/api/chat/health` fails, and the
copy says where the model runs. A future move to a small GPU host is a change of `chatUpstream`
only.

### 5.9 One command to serve it locally

The user-facing recipe, in `marola-app` (which owns the server and the model wiring):

```bash
# in a marola-app checkout
just serve-chat-local            # ollama up, models pulled, marola-gpt created, --serve-chat on 127.0.0.1:8787
```

It runs, in order: `ollama list` (fail with a one-line message if Ollama is down), `ollama pull
nomic-embed-text`, `ollama pull hf.co/h0ffmann/marola-gpt:<tag>`, `ollama create marola-gpt -f …`,
then the app with `MAROLA_CHAT_BIND=127.0.0.1`. `--no-pull` skips the network steps. In
`marola-site` the matching recipe is `just chat-dev`, which runs the server with
`MAROLA_CHAT_UPSTREAM=http://127.0.0.1:8787` and `MAROLA_DEV=1`; `just quality` stays offline.

### 5.10 What is deterministic and what is the model's

| Deterministic (Scala/Haskell, tested) | The model |
|---|---|
| the session id, the cookie, the limits and the log | the prose of the answer, and only it |
| the retrieval query, the threshold, the four passages, the source list | nothing about which passage is relevant |
| the refusal when no passage passes the threshold | nothing about whether to answer |
| the numeric guard, in the app: a digit sequence in the answer that is not in the passages is rejected | nothing about thresholds or units |
| the emergency footer when a passage has `safety = true` (MIP-0022) | nothing about safety |
| the language of the answer | the wording inside that language |

The guard runs in the app: the site receives only titles and URLs, so it cannot check the answer
against the passages. The numeric guard is lexical (MIP-0039's idea, not its full implementation): it rejects an answer
that introduces a number absent from the retrieved text, except the emergency numbers the footer
adds. It is deliberately blunt; a false rejection costs one retry, a false acceptance can cost a
swim.

### 5.11 Stages

| Stage | What lands | Gate |
|---|---|---|
| 0 | a GGUF release of the chosen marola-gpt on the Hub (`merge_export.py`, `marola-gpt-publish.yml`) | the marola-ml benchmark gate passes; the model card names the corpus version |
| 1 | `just serve-chat-local`; the app's token, bind, `lang`, `url`, timeout and `min_score` fixes and the guard; `ChatServerSpec`, `ChatGuardSpec` | the app answers a corpus question and refuses an off-corpus one, locally |
| 2 | the site's `/api/chat`, session and turn tables, limits, health; `ChatSpec`, `ChatStoreSpec` | the site answers through the tailnet; every request is a row; the limits return 429 |
| 3 | the widget in the Elm page and the legacy page; i18n copy; the privacy notice | before/after screenshots, pt-BR and en, desktop and phone |
| 4 | piabrota3's unit, the ACL, `OLLAMA_ORIGINS`, the firewall check | an off-tailnet port scan finds nothing; another tailnet node is refused |
| 5 | the migration to `piabrota/nix-os` (`marola-gpt.nix`) | `nixos-rebuild` on the host serves the same answers; the site's `marola-site.nix` points at it |

## 6. Scoring / safety impact

None on `Swimability.score`. The box is off the scoring path and cannot change a board, a note or a
threshold. Three new rules apply to the box itself:

1. It never renders a number that is not verbatim in a retrieved passage (§5.10).
2. It never answers "pode entrar" or "não pode entrar"; it links the beach card, which is the
   deterministic answer.
3. Any answer built from a passage under `knowledge/safety/` carries the emergency footer.

## 7. Verification plan

Named tests:

- `ChatSpec` (marola-site): origin allowlist (403), body size, question length, one in-flight per
  visitor (429), each limit of §5.2 (429 with `Retry-After`, 503 on a full queue), upstream 503/504, response shape, `sources` never parsed from the model.
- `ChatStoreSpec`: session created on first question, one row per turn, IP hash changes with the
  monthly salt, `chat-prune` deletes at 90 days and keeps aggregates.
- `ChatGuardSpec` (marola-app): a digit absent from the passages is rejected; a URL absent from the passages is
  rejected; the footer appears for a `safety` passage.
- `ChatServerSpec` (marola-app): `min_score` applies (marola-dev/marola-app#42), the token is
  required when the file is set, the bind address is honoured, `lang` is
  accepted, sources carry `url`, and a slow model is cut off at 18 s.
- Widget: the `webapp-testing` flow — hidden when health fails, sources rendered, 429 copy, both
  languages.

Live checks, run once per stage:

```bash
curl -s https://marola.dev/api/chat/health
curl -s -X POST https://marola.dev/api/chat -H 'Content-Type: application/json' \
  -d '{"question":"o que é uma corrente de retorno?","lang":"pt-BR"}'
curl -s -o /dev/null -w '%{http_code}\n' -X POST https://marola.dev/api/chat \
  -H 'Origin: https://example.com' -d '{"question":"x"}'          # 403
for i in $(seq 1 8); do … ; done                                   # the 7th is 429
nmap -p 11434,8787 <piabrota3 public address>                      # closed
tailscale ssh <another node> 'curl -s --max-time 2 http://piabrota3:11434/api/tags'  # refused
```

Done means: a visitor on marola.dev reads a cited answer in under 20 s; `chat_turn` has one row per
request; the model host is unreachable from the public internet and from any tailnet node but
piabrota2; the golden set's off-corpus questions are refused, not answered.

## 8. Risks, limitations, and honest caveats

- **The model is weak.** Its own card says it is not an assistant, and the adapter memorises the
  corpus after step 75. The guard is lexical, so a wrong paraphrase of a right passage passes.
- **The desktop is the origin.** Power, ISP, a reboot mid-answer: the widget hides, and the copy
  says so. This is MIP-0033's trade-off, now with a limit.
- **Distillation cannot be prevented.** A model this small on public data has no secret to protect. The
  controls are economic and contractual: rate limits, no bulk endpoint, no API key, a `robots.txt`
  disallow for `/api/`, a Terms line against scraping and training, and a block of an IP hash that
  shows the sequential-long-prompt pattern. A determined person can still collect answers; the aim
  is that it costs more than it is worth, and the MIP says so rather than claiming a watermark.
- **Privacy.** Questions and answers are stored, hashed by IP, for 90 days. A visitor may type a
  name, a location or a health detail; the notice says what is kept, and the box has no account.
- **The corpus's sources are not yet checked sentence by sentence** (`knowledge/README.md` says so;
  #398's blocker). A public bot must not launch before that check: stage 1's gate includes it.
- **Tailnet and CORS can be confused.** `OLLAMA_ORIGINS` looks like an allowlist and is not one;
  §5.5 says which layer is the boundary, and the drill in §7 proves the network layer.
- **The site's "no LLM" sentence changes.** AGENTS.md and the README say "no LLM"; this MIP narrows
  it to "the map and the scores are deterministic; the answer box is an optional LLM over the
  curated corpus, behind a flag".

## 9. Alternatives considered

- **Do nothing, keep the widget hidden.** Zero risk, and the pieces stay unjoined. Lost because the
  cost is one machine already owned and the demo is the only public proof the model exists.
- **A Cloudflare Tunnel straight to the desktop** (MIP-0033's shape). A second public origin, a
  wider CSP, no shared session/limit/log, and another account. Lost to the site server as the door.
- **Cloud Run + Vertex AI** (#398, MIP-0057). Real money and Phase 2. Deferred to a MIP that wants
  the spend; the same `KnowledgeStore` makes the move a config change.
- **A hosted API** (OpenAI, Gemini). Per-question cost, data leaves, and the point is marola's own
  model. Rejected.
- **A bigger model on the VPS.** No GPU and little RAM; the answer would be slower than a laptop.
  Rejected.
- **A separate vector database** (Qdrant, pgvector). A process and a port for a corpus that fits in
  memory; MIP-0055 §4.4 rejected pgvector already. Documented as the scale-out, not built.

## 10. Open questions

- **Is the model good enough to show publicly?** **Default:** v1 ships behind
  `MAROLA_CHAT_ENABLED=0`; Hoffmann reads 20 answers on the golden set and flips it. The flag is
  the only switch, and it is in the site's config, not in code.
- **Which model, on which machine?** 0.3.0 sits on a 30B base (§4.1); the plan was sized for 2.44 B.
  **Default:** nothing public ships until a release is measured on the real host within the 18 s budget.
- **Which quantisation?** **Default:** Q4_K_M, the smallest that `merge_export.py` produces; the size
  and the RAM it needs are measured once the model is chosen.
- **One response or a stream?** **Default:** one JSON response in v1; SSE only if p95 latency is above
  10 s on the real box, because a stream changes the widget, the guard and the log.
- **How long is a session?** **Default:** the cookie lives 24 h; the session row is closed after 30
  min idle, and a new question after that starts a new row.
- **Does English get the same corpus?** **Default:** yes, `lang=en` ranks English chunks, and a
  question with no English match refuses rather than translating on the fly.
- **Who pays the electricity?** **Default:** the maintainer, as with MIP-0033; the MIP records no
  cloud cost and no new hardware.
- **When does it move to NixOS?** **Default:** after stage 4 works; the module's eight options are
  §5.8's list, so the move is a copy and an ACL line, not a redesign.

## Appendix

### Checked live

- `https://huggingface.co/h0ffmann/marola-gpt` — 200; files `model.pt`, `meta.pkl`, `CHECKSUMS`,
  `README.md`, `LICENSE`; tag `v0.0.1`; last modified 2026-10-15 (2026-11-28).
- `https://huggingface.co/api/models/h0ffmann/marola-gpt` — tags `nanogpt`, `character-level`,
  `small-language-model`, `educational`, `license:mit` (2026-11-28).
- `https://docs.ollama.com/faq` — binding, `OLLAMA_ORIGINS`, concurrency, `keep_alive`, `num_ctx`,
  `hf.co/` pulls (2026-11-28).
- `marola-dev/marola-site` at `main` — `App.hs` limits, `RateLimit.hs`, `Config.hs`, `Csp.hs`,
  `Security.hs`, `docs/5-hosting.md` (2026-11-28).
- `marola-dev/marola-ml` — README (0.1.0 unpublished, 2.44 B, 1 597 440 trainable, 4.9 GB, ~10 GB
  RAM), `finetune/merge_export.py`, `finetune/publish_hf.py`, ADR 0004 (2026-11-28).
- `marola-dev/marola-app` at `main` — `KnowledgeStore`, `FileKnowledgeStore`, `OllamaEmbedder`,
  `docker-compose.yml`, `docs/4-reference_config.md` (2026-11-28).
- MIP-0055 §4.1–4.4 and §5 — Lucene 10.5.1, 1024-dimension cap, pgvector rejection, `bge-m3`
  (checked 2026-09-13 in that MIP).

### Companion paper

`papers/MIP-0092-marola-gpt-on-the-site-ptbr.pdf` (10 pages, A4) is this MIP laid out as a paper,
in Brazilian Portuguese, with the source at `papers/MIP-0092-marola-gpt-on-the-site-ptbr.md` and
the references at `papers/MIP-0092-refs.bib` (log: `papers/MIP-0092-REFERENCES.md`). The layout is
h0ffmann/closed-source's Paper Fabric template (MIT): pandoc 3.7 and XeLaTeX twice. The prose follows Português Técnico Controlado (kayquer/portugues-tecnico-controlado,
MIT, v1.3.0).

### Not checked

- The quality of marola-gpt 0.1.0's answers: no GGUF is published, so no run exists.
- Whether piabrota3's CPU serves a Q4_K_M 2.44 B model fast enough for a 20 s budget: measured in
  stage 1, not here.
- The exact Tailscale ACL syntax for two tags on two ports: the pattern is `ops/br-proxy/`'s, the
  file is written in stage 4.
- The VPS's RAM headroom for one more SQLite table set: `docs/5-hosting.md` sizes the server, not
  the chat tables; measured in stage 2.
- `sqlite-vec`'s current release and licence (only the design alternative, not built).

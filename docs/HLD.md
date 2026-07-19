# High-Level Design: LLM Cost-Optimization Middleware

_Project name: **leanlm** (`pip install leanlm`)._
_Companion document: [Business Requirements Document](BRD.md)._

|Draft|Review|Approved|
|---|---|---|

---

## 1. Overview

This document designs the middleware specified in the BRD: a pipeline that compresses prompts with a local model, validates the compression against semantic drift, routes each request to the cheapest capable model tier, and degrades to passthrough on any failure. It follows an alternative-analysis format: each consequential decision presents the viable options, scores them across shared dimensions, and ends with one recommendation. Weighted pros/cons use **Impact (1–5) × Confidence (1–3) = Weight**; higher magnitude means more significant.

The decisions, in order of consequence:

| # | Decision | Recommendation (details in section) |
|---|---|---|
| D0 | Delivery model | Embeddable library first; sidecar proxy from the same codebase (§4) |
| D1 | Compression engine | LLMLingua-2 token classification (§5) |
| D2 | Validation gate | 3-check conjunction: cosine + entities + negation (§6) |
| D3 | Router | Heuristics + logistic regression on a reused embedding (§7) |
| D4 | Dispatch | Wrap LiteLLM behind a `Dispatcher` protocol (§8) |
| D5 | Packaging, config, plugins | hatchling + pydantic-settings + entry points (§9) |
| D6 | Observability | stdlib logging + OTel API + Prometheus in proxy mode (§10) |

## 2. Naming (resolved)

The name drives the PyPI package, config prefix, and repo. Three candidates, scored:

| | Candidate | Impact | Confidence | Weight | Notes |
|---|---|---|---|---|---|
| 1 | ✅ **leanlm** (`pip install leanlm`) | 4 | 3 | +12 | Says what it does; no known collision with any LLM tool, paper, or notable PyPI package. Plain, which suits infrastructure. |
| 2 | **Curtail** (`curtail-ai` if bare name is squatted) | 3 | 2 | +6 | Real verb, latency-tail pun for free. Common-word PyPI squatting is the risk; verify at registration. |
| 3 | **PromptPress** | 3 | 1 | +3 | Printing-press double meaning, memorable. "Prompt press" already appears in blogs/newsletters; highest collision risk. |

Avoid names containing *Lingua*, *Route*, *Lite*, or *Frugal* — each reads as derivative of a named competitor or paper (LLMLingua, RouteLLM, LiteLLM, FrugalGPT).

**Decision: leanlm.** "Lean" communicates waste elimination (the lean-manufacturing lineage); "LM" anchors it to language models. Short, available on PyPI and GitHub, reads well as `import leanlm`.

## 3. Architecture

```
              ┌───────────────────────────── middleware ─────────────────────────────┐
              │                                                                       │
 client ──▶ Segmenter ──▶ Compressor ──▶ Validation Gate ──▶ Router ──▶ Dispatcher ──▶ Provider APIs
 (SDK call    │ (system/    (LLMLingua-2    (bge-small cosine   (heuristics + │ (LiteLLM)   (frontier/
  or OpenAI-  │  history/    ONNX int8)      ≥0.90 + entity/     embedding    │              mid/small
  compatible  │  RAG/code                    negation checks)    classifier)  │              tiers)
  proxy)      │  segments)                        │                   │       │
              │                             FAIL ─┴─▶ original prompt ┴─▶ pin frontier tier (fail-safe)
              │                                                                       │
              └─── PipelineReport (tokens in/out, ratio, similarity, tier, latency, $ saved) ───┘
```

**Governing principle:** every internal failure degrades to exactly what the application did before installing the middleware — original prompt, originally requested (or escalation) model. The middleware may fail to save money; it must never fail the request.

## 4. D0 — Delivery Model: Embeddable Library vs. Hosted Service

The most consequential decision is how teams consume this. Three options.

### Option A: Embeddable library (+ optional sidecar built from it)

Ships as a pip package. The pipeline runs in the application's process; models load into application memory. An optional FastAPI proxy — built on the same library — runs as a Docker sidecar for non-Python stacks and platform teams.

**Characteristics:**
- Zero network hop; overhead is pure compute (~110ms p50 CPU).
- Prompt content never leaves the host except toward the chosen provider — the strongest possible privacy posture, and often the difference between "approved" and "security review" at an enterprise.
- Costs the host ~1.2GB RAM per worker for model weights.
- Scales with the application: every replica carries its own models. N app replicas = N model copies.
- Portability burden on us: CPU-only default, no exotic compiled deps, Python ≥ 3.10.

### Option B: Standalone self-hosted service

Ships primarily as a Docker image exposing an OpenAI-compatible API. Applications point `base_url` at it. The library becomes an internal implementation detail.

**Characteristics:**
- Language-agnostic from day one; app processes stay slim (no weights in-process).
- Models load once per service replica, not per app replica — better fleet memory economics at scale.
- Adds a network hop (~1–5ms in-cluster) and an operational unit someone must deploy, monitor, and upgrade.
- Adoption friction: "deploy a service" is a platform-team decision; "pip install" is an individual-developer decision. OSS projects live or die on the individual-developer on-ramp.

### Option C: Hosted SaaS (we run it)

A cloud endpoint teams route traffic through.

**Characteristics:**
- Zero deployment for users; centralized router retraining on real traffic (the best possible training data — see §14, problem 5).
- Every user prompt transits our infrastructure: a privacy, compliance, and trust barrier most serious teams will refuse for exactly the traffic this tool targets (RAG over internal documents).
- We inherit availability, tenancy, and cost burdens; this is a company, not an OSS project.

### Head-to-head

| | Dimension | A: Library + sidecar | B: Service-first | C: Hosted SaaS |
|---|---|---|---|---|
| 1 | Adoption friction | `pip install`, 3 lines | Deploy + operate a service | Sign up, but send us your prompts |
| 2 | Added latency | ~0 network; compute only | +1–5ms hop (in-cluster) | +20–100ms hop (WAN) |
| 3 | Privacy posture | Prompts stay in-process | Prompts stay in-cluster | Prompts transit third party |
| 4 | Memory economics at scale | 1.2GB × app replicas | 1.2GB × service replicas (shared) | Ours, not theirs |
| 5 | Language coverage | Python native; others via sidecar | All languages equally | All languages equally |
| 6 | Operational burden on user | None (library) / small (sidecar) | Medium | None |
| 7 | Fits OSS distribution | ✅ | ⚠️ (heavier on-ramp) | ❌ |

### Weighted pros & cons — Option A (recommended)

| | Type | Factor | Impact | Confidence | Weight |
|---|---|---|---|---|---|
| 1 | ✅ Pro | Lowest adoption friction (pip install, shadow mode in minutes) | 5 | 3 | +15 |
| 2 | ✅ Pro | Strongest privacy posture — prompts never leave the process | 5 | 3 | +15 |
| 3 | ✅ Pro | Sidecar proxy is derivable from the library, so B's benefits arrive as a deployment mode, not a rewrite | 4 | 3 | +12 |
| 4 | ✅ Pro | No network hop; overhead budget spent entirely on useful compute | 3 | 3 | +9 |
| 5 | ❌ Con | 1.2GB weights per app replica; duplicated across a large fleet | 3 | 3 | −9 |
| 6 | ❌ Con | Python-only for in-process mode; other languages must use the sidecar | 3 | 3 | −9 |
| 7 | ❌ Con | Model cold start penalizes serverless in-process use (§14, problem 6) | 3 | 2 | −6 |
| 8 | | **Net** | | | **+27** |

Option B nets lower primarily on adoption friction (−15 against its +12 memory/language gains); Option C nets deeply negative on privacy alone. Full scoring omitted for brevity; the decisive rows are shown above.

### Recommendation: Option A — library-first, sidecar as a deployment mode

Ship the pip library as the product; ship the FastAPI sidecar as an official deployment mode of the same codebase. This orders the roadmap by adoption physics: individual developers adopt libraries, then platform teams graduate the same tool to a shared sidecar when fleet memory economics demand it (roughly: when app replicas × 1.2GB exceeds the cost of running dedicated proxy replicas). The sidecar answers the "precompiler-style bundled resource vs. service" question with *both, in that order* — and because the sidecar is stateless (weights are read-only), it scales horizontally behind any load balancer with no coordination.

**Rejected:** hosted SaaS as the core (privacy-incompatible with the target workload; viable later as a commercial control plane for router retraining, never as the data path).

### Keeping the library light

Portability is a requirement, not an aspiration (BRD NFR-6). Concretely:
- Default install pulls ONNX Runtime + tokenizers + numpy + pydantic — no torch. Torch arrives only with the `[gpu]` extra.
- Model weights are **not** bundled in the wheel (PyPI would reject 500MB anyway); they download from HF Hub on first use to a cache dir (`LEANLM_MODEL_DIR`), with a documented offline/air-gapped path and an official Docker image with weights pre-baked.
- The wheel itself stays < 1MB; heavy assets are runtime-fetched and cached, the same pattern spaCy and sentence-transformers use.

## 5. D1 — Compression Engine

### Option A: LLMLingua-2 token classification (recommended)

A fine-tuned encoder (`llmlingua-2` family) scores every token's information density in one forward pass; tokens below the keep-threshold are deleted. Default model: the **bert-base-multilingual variant (118M params) via ONNX Runtime int8** for CPU; the xlm-roberta-large variant (560M) as the `[gpu]` quality option.

- Deterministic: same input, same output. The validation gate is a safety net, not a load-bearing wall.
- Fast: one encoder pass, ~60–120ms per 2k-token chunk on 4-core CPU with int8 ONNX. Long contexts chunk into ~512-token windows compressed as a parallel batch.
- MIT-licensed code; permissively licensed weights.
- Deletion-only: output tokens are a subset of input tokens, which makes the entity/negation checks in §6 exact string operations.

### Option B: Generative rewriter (Llama 3.2 1B or Qwen2.5-0.5B)

A small causal LM rewrites the prompt "preserving meaning, dropping redundancy."

- Higher fluency; can restructure and merge sentences, not just delete.
- Autoregressive decode of the entire compressed output: 2–10s per 2k tokens on CPU. Dead on arrival for inline middleware without a GPU.
- Nondeterministic in practice and able to *add* content — hallucinations upstream of every downstream call, with only the gate standing between them and production.
- Llama Community License is not OSI-approved; a friction point as a default dependency of an Apache-2.0 project.

### Option C: Extractive sentence pruning

Embed each sentence, rank by centrality/relevance, drop the tail.

- Cheapest to build; no compression-specific model at all.
- Sentence granularity caps the ratio near 0.7 and severs cross-sentence references ("this approach", "the latter") — the compression it achieves is shallow and the damage it does is structural.

### Head-to-head

| | Dimension | A: LLMLingua-2 | B: Generative 1B | C: Sentence pruning |
|---|---|---|---|---|
| 1 | CPU latency, 2k tokens | 60–120ms | 2,000–10,000ms | 20–40ms |
| 2 | Deterministic | ✅ | ❌ | ✅ |
| 3 | Can hallucinate content | ❌ (deletion only) | ✅ | ❌ |
| 4 | Achievable ratio | 0.3–0.6 | 0.3–0.5 | ~0.7 floor |
| 5 | License | MIT | Llama license / Apache (Qwen) | n/a |
| 6 | Memory | 120–560MB | 1–2.5GB | 90MB (reuses gate embedder) |
| 7 | Ecosystem maturity | Published benchmarks, maintained | General models, no compression tuning | DIY |

### Weighted pros & cons — Option A

| | Type | Factor | Impact | Confidence | Weight |
|---|---|---|---|---|---|
| 1 | ✅ Pro | Meets the latency budget on CPU (NFR-1) | 5 | 3 | +15 |
| 2 | ✅ Pro | Deletion-only output makes validation checks exact | 4 | 3 | +12 |
| 3 | ✅ Pro | Deterministic; reproducible bug reports and golden-file tests | 4 | 3 | +12 |
| 4 | ✅ Pro | MIT license end to end | 3 | 3 | +9 |
| 5 | ❌ Con | Deleted-token prose reads telegraphic; some models follow it marginally worse than fluent text | 3 | 2 | −6 |
| 6 | ❌ Con | English-tuned scoring in MVP (multilingual variant exists but unvalidated by us) | 2 | 3 | −6 |
| 7 | | **Net** | | | **+36** |

**Rejected outright:** rule-based stopword stripping (destroys instruction-following at any meaningful ratio); gzip/token-merge schemes (downstream models cannot read them).

**Recommendation:** Option A. Expose `target_ratio` (default 0.5) and `force_tokens` — token classes never deleted, defaulting to digits, negation words, and code fences. Production path: distill a domain-tuned variant on the user's own traffic (deferred, §15).

## 6. D2 — Validation Gate

The gate answers: *did compression change the meaning?* Its failure mode defines the product's worst outcome (silent quality loss), so it gets the most conservative design.

### Option A: Three-check conjunction (recommended)

All three must pass; any failure rejects the compression.

| Check | Mechanism | Catches | Cost |
|---|---|---|---|
| 1. Drift | cosine(bge-small-en-v1.5 embeddings of original vs. compressed) ≥ **0.90** (`drift_threshold`) | Gross meaning loss, dropped topics | ~10ms CPU |
| 2. Entity/numeral preservation | Every number, currency amount, date, and (with `[ner]` extra) named entity in the original appears verbatim in the compressed text | The $1M-vs-$10M class of failure | ~1ms regex; ~15ms with spaCy |
| 3. Negation guard | Count of negation tokens (*not, never, no, n't, except, without, unless*) preserved | Polarity flips — the single worst failure class | <1ms |

Outcome enum: `PASS`, `FAIL_DRIFT`, `FAIL_ENTITY`, `FAIL_NEGATION` — every rejection is attributable in the `PipelineReport` and in metrics.

### Option B: Cosine similarity alone

Simplest gate; one embedding comparison.

- The problem: compression-by-deletion almost always embeds near the original (empirically 0.93–0.98), **including when it deletes a "not"**. "Approve the refund" and "do not approve the refund" can exceed 0.95 similarity. A cosine-only gate waves through precisely the failures that matter most.

### Option C: NLI cross-encoder entailment (e.g., deberta-v3-base MNLI)

Check that the original entails the compressed text and vice versa.

- The strongest semantic signal of the three; catches paraphrase-level drift the others miss.
- +100–300ms per check on CPU — alone it exceeds the entire overhead budget — and NLI models are themselves unreliable on numeric comparisons.
- Right answer as an *optional strict mode* later, not as the default.

### Embedding model sub-choice

| | Model | Params | MTEB avg | License | Verdict |
|---|---|---|---|---|---|
| 1 | ✅ bge-small-en-v1.5 | 33M | ~62 | MIT | Recommended: materially better quality at the same footprint class |
| 2 | all-MiniLM-L6-v2 | 22M | ~56 | Apache-2.0 | Ubiquitous but weaker; not worth the gap in the component whose whole job is detecting meaning change |

Both encode in <10ms on CPU. The gate's embedding of the prompt is **reused by the router** (§7), so its cost is amortized.

### Weighted pros & cons — Option A

| | Type | Factor | Impact | Confidence | Weight |
|---|---|---|---|---|---|
| 1 | ✅ Pro | Covers the three known worst failure classes with deterministic, attributable checks | 5 | 3 | +15 |
| 2 | ✅ Pro | ~12ms total on CPU; fits the budget with room to spare | 4 | 3 | +12 |
| 3 | ✅ Pro | Deletion-only compression (D1) makes checks 2–3 exact string operations | 3 | 3 | +9 |
| 4 | ❌ Con | Heuristics are a denylist, not a proof: quantifiers ("all"→"some"), conditionals, cross-sentence coreference remain undetected | 4 | 3 | −12 |
| 5 | ❌ Con | Threshold 0.90 is a prior, not a measurement; needs per-workload tuning | 2 | 3 | −6 |
| 6 | | **Net** | | | **+18** |

**Recommendation:** Option A, stated honestly: the gate *reduces* risk, it does not eliminate it. Ship the adversarial test suite (negation flips, number swaps, entity swaps — all must FAIL) in CI, and publish the measured gate escape rate per release (BRD KPI 6). Offer Option C as `validation.strict_mode` post-MVP.

## 7. D3 — Router

### Option A: Heuristic overrides + logistic regression on the reused embedding (recommended for MVP)

Two layers, cheapest first:

1. **Deterministic overrides**, auditable and running before any model: code blocks or tool/function-call schemas present → bump one tier; prompt > 8k tokens → bump; explicit user pin (`model=`) → bypass routing entirely.
2. **Learned classifier:** a logistic-regression (or small MLP) head over the bge-small embedding **already computed by the gate** — zero marginal encoding cost, ~1ms inference. Outputs one of the configured tiers (default 3: `small`, `mid`, `frontier`).

MVP training data is a proxy, and the BRD says so: public sets with known difficulty structure (GSM8K/MMLU-Pro as hard; simple QA/summarization sets as easy) plus RouteLLM's published GPT-4-judge preference data. Bundled pre-trained weights ship with the package.

### Option B: Fine-tuned cross-encoder classifier

- Better decision boundary in principle (attends to the prompt directly rather than through a frozen embedding).
- Adds a full forward pass (~50–100ms CPU) and needs labeled data that does not exist at hackathon time. All cost, deferred benefit.

### Option C: RouteLLM matrix-factorization router (reuse published weights)

- Proven in research with published win rates.
- The weights encode *their* model pair (GPT-4 vs Mixtral) and *their* preference data; they transfer poorly to arbitrary user-configured tiers. Adopting the technique means adopting their training pipeline — that is the production path, not the MVP.

### Head-to-head

| | Dimension | A: Heuristics + LR | B: Cross-encoder | C: RouteLLM MF |
|---|---|---|---|---|
| 1 | Marginal latency | ~1ms (embedding reused) | 50–100ms | ~5ms |
| 2 | Training data needed now | Public proxies suffice | Labeled pairs (none exist) | Their data, their model pair |
| 3 | Fits arbitrary user tiers | ✅ (retrain LR is cheap) | ✅ (expensive) | ❌ |
| 4 | Auditability | High (overrides are rules; LR is inspectable) | Low | Low |
| 5 | Ceiling | Modest | High | High (for its pair) |

### Weighted pros & cons — Option A

| | Type | Factor | Impact | Confidence | Weight |
|---|---|---|---|---|---|
| 1 | ✅ Pro | Near-zero marginal cost by reusing the gate embedding | 4 | 3 | +12 |
| 2 | ✅ Pro | Shippable at hackathon scope with public proxy labels | 5 | 3 | +15 |
| 3 | ✅ Pro | Deterministic overrides catch the expensive failure (hard prompt → weak model) independent of the learned part | 4 | 2 | +8 |
| 4 | ❌ Con | Proxy labels ≠ real difficulty; boundary quality is unproven until measured on real traffic | 4 | 3 | −12 |
| 5 | ❌ Con | Frozen-embedding features cap the ceiling | 2 | 3 | −6 |
| 6 | | **Net** | | | **+17** |

**Rejected outright:** LLM-as-router — spending an LLM call to decide how to save an LLM call loses at the margin the product competes on.

**Recommendation:** Option A for MVP. **Production path** (documented, not built): log routed outputs, judge a sampled fraction with a frontier model, retrain weekly; graduate to a preference-trained router (RouteLLM-style MF or a calibrated cross-encoder) once ≥50k labeled examples accumulate. The circularity — judging costs frontier tokens — is real and stated in §14, problem 5.

## 8. D4 — Downstream Dispatch

### Option A: Wrap LiteLLM SDK (recommended)

`litellm.completion`/`acompletion` behind our thin protocol.

- 100+ providers, streaming quirks, tool-call format normalization, retries and fallbacks — all maintained by someone else, MIT-licensed.
- Positions the project as **complementary to LiteLLM** (we optimize, they transport), which is also the honest competitive story in the BRD.

### Option B: Native provider adapters

Hand-rolled OpenAI + Anthropic + Bedrock clients.

- No heavy dependency; full control of the wire.
- A permanent maintenance treadmill (every provider API change is now our bug), and it delays the MVP for zero differentiated value — dispatch is not where this project competes.

### Weighted pros & cons — Option A

| | Type | Factor | Impact | Confidence | Weight |
|---|---|---|---|---|---|
| 1 | ✅ Pro | Provider breadth and normalization for free | 5 | 3 | +15 |
| 2 | ✅ Pro | Complementary positioning with the most-deployed OSS gateway | 3 | 3 | +9 |
| 3 | ❌ Con | Heavy dependency (large transitive tree, frequent releases) | 3 | 3 | −9 |
| 4 | ❌ Con | Its abstractions occasionally lag brand-new provider features | 2 | 2 | −4 |
| 5 | | **Net** | | | **+11** |

**Recommendation:** Option A, with the con mitigated structurally: LiteLLM is the *default implementation* of the `Dispatcher` protocol (§11), not a hard requirement. Users with their own client inject it and never import LiteLLM.

## 9. D5 — Packaging, Configuration, Plugins

Lower-stakes; compact treatment.

| Concern | Recommendation | Alternatives considered |
|---|---|---|
| Build backend | **hatchling** (modern, zero-config pyproject) | setuptools (legacy ergonomics), poetry (lockfile-centric, heavier than a library needs) |
| Extras | base = compress+validate+route on CPU/ONNX; `[proxy]` = fastapi+uvicorn; `[gpu]` = torch; `[ner]` = spaCy | Monolithic install (violates the lightweight requirement, §4) |
| Config | **pydantic-settings v2**: one `Settings` model, `LEANLM_*` env vars + YAML file source, validated fail-fast | dynaconf (another paradigm to learn), hydra (built for experiment sweeps, not libraries) |
| Plugins | Runtime-checkable `typing.Protocol` interfaces + entry-points groups (`leanlm.compressors`, `.validators`, `.routers`, `.dispatchers`) | ABC + registry (more code, less standard); the entry-points pattern is how pytest plugins work — boring and correct |
| Dev tooling | uv, ruff, mypy --strict, pytest | — |

Third parties ship `pip install leanlm-my-router` with no registry code on our side.

## 10. D6 — Observability

| Layer | Recommendation | Rationale |
|---|---|---|
| Library core | stdlib `logging` only | A library must never configure handlers or impose structlog on hosts |
| Per-request report | **`PipelineReport` dataclass** returned/callback-emitted: tokens in/out, ratio, gate outcome + similarity, tier, per-stage latency, estimated $ saved | This is the proof-of-value artifact and the source of every BRD KPI — a product feature, not telemetry exhaust |
| Tracing | `opentelemetry-api` only (no-op unless the host installs an SDK); one span per stage: `compress`, `validate`, `route`, `dispatch` | Zero-cost for non-OTel users |
| Proxy mode | structlog JSON logs + `prometheus-client` `/metrics`: counters (requests by tier, by gate outcome), histograms (stage latency, compression ratio), gauge (cumulative estimated savings) | The sidecar is an app and may own its logging |

Alternatives rejected: structlog in the core (imposes a dependency choice on hosts); bundling the OTel SDK (too heavy for a library default).

## 11. Component Breakdown & Interfaces

Every stage implements a runtime-checkable protocol; the pipeline composes whatever implementations config selects.

```python
@runtime_checkable
class Compressor(Protocol):
    def compress(self, segment: Segment, *, target_ratio: float = 0.5,
                 force_tokens: Sequence[str] = ()) -> CompressionResult: ...

@runtime_checkable
class Validator(Protocol):
    def validate(self, original: str, compressed: str) -> ValidationResult:
        """ValidationResult: passed, similarity, failed_checks[], outcome enum."""

@runtime_checkable
class Router(Protocol):
    def route(self, prompt: str, embedding: np.ndarray | None,
              *, tiers: Sequence[ModelTier]) -> RoutingDecision: ...

@runtime_checkable
class Dispatcher(Protocol):
    async def dispatch(self, request: ChatRequest,
                       decision: RoutingDecision) -> ChatResponse: ...
```

| Component | Responsibility | Default implementation |
|---|---|---|
| Segmenter | Split messages into system / history / retrieved-context / code segments; assign per-segment policy | Rule-based (message roles, fence/JSON detection) |
| Compressor | Token-level compression of eligible segments | LLMLingua-2 ONNX int8 (§5) |
| Validator | Three-check gate (§6) | bge-small + regex/spaCy checks |
| Router | Tier selection (§7) | Heuristics + LR head |
| Dispatcher | Provider call (§8) | LiteLLM wrapper |
| Reporter | Assemble `PipelineReport`; emit spans/metrics | Built-in |

## 12. Request Lifecycle

1. Request enters (library call or proxy `POST /v1/chat/completions`).
2. **Short-circuit checks:** prompt < `min_tokens` (default 300) → skip to step 6. Shadow mode → run everything but dispatch the original request unchanged. Per-request pin → honor it.
3. **Segment.** Code/JSON segments are marked skip (default policy). System prompts are compressed once and cached by content hash.
4. **Compress** eligible segments (parallel 512-token chunks).
5. **Validate.** `PASS` → compressed prompt proceeds. Any `FAIL_*` → original prompt proceeds **and routing pins to `escalation_tier`** (default frontier). This is the fail-safe: a failed compression costs compute, never quality.
6. **Route.** Overrides first, then classifier. `stream=True` routes normally; the response stream is never touched (compression is request-side only).
7. **Dispatch** via the configured `Dispatcher`; provider errors follow LiteLLM retry/fallback semantics.
8. **Report.** `PipelineReport` attaches to the response (library) or lands in logs/metrics (proxy).

## 13. Integration, Deployment, Configuration

### Integration points

| Mode | How |
|---|---|
| Python, wrap a client | `client = leanlm.wrap(OpenAI())` — drop-in |
| Python, direct | `pipeline.chat(messages, ...)` |
| LangChain / LlamaIndex | Thin callback/`Runnable` adapters over the library (post-MVP if time-boxed) |
| Any language | Point the existing SDK's `base_url` at the sidecar proxy |

### Deployment modes (per D0)

| Mode | Fits | Notes |
|---|---|---|
| In-process library | Python apps, lowest friction | ~1.2GB per worker; preload models at startup, before forking workers |
| Docker sidecar | Polyglot stacks, platform teams | Stateless; scales horizontally; one sidecar pool serves many app replicas |
| Standalone proxy | Central gateway deployments | Same image as sidecar, different topology |

### Configuration (YAML, mirrored by `LEANLM_*` env vars)

```yaml
mode: active            # active | shadow | passthrough
compression:
  enabled: true
  target_ratio: 0.5
  min_tokens: 300
  skip_content_types: [code, json]
validation:
  drift_threshold: 0.90
  entity_check: true
  negation_check: true
routing:
  default_tier: mid
  escalation_tier: frontier
  tiers:
    - {name: small,    model: "gpt-4o-mini",        price_in: 0.15, price_out: 0.60}
    - {name: mid,      model: "claude-sonnet-5",     price_in: 3.00, price_out: 15.00}
    - {name: frontier, model: "claude-fable-5",      price_in: 15.00, price_out: 75.00}
proxy:
  host: 0.0.0.0
  port: 8787
telemetry:
  prometheus: true      # proxy mode only
```

### Error handling / fail-safe matrix

| Failure | Behavior |
|---|---|
| Compressor crash or model unloaded | Passthrough original segment |
| Gate failure (any check) | Original prompt + escalation tier |
| Router crash | `default_tier` |
| Dispatcher/provider error | LiteLLM retry → fallback semantics |
| Cold start (weights loading) | `passthrough_until_warm` (default on) |

## 14. Hardest Unsolved Problems

Honest assessments; each gets a mitigation, none gets a solution.

1. **Cosine similarity is a weak drift detector.** Negation flips, quantifier swaps, and conditional inversions all embed near the original. The three-check gate patches the known worst classes, but it is a denylist, not a proof — quantifiers ("all"→"some") and cross-sentence coreference still escape. Position: publish the adversarial suite and the measured escape rate every release; let users tune `drift_threshold` against their own tolerance.
2. **Code, JSON, and tool-call schemas are brittle under deletion.** One dropped brace breaks parseability entirely; ratio math does not apply to syntax. MVP: detect (fences, JSON sniffing) and skip. The real fix — structure-aware compression (AST-level comment/dead-code stripping, JSON key allowlisting) — is deferred and labeled as such.
3. **The latency-versus-value break-even moves.** 100ms of CPU to save $0.005 wins at 6k tokens and loses at 500. `min_tokens` and per-segment policies manage it, but the right threshold depends on hardware and current provider prices; there is no universal default, only a measured one. Shadow mode exists to measure it per deployment.
4. **Compression fights provider prompt caching.** Cached-input discounts (50–90% off) reward byte-stable prefixes; per-request compression destabilizes them. For heavy-shared-prefix workloads, caching alone can beat compression, and naive compression can *raise* cost. Mitigation in design: compress-once-and-cache static segments (system prompts), leave provider-cacheable prefixes untouched. For dynamic RAG context this is genuinely unsolved — a cache-aware compression planner is future work.
5. **Router training data is scarce and rots.** No public ground truth exists for "the cheapest model that answers *this* prompt acceptably," and every provider release moves the boundary. MVP labels are proxies; production needs an online judging loop that itself spends frontier tokens to save frontier tokens. The circularity is real; the loop only pays when sampled judging cost < routing savings, which shadow-mode data can verify before anyone commits.
6. **Serverless cold start.** 0.3–1.2GB of weights means 2–8s first-request penalty on scale-from-zero platforms — unacceptable inline. Mitigations: bake weights into the image, provisioned concurrency, or the default `passthrough_until_warm` (requests flow unoptimized until models are ready). None is free; the honest guidance is that in-process serverless is the worst fit and the sidecar is the answer there.
7. **Multi-turn compression compounds.** Compressing turn N's history changes what turn N+1 sees; drift accumulates across a conversation while the gate checks only per-request. MVP: compress only history older than the last 2 turns. Conversation-level validation is open research.

## 15. MVP vs. Production Scope

**MVP (hackathon-scoped):**
- English-only; chat-completions shape only.
- LLMLingua-2 bert-base ONNX int8; code/JSON segments skipped; `min_tokens=300`.
- Three-check gate, `drift_threshold=0.90`; regex numeral/negation checks (spaCy behind `[ner]`).
- Heuristic + LR router, 3 tiers, bundled proxy-label weights.
- LiteLLM dispatch; sync + async library API; FastAPI proxy with `/v1/chat/completions` + `/metrics`.
- `PipelineReport` + **shadow mode** — the demo's money shot is a live "dollars you would have saved" number.
- Adversarial gate suite + one reproducible savings benchmark script.

**Deferred to production:**
- Structure-aware code/JSON compression; conversation-level validation; NLI strict mode.
- Online router retraining loop; preference-trained router at ≥50k labels; per-tenant calibration.
- Cache-aware compression planner (problem 4); compress-once cache with invalidation.
- Multilingual models; Redis embedding cache; Helm chart; PII/redaction plugin hooks; LangChain/LlamaIndex adapters if not time-boxed into MVP.

## 16. Resolved Decisions & Open Questions

### Resolved (by this document, pending review)

| # | Question | Decision |
|---|---|---|
| 1 | Library or service? | Library-first; sidecar proxy as an official deployment mode of the same codebase (D0) |
| 2 | Token classification or generative compression? | Token classification — determinism and CPU latency are disqualifying for generative (D1) |
| 3 | Is cosine similarity a sufficient gate? | No — three-check conjunction, with published escape rates (D2) |
| 4 | Build provider adapters? | No — wrap LiteLLM behind a protocol (D4) |
| 5 | Bundle model weights in the wheel? | No — HF Hub download + cache; weights pre-baked only in the Docker image (§4) |
| 6 | Project name? | **leanlm** — lean-manufacturing lineage (eliminate waste), anchored to LM; available on PyPI and GitHub |

### Open

| # | Question | Owner |
|---|---|---|
| ~~1~~ | ~~Final project name~~ | ~~Resolved: **leanlm**~~ |
| 2 | Default tier model IDs and prices to ship in example config | user |
| 3 | Router proxy-label recipe: which public datasets, what mix? | eng |
| 4 | Threshold defaults (`drift_threshold`, `min_tokens`) — validate against a real RAG corpus before release | eng |
| 5 | Do LangChain/LlamaIndex adapters make MVP, or first fast-follow? | user |

## Appendix A: Glossary

| | Term | Definition |
|---|---|---|
| 1 | **Segment** | A contiguous piece of the prompt with one role and one compression policy (system, history, retrieved context, code) |
| 2 | **Compression ratio** | compressed tokens ÷ original tokens; 0.5 means half the tokens survive |
| 3 | **Drift threshold** | Minimum cosine similarity between original and compressed embeddings for the gate to pass |
| 4 | **Gate escape rate** | Fraction of meaning-changing compressions that pass the gate; measured on the adversarial suite |
| 5 | **Tier** | A configured model + price point the router can select (default: small/mid/frontier) |
| 6 | **Escalation tier** | The tier pinned when validation fails (default: frontier) — the fail-safe destination |
| 7 | **Shadow mode** | Pipeline runs and measures savings, but traffic is dispatched unmodified |
| 8 | **Passthrough** | The middleware forwards the request untouched (failure degradation or until-warm state) |
| 9 | **PipelineReport** | Per-request record of tokens, ratio, gate outcome, tier, latency, and estimated savings |
| 10 | **Sidecar** | The FastAPI proxy container deployed next to (or shared by) application replicas |

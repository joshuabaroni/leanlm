# Business Requirements Document: LLM Cost-Optimization Middleware

_Working name: **tokenthrift** (provisional — see HLD §2 for the naming decision)._
_Companion document: [High-Level Design](HLD.md)._

|Draft|Review|Approved|
|---|---|---|

---

## 1. Executive Summary

LLM API spend at most companies is dominated by input tokens that carry little information: boilerplate RAG context, stale chat history, and verbose system prompts, all sent to a frontier model whether the task needs one or not. This project ships an open-source middleware that intercepts each outbound LLM call and runs a three-stage cost pipeline: **compress** the prompt with a small local model, **validate** that compression preserved meaning, and **route** the request to the cheapest model tier that can handle it. A fail-safe guarantees the quality floor: any request the pipeline cannot safely optimize goes to the frontier model with its original prompt, exactly as if the middleware were absent.

No existing open-source tool unifies these three stages. LLMLingua compresses but does not validate or route. RouteLLM routes but does not compress. LiteLLM proxies and enforces budgets but reduces no tokens. This project fills the gap with one `pip install` — or one sidecar container — above whatever gateway a team already runs.

Target outcome: **40–90% reduction in LLM API cost**, depending on workload profile, with measured (not asserted) savings via a shadow mode that reports what the pipeline would have saved before a team lets it touch live traffic.

## 2. Problem Statement

**Input tokens dominate cost.** Consider a typical RAG application: 6,000 input tokens (system prompt + retrieved context + history) and 500 output tokens per request. At frontier pricing of ~$3 per million input tokens and ~$12 per million output tokens, each 1,000 requests cost:

| Component | Tokens | Cost / 1k requests | Share |
|---|---|---|---|
| Input | 6,000,000 | $18.00 | 75% |
| Output | 500,000 | $6.00 | 25% |
| **Total** | | **$24.00** | 100% |

At 1M requests/month that is **$24,000/month**, three quarters of it spent on input tokens — precisely the portion that compression and routing attack. Retrieved context is redundant by construction (retrievers over-fetch to avoid missing answers), and chat history grows monotonically whether or not old turns still matter.

**Model selection is static.** Most applications hard-code one model for all traffic. Published routing research (RouteLLM, FrugalGPT) shows 40–70% of production traffic can be served by models 10–30× cheaper with little quality loss — but only if something classifies each request, and nothing in the OSS stack does.

**Context windows are a second ceiling.** Beyond cost, uncompressed context exhausts model windows, forcing teams to truncate (losing information arbitrarily) or upgrade to larger, costlier models. Compression defers both.

**Latency compounds the problem.** Every needless input token adds prefill latency. Compressed prompts are not just cheaper; they return first tokens faster.

## 3. Competitive Landscape

| Tool | Compression | Validation gate | Routing | Gap |
|---|---|---|---|---|
| LLMLingua (Microsoft) | ✅ | ❌ | ❌ | No safety check; no routing; ships as a research library, not middleware |
| RouteLLM (LMSYS) | ❌ | ❌ | ✅ | Routing only; research-grade packaging; fixed model pairs |
| LiteLLM | ❌ | ❌ | ❌ (budget caps only) | Gateway and spend limits; reduces zero tokens |
| Base76 Token-Compressor | ✅ | ✅ | ❌ | No routing; no proxy mode |
| Martian, NotDiamond | ❌ | ❌ | ✅ | Hosted, closed source; routing only |
| **This project** | ✅ | ✅ | ✅ | — |

**Positioning:** the open-source *cost pipeline* — one layer above your existing gateway, complementary to LiteLLM (which we wrap for dispatch), not competing with it.

## 4. Target Users & Personas

| # | Persona | Profile | Primary value |
|---|---|---|---|
| 1 | **RAG application team** (primary) | Ships a chatbot or search product over retrieved documents; 2k–20k input tokens/request | Compression of retrieved context; largest and safest savings |
| 2 | **Startup platform engineer** | Runs a LiteLLM or custom proxy for many internal apps; owns the LLM bill | Sidecar proxy mode; fleet-wide savings without touching app code |
| 3 | **Indie developer** | Single app, frontier-only today, price-sensitive | `pip install`, three lines of code, immediate routing savings |
| 4 | **Enterprise AI team** (secondary) | Compliance constraints; agent workloads with tool calls | Shadow mode for risk-free evaluation; local-only models (no prompt content leaves the host except to the chosen provider) |

Agent frameworks are a secondary audience with caveats: tool-call schemas and code are skipped by the compressor in MVP (see HLD §14, problem 2), so agent-heavy traffic benefits mainly from routing.

## 5. Functional Requirements

| ID | Requirement |
|---|---|
| FR-1 | Intercept outbound chat-completion requests via (a) an in-process Python client wrapper and (b) an OpenAI-compatible HTTP proxy. |
| FR-2 | Segment each prompt into system, history, retrieved-context, and code/structured segments, with a per-segment compression policy. |
| FR-3 | Compress eligible segments with a local model to a configurable target ratio (default: compressed size = 50% of original). |
| FR-4 | Validate every compression with a three-check gate: embedding cosine similarity ≥ threshold (default 0.90), numeral/entity preservation, and negation-count preservation. Reject on any failure. |
| FR-5 | On gate rejection, send the **original** prompt and pin routing to the escalation tier (default: frontier). |
| FR-6 | Route each request to one of N configured model tiers (default 3: small/mid/frontier) using deterministic heuristic overrides plus a learned complexity classifier. |
| FR-7 | Dispatch to any provider supported by LiteLLM; allow users to inject a custom dispatcher. |
| FR-8 | Support per-request overrides: pin a model, disable compression, disable routing. |
| FR-9 | Emit a per-request `PipelineReport`: tokens in/out, compression ratio, gate outcome and similarity score, chosen tier, per-stage latency, estimated dollars saved. |
| FR-10 | **Shadow mode:** run the full pipeline, measure would-be savings, but always send the original prompt to the originally requested model. Zero traffic mutation. |
| FR-11 | Degrade to passthrough on any internal failure (compressor crash, model not loaded, router error). The application must never fail because the middleware failed. |
| FR-12 | Pass streaming requests through routing untouched; never mutate response streams. Compression applies to the request side only. |

Shadow mode (FR-10) is the adoption wedge: a team runs it for a week, reads the "you would have saved $X" report, then flips the switch. Treat it as a first-class feature, not a debug flag.

## 6. Non-Functional Requirements

| ID | Requirement | Target |
|---|---|---|
| NFR-1 | Middleware overhead, 2k-token prompt | p95 ≤ 250ms on 4-core CPU; p95 ≤ 80ms on GPU; p50 ~110ms CPU |
| NFR-2 | Overhead as share of total round-trip | < 10% of a typical 2–5s LLM call |
| NFR-3 | Local models make no network calls at inference time | Prompt content leaves the host only toward the chosen provider |
| NFR-4 | Memory footprint, default CPU models | ≤ 1.2GB resident per worker |
| NFR-5 | Cold start (model load) | ≤ 8s; passthrough-until-warm mode available |
| NFR-6 | Portability | Library: Python ≥ 3.10, CPU-only default, no compiled extensions beyond ONNX Runtime. Sidecar: single Docker image, works with any client language via OpenAI-compatible API |
| NFR-7 | Scalability | Sidecar scales horizontally behind a load balancer; stateless except in-memory model weights; one sidecar serves many app replicas |
| NFR-8 | License | Apache-2.0; all default model weights under permissive licenses (MIT/Apache) |
| NFR-9 | Test coverage | Adversarial gate suite (negation flips, number swaps, entity swaps must all fail the gate) ships in CI; latency regression benchmark in CI |

## 7. Success Metrics / KPIs

| # | KPI | Definition | Target |
|---|---|---|---|
| 1 | **Cost saved** (primary) | ($ frontier-only baseline − $ actual) / $ baseline, per 1k requests | ≥ 40% on the reference RAG workload (§2) |
| 2 | Compression ratio | compressed tokens / original tokens, eligible segments only | 0.4–0.6 on RAG context; ≤ 0.7 on chat history |
| 3 | Gate pass rate | compressions accepted / compressions attempted | ≥ 85% (below this, compression compute is wasted) |
| 4 | Routing quality retention | win-or-tie rate vs frontier-only on a fixed judged eval set | ≥ 95%, while routing ≥ 50% of traffic off the frontier tier |
| 5 | Overhead budget | p95 added latency (NFR-1) | ≤ 250ms CPU / ≤ 80ms GPU |
| 6 | Gate escape rate | meaning-changing compressions that pass the gate, measured on the adversarial suite | Published per release; drives gate iteration |

Every KPI maps to fields in the `PipelineReport` (HLD §10), so deployments measure their own numbers rather than trusting ours.

## 8. Worked Savings Scenarios

The 40–90% claim decomposes honestly. All rows use the §2 reference workload ($24/1k requests baseline).

| Scenario | Mechanism | Savings |
|---|---|---|
| Compression only | Ratio 0.5 on 80% of input tokens, 85% gate pass rate → input cost × ~0.62 | **~35–50%** of input spend → ~28% of total |
| Routing only | 60% of traffic to a tier 10× cheaper | **~50%** of total |
| Both, compounding | Compressed prompts routed off-frontier | **70–90%** best case (long-context, mixed-difficulty traffic) |
| Pessimistic | Short prompts (< 300 tokens skip compression), uniformly hard traffic | **15–25%** (routing margin only) |

The band is wide because workloads differ; shadow mode exists so each team measures its own point in the band before committing.

## 9. Constraints & Assumptions

| # | Item | Type |
|---|---|---|
| 1 | Python ≥ 3.10 is the implementation language; MVP ships as a pip package with an optional FastAPI proxy | Constraint |
| 2 | English-only compression and validation in MVP | Constraint |
| 3 | Chat-completions API shape only in MVP (no embeddings, images, or audio) | Constraint |
| 4 | Host provides API keys for downstream providers; the middleware stores no credentials of its own | Constraint |
| 5 | Provider prices remain input-token-dominated for long-context workloads | Assumption |
| 6 | A 100–500M-parameter encoder can judge prompt complexity well enough to beat static model selection | Assumption (validated by RouteLLM results) |
| 7 | Teams will tolerate ~100–250ms added latency in exchange for 40%+ cost reduction | Assumption (shadow mode lets them verify per-deployment) |

## 10. Risks & Mitigations

| # | Risk | Impact | Mitigation |
|---|---|---|---|
| 1 | Gate passes a meaning-changing compression (silent quality loss) | High | Three-check conjunction gate; adversarial test suite in CI; published escape rates; per-segment opt-out; shadow mode for evaluation |
| 2 | Provider prompt-caching discounts erode compression value (cached input is 50–90% off; per-request compression breaks byte-stable prefixes) | High | Compress-once-and-cache for static segments; leave provider-cacheable prefixes untouched; document when caching alone wins (HLD §14, problem 4) |
| 3 | Frontier price drops compress the savings margin | Medium | Routing tiers are config, not code; savings math recomputes from live prices in the `PipelineReport` |
| 4 | Router misroutes hard prompts to weak models | Medium | Conservative default boundary; heuristic overrides (code, length) bump tiers; per-request pins; escalation tier on any doubt |
| 5 | Local model latency erodes the value on short prompts | Medium | `min_tokens` gate (default 300) skips compression where it cannot pay for itself |
| 6 | Serverless cold start (0.3–1.2GB weights) | Medium | Passthrough-until-warm default; bake-into-image guidance (HLD §14, problem 6) |
| 7 | LiteLLM dependency weight or breaking changes | Low | LiteLLM sits behind a thin `Dispatcher` protocol; users can inject their own client |

## 11. Out of Scope

This project is **not**:

| # | Out of scope | Where it belongs |
|---|---|---|
| 1 | A budget/spend-enforcement gateway | LiteLLM (we dispatch through it) |
| 2 | A model fine-tuning or hosting service | Provider platforms |
| 3 | Output compression or response caching | Separate concern; response streams pass through untouched |
| 4 | Multimodal prompt optimization (images, audio) | Post-MVP |
| 5 | Non-English compression | Post-MVP (multilingual encoder variants exist) |
| 6 | A hosted SaaS control plane | Possible commercial layer later; the OSS core stays self-hosted (HLD §4) |
| 7 | PII redaction or content moderation | Adjacent concern; extensibility hooks allow plugins (HLD §9) |

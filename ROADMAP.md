# Practical Learning-by-Doing Roadmap

Focus: **vLLM / SGLang** deeply optimized for one model family + real industry constraints.

## Phase 0 – Setup & Baseline (1–2 weeks)

**Goals**
- Choose hardware (cloud GPU or local) with enough VRAM for model + KV cache under load.
- Download exact weights + tokenizer of your chosen model family.
- Instrument the pure Hugging Face / transformers generation path.
- Time and memory-profile every stage: tokenization → embedding → attention → MLP → sampling.

**Deliverables**
- Baseline latency / memory numbers.
- First learning journal entry.
- Clear statement of which model family you are specializing in and why.

**Journal prompt**: What surprised you about the compute path of a single token?

---

## Phase 1 – Inference Engine Mastery (vLLM or SGLang)

**Goals**
- Stand up pure vLLM or SGLang serving your model.
- Expose OpenAI-compatible endpoint.
- Measure TTFT, inter-token latency, throughput under different concurrent loads.
- Systematically explore: continuous batching, PagedAttention / RadixAttention, quantization (FP16 → FP8 / AWQ / GPTQ), prefix caching, chunked prefill, speculative decoding, scheduling policies.

**Deep customization focus**
- Which engine currently wins for *your* model family and workload?
- Model-family-specific kernels, CUDA graphs, or constrained decoding strengths.

**Deliverables**
- Profiling scripts + results table.
- Documented “knobs that matter” for your model.
- Ability to explain why a request is slow/expensive and how to fix it.

**Journal prompt**: Form a hypothesis about a performance bottleneck → test it → record result.

---

## Phase 2 – Production Inference Server + Backend

**Goals**
- Multi-user request queue + prioritization.
- Auth (API keys / JWT).
- Rate limiting & token budgets.
- Request tracing, structured logging, retries, timeouts.
- Chat history store (Postgres/SQLite + Redis hot cache).
- Streaming that survives client disconnects.

**Industry angle**: Multi-tenancy isolation, noisy-neighbor protection, basic cost attribution.

**Deliverables**
- Working multi-user API.
- Load test results under concurrent users.

---

## Phase 3 – Full Chat Product + RAG + Tools/Agents

**Goals**
- Minimal but real frontend (conversation list, streaming, history).
- Simple RAG: ingest → chunk → embed → retrieve → inject into context.
- Tool calling + agent loop (search, calculator, DB, external APIs).
- Prefer structured / constrained decoding features of SGLang or vLLM guided decoding.

**Industry angle**: Domain-specific retrieval quality, tool reliability, side-effect safety.

**Deliverables**
- Working chat product with RAG and at least 2–3 tools.
- Basic retrieval quality metrics.

---

## Phase 4 – Evaluation, Monitoring, Safety & Reliability

**Goals**
- Observability: p50/p95/p99 latency, throughput, GPU util, memory, cost-per-request.
- Answer quality (LLM-as-judge + human samples on fixed set).
- Retrieval metrics.
- Error rates, timeouts, tool failures.
- Safety: prompt-injection tests, tool permissions, output filtering, data isolation.

**Deliverables**
- Evaluation harness that runs on every meaningful change.
- Dashboard or structured logs you actually look at.

---

## Phase 5 – Deploy, Load-test, Scale, Automate

**Goals**
- Containerize (Docker → later K8s if needed).
- Deploy on cloud GPU.
- Find real bottlenecks under heavy concurrent load.
- Scale: single GPU → multi-GPU (TP/PP) → multiple replicas.
- CI/CD: model versioning, automated eval gate, canary, rollback.

**Industry angle**: Strict latency SLAs under bursty traffic, GPU cost control, graceful degradation.

**Deliverables**
- Production deployment.
- Load-test report + cost model.
- Automated promotion pipeline.

---

## Continuous Deep Customization

Once the above is solid, the high-value work begins:
- Custom kernels / CUDA graphs for your architecture
- Speculative decoding with family-matched draft model
- Extreme quantization + recovery
- Traffic-pattern-specific prefix caching
- Domain-constrained decoding grammars
- Industry-specific cost/quality/latency trade-offs (legal, medical, code, support, etc.)

---

## How to Use This Roadmap

1. Work in order but revisit earlier phases with new understanding.
2. After every change: run the same measurement suite and log numbers.
3. Write the hypothesis *before* searching for solutions.
4. Prefer reading engine source + model papers over high-level tutorials.
5. Update your LEARNING_JOURNAL after every session.

This is months of work, not weeks. The value is in the ownership and the measured iteration cycle.

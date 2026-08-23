# Production AI Systems From Scratch

> **The single greatest project you should do if you are trying to become better at AI systems** is to take an open-weights model and build the entire production system around it — by yourself, watching tutorials only when needed.

This repository is a **living learning journal + practical roadmap** for building a complete, production-grade AI system around one open-weights model family, with deep focus on:

- **vLLM** and **SGLang** (precise, highly optimized usage for specific model families)
- Model-family-specific customizations and optimizations
- Real industry challenges (latency SLAs, cost, multi-tenancy, safety, reliability)
- End-to-end skills that transfer directly to jobs, collaborations, and real projects

**Who this is for**
- Engineers / researchers coming from core ML who want production depth
- People preparing for AI Engineer / MLOps / Inference / Agent roles
- Anyone who wants structured project-based learning + co-learning + collaboration
- Job seekers who need a high-signal portfolio project with measurable results

---

## Core Philosophy

1. Pick **one model family** early and stay with it for months.
2. Do almost everything yourself. Form hypotheses → experiment → measure → only then look for help.
3. Optimize for *your* model, traffic pattern, and industry constraints.
4. Keep a public, honest learning log so others (and future employers) can see the journey.

Recommended model families for deep specialization:
- Llama-3.1 / 3.2 / 4 style (dense + MoE)
- Qwen2.5 / Qwen3
- DeepSeek-V3 / R1 style
- Mistral / Mixtral / Codestral
- Gemma-2 / 3

---

## Highly Recommended Complementary Resources

These are **extremely effective** and pair perfectly with this production-systems focus:

### 1. Sebastian Raschka – LLMs from Scratch
- **Repo**: [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch) (~100k+ stars)
- **Book**: *Build a Large Language Model (From Scratch)*
- **What it teaches**: Tokenization, embeddings, attention, GPT architecture, pretraining, finetuning — implemented yourself in pure PyTorch.
- **Why it helps here**: Gives you deep intuition for the model internals and the exact computational work per token. Perfect foundation before (or in parallel with) Phase 0–1 of this roadmap. Also has a companion *Build a Reasoning Model (From Scratch)*.

### 2. Ahmad Osman (@TheAhmadOsman) – Local AI + Full-Stack Project Roadmap
- **Key thread / article** (May 2026): [Project-based roadmap – build the stack yourself](https://x.com/TheAhmadOsman/status/2058745340895870985)
- **Local AI series (Zero to Hero)**:
  - Part 1: GPU Memory Math for LLMs (2026 Edition)
  - Part 2: Memory Bandwidth for Local AI Hardware
  - Part 3: Inference Engines for LLMs & Local AI Hardware (vLLM, SGLang, etc.)
  - Part 4: LLMs 101 – How Models Think One Token at a Time
- **What it teaches**: Hardware math → inference engines → full project sequence (tokenizer → attention → KV cache → MoE → quantization → serving → RAG → agents → evaluation → safety) with the discipline of *build → plot → break → explain*.
- **Why it helps here**: Directly reinforces the production inference, serving, measurement, and systems mindset of this repo. Especially strong on local/self-hosted realities, engine choice (vLLM vs SGLang vs others), and turning fundamentals into working, measurable systems.

### 3. Optional Visual Foundation – 3Blue1Brown Neural Networks / Deep Learning Series
- **Playlist**: [Neural networks](https://www.youtube.com/playlist?list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi) (3Blue1Brown / Grant Sanderson)
- **Key videos** (especially relevant):
  - Chapters 1–4: Neural networks, gradient descent, backpropagation (foundations)
  - Large Language Models explained briefly
  - **Transformers, the tech behind LLMs** (Deep Learning Chapter 5) – [direct link](https://youtu.be/wjZofJX0v4M)
  - Attention in transformers, step-by-step (Chapter 6)
  - How might LLMs store facts (Chapter 7)
- **What it teaches**: Beautiful visual explanations of neural nets, embeddings, the overall Transformer data flow, attention, and how meaning is encoded in vectors.
- **When to use it**: Optional but highly recommended if you want a clear mental model of what happens inside the model for every token. Complements the production focus without replacing hands-on building.

### 4. Optional Quick Intro – Hugging Face Transformers End to End Course
- **Playlist**: [Hugging Face Transformers End to End Course](https://www.youtube.com/playlist?list=PLOj3JD_j8uXEsxFZGcRyjI_ZawoSvCfti) (Datafuse Analytics, ~7 short videos)
- **What it covers**: High-level journey from RNN/LSTM to Transformers, Hugging Face ecosystem overview, pipelines, encoder vs decoder architectures (BERT / GPT / T5), and a light intro to making models production-ready.
- **When to use it**: Optional warm-up if you or collaborators want a gentle, short introduction to the Hugging Face Transformers library and basic architecture choices.

**How to combine them**
- Use Raschka for model-from-scratch depth.
- Use Ahmad’s series for hardware + inference-engine intuition and the broader project sequence.
- Use 3Blue1Brown for visual intuition of the model internals (especially Transformers & Attention).
- Use the short HF playlist only as optional introductory material.
- Use **this repo** as the living production system you own end-to-end (serving → product → evaluation → scale → industry constraints), with a public journal that turns the learning into job-ready proof.

---

## Repository Structure

```
.
├── README.md                          # You are here
├── ROADMAP.md                         # Detailed phase-by-phase learning path
├── LEARNING_JOURNAL/                  # Living journal – update as you progress
│   ├── 00-setup-and-baseline.md
│   ├── 01-inference-engine.md
│   ├── ...
│   └── experiments/                   # Hypothesis → result logs
├── docs/
│   ├── architecture.md
│   ├── evaluation.md
│   ├── safety-and-reliability.md
│   └── industry-challenges.md
├── src/                               # Actual code (inference server, backend, frontend, RAG, agents...)
├── evals/                             # Evaluation harnesses and datasets
├── scripts/                           # Load testing, profiling, deployment helpers
├── CONTRIBUTING.md                    # How to collaborate / co-learn
└── LICENSE
```

---

## Quick Start for Learners

1. Fork this repo or clone it and make it your own.
2. Read [ROADMAP.md](ROADMAP.md).
3. Create your first entry in `LEARNING_JOURNAL/`.
4. Pick your model family and start Phase 0.
5. Update the journal after every meaningful experiment.
6. Open issues / discussions for questions, hypotheses, or collaboration ideas.

---

## Why this project helps with jobs & collaboration

- Demonstrates **end-to-end ownership** (inference → product → evaluation → scale).
- Shows **deep systems thinking** (KV cache, batching, quantization, scheduling, multi-GPU).
- Produces **measurable artifacts** (latency numbers, cost models, eval scores, load-test results).
- Creates a public track record of problem-solving under real constraints.
- Makes collaboration easy: others can follow the same roadmap, compare notes, or join specific phases.

---

## Current Status

- [ ] Phase 0 – Setup & baseline
- [ ] Phase 1 – Inference engine mastery (vLLM / SGLang)
- [ ] Phase 2 – Production inference server + backend
- [ ] Phase 3 – Chat product + RAG + tools/agents
- [ ] Phase 4 – Evaluation, monitoring, safety
- [ ] Phase 5 – Deploy, load-test, scale, automate
- [ ] Continuous deep customization & industry adaptations

*(Update this checklist as you progress.)*

---

## Contributing & Co-learning

See [CONTRIBUTING.md](CONTRIBUTING.md).  
We welcome:
- Shared experiment results
- Improvements to the roadmap
- Industry-specific case studies
- Better evaluation methods
- Collaboration on specific phases or model families

---

**License**: MIT (or choose your preferred license)

Built with the spirit of the original insight: *the steepest learning curve comes from owning the full system.*

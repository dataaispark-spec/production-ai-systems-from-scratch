# Contributing & Co-learning Guide

This repository is designed for **project-based learning and collaboration**.

## Ways to participate

### 1. Follow the same roadmap (recommended)
- Fork the repo.
- Pick the same or a different model family.
- Keep your own LEARNING_JOURNAL.
- Open issues to share interesting findings, failed hypotheses, or questions.

### 2. Collaborate on a phase or experiment
- Comment on an open issue or start a Discussion.
- Propose a shared experiment (e.g. “Compare vLLM vs SGLang on Qwen2.5-72B under identical load”).
- Submit PRs with improvements to docs, evaluation harnesses, scripts, or architecture notes.

### 3. Industry / domain case studies
- Document how the system behaves under constraints of a specific domain (legal, healthcare, customer support, code generation, etc.).
- Share cost models, latency budgets, safety requirements, or retrieval challenges you encountered.

### 4. Job-seeker / portfolio improvements
- Suggest better ways to present metrics, architecture diagrams, or experiment logs for hiring managers.
- Add example “project summary” templates that highlight impact.

## Code of Conduct for Co-learning

- Be honest about failures and dead-ends — they are the most valuable parts of the journal.
- Prefer measured results over opinions.
- When you share a result, include the exact setup (model version, quantization, hardware, concurrent users, etc.).
- Credit sources and other learners.

## How to update the living journal

1. Create a new file in `LEARNING_JOURNAL/` following the naming convention.
2. Structure each entry roughly as:
   - Date + Phase
   - Goal / Hypothesis
   - What I did
   - Measurements / results
   - What I learned / next hypothesis
3. Link related experiments in the `experiments/` folder.

## Pull Request guidelines

- Keep PRs focused.
- Update the relevant checklist in README.md if you complete a phase milestone.
- Prefer adding knowledge (docs, scripts, eval results) over changing the core philosophy.

Thank you for learning in public and helping others do the same.

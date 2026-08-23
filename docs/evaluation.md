# Evaluation & Monitoring Strategy

## Metrics we track

### Performance
- TTFT (p50 / p95 / p99)
- End-to-end latency
- Tokens per second (per request and system-wide)
- GPU utilization & memory
- Cost per 1k tokens / per request

### Quality
- Answer quality (LLM-as-judge + human samples)
- Retrieval precision / recall @k
- Tool success rate

### Reliability & Safety
- Error rate, timeout rate
- Prompt-injection success rate (on test suite)
- Data isolation checks

## Evaluation harness

*(Describe how to run the fixed eval set after every change)*

## Decision rule
A change is kept only if it improves (or does not regress) the metrics that matter for the current phase / industry constraint.

# System Architecture Notes

*(Update this document as the system evolves.)*

## High-level components

1. **Inference Engine** (vLLM or SGLang)
   - Model loading, KV cache management, continuous batching, scheduling
2. **API / Request layer**
   - Auth, rate limits, request tracing, streaming
3. **Backend services**
   - User management, chat history, caching
4. **RAG pipeline**
5. **Tool / Agent runtime**
6. **Evaluation & Monitoring**
7. **Frontend**

## Current deployment topology

*(Describe single-GPU, multi-GPU, multi-replica as you progress)*

## Key design decisions and trade-offs

| Decision | Rationale | Trade-off |
|----------|-----------|-----------|
|  |  |  |

## Known bottlenecks (living list)
-

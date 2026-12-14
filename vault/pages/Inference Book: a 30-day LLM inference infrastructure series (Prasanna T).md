title:: Inference Book: a 30-day LLM inference infrastructure series (Prasanna T)
type:: docs
state:: collected
source:: https://github.com/Prasannajaga/inference-book
ingested:: [[2026-12-14]]
note:: From Prasanna T, an LLM inference engineer (prasannajaga.netlify.app). A 30-day series on serving infrastructure, from prefill vs decode to disaggregation, routing and autoscaling: the multi-user serving side that InferencePad (one user, one CPU) never touches.
domain:: [[ML/Infrastructure]]
topic:: [[LLM Serving]]
complexity:: intermediate
size:: deep-dive
concepts:: [[LLM Serving]], [[KV Cache]], [[PagedAttention]], [[RadixAttention]], [[Continuous Batching]], [[Chunked Prefill]], [[Prefill-Decode Disaggregation]], [[Prefix Caching]], [[Cache-Aware Routing]], [[Tensor Parallelism]], [[Expert Parallelism]], [[Data Parallelism]], [[Speculative Decoding]], [[Autoscaling]], [[Mixture of Experts]]
prerequisites:: [[Transformer Architecture]], [[KV Cache]], [[LLM Basics]]

## Summary
Prasanna T's public notes on serving LLMs in production, written as a 30-day series (days 0-29, no day 9), with CUDA kernel notes and engine notes on vLLM, SGLang and llm-d. It starts with the request lifecycle, prefill vs decode and the KV cache, then PagedAttention, continuous batching, chunked prefill and scheduling, then multi-node serving: prefill/decode disaggregation, prefix-aware routing, tensor, expert, data and 4D parallelism, speculative decoding topologies, multimodal and speech pipelines, autoscaling and cold starts.

## Key Takeaways
- Decode for one user leaves the GPU starved because it is bound by memory bandwidth; batching raises arithmetic intensity (day 6)
- Chunked prefill stops a long prompt from stalling requests that are already decoding (day 7)
- With MoE, tensor parallelism stops scaling; expert parallelism needs all-to-all dispatch and combine, and hot experts unbalance the load (day 19)
- Speculative decoding can be deployed three ways: heads inside the model (Eagle, Medusa), a draft model on the same GPUs, or a separate draft pool (day 24)
- Ordinary autoscaling signals fail for LLMs, and cold starts of 10-12 minutes push towards checkpoint/restore (days 28-29)

## Checklist
- [ ] Days 2, 3, 5, 6: prefill vs decode, KV cache, PagedAttention and RadixTree, batching and the bandwidth math
- [ ] Days 7, 8, 10: chunked prefill, the scheduler, admission control and backpressure
- [ ] Days 13, 15, 16: prefill/decode disaggregation, prefix-aware routing, the llm-d scheduler
- [ ] Day 19: expert parallelism, all-to-all and hot experts
- [ ] Day 24: speculative decoding topologies (heads, colocated draft, remote draft pool)
- [ ] Days 25, 26: multimodal encoder bottlenecks, CUDA MPS for speech pipelines
- [ ] Days 28, 29: autoscaling signals and cold starts

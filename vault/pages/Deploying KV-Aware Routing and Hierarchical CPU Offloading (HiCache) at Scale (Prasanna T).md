title:: Deploying KV-Aware Routing and Hierarchical CPU Offloading (HiCache) at Scale (Prasanna T)
type:: article
state:: collected
source:: https://github.com/Prasannajaga/deployment-guide/blob/main/blogs/baseline-vs-kv-offloading.md
ingested:: [[2026-12-14]]
note:: Hierarchical KV cache: GPU memory, then host RAM over PCIe. The same tiering idea as InferencePad's SSD to RAM expert pool, except KV can be recomputed instead of fetched and weights cannot.
domain:: [[ML/Infrastructure]]
topic:: [[LLM Serving]]
complexity:: advanced
size:: deep-dive
concepts:: [[KV Cache Offloading]], [[Prefill-Decode Disaggregation]], [[Cache-Aware Routing]], [[Prefix Caching]], [[Expert Parallelism]], [[RDMA]], [[Memory Hierarchy]]
prerequisites:: [[KV Cache]], [[Prefix Caching]], [[Prefill-Decode Disaggregation]]

## Summary
Qwen3.6-35B-A3B FP8 served disaggregated as 4 prefill and 4 decode workers on 16 H100s with SGLang and NVIDIA Dynamo, TP=1 attention with EP=2 for the MoE layers, KV moved between workers by NIXL over RoCE v2. The prefill workers use SGLang's HiCache, which keeps evicted prefix KV in pinned host DDR5 instead of dropping it, and Dynamo routes each request to a worker holding its prefix. With 64K-token inputs at 128 concurrent requests the post reports 29% more throughput, a cache hit rate of 67.7% against 54.4%, and P95 TTFT down 44%.

## Key Takeaways
- Without a host tier, cache hits collapse once the working set overflows GPU memory (77% down to 54%) and prefill workers recompute 64K-token prefixes; the host tier turns those into PCIe reloads (about 45 ms per the post)
- Offload only on prefill workers: decode workers stay fully in GPU memory and kept P99 ITL under 10 ms
- The host tier pays only with KV-aware routing; a hit needs the request to return to the worker that holds its prefix
- Qwen3.6 is a hybrid model: host pages store attention KV and recurrent (Mamba) state together
- InferencePad's SSD to RAM expert pool is the same tiering idea, but weights cannot be recomputed: the choices are fetch or route around

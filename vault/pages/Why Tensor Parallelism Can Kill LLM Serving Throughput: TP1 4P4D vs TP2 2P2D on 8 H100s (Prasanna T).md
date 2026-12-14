title:: Why Tensor Parallelism Can Kill LLM Serving Throughput: TP1 4P4D vs TP2 2P2D on 8 H100s (Prasanna T)
type:: article
state:: collected
source:: https://github.com/Prasannajaga/deployment-guide/blob/main/blogs/parallelism-vs-nonparallelism.md
ingested:: [[2026-12-14]]
note:: When the model fits on one GPU, tensor parallelism trades cluster throughput for per-request latency: TP=2 halves the replica count and adds an all-reduce per layer.
domain:: [[ML/Infrastructure]]
topic:: [[LLM Serving]]
complexity:: intermediate
size:: medium
concepts:: [[Tensor Parallelism]], [[Data Parallelism]], [[Prefill-Decode Disaggregation]], [[Head-of-Line Blocking]], [[All-Reduce]]
prerequisites:: [[Tensor Parallelism]], [[Prefill-Decode Disaggregation]]

## Summary
Qwen3.6-35B-A3B FP8, which fits on one 80 GB H100, served disaggregated with SGLang on a fixed 8 GPUs: four prefill and four decode workers at TP=1 against two and two at TP=2. At 128 concurrent requests TP=1 gave 31% more output throughput (9,436 vs 7,202 tok/s), P95 TTFT of 1.53 s against 12.52 s and 22% lower end-to-end latency. TP=2 wins only on per-request latency at low concurrency.

## Key Takeaways
- If the model fits on one GPU, TP is a choice, not a necessity; each GPU added to a TP group removes a replica
- TP=2 adds an all-reduce per layer and halves the number of prefill queues, so under load requests wait behind each other and TTFT explodes
- Rule of thumb from the post: high concurrency (64+) gets TP=1 replicas; low-concurrency single-user chat (16 or fewer) gets TP=2 for lower per-token latency
- Reading note: TP and the number of prefill workers change together here, so the post can't say how much of the gain comes from each

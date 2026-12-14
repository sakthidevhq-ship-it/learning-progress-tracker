title:: Comparing Round-Robin vs KV-Aware Routing on Nemotron-3-Nano (junuxyz, Prasanna T's deployment-guide)
type:: article
state:: collected
source:: https://github.com/Prasannajaga/deployment-guide/blob/main/blogs/rr-vs-kv-aware-routing.md
ingested:: [[2026-12-14]]
note:: Multi-turn agent traffic resends the whole conversation every turn, like voice agent calls. Shows what KV-aware routing buys over round-robin and why throughput barely moves when agents spend most of a turn outside the model. Written by junuxyz in Prasanna T's deployment-guide.
domain:: [[ML/Infrastructure]]
topic:: [[LLM Serving]]
complexity:: intermediate
size:: medium
concepts:: [[Cache-Aware Routing]], [[Prefix Caching]], [[Load Balancing]], [[KV Cache]], [[Chunked Prefill]], [[Agentic Workloads]]
prerequisites:: [[KV Cache]], [[Prefix Caching]]

## Summary
From the 16x H100 project: Nemotron-3-Nano-30B-A3B FP8 on vLLM, 8 workers at TP=1 behind NVIDIA Dynamo's frontend, comparing round-robin with Dynamo's KV-aware router on AgentX MVP (replayed multi-turn coding-agent sessions) at 32, 64 and 128 concurrent sessions. KV-aware routing raised prompt-cache reads from 54% to 86% at C32 and cut mean TTFT by 42-59%, but request throughput rose only 0-2.5%.

## Key Takeaways
- Throughput barely moved because agents spent most of each turn outside the model, about 77-81% of turn time at C128 on tools and thinking; faster inference speeds up only the rest (Amdahl's law)
- Configured concurrency counts live sessions, not requests in flight: at C128 each worker averaged only 1.5-1.85 requests in flight
- When prefill and decode share workers, an avoided prefill also helps decode: mean ITL fell 14% and P99 ITL 30% at C128
- Cache reads under KV-aware routing fell from 86% to 75% as concurrency rose, while block removals climbed to 35% of block stores: locality gets harder to keep

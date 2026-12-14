title:: Calinix: a cache-aware load balancer for LLM serving in Rust (Prasanna T)
type:: docs
state:: collected
source:: https://github.com/Prasannajaga/calinix
ingested:: [[2026-12-14]]
note:: Cache-aware load balancer for LLM serving in Rust: cumulative prefix hashes, a 256-pod bitmap, scoring by cache, load and locality. bench.md is a good read on taking allocations off a hot path.
domain:: [[ML/Infrastructure]]
topic:: [[LLM Serving]]
complexity:: intermediate
size:: medium
concepts:: [[Cache-Aware Routing]], [[Load Balancing]], [[Prefix Caching]], [[Prefix Hashing]], [[Prefill-Decode Disaggregation]], [[Lock Contention]]
prerequisites:: [[Prefix Caching]], [[Load Balancing]]

## Summary
A router in front of LLM engine pods that picks a pod for each request, in one pool or in separate prefill and decode pools. Each request goes through prepare (parse the OpenAI JSON, hash the prompt into a cumulative chain of block hashes), filter (healthy pods as a 256-bit bitmap, lookups in a 256-shard index), score (cache match, load, session stickiness, prefill-decode locality) and pick. bench.md walks through three iterations: sharding the index removed lock contention, and taking heap allocations off the hot path brought decisions to about 270 us at concurrency 1 and a 454 us median at 128.

## Key Takeaways
- Cumulative hashes mean a match at block k proves the whole prefix up to k matches, so walking the chain finds the longest cached prefix
- A [u64; 4] bitmap for 256 pods makes health and candidate checks a few bitwise ANDs: 1.0 us p99 against 3.5 us for a bool array and 6.1 us for a Vec
- Scoring on cache alone piles traffic onto the pod with a hot prefix (Jain fairness 0.076); adding load gets 0.75 with hits still near 100%
- Reading note: prompts are split on whitespace, not into model tokens, so its blocks don't line up with the engine's KV pages; Dynamo's router follows the engines' own KV events instead

## Checklist
- [ ] README: the four stages and cumulative prefix hashes
- [ ] bench.md: three iterations to a sub-millisecond decision

title:: Technical discussion with Prasanna T (LLM inference engineer)
type:: practice
state:: collected
source:: https://prasannajaga.netlify.app/
ingested:: [[2026-12-14]]
note:: Suggested learning: talk to Prasanna T (LLM inference engineer) about their work, on X (@jaga_prasanna) or LinkedIn. The checklist holds questions from reading their repos.
domain:: [[ML/Infrastructure]]
topic:: [[LLM Serving]]
complexity:: intermediate
size:: medium
concepts:: [[LLM Serving]], [[Cache-Aware Routing]], [[KV Cache Offloading]], [[Tensor Parallelism]], [[Prefill-Decode Disaggregation]]
prerequisites:: [[LLM Serving]]

## Summary
Prasanna T works on LLM inference at scale: a 30-day inference series posted on X, a week on a 16x H100 cluster lent by Lambda (disaggregated serving with SGLang and NVIDIA Dynamo, KV offloading, parallelism, KEDA autoscaling), a cache-aware load balancer in Rust, and CUDA kernel notes. Reach out on X (@jaga_prasanna) or LinkedIn with specific questions about their benchmarks, and offer InferencePad's single-CPU numbers in return.

## Key Takeaways
- Open with one concrete question about their own numbers; it shows the work was read
- Their side is many users on GPUs (throughput, TTFT, routing); InferencePad is the opposite corner (one user, CPU, a model bigger than RAM), so both sides have something to bring
- Shared ground: cache-aware routing (Calinix and Dynamo's router vs InferencePad's cache-aware expert routing) and tiered memory (HiCache vs the SSD to RAM expert pool)

## Checklist
- [ ] Read first: the routing, HiCache and TP posts, Calinix's bench.md, the GEMV post
- [ ] Ask (TP post): TP and the number of prefill workers change together; how much of the TTFT gain is just more prefill queues? Was TP=2 with 4P4D on 16 GPUs tried?
- [ ] Ask (HiCache): P99 TTFT was 50-64 s at C128, past any SLO. Does HiCache still win at a load that meets a TTFT target? Was the ~45 ms reload measured, and for how many tokens?
- [ ] Ask (routing): workers averaged 1.5-1.85 requests in flight at C128. At what load does the router's load term start to override the cache term?
- [ ] Ask (Calinix): prompts are split on whitespace, not model tokens. How do its hashes map to what each pod actually caches?
- [ ] Offer InferencePad's numbers (own expert pool vs the page cache, hit rates needed for 1 and 2 tok/s) and ask how they would do cache-aware expert routing

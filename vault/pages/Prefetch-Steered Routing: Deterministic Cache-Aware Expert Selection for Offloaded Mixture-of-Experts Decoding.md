title:: Prefetch-Steered Routing: Deterministic Cache-Aware Expert Selection for Offloaded Mixture-of-Experts Decoding
type:: paper
state:: collected
source:: https://arxiv.org/abs/2610.34721
ingested:: [[2026-12-14]]
note:: Directly on InferencePad: cache-aware routing plus prefetching makes the output depend on read timing (what I saw: a different text every run at margin 0.5). Fix: route against a deterministic logical cache. Also tests speculative decoding under offloading.
domain:: [[ML/Infrastructure]]
topic:: [[Inference Optimization]]
complexity:: advanced
size:: medium
concepts:: [[Mixture of Experts]], [[Expert Offloading]], [[Expert Caching]], [[Expert Prefetching]], [[Cache-Aware Routing]], [[Speculative Decoding]]
prerequisites:: [[Mixture of Experts]]

## Summary
Siming Huang, Oct 2026. Batch-1 decoding of an MoE that does not fit in GPU memory is dominated by copying expert weights. Cache-aware routing (biasing the router toward resident experts) cuts copies, but combined with asynchronous prefetching the output starts to depend on transfer timing, so an offline evaluation no longer tests the deployed model. PSR routes against a deterministic logical cache, into which at most n experts predicted by the next layer's router are inserted per layer and token; physical copies only affect latency. On OLMoE-1B-7B at 50% and 25% residency it decodes 2.2-2.3x faster than exact routing with LRU, with benchmark scores about level.

## Key Takeaways
- Cache-aware routing plus prefetching is non-deterministic: the text depends on which reads finished in time. Routing against a logical cache, kept separate from the physical one, makes it repeatable
- The next layer's router predicts which experts enter the logical cache, and the same prediction is the prefetch list
- Speculative decoding under offloading: with a 1B autoregressive drafter and block-level expert selection it was slower than PSR on OLMoE, but with a block drafter on Qwen3.6-35B-A3B it was 2.1-2.9x faster than any autoregressive setup using at most the same GPU memory
- When copies are cheap relative to compute (Qwen3.6-35B-A3B), PSR keeps its quality edge over Cache-Prior but loses its speed edge

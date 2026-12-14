title:: SP-MoE: Speculative Decoding and Prefetching for Accelerating MoE-based Model Inference
type:: paper
state:: collected
source:: https://arxiv.org/abs/2510.10302
ingested:: [[2026-12-14]]
note:: Speculative decoding + expert offloading for MoE: multi-token verification needs more experts at once, so prefetch the experts the draft predicts and cap prefetch depth per layer. For InferencePad's read-ahead and tokens-per-load items.
domain:: [[ML/Infrastructure]]
topic:: [[Inference Optimization]]
complexity:: advanced
size:: medium
concepts:: [[Speculative Decoding]], [[Mixture of Experts]], [[Expert Offloading]], [[Expert Prefetching]], [[Draft Model]]
prerequisites:: [[Speculative Decoding]], [[Mixture of Experts]]

## Summary
Chen et al., Oct 2025. Speculative decoding on an MoE needs more experts at once during multi-token verification, which inflates memory and CPU-GPU transfer, and existing offloading systems ignore this. SP-MoE prefetches the experts the draft model suggests ahead of verification, bounds prefetch depth per layer with a cutoff-layer policy from profiles and a latency model, and pipelines asynchronous prefetch threads with batched I/O. Reports a 1.07-3.5x time-per-output-token speedup over prior methods.

## Key Takeaways
- Verifying k drafted tokens touches the union of their experts, so speculative decoding raises expert traffic unless prefetching hides it
- The draft model's structure predicts the target model's experts, giving a prefetch list before verification starts
- Bound how far ahead to prefetch: fetching too deep competes for the same I/O

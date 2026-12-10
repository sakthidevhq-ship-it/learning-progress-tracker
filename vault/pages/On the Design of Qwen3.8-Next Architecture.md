title:: On the Design of Qwen3.8-Next Architecture
type:: paper
state:: collected
source:: https://arxiv.org/abs/2608.30320
ingested:: [[2026-12-08]]
note:: Architecture behind Qwen 3.8 Flash (open weights: Qwen3.8-Flash-Next). Read for InferencePad: is it an offloading candidate after gpt-oss?
domain:: [[ML/Foundations]]
topic:: [[Model Architecture]]
complexity:: advanced
size:: deep-dive
concepts:: [[Mixture of Experts]], [[Attention Mechanisms]], [[KV Cache]], [[Linear Attention]], [[Sparse Attention]]
prerequisites:: [[Transformer Architecture]], [[Mixture of Experts]], [[Attention Mechanisms]]

## Summary
Qwen's report on the architecture behind Qwen 3.8 Flash (open weights: Qwen3.8-Flash-Next, a preview of the Qwen4 design): a 48-layer sparse MoE with 125B parameters, about 6B active per token, plus a 51B n-gram lookup table outside the network. It mixes Gated DeltaNet linear-attention layers with block-sparse attention, uses a gated four-branch residual instead of pre-norm, and was trained with Muon.

## Key Takeaways
- 36 of 48 layers are Gated DeltaNet, a recurrent layer with a fixed-size state, so their cost doesn't grow with context; the other 12 use Qwen Sparse Attention over the top 512 blocks of 4 tokens
- 512 small experts per layer with 10 routed plus 1 shared; routed experts hold about 121B of the 125B parameters
- The n-gram table (320M rows) is hashed from the last 2-3 tokens and added at layer 2 with no matrix multiply, so it can live in host RAM or on disk and be prefetched
- Reported to match its 397B/17B-active predecessor with a third of the training tokens and about a ninth of the compute

## Learnings
- 2026-12-08 · For InferencePad, Qwen3.8-Flash-Next belongs with the V4 Flash stage, not as a cheap extra benchmark: a token touches 480 routed experts (~1.2 GB at 4-bit), a 10% cache is ~2,458 experts (~6 GB, over the 4 GB box), the always-on core is ~2 GB, and the smallest file is 66 GB. Routing is sparser than gpt-oss-120b (10 of 512 vs 4 of 128), and its n-gram table only needs a few KB of predictable random reads per token, so it suits disk.
- 2026-12-10 · 'Sparse' in Qwen Sparse Attention means each token connects to only some earlier positions, not that the weights are sparse: an indexer picks the top 512 blocks of 4 tokens per token and per layer from content (unlike a fixed sliding window), and below 2,048 tokens it is just dense attention. GDN layers have no token-to-token links at all (one folded state), and the MoE layers are sparse along a different axis: which parameters run (10 of 512 experts), not which positions are read.
- 2026-12-10 · Qwen's 51B n-gram table is extra trained capacity that works like an embedding (fetch a few hashed rows, add them at layer 2), not compression and not the output matrix, which is still read in full per token. Its experts are small because they're built narrow (~4.9M parameters, ~2.5 MB at 4-bit vs 12.6 MB in gpt-oss-20b). It's the opposite of my lookup-table experiment: they put capacity somewhere cheap to read; I tried to read fewer bytes of existing weights.

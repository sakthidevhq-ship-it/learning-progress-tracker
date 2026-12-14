title:: Speculative decoding with a free CTC draft for an LLM-ASR decoder (llm-asr-experiments PR 64)
type:: article
state:: collected
source:: https://github.com/squadrun/llm-asr-experiments/pull/64
ingested:: [[2026-12-14]]
note:: Found 14 Dec 2026 (private repo I didn't know I could read): speculative decoding for a batch LLM-ASR decoder, using the speech encoder's own CTC output as the free draft. Same idea as InferencePad's 'more tokens per load'.
domain:: [[ML/Infrastructure]]
topic:: [[Inference Optimization]]
complexity:: advanced
size:: medium
concepts:: [[Speculative Decoding]], [[Prompt Lookup Decoding]], [[CTC]], [[Acceptance Rate]], [[Parallel Verification]], [[CUDA Graphs]]
prerequisites:: [[Speculative Decoding]], [[Autoregressive Decoding]], [[KV Cache]], [[ASR]]

## Summary
A colleague's PR in a private SquadStack repo (Dec 2026) that speeds up a Gemma-based LLM-ASR decoder with speculative decoding. The draft costs almost nothing: the speech encoder already has a CTC head, so a greedy CTC transcript of the same audio is turned into LLM tokens, and the decoder checks up to 8 guessed tokens per forward pass. Greedy output stays the same. Code for three engines (HF transformers verify loop, a vLLM 0.31 proposer, a vLLM 0.32 port) plus a hand-off list for serving.

## Key Takeaways
- Look for a draft you already have: the encoder's CTC head gives one for well under a millisecond per segment, so there is no draft model to train or serve
- The proposer is prompt lookup over the draft text: find the last 3, 2 or 1 generated tokens in the draft and propose what follows; if nothing matches, fall back to a time-ordered pointer into the draft
- The gain is largest with one request alone (about 2x) and shrinks as more requests share the GPU, because batching already fills the hardware. It is a latency win more than a throughput win, and it is bigger when each decode step has more fixed overhead (without CUDA graphs)
- A generic drafter failed: an untrained off-the-shelf multi-token-prediction drafter had about 3% of its guesses accepted and was slower than plain decoding. A domain-matched draft beats a general one
- 'Output unchanged' is proved with a parity check: prompt embeddings and drafts are computed once so only the decode engine differs, then identical outputs are counted
- Speculation interacts with sampling rules: a no-repeat-n-gram filter missed repeats when several tokens were accepted in one verify step

## Checklist
- [ ] Read scripts/b061/README.md: what the draft is, results, serving hand-off
- [ ] Read the HF verify loop (t26_spec.py): one forward over [last token + draft], accept the matching prefix + 1, crop the KV cache
- [ ] Read the proposer (prompt lookup n = 3, 2, 1, pointer fallback) and the vLLM 0.32 port (hs/hs_vprop.py)
- [ ] Explain in my own words why the speed-up shrinks with more requests in flight

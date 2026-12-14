title:: Prompt Lookup Decoding (Apoorv Saxena)
type:: article
state:: collected
source:: https://github.com/apoorvumang/prompt-lookup-decoding
ingested:: [[2026-12-14]]
note:: Training-free speculative decoding: drafts come from n-gram matches in the prompt, no draft model. The proposer in the LLM-ASR PR is this idea; llama.cpp has it as the lookup example. Candidate first try for InferencePad.
domain:: [[ML/Infrastructure]]
topic:: [[Inference Optimization]]
complexity:: intermediate
size:: quick-read
concepts:: [[Prompt Lookup Decoding]], [[Speculative Decoding]], [[Draft Model]]
prerequisites:: [[Speculative Decoding]], [[Autoregressive Decoding]]

## Summary
Speculative decoding without a draft model: propose the next tokens by finding the last few generated tokens as an n-gram in the prompt and copying what followed it. Works best when the output reuses spans of the input (summaries, document QA, code edits, multi-turn chat). Available in Hugging Face transformers (prompt_lookup_num_tokens) and as llama.cpp's lookup example (ngram_min, ngram_max, n_draft).

## Key Takeaways
- The draft costs only a string search, so even a low acceptance rate is cheap to try
- The speedup tracks how much the output copies from the input; free-form generation gains little
- Verification keeps greedy output identical, as with any speculative decoding

title:: Speculative decoding on InferencePad: prompt-lookup drafts for a bigger-than-RAM MoE
type:: practice
state:: collected
ingested:: [[2026-12-14]]
note:: Spin-off of InferencePad from reading the LLM-ASR speculative decoding PR (14 Dec 2026). That PR needs no draft model: it looks up n-grams in a draft text. Answers InferencePad's open question 'is there a small model with gpt-oss's tokeniser?' with 'maybe you don't need one'.
domain:: [[ML/Infrastructure]]
topic:: [[Inference Optimization]]
complexity:: advanced
size:: medium
concepts:: [[Speculative Decoding]], [[Prompt Lookup Decoding]], [[Mixture of Experts]], [[Expert Offloading]], [[Acceptance Rate]], [[Parallel Verification]]
prerequisites:: [[Speculative Decoding]], [[Mixture of Experts]]

## Summary
Try speculative decoding on InferencePad (gpt-oss-20b in the 2-core / 4 GB focus box) without a draft model, using prompt-lookup drafts. With experts on the SSD the verify step reads the union of experts over all positions, so it is not free: from the pick logs one token needs 96 expert loads (24 layers x 4), two tokens together 151 and four 215. Speculation pays only if the tokens gained per verify step beat that ratio. Spun off from the LLM-ASR speculative decoding PR on 14 Dec 2026; part of the MoE Expert Offloading Bench project.

## Key Takeaways
- Break-even when every expert comes from the SSD (compute ignored, it is 12-18% of a capped token): verifying 2 positions costs 151/96 = 1.6x a normal step and 4 positions 215/96 = 2.2x, so each step must yield more than 1.6 or 2.2 tokens on average. Cache hits change the ratio
- No draft model is needed to test the idea: n-gram lookup over the prompt and the text so far. gpt-oss's long reasoning may repeat itself enough for lookup drafts to hit; unmeasured
- Measure acceptance offline first by replaying lookup drafts over saved outputs, like the pick-log replays, and only run it for real if it clears break-even
- Greedy output must stay identical, so the existing same-text check is the quality gate; no new quality measure needed

## Checklist
- [ ] Read the PR proposer and HF verify loop (see the CTC draft item)
- [ ] Break-even from the pick logs: tokens per verify step needed at 2, 4 and 8 positions (8 not counted yet)
- [ ] Offline acceptance: replay prompt-lookup drafts over saved outputs of the 10 prompts, no model run
- [ ] Check whether the pinned llama.cpp build has the lookup example or n-gram drafts in llama-server
- [ ] If the replay clears break-even: one back-to-back run against the pool in the focus box, text identical

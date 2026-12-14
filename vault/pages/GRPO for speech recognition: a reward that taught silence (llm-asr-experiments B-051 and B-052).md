title:: GRPO for speech recognition: a reward that taught silence (llm-asr-experiments B-051 and B-052)
type:: docs
state:: collected
source:: https://github.com/squadrun/llm-asr-experiments/blob/feat/b061-specdec/planning/BATCH_LLM_ASR_TASKS.md
ingested:: [[2026-12-14]]
note:: Two RL stages (GRPO) on an LLM-ASR model in the same repo, found 14 Dec 2026: what the reward taught, what the dev sets missed, and a training-data contamination check.
domain:: [[ML/Voice]]
topic:: [[RLHF]]
complexity:: advanced
size:: medium
concepts:: [[GRPO]], [[Reward Design]], [[Reward Hacking]], [[Contextual Biasing]], [[Data Contamination]]
prerequisites:: [[RLHF]], [[Reinforcement Learning Basics]], [[ASR]]

## Summary
Two reinforcement-learning stages (GRPO) on an LLM-ASR model in the same private repo, aimed at recall of domain terms and fewer inserted words. The first added a little recall and did nothing for insertions. The second, with a reward assembled from published ASR-RL work, failed: the model learned to output nothing for windows that were mostly silence, which also dropped short real replies. Both entries are written up as plan, run, result and cause.

## Key Takeaways
- A reward that looks right on the training rows can teach a shortcut: an empty-reference rule plus many empty-label rows taught 'mostly silent, output nothing', so deletions rose far more than insertions fell
- Dev sets must look like production inputs: short dense clips hid a failure that long, mostly silent call windows exposed. The fix is to add that shape as a rollback guard
- Pre-register the plan: trigger conditions, branch rules and rollback limits were written before the run, so stopping was a rule, not a judgement call
- Check what is actually in the training data: a path-based filter missed a whole category of synthetic audio, which inflated the in-domain dev numbers
- Mine prompts where the policy's own rollouts disagree (keep rows with a wide reward spread); prompts every rollout gets equally right or wrong give GRPO no signal

## Checklist
- [ ] Read B-051: plan, reward v1, results, conclusion
- [ ] Read B-052: reward v2, prompt mining, why it failed

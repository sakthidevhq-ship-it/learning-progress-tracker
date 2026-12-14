title:: LLM-ASR research log: decisions, failures and a frozen eval set (llm-asr-experiments)
type:: docs
state:: collected
source:: https://github.com/squadrun/llm-asr-experiments
ingested:: [[2026-12-14]]
note:: Private SquadStack LLM-ASR research repo, found 14 Dec 2026. Its planning log is a model for running experiments: question-first entries, locked decisions that only a new experiment can overturn, failed runs kept. Worth copying into how InferencePad keeps STATUS/PLAN/LOG.
domain:: [[ML/Voice]]
topic:: [[ASR]]
complexity:: intermediate
size:: deep-dive
concepts:: [[LLM-ASR]], [[Speech Encoder]], [[Projector]], [[LoRA]], [[Experiment Tracking]], [[Checkpoint Selection]], [[Synthetic Data]], [[Voice Activity Detection]]
prerequisites:: [[ASR]], [[LLM Basics]], [[Transformer Architecture]]

## Summary
Seven months of LLM-based batch speech recognition experiments at SquadStack (private repo): a speech encoder, a small projector into an LLM's embedding space, then LoRA and encoder unfreezing. The planning folder is the valuable part: one log where every experiment reads question, setup, results, conclusion; a decision log of locked findings; a leaderboard on one frozen eval set; and a CLAUDE.md that tells Claude what is out of scope and to flag scope changes.

## Key Takeaways
- Keep floating recommendations apart from locked decisions. A locked decision changes only with a new experiment, and when one is overturned the update is appended with a date instead of rewriting the original
- Measure everything on one frozen eval set with one scoring harness: changing only the scorer moved results by a visible amount
- Match inference to training: cutting long calls into segments of the training clip length (15 s or less) and tuning VAD gave large gains with no retraining, and anti-repetition decode settings were load-bearing
- Too much synthetic (TTS) speech in the training mix stopped the model converging on real telephony audio; the log caps it at about 10%
- Pick checkpoints on the out-of-domain eval, not validation loss: the two diverged late in training
- A ceiling was declared before one knob (LoRA rank) was fully swept, and the next run beat it. Keep the plain-encoder baseline on the leaderboard: it can still beat the LLM stack
- Silent bugs show up as absurd numbers: right-padded inputs to batched generation produced runaway outputs and a WER above 700%

## Checklist
- [ ] Read the Decision Log (D-001 to D-016)
- [ ] Read LEADERBOARD.md and the notes under it
- [ ] Read CLAUDE.md as an example of scoping an R&D repo for Claude
- [ ] Compare with InferencePad STATUS/PLAN/LOG: add a locked-decisions list?

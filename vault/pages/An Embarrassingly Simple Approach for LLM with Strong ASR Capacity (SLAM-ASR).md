title:: An Embarrassingly Simple Approach for LLM with Strong ASR Capacity (SLAM-ASR)
type:: paper
state:: collected
source:: https://arxiv.org/abs/2402.08846
ingested:: [[2026-12-14]]
note:: SLAM-ASR: frozen speech encoder + small projector + LLM. The base recipe behind SquadStack's LLM-ASR repo; read it before the repo's decision log.
domain:: [[ML/Voice]]
topic:: [[ASR]]
complexity:: intermediate
size:: medium
concepts:: [[LLM-ASR]], [[Speech Encoder]], [[Projector]], [[LoRA]]
prerequisites:: [[ASR]], [[LLM Basics]], [[Transformer Architecture]]

## Summary
Ma et al., 2024. A frozen speech encoder, a small trainable linear projector that downsamples encoder frames and maps them into the LLM's embedding space, and a frozen LLM that writes the transcript; only the projector is trained. This minimal recipe gave strong LibriSpeech results. It is the starting recipe of SquadStack's LLM-ASR experiments.

## Key Takeaways
- The trainable part can be tiny; most of the result comes from which encoder and which LLM are paired
- Encoder frames are downsampled before entering the LLM to keep the sequence short
- Priors from the paper need re-checking on your own data: in SquadStack's telephony experiments a self-supervised encoder paired worse with the LLM than a supervised one

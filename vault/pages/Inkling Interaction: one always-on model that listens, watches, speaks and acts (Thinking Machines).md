title:: Inkling Interaction: one always-on model that listens, watches, speaks and acts (Thinking Machines)
type:: article
state:: collected
source:: https://thinkingmachines.ai/news/inkling-interaction/
ingested:: [[2026-12-21]]
note:: Shared in the in-app agent demo thread: one always-on model that listens, watches, speaks and calls tools, with a backend for hard tasks
domain:: [[ML/Agents]]
topic:: [[Agentic Systems]]
complexity:: intermediate
size:: medium
concepts:: [[Full-Duplex Interaction Models]], [[Talker and Worker Split]], [[Tool Use]], [[Agent Architecture]], [[Screen Guidance Agents]]
prerequisites:: [[LLM Basics]], [[Tool Use]], [[Voice Agent Pipelines]]

## Summary
Thinking Machines' 17 Dec 2026 launch of Inkling Interaction: a single always-on model that listens, watches a shared screen at about 1 frame a second, speaks and calls tools at the same time, paired with a slower reasoning backend for the hardest tasks. It reports first audio in about 0.55 s and demos guiding a user through settings by watching their screen. Access is a US-only playground and a design-partner API waitlist.

## Key Takeaways
- The fast front model calls tools itself and forks a branch to act while it keeps speaking; only the hardest work goes to the backend reasoning model
- It started as a plain fast-model plus background-reasoner split and moved away from it, so the front model now does most tool work
- On a multi-step banking benchmark it scores 12.4 alone and 34.0 with the backend: long dependent chains still need a reasoning model behind
- Its own limits (misreading on-screen text, missing what happens between 1 fps frames) are why structured context from the app beats video alone for in-app agents
- No word on Hindi or Hinglish, pricing or data residency

## Learnings
- 2026-12-21 · Inkling started as a fast interaction model with a background reasoning model, then moved away from a plain split: the front model now calls tools itself and forks a branch to act while it keeps speaking, handing only the hardest work to the backend (multi-step banking: 12.4 alone, 34.0 with the backend). Our talker can only hand off. Its weak spots, misreading on-screen text and missing what happens between 1 fps frames, are why structured context from the app's SDK beats watching the screen, and why a fixed SDK contract would let us swap in a model like this later.
- 2026-12-23 · Structured screen state matters more than a better model for screen agents: in a NeurIPS 2026 web-agent study, swapping element IDs for pixel coordinates cost 15-28 points, while dropping the whole accessibility tree cost only 4-8, and with poor grounding models falsely claimed success 12-81% of the time. Native live models still see the screen thinly: Gemini 4 Live takes at most 1 frame a second with 2-minute default audio+video sessions, GPT-Live-1.2 (18 Dec) warns it misreads small text, and none I found has a strong model served from India. So use screenshots as a second check, and put a native voice model in front of our agent only where hosting allows (US Closer).

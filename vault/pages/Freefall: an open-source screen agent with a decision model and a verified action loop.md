title:: Freefall: an open-source screen agent with a decision model and a verified action loop
type:: docs
state:: collected
source:: https://github.com/walidboulanouar/freefall
ingested:: [[2026-12-21]]
note:: Reference for the in-app agent's action loop and decision model; read its BENCHMARKS.md while comparing talker/worker vs one model
domain:: [[ML/Agents]]
topic:: [[Agentic Systems]]
complexity:: intermediate
size:: medium
concepts:: [[Decision Models]], [[Agent Action Loop]], [[Agent Safety Gates]], [[Tool Use]], [[Agent Architecture]]
prerequisites:: [[LLM Basics]], [[Tool Use]], [[Agent Architecture]]

## Summary
An open-source agent that drives a computer screen: a thin client talks to a separate brain process over one WebSocket with a typed message format. A cheap planner writes actions, a small decision model answers bounded yes/no questions alongside it, and every action goes through a see, decide, act, confirm loop with a safety gate written in code. Its BENCHMARKS.md ranks planner models on ten fixture tasks and times its own harness.

## Key Takeaways
- A small decision model answers typed judgments (is this speech for me, is the step done, is this risky, do I need a new plan): five answers in 736 ms against 2.6 s to first text from an ordinary model call
- The loop re-checks the target before acting, waits up to 1.5 s for the screen to change, counts done only when the decision model agrees, and stops after 6 turns or 120 s
- Safety is in code, not the model: any press on Pay, Submit or Send needs the user's confirmation, because the model's risk score varies between calls
- Simple commands (scroll, go back) skip the model and match rules in about a millisecond; commands stream out line by line and run while the model writes the next
- Its benchmarks do not compare one model with two; it serves one user locally and says nothing about running at scale

## Learnings
- 2026-12-21 · Benching designs for the in-app agent on Nivesh (Hinglish scenarios, text only): a talker plus worker split ran in series and rebuilt its prompts every step, so it was slower and about twice the cost per message (prompt-cache hits fell from 93% to 52%) with no gain in correct end states. What worked better is one speaking model with a small decision model (Jev) beside it, like Freefall's: code speaks an instant acknowledgement on the decision model's score, taking first words from 1.3-4.8 s to about 0.8 s on Terra, Gemma and Flash Lite for about $0.00001 a message, without changing task time. The single model still lost on a long task with one failed step (0 of 14, partly the 8-tool-call limit) and on a question asked mid-task (6-9 s vs about 3 s), which is where a background worker helps.

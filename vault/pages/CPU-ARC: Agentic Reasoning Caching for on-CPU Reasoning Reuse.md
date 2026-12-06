title:: CPU-ARC: Agentic Reasoning Caching for on-CPU Reasoning Reuse
type:: paper
state:: collected
source:: https://arxiv.org/abs/2611.09891
ingested:: [[2026-11-22]]
note:: NVIDIA: once an LLM has reasoned through a problem, run the solution as CPU code for rephrased/re-numbered versions, 16x-291x cheaper (via Rohan Paul on X: https://x.com/rohanpaul_ai/status/2124177125247013266). InferencePad link: on gpt-oss-20b the hidden reasoning is most of the reply (71/71 tokens for 'What is your name', 2,068 tokens ~24 min under the 4 GB cap), so skipping re-reasoning on repeat questions is a bigger lever than per-token speedups.
domain:: [[ML/Infrastructure]]
topic:: [[Inference Optimization]]
complexity:: intermediate
size:: medium
concepts:: [[Reasoning Caching]], [[Program Synthesis]], [[Inference Cost]]
prerequisites:: [[LLM Basics]], [[Agent Architecture]]

## Summary
LLMs keep solving the same kinds of problems from scratch because solving a task and executing its solution happen in the same model call. CPU-ARC (Belcak, Heinrich, Muralidharan, Diao, Molchanov; arXiv 2611.09891, Nov 2026) builds agentic reasoning caches (ARCs): CPU-executable artefacts made from an LLM's reasoning trace, so a task solved once can be applied to new instances with little LLM involvement. The authors report ARCs on par with frontier LLMs on difficult maths and science tasks, robust to input perturbations, explainable, continually trainable, and 16-291x cheaper to invoke than the source model.

## Key Takeaways
- Finding a solution needs the model; applying a solution already found is plain computation that can run on a CPU
- An ARC is built from the reasoning trace of a solved task and reused on new instances of the same task
- Reported 16-291x cheaper per invocation than the source model, with on-par results on difficult maths and science tasks

## Learnings
- 2026-11-22 · CPU-ARC (NVIDIA): solve a question once with a big model, have a second model turn that reasoning into a Python program with tests, and when a reworded or re-numbered version comes back, run the program on the CPU instead of calling an LLM (16x–291x cheaper). It separates finding a solution, which needs the model, from applying it, which is plain computation.

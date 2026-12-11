title:: Async Python internals: the event loop
type:: article
state:: picked
ingested:: [[2026-10-03]]
domain:: [[Programming/Python]]
topic:: [[Concurrency]]
complexity:: intermediate
size:: medium
concepts:: [[Python]], [[Concurrency Basics]]
prerequisites:: [[Python]]
picked:: [[2026-10-03]]
planned:: 2026-10

## Summary
How asyncio works underneath: coroutines as generators, the event loop's ready queue and selector, futures and tasks, and how await hands control back to the loop.

## Checklist
- [ ] Write a generator-based round-robin scheduler (no asyncio)
- [ ] Add sleep() and non-blocking sockets with selectors; serve many echo clients
- [ ] Implement a minimal Future with __await__ and done callbacks
- [ ] Trace one iteration of asyncio's BaseEventLoop._run_once
- [ ] Block the loop with a sync call, measure loop lag, fix with asyncio.to_thread
- [ ] Benchmark the echo server: asyncio vs uvloop

## Learnings
- 2026-11-29 · A synchronous HTTP call inside an async def freezes the whole worker's event loop: the pincode extractor called get_openrouter_json_response_sync (2 s timeout, then a blocking Gemini fallback) without asyncio.to_thread, so every live call in that worker went silent ~3.5 s, twice because the extractor retries. The signature: every call in one process logs 'SLEEP TOO LONG' at the same instant while other worker processes on the host keep running, which rules out a host-level fault.
- 2026-11-30 · Correlation with load misled us: the 3.5-5 s stalls clustered on the busiest dedicated hosts, but they were the same blocking pincode call, since busy hosts simply ran more pincode campaigns. Adding hosts wouldn't have fixed it; only moving the call off the event loop does.
- 2026-12-01 · Once the pincode call moved off the event loop (#7677), the caller giving the pincode saw no change (their transcript still waits for extraction); the gain went to everyone else on that worker. Stalls dropped from 3-4 s spikes to a few 1.1-1.3 s ones. Lesson for reading the result: the Grafana panel was in IST and the deploy time in UTC, so most of the chart predated the fix.
- 2026-12-11 · The remaining stalls had the same shape as the pincode one: a new worker's first Scylla connect ran on the event loop, normally ~30 ms, but ~1.5% hung the full 2 s timeout during deploys, silencing every call on that worker (59% of the week's 845 stalled calls). The fix hands the connect to a thread; concurrent writes wait on the same single in-flight connect instead of starting another, a failure falls back to Redis, and for 30 s after a failure writes skip Scylla without waiting.

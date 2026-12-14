title:: Measure the ThinkPad's real memory bandwidth (InferencePad)
type:: practice
state:: collected
ingested:: [[2026-12-14]]
note:: Answers an open question in InferencePad's STATUS.md: is in-RAM speed at the hardware limit? The 26 GB/s there is calculated from tok/s, not measured. Method from Prasanna T's GEMV write-up.
domain:: [[ML/Infrastructure]]
topic:: [[Inference Optimization]]
complexity:: intermediate
size:: quick-read
concepts:: [[Memory-Bound Decoding]], [[GEMV]], [[Memory Hierarchy]], [[Mixture of Experts]]
prerequisites:: [[GEMV]]

## Summary
InferencePad's STATUS.md puts RAM bandwidth at about 26 GB/s, calculated from 11.2 tok/s x 2.3 GB per token rather than measured, and lists 'is in-RAM speed at the hardware limit?' as open (llama.cpp may leave 10-25% on the table). Measure it the way Prasanna T's GEMV write-up does: a matrix-vector product far bigger than the cache, reported as a share of the theoretical peak. Part of the MoE Expert Offloading Bench project.

## Key Takeaways
- Batch-1 decode reads every active weight once per token, so tokens/s can't beat bandwidth divided by bytes per token; that is how the 26 GB/s was derived
- The test matrix must dwarf the last-level cache (8 MB L3 on the Ryzen 5 4600U), or the figure comes out inflated like the GEMV post's 270%-of-peak run
- Measured well above 26 GB/s: llama.cpp leaves speed on the table in RAM. Close to 26: in-RAM speed is at the limit and only fewer bytes per token help
- Run it in the focus box (2 cores, 4 threads) and with 6 threads on 6 cores, to match the 10 Dec thread comparison

## Checklist
- [ ] Read the GEMV write-up: the cache trap and reporting percent of peak
- [ ] Find the RAM setup (sudo dmidecode -t memory: speed, one or two channels) and work out the theoretical peak
- [ ] Time a matrix-vector product of about 1 GB (far over the 8 MB L3) in the focus box with 4 threads, then 6 threads on 6 cores
- [ ] Compare with the calculated 26 GB/s: well above means llama.cpp leaves speed on the table, close means in-RAM speed is at the limit
- [ ] Put the measured figure in STATUS.md's machine constants (B)

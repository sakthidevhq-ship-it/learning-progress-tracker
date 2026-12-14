title:: CUDA GEMV: What We Tried, What Worked, and What Did Not (Prasanna T)
type:: article
state:: collected
source:: https://github.com/Prasannajaga/inference-book/blob/main/kernels/GEMV/gemv.md
ingested:: [[2026-12-14]]
note:: Decode at batch 1 is a matrix-vector product: the weights stream from memory once per token, so memory bandwidth sets the speed limit. Shows how to measure bandwidth honestly (beat the cache, report percent of peak). Method for InferencePad's open question: is the calculated 26 GB/s the real limit?
domain:: [[ML/Infrastructure]]
topic:: [[GPU Kernels]]
complexity:: intermediate
size:: medium
concepts:: [[GEMV]], [[GPU Memory Bandwidth]], [[Memory-Bound Decoding]], [[GPU Memory Hierarchy]], [[Memory Coalescing]], [[Kernel Fusion]]
prerequisites:: [[Linear Algebra Basics]], [[GPU Memory Hierarchy]]

## Summary
Prasanna T writes seven matrix-vector kernels for an RTX 4050 laptop GPU (192 GB/s peak), from naive CUDA through warp-per-row and a shared-memory copy of the vector, and compares them with PyTorch and cuBLAS. GEMV is a memory problem: on a 20096 x 20096 matrix (808 MB in FP16) the best kernels reach 97% of peak bandwidth. They beat direct cuBLAS GEMV but only match PyTorch in FP16, so a custom GEMV changes nothing end to end; the write-up points kernel work at fusing element-wise layers instead.

## Key Takeaways
- Benchmark sizes must defeat the cache: a 1096 x 1096 matrix fits in the 24 MB L2 and 'measured' 270% of peak bandwidth
- Report achieved bandwidth as a share of the hardware peak; above 90% the kernel is done
- Loading the whole vector into shared memory once (v3) beat tiling it with a barrier per tile (v2) in FP16; in FP32 the vector no longer fits in 48 KiB and occupancy halves
- Direct cuBLAS treats GEMV as a narrow GEMM and was slower (5,210 vs 4,334 us in FP16)
- Weight reads are 99.9% of the time. The same arithmetic gives batch-1 decode its ceiling: bandwidth divided by bytes read per token

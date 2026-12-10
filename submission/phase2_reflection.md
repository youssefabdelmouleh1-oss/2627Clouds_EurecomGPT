# Phase 2 — Reflection: where does parallelism stop helping?

Copy this file to `submission/phase2_reflection.md`, fill in every answer slot, and commit it:

```bash
cp phase-2-tiny-gpt/reflection_template.md submission/phase2_reflection.md
```

**How to fill it in.** Each answer sits between a pair of `<!--answer:...-->` markers. Replace
the `TODO` line with your answer — **leave the markers themselves untouched**, they are how the
grader finds your answers. Anything you write outside the markers is ignored, so add extra
prose, tables or your threading plot freely.

Numbers in section 1 must **match `submission/phase2_report.json`** — copy them across, do not
retype from memory; they are checked against it.

---

## 1. Your measurements

| | Value |
|---|---|
| Naive attention, ms (`attention.naive_ms`) | <!--answer:attn_naive_ms-->445.725<!--/answer--> |
| Vectorized attention, ms (`attention.vectorized_ms`) | <!--answer:attn_vectorized_ms-->12.025<!--/answer--> |
| CPU training, ms for 100 steps (`devices.cpu_ms`) | <!--answer:cpu_ms-->432431.3<!--/answer--> |
| GPU training, ms for 100 steps (`devices.gpu_ms`) | <!--answer:gpu_ms-->12758.8<!--/answer--> |
| Final training loss (`training.final_loss`) | <!--answer:final_loss-->1.4715<!--/answer--> |

**The thread sweep.** Give your four timings from `threads` — 1, 2, 4 and 8 threads — and say
which count was fastest. (verbatim: the numbers, in order)

<!--answer:thread_sweep-->
1 thread: 2515.397 ms, 2 threads: 1904.253 ms, 4 threads: 2455.117 ms, 8 threads: 2457.51 ms per step. Fastest: 2 threads.
<!--/answer-->

---

## 2. Intra-node parallelism, three ways

**Why vectorizing wins.** Both attention implementations do the same arithmetic and produce the
same result (the unit test checks that). Explain where the naive version's time actually goes,
and what the vectorized one does differently — in terms of the machine, not the Python.
(~70 words)

<!--answer:vectorization_why-->
The naive version runs two Python double loops over the 256x256 query/key pairs, about 131,000 interpreted iterations, each calling np.dot on a 64-element vector or adding one row. Almost all of its 445.725 ms goes to the interpreter (bytecode dispatch, temporary arrays, call overhead), not to arithmetic. The vectorized version does the same maths as two matrix multiplications in NumPy's compiled BLAS, which streams the data through cache and uses SIMD (show_config found X86_V3/V4, i.e. AVX2 and AVX-512) to do many multiply-adds per instruction: 12.025 ms, 37.07x faster.
<!--/answer-->

**Where the thread curve flattens, and why.** Using your sweep: more threads stopped helping —
or started hurting — at some point. Say where, and give the reason. Your Colab runtime's vCPU
count is part of the answer; so is what the threads have to coordinate on. (~80 words)

<!--answer:threading_plateau-->
Going from 1 to 2 threads cut a step from 2515.397 to 1904.253 ms (about 1.3x), but 4 and 8 threads were back at about 2455 ms, slower than 2. My Colab runtime has 2 vCPUs, most likely two hyper-threads of one physical core, so past 2 threads there is no extra hardware: the threads time-share the same core and get context-switched. Each operation is also split up and joined again at a barrier, so threads wait on each other and compete for the same caches. Even 1 to 2 is only 1.3x because two hyper-threads share one core's execution units.
<!--/answer-->

**What made the GPU faster.** The model, the data and the step count were identical; only the
device changed. Say what about a transformer training step suits a GPU, and name one workload
that would *not* see this speed-up. (~70 words)

<!--answer:gpu_why-->
A training step is mostly large dense matrix multiplications (QKV and output projections, attention scores, the MLP) over a batch of 32 sequences of 256 tokens: the same multiply-add repeated millions of times with no dependency between them. The T4 runs those on thousands of CUDA cores with much more memory bandwidth than the CPU, so 100 steps took 12758.8 ms instead of 432431.3 ms (33.9x). Something that would not benefit: generating text one token at a time with batch size 1, or tokenising the corpus, small sequential steps where kernel launches and CPU-GPU copies dominate.
<!--/answer-->

---

## 3. The question

**Where does parallelism stop helping, and why?** Pull the three experiments together. Your
answer should distinguish the *kinds* of limit you met — work that cannot be divided, hardware
you do not have, coordination that costs more than it saves, data that has to move — and say
which one bound each experiment. One concrete number from section 1 per claim. (~150 words)

<!--answer:parallelism_limit-->
Each experiment hit a different wall. Vectorization removed overhead rather than adding workers: 445.725 to 12.025 ms (37.07x) by replacing about 131,000 interpreted iterations with two SIMD BLAS calls; past that, what is left is the arithmetic and memory traffic itself. Threads hit hardware I do not have: Colab gives 2 vCPUs, so the best was 2 threads at 1904.253 ms, and 4 or 8 threads (about 2458 ms) only added coordination (splitting work, joining at a barrier, context switches) that cost more than it saved. The GPU hit data movement and serial work: 33.9x (12758.8 vs 432431.3 ms, and that CPU run used 1 thread, so about 26x against my best 2-thread time). Each step still samples the batch on the CPU, copies it to the GPU and launches many small kernels for a 4,935,680-parameter model too small to keep the T4 busy. That serial part is Amdahl's limit.
<!--/answer-->

**What you would measure next.** One experiment this phase did not run that would sharpen the
answer, and what result would change your mind. (~50 words)

<!--answer:next_experiment-->
Sweep the GPU batch size (32, 64, 128, 256) and record ms per sequence. If the time per sequence keeps falling, the T4 was under-used and launch/copy overhead set my 33.9x; if it flattens straight away, the step was compute-bound. I would also rerun the thread sweep on an 8-vCPU machine: if 8 threads then win, the 2-thread plateau was purely hardware.
<!--/answer-->

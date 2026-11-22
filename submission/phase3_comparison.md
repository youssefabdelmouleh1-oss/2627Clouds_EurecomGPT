# Phase 3 — Comparison Writeup

Copy this file to `submission/phase3_comparison.md`, fill in every answer slot, and commit it:

```bash
cp phase-3-mapreduce-spark/comparison_template.md submission/phase3_comparison.md
```

**How to fill it in.** Each answer sits between a pair of `<!--answer:...-->` markers. Replace
the `TODO` line with your answer — **leave the markers themselves untouched**, they are how the
grader finds your answers. Anything you write outside the markers is ignored, so add extra
prose, tables or images freely.

Numbers in section 1 must **match `submission/phase3_report.json`** — copy them across, do not
retype from memory; they are checked against it.

---

## 1. Facts from your runs

Numbers only (e.g. `12`, `20.3`, `0.041`).

| | Value |
|---|---|
| Map tasks in the cloud job (`mapreduce.num_splits`) | <!--answer:num_map_tasks-->12<!--/answer--> |
| Reduce tasks in the cloud job (`mapreduce.num_reducers`) | <!--answer:num_reduce_tasks-->4<!--/answer--> |
| Cloud MapReduce wall time, seconds (`mapreduce.cloud_elapsed_s`) | <!--answer:cloud_elapsed_s-->26.5<!--/answer--> |
| Local single-process wall time, seconds (`mapreduce.local_elapsed_s`) | <!--answer:local_elapsed_s-->0.015<!--/answer--> |
| Spark wall time for the `collect`, seconds (`tfidf.spark_elapsed_s`) | <!--answer:spark_elapsed_s-->9.0<!--/answer--> |
| Number of **stages** in the Spark job (read off notebook 2b / 3a) | <!--answer:num_stages-->4<!--/answer--> |
| Task **retries** you counted in your `--chaos` run (0 if none happened) | <!--answer:chaos_retries-->9<!--/answer--> |

**Explain the timings.** The three wall times above cover the same 60 documents, but not the
same job: the single-process run and the cloud MapReduce are *the same word count*; Spark's
time is for *TF-IDF*, which is more work (two `reduceByKey`s and a `join`). Rank the three and
explain what each is spending its time on. Say which comparison is like-for-like, and what the
Spark number — a heavier job, on one machine — tells you about where the cloud job's time goes.
(~80 words)

<!--answer:timing_explanation-->
Fastest to slowest: local 0.015 s, Spark 9.0 s, cloud MapReduce 26.5 s. Local vs cloud is the like-for-like pair: the same word count on the same 60 documents, yet the cloud job is about 1,800x slower. Its time goes to 16 function invocations (many of them cold starts), about 50 Cloud Storage writes and 60 reads for the shuffle and outputs, and Workflows scheduling, not to counting. Spark does more work (two reduceByKeys and a join) on one machine in a third of the time, so the cloud job's cost is coordination and I/O, which a 60-document corpus is far too small to amortise.
<!--/answer-->

**What the counts tell you.** From your stage count: how many shuffles did the Spark job have,
and which operations in `spark_tfidf.py` caused them? From your retry count: roughly what
fraction of the 16 task attempts was retried, and is that what `--chaos 0.3` should produce?
(~50 words)

<!--answer:counts_interpretation-->
4 stages means 3 shuffles: the reduceByKey in term_freq, the reduceByKey in doc_freq, and the join in build_tfidf_rdd (in 3a, each stage reads what the previous one wrote; stage 2 reads 74.7 KB = 51.0 KB of TF + 23.7 KB of DF). I counted 9 retries for 16 tasks, so 9 of 25 attempts (36%) failed, close to the 30% per-attempt failure rate that --chaos 0.3 sets (about 7 retries expected). With so few attempts, that is normal randomness.
<!--/answer-->

---

## 2. Spark: transformations, actions, lineage

**Transformations vs actions.** Go through `spark_tfidf.py` and the notebook's Spark cells.
Name each RDD operation and say whether it is a transformation or an action. What happened
when you ran `build_tfidf_rdd` — and what happened when you ran `collect`? (~60 words)

<!--answer:transformations_vs_actions-->
parallelize only creates the source RDD. Transformations: flatMap and reduceByKey in term_freq, map and reduceByKey in doc_freq, then map (re-key TF by term), join and map (to_row) in build_tfidf_rdd. The only action is collect. Calling build_tfidf_rdd returned instantly: it just recorded the lineage that toDebugString printed. Nothing ran until collect, which made Spark split the graph into 4 stages (12 tasks), run them and return the 5,975 rows to the driver in 9.0 s.
<!--/answer-->

**Lineage and recovery.** Using the lineage you printed in 2b and the timeline in 3a: if the
worker holding one output partition of the *first* `reduceByKey` died, what would Spark have
to recompute, and what could it reuse? Name the stage or shuffle boundary where the recovery
starts. (~50 words)

<!--answer:lineage_recovery-->
The first reduceByKey's output is ShuffledRDD[3], read by stages 1 and 2. If a worker holding one of its partitions died, Spark would recompute just that partition: it reruns that reduce-side task, re-fetching the TF shuffle files from stage 0, and reruns only the stage-0 map tasks whose shuffle files were on the dead worker. All other partitions and surviving shuffle files are reused. Recovery starts at the stage 0 to stage 1 shuffle boundary, not from scratch.
<!--/answer-->

---

## 3. Your cloud MapReduce, mapped onto Hadoop

Name the GCP service or file that played each role (one line each):

- **JobTracker** (schedules tasks, waits for the map phase, retries failures):
  <!--answer:role_jobtracker-->Cloud Workflows: the mr-wordcount workflow (workflow.yaml), which fans the tasks out, waits for the map phase and retries failures.<!--/answer-->
- **Workers** (run your map and reduce code):
  <!--answer:role_workers-->The mr-worker Cloud Run function (main.py), invoked once per map or reduce task and running my map_wc / shuffle / reduce_wc as mr-runner.<!--/answer-->
- **HDFS** (holds inputs, shuffle files, outputs):
  <!--answer:role_hdfs-->Cloud Storage: the <project>-eurecomgpt bucket, holding <job>/input/, <job>/shuffle/ and <job>/output/.<!--/answer-->
- **Partitioner** (decides which reducer owns a key):
  <!--answer:role_partitioner-->partition() in mapreduce.py, zlib.crc32(word) % num_reducers, applied by every map task in main.py.<!--/answer-->

**The barrier.** There is no explicit "wait for all mappers" step in `workflow.yaml`. Where,
exactly, is the barrier between the map and reduce phases — which construct provides it?
(~30 words)

<!--answer:barrier_location-->
It is the map_phase step itself: a parallel step only completes when every branch of its for loop has finished, retries included, so the next step, reduce_phase, cannot start until the last map task returns.
<!--/answer-->

**Idempotence.** The workflow retries a task that failed. Why is that safe with the worker as
written, and what would go wrong if `run_map` *appended* its pairs to the shuffle file instead
of overwriting it? (~60 words)

<!--answer:idempotence-->
Each task's output depends only on its input, and the worker overwrites it: a map task rewrites the same shuffle/split-i/part-r.json files and a reduce task rewrites output/part-r.json, so running a task twice leaves exactly the same files and a retry is harmless. If run_map appended instead, a task that ran twice (a crash after writing, or a timeout while the first attempt was still running) would leave duplicate pairs, and the reducers would double-count those words.
<!--/answer-->

**The chaos run.** What did you see in the execution log and in Logs Explorer when you ran
with `--chaos 0.3`? Did the job still succeed, and was the final answer still identical to the
local reference? (~50 words)

<!--answer:chaos_observations-->
Logs Explorer, filtered on mr-worker and status 503, shows 9 requests answered with the simulated worker crash, each one retried by the workflow with back-off, so some branches in the execution needed more than one attempt. The job still SUCCEEDED, in 26.5 s (about the same as the clean run), and the answer was identical to the local reference: 2,221 words, matches_local = true.
<!--/answer-->

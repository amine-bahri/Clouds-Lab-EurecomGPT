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
| Cloud MapReduce wall time, seconds (`mapreduce.cloud_elapsed_s`) | <!--answer:cloud_elapsed_s-->51.1<!--/answer--> |
| Local single-process wall time, seconds (`mapreduce.local_elapsed_s`) | <!--answer:local_elapsed_s-->0.015<!--/answer--> |
| Spark wall time for the `collect`, seconds (`tfidf.spark_elapsed_s`) | <!--answer:spark_elapsed_s-->9.6<!--/answer--> |
| Number of **stages** in the Spark job (read off notebook 2b / 3a) | <!--answer:num_stages-->4<!--/answer--> |
| Task **retries** you counted in your `--chaos` run (0 if none happened) | <!--answer:chaos_retries-->10<!--/answer--> |

**Explain the timings.** The three wall times above cover the same 60 documents, but not the
same job: the single-process run and the cloud MapReduce are *the same word count*; Spark's
time is for *TF-IDF*, which is more work (two `reduceByKey`s and a `join`). Rank the three and
explain what each is spending its time on. Say which comparison is like-for-like, and what the
Spark number — a heavier job, on one machine — tells you about where the cloud job's time goes.
(~80 words)

<!--answer:timing_explanation-->
From fastest to slowest: local 0.015 s, Spark 9.6 s, cloud MapReduce 51.1 s. Local and cloud run the same word count, so that is the fair comparison, and the cloud is about 3,400x slower. Its time goes into overhead, not counting: starting up to 12 worker instances, about 110 Cloud Storage reads and writes, the Workflows calls, and waiting before each retry. Spark does more work (TF-IDF) on one machine and is still about 5x faster than the cloud job.
<!--/answer-->

**What the counts tell you.** From your stage count: how many shuffles did the Spark job have,
and which operations in `spark_tfidf.py` caused them? From your retry count: roughly what
fraction of the 16 task attempts was retried, and is that what `--chaos 0.3` should produce?
(~50 words)

<!--answer:counts_interpretation-->
4 stages means 3 shuffles, caused by the reduceByKey in term_freq, the reduceByKey in doc_freq and the join in build_tfidf_rdd. With 10 retries for 16 tasks there were 26 attempts, so about 38% failed. That is a bit more than the 30% I asked for with --chaos 0.3 (about 7 retries expected), which is normal for so few tasks.
<!--/answer-->

---

## 2. Spark: transformations, actions, lineage

**Transformations vs actions.** Go through `spark_tfidf.py` and the notebook's Spark cells.
Name each RDD operation and say whether it is a transformation or an action. What happened
when you ran `build_tfidf_rdd` — and what happened when you ran `collect`? (~60 words)

<!--answer:transformations_vs_actions-->
parallelize only creates the RDD. The transformations are flatMap and reduceByKey in term_freq, map and reduceByKey in doc_freq, and map, join and map in build_tfidf_rdd. The only action is collect. build_tfidf_rdd returned straight away because it only recorded the steps (the lineage that toDebugString printed). collect is what actually ran the job: 4 stages, 12 tasks, 5975 rows back to the driver.
<!--/answer-->

**Lineage and recovery.** Using the lineage you printed in 2b and the timeline in 3a: if the
worker holding one output partition of the *first* `reduceByKey` died, what would Spark have
to recompute, and what could it reuse? Name the stage or shuffle boundary where the recovery
starts. (~50 words)

<!--answer:lineage_recovery-->
The output of the first reduceByKey is built from the shuffle files written by stage 0. If the worker holding one of its partitions died, Spark would only rerun the task for that partition, reading the stage 0 shuffle files again, as long as they still exist. It would not redo parallelize and flatMap. Recovery starts at the first shuffle boundary (ShuffledRDD[3]).
<!--/answer-->

---

## 3. Your cloud MapReduce, mapped onto Hadoop

Name the GCP service or file that played each role (one line each):

- **JobTracker** (schedules tasks, waits for the map phase, retries failures):
  <!--answer:role_jobtracker-->Cloud Workflows, the mr-wordcount workflow (workflow.yaml)<!--/answer-->
- **Workers** (run your map and reduce code):
  <!--answer:role_workers-->The mr-worker Cloud Run function (main.py), one call per map or reduce task<!--/answer-->
- **HDFS** (holds inputs, shuffle files, outputs):
  <!--answer:role_hdfs-->The Cloud Storage bucket eurecomgpt-512717-eurecomgpt (input, shuffle and output files of each job)<!--/answer-->
- **Partitioner** (decides which reducer owns a key):
  <!--answer:role_partitioner-->partition() in mapreduce.py: crc32(word) % 4<!--/answer-->

**The barrier.** There is no explicit "wait for all mappers" step in `workflow.yaml`. Where,
exactly, is the barrier between the map and reduce phases — which construct provides it?
(~30 words)

<!--answer:barrier_location-->
It is the map_phase parallel step itself. A parallel step only ends when all its branches have ended, retries included, so reduce_phase cannot start until the last map task is done.
<!--/answer-->

**Idempotence.** The workflow retries a task that failed. Why is that safe with the worker as
written, and what would go wrong if `run_map` *appended* its pairs to the shuffle file instead
of overwriting it? (~60 words)

<!--answer:idempotence-->
A map task always reads the same split and writes the same 4 shuffle files with the same content, replacing the old ones. So a retry just writes the same files again, even if the failed attempt stopped halfway. My run shows it: the map tasks produced 7,730 pairs and the reducers received exactly 7,730, even with 10 retries. If run_map appended instead, a retried task would add its pairs twice and the counts would be too high.
<!--/answer-->

**The chaos run.** What did you see in the execution log and in Logs Explorer when you ran
with `--chaos 0.3`? Did the job still succeed, and was the final answer still identical to the
local reference? (~50 words)

<!--answer:chaos_observations-->
In the Steps view of the execution, 7 call_map and 3 call_reduce attempts are marked Failed, each followed by a retry, so 10 retries. Logs Explorer shows the same 10 requests with status 503 to mr-worker, and none before the chaos run. The job still succeeded, in 51.1 s instead of 38.7 s, and the result was identical to the local reference (2221 words). reduce_phase started at 12:00:03, the same second the slowest map task (split 1, which failed 3 times) finished.
<!--/answer-->

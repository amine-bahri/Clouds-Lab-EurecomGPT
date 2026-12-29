# Phase 6 — Capstone Post-mortem

Copy this file to `submission/phase6_postmortem.md`, fill in every answer slot, and commit it:

```bash
cp phase-6-capstone/postmortem_template.md submission/phase6_postmortem.md
```

**How to fill it in.** Each answer sits between a pair of `<!--answer:...-->` markers. Replace
the `TODO` line with your answer — **leave the markers themselves untouched**, they are how the
grader finds your answers. Anything you write outside the markers is ignored, so add extra
prose, tables or screenshots freely.

Numbers in section 1 must **match `submission/phase6_report.json`** — copy them across, do not
retype from memory; they are checked against it.

---

## 1. Facts from your runs

Numbers only.

| | Value |
|---|---|
| Resources Terraform created (`terraform.resource_count`) | <!--answer:tf_resource_count-->23<!--/answer--> |
| Load test: requests sent (`loadtest.requests`) | <!--answer:load_requests-->955<!--/answer--> |
| Load test: p50 latency, ms (`loadtest.latency_ms.p50`) | <!--answer:load_p50_ms-->160.5<!--/answer--> |
| Load test: p99 latency, ms (`loadtest.latency_ms.p99`) | <!--answer:load_p99_ms-->66323.0<!--/answer--> |
| Peak Cloud Run instances during the test (`loadtest.max_instances`) | <!--answer:load_max_instances-->3<!--/answer--> |
| Resources left in state after destroy (`destroyed.resources_remaining`) | <!--answer:tf_remaining-->TODO<!--/answer--> |

---

## 2. Infrastructure as code

**From zero, and back.** What did `terraform apply` create that you had built by hand across
Phases 4 and 5, and what did it *not* create (and why not)? After `terraform destroy`, what
still exists in your project, and why is that the right split? (~80 words)

<!--answer:iac_scope-->
Terraform created the Cloud Run service, its service account and permissions, the BigQuery table, the alert and the log export. It did not create the bucket, the Firestore database or the Docker image, because I want to keep them. They are still there after destroy. This is the right split because I can rebuild the stack with one command, but not lost data.
<!--/answer-->

**Something broke.** Every capstone hits at least one apply or destroy error — a missing API, a
permission the sink needed, a name already taken, an ordering problem. Describe one you hit,
what the error said, how you diagnosed it, and what the fix was. (~70 words)

<!--answer:what_broke-->
The first apply failed on Cloud Run with "Permission artifactregistry.repositories.downloadArtifacts denied". I listed the images and chat:v2 was there, so it was only a permission problem. I gave agent-operator read access to the image repository and the next apply worked.
<!--/answer-->

---

## 3. Elasticity, measured

**Explain the scale-out.** Using your numbers from section 1: why did Cloud Run reach the peak
instance count it did — which setting in `main.tf` decided that, and what would have happened
with Cloud Run's default concurrency of 80? Where does the p99 latency come from? (~90 words)

<!--answer:elasticity_explanation-->
One chat uses the whole CPU for about 13 seconds, so Cloud Run added instances until max_instance_count = 3. The concurrency of 5 also limits how many requests one instance takes. With the default of 80, more chats would probably share one instance and be slower. The p99 of 66 seconds comes from /chat, when several chats share the same CPU.
<!--/answer-->

**The log sink.** Paste the query you wrote yourself against the request-log table in BigQuery
— not the worked example from Task 6 — and one line of its result. (verbatim)

<!--answer:log_sink_query-->
```sql
SELECT
  IF(httpRequest.requestUrl LIKE '%/chat', 'chat', 'other') AS path,
  COUNT(*) AS requests,
  ROUND(AVG(httpRequest.latency), 2) AS avg_seconds
FROM `eurecomgpt-512717.eurecomgpt_logs.run_googleapis_com_requests`
WHERE httpRequest.status = 200
GROUP BY path
```

Result: `| chat  |       93 |       65.67 |`
<!--/answer-->

---

## 4. At 1,000× scale

**What breaks first.** If a thousand times more users arrived tomorrow, which component of the
stack you built — the Cloud Run service, Firestore, the BigQuery retrieval query, the model
download at startup, the single region — fails first, how would you know (which metric or alert),
and what is the first change you would make? (~100 words)

<!--answer:scale_1000x-->
Cloud Run would fail first. It has a maximum of 3 instances and one chat already uses a full CPU, so most users would get 429 errors. I would see them in the request count, but my alert would not warn me because it only watches 5xx. I would first raise max_instance_count and add an alert on 429.
<!--/answer-->

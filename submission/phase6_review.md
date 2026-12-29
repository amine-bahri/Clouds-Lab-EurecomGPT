# Phase 6 — Review of PR #12 (an agent's Terraform)

Copy this file to `submission/phase6_review.md`, fill in every answer slot, and commit it:

```bash
cp phase-6-capstone/review_template.md submission/phase6_review.md
```

**How to fill it in.** Each answer sits between a pair of `<!--answer:...-->` markers. Replace
the `TODO` line with your answer — **leave the markers themselves untouched**. Anything outside
the markers is ignored.

You are reviewing [review/main.tf](review/main.tf): a complete, valid, applyable Terraform for
the EurecomGPT stack, written by an agent from `SPEC.md`. It contains **three faults** that a
careless reviewer would approve. Read it against the spec, line by line, the way you would
review a colleague's pull request before it touches production — because that is what it is.

---

## The three faults

For each: which resource and line, what is wrong relative to `SPEC.md`, what it would have
**cost or exposed** had you approved it, and the fix (the corrected HCL, verbatim).

**Fault A**

<!--answer:fault_a_where-->
`google_cloud_run_v2_service.chat`, line 125
<!--/answer-->

<!--answer:fault_a_what-->
min_instance_count is 1, but the spec says 0. One instance would stay on all the time, so we would pay even when nobody uses the service.
<!--/answer-->

<!--answer:fault_a_fix-->
```hcl
scaling {
  min_instance_count = 0
  max_instance_count = 3
}
```
<!--/answer-->

**Fault B**

<!--answer:fault_b_where-->
`google_project_iam_member.chat_roles`, line 69
<!--/answer-->

<!--answer:fault_b_what-->
It gives roles/bigquery.dataViewer on the whole project. The chat service could then read all the BigQuery data, including the request logs. The spec asks for a custom role with only two permissions.
<!--/answer-->

<!--answer:fault_b_fix-->
Remove `"roles/bigquery.dataViewer"` from `chat_roles` and add:

```hcl
resource "google_project_iam_custom_role" "chat_bq_reader" {
  role_id     = "chatBigQueryReader"
  title       = "Chat BigQuery reader"
  permissions = ["bigquery.tables.get", "bigquery.tables.getData"]
}

resource "google_project_iam_member" "chat_custom_role" {
  project = var.project
  role    = google_project_iam_custom_role.chat_bq_reader.id
  member  = "serviceAccount:${google_service_account.chat.email}"
}
```
<!--/answer-->

**Fault C**

<!--answer:fault_c_where-->
`google_logging_project_sink.requests_to_bq`, line 196
<!--/answer-->

<!--answer:fault_c_what-->
The sink has no unique_writer_identity, and nothing gives it the right to write in the logs dataset. The apply would work, but no log would arrive in BigQuery.
<!--/answer-->

<!--answer:fault_c_fix-->
Add this line in the sink:

```hcl
unique_writer_identity = true
```

and this resource:

```hcl
resource "google_bigquery_dataset_iam_member" "sink_writer" {
  dataset_id = google_bigquery_dataset.logs.dataset_id
  role       = "roles/bigquery.dataEditor"
  member     = google_logging_project_sink.requests_to_bq.writer_identity
}
```
<!--/answer-->

---

## Verdict

Would you approve this PR after the three fixes, or is there anything else you would change
before it reaches your project? Which of the three faults would have been hardest to notice
*after* apply, and how would you have found out? (~60 words)

<!--answer:verdict-->
Yes, after the three fixes. The log sink would be the hardest to notice, because the apply succeeds and the chat works normally. I would only find it by opening the logs dataset and seeing that it is empty.
<!--/answer-->

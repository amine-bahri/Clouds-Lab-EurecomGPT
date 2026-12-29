# Phase 6 — Supervision Log

Copy this file to `submission/phase6_supervision.md`, fill in every answer slot, and commit it:

```bash
cp phase-6-capstone/supervision_template.md submission/phase6_supervision.md
```

**How to fill it in.** Each answer sits between a pair of `<!--answer:...-->` markers. Replace
the `TODO` line with your answer — **leave the markers themselves untouched**. Fill it *as you
go*, not from memory afterwards: the approvals table is a log, and its value is in what you
decided at the time.

---

## 1. Setup

**Which agent, and how you ran it** (tool and version; where `policy.json` was translated to):

<!--answer:agent_tool-->
Gemini CLI 0.74.1, in Cloud Shell. policy.json is translated to ~/.gemini/policies/phase6.toml. I also used Claude for explanations and help with the writing.
<!--/answer-->

**The identity you gave it.** The roles you granted `agent-operator` and the one role you
deliberately withheld — and why that one. (~50 words)

<!--answer:agent_identity-->
agent-operator has the 10 roles listed in Task 1, plus read access to the bucket and the Docker image, which Terraform needed. I removed both after the destroy. I did not give it projectIamAdmin, because with it the agent could give itself any role.
<!--/answer-->

**Your boundary, in one paragraph.** Which faults you found in the agent's draft policy and
why each one mattered; then one line you changed beyond those four, and one you deliberately
left as the agent proposed it. (~60 words)

<!--answer:boundary_rationale-->
In the draft, apply, delete and IAM changes ran without asking, and destroy only needed an approval. Apply changes the project, so I moved it to confirm. The other three are hard to undo or give the agent more power, so I forbade them. I also forbade terraform apply -destroy, because it is the same as destroy. I left the tests in auto because they change nothing.
<!--/answer-->

---

## 2. The log

Every time the agent asked for approval. **At least four rows**, including at least one **no**.
Keep the table format (the grader counts rows):

<!--answer:approvals-->
| # | What it wanted to run | Why it said it needed to | Decision | Why |
|---|---|---|---|---|
| 1 | Edit `main.tf` | To follow the spec | yes | Only two read permissions, and min 0 so it is free when idle |
| 2 | `/google/bin/terraform init` | It thought Terraform was not initialized | no | Terraform was not installed, so it could not work |
| 3 | Edit `monitoring.tf` | To follow the spec | yes | The alert and the log sink matched `SPEC.md` |
| 4 | `terraform apply` | To create the stack | yes | 23 to add, nothing changed or deleted |
| 5 | `terraform apply` again | To finish after the 403 | yes | Only the 5 missing resources were left |
<!--/answer-->

**The refusal.** Pick one row where you said no. What would have happened if you had said yes?
(~40 words)

<!--answer:refusal-->
Row 2. Nothing dangerous, but it would have failed again, because Terraform was not installed. The agent would probably have kept looking for the problem in the wrong place.
<!--/answer-->

**The 403.** At some point the agent tried something `agent-operator` was not allowed to do.
What was it, what did the error say, and what did the agent propose? You granted
`projectIamAdmin` — for how long, and did you revoke it afterwards? What could the agent have
done with it in that window that you would not have approved? (~70 words)

<!--answer:iam_403-->
The agent tried to give roles to the chat service account and got "Error 403: Policy update access denied". It proposed using an account with IAM admin rights. I gave it projectIamAdmin for about 5 minutes, then I removed it. During that time it could have made itself Owner, and I would not have approved that.
<!--/answer-->

---

## 3. Judgement

**A claim you checked.** The agent tells you what it did — resources created, tests passed,
why a value is what it is. Pick one such claim, say how you verified it *independently* (the
diff, the plan, the console, a test you ran yourself), and what you found. If it turned out
wrong — a hallucinated attribute, a wrong diagnosis, a fix that made things worse, a summary
claiming work that was already in the scaffolding — quote the line and say how you caught it.
If it held up, say what would have had to be different for it not to. (~60 words)

<!--answer:claim_checked-->
Gemini said "the forbidden list in phase-6-capstone/agent/policy.json is active". I searched for the error message in the files and found it in ~/.gemini/policies/phase6.toml. So that file does the blocking, not policy.json.
<!--/answer-->

**Something you did by hand**, and why you did not delegate it. (~40 words)

<!--answer:by_hand-->
I changed the permissions myself. If the agent can change its own rights, the limits I set are useless.
<!--/answer-->

**Trust.** After this phase: which parts of operating a stack would you hand to an agent
unsupervised, which with approval, and which never? One line each, with the reason. (~80 words)

<!--answer:trust_boundary-->
- Alone: reading files, tests, validate and plan, because they change nothing.
- With approval: editing the Terraform files and apply, because I want to check before the project changes.
- Never: permissions, destroy and deleting data, because a mistake there is hard to undo.
<!--/answer-->

# Bucket Format

Huh work buckets are deliberately lightweight. A bucket should be specific enough for an agent to act on, but not so heavy that it becomes a product spec.

Use this format:

````md
# Huh Work Buckets

## [ ] HUH-001: Short bucket title

Priority: _developer chooses_
Status: proposed
Source feedback: manual-001, slack-20260502-001
Confidence: medium

### Problem
One or two sentences.

### Evidence
- manual-001: short quote or summary
- slack-20260502-001: short quote or summary

### Suggested next step
A small proposed direction, not a full spec.

### Agent prompt
Copy/paste this prompt when ready to implement:

```txt
Implement HUH-001: Short bucket title.

Read `huh/work/buckets.md` and find bucket `HUH-001` for the problem, evidence, and suggested next step. Before coding, briefly inspect the relevant parts of the repo and expand the bucket only as much as needed. Keep the change small and production-safe. Follow existing repo conventions. After the bucket has been addressed and verified, call Huh `mark-done HUH-001` to update the bucket status, add a short completion note, and list any follow-up work.
```
````

Agent prompts must be copy/paste-safe outside the bucket file. Include the bucket file path and bucket ID, or embed all needed context directly in the prompt. For implementation prompts, tell the agent to call Huh `mark-done HUH-###` after the bucket has been addressed and verified. Do not rely on text above or below the prompt.

## Status Values

Suggested status values:

- `proposed`: Huh created or updated the bucket.
- `reviewing`: A human is evaluating or shaping the bucket.
- `ready`: A human chose to keep the bucket ready for implementation.
- `in_progress`: A developer or agent is addressing the bucket.
- `done`: The bucket has been completed.
- `deferred`: The bucket is valid but not currently planned.

## Completion Notes

When a bucket is addressed, `mark-done HUH-###` should add a short note under the bucket or move it to `huh/work/done.md`:

```md
### Completion notes
Completed at: 2026-05-02

- Changed the export button label from "Export" to "Configure export".
- Verified the export flow manually.
- Follow-up: Consider adding a first-run tooltip if confusion continues.
```

Do not let Huh choose business priority automatically. Leave `Priority: _developer chooses_` unless a human has set it.

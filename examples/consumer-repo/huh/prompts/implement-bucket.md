# Implement Bucket Prompt

Use this prompt when a developer wants to address a Huh bucket with an agent:

```txt
Implement BUCKET_ID: BUCKET_TITLE.

Read `huh/work/buckets.md` and find bucket `BUCKET_ID` for the problem, evidence, and suggested next step. Before coding, inspect the relevant parts of the Consumer repo and expand the bucket only as much as needed. Keep the change small and production-safe. Follow existing repo conventions.

When complete:
- Call Huh `mark-done BUCKET_ID`.
- Include short completion notes, verification performed, and any follow-up work in that update.
- Do not update external systems.
```

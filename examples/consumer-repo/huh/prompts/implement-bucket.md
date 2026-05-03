# Implement Bucket Prompt

Use this prompt when a developer wants to address a Huh bucket with an agent:

```txt
Implement BUCKET_ID: BUCKET_TITLE.

Read `huh/work/buckets.md` and find bucket `BUCKET_ID` for the problem, evidence, and suggested next step. Before coding, inspect the relevant parts of the Consumer repo and expand the bucket only as much as needed. Keep the change small and production-safe. Follow existing repo conventions.

When complete:
- Update the bucket checkbox or move the bucket to huh/work/done.md.
- Add short completion notes.
- List verification performed.
- List any follow-up work.
- Do not update external systems.
```

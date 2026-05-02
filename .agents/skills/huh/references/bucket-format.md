# Bucket Format Reference

Use lightweight buckets. Each bucket should capture one actionable product problem.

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

Use the problem, evidence, and suggested next step above as product context. Before coding, briefly inspect the relevant parts of the repo and expand the bucket only as much as needed. Keep the change small and production-safe. Follow existing repo conventions. When complete, update this bucket checkbox, add a short completion note, and list any follow-up work.
```
````

Rules:

- Preserve existing bucket IDs and human edits.
- Keep `Priority: _developer chooses_` unless a human set priority.
- Use `Status: proposed` for newly generated buckets.
- Use confidence values `low`, `medium`, or `high`.
- Prefer short evidence summaries over long quotes.
- Add completion notes after implementation.


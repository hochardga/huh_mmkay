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

Read `huh/work/buckets.md` and find bucket `HUH-001` for the problem, evidence, and suggested next step. Before coding, briefly inspect the relevant parts of the repo and expand the bucket only as much as needed. Keep the change small and production-safe. Follow existing repo conventions. After the bucket has been addressed and verified, call Huh `mark-done HUH-001` to update the bucket status, add a short completion note, and list any follow-up work.
```
````

Agent prompts must be copy/paste-safe outside the bucket file. Include the bucket file path and bucket ID, or embed all needed context directly in the prompt. For implementation prompts, tell the agent to call Huh `mark-done HUH-###` after the bucket has been addressed and verified. Do not rely on text above or below the prompt.

Rules:

- Preserve existing bucket IDs and human edits.
- Keep `Priority: _developer chooses_` unless a human set priority.
- Use `Status: proposed` for newly generated buckets.
- Use confidence values `low`, `medium`, or `high`.
- Prefer short evidence summaries over long quotes.
- Add completion notes after implementation.

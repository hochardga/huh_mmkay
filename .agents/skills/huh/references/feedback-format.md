# Feedback Format Reference

Huh consumes forgiving markdown. Structured feedback is preferred, but messy notes are acceptable. `process-feedback` may also receive one raw quoted feedback string, such as `process-feedback "The export button is confusing."`.

## Structured Block

```md
## Feedback: Short title
id: manual-001
source: manual
submitted_at: 2026-05-02
submitter: anonymous
tags: onboarding, export
severity: medium
url:

Feedback body goes here.

---
```

Fields:

- `id`: Optional but recommended. Preserve it when present. If absent, create a stable local ID like `manual-YYYYMMDD-001`.
- `source`: Optional. Examples: `manual`, `slack`, `userback`, `support`, `call`, `email`.
- `submitted_at`: Optional. Prefer `YYYY-MM-DD`.
- `submitter`: Optional. Respect privacy config.
- `tags`: Optional comma-separated labels.
- `severity`: Optional. Suggested values: `low`, `medium`, `high`, `critical`.
- `url`: Optional. Leave blank when not needed or sensitive.
- `body`: Required. Use the text after metadata until the next divider or feedback heading.

## Messy Block

```md
## From Slack, May 2
User said export was confusing and they clicked the button three times.
```

For messy input, infer only what is obvious from nearby text. Generate stable IDs from source/date/counter and record them in `huh/work/processed-feedback.md`.

## Raw Feedback String

```txt
/huh process-feedback "The export button is confusing."
```

For raw string input, treat the full string as one manual feedback item. Generate a local manual ID, apply privacy defaults, and process it without first writing it into `huh/feedback/inbox.md`.

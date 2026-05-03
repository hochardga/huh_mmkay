# Feedback Format

Huh consumes forgiving markdown input. Structured feedback blocks are preferred because they create better stable IDs and cleaner evidence, but messy notes are valid input. For one quick note, `process-feedback` can also receive a raw quoted feedback string.

## Preferred Structured Format

```md
# Feedback Inbox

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

## Messy Or Freeform Format

```md
## From Slack, May 2
User said export was confusing and they clicked the button three times.
```

The skill should do best-effort extraction from messy markdown. It may infer a title, source, date, tags, or severity when obvious, but it should preserve uncertainty and avoid inventing identity.

## Raw Feedback String

```txt
/huh process-feedback "The export button is confusing."
```

For raw string input, Huh treats the full string as one manual feedback item. It should generate a local ID, apply privacy defaults, and process the feedback without first writing it into `huh/feedback/inbox.md`.

## Fields

- `id`: Optional but recommended. If absent, the agent should create a stable local ID like `manual-YYYYMMDD-001`.
- `source`: Optional. Examples: `manual`, `slack`, `userback`, `support`, `call`, `email`.
- `submitted_at`: Optional. Prefer `YYYY-MM-DD` when known.
- `submitter`: Optional and must respect privacy config.
- `tags`: Optional comma-separated labels.
- `severity`: Optional. Suggested values: `low`, `medium`, `high`, `critical`.
- `url`: Optional. Leave blank when not needed or sensitive.
- `body`: Required. The body is the text after metadata until the next divider or feedback heading.

## Processing Notes

For structured blocks, preserve provided IDs unless they conflict. For messy blocks, create local IDs based on the best available source/date context and a counter. Record any generated ID in `huh/work/processed-feedback.md` so future runs can stay stable.

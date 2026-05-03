# Workflow

## 1. Initialize Huh

Install the Huh skill in the Consumer repo, then create the local Huh workspace:

```txt
/huh init
```

By default, `init` creates the `huh/` folder structure and templated markdown files. It only creates missing files and preserves existing files.

There is no Huh installer script or executable helper in v0. Agents should use ordinary local file operations during init.

## 2. Collect Feedback

Gather feedback about the Consumer product into `huh/feedback/inbox.md` or another markdown inbox file. Use structured feedback blocks when possible, but messy notes are acceptable. For one quick note, you can also pass raw feedback directly to `process-feedback`.

## 3. Process Feedback Into Buckets

Invoke Huh from an agent:

```txt
/huh process-feedback huh/feedback/inbox.md
```

The agent reads the inbox, applies privacy defaults, extracts feedback items, deduplicates similar signals, clusters them by likely product problem, and creates or updates repo-local markdown files under `huh/work/`.

For a single raw feedback note, pass the text directly:

```txt
/huh process-feedback "The export button is confusing."
```

The agent treats the string as one manual feedback item and processes it without first writing it into `huh/feedback/inbox.md`.

Generated bucket agent prompts should be safe to paste into a fresh agent context: they should name the bucket file path and bucket ID, or include all needed bucket context directly.

## 4. Review And Manually Prioritize Buckets

Review `huh/work/buckets.md`. Huh leaves priority as `_developer chooses_` by default. Humans decide what matters, what waits, and what needs more discovery.

## 5. Expand A Bucket When Needed

If a bucket is too thin to implement, ask the agent to expand it. Expansion should stay grounded in repo inspection and the bucket evidence. It should add just enough acceptance notes, affected areas, open questions, or implementation constraints to make the work approachable.

## 6. Address A Bucket With An Agent

Invoke the selected bucket:

```txt
/huh address-bucket HUH-001
```

The agent should inspect the Consumer repo, use the bucket as product context, keep the implementation small, and follow existing repo conventions. After the bucket has been addressed and verified, the agent should call `mark-done HUH-001` so Huh updates the local bucket state and completion notes.

## 7. Mark A Bucket Done

After implementation, call `mark-done HUH-001`. Huh should check off the bucket or move it to `huh/work/done.md`, then add brief completion notes including what changed, verification performed, and any follow-up work.

## 8. Optionally Prepare Follow-Up Notes

When feedback includes non-sensitive source context, Huh can prepare local follow-up notes in `huh/work/follow-up.md`. These notes are drafts for humans. They are not sent automatically.

## 9. Keep External Source Updates Manual In v0

Huh v0 must not write to external systems. Humans may manually update Userback, Slack, support tickets, emails, CRM notes, or issue trackers after reviewing local Huh output.

---
name: huh
description: Repo-native feedback processing for AI-coded products. Use when a user asks to initialize a local Huh workspace, process markdown or raw feedback into local Huh work buckets, deduplicate or cluster feedback, expand a Huh bucket, address a Huh bucket, or maintain Huh markdown files in a Consumer repo. Supports commands like init, process-feedback, address-bucket, expand-bucket, and mark-done.
---

# Huh? Mmkay!

Huh is a repo-native feedback processor for AI-coded products. It turns markdown feedback about a Consumer product into local, agent-ready markdown work buckets.

Maintainer note: this skill is duplicated for Codex and Claude Code. Keep `.agents/skills/huh/SKILL.md` and `.claude/skills/huh/SKILL.md` functionally equivalent.

## Vocabulary

- Huh: The Huh? Mmkay! utility/workflow.
- Consumer: The embedding app/product whose feedback is being processed.
- Feedback input: A markdown inbox file or raw feedback string containing feedback about Consumer.
- Feedback inbox: A markdown file containing raw or lightly structured feedback about Consumer.
- Work bucket: A small, repo-local markdown work item with evidence and a copy/paste-ready agent prompt.

## Boundaries

- Only read and write local repo files in v0.
- Do not update Userback, Slack, support tools, CRMs, issue trackers, analytics, or any external system.
- Do not invent submitter identity, priority, customer impact, or certainty.
- Keep priority human-owned. Use `Priority: _developer chooses_` unless a human has already set a value.
- Preserve uncertainty. Cluster and propose; do not pretend raw feedback proves more than it does.
- Apply privacy defaults before copying feedback into buckets or prompts.

## Default Files

Use these paths unless `huh/config.md` says otherwise:

```txt
huh/config.md
huh/feedback/inbox.md
huh/work/buckets.md
huh/work/done.md
huh/work/follow-up.md
huh/work/processed-feedback.md
huh/prompts/implement-bucket.md
huh/prompts/expand-bucket.md
```

If files are missing, create the minimal markdown file needed for the requested workflow.

## Commands

### `init [huh-root]`

Create the initial Huh workspace in the Consumer repo. Default `huh-root` is `huh`.

There is no Huh installer script or executable helper in v0. Do not look for, chmod, or run a setup script. Use normal local file operations to create directories and markdown files from the bundled assets.

Workflow:

1. Determine the target Huh root:
   - Use the optional path from the command when provided.
   - Otherwise use `huh`.
2. Create these directories when missing:
   - `<huh-root>/feedback/`
   - `<huh-root>/work/`
   - `<huh-root>/prompts/`
3. Create these files when missing, using bundled assets as templates:
   - `<huh-root>/config.md` from `assets/config-template.md`
   - `<huh-root>/feedback/inbox.md` from `assets/inbox-template.md`
   - `<huh-root>/work/buckets.md` from `assets/buckets-template.md`
   - `<huh-root>/work/done.md` from `assets/done-template.md`
   - `<huh-root>/work/follow-up.md` from `assets/follow-up-template.md`
   - `<huh-root>/work/processed-feedback.md` from `assets/processed-feedback-template.md`
   - `<huh-root>/prompts/implement-bucket.md` from `assets/implement-bucket-template.md`
   - `<huh-root>/prompts/expand-bucket.md` from `assets/expand-bucket-template.md`
4. If `huh-root` is not `huh`, adapt generated template path references from `huh/...` to `<huh-root>/...`.
5. Preserve existing files exactly. Do not overwrite, truncate, or reformat existing Huh files during init.
6. Report which directories and files were created, which already existed, and the next command to run.

After init, tell the user to paste markdown feedback into `<huh-root>/feedback/inbox.md` and run `process-feedback <huh-root>/feedback/inbox.md`. For a single quick note, the user can also run `process-feedback "raw feedback text"`.

### `process-feedback <inbox-path-or-feedback>`

Read a markdown inbox path or raw quoted feedback string, extract feedback, deduplicate and cluster related items, then create or update `huh/work/buckets.md`, `huh/work/processed-feedback.md`, and optionally `huh/work/follow-up.md`.

Workflow:

1. Read `huh/config.md` if present.
2. Resolve the command argument:
   - If it points to an existing readable file, read it as a markdown inbox.
   - Otherwise, treat the full argument as one raw manual feedback item. Do not write it into `huh/feedback/inbox.md` unless explicitly asked.
3. Load references as needed:
   - `references/privacy.md` before copying quotes or identifiers.
   - `references/feedback-format.md` while parsing inbox content or raw feedback text.
   - `references/bucket-format.md` before writing buckets.
   - `references/workflow.md` for end-to-end state transitions.
4. Extract structured feedback blocks first when processing an inbox.
5. Extract messy/freeform blocks on a best-effort basis. For raw feedback text, treat the whole string as the required feedback body.
6. Generate stable local IDs for feedback items without IDs, such as `manual-YYYYMMDD-001` or `slack-YYYYMMDD-001`.
7. Check `huh/work/processed-feedback.md` before assigning IDs or creating duplicate buckets.
8. Deduplicate near-identical feedback and cluster related feedback by likely product problem.
9. Update existing buckets when a cluster clearly matches an existing bucket.
10. Create new buckets only for distinct actionable problems.
11. Keep each bucket small: problem, evidence, suggested next step, and agent prompt.
    - Make the agent prompt copy/paste-safe outside the bucket file: name the bucket file path and bucket ID, or embed all needed context directly.
12. Record processed feedback IDs, source, date, bucket IDs, and notes in `processed-feedback.md`.
13. Prepare local follow-up notes only when useful and privacy-safe.

When updating buckets:

- Preserve existing bucket IDs, checked state, human priority, completion notes, and status unless the command explicitly asks to change them.
- Use the next available `HUH-###` ID for new buckets.
- Do not overwrite a human-edited bucket with a shorter generated summary.
- Merge new evidence into an existing bucket when the product problem is the same.
- Mark confidence as `low`, `medium`, or `high` based on evidence volume, clarity, and duplication.

### `expand-bucket <bucket-id>`

Add just enough implementation context to make a bucket easier to address.

Workflow:

1. Read `huh/work/buckets.md` and locate the bucket.
2. Inspect only the relevant parts of the Consumer repo.
3. Add concise notes such as affected areas, acceptance notes, constraints, open questions, or suggested implementation sequence.
4. Keep the original evidence and uncertainty intact.
5. Do not choose priority for the human.
6. Do not turn the bucket into a large product spec.

### `address-bucket <bucket-id>`

Use the bucket as product context and implement the smallest appropriate Consumer repo change.

Workflow:

1. Read the bucket from `huh/work/buckets.md`.
2. Inspect the relevant Consumer repo files before changing anything.
3. Expand the bucket only if necessary to understand the work.
4. Make a small, production-safe implementation that follows existing repo conventions.
5. Run relevant local verification when available.
6. After the bucket has been addressed and verified, call the `mark-done <bucket-id>` workflow.
7. Let `mark-done` update the bucket checkbox or move it to `huh/work/done.md`, and add completion notes with what changed, verification performed, and follow-up work.
8. Do not update external systems.

If the bucket is ambiguous, ask a concise question or add open questions instead of guessing.

### `mark-done <bucket-id>`

Mark a completed bucket locally.

Workflow:

1. Locate the bucket in `huh/work/buckets.md`.
2. Check the bucket checkbox or move the bucket to `huh/work/done.md`.
3. Add completion notes.
4. Leave any external follow-up as local draft text in `huh/work/follow-up.md`.

## Parsing Guidance

Prefer structured blocks that start with `## Feedback:` and contain metadata fields. Also support messy headings and freeform notes. Treat the feedback body as required. When source, date, tags, or severity are missing, infer only when obvious from nearby text.

## Privacy Guidance

Redact or avoid emails, full names, phone numbers, addresses, tokens, API keys, private customer identifiers, and sensitive account IDs unless explicitly needed. Prefer feedback IDs and short contextual labels over identities. Anonymous feedback stays anonymous.

Exact short quotes are allowed when not sensitive. Summarize sensitive feedback and redact PII from quotes.

## Bucket Quality Bar

A good Huh bucket:

- Names one product problem.
- Links to source feedback IDs.
- Includes compact evidence.
- Gives a small suggested next step, not a full spec.
- Includes a copy/paste-ready implementation prompt that names the bucket file path and bucket ID, or embeds all needed context directly, and tells the agent to call `mark-done` after the bucket has been addressed.
- Leaves priority to the developer or product team.
- Makes uncertainty visible through confidence and wording.

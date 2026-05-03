# Huh? Mmkay!

Repo name: `huh-mmkay`.

Huh? Mmkay! (Huh) is a repo-native feedback processor for AI-coded products: an agent skill/workflow kit that helps Codex turn manually gathered feedback about a Consumer product into small, repo-local, agent-ready work buckets. Huh v0 is not a hosted app, CLI package, feedback widget, or LLM-calling service; it consumes markdown feedback or one raw feedback string and outputs markdown buckets inside the Consumer repo.

This README prioritizes Codex examples and uses `/huh` commands. Huh also supports Claude Code through the duplicated `.claude/skills/huh/` skill folder.

Feedback can come from Userback MCP, Userback exports, Slack, support notes, customer calls, emails, tickets, or manual notes. For regular batches, put those sources in the markdown inbox format. For a single quick note, pass the raw feedback string directly to `process-feedback`.

## Quick Start

Huh commands are agent skill invocations, not shell commands. Use `/huh ...` inside Codex.

1. Copy the Codex Huh skill into the Consumer repo:

```txt
.agents/skills/huh/
```

There is no Huh installer script or executable helper in v0. The agent initializes Huh by creating folders and markdown files directly from the bundled templates.

2. Initialize the local Huh workspace in the Consumer repo:

```txt
/huh init
```

`init` creates this structure with templated markdown files:

```txt
huh/
  config.md
  feedback/
    inbox.md
  work/
    buckets.md
    done.md
    follow-up.md
    processed-feedback.md
  prompts/
    implement-bucket.md
    expand-bucket.md
```

Existing files are preserved. `init` only creates missing directories and files. The starter workspace in `examples/consumer-repo/huh/` can still be copied manually when you want sample content.

3. Add feedback, either as one quick note or in the inbox.

For one quick note, pass raw feedback directly:

```txt
/huh process-feedback "This is an example feedback item."
```

For regular batches, paste markdown feedback into `huh/feedback/inbox.md`, then process the inbox:

```txt
/huh process-feedback huh/feedback/inbox.md
```

In that command, `huh/feedback/inbox.md` is the input file. Huh writes output under `huh/work/`.

## Primary Commands

| Task | Command |
| --- | --- |
| Initialize Huh files | `/huh init` |
| Process feedback from an inbox | `/huh process-feedback huh/feedback/inbox.md` |
| Process one raw feedback note | `/huh process-feedback "This is an example feedback item."` |
| Address a bucket | `/huh address-bucket HUH-001` |
| Expand a bucket | `/huh expand-bucket HUH-001` |
| Mark a bucket done | `/huh mark-done HUH-001` |

## Inputs And Outputs

| Command | Reads | Writes or updates |
| --- | --- | --- |
| `init [huh-root]` | Bundled Huh templates | Missing directories and templated files under `huh/` or the optional `<huh-root>` |
| `process-feedback <inbox-path-or-feedback>` | A markdown inbox path, or one raw quoted feedback string | `huh/work/buckets.md`, `huh/work/processed-feedback.md`, optionally `huh/work/follow-up.md` |
| `expand-bucket HUH-###` | `huh/work/buckets.md` and relevant Consumer repo files | The selected bucket in `huh/work/buckets.md` |
| `address-bucket HUH-###` | The selected bucket and relevant Consumer repo files | Consumer repo files, plus bucket completion notes or `huh/work/done.md` |
| `mark-done HUH-###` | `huh/work/buckets.md` | `huh/work/buckets.md` or `huh/work/done.md` |

Huh v0 does not post, sync, or write back to external feedback systems.

Huh v0 also does not require executable scripts. If an agent mentions a helper script while running `init`, that is not part of the Huh workflow; it should create the markdown workspace directly.

## Usage Examples

### 1. Initialize Huh

From a Consumer repo with the Huh skill installed:

```txt
/huh init
```

To initialize somewhere other than `huh/`, pass the desired Huh root. Huh should adapt generated template path references to that root:

```txt
/huh init product-feedback/huh
```

The agent creates missing folders and templated files, then reports what was created and what already existed.

### 2. Collect Feedback

For batches, Huh v0 starts with markdown. A product team member can paste structured items, messy notes, or both into `huh/feedback/inbox.md`.

```md
# Feedback Inbox

## Feedback: Export button is unclear
id: userback-20260502-001
source: userback
submitted_at: 2026-05-02
submitter: anonymous
tags: export, reporting
severity: medium
url:

The user expected Export to download a CSV immediately, but it opened a settings drawer.

---

## From Slack, May 2

Someone said the reporting empty state looked like it was still loading. They were not sure whether there was no data or whether the page was broken.

---

## Support ticket summary

An account admin invited two teammates and did not realize they were giving editor access.
They asked for a clearer role confirmation before sending invites.
```

### 3. Process Feedback Into Buckets

Run Huh from the Consumer repo:

```txt
/huh process-feedback huh/feedback/inbox.md
```

The agent reads the inbox, deduplicates repeated reports, clusters similar problems, and updates local files:

```txt
huh/work/buckets.md
huh/work/processed-feedback.md
huh/work/follow-up.md
```

For one simple note, pass the feedback directly:

```txt
/huh process-feedback "This is an example feedback item."
```

The agent treats the quoted string as one manual feedback item and processes it into the same local work files.

### 4. Review A Generated Bucket

After processing, `huh/work/buckets.md` might contain:

````md
## [ ] HUH-001: Clarify export action before opening settings

Priority: _developer chooses_
Status: proposed
Source feedback: userback-20260502-001
Confidence: medium

### Problem
Users expect the export action to immediately download a CSV, but the product opens configuration first.

### Evidence
- userback-20260502-001: User expected an immediate CSV download, but Export opened a settings drawer.

### Suggested next step
Review the export entry point and make the configuration step explicit before the user clicks.

### Agent prompt
Copy/paste this prompt when ready to implement:

```txt
Implement HUH-001: Clarify export action before opening settings.

Read `huh/work/buckets.md` and find bucket `HUH-001` for the problem, evidence, and suggested next step. Before coding, briefly inspect the relevant parts of the repo and expand the bucket only as much as needed. Keep the change small and production-safe. Follow existing repo conventions. After the bucket has been addressed and verified, call Huh `mark-done HUH-001` to update the bucket status, add a short completion note, and list any follow-up work.
```
````

### 5. Expand A Bucket Before Coding

If a bucket needs more implementation context, ask Huh to inspect the Consumer repo and add only the useful details:

```txt
/huh expand-bucket HUH-001
```

The expanded bucket might add concise notes like:

```md
### Implementation notes
- Likely area: `app/reports/export-button.tsx`
- Check whether the settings drawer title already explains the required configuration.
- Acceptance note: The first export interaction should make it clear whether a download starts immediately or configuration comes first.
```

### 6. Address A Bucket

When a developer chooses the work, invoke the bucket:

```txt
/huh address-bucket HUH-001
```

The agent should inspect the relevant code, implement the smallest safe change, run available verification, and update the local Huh files.

### 7. Mark The Bucket Done

After implementation, keep the completion record local in `huh/work/buckets.md` or move it to `huh/work/done.md`:

```md
## [x] HUH-001: Clarify export action before opening settings

Priority: P2
Status: done
Source feedback: userback-20260502-001
Confidence: medium

### Completion notes
Completed at: 2026-05-02

- Changed the export button label to make configuration explicit.
- Verified the export flow manually.
- Follow-up: Watch for more export confusion in future feedback.
```

### 8. Prepare Follow-Up Notes Without Sending Them

Huh can draft local follow-up notes when useful:

```md
## HUH-001: Clarify export action before opening settings

Source feedback: userback-20260502-001

Draft note:

Thanks for the feedback about export behavior. We reviewed the flow and are clarifying when configuration is required before download.
```

Humans decide whether to send follow-up. Huh v0 does not write back to Userback, Slack, support tickets, email, or any other external system.

## What Lives In This Repo

```txt
README.md
AGENTS.md
CLAUDE.md
docs/
examples/consumer-repo/huh/
.agents/skills/huh/
.claude/skills/huh/
```

The `.claude/skills/huh/` copy exists for the Claude Code support noted above. Keep `.agents/skills/huh/SKILL.md` and `.claude/skills/huh/SKILL.md` functionally equivalent.

## Minimal Consumer Repo Structure

```txt
huh/
  config.md
  feedback/
    inbox.md
  work/
    buckets.md
    done.md
    follow-up.md
    processed-feedback.md
  prompts/
    implement-bucket.md
    expand-bucket.md
```

## Privacy Defaults

Huh should prefer feedback IDs and short contextual labels over identities. Redact or avoid emails, full names, phone numbers, addresses, tokens, API keys, private customer identifiers, and other sensitive data unless explicitly needed. Anonymous feedback should stay anonymous.

## Scope

Huh v0 only updates local repository files. It must not write to Userback, Slack, support tools, CRMs, issue trackers, analytics platforms, or any other external system.

## More Documentation

- [Workflow](docs/workflow.md)
- [Feedback format](docs/feedback-format.md)
- [Bucket format](docs/bucket-format.md)
- [Privacy](docs/privacy.md)
- [Installing in Consumer repos](docs/installing-in-consumer-repos.md)

# Huh? Mmkay!

Repo name: `huh-mmkay`.

Huh? Mmkay! (Huh) is a repo-native feedback processor for AI-coded products: an agent skill/workflow kit that helps Codex and Claude Code turn manually gathered feedback about a Consumer product into small, repo-local, agent-ready work buckets. Huh v0 is not a hosted app, CLI package, feedback widget, or LLM-calling service; it consumes markdown feedback and outputs markdown buckets inside the Consumer repo.

Feedback can come from Userback MCP, Userback exports, Slack, support notes, customer calls, emails, tickets, or manual notes. For v0, convert those sources into the markdown inbox format before asking an agent to run Huh.

## Primary Commands

| Task | Codex | Claude Code |
| --- | --- | --- |
| Process an inbox | `$huh process-feedback huh/feedback/inbox.md` | `/huh process-feedback huh/feedback/inbox.md` |
| Address a bucket | `$huh address-bucket HUH-001` | `/huh address-bucket HUH-001` |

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

Install the skill for the agent your team uses:

```txt
.agents/skills/huh/SKILL.md      # Codex
.claude/skills/huh/SKILL.md      # Claude Code
```

## Example Input

```md
## Feedback: Export button is unclear
id: manual-001
source: manual
submitted_at: 2026-05-02
submitter: anonymous
tags: export, onboarding
severity: medium
url:

The user expected the export button to download a CSV immediately, but it opened a settings drawer instead.
```

## Example Bucket

````md
## [ ] HUH-001: Clarify export action before opening settings

Priority: _developer chooses_
Status: proposed
Source feedback: manual-001
Confidence: medium

### Problem
Users are unsure what the export button will do because the label suggests an immediate download while the product opens configuration first.

### Evidence
- manual-001: User expected an immediate CSV download, but the button opened settings.

### Suggested next step
Inspect the export flow and adjust the button label, tooltip, or first drawer state so the next action is clear.

### Agent prompt
Copy/paste this prompt when ready to implement:

```txt
Implement HUH-001: Clarify export action before opening settings.

Use the problem, evidence, and suggested next step above as product context. Before coding, briefly inspect the relevant parts of the repo and expand the bucket only as much as needed. Keep the change small and production-safe. Follow existing repo conventions. When complete, update this bucket checkbox, add a short completion note, and list any follow-up work.
```
````

## Scope

Huh v0 only updates local repository files. It must not write to Userback, Slack, support tools, CRMs, issue trackers, analytics platforms, or any other external system.

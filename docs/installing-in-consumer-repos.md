# Installing In Consumer Repos

Huh is designed to be copied into the Consumer repo that owns the product receiving feedback.

## Codex

Copy the Codex skill folder:

```txt
.agents/skills/huh/
```

Then invoke:

```txt
$huh process-feedback huh/feedback/inbox.md
$huh address-bucket HUH-001
```

## Claude Code

Copy the Claude Code skill folder:

```txt
.claude/skills/huh/
```

Then invoke:

```txt
/huh process-feedback huh/feedback/inbox.md
/huh address-bucket HUH-001
```

## Consumer Repo Files

Create or copy this local workspace:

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

The `examples/consumer-repo/huh/` folder in this repo can be copied as a starting point.

## Maintainer Note

The Codex and Claude Code skill files are duplicated for v0 so the repo works cross-platform without symlinks. Keep `.agents/skills/huh/SKILL.md` and `.claude/skills/huh/SKILL.md` functionally equivalent whenever either file changes.

## v0 Boundary

Huh v0 only reads and writes local repository files. Do not configure it to update external feedback, support, analytics, CRM, or issue-tracking systems.


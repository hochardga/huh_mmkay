# Installing In Consumer Repos

Huh is designed to be copied into the Consumer repo that owns the product receiving feedback.

There is no Huh installer script or executable helper in v0. After the skill folder is available to the agent, `init` should create directories and markdown files directly from bundled templates.

## Codex

Copy the Codex skill folder:

```txt
.agents/skills/huh/
```

Then invoke:

```txt
/huh init
/huh process-feedback huh/feedback/inbox.md
/huh address-bucket HUH-001
```

For one quick note, skip the inbox and pass raw feedback directly:

```txt
/huh process-feedback "This is an example feedback item."
```

## Claude Code

Huh also supports Claude Code through the duplicated skill folder:

```txt
.claude/skills/huh/
```

## Consumer Repo Files

Create the local workspace with:

```txt
/huh init
```

By default, `init` creates:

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

Existing files are preserved. `init` only creates missing directories and files. The `examples/consumer-repo/huh/` folder in this repo can still be copied manually when you want sample content instead of blank templates.

To initialize somewhere other than `huh/`, pass the target Huh root:

```txt
/huh init product-feedback/huh
```

When a custom root is used, generated template path references should be adapted to that root.

## Maintainer Note

The Codex and Claude Code skill files are duplicated for v0 so the repo works cross-platform without symlinks. Keep `.agents/skills/huh/SKILL.md` and `.claude/skills/huh/SKILL.md` functionally equivalent whenever either file changes.

## v0 Boundary

Huh v0 only reads and writes local repository files. Do not configure it to update external feedback, support, analytics, CRM, or issue-tracking systems.

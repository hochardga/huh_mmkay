# AGENTS.md

This repo is mostly documentation, templates, examples, and agent skill instructions for Huh? Mmkay!, a repo-native feedback workflow.

Guidance for Codex:

- Treat markdown files as the product surface. Clarity, copy/paste usefulness, and stable formats matter more than code cleverness.
- Do not add a package manager, test framework, app framework, runtime dependency, hosted backend, CLI package, or web app unless the user explicitly asks.
- Keep `.agents/skills/huh/SKILL.md` and `.claude/skills/huh/SKILL.md` functionally equivalent. Prefer identical content when practical.
- Keep skill references and docs aligned when changing workflow, feedback format, bucket format, or privacy guidance.
- Favor concise, practical instructions that another agent or developer can act on immediately.
- Preserve v0 boundaries: Huh reads markdown feedback and writes repo-local markdown work files only.


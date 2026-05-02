# CLAUDE.md

This repository contains the Huh? Mmkay! workflow kit for processing markdown feedback into repo-local work buckets. It includes both a Claude Code skill and a Codex skill.

Guidance for Claude Code:

- Treat markdown files as the product surface. Keep instructions concise, practical, and copy/paste-ready.
- Do not add a package manager, test framework, app framework, runtime dependency, hosted backend, CLI package, or web app unless explicitly requested.
- Keep `.claude/skills/huh/SKILL.md` and `.agents/skills/huh/SKILL.md` functionally equivalent. Prefer identical content when practical.
- Keep skill references and docs aligned when changing workflow, feedback format, bucket format, or privacy guidance.
- Preserve v0 boundaries: Huh reads markdown feedback and writes repo-local markdown work files only.


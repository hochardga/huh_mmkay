# Workflow Reference

1. Initialize the local Huh workspace with `init`.
2. Collect markdown feedback in a local inbox, or pass one raw feedback string directly to `process-feedback`.
3. Process feedback into local Huh work buckets.
4. Review and manually prioritize buckets.
5. Expand a bucket when needed.
6. Address a bucket with an agent.
7. Mark a bucket done.
8. Optionally prepare local follow-up notes.
9. Keep external source updates manual in v0.

Init details:

- Default Huh root is `huh`.
- Optional command form is `init <huh-root>`.
- There is no installer script or executable helper; create files directly from bundled assets.
- Create missing `feedback`, `work`, and `prompts` directories.
- Create missing templated markdown files.
- Adapt generated template path references when the Huh root is not `huh`.
- Preserve existing files exactly.
- Report created and existing files.

Processing details:

- Extract structured feedback before messy notes.
- Accept either an existing markdown inbox path or one raw quoted feedback string.
- Treat raw feedback text as one manual feedback item, without writing it into `huh/feedback/inbox.md` unless explicitly asked.
- Generate stable local IDs for missing IDs.
- Deduplicate repeated reports.
- Cluster by product problem, not by source tool.
- Create or update buckets in `huh/work/buckets.md`.
- Make bucket agent prompts copy/paste-safe by naming the bucket file path and bucket ID, or embedding all needed context directly, and tell implementation agents to call `mark-done` after addressing a bucket.
- Record processed feedback in `huh/work/processed-feedback.md`.
- Prepare follow-up notes in `huh/work/follow-up.md` only when useful and privacy-safe.

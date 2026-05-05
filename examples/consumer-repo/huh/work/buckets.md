# Huh Work Buckets

## [ ] HUH-001: Clarify export action before opening settings

Priority: _developer chooses_
Status: proposed
Source feedback: manual-001, slack-20260502-001
Confidence: high

### Problem
Users are unsure what the export button will do because the label suggests an immediate CSV download while the product opens configuration first.

### Evidence
- manual-001: User expected an immediate CSV download, but the button opened settings.
- slack-20260502-001: User clicked export multiple times because the result did not match expectations.

### Suggested next step
Inspect the export flow and adjust the button label, tooltip, or first drawer state so the next action is clear.

### Agent prompt
Copy/paste this prompt when ready to implement:

```txt
Implement HUH-001: Clarify export action before opening settings.

Read `huh/work/buckets.md` and find bucket `HUH-001` for the problem, evidence, and suggested next step. Before coding, briefly inspect the relevant parts of the repo and expand the bucket only as much as needed. Keep the change small and production-safe. Follow existing repo conventions. After the bucket has been addressed and verified, call Huh `mark-done HUH-001` to update the bucket status, add a short completion note, and list any follow-up work.
```

## [ ] HUH-002: Confirm invite role before sending teammate invites

Priority: _developer chooses_
Status: proposed
Source feedback: support-20260502-001
Confidence: medium

### Problem
Admins can send invites without noticing the permission level that will be granted.

### Evidence
- support-20260502-001: Admin invited teammates and did not realize they were granting editor access.

### Suggested next step
Review the invite flow and consider making the selected role more visible before invites are sent.

### Agent prompt
Copy/paste this prompt when ready to implement:

```txt
Implement HUH-002: Confirm invite role before sending teammate invites.

Read `huh/work/buckets.md` and find bucket `HUH-002` for the problem, evidence, and suggested next step. Before coding, briefly inspect the relevant parts of the repo and expand the bucket only as much as needed. Keep the change small and production-safe. Follow existing repo conventions. After the bucket has been addressed and verified, call Huh `mark-done HUH-002` to update the bucket status, add a short completion note, and list any follow-up work.
```

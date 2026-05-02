# Privacy Reference

Huh should preserve useful product context while minimizing personal and sensitive data.

Redact or avoid:

- Emails
- Full names
- Phone numbers
- Tokens, API keys, secrets, and credentials
- Physical addresses
- Private customer identifiers
- Sensitive account IDs

Prefer feedback IDs and short contextual labels over identities. Anonymous feedback stays anonymous. Never invent a submitter identity.

Quotes:

- Exact short quotes are allowed when not sensitive.
- Summarize sensitive feedback.
- Redact PII from quotes.
- Avoid copying long raw feedback into implementation prompts.

External systems:

- Do not write to external systems in v0.
- Only prepare local follow-up notes for human review.


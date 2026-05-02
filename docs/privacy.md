# Privacy

Huh defaults to privacy-preserving local processing. It should keep enough context to make feedback useful without spreading unnecessary personal or customer data through implementation prompts.

## Defaults

Redact or avoid these values unless explicitly needed:

- Email addresses
- Full names
- Phone numbers
- Tokens, API keys, secrets, and credentials
- Physical addresses
- Private customer identifiers
- Internal account IDs that are not needed for implementation

Prefer feedback IDs and short contextual labels over identities. For example, use `manual-001`, `slack-20260502-001`, or `enterprise-admin` instead of a person's name.

Anonymous feedback should stay anonymous. Huh should never invent submitter identity.

## Quotes

Quote handling is configurable:

- Exact short quotes are allowed by default when they are useful and not sensitive.
- Sensitive feedback should be summarized instead of quoted.
- PII should be redacted from quotes.
- Long feedback should be summarized unless exact wording is essential to the product issue.

## External Systems

Huh v0 should not write to external systems. It can prepare local notes for humans to review and send manually, but it must not update Userback, Slack, support tools, CRMs, ticket systems, analytics platforms, or issue trackers.


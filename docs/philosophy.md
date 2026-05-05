# Philosophy

Huh is not Jira, Productboard, Canny, or Userback. It does not replace systems for collecting, voting on, triaging, or reporting feedback.

Huh can sit downstream of tools like Userback MCP, Userback exports, Slack, support inboxes, customer calls, emails, and ticket systems. Those tools can remain the source of raw feedback. Huh usually starts after a human or export process turns that feedback into a markdown inbox inside the Consumer repo, and it can also process a single raw feedback string directly for quick notes.

The core Huh artifact is an agent-ready work bucket. A bucket is smaller than a roadmap item and more structured than a note. It contains the problem, evidence, a suggested next step, and a compact prompt a developer can paste into Codex or Claude Code when they are ready to work.

The goal is to transform raw feedback into small, actionable, repo-local work. Good buckets should be easy to review, easy to prioritize manually, and easy for an agent to act on without pretending the feedback is more certain than it is.

Huh should preserve uncertainty. It should cluster similar signals and propose work, not pretend to know the truth. Buckets should include confidence and evidence so humans can judge whether the pattern is strong, weak, urgent, or not worth doing.

Humans stay in charge of priority and implementation. Huh can suggest, summarize, deduplicate, and prepare implementation context. Product and engineering judgment still decide what matters, what ships, and when to follow up.

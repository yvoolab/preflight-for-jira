# Preflight for Jira — Help and Support

**What it does.** Preflight checks a Jira work item for seven things a person or an agent needs before starting work, scores it from 0 to 100, and lists the gaps with a hint for each.

**Requirements.** Jira Cloud with Rovo (Standard, Premium or Enterprise plan). A site admin installs the app from the Atlassian Marketplace.

**Use it in Rovo Chat.** Open a work item and ask: "Brief me on this work item", "Is this ticket ready to hand to an agent?" or "What is missing from this work item?" You can also name another work item, for example "Check PF-101."

**Use it from an MCP client.** An admin turns on the app's MCP tools in Atlassian Administration, under Connected apps. The tools are `get-brief` (Markdown, or JSON with `format=json`), `check-readiness` and `list-missing`.

**The seven checks.** Acceptance criteria (25) · Assignee (20) · Description of 80+ characters (15) · Recorded decision (15) · Linked work items (10) · Activity in the last 30 days (10) · Merged pull request is deployed (5, counted only when development data exists). A check that does not apply leaves the total, so a work item without code is not penalised. Grades: 80+ ready, 50–79 needs work, below 50 not ready.

**How decisions are found.** Preflight picks up any comment line that starts with "Decision:", "Decided:", "Agreed:", "Resolution:", "We decided" or "We agreed". French ("Décision :", "Nous avons décidé") and Chinese ("决定：", "结论：") work too.

**Troubleshooting.**

- "Check that you have access to it": Jira refused the request or does not show this work item to you. Preflight sees only what you can see; open the work item yourself to confirm.
- "Jira is rate-limiting requests": your site is sending Jira many requests at once. Wait a minute and ask again.
- "Jira did not answer normally": Jira was unavailable or slow for a moment. Ask again shortly.
- "issueKey missing or malformed": use a key like PF-101, or open the work item and ask about "this work item".

**Support.** Email yvoolab@gmail.com. We aim to reply within five business days.

**Privacy.** Preflight stores nothing and sends nothing outside Atlassian. See the Privacy Policy: https://yvoolab.github.io/preflight-for-jira/privacy.

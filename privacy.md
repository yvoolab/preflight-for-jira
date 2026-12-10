# Privacy Policy — Preflight for Jira

Last updated: 2026-12-10

**Who we are.** Preflight for Jira ("the app") is provided by Yvoo Lab, France ("we"). Contact: yvoolab@gmail.com.

**What the app accesses.** When a user asks the app about a Jira work item, the app reads that work item's summary, description, status, assignee, reporter, priority, type, dates, issue links and comments through the Jira REST API, using the permissions of that user. These fields can include names, Atlassian account IDs and any text written in the description or comments. The app requests one permission scope, `read:jira-work`, and has no write access.

**How it is processed.** The app computes a readiness score, a list of gaps and a short brief inside an Atlassian Forge function, and returns the result to the user who asked, in Rovo Chat, a Rovo agent or an MCP client the customer has connected. The app does not change any work item. The score comes from a fixed checklist. The app calls no AI model. Its result is returned to Rovo, Atlassian's AI, which phrases the answer under Atlassian's terms.

**What we store.** Nothing. The app has no database or storage. Work item content is held in memory only for the duration of a single request.

**Who we share it with.** No one. The app makes no network calls outside Atlassian. If your administrator connects the app's tools to a third-party AI client, results are delivered to that client at your organization's choice and under its own terms.

**Where data is located.** All processing happens on Atlassian Forge. We do not move data elsewhere.

**Logs.** Error logs record only the type of error and the HTTP status code. They do not contain work item content.

**Responsibility.** We, not Atlassian, are responsible for the app's processing of your data. Atlassian's own processing is governed by Atlassian's privacy policy.

**Your rights.** Because we store no personal data, there is nothing for us to export or delete. Requests about data stored in your Jira site go to your site administrator and Atlassian. For questions or requests under the GDPR or other laws, contact yvoolab@gmail.com.

You may lodge a complaint with your data protection authority (in France: CNIL, www.cnil.fr). This page is hosted on GitHub Pages (GitHub, Inc.).

**Changes.** We will update this page and the "Last updated" date if the app's data handling changes, and will notify Atlassian as the Marketplace Partner Agreement requires.

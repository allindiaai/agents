# n8n Workflows

## Safety policy

Workflow exports should not contain API keys, OAuth tokens, credential IDs, private account IDs, personal email addresses, or private document URLs. Before importing a workflow:

1. Configure credentials in n8n.
2. Replace placeholder spreadsheet, account, and webhook values.
3. Review active schedules and publishing nodes.
4. Import and test in a non-production environment first.

## Added workflows

- `research-agent.json` — Tavily research workflow, credentials removed.
- `linkedin-conversation-agent.json` — LinkedIn response workflow, personal values and credentials removed.
- `instagram-video-publisher.json` — Instagram Reels publishing workflow, credentials and private identifiers removed.
- `youtube-transcript-database.json` — YouTube transcript extraction workflow, credentials removed.
- `n8n-tutor-chatbot.json` — RAG chatbot workflow, credentials removed.
- `speed-to-lead.json` — Lead capture, qualification, and email follow-up workflow, credentials removed.
- `linkedin-profile-extractor-lovable.json` — Webhook-driven LinkedIn profile extraction workflow, credentials removed.

## Workflows requiring credential cleanup before import

The following supplied exports contain hard-coded API keys or access tokens and are excluded until their secrets are revoked and replaced:

- `heygen-test-video.json`
- `linkedin-post-with-own-images.json`
- `instagram-video-publisher.json` still requires review because it includes hard-coded LinkedIn-style tokens in the original export.
- `fathom-meeting-transcriptions.json`
- `linkedin-single-image-generator.json`
- `calling-agent.json`

Use n8n credentials instead of embedding values in HTTP request headers.

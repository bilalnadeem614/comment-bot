# comment-bot
# AI Comment Reply Agent for Facebook & Instagram (n8n)

An n8n workflow that replies to Facebook Page and Instagram comments with an LLM agent. The agent reads the post and the comment thread, answers from a FAQ knowledge base, and escalates risky comments to a human on Slack.

## How it works
1. **Triggers**: Facebook Page and Instagram comment events, normalized to one schema.
2. **Guardrails**: ignores the page's own comments, non-"add" events and empty comments.
3. **Context**: fetches the post caption and the last 25 comments, so repeat questions get consistent answers.
4. **Agent** (Gemini via n8n AI Agent): returns structured JSON, `REPLY`, `SKIP` or `FLAG`. It uses a FAQ tool (sub-workflow reading a Google Drive PDF) and never invents facts.
5. **Router**: `REPLY` posts the answer, `SKIP` does nothing, `FLAG` sends a Slack alert with a recommended action.
6. **Error handling**: rate-limit-aware retries with backoff (max 3). Technical failures (failed step, error, IDs) go to a separate Slack alert from human-review alerts.

## Stack
n8n, Google Gemini, Meta Graph API (Facebook and Instagram), Slack, Google Drive.

## Setup
1. Import `comment-reply-agent.json` and `faq-knowledge-base-tool.json` into n8n.
2. Add credentials: Facebook Graph (App and API), Google Gemini, Google Drive, Slack.
3. In the FAQ workflow, set the Drive file ID of your FAQ PDF.
4. In the guardrail node, set your Page ID and Instagram Business Account ID.
5. Set your Slack channels for review and error alerts.
6. Configure the Meta app webhooks, then activate the workflow.

## Design decisions
- If the answer isn't in the thread or FAQ, the agent flags it instead of guessing.
- Complaints, legal, medical and order-specific questions always go to a human.
- Human-review and technical-error alerts are separate so the right person sees each.


## Known limitations / next steps
- Deduplication of retried webhooks.
- Logging every comment, decision and reply to a sheet or database.

## More of my work
- [smPostingAgent](https://github.com/bilalnadeem614/smPostingAgent): Telegram-triggered n8n workflow that posts to multiple platforms.

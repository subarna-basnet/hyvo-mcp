# Hyvo MCP: social media MCP server for Claude, ChatGPT and every AI agent

Hyvo is a remote **social media MCP server**. Connect it to Claude, ChatGPT, Cursor, Codex, Gemini or any MCP client, and your AI agent can plan, write, schedule and publish posts in your brand voice, read your analytics and keep every post behind your approval.

- **Server URL:** `https://api.gethyvo.com/mcp`
- **Transport:** streamable HTTP
- **Sign-in:** OAuth (API keys for CI and other headless use)
- **Networks:** Facebook, Instagram, Threads, X, LinkedIn, Bluesky, Mastodon, Tumblr, Dev.to and Lemmy
- **Tools:** 34, listed in the [tools reference](https://docs.gethyvo.com/mcp/reference/tools)
- **Website:** [gethyvo.com/mcp](https://gethyvo.com/mcp) · **Docs:** [docs.gethyvo.com](https://docs.gethyvo.com/mcp/connect)

You need a Hyvo account. Every plan starts with a [14-day free trial](https://app.gethyvo.com/signup).

## What your agent can do

- Write posts in your brand voice from Quill Memory (`get_brand`, `create_posts`)
- Schedule, queue or publish to every connected account (`schedule_post`, `publish_post`)
- Check a post before it is saved (`validate_post`)
- Make images and videos (`create_image`, `create_video`)
- Read analytics and top posts (`get_analytics`, `get_top_posts`)
- Suggest what and when to post next (`get_recommendations`, `get_best_times`)

When an Editor schedules or publishes, the post goes to approval first.

## Example prompts

- "Plan next week's LinkedIn and X posts from this blog post, in our voice, and save them as drafts."
- "Read CHANGELOG.md and schedule a release post on LinkedIn, Bluesky and Mastodon for tomorrow morning."
- "Which of last month's posts did best, and what should we post more of?"
- "Turn the photo I attached into an Instagram post and schedule it for our best time."

## Connect Hyvo to your AI app

### Claude (web and desktop)

Customize → Connectors → + Add → Add custom connector, paste `https://api.gethyvo.com/mcp`, keep OAuth and sign in. On Team and Enterprise, an owner adds it in Organization settings → Connectors. Full guide: [Claude MCP for social media](https://gethyvo.com/mcp/claude).

The same connector works in [Claude Duet](https://gethyvo.com/mcp/claude-duet) and [Claude Cowork](https://gethyvo.com/mcp/claude-cowork).

### Claude Code

```bash
claude mcp add --transport http hyvo https://api.gethyvo.com/mcp
# then run /mcp and sign in
```

Or install this repo as a plugin:

```bash
claude plugin marketplace add subarna-basnet/hyvo-mcp
claude plugin install hyvo@hyvo
```

Guide: [Claude Code MCP for social media posting](https://gethyvo.com/mcp/claude-code).

### ChatGPT

Plugins → + → Add custom MCP server, name it Hyvo, paste the server URL, keep OAuth and create it as a plugin. Write tools need Business or Enterprise/Edu; Pro is read-only. Guide: [ChatGPT MCP for social media](https://gethyvo.com/mcp/chatgpt). For dots, see [OpenAI Dots MCP](https://gethyvo.com/mcp/openai-dots).

### Codex

```bash
codex mcp add hyvo --url https://api.gethyvo.com/mcp
codex mcp login hyvo
```

Guide: [Codex MCP for social media](https://gethyvo.com/mcp/codex).

### Cursor

`.cursor/mcp.json`:

```json
{ "mcpServers": { "hyvo": { "url": "https://api.gethyvo.com/mcp" } } }
```

Guide: [Cursor MCP for social media](https://gethyvo.com/mcp/cursor).

### Gemini and Gemini CLI

```bash
gemini extensions install https://github.com/subarna-basnet/hyvo-mcp
# or
gemini mcp add --transport http hyvo https://api.gethyvo.com/mcp
# then run /mcp auth hyvo
```

In the Gemini app, add it under Settings → Connected Apps → Add a custom app. Guide: [Gemini MCP for social media](https://gethyvo.com/mcp/gemini).

### Grok Bot and Grok Build

Grok Bot: Connect apps → Add a custom connector, Remote HTTPS, with a Hyvo personal key as a Bearer header. Guide: [Grok Bot MCP](https://gethyvo.com/mcp/grok-bot). Grok Build: [Grok Build MCP](https://gethyvo.com/mcp/grok-build).

### OpenClaw

```bash
openclaw mcp add hyvo --url https://api.gethyvo.com/mcp --transport streamable-http
openclaw mcp login hyvo
```

Set `auth: "oauth"` on the server in your config. This repo also ships an OpenClaw skill in `skills/hyvo-social-media`. Guide: [OpenClaw MCP for social media](https://gethyvo.com/mcp/openclaw).

### Hermes Agent

```bash
hermes mcp add hyvo --url https://api.gethyvo.com/mcp --auth oauth
hermes mcp test hyvo
```

Guide: [Hermes Agent MCP](https://gethyvo.com/mcp/hermes-agent).

### More apps

- [Meta Muse](https://gethyvo.com/mcp/muse)
- [Manus](https://gethyvo.com/mcp/manus)
- [Perplexity Computer](https://gethyvo.com/mcp/perplexity-computer)
- [DeepSeek models in any MCP app](https://gethyvo.com/mcp/deepseek)
- Any other client: `npx -y mcp-remote https://api.gethyvo.com/mcp`

## Use a key instead of signing in

For CI, cron and anything without a person, make an [API key](https://docs.gethyvo.com/mcp/authentication#api-keys), keep it in an environment variable and send it as `Authorization: Bearer $HYVO_KEY`. A "Read and draft" key keeps automated runs to drafts only.

## Security

- OAuth sign-in; you pick the workspace and what the connection may do.
- Scopes and roles limit every tool. Removing Hyvo from an AI app doesn't revoke access: [revoke it in Hyvo](https://docs.gethyvo.com/mcp/authentication#revoke-access).
- Report a security issue to support@gethyvo.com. See [gethyvo.com/legal/security](https://gethyvo.com/legal/security).

## Support

support@gethyvo.com · [Privacy](https://gethyvo.com/legal/privacy-policy) · [Docs](https://docs.gethyvo.com/mcp/connect) · [gethyvo.com](https://gethyvo.com)

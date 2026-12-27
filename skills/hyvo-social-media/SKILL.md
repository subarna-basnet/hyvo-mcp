---
name: hyvo-social-media
description: Plan, write, schedule and publish social media posts through the Hyvo MCP server, in the user's brand voice.
---

# Hyvo social media

Use this skill when the user asks to write, plan, schedule or publish social media posts, or asks how their posts are doing, and the `hyvo` MCP server is connected.

If `hyvo` isn't connected yet, tell the user to add it:

```bash
openclaw mcp add hyvo --url https://api.gethyvo.com/mcp --transport streamable-http
openclaw mcp login hyvo
```

Setup guide: https://gethyvo.com/mcp/openclaw

## How to work

1. Call `get_workspace` and `list_accounts` to see the accounts and what this connection may do.
2. Call `get_brand` before writing, so posts match the user's voice.
3. Draft with `create_posts`. Save as drafts unless the user asks to schedule or publish.
4. Check each post with `validate_post`, then use `schedule_post` or `publish_post` only when the user asks.
5. For "what should I post" or "how did it do", use `get_recommendations`, `get_best_times`, `get_analytics` and `get_top_posts`.

When the user's role is Editor, scheduled and published posts go to approval first; say so.

Tools reference: https://docs.gethyvo.com/mcp/reference/tools

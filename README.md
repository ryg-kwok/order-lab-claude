# Order Lab for Claude Code

Order Lab's expert team for a one-person business, inside Claude Code: price an offer in three tiers, check a sales page, write and score first messages to buyers, reply to "How much?", and run a 5-minute Monday review.

## Install

In Claude Code:

```
/plugin marketplace add ryg-kwok/order-lab-claude
/plugin install order-lab@order-lab
```

This adds the Order Lab MCP server and six skills (forecast-my-idea, price-my-offer, review-my-page, first-10-messages, reply-to-how-much, monday-review). Claude uses them on its own when a request fits, or you can ask for them by name.

Just the tools, without the plugin:

```
claude mcp add --transport http order-lab https://en.order-lab.com/mcp
```

Setup for Claude, ChatGPT, Codex, Cursor, VS Code, Antigravity and Gemini CLI: https://en.order-lab.com/connect/

## What it is

The server runs Order Lab's own fee tables, pricing rules, message checks and graded research library. It doesn't call an AI model itself, and it doesn't store what you send. Free, no account.

`AGENTS.md` is a block you can paste into AGENTS.md or CLAUDE.md so other agents use the tools at the right moments.

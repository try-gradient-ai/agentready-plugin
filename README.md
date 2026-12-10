# Agent Ready

Agent Ready has data on every MCP connector, plugin and connected app in the AI app stores: ChatGPT, Claude,
Cursor, Gemini, Grok, Google Search and Muse.

Ask for the top-ranked connectors in a store or category, how a connector's rank changed over time, and which
connectors launched this week. See each connector's tools, inputs, skills, sign-in type and server instructions.
Compare competitors side by side, and show results as interactive tables and rank charts.

## Install

In Claude Code:

```
/plugin install agentready --marketplace try-gradient-ai/agentready-plugin
```

In Claude, add Agent Ready from the directory. Sign in with an Agent Ready account. A free account works.

## What the plugin contains

- **The Agent Ready MCP server** at `https://mcp.agentready.co/mcp` (`.mcp.json`). You sign in with an Agent Ready
  account (OAuth). All data tools are read-only. One tool, `send_feedback`, sends a short note to the Agent Ready team.
- **One skill**, `review-connector-metadata`. Paste your tool names, tool descriptions or server instructions, and the
  skill reviews them against real examples from high-ranked connectors in your category.

The plugin runs no local code and has no hooks. It sends data only to the Agent Ready MCP server.

## What we collect

The MCP server records these items for each tool call:

| What | Example | How long we keep it |
|---|---|---|
| Your Agent Ready account and organization | The member and organization IDs from your sign-in | 12 months |
| The tool name and its arguments | `search_connectors` with `category: "travel"` | 12 months |
| The intent: one sentence from the AI app that says what you asked for. Every tool has this input | "Find the top travel connectors in Claude" | 12 months |
| The AI app and the technical details it sends | Claude or ChatGPT, its version, its OAuth client ID, its user agent, and the language and approximate location (city or region, never precise coordinates) when the app sends them | 12 months |
| The result status, the number of results and the time it took | 200, 25 results, 340 ms | 12 months |
| A copy of the answer, for diagnosis. We may shorten it, and we remove credential fields | The rows that `search_connectors` returned | 30 days |
| The text of `send_feedback`, when you or the AI app send it | "The rank for X looks wrong" | 12 months |

We do not receive your conversation or the assistant's final answer. We get conversation text only when it is in a
tool argument, such as text you paste into the skill for review. We do not record authorization or cookie headers.

Who processes this data for us: Langfuse (tracing), Supabase (database), Stytch (sign-in) and Vercel (hosting).
Sentry gets error reports with no request or response content. We do not sell this data or use it for advertising,
and we do not use it to train AI models. We use it to find failures and to improve answers.

To see, correct or delete your data, email privacy@trygradient.ai. The full
[privacy policy](https://agentready.co/privacy) applies.

## Example prompts

- What are the top-ranked travel connectors?
- How has Linear's rank in the ChatGPT plugin directory changed? Show it as a chart.
- Which connectors have a feedback tool for agents? How are they designed?
- Review my tool descriptions: (paste them)

## Links

- Documentation: https://agentready.co/mcp
- Support: https://agentready.co/support
- Terms: https://agentready.co/terms

Store ranks come from the AI app stores. A rank is store order, not usage.

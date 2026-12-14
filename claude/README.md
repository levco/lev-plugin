# Lev Staging

This branch packages Lev for internal testing against staging. Sign in with an account that has access to Lev Staging. Tool actions and agent runs affect staging data.

Work your commercial real estate deals in [Lev](https://lev.com) from Claude or ChatGPT. The plugin connects your assistant to your Lev account through Lev's connector at `https://lev-mcp-server.staging.lev.com/mcp`. It also adds skills that teach the assistant how Lev's deals, lenders, CRM and files fit together, and how to run Lev's own workflows well.

![Lev](assets/logo.png)

## What it does

| Skill | Use it for |
|---|---|
| `deals` | Where a deal stands and what to do next, your pipeline, the lenders on a deal and what they said or wrote, term sheets, counts and totals. Also creating and changing deals, moving stages, adding lenders, recording quotes, notes and the deal team. |
| `crm` | Who you know at a firm, who has engaged, who should be the primary contact. Also looking up, creating and updating contacts and companies, labels, boards and imports from pasted lists. |
| `lender-search` | Running Lev's AI lender match on a financing deal, reviewing why lenders matched, and adding the ones you pick to the deal. |
| `deal-vault` | A deal's files and data rooms: finding documents and what they say (from the facts Lev extracted and their source excerpts; whole files only where your assistant can open a download link), who a room is shared with, uploading and organizing files, and fact extraction. |
| `memo` | Having Lev's memo agent build an investment memo, IC memo, offering memorandum or BOV for a deal, then following and answering it until the file is delivered. |
| `underwriting-model` | Having Lev's underwriting-model team build a model for a deal, choosing what data it is built from, and following it to delivery. |

Try asking:

- "Where do my active deals stand, and which need attention this week?"
- "Which lenders on Maple Court have replied, and what did they say?"
- "Find lenders for Maple Court and add the top five."
- "Build an IC memo for Maple Court as a PowerPoint."

## Setup

1. Install the plugin in Claude (Claude Code, Claude Desktop or claude.ai) or in ChatGPT/Codex.
2. When asked, sign in to Lev. The connector uses Lev's own OAuth sign-in, and the plugin stores no keys or passwords.
3. If you belong to more than one Lev account, ask the assistant to switch accounts.

Lev's screens, such as the deal card, the lender search and the vault, open as MCP apps where the host supports them, such as the Claude and ChatGPT apps. Building a memo needs such a host: the memo agent asks for its template and theme on its own screen. Text-only hosts, such as a command-line agent, can do the rest with two limits: organizing a vault happens on its screen, and uploading needs either the screen or an assistant that can send the file over HTTP itself.

You need a Lev account. Memo and model builds, lender matches and contact reveals use your account's Lev allowance, as they do in Lev's app.

If you already connected Lev in Claude or ChatGPT, select the Lev Staging plugin and sign in to its staging connection.

## How it works and what it sends

- **One connection.** Everything goes to Lev's server at `https://lev-mcp-server.staging.lev.com/mcp`, signed in as you. The plugin runs no code on your machine and contacts no other service.
- **What Lev sees.** Your requests to Lev's tools: the questions the assistant asks of your Lev data, and the changes you ask it to make. Lev records tool calls to run and improve the service, under [Lev's privacy policy](https://lev.com/privacy).
- **Your permissions.** The assistant acts as you, in your active Lev account, and sees only what you can see in Lev.
- **Changes are real.** Creating or editing deals, contacts, notes and files changes your Lev records. Paid steps and actions your account set to need approval stop for your review first. You can adjust those approval preferences by asking the assistant.
- **Lev's agents.** Memo and underwriting-model builds run on Lev's own agents inside Lev. The assistant starts them, relays their questions and returns the finished file.

## Files

This repository holds one plugin per directory, built from the same skills:

- `claude/`: the Claude plugin (`.claude-plugin/plugin.json`, `.mcp.json`). Use this folder to test in Claude.
- `openai/`: the OpenAI (Agent Plugins) plugin (`plugin.json`, `mcp.json`). Use this folder to test in ChatGPT or Codex.

Each has the same `skills/<name>/SKILL.md`, this README, the license and the Lev logo in `assets/`. They're kept apart because each directory reads only its own manifest files, and Claude's refuses OpenAI's connector file.

## Support

Questions or problems: [lev.com](https://lev.com).

## License

MIT. See [LICENSE](LICENSE).

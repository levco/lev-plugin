---
name: memo
description: "Use when the user wants Lev to build a memo document for a deal, as PowerPoint or Word, of any kind their templates support. Examples include an investment or credit memo, an IC memo, an offering memorandum or a BOV. Lev's memo agent builds it. This skill covers when to start that agent, how to follow the run, answer its questions and deliver the file, and how to handle follow-ups such as reopening or editing the memo."
---

# Memo

Lev builds memos with its own memo agent, which runs inside Lev, not in this conversation. It picks the template and theme, reads the deal's documents and Index, asks about gaps, generates the file, saves it to the deal and asks for its own build charge. Your job is to start it on the right deal, keep the user and the run talking, and hand back what it delivers. Don't write the memo yourself, and don't reanalyze or edit what it produces.

## When to start a memo run

- The user asks for a memo-style document about one of their deals, such as "build an IC memo for Maple Court" or "make an OM for this deal as a Word doc".
- A summary or briefing in chat is not a memo, so answer that yourself (see the deals skill). Start a run only when the user wants the document.
- An edit to a memo file that already exists is not a new build: see "Follow-ups" below.

## Before you start

0. **Check the host can show Lev's screens.** A memo build needs a host that displays MCP apps, the interactive screens a tool can open, as the Claude and ChatGPT apps do. The memo agent asks for its template and theme on its own card, and those options appear nowhere else. If this host cannot display MCP apps, and no tool here lists the template options, say so before starting: tell the user that building a memo needs an app that shows Lev's screens (or Lev itself), and don't start a run that cannot get past its first question.
1. **Resolve the deal.** A deal already settled in the conversation is the deal. If the user named a deal or property, look it up (see the deals skill). If they named none, or the match is unclear, call `open_deal_picker` and wait for their choice, or ask in chat where the host shows no screens. Don't start the run to pick a deal for you.
2. **No deal yet?** Suggest creating one first (see the deals skill), then come back to the memo.
3. **Facts matter more than files.** The memo agent reads the deal's Index. If the deal has no extracted documents, say so in one line. The user can upload and extract first (see the deal-vault skill) or let the agent work with what the deal holds and ask about gaps.

## Start the run

Call `start_agent_run` with:

- `agent`: `memo`;
- `request`: the user's request in their words, plus the format if they named one (PowerPoint or Word) and any choices they already made, such as the memo type or audience;
- `injected_context`: the resolved deal's id and title and a one-line overview. If files were uploaded to the deal for this memo, add their document ids and names, using only ids Lev returned.

Leave `conversation_id` out for a new memo. Pass the run's existing `conversation_id` to continue the same memo conversation later. Each start call begins real work, so never start the same build twice after an uncertain response: check with `get_agent_run` first.

Template names are picked on the run's card, unless a tool here lists the template choices with their exact ids. Never guess a template id.

## Follow the run

- Where the host displays it, the run shows its own live card with progress and questions. Don't call `show_agent_run` to refresh it; call that only if the user needs the card reopened.
- Check progress silently with `get_agent_run`, which returns the status, output, workspaces and pending questions. Check when the user asks, or at a natural pause. Don't poll in a tight loop: a memo build takes minutes.
- **Questions from the run** (template, theme, missing data, a research choice, approval of its build charge):
  - If the card shows the question, let the user answer there, and don't repeat it in chat.
  - If the host cannot show the card, ask the question in chat as the run phrased it.
  - Relay the answer with `answer_agent_run`, using the exact pending requirement id: `confirm` or `reject` for approvals, `provide_input` for requested fields and `provide_feedback` for open questions. Confirm an approval only on the user's say-so, and exactly as presented.
  - Some choices, such as the template and theme, are made on the card: the run's status lists the fields it wants but not the options. Never guess a template or theme id.
- **Research the run asks for** (such as sales or rent comps, sponsor background, or property photos): Lev's research agents are not reachable from here. Tell the user which items the run wants. They can supply what they have, which you pass back as their answer, or ask the run to continue without it. Never invent comps, sponsor history or photos.
- **Stopping:** call `cancel_agent_run` only when the user asks to stop. Don't start a replacement on your own.

## Deliver

- When the run completes, summarize the outcome briefly: what was built, its format, and that it was saved to the deal. Don't repeat the card's whole reply or file list. Keep its figures, links and stated limitations as given.
- To show the finished document, open it in its viewer with `open_office_document`, passing the exact `instance_id` the run returned as the workspace id. Don't reopen a document that is already showing. A link to the file is not the interactive document.
- If generation, saving or opening failed, report that as the run stated it. Don't rebuild unless the user asks.

## Follow-ups

- **Reopen the memo:** use the run's returned document (`open_office_document` with its instance id). No new build is needed.
- **Edit the memo file** (change wording, fix a number, restyle a slide): Open the document first with `open_office_document` (or reuse its open workspace): its result carries the document's edit target, meaning its app key, workspace id, document id, deal id and file hash. Start `office-edit-with-ai` with the user's change in `request` and that target in `injected_context`, and follow it the same way.
- **Rebuild:** start a new memo run only when the user asks for one.

## Rules

- Never start a memo run without a resolved deal.
- Never mention or estimate the build charge yourself: the run asks for it.
- Never re-run a failed build on your own.

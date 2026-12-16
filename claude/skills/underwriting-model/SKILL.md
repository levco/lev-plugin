---
name: underwriting-model
description: "Use when the user wants Lev to build an underwriting model for a deal, for example \"build an underwriting model\", \"UW model\", \"lender model\" or \"underwrite this deal\". Lev's underwriting-model team builds it. This skill covers resolving the deal, choosing what data the model is built from, starting the run, following it, and handing back the model. Changes to a model that is already built go to Lev's document-edit agent."
---

# Underwriting model

Lev builds underwriting models with its underwriting-model team, which runs inside Lev, not in this conversation. The team reads the deal (asset class, loan and transaction type) and its Index, asks its own questions, asks for its own credit charge, builds the workbook and saves it. Your job is to get the request ready, start the team on the right deal, keep the user and the run talking, and hand back what it delivers. Don't build or reanalyze the model yourself.

Every new model needs a deal.

## 1. Route the request

- **Any change to a model that is already built**, delivered in this conversation or saved to the deal, whether to its inputs, formulas, formatting or charts: this is an edit, not a new build, and the underwriting team declines edits. Open the document first with `open_office_document` (or reuse its open workspace): its result carries the document's edit target, meaning its app key, workspace id, document id, deal id and file hash. Start `office-edit-with-ai` with the user's change in `request` and that target in `injected_context`, and follow it as below.
- **The user's answer to a question the team asked:** relay it to that run with `answer_agent_run` (see "Follow the run"). Don't start a new run.
- **Anything else is a new build**, including one for a different deal, asset class, loan type or transaction type. Continue with step 2.

## 2. Resolve the deal

Use the first of these that applies:

1. A deal already settled in this conversation.
2. The user names a deal or property: look it up (see the deals skill). One match: use it. Several: ask which one, listing them by name and address, or use `open_deal_picker` where the host shows screens.
3. No deal named: offer the user's most recently updated active deals and ask which one.

If no deal matches, say that a model is built on a deal, and offer to create one (see the deals skill) or pick an existing one.

## 3. Choose the data source

Check whether the deal has extracted documents. Read its vault entries' extraction status, or its Index facts, with GraphQL (see the deal-vault skill).

- **Extracted data exists:** nothing to ask. Don't ask for asset class, loan type or transaction type, because the team reads them from the deal.
- **No extracted data, and the user has source files** such as a rent roll, T-12 or OM: offer to upload them to the deal and extract them first, which is recommended (see the deal-vault skill; extraction can cost allowance and follows Lev's approval). Once extraction has started, start the run and add `extract_attachments_to_index: true` to the request, the team's own flag for this case: it then waits for the facts instead of failing for lack of them. A workbook the user wants filled with the deal's data is not a source file: don't upload or extract it.
- **No extracted data and no files:** ask whether to build a blank template now or upload documents first. If they choose a blank template, add `bare_bones_confirmed: true` to the request. That is the team's own flag for a build without documents; without it, a deal with no Index facts fails instead of building. If they choose to upload first, stop here and start again at this step once the files arrive.

## 4. Start the run

Call `start_agent_run` with:

- `agent`: `underwriting-model-team`;
- `request`: the user's message in their words, plus the data-source choice from step 3 if there was one, and a loan or transaction type only when the user stated it;
- `injected_context`: the deal's id and title, and the ids and names of any documents uploaded to the deal for this request, using only ids Lev returned.

Don't add inferred classifications, document names or instructions for the team to ask the user anything. Each start call begins real work: after an uncertain response, check with `get_agent_run` rather than starting again.

## Follow the run

- Where the host displays it, the run shows its own live card. Don't call `show_agent_run` to refresh it; call that only if the user needs the card reopened.
- Check progress silently with `get_agent_run`, when the user asks or at a natural pause. A build takes minutes, so don't poll in a tight loop.
- **Questions from the team** (missing inputs, assumptions, approval of its credit charge):
  - If the card shows the question, let the user answer there.
  - If the host cannot show the card, ask in chat as the team phrased it.
  - Relay the answer with `answer_agent_run` and the exact pending requirement id: `confirm` or `reject` for approvals, `provide_input` for requested fields, `provide_feedback` for open questions. Confirm an approval only on the user's say-so.
- **Stopping:** call `cancel_agent_run` only when the user asks. Don't start a replacement on your own.

## Deliver

- The team's reply is the answer. Pass on its numbers, tables, links and file delivery as given, drop only notes about its own working steps, and add nothing of your own.
- To show the workbook, open it with `open_office_document`, passing the exact `instance_id` the run returned as the workspace id. A link to the file is not the interactive document.
- If the build failed, tell the user what the team said. Don't run the same build again unless they ask.

## Rules

- Never start a new build without a deal.
- Never mention or estimate the model's credit charge yourself: the team asks for it.
- Never re-run a failed build on your own.

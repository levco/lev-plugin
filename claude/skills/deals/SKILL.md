---
name: deals
description: "Use for anything about the user's Lev deals and the lenders on them. That covers a named deal, what to do next on it, \"my deals\" or a pipeline, and the lenders on a deal: their status, what they said or wrote, and which threads wait on the user. It also covers term sheets and quotes, counts and totals across deals, and changes: creating or editing a deal, moving its stage, archiving, adding lenders, changing a lender's status, recording a quote, notes and the deal team. Lender search, deal files, memos and underwriting models have their own skills."
---

# Deals

How a deal's records fit together in Lev, where the less obvious data lives, and the rules each kind of change follows. The schema gives the exact names: find them with `search` and `inspect`, then read with `execute_query` and change with `execute_mutation`.

## How a deal fits together

- A **deal** is one transaction the user is working: raising debt or equity, a sale or an acquisition. It carries its loan request, loan and transaction type, business plan, key dates, priority, next step and description. It has a **sponsor**: a company in the user's CRM, linked by its id and never by name. It usually has one or more **properties**, though a deal can have none. A property's type and subtype for this deal sit on the deal's link to that property, not on the property itself. A deal can also have other companies on it, such as equity, legal counsel or brokers. Its **team** holds the user's colleagues, the borrower side and third parties, told apart by role. It also has financing **expectations** (target leverage, rate, term, recourse), notes, documents and financials.
- **A deal's facts and figures** beyond its own fields live in its **Index**. These are values extracted from the deal's documents or entered by users, each traceable to its source. The Index can be searched by meaning as well as filtered. Search it before you answer a question about a deal's numbers. The deal-vault skill covers how facts come from files.
- A deal sits on one or more **boards**. Its **stage** is its position on a board, with one membership per board. The deal's status follows its financing board: you change it by moving the deal on that board, never by editing the deal. System boards, such as the financing or acquisition board, have fixed stages. Only custom boards take new stages. The user can keep more boards for other kinds of work, an acquisition or investment-sales process for example. A new board starts from one of Lev's ready-made boards (templates) when one fits the work, and comes with its stages; otherwise it starts empty and its stages are added after it is created. Read the existing boards first, so you don't create a second board for the same purpose.
- Each **outside party on a deal** has its own record, called a placement: whoever would provide the capital or take the other side, such as a lender on a debt raise, an investor on an equity raise or a buyer on a sale. This skill calls them lenders, the most common case, and the same rules hold for the others. A placement holds the party's company, the person the deal went to, a status, outreach and response dates, and whether the lender was removed. Removed lenders are history, so leave them out unless the user asks.
- **What a lender said lives in three places on that lender's record.** Read all three before you say nothing was recorded:
  - the feedback the broker shared, often the richest source and often with soft terms (`sharedNotes`);
  - the deal team's own notes, including the note a pass or negotiate writes (`internalNotes`);
  - the reasons recorded with a pass or archive, with their free text (`reasons`, `reasonsNote`).

  If one of them cannot be read, say so rather than treating it as empty. When each status change happened is in the record's status history (the deal team's workflow). The lender's own progression has a separate history.
- **What a lender wrote** is in Lev's own email thread for that lender record, not in the user's mailbox. It can be read at three levels:
  - the user's **inbox**: their lender threads across their active deals, newest activity first, each with its deal, lender, participants and last message. It covers only the most recently updated active deals and says when it left older ones out.
  - a **deal's own threads**, which also reach deals the inbox does not cover.
  - a **thread's emails**, newest first, in plain text. A long body is cut and flagged as truncated. Pages are numbered, so you can read several pages or threads at once.
- A **term sheet** is a lender's quote on that lender's record, anywhere from guidance to a signed term sheet. When a file was uploaded with it, that file is the term sheet's own document. Soft quotes that never became a term sheet usually sit in the shared feedback. Report them, labeled as soft.
- **What is pending on a deal, or what to do next**, is a judgment, not a list to look up. The deal itself carries only a count of pending actions, its next scheduled outreach and its checklist counts. Build the answer from three things: the deal (next step, key dates, which fields are still empty), its lenders (status and the feedback above) and their latest emails.

## Reading

- **Resolve the deal first.** A deal already settled in the conversation is the deal. Otherwise, look it up by what the user said and take a few results:
  - One match is the deal.
  - Several matches: answer for each when the question applies to each. Otherwise let the user pick, with `open_deal_picker` where the host shows screens, or by asking in chat.
  - No match: say so and offer to create it.
- **Resolve the people and companies the user names** (a sponsor, lender, teammate or contact) to their records, and link them by id. This holds for a read, a create and a change alike. A person can be a member of the user's account or a contact in the CRM, so look in both.
  - One near-exact match: use it without asking.
  - No match, or several: ask once and offer the close matches. For a company, also offer to create one by that name.
  - Never create a company without the user's yes. Search once more right before creating it, because someone may have created it in the meantime.
- **Choose the thread scope from the request.** For a named lender on a known deal, find that lender's record and read its own thread; a search across the inbox is not needed first. For all lenders on one deal, start from that deal's lenders or threads. Use the inbox for broad recent activity or follow-up triage across deals, and mention its coverage limit. Reuse a lender record or thread you have already found in this conversation.
- **Lists and counts.** Rely on a total only when the field exposes one, and read what that total covers. Never infer a total from the size of the page you got. Leave archived deals out unless asked. For "recent", "latest" or "this week", read deals and lenders newest first by last update and stop once rows fall outside the window. Never read every deal to find the recent ones.
- **The lenders on a deal, their feedback and quotes, who to press.** Read the deal's lenders with the lender, contact, status, dates, the three feedback sources and their term sheets. When asked what lenders said, quote them verbatim. Say "no feedback recorded" only after checking every feedback source for that lender.
- **Which lender threads wait on the user.** Page through the inbox and keep the threads whose last message came from someone other than the user. Compare the sender's address with the user's; the participants show each address's role. Read those threads' latest emails to say what is being asked. If the inbox says it left older deals out, say so.
- **What lenders wrote on a deal, or one lender across deals.** Read the deal's threads, or that lender's records across deals. Then read the emails of the threads the answer needs, in the same operation as the lender read where you can. Several lenders' emails are one GraphQL operation with one alias per lender, not one call per lender.
- **Reading emails.** For the latest message, or one already identified, read its body directly. Read headers first only when hunting for evidence in a long thread or triaging many threads. Fetch further pages or truncated sections when the question needs them. Return the relevant excerpts with sender and date.
- **A copy of a lender's term sheet.** Go through that lender's record on the deal to its term sheets and each one's document. A file's name in the vault does not say whose quote it is. To compare quotes side by side, `show_term_sheet_comparison` opens the comparison and returns the quotes in the deal's order.
- **A lender across deals.** Filter the lender records, or the notes, by that lender company.
- **Totals and splits** (by stage, loan type, state, sponsor, month or lender status). Use an aggregate only when its population, grouping and measure match the request. Otherwise page through the records and group them yourself, in code when the host offers it. A board's stage counts come from the board itself.
- **Needs attention.** Across active deals, look for signals such as:
  - close dates that have passed or are near;
  - pending actions, or outreach about to launch;
  - urgent or high-priority deals with no next step;
  - terms that have not moved;
  - lenders still reviewing with no reply in about two weeks.

  Say which signal flagged each deal.
- **Showing a deal.** When the user wants to see a deal rather than ask about it, `render_deal` shows its card.

## Creating a deal

A new deal needs a title. The user's side on the deal comes from the board unless the user states one. Derive both the way Lev's deal form does, and ask only when nothing gives them:

- **Title:** the name the user gave, else the property address as written, else the sponsor company's name.
- **Side:** what the user stated. A sponsor, borrower or owner is the sponsor side, a debt broker is a finance broker, and a lender is a lender. Otherwise leave it off, and the board the deal lands on supplies its default side. If Lev answers that the board has no default side, use the account's usual side (read it from the current user), and ask only when that is empty too.
- Never ask which board. Leave it out and Lev picks one of the account's deal boards, the financing board first; report the board the result names. Never ask for an optional field.
- Take every other detail the user gave: amounts, loan and transaction type, business plan, expectations and a property. A document or email the user supplied is the source of those details. If a property type or subtype the user gave does not match Lev's catalog, leave it off and say that field was not applied.
- If an active deal with the same name or address already exists (archived ones do not count), ask whether this is that deal before creating anything. If it is, put the new details on that deal.

If the message has no title, address or sponsor, ask one question, what the deal should be called, and nothing else.

Report the deal, its board and the side used, and offer to fill in the missing details as the one next step.

## Changing a deal

Report a change from what the mutation returns. Read the record again only when the result lacks a changed field or reports an error.

- **Fields:** send only the requested changes, following the input's documented update rules, and make sure unrelated fields and relationships are preserved.
- **Stage** ("move it to closed"): read the deal's board memberships and their stages, pick the stage, then move the deal using the **membership** id, not the deal's or the board's. Moving to closed needs a lender marked closed first. When Lev refuses, say what it needs and offer to do that.
- **New stage:** only custom boards take new stages. On a system board, offer a new custom board or a label instead.
- **Archive:** archiving ends the deal's campaign enrollments and revokes vault access, but does not change its stage. It can be reversed. Say which deals were archived.

## Lenders on a deal

After a change to a deal's lenders, say what changed and what it set off:

- Adding lenders puts them on the outreach list unsent. Nothing goes out until the user launches.
- Changing the lender's contact changes who sees the deal room and reroutes the conversation.
- A closed or in-closing status marks the lender as won and can move the deal's stage.

Where the schema takes a list, send a group of changes as one call.

- **Add lenders** from the user's own network. Find each company, and the person when one is named, in the CRM, skip lenders already on the deal, then add them all in one call. Adding takes the companies' and contacts' **shared** ids, not their CRM ids. Report added, already there and failed from the result. If the call itself errored, read the deal's lenders back, report from the record and name the error. Lenders from a Lev match go through the lender-search skill.
- **Change a lender's status.** A note sent with the status is kept only for a pass or negotiate. Save any other note as its own note on that lender's record. Archiving a lender revokes its document access. Say so when you report the change.
- **Record a quote.** The lender must be on the deal, so add it first if needed, then create the term sheet. A verbal quote is a soft quote. Mind the units the input describes: for example, rates and leverage are percents (6.5 means 6.5%), with a base rate the rate is the spread, term and amortization are in months, and amounts are in dollars. Terms are recorded as a term sheet, never as a note. When the term sheet needs a value the user did not give, ask for it, offering what the deal already holds. Mark a quote as winning only when the user says so.

## Notes and the team

- **Notes:** a note about one lender (what it said or did, a reply, a call) goes on that lender's record on the deal. A note about the deal as a whole goes on the deal. Note text is HTML. Never add mention markup: each mention emails and notifies that person.
- **Team:** only a member of the user's account can be added, and the account's member list carries the id the deal team takes. If someone is not a member, say so and offer to save them as a CRM contact instead (see the crm skill).

## Answering

- For a deal: where it stands in one line, then what was asked.
- For the lenders on a deal: a table of lender, contact, status, last activity and feedback.
- For a count: the number and what it covers.
- After a change: one line saying what changed, taken from the mutation's result.

## Rules

- Never invent a deal, lender, status, amount, date or quote.
- Never describe a feedback source you could not read as empty, and never infer a pass reason from a status alone.
- Never pass a sponsor's name into a deal. Resolve or create the company and pass its id.
- Act on what the user explicitly asked for, and ask only when something is genuinely unclear. Lev's own approval step applies to changes that need it.

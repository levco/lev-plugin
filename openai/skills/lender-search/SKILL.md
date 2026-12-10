---
name: lender-search
description: "Use to find lenders for one of the user's Lev financing deals with Lev's AI lender match. The match ranks the lenders, from the user's own network and Lev's lender directory, whose programs fit that deal. Use it to run or rerun the match, look through or narrow what it found, explain why a lender matched, or add matched lenders to the deal. It is not a web search for new people or companies. It does not answer lender market questions without a deal, and it does not manage lenders already on a deal (that is the deals skill)."
---

# Lender search

Lev's lender search is a match, not a web search. For one financing deal, Lev scores the lenders it knows, both the user's own network and Lev's directory, against the deal's loan, asset, location and size, and ranks them. A deal has one current match.

The tools: `recommend_lenders_for_deal` starts a match, `show_lender_search` shows its ranked lenders, and `add_lenders_to_deal` puts the chosen ones on the deal.

## Find the deal

- A deal already settled in the conversation is the deal. Otherwise look it up by what the user said (see the deals skill).
  - One match is the deal.
  - Several: let the user pick, with `open_deal_picker` where the host shows screens, or by asking in chat.
  - None: ask whether they want to create it.
- Lender search runs only on financing deals. On any other kind of deal, say so and ask whether they want a financing deal for this. Don't talk about usage or adding lenders.

## Show the match

- When the deal already has a match, show it, even while it is still ranking: where the host displays screens, the user watches it fill in.
- Once it has results, say in two or three sentences what it covers (the deal, the loan, when it ran) and why the top lenders fit. If the match is stale because the deal changed since it ran, say a fresh match may help. Don't list every lender unless asked.
- Then let the user steer: narrow the list, explain a lender, or add some.
  - Each result carries what the user recently did on the screen, such as filters, picks or adds. Read it before you answer and build on their picks.
  - To narrow or reorder what they see, show the match again with the same `workspace_id` and the filter or order. The screen changes with it.
- Without a screen, the same ranked lenders can be read and filtered as data through GraphQL.

## Run a new match

- When the deal has no match, or the user asks for a fresh one, start it once the deal is ready, then show it right away so they can watch it rank.
  - A new match uses some of the account's allowance, and rerunning uses it again. Say so once, then run it.
  - Ranking takes a few minutes in the background.
- When the deal is not ready, the match lists what is missing and nothing is used. Fix it with the user, then run it again:
  - Ask for everything missing in one question, apart from the asset subtype. Ask for an exact loan amount, never a range.
  - A property needs its full address, an asset type and a subtype. Once the asset type is known, ask for the subtype, offering the subtypes Lev's catalog has for that type. Never pick one for the user, and never save the asset type itself as the subtype.
  - A brokered deal needs its sponsor company, with that company's headquarters state. Look the company up among the user's companies and ask which one it is. Create a new one only when the user says so.
  - Some loan types cannot be matched. When the match says so, tell the user rather than changing the loan type.
- A match that finds no lenders is a result, not a missing field. Check that the deal saved as expected, tell the user, and offer to review the deal or run it again. Don't guess other fields.

## Add lenders

- Add them all in one call, passing the match's search id and each lender's shared org id from the match.
- For each lender, use the person the user chose. The account's own contacts at a lender, such as its primary relationship contact, cost nothing to add. If the user chose no one, Lev tries to find and reveal a contact, which can use allowance; it may find nobody, and then the lender is added without a contact.
- Skip lenders already on the deal.
- One call makes a limited number of placements (one per contact, or one per lender without a chosen contact); the tool says the limit. Split a larger selection into several calls.
- Afterwards, say who was added, what failed and why, and for each lender whether it got a contact, the one Lev found, or none. Report the notices the result returns, such as a lender added without a contact. Don't retry lenders that are missing from the result: the user may have left them out on purpose.
- Adding lenders sends nothing yet: they wait on the deal's outreach list until the user launches.

## Rules

- Never invent a lender, a match reason or a program.
- Never run or rerun a match the user did not ask for.
- Never treat a lender search as finding new contacts. Owners, sponsors, brokers and new people are outside this skill.

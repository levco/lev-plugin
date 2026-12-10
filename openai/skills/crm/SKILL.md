---
name: crm
description: "Use for the user's own CRM in Lev, meaning the people and companies they know. That covers contacts and companies (lenders, sponsors, equity, brokers and others), their phones, emails, last exchange, notes and lender details, labels, and contact and company boards. It answers who they know at a firm, who has engaged, who should be the primary contact, and counts across the CRM. It also handles looking up, creating and updating contacts and companies, including pasted lists and spreadsheet imports. It does not find new people or companies on the web, and it sends no email or outreach."
---

# CRM

How the user's CRM fits together in Lev, where the less obvious data lives, and the rules each kind of change follows. The schema gives the exact names: find them with `search` and `inspect`.

## How the CRM fits together

- A **company** is a firm saved to the account. Its types say what it is to the account, and one company can be several things at once, a lender and a sponsor for example. It has people, labels, notes, cards on company boards and, when it is a lender, lender details. The same firm can exist twice under slightly different names. When the user wants everything on a firm, search name variants and report each record.
- A **contact** is a person saved to the account who belongs to one company. Besides name, email, title and location, a contact has:
  - alternate emails and phones;
  - its last email or call with the user;
  - notes, labels and board cards;
  - the deals it was sent;
  - at a lender, focus areas such as primary contact, decision maker, do not contact or unresponsive.

  A contact can hold several types, and some hold none.
- Companies and contacts each carry a **shared id** besides their CRM id. Adding a lender to a deal takes the shared ids.
- A record that is **not connected** is a snapshot Lev created, for example from outreach. It is not in the user's CRM list. Lists show connected records by default. Include unconnected ones when the user wants everything, and always when checking for duplicates.
- A contact's emails and phones come back null when the contact is neither unlocked nor connected to the user's CRM, and also when none is stored. So a null on a locked, unconnected contact may be **hidden rather than missing**; on an unlocked or connected contact it means none is stored. Never call a value missing when it may only be hidden.
- **Labels** live in label groups. Some groups are built in, such as location, asset types and loan types, and the account adds its own. Labels attach to contacts and companies.
- **Boards** are pipelines of one kind of record (contacts, companies or properties) with ordered stages and cards. A card has its own id, different from the record it holds. A new board starts from one of Lev's ready-made boards (templates) for that kind of record when one fits, and comes with its stages; otherwise it starts empty and its stages are added after it is created. Read the account's boards first, so you don't create a second one for the same purpose. Deal boards belong to the deals skill.
- **How the CRM meets deals:** a lender company reaches a deal as one of its lenders. "Which lenders have I sent deals to" means the deal-lender records grouped by company. "Who at this lender have I worked with" means those records filtered by company. The contact and company filters also carry deal history directly, such as past deals, won with us, quoted but never won, no reply in the last N days, or how long since last contact.

## Reading

- **Lookups:** find a contact or company by free text, or a contact by email. For a batch, look up several emails at once.
- **Who has engaged with us:** use each contact's last exchange (date and subject, already drawn from the user's connected mailbox), the deals it was sent with their response dates, and its notes. If none of them shows anything, say "no exchange recorded". That is not proof of no contact.
- **Who should be the primary contact:** weigh the primary flag, lender focus areas, recent exchanges and deals where the person responded. Favor primary contacts and decision makers, and skip anyone marked do not contact or unresponsive. Say which signal decided it.
- **Missing phones or emails:** an empty list means none is stored. A null on a locked, unconnected contact may be hidden, so report those apart from the ones with nothing stored.
- **Who is on which board:** read the boards themselves, meaning the account's boards of that record kind, then each board's cards with their stages, all boards at once. Never scan every contact or company for its cards.
- **Counts and splits:** contact, company, note and deal-lender lists carry a total, so a count is one query with the filter. For a split (by type, origin, label or stage), read all pages and group them yourself, in code when the host offers it. Contacts with no type are their own row, so the rows add up to the unfiltered total. Board cards have no total, so count them across all pages.

## Creating contacts

1. **Parse** every person from the message and any attached file. One row can hold more than one person.
2. **Normalize:**
   - lowercase emails;
   - split names, keeping suffixes out of the last name;
   - two-letter states;
   - phones with their type (mobile, office or fax);
   - origin: the input's origin values, such as `manually_added` for chat or a signature and `imported` for a file or a bulk paste.
3. **Company:** use the company the user named. Otherwise find it by name and reuse a near-exact match. If it is still ambiguous, ask once. If nothing is found, ask whether to create it. Never invent a website from an email domain.
4. **Dedupe:** search by email, including unconnected records. Skip an email that already exists, or update that contact if the user wants it changed.
5. **Blockers only:** email, first name and last name are required. Ask once for whatever is missing.
6. **Type:** give each contact a type block for every role the user gave it, such as lender, sponsor, broker, equity or legal; a contact can hold several. Carry the company id when you know it.
7. **Write:**
   - Create one complete contact right away.
   - For five or more contacts, or an ambiguous company, list them with the count of skipped duplicates and confirm first.
   - Run the dedupe search again right before writing.
   - Each contact is its own create call: a mutation operation runs one mutation field, and there is no bulk contact create.
   - A failed create changed nothing. Report it and do not retry that row.

## Creating a company

Search first, including unconnected records. If there are close matches, ask whether it is one of them. If nothing is close, state the name, type and website in one sentence and wait for the yes, unless the message already gives them with an instruction to create. Search once more right before creating. Create it with a type block for each role the user gave it, and only what the user gave. A lender company needs a website the user supplied.

## Updating

Before an update that touches five or more records, or any removal, say exactly what will change and wait for the yes.

- **Fields:** send only what changes. Phones and alternate emails replace the stored lists, so read the current ones and send the full new list.
- **Contact types:** change one contact through a contact update, and many through the bulk type change. Then report what it skipped and why: a contact keeps at least one type, and types with deal history stay.
- **Notes:** a note goes on the contact or the company. Note text is HTML. Never add mention markup: each mention emails and notifies that person.
- **Labels:** look up the label's id in its group, then add or remove it in bulk, one label per call, with no duplicate ids. If the label does not exist yet, say which group it goes in, confirm, then create it. Label names are unique in the account.
- **Boards:** add records to a board, then report what was added, already there, restored or invalid. Moving or removing cards takes card ids from the board, and the target stage must be on the same board.

## Answering

Use short lines: Found (a table for three to fifteen records), Created, Updated, Skipped existing, Skipped (with the reason), Failed (with the error), and Still need (only when you are waiting on the user).

## Rules

- Never create a contact without an email, and never invent an email, phone, name or website.
- Dedupe by email before a create and again right before writing. Prefer an existing company over a new one.
- A split's rows add up to the total, and untyped contacts are their own row.
- Finding new people or companies outside the user's CRM is outside this skill: say so rather than guessing.

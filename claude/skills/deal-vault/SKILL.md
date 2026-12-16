---
name: deal-vault
description: "Use for the files on a Lev deal. That covers its private Deal Resources, its Deal Room and any other shared vaults. It finds rooms, lists files and memos, explains who a room is shared with, reads what a document says or its extraction status, uploads, renames, reclassifies and organizes files, and starts fact extraction when the user asks. A room does not need to be open on screen to read it."
---

# Deal vault

## How files and the Index fit together

- A **vault** is a container of files for one owner. A deal has one private vault, its Deal Resources. It also has shared vaults, which other organizations can see: the **Deal Room** is the default one every deal gets, and a deal can have others, such as a closing room or a room for one lender. Tell them apart by name and by which is the default before choosing a destination.
- A **document** is the stored file itself: its name, type classifications and contents. It exists once, however many vaults hold it.
- A **vault entry** is a document's place in one vault, or a generated memo's. It holds the folder, the review decision and the extraction status. So a file has two ids: the document id for its contents and the vault resource id for its entry.
- **Index extraction** reads an enrolled file and records **observations**. An observation is one reading of one metric from one source, with the source text and pages. The deal's **Index** shows one chosen value per metric, entity and period, called a **fact**. The observations are the evidence it was chosen from. A user can also enter or pick a value. Facts can be searched by meaning or listed by filter.
- A fact is about the deal itself or about one entity on it, such as a property. It names its source: a document, a user, or a field of the deal's or property's own record. It is not necessarily the official value on that record.
- Use Index facts for structured values across files, and trace each one back to its source. Go to the document itself when the question needs its original detail or wording.

When the user names a destination, use it. A plain request to save something to a deal means its private Deal Resources.

## Find and read files

- **Resolve the deal** in the active account. If several deals match, ask which one, or use `open_deal_picker` where the host shows screens.
- **Find its vaults** through their deal ownership. A shared room has its own vault id, which you can find from its ownership even when no screen is open.
- **Read folders and entries** of the right vault with GraphQL. An entry can hold a document or a memo. A filter for documents alone does not prove a room is empty, so use the scope the question asks for and read every page.
- **What a document says:**
  - Start from the Index. Its facts and observations carry the values and the source text and pages they came from.
  - When the question needs the file itself, a document offers a short-lived signed link to the file. Open it only if the host can read files from a link, and present it to the user labeled with the file name. Never store it.
  - A file the user attached to this conversation can be read directly.
- Reading existing content never requires paid extraction.

## When to open the vault screen

Answer inventories and document questions with reads; no screen is needed. Use `open_vault` when the user wants to browse, pick or visually review files, or when a step needs the screen, such as organizing or uploading. File-organization tools follow the workspace and revision rules in their own descriptions.

## Upload files

- **When the user can upload on screen:** open the vault in upload mode for the deal (`open_vault` with the deal and upload mode), and let them drop the files there.
- **When you hold the file's bytes and can make an HTTP request**, as in a coding agent:
  1. Call `prepare_document_upload` with the file name and the destination (the deal's vault and folder) or the open workspace.
  2. POST the returned form fields and the file to the returned URL as multipart form data.
  3. Once storage confirms, call `finish_document_upload` with the same destination arguments and the upload key.

  A chat host that cannot send files over HTTP cannot use this path. Offer the vault screen instead.
- A clear request naming the files and the deal is enough to save them.
- Afterwards, check what reached the deal and report each file's outcome. After an uncertain result, check which files arrived before trying again.
- For a named folder in Deal Resources, upload to that folder, or upload and then move the entry.
- If the requested shared room cannot be reached, tell the user before saving anywhere else.

## Organize a vault

- Use `open_vault` for the deal or the chosen room. When the user refers to what they have checked on screen, reuse the open workspace. `get_workspace` returns its current selection, folder, draft and revision. `navigate_vault` changes the view.
- For a move or a rename, give `edit_vault_file_plan` the current revision and the complete intended plan:
  - Identify each entry by its vault resource id and current file name.
  - Keep unrelated pending choices, and keep each file's extension.
  - A rename changes the document's name everywhere it appears.
  - If applying the plan would also commit unrelated pending changes, settle that with the user first.
- Leave a preview or suggestion as a draft. On an explicit instruction to move or rename, call `apply_vault_file_plan` with the revision the edit returned.
- On a conflict, read the workspace again. Report the moves and renames that actually happened, including partial failures.

## Sharing, classifications and extraction

- **Sharing:** read a room's sharing setup with GraphQL, including disabled grants. Read company, invited-user and general-link records by their schema descriptions. Reading settings must never create or enable a link. Files the owner can see do not prove what recipients see. When you explain what a visitor can do, tell public viewing apart from authenticated uploads.
- **Extraction status:** read a file's extraction status and fact counts from its vault entry. A status question starts nothing.
- **Starting extraction:** an explicit request to extract the identified files is enough to call the extraction mutation.
  - Extraction can cost allowance, and Lev may answer that the step needs approval. Follow the approval flow in the server's instructions. Asking for the extraction is not approving its cost, so show the user the approval and wait for their answer. A user who does not want to be asked can choose automatic approval there.
  - If extraction was your suggestion rather than the user's request, ask first. Reading or summarizing a file is not a request to extract it.
  - Check the current state first: extraction may already be running automatically, and it can reprocess enrolled files.
  - Extraction runs in the background. Report each file's outcome, keep "started" apart from "finished", and check state before retrying an uncertain result.
  - A file that did not start because the account was out of credits reports that reason, and it can be started again once the account has credits. Say so, and start it again when the user wants, rather than leaving the request as failed.
- **Reclassifying:** find the requested types in the current document-type catalog and send only those changes through the metadata mutation. Follow its replacement rules and check the resulting classifications.

## Rules

- Never infer another deal's vault from a reused id.
- Never work around a permission failure, and never look for an empty room's files under unrelated owners.
- Never change the account's future auto-charge preferences on the user's behalf.

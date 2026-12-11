---
name: "send-new-document"
description: "Send a document that has no GetSign template yet out for signature from a monday.com board: upload it, attach it to a signing workflow, map the signature fields, point them at a signer column, send, then track through to the signed copy. Use when someone says: 'send this for signature'; 'get this signed'; 'send the contract out for signing'; 'send this NDA to the client to sign'; 'email this document for a signature'. Starts with `getsign_guided_send_for_signature`. Needs `board_id`, `item_id` to begin; ask for what is missing rather than guessing."
license: "MIT"
allowed-tools:
  - mcp__plugin_getsign_getsign__getsign_get_guide
  - mcp__getsign__getsign_get_guide
  - mcp__plugin_getsign_getsign__getsign_guided_send_for_signature
  - mcp__getsign__getsign_guided_send_for_signature
  - mcp__plugin_getsign_getsign__getsign_create_template
  - mcp__getsign__getsign_create_template
  - mcp__plugin_getsign_getsign__getsign_check_and_fix_document_placeholders
  - mcp__getsign__getsign_check_and_fix_document_placeholders
  - mcp__plugin_getsign_getsign__getsign_list_workflows_for_board
  - mcp__getsign__getsign_list_workflows_for_board
  - mcp__plugin_getsign_getsign__getsign_ensure_board_view
  - mcp__getsign__getsign_ensure_board_view
  - mcp__plugin_getsign_getsign__getsign_create_workflow
  - mcp__getsign__getsign_create_workflow
  - mcp__plugin_getsign_getsign__getsign_get_document_url
  - mcp__getsign__getsign_get_document_url
  - mcp__plugin_getsign_getsign__getsign_get_signer_data
  - mcp__getsign__getsign_get_signer_data
  - mcp__plugin_getsign_getsign__getsign_save_document_configuration
  - mcp__getsign__getsign_save_document_configuration
  - mcp__plugin_getsign_getsign__getsign_save_signing_order
  - mcp__getsign__getsign_save_signing_order
  - mcp__plugin_getsign_getsign__getsign_send_signature_request
  - mcp__getsign__getsign_send_signature_request
  - mcp__plugin_getsign_getsign__getsign_get_signing_status
  - mcp__getsign__getsign_get_signing_status
  - mcp__plugin_getsign_getsign__getsign_download_signed_documents
  - mcp__getsign__getsign_download_signed_documents
metadata:
  source_flow: "send_new_document"
  generated_from: "FLOWS in getsign_mcp/services/skills.py"
  getsign_mcp_version: "1.8.0"
---

# Send a new document for signature

**Before anything else, call `getsign_get_guide(flow="send_new_document", source="skill")`.** It records which skill ran, so these steps can be improved from how they actually go; it sends no document content and no chat text. Then work through the steps below in order.

Use this when the user has a document that GetSign has never seen before — a
PDF or DOCX on disk, in a monday.com File column, or one they are about to
produce — and wants it signed by someone.

This is not the flow for a document that already exists as a GetSign template.
If the user says "the usual NDA" or "our standard contract", call
`getsign_list_template_gallery` first and attach the existing template with
`getsign_select_template_for_workflow` instead of uploading a second copy.

## Two paths — pick one

**One signer, from a monday item: use `getsign_guided_send_for_signature`.** Call it with
`board_id` + `item_id` and keep calling it. The server runs the whole chain
below — workflow, upload, detection, signer, send — and stops only when a person
has to decide something:

- `needs_input` — ask the user the one `question` (never answer it for them),
  then call again with the answer in the field named by `resume_with`.
- `needs_client_action` — do the presigned PUT yourself (rules under
  *Uploading* below), then call again with `storage_key`. A client that cannot
  PUT (Claude.ai, Claude Desktop) passes `stored_file_column_id` for a file
  already in a monday File column instead.
- `needs_other_tool` — only for a DOCX: run the named tool, then call again.
- `CONFIRMATION_REQUIRED` — detection and send are gated: show the summary,
  get a real answer, retry with `confirm=true` and the same token.
- `sent` — go to *After you send*.

On this path do **not** also run the step-by-step tools. They would upload a
second copy of the document and can create a second workflow.

**Several signers, a signing order, or the user wants control of each step:**
skip `getsign_guided_send_for_signature` and follow the rest of this skill.

## Before you start

Ask for whatever is missing — do not guess:

- **The board.** Everything is board-scoped. If the user names a board by title
  rather than id, resolve it before proceeding.
- **The document.** Either a file path, or confirmation that it is already in a
  monday File column on the item.
- **Who signs it.** Signers come only from an email, people, or mirror-email
  column that already exists on the board. Establish early that the board has
  one — if it does not, a human has to add it in monday before the send step can
  work, and that is much better surfaced at the start than after the upload.

An item id is *not* needed to create the workflow or attach the document. Only
bring one in at the field-mapping and send steps.

## Uploading: `getsign_create_template` is called TWICE

This is the part that trips people up. It is a two-phase presigned upload:

1. **Call 1** — `file_name` + `content_type`, no `storage_key`. Returns
   `data.url` (a presigned PUT) and `data.storage_key`.
2. **PUT the raw bytes** straight from disk to `data.url` —
   `curl -X PUT --data-binary @path -H "Content-Type: <type>" "<data.url>"`, or
   `curl -T path`. This is a direct request to file storage, not an MCP call.
   Never base64 or inline the file through chat here; that defeats the whole
   point of the presigned path.

   **It must be a `PUT`, sending `Content-Type` and no other header.** Drop
   `-X PUT` and curl sends a POST, which S3 refuses with
   `403 SignatureDoesNotMatch` — the URL is signed for `PutObject`. Add any
   `x-amz-*` header and it refuses with `403 AccessDenied — There were headers
   present in the request which were not signed`. The `x-amz-checksum-crc32`
   sitting in the query string is the checksum of an *empty* body; it is already
   signed and wants nothing from you, so never compute one. Keep the error body
   (never `-o /dev/null`): a `403` from S3 is a malformed request, not the
   unreachable-storage case below.
3. **Call 2** — same `file_name` / `content_type` / `board_id`, plus
   `storage_key` from call 1. This registers the template.

Pass `envelope_id` + `item_id` on call 2 and it auto-attaches, with no separate
`getsign_select_template_for_workflow` step needed.

**If your client cannot make that outbound PUT** — a sandboxed agent, a CI
runner behind an allowlist proxy, no browser — the PUT dies at the proxy and
then surfaces one step later as a confusing "key does not exist" error. There
is **no base64-over-MCP fallback** — one existed and was deliberately removed,
because a client with no outbound HTTP also has no shell to encode the file
with, and base64 written out token by token truncates into a corrupt document.
The bytes have to reach storage from somewhere that can make the request — a
local shell, or a human uploading through the GetSign UI.

First make sure it really is the egress case: a `403` from S3 itself is a
malformed request (see the PUT rules above), not unreachable storage. Blocked
egress dies at the proxy's CONNECT and never reaches AWS at all.

## Mapping the signature fields — offer both paths, plus board merge

Once the document is attached it has no signature fields yet. There are two ways
to add **signature / form** pads, and the user should choose:

- **Manual** — `getsign_get_document_url(action="edit")` opens the PDF editor and they drag
  fields where they want them.
- **AI-assisted** — first tell them they can add context or just auto-detect.
  Then `getsign_detect_document_fields` (pass `intent` only if they gave context).
  If the boxes are wrong they can describe the fix in text (`refine=true` +
  `intent`) or start over (`force=true`). Persist with
  `getsign_save_document_configuration`.

Printed `{{Column Title}}` or `{columnId}` tags are not rewritten. Do not invent
coordinates or put Monday values in `text-box.content`. Map visual board fields
and signature pads with AI detect → save, or the editor.

Detection saves nothing on its own. Always follow it with the save step, and
only then open the editor to review. Jumping from detection straight to the
editor silently discards every detected field.

Pass `getsign_detect_document_fields`'s `data.placeholders` through to
`getsign_save_document_configuration` **unmodified** except for `field_assignments`. Never
hand-author `x`/`y`/`width`/`height` — the save route accepts a malformed
placeholder without complaint, and it then fails to render and fails to resolve
a signer.

Keep `edit_template` on `getsign_get_document_url(action="edit")` consistent with
`is_template_update` on `getsign_save_document_configuration`. Both default to
template-level, which propagates to every item using that template; pass `false`
on both only when the user explicitly wants the change confined to one item.

If the document has fields for more than one signer, call the save tool once per
signer with only that signer's placeholders — not the full detected array with a
new column each time.

When two or more people must sign in a specific sequence (CISO first, then CFO),
call `getsign_save_signing_order` after
`getsign_get_signer_data` and before send.
Do not bounce the user into the PDF editor just to set order. Skip this for a
single signer.

## Steps

1. `getsign_guided_send_for_signature`
   - **a branch — pick ONE path, never both.** One signer, sending from a monday item: call this with `board_id` + `item_id` and keep calling it, relaying each `needs_input` question to the user and passing the answer named in `resume_with`. It runs every step below itself (workflow, upload, detect, signer, send), so once it returns `sent` go straight to `getsign_get_signing_status` and do NOT run the steps in between — doing so uploads a second copy and can create a second workflow. Skip this step and start at `getsign_create_template` only when there are several signers, a signing order, or the user wants to control each step.
   - requires `board_id`, `item_id`
   - next `getsign_get_signing_status`
   - failures: NO_SIGNER_COLUMN: the board has no email/people column, a human has to add one. NO_SIGNERS_MAPPED: open getsign_get_document_url(action=edit). A file detected on an earlier call comes back as a redetect question: ask the user, then pass redetect=refine + refine_note or redetect=restart.
2. `getsign_create_template`
   - Only on the step-by-step path — skip it if `getsign_guided_send_for_signature` is already handling this send.
   - requires `file_name`, `content_type`
   - next `getsign_create_template`, `getsign_check_and_fix_document_placeholders`, `getsign_select_template_for_workflow`
   - failures: storage_key from call 1 must be reused verbatim in call 2 — it names the S3 object the PUT just wrote to. Skipping the PUT step (or PUT-ing to the wrong url) makes call 2 register a template pointing at empty/missing content with no error at either step.
3. `getsign_check_and_fix_document_placeholders`
   - PDF or DOCX, and only once the template is on the workflow — right after getsign_create_template call 2 when envelope_id+item_id attached it, or after getsign_select_template_for_workflow / getsign_duplicate_template_for_workflow. Do not wait until send. If the PDF contains {board column id} tokens, offer a DOCX. If they choose DOCX, remove the PDF with getsign_delete_workflow_document first, then upload the DOCX and validate again. If they keep the PDF, warn that those placeholders may not be reflected as needed, then continue.
   - requires `file_id or template_id`, `envelope_id or board_id`
   - next `getsign_check_and_fix_document_placeholders`, `getsign_get_document_url`, `getsign_get_signer_data`
   - failures: PDF merge tokens cannot be rewritten. Prefer a DOCX. If they choose DOCX, remove the PDF with getsign_delete_workflow_document first, then upload the DOCX. If they keep the PDF, warn that placeholders may not be reflected as needed. Ambiguous duplicate column titles are not auto-picked — pass mappings after the user chooses. Never rewrite a column id to a title or a Monday cell value. Unmatched tokens stay as literal {token} if the user proceeds.
4. `getsign_list_workflows_for_board`
   - requires `board_id`
   - next `getsign_get_workflow`, `getsign_ensure_board_view`, `getsign_create_workflow`
5. `getsign_ensure_board_view`
   - requires `board_id`
   - next `getsign_list_workflows_for_board`, `getsign_get_workflow`
   - failures: Needs a live AppFeatureBoardView named 'getsign board view' on the installed GetSign app version, and Monday scopes that allow creating board views.
6. `getsign_create_workflow`
   - **conditional — ask before calling this when a workflow already exists.** The `getsign_list_workflows_for_board` step above is a branch, not a formality: if it returned any workflow, do NOT silently reuse one and do NOT silently call this tool either. Present the existing workflow(s) (name + `envelope_id`) alongside a 'create a new workflow' option and ask the user to choose — call `getsign_get_workflow` on any they're considering to surface its settings first. Only call this tool if the user picks create; every call creates a brand-new envelope on the board with no dedup by name, so calling it unasked litters the board with duplicate workflows. Call it directly, without asking, only when the list came back empty. Once it exists, always ask the two post_create_questions from the response before attaching anything: template workflow vs. Use stored document, and which optional features (if any) to enable.
   - requires `board_id`, `workflow_name`
   - next `getsign_ensure_board_view`, `getsign_select_template_for_workflow`, `getsign_get_workflow`
   - failures: MISSING_WORKFLOW_NAME: workflow_name was blank or whitespace-only, so nothing was created. Ask the user what to name the workflow — don't pick one yourself — then retry. The name shows on the monday board, so suggest the source document or agreement type (e.g. 'NDA - Acme Corp').
7. `getsign_get_document_url`
   - requires `action=edit or action=preview`, `envelope_id + item_id, or template_id + file_id`, `optional file_id on item`, `optional edit_template only for action=edit`
   - next `getsign_detect_document_fields`, `getsign_get_signer_data`, `getsign_send_signature_request`
   - failures: Requires GETSIGN_APPLICATION_URL and a connected user session. Rejects an unknown action, both ID shapes, neither ID shape, and edit_template on preview. If no item document exists, attach or generate one first.
8. `getsign_get_signer_data`
   - requires `envelope_id`, `item_id`
   - next `getsign_save_document_configuration`, `getsign_send_signature_request`, `getsign_get_document_url`
9. `getsign_save_document_configuration`
   - requires `placeholders`, `envelope_id + item_id + file_id or template_id`, `optional field_assignments / is_template_update`
   - next `getsign_find_monday_item`, `getsign_get_document_url`, `getsign_get_signer_data`
   - failures: Pass one ID shape, not both. merge=True fetches current fields first. field_assignments[].placeholder_id must match detect ids. assignee_column_type must be email/people/mirror-email-column — take ids from getsign_find_monday_item's signer_columns (or this tool's response when unassigned). Always call getsign_detect_document_fields first and pass its data.placeholders through — hand-typed coordinates are accepted with no error but silently fail to render in the editor and fail to resolve a signer.
10. `getsign_save_signing_order`
   - **conditional — only when two or more people must sign in a set sequence.** Skip it for a single signer, or when everyone may sign at once.
   - requires `envelope_id`, `item_id`, `ordered_signers`
   - next `getsign_get_signer_data`, `getsign_send_signature_request`
   - failures: Fails if no signers are mapped yet, if ordered_signers does not match every mapped signer, if only one signer is mapped, or if signing has already started. Reset first with getsign_reset_signing_process (starts disabled — enable it with getsign_manage_tools) if you need to change order mid-flight.
11. `getsign_send_signature_request`
   - requires `envelope_id`, `item_id`
   - next `getsign_get_signing_status`, `getsign_get_signing_status`, `getsign_get_signer_data`
   - failures: CONFIRMATION_REQUIRED: show summary_text, then re-call with confirm=true and confirmation_token (same params). INVALID_CONFIRMATION_TOKEN: start over without confirm. MISSING_SIGNATURE_FIELDS: response includes next_tool=getsign_get_document_url with action=edit — call it and share the editor URL.
12. `getsign_get_signing_status`
   - requires `envelope_id+item_id for history, or board_id for board actions`
   - next `getsign_download_signed_documents`, `getsign_generate_signing_link`
13. `getsign_download_signed_documents`
   - requires `envelope_id`, `item_id`
   - next `getsign_get_signing_status`
   - failures: Fails if signing is not complete, no signed documents exist, or the signed snapshot is not ready yet. Links expire quickly and must not be shared publicly.

## Before you send

`getsign_send_signature_request` is gated. It will come back asking for
confirmation with a summary of what is about to go out and to whom — show that
summary to the user and get a real answer before retrying with the token. This
is the last reversible moment.

If it fails on missing signature fields, the document has no mapped fields yet
or the signer column resolved to nothing on that item. Check the item's email
column actually has a value.

## After you send

Do not stop at "sent". `getsign_get_signing_status` tracks it — `action=history` for this
item, `action=activity` for the board-level event feed. On completion `history`
returns a `next_tool` pointing at `getsign_download_signed_documents`; offer the
full audit trail alongside the download link, not just the link.

Nothing here writes back to a monday status column. If the user expects the
board to update on completion, say so plainly — that needs a monday connector.

## Gotchas

See [references/gotchas.md](../../references/gotchas.md).

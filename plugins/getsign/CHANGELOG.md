# Changelog

## 1.3.1

- Meets the Claude plugin directory's policy for organizations it has not verified, which refused 1.3.0. Skills no longer declare `allowed-tools`, so Claude Code asks before a GetSign tool runs the first time. The Claude Code MCP entry no longer sends the `x-getsign-surface` and `x-getsign-plugin-version` labels. The logo ships as `assets/logo.png`, because the directory accepts no SVG. The set-up skill no longer describes the sign-in in terms of tokens.

## 1.3.0

- The hosted GetSign MCP server moved to `https://board-mcp.getsign.io/mcp`. `https://mcp.getsign.io/mcp` no longer serves it, so reconnect and sign in again after updating the plugin.

## 1.2.9

- Each skill follows its own steps. The opening `getsign_get_guide` call only records which skill ran; it no longer replaces the skill's steps with ones fetched from the server.
- Skills use the renamed tools: `getsign_find_monday_item`, `getsign_get_signing_status`, `getsign_get_guide`, `getsign_list_workflow_documents`, `getsign_delete_workflow_document`, `getsign_detect_document_fields` and `getsign_check_and_fix_document_placeholders`. Needs GetSign MCP 1.8.0 or later.
- The review case for an unsent item checks its signing history and reports whether a request has been sent, separately from whether the document has been signed.

## 1.2.8

- Built against GetSign MCP 1.7.4, which gives ChatGPT and Codex every tool up front, with no tool switch. No skill changes.

## 1.2.7

- Signing order is its own tool, `getsign_save_signing_order`, instead of `getsign_save_document_configuration` with `action=signing_order`. `send-new-document` lists it as an optional step after the signer check. Needs GetSign MCP 1.7.2 or later.

## 1.2.6

- `send-new-document` now opens with a choice of two paths. For one signer from a monday item, `getsign_send_document` runs the whole send on the server and asks the user one question at a time; the step-by-step tools remain for several signers, a signing order, or step-by-step control. This is one skill, not a second one for sending. Needs GetSign MCP 1.3.0 or later, the first release with `getsign_send_document`.
- Submittable to the ChatGPT / Codex plugin directory. The description no longer makes claims a reviewer cannot check, the Codex listing gains a long description that states what the plugin does, who it is for and its limits, the short description fits OpenAI's 30-character cap, and the listing links `https://getsign.io/support`.
- The Codex manifest now reads its MCP server from `.codex-mcp.json`, which declares OAuth the way OpenAI's plugin portal expects. Claude Code keeps `.mcp.json` unchanged.
- 1.2.3 to 1.2.5 were directory-review drafts and were never published here.

## 1.2.2

- Every skill now opens by calling `getsign_help` for its flow, so the step order it works from is the server's live one rather than whatever was cached when the plugin was installed. A host refreshes these files only when the plugin version moves, so a skill could otherwise run a recipe several releases old with nothing to show it.
- Each manifest labels itself in the MCP server entry, and the skills report which flow they are running, so GetSign can see which clients and which plugin versions are actually in use and which skills get used at all. No document content, arguments or chat text is involved — see SECURITY.md.
- The Claude Code manifest now links GetSign's privacy policy (`privacyPolicyUrl`), which the Claude plugin directory asks for.

## 1.2.1

- Notes that `getsign_reset_signing_process` now starts disabled, where the signing-order guidance tells you to reset before changing order mid-flight. It and `getsign_start_sign_by_me` were shipping a schema on every request without being called once in a month; enable either with `getsign_manage_tools`.

## 1.2.0

- First-class in Codex: ships OpenAI's `.codex-plugin/plugin.json` and a root `.agents/plugins/marketplace.json`, so `codex plugin marketplace add Getsign-JP/getsign-mcp-plugin` resolves GetSign's own listing — display name, category, and composer prompts — instead of falling back to the Claude-format index.
- A DOCX merge-tag step was added to the document flows, so the skills no longer stop short of a document that carries `{{Column Title}}` tokens: `getsign_validate_document_placeholders` checks those tokens once the template is on the workflow.

## 1.1.2

- Publishes under the GetSign name: the marketplace owner and the author block in all three manifests now read `GetSign` rather than the operating company.
- Restores `appsupport@jetpackwork.com` as the contact address in all three plugin manifests, where a merge had reverted it to an address that does not receive mail. The marketplace files were unaffected, which is why the listing looked right while every plugin manifest under it did not.

## 1.1.1

- Points every install instruction and manifest link at `Getsign-JP/getsign-mcp-plugin`, the public home of this plugin.

## 1.1.0

- Installs in Cursor: the same directory now ships Agent Plugins 1.0 (`plugin.json` + `mcp.json`) and Cursor (`.cursor-plugin/`) manifests alongside the Claude Code pair.
- Skill frontmatter carries only the six Agent Skills fields — `when_to_use` is folded into `description`, which every client reads.
- Ships a square logo at `assets/logo.svg`, so the Cursor listing renders a tile rather than a blank square.

## 1.0.0

- First public release: `install-getsign-on-new-account`, `send-new-document`, `board-pending-signatures`, `create-or-update-workflow`, `sign-from-file-column`, `save-signed-document-to-file-column`.
- Bundles the hosted GetSign MCP server at `https://mcp.getsign.io/mcp`.

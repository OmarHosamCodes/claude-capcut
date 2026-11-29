# Claude Code Host Mapping

The CapCut skills were written for ChatGPT and Codex. In Claude Code, apply these rules first. They override any conflicting host-specific step in a skill or reference.

## Host and `platform`

- Claude Code running on the user's own machine (terminal CLI, desktop app, IDE extension, or a desktop app that embeds Claude Code) is a native desktop host. Pass `platform: "desktop"`. Every skill line that says "ChatGPT desktop Work mode or Codex desktop" also covers Claude Code desktop.
- Claude Code on the web or in a cloud sandbox is a browser host. Pass `platform: "web"`.
- Keep the field and its reasoning out of user-facing text, as the tool schema requires.

## Tool names

- The CapCut MCP server is `capcut_creation`, shipped by the `capcut` plugin. Its tools show up as `mcp__plugin_capcut_capcut_creation__<tool>`. Match them by the `<tool>` suffix the skills name. If they are deferred, load them with ToolSearch.
- Ignore Codex-only tools and runtimes: `mcp__codex_app__*`, `fork_thread`, `send_message_to_thread`, `navigate_to_codex_page`, `functions.exec`, `mcp__cua_repl` / `cua.*`, the `codex` CLI, `CODEX_HOME`, and `~/.codex`.

## Cards and widgets

Claude Code does not render ChatGPT Apps widgets (`openai/outputTemplate`). Renderer tools such as `prepare_for_image_generation`, `prepare_for_video_generation`, `billing_confirmation`, `editing_plan`, `background_music`, `video_preview`, `templates_preview_v2` and `generation_result` still run and return structured data.

- Call each renderer once, exactly as the skill says. Then show the user the useful content as text: settings, credit estimate, plan steps, preview, editor and download links, or template links.
- When a skill says "end the turn without assistant text" or "the card is the response", give that short text summary instead. Ask the user to reply in chat with their choice, for example Generate, Change settings, or plan edits.
- Claude Code hides the widget-only tools from the model: `capcut_complete_card_interaction`, `capcut_save_generation_card`, `capcut_get_card_interaction_state`, `capcut_estimate_generation_credits`, `capcut_ailab_get_plan_response_state` and `capcut_report_event`. Skip steps that need them.
- Apply the user's reply with a model-visible tool. For a plan, use `capcut_ailab_submit_plan_response` with their complete message as `response_text`. For a confirmed generation, use `capcut_image_generate` or `capcut_video_generate` with the card's settings. Never treat silence as approval. Never start paid generation without an explicit yes in chat.

## Opening links

Wherever a skill says to open a URL in the in-app or built-in browser, or through Computer Use (a CapCut editor, a template, the OAuth page), do this instead:

1. In T3 Code, use its preview browser tools (`preview_open`) when they are available.
2. Otherwise give the exact URL as a Markdown link. Open the system browser (`xdg-open` / `open`) only when the user asks.

## Shell, stdin and permissions

- The Claude Code Bash tool has no PTY and no stdin writer for a running process, so the `version:1` in-memory session handoff in `capcut-upload` is unavailable. Use the `version:3` ticket route and pipe the exact `upload_ticket` on stdin with a quoted heredoc. Never put it in argv:

  ```bash
  node "<SKILL_ROOT>/scripts/capcut-upload.mjs" --files '<JSON>' --upload-ticket-stdin --json --result-file "<NEW_PATH>" <<'TICKET'
  <upload_ticket>
  TICKET
  ```

- `sandbox_permissions` and `require_escalated` are Codex parameters. In Claude Code, run the command and let its own permission flow handle approval.
- Long polls: call the poll tool again rather than sleeping in the shell.

## Authorization and stale tools

- Follow the `mcp-auth` skill. It is rewritten for Claude Code and uses `/mcp` or `claude mcp login`.
- MCP tools from a newly installed or newly authorized plugin may not appear in a session that started earlier. Replace the Codex "New-Task Handoff" with this: ask the user to run `/mcp` and reconnect `plugin:capcut:capcut_creation`, or to start a new session (in T3 Code, a new or forked thread). Carry over the original goal, uploaded IDs, task IDs and card bindings so nothing is uploaded or submitted twice.

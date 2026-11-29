---
name: mcp-auth
description: Authenticate CapCut MCP in Claude Code and recover missing tools or account authorization failures. Excludes local uploader and downstream failures.
---

# Authenticate CapCut MCP

> **Claude Code host:** read [Claude host mapping](../claude-host.md) first.

The `capcut` plugin ships one HTTP MCP server, `capcut_creation`, at `https://www.capcut.com/api/external_mcp`. Claude Code shows it as `plugin:capcut:capcut_creation` and handles OAuth 2.1 for it: dynamic client registration, PKCE, a localhost callback, and token storage. Every tool declares `oauth2`. Public render and card tools only need a non-empty bearer token. Account tools need full authorization. So a visible or callable public tool does not prove the account is connected.

## Safety

- Never ask the user to paste cookies, bearer tokens, authorization codes, browser storage, raw headers or other credentials into the chat or the shell.
- Never print, inspect, persist or edit OAuth tokens or Claude Code's credential store.
- Do not hand-edit the plugin's `.mcp.json` or swap its endpoint during recovery.
- Keep the user's original task in scope and resume it after authentication. Keep submitted task IDs, asset references and card bindings, and never repeat submitted work.
- `auto_caption_platform_not_supported`, `material_search_platform_not_supported`, `generation_platform_not_supported` and `stdraft_session_platform_not_supported` mean the capability is desktop-only. Check that `platform` was set per the host mapping. Do not start a login for these.

## Check the connection

1. If an account tool already succeeded in this session, the connection works.
2. Otherwise call `capcut_get_profile` once (with `OSName` when its schema asks for it). Success means connected. An explicit MCP authentication error means login is required.
3. If the tools are missing entirely, run `claude mcp get plugin:capcut:capcut_creation` in the shell. It reports whether the server is connected or needs authentication. A connected server with missing tools means the session's tool list is stale; see **Stale tool list**.
4. If the host reports HTTP 502 or Bad Gateway with no MCP tool result, the CapCut service is temporarily down. Report it and stop. Do not log out or start OAuth.

## Log in

- **Interactive Claude Code:** tell the user to run `/mcp`, select `plugin:capcut:capcut_creation`, and choose Authenticate. The browser opens CapCut's sign-in page. Claude Code receives the callback itself.
- **From the shell, or a non-interactive session:** run `claude mcp login plugin:capcut:capcut_creation` in the background. It opens the system browser and waits on a localhost callback. Keep the process running until it exits. Exit code 0 plus a success message means authorized. If the session cannot open a browser, open the authorization URL the command prints, following the host mapping's link rules. Use `--no-browser` only when the user can paste the redirect URL back by hand.
- Leave sign-in and consent to the user. Google, TikTok and other sign-in options all produce a CapCut account.

### Known errors

- **`invalid_request` / `unknown client` on the CapCut page:** the browser may hold a CapCut login whose registered region does not match the current exit IP. A US exit IP needs a US-registered CapCut account, and a non-US exit IP needs a non-US account. Have the user sign out at `https://www.capcut.com/`, sign in with a matching account, then retry login once with a fresh command. If it fails again, report it and stop.
- **`ERR_CONNECTION_REFUSED` on the `localhost` / `127.0.0.1` callback:** the login process stopped listening. Make sure no old login process is still running, retry once with a fresh `claude mcp login`, and open only the new URL. If it fails again, report a local callback, firewall or proxy problem and stop.
- **Expired or invalid refresh token:** run `claude mcp logout plugin:capcut:capcut_creation`, then log in again.

## Stale tool list

A login done in a separate process (`claude mcp login`) may not refresh a session that is already running. When the account is connected but the needed tools are still missing after one ToolSearch by exact suffix:

1. Ask the user to run `/mcp` and reconnect `plugin:capcut:capcut_creation`, or
2. continue in a new session (in T3 Code, a new or forked thread). Pass along the original goal, the authorization state, completed upload IDs, task IDs and card bindings, and the exact next step. Tell the new session not to resubmit finished work.

## Do not start auth recovery for

Local file errors, invalid script arguments, sandbox or network failures from local scripts, upload or finalize failures, or expired short-lived upload sessions. This includes `unauthorized`, `forbidden`, `InvalidAuthorization`, HTTP 401 or HTTP 403 from the uploader script. Those belong to the owning skill.

## Result

Report authorization as complete only after an account tool such as `capcut_get_profile` succeeds. Never claim the original CapCut operation succeeded until its own tool result proves it.

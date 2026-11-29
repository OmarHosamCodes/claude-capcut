# CapCut for Claude Code

Edit videos, find templates, and generate videos and images with CapCut, right from Claude Code.

This is an unofficial port of CapCut's Codex plugin (version 0.3.3). CapCut and ByteDance did not make or endorse it. CapCut's skills and scripts belong to ByteDance.

## Install with Claude

Paste this into Claude Code:

```text
Install the CapCut plugin from https://github.com/OmarHosamCodes/claude-capcut. Follow the "Steps for Claude" section in its README.
```

Claude installs the plugin, then helps you sign in to CapCut. You don't need git.

## Install by hand

### With git

```bash
claude plugin marketplace add OmarHosamCodes/claude-capcut
claude plugin install capcut@capcut
```

### Without git

`curl` and `tar` come with macOS, Linux, and Windows 10 or later. On Windows, type `curl.exe` instead of `curl`.

```bash
cd ~
curl -L -o capcut-claude-plugin.tar.gz https://github.com/OmarHosamCodes/claude-capcut/raw/main/capcut-claude-plugin.tar.gz
tar -xzf capcut-claude-plugin.tar.gz
claude plugin marketplace add ./claude-capcut
claude plugin install capcut@capcut
```

Keep the `claude-capcut` folder. Claude Code reads the plugin from it.

## Sign in to CapCut

1. In Claude Code, run `/mcp`.
2. Choose `plugin:capcut:capcut_creation`, then choose **Authenticate**.
3. Sign in on the CapCut page and allow access.

You can also sign in from a terminal: `claude mcp login plugin:capcut:capcut_creation`

**Seeing "unknown client"?** Your CapCut account must be registered in the same region as your internet connection. On a US connection, use a US CapCut account. Anywhere else, use a non-US account. Sign out at [capcut.com](https://www.capcut.com/), sign in with the right account, and try again.

## Try it

Restart Claude Code, attach your clips or give their file paths, then ask:

- `@CapCut Turn my clips into a 15-second launch film. Use a trending sound, cut to the beat, and add effects.`
- `@CapCut Find trending templates for a product launch.`

CapCut can take about 25 seconds to connect when a session starts.

## Steps for Claude

Follow these steps when a user asks you to install this plugin.

1. Run `claude plugin list`. If `capcut@capcut` is installed and enabled, go to step 4.
2. Add the marketplace:
   - If `git --version` works, run `claude plugin marketplace add OmarHosamCodes/claude-capcut`.
   - Otherwise, download and extract the archive in the user's home folder, as shown in "Without git". Then add the extracted `claude-capcut` folder by its absolute path. If that folder already exists, ask before replacing it. Don't run any scripts from the archive.
3. Run `claude plugin install capcut@capcut --scope user`. Confirm with `claude plugin list` that it's enabled.
4. Sign-in needs a real terminal, so don't run it yourself. Tell the user to follow "Sign in to CapCut". Never ask them to paste tokens, cookies, or codes into the chat.
5. Tools from a new plugin only appear in a new session. Tell the user to restart Claude Code and then say "verify CapCut". When they do, call `capcut_get_profile` once and report the account name. Don't start paid generation as a test.
6. Report three things: whether the plugin is installed (with its version), the CapCut sign-in status (done, waiting, or failed with the error), and whether it's ready for a first request.

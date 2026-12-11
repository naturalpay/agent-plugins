# Natural

Connect your AI coding agent to [Natural](https://natural.com) - send and request
money, manage agents and customers, and check balances and transactions, from
Claude Code, Codex, or Cursor. Auth is OAuth; you'll be prompted to sign in on
connect.

## Install

### Claude Code

```text
/plugin marketplace add naturalpay/agent-plugins
/plugin install natural@natural
/reload-plugins
/mcp
```

Select `natural`, then authenticate when prompted.

### Codex

```text
codex plugin marketplace add naturalpay/agent-plugins
/plugins
```

Open the plugin directory, install `Natural`, and authenticate when prompted.

### Cursor

Install `Natural` from the [Cursor marketplace](https://cursor.com/marketplace),
then authenticate when prompted.

The MCP endpoint is `https://mcp.natural.com`.

## OpenAI submission package

The OpenAI package uses `.codex-plugin/plugin.json`, `.mcp.json`, and
`assets/icon.png`. Its version is independent of the Claude and Cursor manifests.
The `com.openai` extension declares the existing CIMD OAuth configuration; it
does not change the hosted server's authentication or tool behavior.

Build a fresh draft archive from the repository root:

```bash
archive="$(mktemp -d)/natural-openai-0.1.8-DRAFT.zip"
(cd plugins && zip -X "$archive" natural/.codex-plugin/plugin.json natural/.mcp.json natural/assets/icon.png)
unzip -l "$archive"
```

The archive must contain only those three files under one `natural/` directory.
Do not include the other marketplace manifests, root `mcp.json`, private app
bindings, or credentials.

This package is a draft. Its five positive and three negative review cases have
not been run. Reviewer access, funding, case execution, and the demo recording
are deferred together. Verified publisher details, country availability, and
the demo URL remain unset. Finish those items before submission, add the verified
recording URL to `extensions.com.openai.review.demo_recording_url`, and rebuild.
Reviewer credentials belong only in the portal's secure review fields.

References: [OpenAI packaging](https://developers.openai.com/plugins/build/plugins)
and [submission](https://developers.openai.com/plugins/deploy/submission).

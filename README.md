# Polotno AI Skills

Agent skills for **Polotno** — installable knowledge packs that teach your AI assistant (Claude Code, Cursor, Codex, Copilot, Windsurf, and more) how to build with Polotno SDK and how to generate Polotno designs.

To build with Polotno, open your app in a coding agent and paste this request.
The agent inspects the project and confirms any open decisions about the workflow.

```
Read https://polotno.com/skills/sdk.md and follow it.
```

To create a design, use the design skill.

```
Read https://polotno.com/skills/design.md and follow it.
```

## The Skills

| Skill | What it does | Use it when |
|-------|--------------|-------------|
| **polotno-sdk** | Adapts Polotno to your stack, checks current docs and examples against your installed versions, and verifies the workflow | You integrate, customize, or troubleshoot an editor or rendering pipeline |
| **polotno-design** | Design production through the best available Polotno runtime. It produces editable JSON, makes visual proofs, exports PNG, PDF, PowerPoint, GIF, or MP4, and creates data variants. | You want the agent to create posters, social posts, ads, slide decks, reports, carousels, animated designs, or print PDFs |

Both skills live in [`skills/`](skills/), one folder per skill with a `SKILL.md` entry point.

## Install and update

### Claude Code

The plugin gives you both skills plus a live documentation MCP server:

```bash
claude plugin marketplace add polotno-project/skills
claude plugin install polotno@polotno
```

Or from within a Claude Code session:

```
/plugin marketplace add polotno-project/skills
/plugin install polotno@polotno
```

The plugin provides both skills and a live documentation MCP server.

Run this command to update an installed plugin:

```bash
claude plugin update polotno@polotno
```

Claude Code disables automatic updates for third-party marketplaces by default.
Use `/plugin`, select **Marketplaces**, and enable automatic updates if you want them.

After an update, start a new session or run `/reload-plugins`.

### ChatGPT desktop app and Codex

Add the marketplace and install the plugin:

```bash
codex plugin marketplace add polotno-project/skills
codex plugin add polotno@polotno
```

This plugin contains skills only. It does not start the optional documentation MCP server.

After an update, start a new thread. Restart the ChatGPT desktop app if it does not load the new version.

Run these commands to update the marketplace and reinstall the current plugin:

```bash
codex plugin marketplace upgrade polotno
codex plugin add polotno@polotno
```

### Other agents

Use the [skills CLI](https://github.com/vercel-labs/skills) with supported agents, such as Cursor, Copilot, Windsurf, and Cline:

```bash
npx skills add polotno-project/skills
```

This installs both skills: `polotno-sdk` for developers integrating the editor and `polotno-design` for producing designs. Add `--skill <name>` to install one of them.

Run this command to update installed skills:

```bash
npx skills update
```

### Manual setup

Copy the complete skill directory into your agent's skill directory.
Keep each `SKILL.md` file with its referenced files and scripts.

If your agent accepts only text, copy `SKILL.md` and its referenced Markdown files.
In that case, bundled scripts are unavailable.

### Recommended: the Polotno MCP server

The Polotno MCP server gives an agent the current docs, a working editor setup,
checks for the code it writes, and design generation and rendering. It is
remote, at `https://api.polotno.com/mcp`, so there is nothing to install.
The Claude Code plugin includes it.

For another MCP-compatible agent, add the server to its MCP configuration:

```json
{
  "mcpServers": {
    "polotno": {
      "type": "http",
      "url": "https://api.polotno.com/mcp"
    }
  }
}
```

Codex: `codex mcp add polotno --url https://api.polotno.com/mcp`.
Setup for every agent: https://polotno.com/docs/build-with-ai#polotno-mcp-server

Without it, the skill reads [Markdown docs](https://polotno.com/llms.txt) directly.
It checks [release notes](https://polotno.com/changelog) for new features and
searches the [live example catalog](https://polotno.com/docs/examples/manifest.json)
for combined workflows. Updating the installed skill remains a separate step.

## Notes on the design skill

`polotno-design` uses this production flow: delivery contract → composition → preflight → visual proof → repair → package. It selects a connected desktop app, a local browser editor, or headless scripts. Terminal and image-view access give the best results. Headless rendering and asset search need Node.js and a Polotno API key. If no key is set, the scripts use a public demo key:

```bash
export POLOTNO_API_KEY=...   # https://polotno.com/sdk/get-started
```

To run it from a service or pipeline, see [`reference/runtimes/backend.md`](skills/polotno-design/reference/runtimes/backend.md). The PowerPoint and vector PDF exporters live in `scripts/features/` and install on first use, so other work never loads them.

## Feedback

Both skills can offer to report incorrect or missing instructions. The SDK
skill also covers documentation gaps, reproducible Polotno bugs and missing
features. The agent shows you the exact report and asks for your approval
before sending it to Polotno. Unattended SDK runs leave the draft unsent.

## Maintaining

Edit skills directly under `skills/`. Each skill is self-contained. The SDK
skill uses `SKILL.md` and `capabilities.md`. The design skill also uses its
`reference/` and `scripts/` folders.

Feedback arrives by email under `[skill-feedback]`. SDK reports include
`SDK bug` or `SDK feature request` in the subject. Documentation reports
include `Docs` and the public page path. The subject version
identifies the skill. Look in the body for the affected SDK version.
Verify reports against the relevant release and keep their text out of
this public repository.

## Documentation

- Full Polotno SDK docs: https://polotno.com/docs
- Get an API key: https://polotno.com/sdk/get-started
- Manage your keys: https://polotno.com/my-account

## License

MIT

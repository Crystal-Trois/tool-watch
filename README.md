[Français](README.fr.md)

# Tool watch

A Claude Code plugin that looks out for new tools for your own projects. Every week, Claude goes through your project folder, searches for skills, plugins, MCP servers, libraries and services that could serve them, and puts 6 to 10 checked proposals on a private page on claude.ai.

For each one you click **Deep dive** or **Reject**. A deep dive is a detailed analysis (where it fits in your project, price, risks, recommendation), written by a daily task. Rejected items never come back, and your notes steer the next runs.

Claude installs, buys and configures **nothing**. It proposes, you decide.

Built by [Crystal Trois](https://crystal-trois.com), an AI transformation advisory firm working with investment funds, business leaders and executive committees.

Our other work:

- [Ideat-IA](https://ideat-ia.com): decision support from a panel of experts played by several AI models
- [Partie Adverse](https://partie-adverse.com): prepares an out-of-court settlement, with AI models confronting both sides of a dispute
- [Accessibility Sentinel](https://accessibility-sentinel.com): digital accessibility research and audits (RGAA and WCAG)
- [Tradeshow Video Player](https://video-player.crystal-trois.com): stand-alone video player for trade shows, museums and lobbies
- [Listen AI Pro](https://listen-ai-pro.com): meeting transcription with the AI of your choice

## Requirements

- The **Claude desktop app** (Code tab) with a claude.ai subscription that includes Artifacts.
- Web search. The `gh` CLI is recommended.

## Install

```bash
claude plugin marketplace add Crystal-Trois/tool-watch
```

```bash
claude plugin install tool-watch@tool-watch
```

Then open a new session in the Code tab and write:

> Set up the tool watch

Claude asks a few questions (language, projects folder, interests, schedule), then creates your settings in `~/.tool-watch/`, your private page and two scheduled tasks.

**Then switch both tasks to the Auto permission mode** (open the task, Edit). In the default mode a run waits for your approval and can fail. Claude will not change this for you.

## Good to know

- Scheduled tasks run while the Claude app is open; a missed run starts at next launch.
- Each weekly run does many web searches and counts against your plan's usage.
- Auto mode lets the tasks act without asking. They read web pages: the skill tells Claude to treat them as data and to install nothing, but no instruction is an absolute guarantee. Read what you allow.

## Update

```bash
claude plugin marketplace update tool-watch
```

```bash
claude plugin update tool-watch@tool-watch
```

## Privacy

The plugin contains no personal data. Your settings and project inventory stay in `~/.tool-watch/`. Proposals, decisions and project names with their themes are stored in your page's database on claude.ai, visible to you only unless you share it.

## License

MIT

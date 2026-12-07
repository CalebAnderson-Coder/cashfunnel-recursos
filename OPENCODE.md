# OPENCODE: OpenCode, the free and open-source alternative to Claude Code

Keyword: **OPENCODE**

> Resource for the video about OpenCode. Jonathan / Ai.SystemsByJon, 6 Dec 2026.

**OpenCode** is a **free, open-source** AI coding agent ([MIT license](https://github.com/anomalyco/opencode/blob/dev/LICENSE)). It works like Claude Code: you describe what you want, and it reads your project, writes code and runs commands. It runs in your terminal, as a desktop app (macOS, Windows, Linux), on your phone, or from your own scripts. It comes with a set of **free models** (no account needed), and you can also plug in 200+ other providers or the subscriptions you already have.

**Heads up before you start (checked 6 Dec 2026):** which models are free has changed since the video's script was written. Today, **Kimi, MiniMax and GLM are available in OpenCode but they are paid** (per token, on OpenCode's own price table). The free models right now are OpenCode's "stealth" (unreleased) models, such as Big Pickle, Tinsel Alpha, Tidepool Alpha, Seaglass Alpha and Iceman, plus DeepSeek V4.1 Flash Free, MiMo-V2.6-Flash Free, Nemotron 3.5 and a few others. All of them are free **for a limited time**, so the list keeps changing. Check the live list (link below) before you pick one.

**The sources (checked 6 Dec 2026, America/Chicago):**

- Official site: [opencode.ai](https://opencode.ai/) ("The open source coding agent… Start with free models or bring any of 200+ providers").
- Repo: [github.com/anomalyco/opencode](https://github.com/anomalyco/opencode) (the old address github.com/sst/opencode redirects here). About 231k stars, 31.7k forks, MIT license, latest release v2.4.5 on 6 Dec 2026.
- Install docs: [opencode.ai/docs](https://opencode.ai/docs/)
- Models and prices, including the free list: [opencode.ai/docs/console/models](https://opencode.ai/docs/console/models/) (sections "Pricing" and "Free models")
- Features: [TUI and commands](https://opencode.ai/docs/cli/tui/) · [custom commands](https://opencode.ai/docs/commands/) · [MCP servers](https://opencode.ai/docs/mcp-servers/) · [skills](https://opencode.ai/docs/skills/) · [agents and sub agents](https://opencode.ai/docs/agents/)
- Downloads: [opencode.ai/product](https://opencode.ai/product) (opencode.ai/download redirects here)
- Not my product, and I'm not affiliated with OpenCode. Install it only from opencode.ai or the official repo. If something changes, the site and the docs win.

## What it does (and what it doesn't)

- **A coding agent in your terminal or on your desktop:** you chat with it, and it edits files, runs shell commands and builds your app inside your project folder.
- **Models:** comes with free models (no account needed). You can also connect 200+ providers, local models, or log in with ChatGPT Plus/Pro or GitHub Copilot. OpenCode Go, their optional plan, starts at $10/month.
- **The features you'd expect:** slash commands (/new, /sessions, /models, /agents, /undo, /redo, /editor) plus your own custom commands, MCP servers, agent skills (SKILL.md files), custom agents and sub agents, permissions, and undo/redo.
- **It is not Claude Code.** It is a separate open-source project. Unless you connect Claude yourself (paid), the model doing the work is not Claude.

## How to use it (2 paths)

### A. The desktop app

1. Go to [opencode.ai](https://opencode.ai/) and click **Download** (macOS, Windows or Linux).
2. Open the app and pick your project folder.
3. Choose one of the free models and describe what you want to build.

### B. One command in your terminal

1. Install it (macOS / Linux):

```sh
curl -fsSL https://opencode.ai/v2/install | bash
```

   Or with npm: `npm i -g @opencode/cli@latest` (other package managers are listed in the docs).
2. Go to your project folder and start it:

```sh
cd ~/code/my-project
opencode
```

3. Type `/models` to choose a model (the free ones are labelled Free), then describe your app and press Enter.
4. Type `/` to see every command. Press Tab to switch between the built-in agents.

## Honest limits

- **The free models change.** Every free model on the list is "free for a limited time". Kimi, MiniMax and GLM, named in the video, are paid in OpenCode today.
- **Free has a price in data.** For several free models, OpenCode's docs say the data you send may be kept and used to improve the model during the free period (Big Pickle, Tidepool, Seaglass, Iceman, Flint). Don't paste secrets or client data into a free model.
- **"No limits" means no paywall on the tool,** not unlimited compute. Free models can have their own daily limits (for example, SubQ Savant has a daily request limit), and the stealth models can be removed at any time.
- **It runs commands on your machine.** Review what it wants to run, and use the permissions settings to require your approval for risky actions.
- **Free models are not frontier models.** For hard work you may want to bring a paid model or subscription.

## Cost

- The tool and its code: **free** (MIT).
- The free models: **$0**, for a limited time, no account needed.
- Optional: paid models per token, your own subscription, or OpenCode Go from $10/month.

## Credits

- OpenCode: [anomalyco/opencode](https://github.com/anomalyco/opencode) and its 1,000+ contributors, MIT license.
- Kimi (Moonshot AI), MiniMax and GLM (Z.ai) are their companies' trademarks.

---
Want help setting this up for your business? DM **@ai.systemsbyjon**.

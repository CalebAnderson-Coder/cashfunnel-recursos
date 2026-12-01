# BOTS: OpenMausBot, a free open-source team of AI bots

Keyword: **BOTS**

> Resource for the video about OpenMausBot. Jonathan / Ai.SystemsByJon, 30 Nov 2026.

**OpenMausBot** (also called **MausBot**; formerly OpenGrokBot) is a **free, open-source** app ([Apache 2.0](https://github.com/milind-soni/OpenMausBot/blob/main/LICENSE)) with the Grok Bot idea: a roster of bots you chat with like contacts. Each bot has its own personality, model, conversation memory, computer, and connected apps. The project presents itself as an open-source alternative to Grok Bot, Meta Muse, OpenAI dots, and Cue by Manus.

It is not a new AI model, and it is not a cloud service you subscribe to. The bots run on the agents you already have installed (Claude Code, Codex, or Grok CLI), with your existing login and plan.

**The sources (checked 30 Nov 2026, America/Caracas):**

- Repo: [github.com/milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot) (29,365 stars as of 30 Nov 2026, GitHub API). README, license, and [latest release](https://github.com/milind-soni/OpenMausBot/releases/latest) (**v0.1.187**, published 29 Nov 2026).
- Site: [openmausbot.com](https://www.openmausbot.com) (same site also serves [mausbot.com](https://www.mausbot.com); the GitHub repo homepage points there).
- Author: [Milind Soni](https://github.com/milind-soni) and contributors. Not my product, and I'm not affiliated with the project. If a new version changes something, the site and the repo win.

## What it does (and what it doesn't)

- **One bot per job.** You create several bots, and each one uses the model you choose (Claude or Codex, for example). You can switch a bot's model mid-conversation.
- **Every bot gets a computer.** In the Computer panel the bot can open a cloud Linux desktop, an isolated local VM, or — if you turn it on — your own computer. You see a live screen while it works.
- **It asks before it acts.** Commands, file changes, and questions show up as cards in the chat: Allow, Deny, or answer.
- **Connected apps.** Gmail, Slack, GitHub, Notion, Linear, and hundreds more through Composio (the README says **500+ apps**). You connect once with OAuth, and every bot can use them.
- **Routines.** Scheduled tasks that run once, on weekdays you pick, or every 5 to 1,440 minutes.
- **Channels.** Work, Personal, and each project separately, each with its own instructions and bot roster.
- **It is not** a substitute for your AI plan, and it is not an agent that works for free: you pay for the model with the plan you already have.

## Requirements

- **macOS** (Apple silicon or Intel), **Windows x64**, or **Ubuntu 24.04 x64** (Fedora has a community-supported `.rpm`).
- At least one agent installed and signed in: [`claude`](https://claude.com/claude-code), [`codex`](https://github.com/openai/codex), or [`grok`](https://x.ai/cli). They show up automatically in the model picker.
- Optional, depending on what you want to turn on:
  - A **Composio** project key for connected apps (Gmail, Slack, Notion…).
  - A **Boat** (boat.dev) API key for each bot's cloud computer.
  - An ElevenLabs, Fish Audio, or xAI key if you want the bots to speak (built-in Mac voices need no cloud key).

## Install (5 steps)

1. Install and sign in to at least one agent: Claude Code, Codex, or Grok CLI.
2. Download the installer for your system from the [latest release](https://github.com/milind-soni/OpenMausBot/releases/latest):
   - Mac Apple silicon: `OpenMausBot.dmg` · Mac Intel: `OpenMausBot-intel.dmg` (signed and notarized; drag them to Applications).
   - Windows: `OpenMausBot-setup.exe`. It is **not code-signed yet**, so SmartScreen says "unknown publisher": **More info → Run anyway**. Leave it in the folder the installer puts it in.
   - Ubuntu 24.04: `OpenMausBot-amd64.deb` (with APT) or the AppImage (beta). Fedora x64: community-supported `.rpm`.
3. Open the app and create your first bot with **＋**. Give it a name, a personality, and a model.
4. Optional: in **App Settings** (the gear at the bottom of the sidebar) paste the Composio key to connect your apps, and the Boat key if you want the cloud computer.
5. Give it a task in the chat and approve the cards it shows you.

If you prefer the terminal or a server (Node 24 or newer):

```sh
npm install -g openmausbot
openmausbot
```

Or without a global install: `npx openmausbot`. The first launch walks you through AI access, sign-in, and choosing a model.

## Real examples (from the official README)

- **A scheduled routine:** a task that runs once, on the weekdays you choose, or every 5 to 1,440 minutes, using the bot's model and computer. If the previous run is still going, the next one is skipped so work doesn't pile up.
- **An app event:** "whenever I get an email from Acme, draft a reply." The bot creates the trigger and you approve it. Gmail is checked every 15 minutes; Slack and GitHub arrive immediately.
- **A complete team from one Markdown file:** on [BotMRR](https://botmrr.io) you pick a ready-made team (bots, channels, routines) and import it with **Add to OpenMausBot**. Connections stay off until you approve them, and routines arrive paused.
- **Share a bot:** you ask it to "publish yourself to GitHub" and you get a card with its instructions and skills — no chats, memory, or keys.

Ideas to start, as in the video: a bot that sorts your mail and drafts replies, one that researches scripts ("find this week's trending AI tools"), and one that turns a script into a scene list for editing.

## Honest limits

- **The model is not free.** The app doesn't charge, but each bot uses your Claude, ChatGPT/Codex, or Grok plan, with that plan's usage limits.
- **The cloud computer is a third party.** Boat (boat.dev) is paid after the trial, and using a cloud computer can incur charges. Composio has its own account and terms.
- **Young project.** The repo was created in August 2026 and ships versions almost daily. It is not a product with commercial support.
- **Windows installer is unsigned.** The SmartScreen warning is expected; install only from the official links above.
- **Control of your own computer** is supported on macOS and Windows after you opt in. On Ubuntu Xorg it is beta and also opt-in. On Ubuntu Wayland it is disabled.
- **Keys in plaintext in some cases:** keys you save with `openmausbot setup` or on the server are stored unencrypted in a private `config.json`. The desktop app encrypts your AI-provider keys through the operating system.
- **Permissions:** give each bot only the apps and permissions it needs, and review what it does before you let it send email or post for you.
- **No cryptocurrency:** the project has no token. Any coin using the OpenMausBot, Maus, or SupaMaus name is not from this project.

## Cost

- App and code: free (Apache 2.0). The repo's `enterprise/` folder has its own source-available license; if you delete that folder, what remains is the open-source edition.
- AI model: the plan you already pay for (Claude, ChatGPT/Codex, or Grok).
- Optional third parties: Composio (connected apps), Boat (cloud computer, paid after the trial), and hosted voices (ElevenLabs, Fish Audio, or xAI).

## Credits

- OpenMausBot: [Milind Soni](https://github.com/milind-soni) and contributors, Apache 2.0 (except `enterprise/`).
- Independent project inspired by Grok Bot. Not affiliated with xAI, Meta, OpenAI, or Manus.

---
Want help setting this up for your business? DM **@ai.systemsbyjon**.

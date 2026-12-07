# PONYTAIL: 4 free AI plugins for Claude Code (FreeLLMAPI, Ponytail, Agent Reach, NVIDIA SkillSpector)

Keyword: **PONYTAIL**

> Resource for the video "the top AI plugins you need to install in Claude Code right now". Jonathan / Ai.SystemsByJon, 7 Dec 2026.

The video covers four open-source tools you can plug into Claude Code: **FreeLLMAPI** (one free endpoint that stacks the free tiers of dozens of AI providers), **Ponytail** (a Claude Code plugin that makes the agent write less code and spend fewer tokens), **Agent Reach** (gives your agent tools to read and search sites it can't reach by itself), and **NVIDIA SkillSpector** (a free scanner that checks an agent skill for malicious or risky code before you install it).

The video says "top five" but shows four: the fifth one from the original list was dropped because it was no longer current.

**The sources (checked 7 Dec 2026, America/Chicago):**

- FreeLLMAPI: [github.com/tashfeenahmed/freellmapi](https://github.com/tashfeenahmed/freellmapi) (MIT, about 63,000 stars on 7 Dec 2026, GitHub API) · site [freellmapi.co](https://freellmapi.co)
- Ponytail: [github.com/DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) (MIT, about 206,000 stars, release v5.3.3) · site [ponytail.dev](https://ponytail.dev) · npm `@dietrichgebert/ponytail`
- Agent Reach: [github.com/Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) (MIT, about 118,000 stars) · English README: [docs/README_en.md](https://github.com/Panniantong/Agent-Reach/blob/main/docs/README_en.md)
- NVIDIA SkillSpector: [github.com/NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) (Apache-2.0, about 29,000 stars) · NVIDIA guide: [docs.nvidia.com/skills/scanning-agent-skills](https://docs.nvidia.com/skills/scanning-agent-skills/)
- None of these are my products and I'm not affiliated with any of them. Install only from the official repos above. If a project changes, its repo wins over this guide.

## What each one does (and what it doesn't)

### 1. FreeLLMAPI
- A router you run on your own computer (Docker, or the desktop app for Mac/Windows). It puts the **free tiers** of many AI providers behind **one OpenAI-compatible endpoint** (`http://localhost:3001/v1`), and it also speaks Anthropic's API format, so Claude Code can point at it.
- Its README today: **10.1 billion tokens per month, 87 free LLM providers, 1,313 free model endpoints** (736 model families). The video's "over 7 billion tokens" and "600 models" are both below today's numbers.
- When one provider hits its rate limit, the router **falls over to the next available model** automatically.
- **It is not free Claude.** The README is explicit: Claude model names are routing aliases, and by default a free model from your pool writes the answer. You get free open models (Groq, Cerebras, Google, Mistral and others), not Anthropic's models.

### 2. Ponytail
- A Claude Code plugin (also Codex and other agents) that makes the agent behave like "the laziest senior dev in the room": write only what the task needs, never skip validation, error handling or security.
- Its own benchmark (Claude Code with and without the skill, 39 tasks, Opus 5.5, 5 runs each): **−53% code, −41% time, −26% cost, −45% tokens**, and 98% of risky logic ships with a test (68% without it).
- Note: the video says "cutting down your usage by over 50%". The **over 50%** figure in the repo is **lines of code (−53%)**; output tokens are −45% and cost is −26%. These are the project's own measurements, not an independent test.

### 3. Agent Reach
- Installs and tests the tools your agent needs to read and search platforms it normally can't: X/Twitter, Reddit, YouTube (subtitles), GitHub, Bilibili, XiaoHongShu, LinkedIn jobs, Instagram profiles and more. One CLI, **no paid API fees**.
- Many channels need you to be **logged in**: Agent Reach reuses the login already in your Chrome, in its own background browser. It never logs in for you or asks for your password.
- Channel status from its README today: Reddit and LinkedIn are "optional" (LinkedIn public jobs need nothing; in-site search needs a login); X/Twitter and Instagram are **"experimental"**.

### 4. NVIDIA SkillSpector
- A security scanner for AI agent skills (Claude Code, Codex, MCP). Point it at a skill folder, repo, URL or zip **before** you install it and it reports risks: prompt injection, data exfiltration, hidden malicious code, supply-chain issues. **71 vulnerability patterns** in 17 categories, 0–100 risk score.
- Fast static scan by default; an optional second stage uses an LLM (your own API key) for a deeper read.

## How to use them

### FreeLLMAPI (needs Docker or the desktop app)
1. Install: `curl -fsSL https://freellmapi.co/install.sh | bash` (read the script first if you prefer), or download the desktop app from the repo's [Releases](https://github.com/tashfeenahmed/freellmapi/releases/latest).
2. Open `http://localhost:3001`, create the local dashboard account, and add the free API keys you get from each provider on the **Keys** page.
3. Copy your unified key from the **Keys** page header.
4. Start Claude Code through it with `npx freellmapi launch` (keeps the key out of config files).

### Ponytail (in Claude Code, two separate prompts)
1. `/plugin marketplace add DietrichGebert/ponytail`
2. `/plugin install ponytail@ponytail`
3. It is active every session. `/ponytail lite|full|ultra|off` sets the level; `/ponytail-review` reviews your current diff.

### Agent Reach
1. Send this to your agent (Claude Code): `Install Agent Reach: https://raw.githubusercontent.com/Panniantong/Agent-Reach/main/docs/install.md`
2. Allow it to run commands and to install `uv` if asked.
3. Pick the optional channels you want (or later say "add Reddit"). Ask "How is Agent Reach doing?" to see which channels work.
4. Warning from the project: the PyPI package called `agent-reach` is **not** this project.

### NVIDIA SkillSpector
1. Install (Python 3.12 or 3.13): `uv tool install --python 3.13 git+https://github.com/NVIDIA/skillspector.git`
2. Before installing any skill: `skillspector scan ./the-skill-folder/ --no-llm`
3. Read the risk score and findings; don't install a skill it flags as high risk.

## Honest limits

- **FreeLLMAPI is for personal experimentation, not production** (its own disclaimer). No frontier models, variable latency, no SLA, and quality dips late in the day as top free models hit their daily caps. Each provider's terms still apply to traffic you proxy through it.
- **FreeLLMAPI's free install gets a monthly model snapshot**; the live catalog is a paid add-on ($19/yr per its README).
- **Ponytail's numbers are its own benchmark.** Expect different results on your code; it does not make the model smarter.
- **Agent Reach uses your logged-in accounts.** Scraping logged-in platforms can break those sites' terms of service and can get an account limited. Use a secondary account if you care, and respect each platform's rules. X and Instagram support is experimental.
- **SkillSpector lowers risk, it doesn't remove it.** A clean scan is not a guarantee that a skill is safe.
- All four are young, fast-moving projects. Pin the version you tested.

## Cost

- All four tools: **free and open source** (MIT / Apache-2.0).
- FreeLLMAPI: free tiers only, with your own provider accounts. Optional paid live catalog ($19/yr).
- SkillSpector: the optional LLM stage uses your own (paid) API key; `--no-llm` scans are free.
- Claude Code itself needs your existing Claude plan.

## Credits

- FreeLLMAPI: [tashfeenahmed](https://github.com/tashfeenahmed) and contributors (MIT).
- Ponytail: [DietrichGebert](https://github.com/DietrichGebert) and contributors (MIT).
- Agent Reach: [Panniantong](https://github.com/Panniantong) and contributors (MIT).
- SkillSpector: [NVIDIA](https://github.com/NVIDIA) (Apache-2.0).

---
Want help setting this up for your business? DM **@ai.systemsbyjon**.

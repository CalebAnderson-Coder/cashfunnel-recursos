# OBSERVER: the 5 add-ons to set up before you build with Claude Code

Keyword: **OBSERVER**

> Resource for the video "Don't use Claude Code unless you've installed these five plugins." Jonathan / Ai.SystemsByJon, 7 Dec 2026.

Five free, open-source add-ons for Claude Code: **OmniRoute** (a free AI gateway), **Claude Mem** (memory across sessions), **Headroom** (context compression), **Claude Code Setup** (Anthropic's official setup plugin) and **Task Observer** (a skill that improves your other skills). Each one below has the official link, what it really does, how to install it and its honest limits.

**The sources (checked 7 Dec 2026, America/Chicago; all HTTP 200, none archived):**

- OmniRoute: [github.com/cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute) (MIT, about 92.8k stars, release v3.8.55 on 6 Dec 2026) · site [omniroute.online](https://www.omniroute.online/)
- Claude Mem: [github.com/thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) (Apache-2.0, about 122k stars, release v17.2.5 on 7 Dec 2026) · site [claude-mem.ai](https://claude-mem.ai) (redirects to cmem.ai)
- Headroom: [github.com/headroomlabs-ai/headroom](https://github.com/headroomlabs-ai/headroom) (Apache-2.0, about 81.7k stars, release v0.45.0 on 22 Nov 2026; the old address github.com/chopratejas/headroom redirects here) · docs [docs.headroomlabs.ai](https://docs.headroomlabs.ai/docs)
- Claude Code Setup: [claude.com/marketplace/plugins/claude-code-setup](https://claude.com/marketplace/plugins/claude-code-setup) · source [anthropics/claude-plugins-official → plugins/claude-code-setup](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/claude-code-setup)
- Task Observer: [github.com/rebelytics/one-skill-to-rule-them-all](https://github.com/rebelytics/one-skill-to-rule-them-all) (CC BY 4.0, about 4.1k stars, release v3.14.0 on 4 Dec 2026)
- None of these is my product, and I'm not affiliated with any of them. Install only from the official links above. If a new version changes something, the official page wins.

## 1. OmniRoute: one endpoint for many AI providers

**What it does:** a self-hosted gateway that runs on your machine. You point Claude Code (or Codex, Cursor, Cline, Copilot) at one local address. It routes each request across your provider accounts and falls back to the next one when a quota runs out. Its README hero counts **423 providers, 140+ with a free offer**; the repo's About line says "66 with free access".

**How to use it:**

1. `npm install -g omniroute`, then run `omniroute` (the dashboard opens on `http://localhost:20128`).
2. In the dashboard, connect the providers you have accounts for and create an OmniRoute API key.
3. Point Claude Code at it: `omniroute configure claude` (it writes `~/.claude/settings.json`), or `omniroute run claude --model <provider/model>`.

**Honest limits:**

- **It is not a free-token grant.** The README says: "Bring your own provider accounts. These are third-party free tiers, not a token grant from OmniRoute." Each provider sets its own limits.
- **"Over 200 free providers" in the video is too high.** OmniRoute lists 423 providers in total; the free ones are 140+ ("with a free offer") or 66 ("with free access"), depending on how you count.
- The "~11.8B free tokens a month" headline adds up every catalog row, ended offers included. Counting each shared quota once, the README says about **116M a month** for one account per provider.
- It is a local gateway you configure, not a `/plugin` you install inside Claude Code.
- Routing Claude Code to non-Anthropic models changes the model you are actually using; quality varies by model.

## 2. Claude Mem: memory across every session

**What it does:** captures what your agent does during a session, compresses it with AI and injects the relevant context into future sessions ("Your coding agent forgets everything between sessions. Claude-Mem remembers for it."). Works with Claude Code and other agents.

**How to use it:**

1. In a terminal: `npx claude-mem install` (it finds your agents and asks which ones to set up).
2. Or inside Claude Code: `/plugin marketplace add thedotmack/claude-mem`, then `/plugin install claude-mem`.
3. Work normally; your second session in a project starts with memory from the first.

**Honest limits:**

- `npm install -g claude-mem` installs only the SDK, not the plugin. Use one of the two routes above.
- The installer offers a "claude-mem observer" with a **30-day free trial that asks for a payment method**. You can skip it and use your own Anthropic plan or an OpenRouter/Gemini key.
- Memory lives in `~/.claude-mem` on your machine; cloud sync is opt-in. **Anonymous usage analytics are on by default** (`npx claude-mem telemetry disable` turns them off).

## 3. Headroom: fewer tokens, same answers

**What it does:** compresses what your agent reads (tool outputs, logs, files, RAG chunks, history) before it reaches the model. The README reports 21–57% fewer input tokens on four agent scenarios and 90%+ on repeated JSON and logs, but little on plain prose. Compression runs on your machine.

**How to use it:**

1. `uv tool install --python 3.13 "headroom-ai[all]"`
2. `headroom wrap claude` (undo with `headroom unwrap claude`).
3. Optional: its Claude Code marketplace in the repo (`.claude-plugin/marketplace.json`) adds startup hooks.

**Honest limits:** savings depend on how repetitive your content is; prose barely compresses. It is a proxy/wrapper, so it adds one more moving part to debug.

## 4. Claude Code Setup: Anthropic's official setup plugin

**What it does:** scans your codebase and recommends the top 1–2 automations in each category: **MCP servers, skills, hooks, subagents** and slash commands. It is read-only: it suggests, it does not change your files. It is listed on Claude's official marketplace (195,067 installs on the page today) and lives in `anthropics/claude-plugins-official`; the README's author is Isabella He at Anthropic.

**How to use it:**

1. In Claude Code: `/plugin install claude-code-setup@claude-plugins-official` (or use "Install in Claude Code" on the marketplace page).
2. Ask: "recommend automations for this project", "help me set up Claude Code" or "what hooks should I use?"
3. Pick the recommendations you want and set them up.

**Honest limits:** it recommends; you still install and configure each suggestion yourself.

## 5. Task Observer: the skill that improves your skills

**What it does:** a meta-skill that runs alongside your work, watches what you do and turns corrections, preferences and repeated workflows into **suggested** skill updates and new skill candidates, each with its evidence.

**How to use it:**

1. Terminal: `npx skills@1.8.1 add rebelytics/one-skill-to-rule-them-all --skill task-observer` (add `-g` for all projects). Or in Claude Code: `/plugin marketplace add rebelytics/one-skill-to-rule-them-all`, then `/plugin install task-observer@one-skill-to-rule-them-all`.
2. Activate it with the session-start hook in `references/environments.md`; installing alone is not enough.
3. Review its observation log and approve the updates you want.

**Honest limits:**

- **It is not fully automatic.** The video says "entirely automatically", but the repo says: "Nothing touches a skill until you approve it." It watches and suggests automatically; you approve each change (a scheduled review only writes to staged copies).
- It pays off most with many skills and regular use; with a handful of skills it is lighter value (the README says this too).

## Cost

- All five tools and their code: **free** (MIT / Apache-2.0 / CC BY 4.0; Claude Code Setup is free on the official marketplace).
- Claude Code itself needs your Claude plan or an API account.
- OmniRoute's free capacity comes from third-party providers' free tiers on your own accounts.
- Claude Mem's optional observer service is a paid subscription after a 30-day trial; you can skip it.

## Credits

- OmniRoute: Diego Souza / Cheaper Inference and contributors, MIT.
- Claude Mem: Alex Newman (thedotmack) and contributors, Apache-2.0.
- Headroom: Headroom Labs and contributors, Apache-2.0.
- Claude Code Setup: Anthropic (Isabella He), in anthropics/claude-plugins-official.
- Task Observer: rebelytics and contributors, CC BY 4.0.

---
Want help setting this up for your business? DM **@ai.systemsbyjon**.

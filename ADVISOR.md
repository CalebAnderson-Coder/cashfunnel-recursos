# ADVISOR: make Claude Code use Sonnet for the work and Opus only as its advisor

Keyword: **ADVISOR**

> Resource for the video about Claude Code's advisor setup. Jonathan / Ai.SystemsByJon, 9 Dec 2026.

If you run **Claude Opus** for everything in Claude Code, you burn through your usage fast. Anthropic has an official feature for this called the **advisor**: a cheaper model (usually **Sonnet**) does the actual work, writing and running the code, and a stronger model (**Opus**) is only consulted at the key moments: before Claude commits to a plan, when an error keeps coming back, and before it says a task is done. You turn it on with one command, `/advisor opus`. Below is how to set it up today, what it really saves, and two corrections to the video (see "Honest limits").

**The sources (checked 9 Dec 2026, 11:32 to 11:39 AM, America/Chicago):**

- Claude Code docs: [Escalate hard decisions with the advisor tool](https://code.claude.com/docs/en/advisor) (the `/advisor` command, model pairings, cost, how to turn it off) · [Model configuration](https://code.claude.com/docs/en/model-config) · [Subagents](https://code.claude.com/docs/en/sub-agents) (running helpers on Haiku) · [Manage costs](https://code.claude.com/docs/en/costs)
- Anthropic article: [The advisor strategy: Give agents an intelligence boost](https://claude.com/blog/the-advisor-strategy) (Claude Platform, 9 Apr 2026; the link now opens claude.com/resources/articles/the-advisor-strategy)
- Claude API docs: [Advisor tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/advisor-tool) · [Pricing](https://platform.claude.com/docs/en/about-claude/pricing)
- Claude Code: [claude.com/product/claude-code](https://claude.com/product/claude-code) · [github.com/anthropics/claude-code](https://github.com/anthropics/claude-code)
- Not my product, and I'm not affiliated with Anthropic. The advisor is marked **experimental**; if the official pages say something different, the official pages win.

## What it does (and what it doesn't)

- **Two models share one session.** Your *main model* (for example Sonnet) runs every turn: it reads files, writes code and runs commands. Your *advisor* (for example Opus) runs on Anthropic's servers and only steps in when Claude decides it needs guidance. The advisor reads the whole conversation and sends back a plan, a correction or a "stop", then the main model carries on.
- **When does Opus step in?** The docs say Claude "tends to consult before committing to an approach, when an error keeps recurring, and before declaring a task done". Claude decides the timing; there is no setting to force or cap it, but you can ask in your prompt ("consult the advisor before you continue").
- **What you see:** an **Advising** line with the advisor's model name while it thinks, then **Reviewed** (press Ctrl+O to read the advice), **Declined** or **Unavailable**.
- **What it doesn't do:** the `/advisor` command pairs **two** models (main + advisor). It does **not** put Haiku to work by itself. Running small helper jobs on Haiku is a separate setting (step 7 below).

## Requirements

- **Claude Code**, up to date (`claude update`). Some pairings need a recent version (for example Haiku 5.5 needs v2.1.293 or later).
- A **Claude subscription or an Anthropic API account** (or Claude Platform on AWS / Claude Models on Google Cloud, Anthropic managed). It is **not** available on Amazon Bedrock, Google Cloud's Agent Platform or Microsoft Foundry.
- A main model that supports it (Sonnet 4.6 or later, Opus 4.6 or later, Haiku 4.5, Haiku 5.5 or Fable). The advisor must be **as strong or stronger** than your main model: with **Sonnet 5.5** as the main model, the accepted advisors are Fable, Opus 5 or later, and Sonnet 5.5.

## How to use it (step by step)

1. **Update Claude Code:** run `claude update` in your terminal, then start it with `claude`.
2. **Make Sonnet your main model.** This is the step that actually saves usage. In Claude Code type:
   ```
   /model sonnet
   ```
3. **Turn on Opus as the advisor** (the one command from the video):
   ```
   /advisor opus
   ```
   Claude Code answers **"Advisor set to"** plus the model name, and saves it as your default for next time. You'll see a note that the "Advisor Tool (experimental) is on and may use more tokens".
4. **Or try it for one session only** without changing your default: start Claude Code with `claude --advisor opus`.
5. **Or set it in your settings file** (`~/.claude/settings.json`):
   ```json
   { "advisorModel": "opus" }
   ```
6. **Work as usual.** Give Claude a real multi-step task (a feature, a refactor, a stubborn bug). When it hits a hard decision you'll see the **Advising** line. Press **Ctrl+O** to read what Opus said.
7. **Optional, the "third model": run helper agents on Haiku.** Claude Code's helper agents (subagents) can run on the cheapest model. Either give a subagent `model: haiku` in its file, or force all of them in your settings:
   ```json
   { "env": { "CLAUDE_CODE_SUBAGENT_MODEL": "haiku", "CLAUDE_CODE_SUBAGENT_MODEL_FORCE": "1" } }
   ```
   Check which model a helper is on with `/tasks`.
8. **Check your usage** any time with `/usage` (advisor usage is included in the totals).
9. **Turn it off** with `/advisor off` (or pick "No advisor" in the `/advisor` picker).

Building your own agent on the API instead? Add the beta header `anthropic-beta: advisor-tool-2026-03-01` and a tool entry `{"type": "advisor_20260301", "name": "advisor", "model": "claude-opus-..."}` to your Messages API call (see the Advisor tool docs above).

## Honest limits

- **"50% or more" is not an Anthropic number.** I could not find that figure on any official page today. What Anthropic publishes: Sonnet with an Opus advisor cost **11.9% less per task than Sonnet alone** (and scored higher) in their SWE-bench Multilingual test. Compared with running **Opus for everything**, the main saving comes from Sonnet's lower price: today **Sonnet 5.5 costs half of Opus 5.5 per token** ($2 vs $4 input, $10 vs $20 output per million tokens). The advisor's Opus calls are billed on top, so expect a saving of up to roughly half, not "50% or more". On a subscription the advisor's usage counts toward your plan limits. Your real result depends on the task.
- **"All of its three models at once" is not what the one command does.** `/advisor opus` pairs two models (Sonnet works, Opus advises). Haiku only joins if you set your helper agents to Haiku (step 7). By default, the built-in helper agents (Explore, Plan) run on your main model.
- **You need Sonnet as the main model for the saving.** If your main model stays on Opus, adding an Opus advisor just adds a second Opus on top (useful for a review, but it costs more).
- **It's experimental.** Anthropic says "Behavior, pricing, and availability may change." It also needs a feature flag fetched from Anthropic: if you set `DISABLE_TELEMETRY` or similar, the advisor may not turn on.
- **Not a fit for short tasks.** The docs say it adds less value on short tasks with little to plan. It shines on long jobs: big refactors, recurring bugs, work you want double-checked.
- **Each advisor call re-reads the whole conversation** (that read is not cached), so very long sessions make each call bigger.

## Cost

- **The feature itself is free**; you pay for the tokens both models use.
- **Subscription (Pro / Max etc.):** advisor usage counts toward your plan's usage limits (a Fable advisor bills to usage credits on plans where Fable does).
- **API:** advisor tokens at the advisor model's price, main-model tokens at the main model's price. Today: Opus 5.5 $4 input / $20 output, Sonnet 5.5 $2 / $10, Haiku 5.5 $0.10 / $0.50 per million tokens (prompts up to 100,000 tokens).

## Credits

- Anthropic ([claude.com](https://claude.com), [code.claude.com/docs](https://code.claude.com/docs/en/advisor)). Claude, Claude Code, Opus, Sonnet and Haiku are Anthropic's products.

---
Want help setting this up for your business? DM **@ai.systemsbyjon**.

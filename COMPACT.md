# COMPACT: 3 Claude Code tricks to stop hitting usage limits (/model opusplan, /compact, ultrathink)

Keyword: **COMPACT**

> Resource for the video about making Claude Code run more efficiently. Jonathan / Ai.SystemsByJon, 7 Dec 2026.

If Claude Code keeps hitting your usage limits, these are three built-in settings that help you spend your usage where it matters: **/model opusplan** (Opus plans, Sonnet does the work), **/compact** (shrink a long conversation), and **ultrathink** (deep reasoning only on the turns that need it). All three are official Claude Code features; nothing to install.

**The sources (checked 7 Dec 2026, America/Chicago):**

- Model aliases and `opusplan`: [Claude Code docs: Model configuration](https://code.claude.com/docs/en/model-config) (sections "Model aliases" and "opusplan model setting")
- `ultrathink`: same page, section "Use ultrathink for one-off deep reasoning"
- `/compact` and the full command list: [Claude Code docs: Commands](https://code.claude.com/docs/en/commands)
- Cost tips (including what /compact itself costs): [Claude Code docs: Manage costs effectively](https://code.claude.com/docs/en/costs)
- Plan limits: [claude.com/pricing](https://claude.com/pricing) (FAQ "What are the usage limits on each plan"). API prices: [Claude Platform docs: Pricing](https://platform.claude.com/docs/en/about-claude/pricing)
- Not my product, and I'm not affiliated with Anthropic. Claude Code ships updates often; if the official docs say something different, the docs win.

**Model names today:** in the video I just say "Opus" and "Sonnet". As of 7 Dec 2026 the aliases point to **Opus 5.5** and **Sonnet 5.5** on the Anthropic API (older versions, like the Opus 4.6 / Sonnet 4.6 from the original clip, are no longer the default). The aliases always pick the newest version for you, so the tricks below work the same.

## Why you hit limits

Every paid Claude plan has usage limits: most accounts have a rolling 5-hour session window plus weekly limits, and Claude chat and Claude Code draw from the same pool. How fast you reach a limit depends on **the model you use** and **how long your conversations are** (claude.com/pricing). So the two biggest levers are: use the expensive model only where it pays off, and keep the context small.

For scale, on the API (pricing page, per million output tokens): **Opus 5.5 $20, Sonnet 5.5 $10**. Sonnet costs half.

## 1. /model opusplan: Opus plans, Sonnet codes

- **What it does:** `opusplan` is a built-in model alias. In **plan mode** Claude Code uses Opus for complex reasoning and architecture decisions; in **execution mode** it automatically switches to Sonnet for code generation and implementation (docs, "opusplan model setting").
- **How to use it:**
  1. In Claude Code, type `/model opusplan` and press Enter (or run `claude --model opusplan`).
  2. Start a bigger change in plan mode (press **Shift+Tab** to cycle into plan mode, or type `/plan`). Opus writes the plan.
  3. Approve the plan. Claude Code switches to Sonnet to write the code.
  4. To make it the default, pick it in `/model` (it is saved for later sessions) or set `"model": "opusplan"` in your settings.
- **Tip from the official cost guide:** "Sonnet handles most coding tasks well and costs less than Opus. Reserve Opus for complex architectural decisions or multi-step reasoning."

## 2. /compact: shrink a long conversation

- **What it does:** "Free up context by summarizing the conversation so far. Optionally pass focus instructions for the summary" (docs, Commands). Every message re-sends the conversation as context, so a smaller context means fewer tokens on every turn.
- **How to use it:**
  1. When a chat gets long, type `/compact`.
  2. Optional: tell it what to keep, e.g. `/compact Focus on the API changes and the failing tests`.
  3. Run `/context` first if you want to see what is filling the context window.
  4. Starting something unrelated? Use `/clear` instead (fresh conversation, costs nothing).
- Claude Code also compacts automatically when the conversation nears its auto-compact window (you can change that window with `/autocompact`).

## 3. ultrathink: deep reasoning only when you need it

- **What it does:** include the word `ultrathink` anywhere in your prompt to request deeper reasoning **on that turn only**, without changing your session's effort setting. In the terminal the word shows in **rainbow colors** when it can raise the turn (docs, "Use ultrathink for one-off deep reasoning").
- **How to use it:**
  1. Write your prompt for a complex task, e.g. "Refactor this app into Next.js".
  2. Add `ultrathink` at the end: "Refactor this app into Next.js ultrathink".
  3. Check that the word turns rainbow. If it doesn't, retype it outside quotes, brackets or paths, and don't start the prompt with `/`.
- **Note:** only the word `ultrathink` is a keyword. Phrases like "think hard" or "think more" are passed through as normal text (docs).

## Honest limits

- **It stretches your plan; it doesn't remove limits.** Session and weekly limits on subscription plans are shared across all models, so once you hit one, switching models with /model won't bring access back until it resets (Manage costs docs).
- **opusplan only helps if you plan.** If you never enter plan mode, you're simply on Sonnet. Very hard problems may still deserve full Opus.
- **/compact is itself a request.** "/compact reads the conversation it summarizes, so compacting a large context is itself a large request" (costs docs). Compact once at a natural break, not every few messages. A summary also loses detail; tell it what to keep.
- **ultrathink costs more on that turn.** Deeper reasoning means more thinking tokens, and thinking tokens are billed as output. Use it for the hard turn, not every prompt. The rainbow/effort boost needs a recent Claude Code version (v2.1.311+ in the terminal) and doesn't apply on some providers (e.g. Amazon Bedrock).
- **Versions change.** Model names and defaults move fast (Opus 4.6 in the original clip, Opus 5.5 today). The aliases keep up for you.

## Cost

- All three tricks: **free**, built into Claude Code.
- Claude Code itself: included in every paid Claude plan (Pro and up), sharing the plan's usage limits; or pay-as-you-go API credits through a Console account.

## Credits

- Claude Code, Claude Opus and Claude Sonnet: Anthropic. Facts from the official Claude Code docs and claude.com pricing pages listed above.

---
Want help setting this up for your business? DM **@ai.systemsbyjon**.

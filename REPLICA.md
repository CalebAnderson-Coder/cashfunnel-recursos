# REPLICA: clone any app with Claude Code (the free Replica skills)

Keyword: **REPLICA**

> Resource for the video about cloning apps with Claude Code. Jonathan / Ai.SystemsByJon, 9 Dec 2026.

**Replica** is a free, open collection of **11 skills for Claude Code** made by Jake Schincariol. A "skill" is a set of written instructions (plus a few small helper scripts) that teaches Claude Code how to do one job well. Together, the 11 Replica skills walk Claude Code through rebuilding the *features and flow* of an app you pay for: study the app, plan it, rebuild it screen by screen, test it, read what its users complain about, fix those things in your version, then give it its own name and look. Below is how to install it today, what it really does, and the honest limits.

**The sources (checked 9 Dec 2026, 8:27 to 8:29 AM, America/Chicago):**

- Replica: [github.com/Jakeschincariol/replica-skill](https://github.com/Jakeschincariol/replica-skill) ("Eleven free Claude skills that clone any app", MIT licence, about 11.9k stars and 2.2k forks today) · [the Entrepreneur skill (reads reviews)](https://github.com/Jakeschincariol/replica-skill/blob/main/replica-entrepreneur/SKILL.md) · [the Build skill (screen by screen)](https://github.com/Jakeschincariol/replica-skill/blob/main/replica-build/SKILL.md) · the author's site [opusjake.ai](https://opusjake.ai)
- Claude Code: [claude.com/product/claude-code](https://claude.com/product/claude-code) ("You can access Claude Code with a Claude Pro, Max, or Ultra plan, a Team or Enterprise plan, or a Claude Console account.")
- Review sites the skill reads: [App Store](https://www.apple.com/app-store/) · [G2](https://www.g2.com) · [Reddit](https://www.reddit.com)
- Not my product, and I'm not affiliated with it. If the official repo says something different from this guide, the repo wins.

## What it does (and what it doesn't)

The 11 skills, in the order the README tells you to run them (each one reads what the last one wrote into a `replica/` folder in your project):

1. **`/replica-recon`**: studies the app from its public pages, screenshots, store listing and your own account, and writes a map of every screen, flow and feature (`replica/recon.md` + `features.csv`).
2. **`/replica-architect`**: plans the tech stack, database and API.
3. **`/replica-design`**: rebuilds the design system (colours, type, spacing, components) as tokens, with your own assets.
4. **`/replica-build`**: rebuilds the app **screen by screen** from the recon map.
5. **`/replica-backend`**: sign-up/login, database, payments and integrations.
6. **`/replica-test`**: clicks through every flow and tests it for bugs.
7. **`/replica-diff`**: scores your clone against the original (a "parity score") and lists what is missing.
8. **`/replica-entrepreneur`**: reads what real users say in public reviews (**App Store, Google Play, G2, Capterra, Trustpilot, Reddit, Hacker News**), ranks what they hate, and turns it into a fix plan for your version.
9. **`/replica-brand`**: gives your version its own name, colours, logo brief and voice, and checks that nothing of the original is left.
10. **`/replica-launch`**: landing page, pricing and App Store listing.
11. **`/replica-deploy`**: puts it live on your own domain.

What it does **not** do: it does not copy the original's code, logo, text or content. The README is explicit: "It rebuilds what an app does, never what it owns." It also won't log into other people's accounts, scrape behind a login or get past a paywall.

## Requirements

- **Claude Code** with a paid Claude plan (Pro, Max, Ultra, Team or Enterprise) or a Claude Console (API) account. See "Cost".
- **Python 3.8 or newer** for the six small helper tools (nothing to `pip install`).
- An app you want to rebuild, and time: the README says a simple booking tool is "weeks" of work, not minutes.

## How to use it (step by step)

1. Open Claude Code in an empty project folder (in your terminal: `mkdir my-app && cd my-app && claude`).
2. Install Replica as a plugin. Type these two lines into Claude Code, one at a time:

   ```
   /plugin marketplace add Jakeschincariol/replica-skill
   /plugin install replica-skill@replica-skill
   ```

   Installed this way, the skills are named `/replica-skill:replica-recon`, `/replica-skill:replica-build` and so on.
   *Alternative:* paste `https://github.com/Jakeschincariol/replica-skill` into Claude and say "install skill", or copy the folders yourself:

   ```bash
   git clone https://github.com/Jakeschincariol/replica-skill.git
   cp -r replica-skill/replica-* ~/.claude/skills/
   ```

   (then the commands are plain `/replica-recon`, `/replica-build`...).
3. Point it at the app: run `/replica-skill:replica-recon` followed by the app's website address. Answer its questions; it may ask you to click through your own account so it can see the screens. Check `replica/recon.md` when it finishes.
4. Run the next skills in order: **architect → design → build → backend → test → diff**. Let each one finish and read what it wrote before you start the next.
5. Run **`/replica-entrepreneur`** to collect real reviews (it aims for 100+ across at least three sources) and get `replica/feedback.md` and `replica/fixes.md`: what users hate and how your version fixes it. You can also run this one on its own, before building, to see if an app is worth cloning.
6. Run **brand → launch → deploy** when you want to publish your own version. Deploy refuses to ship until the brand check finds nothing of the original left.

## Honest limits

- **Claude Code is not free.** The Replica skills are free (MIT licence), but Claude Code needs a paid Claude plan or pay-per-use API credit. So "never pay for a subscription again" really means "you may be able to replace some app subscriptions", not "everything is free".
- **The review step comes later than the video suggests.** In the README's order, reading reviews (`/replica-entrepreneur`) is step 8, after the build and tests, not before. You can run it first on its own if you want.
- **The review skill only uses reviews it can link to.** It says it will never invent reviews, and its counting tool drops any review without a link. Reading review sites happens "the way a person does"; it won't scrape sites whose terms forbid it, so some sources (for example G2, which blocks automated visitors) may need you to open pages yourself.
- **"Clone any app" means features and flow, not content.** You can rebuild a music app's player and playlists, not its music catalogue. Big apps (a spreadsheet engine, a social network) are far beyond what a few sessions can rebuild.
- **No guarantee of a perfect clone.** Results depend on how complex the app is and how much you guide Claude. `/replica-diff` gives you a real parity score so you can see what is missing.
- **Legal check before you sell.** The README says to run the trademark checks `/replica-brand` lists, read the terms of anything you used, and talk to a lawyer before launching if money is involved. This guide is not legal advice.
- The repo had its last code push on 3 Oct 2026; check it for updates before you start.

## Cost

- Replica skills: **free** (MIT licence; "no signup, no API key, nothing to connect").
- Claude Code: needs a paid Claude plan (Pro, Max, Ultra, Team or Enterprise) or a Claude Console account billed at standard API prices. Today the product page lists the Team plan at $20 per seat per month billed annually; see [claude.com/pricing](https://claude.com/pricing) for individual plans.
- Hosting your rebuilt app (domain, database, payments) is up to you and may cost money.

## Credits

- Replica by Jake Schincariol ([github.com/Jakeschincariol/replica-skill](https://github.com/Jakeschincariol/replica-skill), [opusjake.ai](https://opusjake.ai)), MIT licence. Claude Code by Anthropic. App Store is Apple's, G2 is G2's, Reddit is Reddit's. App names in the video are examples only.

---
Want help setting this up for your business? DM **@ai.systemsbyjon**.

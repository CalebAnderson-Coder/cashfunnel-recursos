# GOOGLE: Google's free AI vibe coding tools (Stitch, Opal, Jules)

Keyword: **GOOGLE**

> Resource for the video about Google's free AI tools for building apps. Jonathan / Ai.SystemsByJon, 6 Dec 2026.

Google has been shipping AI building tools out of Google Labs that you can try with a normal Google account. The video covers three of them: **Stitch** (design), **Opal** (no-code AI apps) and **Jules** (coding agent). Below is how to use each one today, and one important update about Opal.

**The sources (checked 6 Dec 2026, America/Chicago):**

- Stitch: [stitch.withgoogle.com](https://stitch.withgoogle.com) (now redirects to stitch.google.com) · [Stitch docs](https://stitch.withgoogle.com/docs) · [Google Developers Blog: "Introducing Stitch"](https://developers.googleblog.com/en/stitch-a-new-way-to-design-uis/)
- Opal: [Opal FAQ (Google for Developers)](https://developers.google.com/opal/faq) · [Google Developers Blog: "Introducing Opal"](https://developers.googleblog.com/en/introducing-opal/)
- Jules: [jules.google](https://jules.google) · [Jules docs](https://jules.google/docs/) · [Jules plans and limits](https://jules.google/docs/usage-limits/)
- Not my products, and I'm not affiliated with Google. Limits change often; if the official pages say something different, the official pages win.

## 1. Stitch: prompt or wireframe in, UI design and front-end code out

- **What it does:** describe an app in plain language (or upload a sketch, wireframe or screenshot) and Stitch generates full screen designs, then lets you export them to Figma or as front-end code (HTML/CSS).
- **How to start:**
  1. Go to stitch.withgoogle.com and sign in with your Google account.
  2. Type what you want, e.g. "a mobile habit tracker with a dark theme, onboarding, home and stats screens", or upload an image of your sketch.
  3. Iterate in the chat ("make the buttons rounder", "add a settings screen").
  4. Export to Figma, or copy the code into your project (or hand it to Claude Code / Cursor to wire up).
- **Cost:** free to use with a Google account (Labs experiment, daily usage limits shown in your Stitch settings). No card required as of today.

## 2. Opal: important update

**Update: Google shut down Opal on November 17, 2026. It's now part of Gemini (Gemini skills).**

What to use instead:
- **Skills in the Gemini app** for the same kind of no-code AI workflows (copy your old Opal prompts into a new Gemini skill).
- **Google AI Studio** ([aistudio.google.com](https://aistudio.google.com)) to prototype a Gemini-powered app in the browser.

Your old Opal files stay in Google Drive (My Drive > Opal). Google's Opal FAQ says Opal "has graduated to skills in Gemini, and opal.google has been turned down as of November 17, 2026."

- **What it was:** a Google Labs experiment for building no-code AI mini-apps by describing them, chaining steps like a mix of n8n and Lovable, using Google models (Gemini, Veo, Nano Banana).

## 3. Jules: Google's autonomous coding agent

- **What it does:** connect your GitHub, describe a task, and Jules clones your repo to a cloud VM, makes a plan, writes the code, runs tests, fixes bugs and opens a pull request for you to review.
- **How to start:**
  1. Go to jules.google and sign in (18+).
  2. Connect your GitHub account and pick a repository.
  3. Describe the task ("add a dark mode toggle and tests", "fix the failing login test").
  4. Review Jules's plan, approve it, then review and merge the pull request it opens.
- **Cost:** free plan = **15 tasks per rolling 24 hours, 3 at a time**. More tasks come with Google AI Pro (100/day) or Ultra (300/day).

## Honest limits

- These are Labs/beta products: features, limits and even availability change fast (Opal is proof). Don't build a business-critical workflow on a Labs experiment without a backup.
- Always review the code Jules writes before you merge it, and keep secrets out of your repo.
- Stitch designs and code are a strong first draft, not a finished product: test and adjust them.

## Cost

- Stitch: free (daily limits). Jules: free plan with daily limits; paid plans via Google AI Pro/Ultra. Opal: closed on 17 Nov 2026 (use Gemini skills or Google AI Studio).

---
Want help setting this up for your business? DM **@ai.systemsbyjon**.

# DESIGN: 5 add-ons that give Claude Code better front-end design (Taste Skill, Web Design Guidelines, Awesome DESIGN.md, Image to Code, Playwright CLI)

Keyword: **DESIGN**

> Resource for the video about getting better front-end designs out of Claude Code. Jonathan / Ai.SystemsByJon, 9 Dec 2026.

Claude Code can build websites, but left alone it tends to make the same generic "AI-looking" page. These five free, open-source add-ons fix that from different angles: **Taste Skill** gives it design taste, the **Web Design Guidelines** skill reviews what it built against Vercel's interface rules, **Awesome DESIGN.md** hands it a ready-made design system copied from a real website, **Image to Code** makes it design the page as images first and then build it to match, and **Playwright CLI** lets it open a real browser, take screenshots and read errors. Below is what each one really does today, how to install it, and two updates since the video was written (see "Honest limits").

**The sources (checked 9 Dec 2026, 7:04 to 7:12 AM, America/Chicago):**

- Taste Skill: [github.com/Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) (about 127k stars today, MIT license) · [tasteskill.dev](https://www.tasteskill.dev/) ("The design skill for AI coding agents")
- Web Design Guidelines: [the skill in vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills/tree/main/skills/web-design-guidelines) · [its SKILL.md](https://github.com/vercel-labs/agent-skills/blob/main/skills/web-design-guidelines/SKILL.md) ("Review UI code for Web Interface Guidelines compliance") · [Vercel's Web Interface Guidelines](https://vercel.com/design/guidelines)
- Awesome DESIGN.md: [github.com/VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) (about 138k stars today, MIT license)
- Image to Code: [github.com/Leonxlnx/imagegen-skills](https://github.com/Leonxlnx/imagegen-skills) · [its image-to-code SKILL.md](https://github.com/Leonxlnx/imagegen-skills/blob/main/skills/image-to-code/SKILL.md)
- Playwright CLI: [github.com/microsoft/playwright-cli](https://github.com/microsoft/playwright-cli) (about 15.7k stars today, by Microsoft) · [playwright.dev](https://playwright.dev/)
- Not my products, and I'm not affiliated with any of them. Open-source projects change fast; if the official pages say something different, the official pages win.

## What it does (and what it doesn't)

- **Taste Skill:** an "Agent Skill" (a set of instructions plus small scripts that Claude Code loads when it builds a page). Its site says it "gives your agent design references, imagery and rules for avoiding generic layouts" and "checks the result in a browser, down to the spacing on a phone". In practice it picks a colour palette and font pairing for the kind of business, starts from one design system, uses real photos and real icons, and runs a checker in headless Chrome before it hands the page over. It is built for **company and marketing websites**.
- **Web Design Guidelines (by Vercel):** a review skill. You ask Claude Code to "review my UI" and it checks your code against Vercel's Web Interface Guidelines (100+ rules on accessibility, focus, forms, loading states, animation, layout and more) and lists problems as `file:line` findings. It **reviews**; it does not redesign anything by itself.
- **Awesome DESIGN.md (by VoltAgent):** a collection of **DESIGN.md** files, plain-text design systems (colours, typography, spacing, buttons, rules) written from well-known websites. You copy one into your project and tell your agent "build me a page that looks like this". It is a library of files, not a program you install.
- **Image to Code (by the Taste Skill author):** a skill that makes the agent **generate the design images first**, study them, and then build the website to match them as closely as it can. It moved out of the Taste Skill repo into its own repo, **imagegen-skills**, in October 2026 (same install name).
- **Playwright CLI (by Microsoft):** a command-line tool plus a skill that lets Claude Code open a real browser, click and type, take screenshots (`playwright-cli screenshot`) and read the browser console and network requests (`playwright-cli console`, `playwright-cli requests`). That is how it can see what it just built and catch errors before you do.

## Requirements

- Claude Code (or another coding agent that supports skills, such as Codex or GitHub Copilot).
- Node.js: version 22 or newer for Taste Skill's scripts, 20 or newer for Playwright CLI.
- Google Chrome, Edge or Chromium installed (Taste Skill's checker and Playwright use a real browser).
- For Image to Code: an agent that can **both generate images and write code** (see "Honest limits").

## How to use it (step by step)

### A. Taste Skill

1. In your project folder, run: `npx skills add https://github.com/Leonxlnx/taste-skill --skill "design-taste-frontend"`
   Or, inside Claude Code: `/plugin marketplace add Leonxlnx/taste-skill` then `/plugin install taste-skill@taste-skill`.
2. Ask Claude Code to build or redesign a site, for example: "Build a homepage for my coffee shop."
3. The skill loads by itself, plans the page screen by screen, builds it, and runs its browser checker before it finishes.

### B. Web Design Guidelines

1. Install Vercel's skills: `npx skills add vercel-labs/agent-skills` (add `--skill web-design-guidelines` if you only want this one).
2. In Claude Code, ask: "Review my UI" or "Check my site against best practices", and point it at your files (for example `src/app/page.tsx`).
3. Fix the findings it lists (each one shows the file and line).

### C. Awesome DESIGN.md

1. Open [github.com/VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) and pick a website style you like from the collection.
2. Copy that site's `DESIGN.md` file into the root folder of your project.
3. Tell Claude Code: "Build me a page that looks like this, following DESIGN.md."

### D. Image to Code

1. Run: `npx skills add https://github.com/Leonxlnx/imagegen-skills --skill "image-to-code"`
   Or, inside Claude Code: `/plugin marketplace add Leonxlnx/imagegen-skills` then `/plugin install imagegen-skills@imagegen-skills`.
2. Ask your agent for a site, for example: "Use image-to-code to design and build a landing page for a yoga studio."
3. The agent makes the design images first, then writes the page to match them.

### E. Playwright CLI

1. Install it: `npm install -g @playwright/cli@latest`
2. Install its skill for Claude Code: `playwright-cli install --skills`
3. Ask Claude Code: "Open my site with playwright-cli, take screenshots of every page and check the console for errors." To watch the browser yourself, it can add `--headed`.

## Honest limits

- **"Five plugins" is a loose word.** Taste Skill, Image to Code and Playwright CLI can be added as Claude Code plugins or skills, Web Design Guidelines is a skill, and **Awesome DESIGN.md is not a plugin at all**: it is a collection of design files you copy into your project.
- **Image to Code works differently from how the video describes it.** Its official description says it makes the agent "first generate the design image(s) itself, deeply analyze them, then implement the website to match them". It is written mainly for Codex and needs an agent that can generate images; Claude Code alone does not generate images. If you already have a design you want copied, giving Claude Code the screenshot directly (or using Awesome DESIGN.md) is the simpler route.
- **Image to Code moved.** It now lives in [Leonxlnx/imagegen-skills](https://github.com/Leonxlnx/imagegen-skills), not in the Taste Skill repo (moved October 2026). The install name did not change.
- **Taste Skill is opinionated.** It is tuned for professional company websites (it compares its target to figma.com and x.ai). For app dashboards or very custom brands you may want to tell it what to keep.
- **The Web Design Guidelines skill only reviews.** It finds problems; you (or Claude Code) still have to fix them, and its rules are partly specific to React/Next.js.
- **Playwright CLI opens a real browser on your computer.** Only point it at sites you own or are allowed to test, and keep logins out of shared sessions.
- **None of these makes design decisions for your brand.** They raise the floor a lot, but you still need to check the result.

## Cost

- All five are free and open source (Taste Skill, imagegen-skills and Awesome DESIGN.md: MIT license; Playwright CLI: Apache-2.0; Vercel agent-skills: MIT license).
- You still need your normal Claude Code plan, and Image to Code needs an agent with image generation.

## Credits

- Taste Skill and imagegen-skills by Leon Lin ([Leonxlnx](https://github.com/Leonxlnx)), Web Design Guidelines and Web Interface Guidelines by [Vercel](https://vercel.com/design/guidelines), Awesome DESIGN.md by [VoltAgent](https://github.com/VoltAgent), Playwright and Playwright CLI by [Microsoft](https://playwright.dev/). Idea credit: Nick Saraev.

---
Want help setting this up for your business? DM **@ai.systemsbyjon**.

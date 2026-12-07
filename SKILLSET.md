# SKILLSET: five Claude skills that actually save sessions

Keyword: **SKILLSET**

> Resource for the reel on the five Claude skills. Jonathan / Ai.SystemsByJon, 6 Dec 2026.

You don't need every skill in the catalog. These five are the ones from the reel, with official names and install commands taken from each project's own docs (checked 6 Dec 2026). None of these are my products. If a command changes, the repo wins. You'll need Node.js for the `npx` installs.

## 1. Find Skills

Searches the open skills ecosystem at skills.sh and helps you install the one you pick.

```bash
npx skills add https://github.com/vercel-labs/skills --skill find-skills
```

Add `-g` if you want it in every project.

- Repo: https://github.com/vercel-labs/skills
- Listing: https://www.skills.sh/vercel-labs/skills/find%20skills

## 2. Superpowers

A working method for your coding agent: it clarifies what you're building, gets a design and a plan signed off, then implements with tests and review.

In Claude Code:

```
/plugin install superpowers@claude-plugins-official
```

- Repo: https://github.com/obra/superpowers

## 3. Claude-Mem

Your agent forgets everything between sessions. Claude-Mem remembers: a second observer takes notes while you work, and the next session starts with a short index of what matters.

```bash
npx claude-mem install
```

Memory lives in `~/.claude-mem` on your machine; cloud sync is opt-in. The installer may ask you to sign in, and the optional hosted observer starts a 30-day free trial that asks for a payment method. Don't use `npm install -g claude-mem` — that only installs the library, not the plugin.

- Repo: https://github.com/thedotmack/claude-mem

## 4. Impeccable

Raises the bar on what your agent ships. It cuts generic AI-looking UI and gives you commands like `critique`, `audit`, and `polish`.

```bash
npx impeccable install
```

Reload your coding tool, then run `/impeccable init` once in the project (`$impeccable init` on Codex).

- Repo: https://github.com/pbakaus/impeccable
- Docs: https://impeccable.style/docs

## 5. Task Observer

A meta-skill by rebelytics. It watches your sessions, logs corrections and repeated work, and proposes skill updates. Nothing changes a skill until you approve it. It is not a standalone repo; it lives at `skills/task-observer/` inside this one:

```bash
npx skills@1.8.1 add rebelytics/one-skill-to-rule-them-all --skill task-observer
```

Add `-g` for all projects. **Installing the files is not enough.** Activate it with the session-start hook and the activation block in `references/environments.md`, then verify in a new session. The README is clear that description matching under-triggers.

- Repo: https://github.com/rebelytics/one-skill-to-rule-them-all

## Quick start

Install all five, start a **new** Claude Code session, ask Find Skills for something you actually need, run `/impeccable init` on a test project, and do a normal hour of work so Claude-Mem and Task Observer have something to record.

## Notes

- Task Observer's official install command currently pins the CLI to `skills@1.8.1`. Use that exact line unless the README changes.

---
Want help setting this up? DM **@ai.systemsbyjon**.

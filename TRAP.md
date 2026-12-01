# TRAP: BLA, the free tool that sets traps for AI trying to copy your app

Keyword: **TRAP**

> Resource for the video about BLA (Blind LLM Agents). Jonathan / Ai.SystemsByJon, 30 Nov 2026.

**BLA** (`bla-agents`) is a **free, open-source** tool ([MIT license](https://github.com/qybaihe/bla/blob/main/LICENSE)) that hardens what you ship (your app, site, or game) so AI reverse-engineering agents have a much harder time understanding it. It plants decoys (fake keys and code, trap source maps) and obstacles that spend the analyzer's tokens and budget, without changing what your users see.

It is not an antivirus and it is not a magic lock: it raises the cost of copying you, it does not make it impossible (limits below).

**The sources (checked 30 Nov 2026, America/Caracas):**

- Repo: [github.com/qybaihe/bla](https://github.com/qybaihe/bla) (7,366 stars as of 30 Nov 2026, GitHub API). README sections "30-Second Quick Start" and "How BLA Works," and [latest release](https://github.com/qybaihe/bla/releases/latest) (**v3.7.0**, published 29 Nov 2026).
- Site and getting started: [bla.tools](https://bla.tools) · [bla.tools/get-started](https://bla.tools/get-started/)
- FAQ (including its limits): [bla.tools/faq](https://bla.tools/faq/)
- npm package: `bla-agents`
- Not my product, and I'm not affiliated with the project. Install it only from the official repo or with `npm i bla-agents`. If a new version changes something, the site and the repo win.

## What it does (and what it doesn't)

- **Decoys (Poison):** it plants format-valid canaries, trap source maps, and "shadow" state machines that look like real logic. An AI analyzing your app follows false paths.
- **Budget exhaustion (Exhaust):** it trips the analyzer's default limits. On the project's own 16-target showcase, its internal model (not a metered measurement) projects **105.6× to 4,817.7×** token amplification. Those figures are estimates from BLA's catalog of analyzer limits.
- **Your app stays the same for users:** the traps sit on branches that never run, so output and speed on the business-logic path do not change. The README reports that all **16 of 16** bundled benchmark targets pass input/output equivalence checks.
- **Formats:** JavaScript/TypeScript, Electron (ASAR), WebAssembly, Python, SQLite, native binaries, GGUF/Safetensors, and Android (DEX), among others (the README lists 26 format shields).
- **It is not** for attacking or breaking other people's software: the project is defensive only, to protect **what you own**.

## Requirements

- **Node.js ^22.23.4 or newer, or 24+.** You don't need extra compilers or bundlers.
- Your project already **built** (`dist/`, `build/`, the `.asar`, the `.wasm`…): BLA works on what came out of the build, not on your source.
- Optional: Claude Code, Codex, Cursor, Windsurf, Gemini CLI, or another compatible agent, if you want to ask for it in plain language.

## How to use it (2 paths)

### A. One command in the terminal

1. Build your project as usual.
2. In the project folder run:

```sh
npx bla-agents harden .
```

   It audits, protects, and verifies. It writes a protected copy to `.bla-hardened/`: **nothing is published yet**.
3. Test that copy. If it works, replace your build with the protected version:

```sh
npx bla-agents harden . --apply
```

4. If something went wrong, restore the original build with `npx bla-agents harden . --restore`.

### B. From Claude Code or Codex

1. Register BLA once with your agent:

```sh
npx bla-agents setup
```

2. Ask in the chat: "Harden my software against REA."
3. The agent runs BLA's tools in order and **asks you before** it replaces your build. Then it runs your tests.

Do this **just before you publish** each version, as in the video.

## Honest limits

- **It is not an anti-copy seal.** The official FAQ says it: it raises the cost of analysis and plants decoys, but it is not magic. Many of the analyzer limits BLA trips can be raised by whoever is analyzing; in that case the trap mostly costs them more retries.
- **Manual reverse engineering** (a person with Ghidra, Frida, LLDB, or JADX) is outside what their commodity tests measure.
- **A capable agent can still reconstruct logic** if secrets or business invariants ship in the client. BLA's own write-up is clear about a white-box ceiling: this is not cryptographic secrecy. Keep signing keys and real secrets on a server you control.
- **Test before you publish.** `--apply` only replaces the build (never your source) and keeps the original aside, but run your tests on the protected version before you ship.
- **Young, very active project:** it ships versions almost daily. Pin the version you tested in your pipeline.
- **It does not fix secrets stored badly.** If your app ships a real API key in client code, take it out; BLA does not make that key safe.

## Cost

- Tool and code: **free** (MIT).
- If you run it from Claude Code or Codex, that uses your existing plan.

## Credits

- BLA (`bla-agents`): [qybaihe](https://github.com/qybaihe) and contributors, MIT license.

---
Want help setting this up for your business? DM **@ai.systemsbyjon**.

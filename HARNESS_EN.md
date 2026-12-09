# HARNESS: Harness² by Google Research, the framework that makes an AI agent improve its own setup

Keyword: **HARNESS**

> Resource for the video about Harness² (Harness 2). Jonathan / Ai.SystemsByJon, 9 Dec 2026.

A **harness** is everything around an AI model that turns it into an agent: its instructions (system prompt), guardrails, memory, tool guidance, subagents, skills, scripts and plugins. **Harness²** is a free, open-source research framework from **Google Research** (Google Cloud AI Research, with Northwestern University) that improves that harness automatically. The model itself never changes. You give it a task; it tries the same task with several edited setups, compares how each one did, keeps what worked, and saves the lessons for the next task. Below is what it really does, how to try it, and some important limits. The biggest one: **it is a research tool that runs on Linux, and its agent "executors" are OpenCode and Codex, not Claude Code** (see "Honest limits").

**The sources (checked 9 Dec 2026, 10:25 to 10:35 AM, America/Chicago):**

- Harness²: [GitHub repo google-research/harness2](https://github.com/google-research/harness2) (27.6k stars and 2.8k forks today, Apache-2.0 license) · [Project site harness2.github.io](https://harness2.github.io) · [Paper on arXiv: 2610.14224](https://arxiv.org/abs/2610.14224) ("Harness²: Recursive Agent Harnessing for an Open World") · [Setup guide](https://github.com/google-research/harness2/blob/main/docs/SETUP.md) · [Benchmark guides](https://github.com/google-research/harness2/blob/main/docs/BENCHMARKS.md)
- Executors it supports: [Codex (openai/codex)](https://github.com/openai/codex) · OpenCode (the default executor)
- Claude Code, for comparison: [anthropics/claude-code](https://github.com/anthropics/claude-code)
- These aren't my products, and I'm not affiliated with any of them. The repo itself says "This is not an officially supported Google product." If the official pages say something different from this guide, the official pages win.

## What it does (and what it doesn't)

- **Task-level loop ("Propose, Probe, Compose"):** an *improver* model proposes edits to the agent's harness (general edits and edits specific to the field), the agent re-runs **the same task** with each edited harness, and a *composer* compares the runs and merges the edits that helped into a final harness for that task. No answer key is needed.
- **Harnessing-level loop (the "saves those lessons" part):** after each task, the adopted harness and the lessons it learned go into a persistent *improvement library*, so the next task's refinement starts from what worked before.
- **What it can change:** eight parts of the harness, which are system prompt, guardrails, memory, tool guidance, subagents, skills, scripts and plugins.
- **What it doesn't do:** it does **not** retrain or fine-tune the model (the weights stay fixed). And it isn't a chat app or a button inside Claude Code. It's a Python command-line research framework that you run on benchmark-style tasks.
- **Reported results (from the project, not independent):** a single Harness² step improved GLM-5 and Gemini 3.5 Flash over their base harnesses, by up to 11.5 points on WorkBuddy-Bench, 4.5 points on JobBench and 11.8 percentage points on LAB's partial pass rate. On the project site, Gemini 3.5 Flash with OpenCode goes from 72.4 to 77.5 (+5.1) on WorkBuddy, and reaches 80.8 with parallel recursion at k = 5.

## Requirements

- **Linux, Python 3.12 and [uv](https://docs.astral.sh/uv/getting-started/installation/)** (the README's stated setup).
- For anything beyond the demo: **Node.js 20+**, the **Google Cloud CLI**, and model access. The provided configuration uses **Vertex AI** (Gemini executors and judges, with Gemini or Claude on Vertex as the improver). The Codex executor needs a Responses-API endpoint.
- Per benchmark: LAB needs Pandoc and Poppler, and WorkBuddy-Bench needs Docker.

## How to use it (step by step)

1. Install `uv` and clone the repo:
   ```sh
   git clone https://github.com/google-research/harness2
   cd harness2
   uv venv --python 3.12 .venv
   source .venv/bin/activate
   uv pip install -e '.[render]'
   ```
2. **Try the free local demo first.** It needs no model credentials or API keys, and it runs both recursion modes with deterministic editors and real Python runs:
   ```sh
   harness2-demo --output runs/demo --k 2
   ```
   Open the `runs/demo` folder to see the candidate harnesses, the composed harness and the reflection notes.
3. To run it with real models, copy `.env.example` to `.env`, fill in your Vertex AI project and model IDs, then log in with `gcloud auth application-default login` (see the [setup guide](https://github.com/google-research/harness2/blob/main/docs/SETUP.md)).
4. Install one benchmark and check it, for example LAB: `harness2-setup lab` and then `harness2-check --bench lab`.
5. Run one small task first. Each model-backed run costs money:
   ```sh
   harness2 --bench lab --k 1 --mode parallel --only-domains antitrust-competition --max-tasks 1
   harness2-judge --bench lab --k 1 --mode parallel
   harness2-report --bench lab --k 1 --mode parallel
   ```
   Add `--dry-run` to `harness2` to preview which tasks it would run, without calling any model.
6. To use **Codex** instead of the default OpenCode executor, add `--substrate cx` (Codex setup is in the [setup guide](https://github.com/google-research/harness2/blob/main/docs/SETUP.md#codex-executor)). `--k` sets how many candidate edits it tries; `--mode sequential` refines step by step instead of in parallel.

## Honest limits

- **Claude Code is not a supported executor.** The video says it "works with both Claude Code and Codex." As of 9 Dec 2026 the repo says the release supports **"OpenCode and Codex executors."** Claude can be used as the *improver* model (via Vertex AI), but you can't plug Harness² into your Claude Code setup today. Codex is supported.
- **"Completely free" means the code is free (Apache 2.0).** Running it on real tasks uses paid model APIs (Vertex AI or another endpoint). The README says: "Model-backed runs incur API costs." Only the local demo runs without credentials.
- **"Every time you use it" is how the research loop works, not an everyday assistant feature.** It improves the harness across a stream of benchmark tasks that you run with its commands. It isn't something that runs in the background while you use your normal coding agent.
- **The stars are real.** The video says it "already crossed 25,000 stars." That's true: 27.6k stars on 9 Dec 2026.
- **It is research software from Google Research, not an official Google product.** The repo says so and isn't covered by Google's vulnerability rewards program.
- **Safety:** the README warns that executor network access is unrestricted and that Codex runs with its sandbox disabled. Run it in a VM or container and don't point it at private data.
- **Linux only** per the README. Windows and macOS aren't listed.

## Cost

- Harness² code: free and open source (Apache 2.0). The local demo is free.
- Real runs: you pay for the model calls (Vertex AI Gemini/Claude, or your Codex/Responses endpoint). Start with `--max-tasks 1`.

## Credits

- Harness² by Ruiyao Xu, Yanfei Chen, Zhongying CuiZhu, Bhavana Dalvi Mishra, Yifei Ming, Han Yu, Rujun Han, Chen-Yu Lee and Tomas Pfister (Northwestern University, Google Cloud AI Research): [github.com/google-research/harness2](https://github.com/google-research/harness2), [harness2.github.io](https://harness2.github.io). Codex by OpenAI, OpenCode by its authors, Claude Code by Anthropic.

---
Want help setting this up for your business? DM **@ai.systemsbyjon**.

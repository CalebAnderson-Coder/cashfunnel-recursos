# FREECODE: run Claude Code free with Free Claude Code (NVIDIA NIM, OpenRouter or Ollama)

Keyword: **FREECODE**

> Resource for the video about the free Claude Code repo. Jonathan / Ai.SystemsByJon, 6 Dec 2026.

**Free Claude Code** (FCC, `Alishahryar1/free-claude-code`) is a **free, open-source** local proxy ([AGPL-3.0 license](https://github.com/Alishahryar1/free-claude-code/blob/main/LICENSE)). It lets Claude Code (and 11 other coding agents) send its requests to models from other providers. Some of those providers have free tiers, like NVIDIA NIM and OpenRouter, and Ollama runs models on your own computer. You keep the Claude Code terminal you know, but the model answering is not Claude.

It is not an Anthropic product, and it does not give you Claude models for free: it swaps the model behind Claude Code (limits below).

**The sources (checked 6 Dec 2026, America/Chicago):**

- Repo: [github.com/Alishahryar1/free-claude-code](https://github.com/Alishahryar1/free-claude-code) (77.8k stars and 12.2k forks on 6 Dec 2026, GitHub API). README sections "Quick Start", "Choose A Provider" and "Local providers → Ollama".
- NVIDIA NIM free endpoints: [build.nvidia.com/models](https://build.nvidia.com/models) (filter "Free Endpoint"). On 6 Dec 2026 it lists [kimi-k3.1-pro](https://build.nvidia.com/moonshotai) and [glm-5-3-flash](https://build.nvidia.com/z-ai) as Free Endpoint. NVIDIA API keys: [build.nvidia.com/settings/api-keys](https://build.nvidia.com/settings/api-keys) (needs a free NVIDIA account).
- OpenRouter: [openrouter.ai](https://openrouter.ai/) · free models: [openrouter.ai/models?q=free](https://openrouter.ai/models?q=free) · keys: [openrouter.ai/keys](https://openrouter.ai/keys)
- Ollama (local models): [ollama.com](https://ollama.com/)
- Not my product, and I'm not affiliated with the project or with Anthropic. The README itself says: "Independent open-source project. Not affiliated with or endorsed by Anthropic." Install it only from the official repo. If a new version changes something, the repo wins.

## What it does (and what it doesn't)

- **Keeps Claude Code, swaps the model:** FCC runs a local server that speaks the Anthropic Messages API. Claude Code talks to it, and FCC forwards each request to the provider and model you picked.
- **Many providers:** the README lists 61 providers (free, paid, subscription and local). Examples are NVIDIA NIM, OpenRouter, DeepSeek, Kimi, Z.ai (GLM), LM Studio, llama.cpp and Ollama.
- **Not only Claude Code:** it also works with Codex, OpenCode, Cline, Pi and other agents (12 in total).
- **Admin UI:** a local web page where you paste keys, pick the model and set fallbacks.
- **It does not** give you Anthropic's Claude models for free. The answers come from the model you choose (Nemotron, Kimi, GLM, a local Llama…), and quality depends on that model.

## Requirements

- macOS, Linux or Windows, and a terminal.
- **Claude Code** installed (the FCC installer lets you choose which agents to set up).
- A free API key from **NVIDIA NIM** or **OpenRouter**, **or** **Ollama** installed with a local model. For local models you need a strong enough computer (a good GPU or Apple Silicon with plenty of memory).

## How to use it (step by step)

### 1. Install FCC (command 1)

macOS/Linux:

```sh
curl -fsSL "https://raw.githubusercontent.com/Alishahryar1/free-claude-code/main/scripts/install.sh" | sh
```

Windows PowerShell:

```powershell
& ([scriptblock]::Create((irm "https://raw.githubusercontent.com/Alishahryar1/free-claude-code/main/scripts/install.ps1")))
```

When it asks, pick **Claude Code** (and any other agents you want).

### 2. Start FCC

- Windows / macOS: open **Free Claude Code** from your apps.
- Linux: run `fcc-server` and keep that terminal open.

The Admin UI opens after it starts.

### 3. Pick your provider

- **NVIDIA NIM (free key):** create a key at [build.nvidia.com/settings/api-keys](https://build.nvidia.com/settings/api-keys). In the Admin UI open **Providers → NVIDIA NIM**, click **Add key**, paste it, **Save**. Pick a model (the default is `nvidia_nim/nvidia/nemotron-3-ultra-550b-a55b`) and click **Apply**.
- **OpenRouter (free key):** create a key at [openrouter.ai/keys](https://openrouter.ai/keys), add it as `OPENROUTER_API_KEY` in the Admin UI, and pick a free model (the README's example is `open_router/openrouter/free`). Click **Apply**.
- **Ollama (local, no key):** install Ollama, then run:

```sh
ollama pull llama3.1
ollama serve
```

  In the Admin UI use the model tag from `ollama list` with the `ollama/` prefix (for example `ollama/llama3.1`).

### 4. Run Claude Code through FCC (command 2)

```sh
fcc-claude
```

That opens your normal Claude Code terminal, now answered by the model you picked.

To update later, run `fcc-update`.

## Honest limits

- **It is not Claude.** Claude Code is the interface; the model answering is NVIDIA's, Kimi, GLM, DeepSeek, a local model, or whatever you picked. Expect different (often weaker) results than Claude on hard coding tasks.
- **"Free" depends on each provider.** The README says it: "Free-tier availability and limits are controlled by each provider and may change." Free endpoints have rate limits and can disappear.
- **Which models are free changes over time.** On 6 Dec 2026, NVIDIA lists Kimi (kimi-k3.1-pro) and GLM (glm-5-3-flash) as Free Endpoint. On the same day, OpenRouter's public model list had **no free DeepSeek, Kimi or GLM variant**: its 15 free models were mostly NVIDIA Nemotron and Google Gemma. The DeepSeek models it lists are paid. A free DeepSeek route may exist through other providers in FCC's catalog, but I did not verify those.
- **"Five seconds" is the pitch, not the real time.** The installer, the key setup and picking a model take a few minutes the first time.
- **Your code goes to whichever provider you pick.** Read that provider's terms and data policy before you send private code. Ollama keeps everything on your machine.
- **Local models need hardware.** Big models need a good GPU or lots of memory; small local models are much weaker at coding.
- **Very active project:** it ships releases often (177 releases; the latest on 6 Dec 2026 was v6.19.71, published about 4 days earlier). If something breaks after an update, check the repo first.
- **Terms:** use free tiers within each provider's rules. The project says it removes integrations that stop being allowed.

## Cost

- FCC: **free** (AGPL-3.0).
- NVIDIA NIM / OpenRouter free models: **$0** within their free limits (an account and a key are required).
- Ollama: **free**, but it runs on your hardware and electricity.
- Paid models through the same providers cost whatever that provider charges.

## Credits

- Free Claude Code: [Alishahryar1](https://github.com/Alishahryar1) and contributors, AGPL-3.0.
- Claude and Claude Code are trademarks of Anthropic. NVIDIA NIM, OpenRouter, Ollama, DeepSeek, Kimi (Moonshot AI) and GLM (Z.ai) belong to their owners.

---
Want help setting this up for your business? DM **@ai.systemsbyjon**.

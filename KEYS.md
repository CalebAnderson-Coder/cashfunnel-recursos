# KEYS: 3 places to get free AI API keys (Bytez, NVIDIA NIM, OpenRouter)

Keyword: **KEYS**

> Resource for the video about free AI API keys. Jonathan / Ai.SystemsByJon, 7 Dec 2026.

An **API key** is a password that lets an app, a script or an AI tool (like Claude Code, Cursor or n8n) talk to an AI model over the internet. Normally you pay per use. These three sites give you a key you can use **for free, with limits**: **Bytez**, **NVIDIA NIM** (build.nvidia.com) and **OpenRouter**. Below is how to get each key today, what is really free, and one important update: OpenRouter's free list has changed since the video was written (see "Honest limits").

**The sources (checked 7 Dec 2026, 2:27 to 2:30 PM, America/Chicago):**

- Bytez: [bytez.com](https://bytez.com) · [Bytez docs: Welcome](https://docs.bytez.com/model-api/docs/welcome) ("The unified API for 100,000+ AI models") · [Bytez docs: Get started](https://docs.bytez.com/model-api/docs/get-started) ("open-source and closed-source models with a single API key") · [Bytez docs: Billing & Credits](https://docs.bytez.com/model-api/docs/billing) (free plan details) · [Bytez GitHub docs](https://github.com/Bytez-com/docs) ("175k+ Serverless Models")
- NVIDIA NIM: [build.nvidia.com](https://build.nvidia.com) ("Free inference with leading models") · [Model catalog](https://build.nvidia.com/models) (93 models listed today) · [API quickstart: how to get a key](https://docs.api.nvidia.com/nim/docs/api-quickstart) · [NIM FAQ](https://docs.api.nvidia.com/nim/docs/product) (free for prototyping, not production) · [NVIDIA staff forum post on the 40 RPM limit](https://forums.developer.nvidia.com/t/api-rate-limit-increase-is-not-granted-by-requesting-it-here/368420)
- OpenRouter: [Free models list](https://openrouter.ai/models?max_price=0) · [Pricing](https://openrouter.ai/pricing) ("25+ free models", "50 requests/day") · [Rate limits docs](https://openrouter.ai/docs/api-reference/limits) · [Authentication docs](https://openrouter.ai/docs/api/reference/authentication) · [Free Models Router](https://openrouter.ai/docs/cookbook/get-started/free-models-router-playground)
- Not my products, and I'm not affiliated with any of them. Free tiers change often; if the official pages say something different, the official pages win.

## What it does (and what it doesn't)

- **Bytez:** one key for a huge library of open-source models (Bytez says 100,000+ in its docs, 175k+ on its GitHub) covering text, images, video and audio, plus closed models (OpenAI, Anthropic, Google...) if you add your own key from those companies. **Free part:** a small amount of free credit every 4 weeks, and only small open models (up to 7B, meaning "7 billion parameters", a measure of model size; the big famous models are much larger).
- **NVIDIA NIM (build.nvidia.com):** NVIDIA hosts popular models on its own servers and lets you call them for free while you build and test. Today's catalog lists 93 models, including **Kimi** (kimi-k3.1-pro) and **GLM** (glm-5.3-flash). **Free part:** free for prototyping and testing, capped at about **40 requests per minute**.
- **OpenRouter:** one key that reaches hundreds of models from many companies. Models whose name ends in **`:free`** cost nothing to use. **Free part:** a rotating list of free models, 20 requests per minute and 50 per day (more per day if you ever buy $10 of credit).
- **None of these** is unlimited, and none is meant for running a real business at scale for free. They are great for learning, testing and small personal projects.

## Requirements

- An email address to create a free account on each site (all three need a sign-up before you get a key).
- A safe place to store your keys (a password manager). Treat a key like a password.
- Optional: an app that accepts an "OpenAI-compatible" key and address (base URL), such as Cursor, n8n, Open WebUI, or your own script. NVIDIA and OpenRouter both work this way; Bytez has its own libraries plus OpenAI-compatible endpoints.

## How to use it (get your free key, step by step)

### A. Bytez

1. Go to [bytez.com](https://bytez.com) and create an account (sign-up required).
2. Open your **API Dashboard** at [bytez.com/api](https://bytez.com/api). Bytez's docs say: "Copy your key from the API Dashboard."
3. Copy your key and save it somewhere safe.
4. Browse [bytez.com/models](https://bytez.com/models) to pick a model. On the free plan, choose **small open models (7B or smaller)**, for example a small Qwen model.
5. Use the key in your app, or with Bytez's libraries (`pip install bytez` for Python, `npm i bytez.js` for JavaScript).

### B. NVIDIA NIM (build.nvidia.com)

1. Go to [build.nvidia.com/models](https://build.nvidia.com/models) and click a model (for example Kimi or GLM).
2. Click **Get API Key** on the right side of the model page.
3. Type your email and click **Next**. This creates (or signs you into) an NVIDIA account and makes you a member of the free NVIDIA Developer Program (sign-up required).
4. Back on the model page, a pop-up shows your new key. Click **Copy Key** and store it safely (you may not be shown it again).
5. Use it in any OpenAI-compatible app with the address `https://integrate.api.nvidia.com/v1` and the model name shown on the model page (for example `moonshotai/kimi-k3.1-pro`).

### C. OpenRouter

1. Go to [openrouter.ai](https://openrouter.ai) and sign up (sign-up required).
2. Open the [API keys page](https://openrouter.ai/keys) and create a key. Give it a name and, to be safe, set a credit limit.
3. Copy the key (it starts with `sk-or-v1-`) and store it safely.
4. Find a free model on the [free models list](https://openrouter.ai/models?max_price=0): pick one whose ID ends in `:free`, or use **`openrouter/free`**, which picks a free model for you automatically.
5. Try it. Paste this into a terminal (Mac/Linux), replacing `YOUR_KEY_HERE` with your key:

```sh
curl https://openrouter.ai/api/v1/chat/completions \
  -H "Authorization: Bearer YOUR_KEY_HERE" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "openrouter/free",
    "messages": [{"role": "user", "content": "Say hi in one sentence."}]
  }'
```

   In apps like Cursor or n8n, use the address `https://openrouter.ai/api/v1` and your key.

## Honest limits

- **OpenRouter: no free Qwen, Kimi, Llama or GLM today.** The video names these as free on OpenRouter. As of 7 Dec 2026, OpenRouter's live model list has **no `:free` version of Qwen, Kimi, Llama or GLM** (the paid versions are still there). Today's free ones are mostly NVIDIA Nemotron, Google Gemma 4 and smaller models. The free list changes often, so check the free list before you rely on a specific model.
- **OpenRouter: "more than 20 free models" depends on how you count.** OpenRouter's pricing page says "25+ free models", and the free filter shows 27 entries today, but that includes audio, voice and embedding models and routers. Only about 11 models carry the `:free` tag in the live API list today.
- **OpenRouter limits are real limits:** 20 requests per minute and **50 requests per day**. If you have bought at least $10 of credit (all time), the daily cap rises to 1,000. Failed requests count toward the daily cap, and a negative balance blocks free models too.
- **Bytez: the free tier is small.** The free plan gives **$1 of free credit** that refreshes every 4 weeks (and expires after 4 weeks), only **1 request at a time**, and only open models **up to 7B**. Big models like GLM, Kimi or large Qwen need paid credit ($10+ unlocks models up to 35B, $25+ up to 70B, $50+ up to 120B). So "100,000+ models with one key" is true, but most of them are not free to run at full size.
- **Bytez: "world's largest inference API" is Bytez's own description**, not an independent ranking. I could not find that exact phrase on Bytez's current official pages today; the model count (100,000+ in docs, 175k+ on GitHub) is on its official pages.
- **NVIDIA: free for building and testing only.** NVIDIA's FAQ says this access "is for prototyping, research, development and testing purposes only." Using it in a live product needs a paid NVIDIA AI Enterprise license (there is a free 90-day trial).
- **NVIDIA: 40 requests per minute is not an official published number.** NVIDIA staff referred to "the 40 rpm rate limit" in the developer forum (May 2026), and also said the limit "is dependent on model, use-case and the amount of current overall traffic". There is no official way to raise it on the free tier.
- **NVIDIA: "over 80 models" is true for the whole catalog (93 today)**, but many are not chatbots (speech, image, biology, safety models). Qwen appears there only as image models and Llama only as safety models; for chat, the big names today are Kimi, GLM, Mistral Large and NVIDIA Nemotron.
- **Free tiers change without warning.** OpenRouter dropped several free models during 2026. Keep a backup option and don't build anything business-critical on a free tier.
- **Never share or post your keys.** Anyone with your key can use your account. If one leaks, delete it and create a new one.

## Cost

- Bytez: free plan with $1 of credit every 4 weeks (open models up to 7B, 1 request at a time). Pay-as-you-go is $3/month with $5 credit included.
- NVIDIA NIM: free for prototyping and testing (about 40 requests per minute). Production use needs a paid NVIDIA AI Enterprise license.
- OpenRouter: `:free` models cost $0 (20 per minute, 50 per day; 1,000 per day after buying $10 of credit once). Paid models are pay-per-use.

## Credits

- Bytez ([bytez.com](https://bytez.com)), NVIDIA ([build.nvidia.com](https://build.nvidia.com)), OpenRouter ([openrouter.ai](https://openrouter.ai)). Model names belong to their makers (Zhipu/Z.ai GLM, Moonshot AI Kimi, Alibaba Qwen, Meta Llama).

---
Want help setting this up for your business? DM **@ai.systemsbyjon**.

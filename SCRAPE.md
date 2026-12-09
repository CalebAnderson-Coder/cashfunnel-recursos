# SCRAPE: ScrapeGraphAI, the free open-source AI web scraper

Keyword: **SCRAPE**

> Resource for the video about scraping websites with AI for free. Jonathan / Ai.SystemsByJon, 9 Dec 2026.

**ScrapeGraphAI** is an open-source Python library. You give it a website link and describe what you want in plain English (for example "the company description, the founders and their social links"), and an AI model reads the page and hands you back clean, organized data. The library itself is free (MIT license). The AI model it uses is your choice: a free local model on your own computer, or a paid one like OpenAI (see "Honest limits" and "Cost").

**The sources (checked 9 Dec 2026, 9:28 to 9:39 AM, America/Chicago):**

- Library: [github.com/ScrapeGraphAI/Scrapegraph-ai](https://github.com/ScrapeGraphAI/Scrapegraph-ai) ("Python scraper based on AI", **33.1k stars** (33,112 in GitHub's API), 3.4k forks, MIT license, 99.9% Python, latest release v2.3.1)
- Install page: [pypi.org/project/scrapegraphai](https://pypi.org/project/scrapegraphai/) (version 2.3.1, needs Python 3.12 or newer)
- Company site and paid cloud version: [scrapegraphai.com](https://scrapegraphai.com/) ("The scraper for the AI Era"; pricing, plus "Use ScrapeGraphAI in Claude / Codex / Gemini" with MCP, a Skill and a CLI)
- Docs: [docs.scrapegraphai.com/introduction](https://docs.scrapegraphai.com/introduction)
- MCP server (cloud version): [github.com/ScrapeGraphAI/scrapegraph-mcp](https://github.com/ScrapeGraphAI/scrapegraph-mcp) (MIT; needs a ScrapeGraphAI API key)
- Claude Code: [claude.com/product/claude-code](https://claude.com/product/claude-code)
- LinkedIn's rules on scraping: [LinkedIn User Agreement](https://www.linkedin.com/legal/user-agreement)
- Not my product, and I'm not affiliated with ScrapeGraphAI. If the official pages say something different, the official pages win.

## What it does (and what it doesn't)

- **You describe, it extracts.** You pass two things: a `source` (a web address, or a local file like HTML, JSON, XML or Markdown) and a `prompt` in plain English. It returns a Python dictionary (clean, structured data) with what you asked for. The README's example asks for a company's description, founders and social links, and gets them back as a tidy list.
- **Several ready-made "pipelines":** `SmartScraperGraph` (one page), `SearchGraph` (searches the web and reads the top results), `SmartScraperMultiGraph` (many pages, one prompt), `ScriptCreatorGraph` (writes a Python scraper for you) and `SpeechGraph` (turns a page into an audio summary).
- **Bring your own AI model:** OpenAI, Groq, Gemini, Azure, MiniMax and others through their APIs, or a **free local model through Ollama**.
- **Two versions exist:** the free open-source library (you run it yourself) and a **paid managed cloud API** from the same company (they handle browsers, proxies and anti-bot for you, billed in credits). The README explains the difference in a table ("Open Source vs Managed API"). This guide is about the free library.
- **Works with AI coding agents.** Claude Code (or Cursor, Codex, Gemini CLI...) can install the library, write the script and run it for you. ScrapeGraphAI also offers an MCP server, a Skill and a CLI for Claude, Codex and Gemini; those connect to the paid cloud API and need a ScrapeGraphAI API key.
- **What it doesn't do:** it doesn't log in to sites for you, it doesn't get you past paywalls or bot protection on its own, and it doesn't make scraping legal where a site's terms forbid it.

## Requirements

- A Mac, Windows or Linux computer with **Python 3.12 or newer**.
- One AI model:
  - **Free:** [Ollama](https://ollama.com/) installed and a model downloaded (the README example uses `llama3.2`). A computer with 8 GB+ of RAM is a sensible minimum for small models.
  - **Or paid:** an API key from OpenAI (or Groq, Gemini, Azure...). You pay that company per use.
- Optional: Claude Code (or another AI coding agent) if you'd rather have the AI write and run the script for you.

## How to use it (step by step)

1. **Make a project folder and a virtual environment** (keeps things clean). In a terminal:

```sh
mkdir scrape-test && cd scrape-test
python3 -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
```

2. **Install the library and the browser it uses to load pages:**

```sh
pip install scrapegraphai
playwright install
```

3. **Pick your AI model.**
   - Free, local: install Ollama, then run `ollama pull llama3.2`.
   - Or OpenAI: have your API key ready (see the config in step 4).

4. **Create a file called `scrape.py`** and paste the README example (change `source` to the site you want and `prompt` to what you want back):

```python
from scrapegraphai.graphs import SmartScraperGraph
import json

graph_config = {
    "llm": {
        "model": "ollama/llama3.2",   # free local model
        "model_tokens": 8192,
        "format": "json",
    },
    "verbose": True,
    "headless": False,
}

smart_scraper_graph = SmartScraperGraph(
    prompt="Extract useful information from the webpage, including a description of what the company does, founders and social media links",
    source="https://scrapegraphai.com/",
    config=graph_config,
)

result = smart_scraper_graph.run()
print(json.dumps(result, indent=4))
```

   Using OpenAI instead? Replace the `"llm"` block with `{"api_key": "YOUR_OPENAI_API_KEY", "model": "openai/gpt-4o-mini"}` (this is the README's own example).

5. **Run it:** `python scrape.py`. A browser window opens, loads the page, and after a short wait you get the data printed as clean JSON.

6. **Or let Claude Code do it.** Open Claude Code in an empty folder and ask, for example: *"Install the open-source ScrapeGraphAI library (pip install scrapegraphai, then playwright install) in a virtual environment, and write and run a SmartScraperGraph script that goes to <website> and returns <what you want> as JSON. Use Ollama with llama3.2."* Read what it plans to run before you approve it.

7. **Ideas that stay on the safe side:** your competitors' public pricing pages, public product listings, public directories, news and blog pages for research, your own sites.

## Honest limits

- **"Free" means the library.** ScrapeGraphAI itself costs nothing (MIT license). The AI model is separate: a local model with Ollama is free but slower and less accurate on messy pages; OpenAI and other API models charge per use. ScrapeGraphAI's own paid cloud API is a different product (credits).
- **LinkedIn: read this before scraping it.** The video mentions finding leads from LinkedIn. LinkedIn's User Agreement says you agree not to "develop, support or use software, devices, scripts, robots or any other means or processes (such as crawlers...) to scrape or copy the Services, including profiles and other data." Scraping LinkedIn can get your account restricted or banned, and most of LinkedIn is behind a login anyway. Safer options: LinkedIn's own tools (Sales Navigator), public company websites, or data you have permission to use.
- **Respect every site's rules.** Check a site's terms and robots.txt, don't hammer it with requests, and be careful with personal data (privacy laws like GDPR/CCPA apply to scraped personal information).
- **"A minute later" depends.** Time depends on the page, your internet and the model. A cloud model on a simple page is quick; a local model on a slow computer or a long page can take several minutes.
- **Hard sites need more work.** Pages with heavy JavaScript, logins, CAPTCHAs or anti-bot protection may fail with the free library. You'd need to configure proxies and browser settings yourself (the paid cloud API includes them).
- **AI can get things wrong.** The model can miss items or invent a value. Spot-check the results before you use them for anything important.
- **Setup is technical.** You need a terminal and Python 3.12+. If that's new to you, let Claude Code do steps 1 to 5.
- **"Over 30,000 stars" is true today:** 33.1k (33,112) stars on GitHub on 9 Dec 2026.

## Cost

- ScrapeGraphAI open-source library: **free** (MIT license).
- AI model: **free** with a local model through Ollama, or **pay per use** with OpenAI, Groq, Gemini, Azure, etc.
- Optional ScrapeGraphAI managed cloud API (not needed for this guide): Free plan with 500 API credits one-time (10 requests/min); Starter $20/month (10,000 credits); Growth $100/month (100,000 credits); Pro $500/month (750,000 credits). Needed if you use their MCP server, Skill or CLI.
- Claude Code: needs a paid Claude plan or API usage (only if you use it for step 6).

## Credits

- ScrapeGraphAI ([github.com/ScrapeGraphAI/Scrapegraph-ai](https://github.com/ScrapeGraphAI/Scrapegraph-ai), [scrapegraphai.com](https://scrapegraphai.com/)), MIT license, by Marco Vinciguerra, Lorenzo Padoan and contributors. Claude Code by Anthropic. Ollama, OpenAI, LinkedIn and Playwright belong to their owners.

---
Want help setting this up for your business? DM **@ai.systemsbyjon**.

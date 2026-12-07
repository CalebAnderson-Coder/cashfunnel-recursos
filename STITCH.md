# STITCH: let Google Stitch design the UI, then let Claude Code build it (via the Stitch MCP)

Keyword: **STITCH**

> Resource for the video about Google Stitch + Claude Code. Jonathan / Ai.SystemsByJon, 7 Dec 2026.

**Claude Code** is great at writing code but its front-end design is usually generic. **Google Stitch** (a Google Labs beta) turns a plain-English description, plus reference images, into UI screens and a design system. The **Stitch MCP server** lets Claude Code read those designs directly, so you can ask it to build them as real code.

**The sources (checked 7 Dec 2026, America/Chicago):**

- Stitch: [stitch.withgoogle.com](https://stitch.withgoogle.com/) (now redirects to stitch.google.com; labeled **BETA**; "Transform ideas into UI designs for mobile and web applications")
- Stitch MCP setup docs: [stitch.withgoogle.com/docs/mcp/setup](https://stitch.withgoogle.com/docs/mcp/setup) ("Stitch via MCP", API key and OAuth setup, a **Claude Code** section with the `claude mcp add` command)
- Google's launch post: [developers.googleblog.com — Introducing Stitch](https://developers.googleblog.com/en/stitch-a-new-way-to-design-uis/) ("Generate UI from natural language", "Generate UI from images or wireframes", "Export front-end code")
- Claude Code: [claude.com/product/claude-code](https://claude.com/product/claude-code) · MCP in Claude Code: [code.claude.com/docs/en/mcp](https://code.claude.com/docs/en/mcp)
- Reference images: [pinterest.com](https://www.pinterest.com/) · [dribbble.com](https://dribbble.com/)
- Not my products, and I'm not affiliated with Google or Anthropic. If a page changes, the official docs win.

## What it does (and what it doesn't)

- **Stitch designs from words and images:** describe your app in plain English and attach reference images (screenshots from Pinterest or Dribbble work); it generates the screens and a design system.
- **The Stitch MCP is a remote server** (it lives in Google's cloud, not on your machine). Once connected, Claude Code can read your Stitch projects and designs.
- **Claude Code writes the code.** Stitch gives it the design; you still review, run and test what it builds.
- **It does not** publish or host your app, and it does not replace your own review of the code.

## Requirements

- A Google account to sign in to Stitch.
- Claude Code installed and a plan that includes it (see Cost).
- A Stitch API key (Stitch Settings → API Keys) or the OAuth route described in the docs.

## How to use it

1. **Design in Stitch.** Go to [stitch.withgoogle.com](https://stitch.withgoogle.com/), describe your app idea in plain English, and attach a few reference images from Pinterest or Dribbble. Iterate until you like the screens and the design system.
2. **Get a key.** Per the docs: open your **Stitch Settings** page → **API Keys** → **Create API Key** → copy it and keep it somewhere safe. Never commit it to a repo or put it in client-side code.
3. **Connect it to Claude Code.** In the video, this is Stitch's **Export → MCP → Set up MCP → choose Claude Code**, then copy the command it gives you. (That menu lives inside the signed-in app; I could not check its exact labels today without logging in. If it looks different, use the docs.) The docs' Claude Code entry starts with:

```sh
claude mcp add stitch --transport http https://stitch.googleapis.com/mcp
```

   With an API key, the docs' config uses the header `X-Goog-Api-Key`. In Claude Code that is:

```sh
claude mcp add stitch --transport http https://stitch.googleapis.com/mcp --header "X-Goog-Api-Key: YOUR-API-KEY"
```

   Paste it into your terminal. Then run `/mcp` inside Claude Code to confirm `stitch` is connected.
4. **Build it.** In Claude Code, use a prompt like the one in the video:

> Use the Stitch MCP to pull every screen in my project and build them as a production-ready app. Match the design system exactly.

   Then ask it to connect the screens, add animations, and run/test the app.

## Honest limits

- **Stitch is a beta** (Google Labs). Features, limits and menus can change; the docs are the source of truth.
- **"Production-ready" still needs you:** check accessibility, responsiveness, real data, security and tests before you ship.
- **Keys:** an API key gives access to your Stitch designs. The docs recommend keeping it out of public repos; Stitch automatically disables keys it finds publicly exposed. OAuth tokens in the docs' OAuth route expire about every hour and need refreshing.
- **Reference images:** use them for inspiration. Don't copy someone's exact design.

## Cost

- **Stitch:** the public pages I checked today list no price; it is labeled BETA and needs a Google sign-in. Check the app for any usage limits.
- **Claude Code:** per its official page, it comes with a Claude Pro, Max, Ultra, Team or Enterprise plan, or a Claude Console account (API tokens at standard API pricing).

## Credits

- Google Stitch: Google Labs. Claude Code: Anthropic.
- Video format inspired by a public short from Nick Saraev (Nick Automates).

---
Want help setting this up for your business? DM **@ai.systemsbyjon**.

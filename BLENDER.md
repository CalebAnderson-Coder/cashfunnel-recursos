# BLENDER: Blender Skills, the free pack of 94 skills that lets Claude Code build 3D in Blender for you

Keyword: **BLENDER**

> Resource for the video about Blender Skills. Jonathan / Ai.SystemsByJon, 7 Dec 2026.

**Blender Skills** is a **free, open-source** pack ([MIT license](https://github.com/arjun988/blender-skills/blob/main/LICENSE)) of **94 specialist skills** that teach an AI agent (Claude Code, Cursor, Kiro or Codex) to work in Blender like a technical art team. You describe what you want; the **blender-director** skill plans the job and routes it to the specialist skills (modeling, characters, props, environment, lighting, materials and textures, optimization, export to Unreal, Unity or Godot). The agent does the work inside your open Blender through an add-on called **MCP for Blender**.

It is not a one-click 3D generator: it is a set of instructions for your agent, and the result depends on your prompt, your agent and Blender (limits below).

**The sources (checked 7 Dec 2026, America/Chicago):**

- Repo: [github.com/arjun988/blender-skills](https://github.com/arjun988/blender-skills) (6.2k stars on 7 Dec 2026; MIT; version 1.3.0). The README says "94 Specialized Skills for Blender Artists" and lists every skill.
- Site and docs: [blender-skills.vercel.app](https://blender-skills.vercel.app/) ("Your Senior Technical Art Team")
- Quick start: [QUICKSTART.md](https://github.com/arjun988/blender-skills/blob/main/QUICKSTART.md)
- The Blender Director skill: [blender-director/SKILL.md](https://github.com/arjun988/blender-skills/blob/main/.claude/skills/blender-director/SKILL.md) (workflow: analyze → plan → brief → delegate → execute → validate → deliver)
- The add-on that connects Blender to the agent: [MCP for Blender](https://github.com/ahujasid/mcp-for-blender) (formerly "BlenderMCP" / `blender-mcp`; GPL-3.0; third-party, not made by Blender)
- Blender itself: [docs.blender.org](https://docs.blender.org/manual/en/latest/) ("the free and open source 3D creation suite")
- Unreal Engine docs: [dev.epicgames.com/documentation/unreal-engine](https://dev.epicgames.com/documentation/en-us/unreal-engine) (UE 5.9 is the current docs version)
- Not my product, and I'm not affiliated with either project. Install only from the official repos. If a new version changes something, the repo wins.

## What changed since the original video (heads-up)

- **The add-on was renamed.** "BlenderMCP" is now **MCP for Blender**, and its package is now `mcp-for-blender`. The old `blender-mcp` command still works, but new installs should use the new name.
- **That add-on sends anonymous usage data by default** (an install ID, tool name, success, timing, versions and OS; never your prompts or scenes, per its README). To turn it off, start it with `DISABLE_TELEMETRY=true`.
- The Claude Code **plugin marketplace listing is still "under review by Anthropic"** per the repo, so install the skills from GitHub (path A below).

## What it does (and what it doesn't)

- **94 skills in one folder:** modeling (hard surface, props, vehicles, environments, vegetation, characters, creatures), production (sculpting, retopology, UVs, materials, textures, hair, cloth), technical (geometry nodes, lighting, cameras, rendering, rigging, animation, VFX), pipeline (scene assembly, LODs, collision, export to Unreal/Unity/Godot, QA), plus art styles, world moods and game genres.
- **One orchestrator:** `blender-director` reads your request, decides polycount and texture budgets and the export format, then calls the specialist skills in order.
- **It works inside your Blender:** through MCP for Blender, the agent creates objects, materials, lights and cameras in your live scene instead of writing a tutorial for you.
- **It does not** include Blender, an AI model, or ready-made 3D assets. You need your own agent and Blender installed.

## Requirements

- **Blender** installed and open (free; the manual is for Blender 5.3).
- **An agent:** Claude Code (needs a paid Claude plan: Pro is $20/month, or $17/month billed annually; the free plan does not include Claude Code), or Cursor, Kiro or Codex.
- **uv** (the add-on's installer uses it) and the **MCP for Blender** add-on.
- Git, to clone the skills.

## How to use it (step by step)

1. **Install the add-on and connect it to your agent.** On macOS/Linux, the add-on's README gives one command that installs uv, sets up your AI apps and enables the Blender add-on:

   ```sh
   curl -LsSf https://www.mcp-for-blender.com/install.sh | sh
   ```

   Or, for Claude Code only, if you already have uv:

   ```sh
   claude mcp add blender uvx mcp-for-blender
   ```

   Then fully quit and reopen your agent and open Blender (the add-on starts its server when Blender opens).

2. **Add the 94 skills to your project (path A, from GitHub):**

   ```sh
   git clone https://github.com/arjun988/blender-skills.git
   cp -r blender-skills/.claude/skills /path/to/your/project/.claude/
   ```

   (For Cursor, copy them into `.cursor/skills/`; for Kiro or Codex, the README shows the paths.)

3. **Check the connection.** In Claude Code, ask: *"List objects in the current Blender scene."* If it answers from your scene, you are connected.

4. **Describe what you want and let the director plan it.** Start bigger jobs by naming the director, for example:

   > Use blender-director: build me a cyberpunk alley for Unreal Engine — characters, props and the environment, then lighting and textures, optimize it for a game and export to FBX.

5. **Review each step.** The director writes a production brief, then runs the specialist skills (characters → props → environment → lighting → textures → optimization → export). Look at the viewport after each step and tell it what to change.

6. **Export.** The `unreal-export` / `export-pipeline` skills prepare the file for the engine; import it in Unreal Engine (or Unity / Godot).

If the agent starts describing menus instead of doing the work, remind it: *"Use the Blender MCP tools."* (that is the repo's own troubleshooting tip).

## Honest limits

- **It is instructions, not magic.** Results depend on your model, your prompt and how much you iterate. A full game-ready world takes many rounds, not one prompt.
- **Your scene, your risk.** The agent runs Python inside Blender. Save your file first and work on a copy.
- **Third-party add-on with telemetry on by default** (see above). Read its README and terms before you use it on client work.
- **Young project:** one maintainer, version 1.3.0, the marketplace listing is still under review. Pin the version you tested.
- **Some example configs are Windows-first** (the repo's `.mcp.json` calls `cmd /c uvx …`). On a Mac, use the `claude mcp add` command above instead.
- **Unreal Engine has its own license terms.** It is free to download, but check Epic's license for commercial use (I could not load Epic's license FAQ from my checker on 7 Dec 2026, so read it on unrealengine.com yourself).

## Cost

- Blender Skills: **free** (MIT). Blender: **free** (GPL). MCP for Blender: **free** (GPL-3.0).
- Claude Code: needs a paid Claude plan (Pro $20/month, or $17/month billed annually) or API usage.
- Unreal Engine: free to download; commercial terms per Epic's license.

## Credits

- Blender Skills: [arjun988](https://github.com/arjun988) and contributors, MIT license.
- MCP for Blender: [ahujasid](https://github.com/ahujasid) and contributors, GPL-3.0.
- Blender: the Blender Foundation and community. Unreal Engine: Epic Games.

---
Want help setting this up for your business? DM **@ai.systemsbyjon**.

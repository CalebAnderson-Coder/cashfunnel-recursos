# SITIO: 5 herramientas gratis para que Claude diseñe sitios web

Recurso del video «5 herramientas gratis para que Claude diseñe sitios web» — Brian Anderson / CashFunnel, 6 de diciembre de 2026.

## Qué hace

1. **Astryx**: sistema de diseño open source que nació dentro de Meta y que, según su README, mueve más de 13.000 apps. Trae más de 150 componentes de React accesibles, y su `init` guarda la guía en `AGENTS.md`/`CLAUDE.md` para que Claude construya con esos mismos componentes. Licencia MIT. **Sigue en beta.** Fuente: https://github.com/meta/astryx · https://astryx.atmeta.com
2. **Hallmark**, de Together AI: skill de diseño contra el «AI slop» para Claude Code, Cursor y Codex. Más de 60.000 estrellas en GitHub (67,5 mil el 6-dic-2026) y cincuenta temas («Fifty themes») para empezar. Licencia MIT. Fuente: https://github.com/Nutlope/hallmark · https://www.usehallmark.com
3. **21st (MCP de 21st.dev)**: conector para tu agente; Claude busca entre más de 12.000 componentes de React y Tailwind («Search 12,000+ components» en 21st.dev/mcp; el repo dice «10,000+»). Pide una clave gratis. Licencia ISC. Fuente: https://github.com/21st-dev/magic-mcp · https://21st.dev/mcp
4. **Hairline**: figuras isométricas de línea que responden al cursor (treinta y tres incluidas), y la skill `hairline-create`, que dibuja figuras nuevas siguiendo sus diez reglas. Licencia MIT. Fuente: https://github.com/lucasmarkes/hairline · https://hairline.lucasmarkes.com
5. **Unslop**: skill que audita tu pantalla, te propone una dirección antes de editar y la corrige en nueve pasadas (espaciado, color, íconos, texto, tipografía, layout, detalles, visuales y movimiento). Licencia CC BY 4.0. Fuente: https://github.com/heydamir/unslop

## Cómo empezar

1. **Astryx** (proyecto React 19+):
   `npm install @astryxdesign/core @astryxdesign/theme-neutral @stylexjs/stylex` · `npm install -D @astryxdesign/cli` · `npx @astryxdesign/cli init`
2. **Hallmark**: `npx skills add nutlope/hallmark -g` (o en Claude Code: `/plugin marketplace add nutlope/hallmark` y `/plugin install hallmark@hallmark`). Si no se activa sola, pídele: «usa hallmark para construir…».
3. **21st**: `npx @21st-dev/cli@latest init --client claude` y crea tu clave gratis en https://21st.dev/mcp.
4. **Hairline**: `npx skills add lucasmarkes/hairline`; luego escribe `/hairline-create` y tu idea (ej. «/hairline-create un embudo de ventas»).
5. **Unslop**: `claude plugin install unslop --marketplace heydamir/unslop`; luego `/unslop mi landing page`.

## Qué no hace la versión gratis

- Astryx está en beta: puede cambiar antes de la versión estable. Es para proyectos React.
- 21st: buscar es gratis, pero una cuenta gratis solo trae 2 descargas de código de componentes al día (web, MCP y CLI juntos), según 21st.dev/mcp.
- Unslop puede usar servicios de imagen de pago (fal, Replicate, OpenAI, Higgsfield) en la pasada de visuales; siempre te muestra el prompt y pregunta antes de cada generación paga. Si lo compartes o modificas, da crédito a Damir Sokolovsky (CC BY 4.0).
- Ninguna diseña sola: necesitas un agente de código (Claude Code, Codex o Cursor) y tú decides qué se publica. Ninguna garantiza un resultado igual al de un diseñador.

Si quieres aprender a hacer reels con IA paso a paso, la comunidad «Contenido en Sistema» en Skool es gratis: https://www.skool.com/primer-empleado-ia-6500

## Enlaces

- https://github.com/meta/astryx
- https://github.com/Nutlope/hallmark
- https://21st.dev/mcp
- https://github.com/lucasmarkes/hairline
- https://github.com/heydamir/unslop

---
Palabra clave: **SITIO** · Brian Anderson

Agenda tu reel de regalo (15 min): https://calendly.com/brian-agentlead/done-with-you

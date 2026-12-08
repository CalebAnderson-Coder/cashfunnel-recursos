# IMPECABLE — 3 skills gratis para que tu web no se vea hecha con IA
Verificado el 7-dic-2026 en GitHub. Necesitas un agente de código (Claude Code, Cursor o Codex); las skills son gratis y open source, el agente va aparte.

## Por qué pasa
Los modelos caen en los mismos patrones: una etiqueta encima de cada título, etiquetas en mayúsculas espaciadas, una sola palabra de color en el titular, una suscripción al final de cada página… Hallmark llama a eso señales que se leen como hechas por máquina.

## 1. Hallmark (Nutlope/hallmark · MIT · 68.199 estrellas al 7-dic-2026)
- Qué es: en palabras de su repositorio, una «skill de diseño anti-relleno de IA para Claude Code, Cursor y Codex». Una skill de diseño que se niega a que la página parezca generada por IA: te propone tres temas de un catálogo de 50, arma la página y la revisa en un navegador real contra esos patrones.
- Instalar: `npx skills add nutlope/hallmark -g` (Node 18+). Solo para Claude Code: `npx skills add nutlope/hallmark -g --agent claude-code`, o como plugin: `/plugin marketplace add nutlope/hallmark` y `/plugin install hallmark@hallmark`.
- Usar: pídele a Claude una página; para una existente: `/hallmark redesign <ruta>` (rehace) o `/hallmark audit <ruta>` (solo reporta).
- Repo: https://github.com/Nutlope/hallmark

## 2. Impeccable (pbakaus/impeccable · Apache-2.0 · 123.469 estrellas)
- Qué es: vocabulario de diseño para tu agente; según su repositorio, revisa con crítica y auditoría y «atrapa el relleno de IA antes de que salga publicado».
- Instalar: `npx impeccable install` (sin cuenta; acepta el hook de revisión automática).
- Revisar tu web: `npx impeccable detect https://tu-web.com` (usa tu Chrome/Edge) o `npx impeccable detect src/`.
- Repo: https://github.com/pbakaus/impeccable

## 3. Ponytail (DietrichGebert/ponytail · MIT · 206.495 estrellas)
- Qué es: hace que tu agente piense como «el senior más vago del equipo»: el mejor código es el que nunca escribiste. Antes de escribir, revisa si hace falta, si ya existe en tu proyecto, en la librería estándar o en el navegador.
- Ejemplo de su README: pediste un selector de fecha; sin Ponytail, el agente instala una librería o construye un calendario a mano (335 líneas); con Ponytail usa el componente Input que ya tienes y el selector nativo del navegador (10 líneas).
- Instalar en Claude Code: `/plugin marketplace add DietrichGebert/ponytail` y `/plugin install ponytail@ponytail`. Otros agentes: INSTALL.md del repo.
- Instala solo desde `DietrichGebert/ponytail` (GitHub) o `@dietrichgebert/ponytail` (npm).
- Repo: https://github.com/DietrichGebert/ponytail

## Qué no hacen
No diseñan tu marca por ti ni reemplazan tu criterio: guían y revisan a tu agente. Las estrellas cambian cada día; las cifras son del 7-dic-2026.

## Fuentes
Consultadas el 7-dic-2026, America/Caracas:
- https://github.com/Nutlope/hallmark
- https://github.com/pbakaus/impeccable
- https://github.com/DietrichGebert/ponytail

Guía educativa de Brian Anderson. No es un producto de Nutlope, pbakaus, DietrichGebert ni Anthropic, ni una promesa de resultados.

---
Palabra clave: **IMPECABLE** · Brian Anderson

Agenda tu reel de regalo (15 min): https://calendly.com/brian-agentlead/done-with-you

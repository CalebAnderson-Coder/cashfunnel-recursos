# INSTAGRAM: 13 skills gratis para que Claude Code te arme el Instagram

Recurso del video sobre instagram-agent-skill — Brian Anderson / CashFunnel, 7 de diciembre de 2026.

**instagram-agent-skill** son **13 skills gratis (licencia MIT)** para Claude, de Jake Schincariol. Sin registro, sin API key y sin conectar tu cuenta. **Escriben; tú publicas**: nada sale a Instagram hasta que tú digas que sí.

## Enlace oficial

- Repo: https://github.com/Jakeschincariol/instagram-agent-skill (MIT)
- Este software no es mío: te dejo el repo oficial y una guía con sus límites.

## Cómo instalarlo

Pega esto en Claude:

```text
https://github.com/Jakeschincariol/instagram-agent-skill

Install this skill, then confirm /ig-reel works.
```

O a mano en Claude Code:

```bash
git clone https://github.com/Jakeschincariol/instagram-agent-skill.git
cp -r instagram-agent-skill/skills/ig-* ~/.claude/skills/
```

O como plugin:

```text
/plugin marketplace add Jakeschincariol/instagram-agent-skill
/plugin install instagram-agent
```

¿No usas Claude Code? Puedes pegar un solo `SKILL.md` al inicio de un chat y funciona como modo, pero pierdes las 5 herramientas en Python (lo más útil de /ig-reel y /ig-human).

## Primero: tu voice.md (10 minutos)

Copia `templates/voice.md` a `~/.claude/instagram/voice.md` y llénalo, o mándale a Claude 3 de tus reels y dile «escribe mi voice.md con estos». Todas las skills leen ese archivo: así escriben con tu tono.

## Qué hace cada una

- **/ig-reel**: de una idea a un reel. 3 ganchos sacados de 26 fórmulas, puntuados, más guion, texto en pantalla y tiempos.
- **/ig-viral**: busca lo que funciona en tu nicho y lo ordena por cuánto supera la mediana de su propia cuenta. Lee, no scrapea: tú manejas tu navegador.
- **/ig-caption**: el caption revisado. Te muestra los ~125 caracteres que se ven antes del «más».
- **/ig-carousel**: portada, textos de cada slide y archivos de 1080×1350.
- **/ig-story**: la secuencia de historias del día y qué sticker hace cada trabajo.
- **/ig-profile**: puntúa tu perfil sobre 100 y lo reescribe empezando por lo que más resta.
- **/ig-plan**: tu semana: qué publicar, en qué formato, cuándo y 10 cuentas con las que interactuar.
- **/ig-human**: quita rayas, vocabulario de IA y caracteres invisibles, y pasa el texto por 5 revisiones locales.
- **/ig-comment**: comentarios para posts de otros, según el tipo de post.
- **/ig-reply**: ordena los comentarios de tu post (palabra clave, lead, pregunta, ruido) y escribe las respuestas en ese orden.
- **/ig-dm**: el mensaje de la palabra clave, el primer DM, la propuesta de colaboración y dos seguimientos.
- **/ig-repurpose**: un video, podcast o newsletter convertido en una semana de reels y carruseles.
- **/ig-audit**: revisa lo que ya publicaste y lo ordena por cuánto superó tu mediana.

## Límites

- **No publica ni responde solo**: te deja un bloque listo para copiar y tú lo publicas.
- No conoce tus métricas reales salvo que se las pases. Si falta un dato, deja `{{your number}}` en vez de inventarlo.
- Las 5 revisiones de /ig-human son heurísticas locales: no son GPTZero ni otros detectores y no prometen «indetectable».
- Las fórmulas están pensadas en inglés: revisa que el gancho suene natural en español.
- Las reglas de Instagram cambian (el tope de hashtags pasó de 30 a 5 en diciembre de 2025). Si algo choca con lo que hace Instagram hoy, manda Instagram.
- Necesitas Claude (Claude Code para las herramientas en Python, que es de pago).

Si quieres aprender a hacer reels con IA paso a paso, la comunidad «Contenido en Sistema» en Skool es gratis: https://www.skool.com/primer-empleado-ia-6500

---
Palabra clave: **INSTAGRAM** · Brian Anderson

Agenda tu reel de regalo (15 min): https://calendly.com/brian-agentlead/done-with-you

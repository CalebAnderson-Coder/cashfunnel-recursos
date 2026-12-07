# RECETA: tu primera skill de Claude Code en 3 pasos

Recurso del video «Una skill es una receta que Claude sigue cuando se la pides» — Brian Anderson / CashFunnel, 4 de diciembre de 2026.

Una skill es un archivo `SKILL.md` con instrucciones. Claude la usa cuando hace falta, o la llamas tú con `/nombre-de-la-skill`.

## Paso 1: crea el archivo

En la carpeta de tu proyecto crea `.claude/skills/titular/SKILL.md`. (Si la quieres en todos tus proyectos, va en `~/.claude/skills/titular/SKILL.md`.)

## Paso 2: pega esto

```markdown
---
name: titular
description: Convierte un texto largo en un titular corto para un reel.
---
Con el texto de abajo devuelve TITULAR (máx. 8 palabras, en mayúsculas)
y GANCHO (una pregunta de máx. 10 palabras). No inventes datos.

$ARGUMENTS
```

`$ARGUMENTS` es el texto que escribes después del comando.

## Paso 3: úsala

Abre Claude Code en esa carpeta y escribe:

```text
/titular <pega aquí tu texto>
```

Ves el resultado al instante. Cambia las instrucciones y vuelve a probar: así ajustas tu receta.

## Límites

- No todas las skills que encuentras en internet son de Anthropic ni están verificadas. Lee cualquier skill de terceros antes de instalarla.
- Necesitas Claude Code (de pago).

Documentación oficial: https://code.claude.com/docs/en/skills

Si quieres aprender a hacer reels con IA paso a paso, la comunidad «Contenido en Sistema» en Skool es gratis: https://www.skool.com/primer-empleado-ia-6500

---
Palabra clave: **RECETA** · Brian Anderson

Agenda tu reel de regalo (15 min): https://calendly.com/brian-agentlead/done-with-you

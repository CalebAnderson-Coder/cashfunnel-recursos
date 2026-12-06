# ENTRENA: cómo entrenar a Claude con una skill (3 instrucciones listas para copiar)

Recurso del video «Menos agentes, más skills». Brian Anderson / CashFunnel, diciembre de 2026.

En la charla «Don't Build Agents, Build Skills Instead», Barry Zhang y Mahesh Murag, de Anthropic, propusieron algo que te ahorra trabajo: en vez de crear un agente nuevo para cada tarea, dale **skills** al agente que ya tienes.

Una skill es como un **manual guardado en una carpeta**: un archivo `SKILL.md` con instrucciones (y, si hace falta, ejemplos o scripts al lado). Claude puede consultarlo cuando el trabajo lo necesita.

Aquí tienes los tres pasos del video, cada uno con una instrucción para copiar y pegar en Claude.

## Paso 1. Junta tus criterios y dos o tres trabajos que te quedaron bien

Antes de abrir Claude, reúne:

- Tus criterios: qué tiene que tener un buen resultado y qué nunca debe pasar.
- Dos o tres trabajos tuyos que te quedaron bien (un correo, una propuesta, un post, un informe…).

**Instrucción 1 (cópiala):**

```text
Quiero crear una skill para que hagas [TAREA] como la hago yo.
Te paso mis criterios y [2 o 3] trabajos que me quedaron bien.
Antes de escribir nada, hazme las preguntas que necesites sobre casos difíciles, formato de entrada y salida, y qué cuenta como éxito.
Después convierte mis respuestas, mis criterios y los ejemplos en instrucciones claras para un archivo SKILL.md, con un nombre corto y una descripción que diga cuándo usar la skill.

Mis criterios:
[pega aquí tus criterios]

Trabajos que me quedaron bien:
[pega aquí tus ejemplos]
```

## Paso 2. Define qué es un buen resultado y ponla a prueba con casos reales

No des la skill por buena porque «suena bien». Pruébala con casos de verdad.

**Instrucción 2 (cópiala):**

```text
Usa la skill [NOMBRE] con estos [3] casos reales y entrégame el resultado de cada uno.
Después revisa cada resultado contra esta definición de buen resultado y dime, caso por caso, qué cumple y qué no:

Un buen resultado es:
[escribe aquí 3 a 5 condiciones concretas]

Casos:
1. [caso real 1]
2. [caso real 2]
3. [caso real 3]
```

## Paso 3. Si una prueba sale mal, lleva la corrección al manual y vuelve a probar

Si corriges solo en el chat, la próxima vez el error vuelve. La corrección tiene que quedar escrita en la skill.

**Instrucción 3 (cópiala):**

```text
En el caso [N] el resultado salió mal: [explica qué estuvo mal y cómo debió ser].
No lo arregles solo en esta conversación. Actualiza el SKILL.md de la skill [NOMBRE] para que este error no se repita: muéstrame el cambio exacto que haces en las instrucciones.
Después vuelve a correr los mismos casos de prueba y dime si ahora todos cumplen.
```

Repite el paso 3 con cada prueba que falle. Así la skill mejora con cada prueba y las instrucciones quedan guardadas para la próxima vez que Claude la use.

## Dónde se guarda la skill

- En **Claude Code**, una skill es una carpeta con su `SKILL.md`:
  - Para todos tus proyectos: `~/.claude/skills/NOMBRE/SKILL.md` (en Windows: `C:\Users\TU_USUARIO\.claude\skills\NOMBRE\SKILL.md`).
  - Solo para un proyecto: `.claude/skills/NOMBRE/SKILL.md` dentro de la carpeta del proyecto.
- Anthropic publica una skill oficial que hace este proceso contigo, **skill-creator**: entrevista, borrador, pruebas y reescritura según lo que observas. Está en el repositorio público de skills de Anthropic (enlace abajo).

## Fuentes (consultadas el 30-nov-2026)

- Charla «Don't Build Agents, Build Skills Instead» (Barry Zhang y Mahesh Murag, Anthropic), video del organizador AI Engineer: https://www.youtube.com/watch?v=CEvIs9y1uog
- Skill oficial skill-creator de Anthropic: https://github.com/anthropics/skills/blob/main/skills/skill-creator/SKILL.md
- Buenas prácticas de skills (documentación oficial de Claude): https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices

Comentaste **ENTRENA** y por eso te llegó esta guía. Si te sirve, cuéntame qué skill vas a crear primero.

Agenda tu reel de regalo (15 min): https://calendly.com/brian-agentlead/done-with-you

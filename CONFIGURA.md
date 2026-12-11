# CONFIGURA — deja de adivinar qué instalar en Claude Code

Recurso del reel «Anthropic tiene un plugin oficial que revisa tu proyecto y te dice qué instalar» — Brian Anderson / CashFunnel, 11 de diciembre de 2026.

En el reel viste **Claude Code Setup**: un plugin oficial de Anthropic que lee tu proyecto y te dice qué hooks, skills, servidores MCP y subagentes te conviene usar. Aquí tienes cómo instalarlo, qué pedirle y cómo aplicar lo que te recomienda.

## Qué es

- **Nombre:** `claude-code-setup` (Claude Code Setup).
- **De quién es:** de Anthropic. Está en `claude-plugins-official`, el marketplace oficial donde Anthropic publica sus propios plugins.
- **Qué hace:** analiza tu código y te recomienda las 1 o 2 automatizaciones más útiles de cada tipo: servidores MCP, skills, hooks, subagentes y comandos.
- **Solo lee, no toca nada.** El plugin analiza tu proyecto y te da recomendaciones, pero no crea ni modifica archivos. Tú decides qué aplicar.

## Qué necesitas

1. **Claude Code instalado** (terminal, app de escritorio o extensión de VS Code).
2. **Un plan de pago para usarlo:** una suscripción de Claude (Pro, Max, Ultra, Team o Enterprise), una cuenta de Claude Console con créditos prepagados o acceso por un proveedor de nube compatible.
3. **Un proyecto abierto.** Mientras más código tenga, mejores recomendaciones.

## Instalarlo (un solo comando)

Abre Claude Code en la carpeta de tu proyecto (`claude`) y escribe:

```text
/plugin install claude-code-setup@claude-plugins-official
```

- El marketplace oficial ya viene agregado la primera vez que abres una sesión interactiva de Claude Code, así que no tienes que añadirlo.
- Si prefieres revisarlo antes, escribe `/plugin` y búscalo en la pestaña **Discover**. Ahí ves qué instala y eliges dónde activarlo (para ti en todos tus proyectos, para todo el equipo del repo o solo para ti en este repo).
- Si Claude Code te dice `Run /reload-plugins to apply`, ejecuta `/reload-plugins` o abre una sesión nueva.

## Pedirle que analice tu proyecto

Instalarlo no lo pone a analizar solo: **tienes que pedírselo**. Pega cualquiera de estos prompts en Claude Code:

**En español:**

```text
Analiza este proyecto y recomiéndame las automatizaciones de Claude Code que más me sirven: hooks, skills, servidores MCP y subagentes.
```

```text
Ayúdame a configurar Claude Code para este proyecto. ¿Qué debería instalar primero y por qué?
```

```text
¿Qué hooks me recomiendas para este proyecto? Dame de 3 a 5 opciones.
```

**En inglés** (los ejemplos del propio plugin):

```text
recommend automations for this project
```

```text
help me set up Claude Code
```

```text
what hooks should I use?
```

## Qué te recomienda

Primero revisa tu proyecto (lenguaje, framework, librerías y la configuración de Claude Code que ya tengas) y luego te entrega un informe con lo mejor de cada categoría:

| Tipo | Para qué sirve | Ejemplos que puede sugerir |
|---|---|---|
| **Hooks** | Acciones automáticas cuando Claude edita o usa una herramienta | Formatear y pasar el linter al editar, correr los tests relacionados, bloquear cambios en `.env` o en archivos lock |
| **Skills** | Experiencia empaquetada y tareas repetibles que llamas con `/nombre` | Generar tests, documentar tu API, crear migraciones, notas de versión |
| **Servidores MCP** | Conectar Claude con herramientas externas | context7 para documentación de librerías, Playwright para probar el frontend, tu base de datos, GitHub |
| **Subagentes** | Revisores especializados que trabajan en paralelo | Revisor de seguridad, revisor de código, analizador de rendimiento, revisor de accesibilidad |
| **Plugins y comandos** | Paquetes listos y atajos | `/test`, `/pr-review`, plugins de diseño frontend |

Si le pides un solo tipo («dame más opciones de MCP»), se enfoca en ese y te da de 3 a 5.

## Cómo aplicar las recomendaciones

El informe te dice dónde va cada cosa:

- **Hooks:** en `.claude/settings.json`.
- **Skills:** en `.claude/skills/[nombre]/SKILL.md`.
- **Subagentes:** en `.claude/agents/[nombre].md`.
- **Servidores MCP:** con el comando que te da el informe (por ejemplo, `claude mcp add ...`). Si trabajas en equipo, guarda `.mcp.json` en el repo para que todos tengan los mismos.

Lo más fácil: pídele a Claude que lo haga por ti, **uno por uno**:

```text
Implementa solo el primer hook que me recomendaste. Explícame qué hace antes de crearlo.
```

## 5 consejos prácticos

1. **Empieza por uno.** Aplica primero la recomendación que te ahorra más tiempo (casi siempre un hook de formato o de tests) y úsala unos días antes de agregar la siguiente.
2. **Los hooks de protección van primero.** Bloquear cambios en `.env` y archivos lock te evita sustos con claves y dependencias.
3. **Revisa antes de instalar.** Un plugin o servidor MCP puede ejecutar comandos en tu máquina. Instala solo lo que entiendas y de fuentes en las que confíes.
4. **Vuelve a pedirle el análisis** cuando tu proyecto cambie (nuevo framework, base de datos o equipo). Las recomendaciones dependen de lo que encuentre en tu código.
5. **Cuida el contexto.** Cada plugin, skill y MCP suma algo a lo que Claude carga. Si algo no lo usas, desactívalo en `/plugin`.

## Lo que no hace

No instala ni configura nada por sí solo: solo recomienda. Tampoco garantiza que cada sugerencia encaje con tu forma de trabajar; revisa cada una antes de aplicarla.

Guía educativa de Brian Anderson. No es un producto oficial de Anthropic ni está afiliada a Anthropic.

## Fuentes

- Plugin oficial (README, código y skill): https://github.com/anthropics/claude-plugins-official/tree/main/plugins/claude-code-setup
- Marketplace oficial de Anthropic: https://github.com/anthropics/claude-plugins-official
- Instalar y administrar plugins (docs de Claude Code): https://code.claude.com/docs/en/discover-plugins
- Requisitos de cuenta (quickstart de Claude Code): https://code.claude.com/docs/en/quickstart

---
Palabra clave: **CONFIGURA** · Brian Anderson

¿Quieres que mis agentes de IA trabajen para **tu** negocio? Escríbeme por DM **@briananderson.ai**.

Agenda tu reel de regalo (15 min): https://calendly.com/brian-agentlead/done-with-you

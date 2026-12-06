# HARNESS: Harness², el proyecto de Google Research que hace que tu agente de IA se mejore solo

Recurso del video «Haz que tu agente de IA se mejore solo». Brian Anderson / CashFunnel, diciembre de 2026.

**Harness²** («Harness al cuadrado») es un proyecto de código abierto publicado por Google Research en GitHub
(`google-research/harness2`, licencia Apache 2.0). El modelo de IA no cambia: lo que mejora es todo lo que lo
rodea (lo que en inglés llaman *harness*): las instrucciones, la memoria, las herramientas, las skills…

## Cómo funciona, en 3 ideas

1. **Le das una tarea.** El agente la hace una primera vez con su configuración base.
2. **Prueba varias configuraciones.** Propone cambios, los prueba sobre la misma tarea y combina lo que mejor
   funcionó (el ciclo que ellos llaman *Propose–Probe–Compose*).
3. **Guarda las lecciones para la próxima.** Después de cada tarea conserva la configuración ganadora y las
   lecciones aprendidas, y las usa para mejorar más rápido en la siguiente.

Puede ajustar 8 piezas alrededor del modelo: instrucciones del sistema (*system prompt*), reglas de seguridad
(*guardrails*), memoria, guía de herramientas, subagentes, skills, scripts y plugins.

## Qué resultados reportan

Según el README del proyecto, en tres pruebas profesionales un solo paso de Harness² mejora a GLM-5 y a
Gemini 3.5 Flash, sin reentrenarlos: hasta **+11,5 puntos en WorkBuddy-Bench**, **+4,5 puntos en JobBench** y
**+11,8 puntos porcentuales en la tasa de aprobación parcial de LAB**. Con más rondas por tarea, mejora más.

## Qué necesitas para probarlo

- **Gratis, pero el modelo lo pones tú.** El código es libre (Apache 2.0); las corridas con modelos reales
  consumen la API del modelo que configures, y eso sí cuesta.
- Funciona con dos «ejecutores» de agentes: **OpenCode** (el de serie) y **Codex**.
- El README pide **Linux, Python 3.12 y uv**. Para las pruebas con modelos, además Node.js 20+ y Google Cloud CLI.

**Prueba sin gastar nada (demo local, sin claves de modelo):**

```bash
git clone https://github.com/google-research/harness2.git
cd harness2
uv venv --python 3.12 .venv
source .venv/bin/activate
uv pip install -e '.[render]'
harness2-demo --output runs/demo --k 2
```

Cuando quieras usarlo con un modelo real, sigue la guía de configuración del repo (enlace abajo). Empieza con una
sola tarea: cada corrida con modelo cobra API.

**Instrucción para tu agente (cópiala):**

```text
Lee el README de https://github.com/google-research/harness2 y su guía docs/SETUP.md.
Explícame en 5 pasos, para Linux, cómo correr la demo local (harness2-demo) y luego una sola tarea de prueba con mi modelo.
Antes de ejecutar algo que gaste API, dime qué comando es y cuánto podría costar.
```

## Ojo

- El propio repo aclara que **no es un producto oficial con soporte de Google**: es un proyecto de investigación.
- Los agentes corren con acceso a internet y Codex corre sin sandbox: úsalo en una máquina o carpeta de pruebas,
  no con tus archivos importantes.

## Fuentes (consultadas el 1-dic-2026)

- Repositorio y README: https://github.com/google-research/harness2
- Sitio del proyecto: https://harness2.github.io/
- Artículo (arXiv 2610.14224): https://arxiv.org/abs/2610.14224
- Guía de configuración: https://github.com/google-research/harness2/blob/main/docs/SETUP.md

Comentaste **HARNESS** y por eso te llegó esta guía. Si lo pruebas, cuéntame en qué tarea lo usaste.

Agenda tu reel de regalo (15 min): https://calendly.com/brian-agentlead/done-with-you

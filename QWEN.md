# Qwen 4 en tu computadora con Ollama y Claude Code

Qwen4-35B-A3B es un modelo de Alibaba con licencia Apache 2.0. Puedes descargarlo y ejecutarlo localmente con Ollama. El modelo y Ollama son gratuitos; tu equipo, electricidad y cualquier servicio adicional tienen sus propios costos.

## Antes de empezar

- Instala [Ollama](https://ollama.com/download). Necesitas internet para la instalación y la descarga inicial.
- La variante `qwen4:latest` figura en Ollama con un tamaño de **36–37 GB**. Deja espacio adicional para el sistema y el trabajo.
- El video de referencia menciona una Mac con 32 GB de memoria o una PC con GPU de 16 GB. **Esto no garantiza que la variante predeterminada funcione en esos equipos**: el archivo por sí solo puede superar la memoria disponible. El funcionamiento y la velocidad dependen de la memoria, el equipo, la cuantización y el contexto. Consulta las variantes y requisitos antes de descargar.
- Para el último paso necesitas [Claude Code](https://code.claude.com/docs/en/setup) instalado. Sus condiciones y funciones dependen de Anthropic y de tu configuración.

## 1. Instala Ollama

Descarga el instalador para Mac o Windows desde [ollama.com/download](https://ollama.com/download). En Linux, sigue las instrucciones de esa página. Comprueba la instalación en la terminal:

```bash
ollama --version
```

## 2. Descarga y prueba Qwen 4

```bash
ollama run qwen4
```

La primera ejecución descarga el modelo. Después puedes conversar con él en la terminal; escribe `/bye` para salir. Una vez descargado, la inferencia local no requiere internet, aunque herramientas externas y otras funciones pueden requerir conexión.

## 3. Conecta Claude Code

```bash
ollama launch claude --model qwen4
```

El comando conecta Claude Code al modelo local mediante Ollama. Para repositorios grandes, Ollama recomienda una ventana de contexto de 64k o más; esto también aumenta las necesidades de memoria. Revisa la [documentación de la integración](https://docs.ollama.com/integrations/claude-code) para configurar el contexto.

## Límites

- Los resultados pueden contener errores: revisa el código, las respuestas y las acciones antes de utilizarlos.
- Las comparaciones con Opus que circulan son pruebas de terceros, no oficiales; no garantizan que Qwen iguale a modelos de pago.
- Ejecutar el modelo localmente evita pagar a un proveedor por su inferencia, pero no elimina los costos del equipo ni los posibles costos de servicios externos. Esta guía no configura automatizaciones completas para un negocio.

## Fuentes

- [Modelo Qwen4-35B-A3B y licencia](https://huggingface.co/Qwen/Qwen4-35B-A3B)
- [Qwen 4 en Ollama: variantes, tamaño y comandos](https://ollama.com/library/qwen4)
- [Ollama: integración con Claude Code](https://docs.ollama.com/integrations/claude-code)
- [Video de referencia de Jad M.H](https://youtu.be/wKoZHy0MJMM)

Agenda tu reel de regalo (15 min): https://calendly.com/brian-agentlead/done-with-you

# VERTICAL: de un video largo a clips verticales con ClipsAI

Recurso del video «De un video largo a clips verticales» — Brian Anderson / CashFunnel, 4 de diciembre de 2026.

**ClipsAI** es una biblioteca de Python de código abierto (licencia MIT) que lee la transcripción de un video hablado, propone los clips y los reencuadra de horizontal (16:9) a vertical (9:16) siguiendo a quien habla.

Repo oficial: https://github.com/ClipsAI/clipsai

## Instalación

Usa un entorno virtual de Python. Luego:

```bash
pip install clipsai
pip install whisperx@git+https://github.com/m-bain/whisperx.git
```

Además necesitas **libmagic** y **FFmpeg** instalados en tu sistema (instrucciones en el README).

## Cómo se usa

1. `Transcriber` saca la transcripción del video.
2. `ClipFinder` propone los momentos para cortar. Revisa dónde empieza y termina cada uno.
3. `resize(..., aspect_ratio=(9, 16))` reencuadra a vertical siguiendo a quien habla. Pide un token de Hugging Face para Pyannote (gratis); no lo compartas.

## Límites

- Está pensado para video **hablado** (podcast, entrevista, clase). No garantiza clips virales.
- Te devuelve tiempos y recortes, no el MP4 final listo: exporta tú y revisa encuadre, subtítulos y audio.
- El último cambio del repo es de enero de 2024: puede haber dependencias que hoy den guerra.

Si quieres aprender a hacer reels con IA paso a paso, la comunidad «Contenido en Sistema» en Skool es gratis: https://www.skool.com/primer-empleado-ia-6500

---
Palabra clave: **VERTICAL** · Brian Anderson

Agenda tu reel de regalo (15 min): https://calendly.com/brian-agentlead/done-with-you

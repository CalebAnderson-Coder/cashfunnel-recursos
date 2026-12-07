# CARPETA: rehaz la edición de un reel tuyo con un agente de IA, sin tocar el guion ni la voz

Recurso del video «Rehice mi reel con un agente de IA: cómo pasó de 969 a 8.920 vistas (y qué NO mejoró)» — Brian Anderson / CashFunnel, 12 de diciembre de 2026.

Comentaste **CARPETA**: esta guía es gratis y completa el método. La carpeta de pago (opcional) está al final.

Es un método de seis pasos: tomas un reel que ya publicaste (buen guion, pero la gente se sale al principio), **congelas** el guion, la voz y el llamado a la acción, le das **solo la edición** a un agente de IA con un brief claro, lo revisas con una lista de control y lo mides contra el original. Esta guía completa ese método por sí sola.

## El caso real (para que sepas qué esperar)

Reel PARED, Instagram @briananderson.ai. Mismo guion, misma voz, mismo texto de publicación y misma duración (37 s). Solo cambió la edición. Datos de Zernio leídos el 6 de diciembre de 2026 a las 19:04 (hora de Caracas):

| | Original (1-dic) | Nueva edición (6-dic) |
|---|---|---|
| Vistas | 969 | 8.920 |
| Alcance | 804 | 7.232 |
| Guardados | 40 (41,3 por 1.000 vistas) | 386 (43,3 por 1.000 vistas) |
| Comentarios | 20 | 144 |
| Saltos del reel | 62,4 % | 43,3 % |
| Tiempo medio de visualización | 9,2 s | 10,5 s |
| Edad al medir | unos 5 días | unas 7 horas |

Fíjate en lo que **no** cambió: los guardados por cada mil vistas quedaron casi iguales. La edición no hizo el contenido más útil; cambió cuánta gente lo vio y cuánta se quedó. Y es **un solo reel**: no sé qué parte del salto fue la edición y cuál el momento o el algoritmo. No te prometo vistas.

## Antes de empezar

- Un reel tuyo ya publicado y sus fuentes: guion, audio de la voz, tomas o capturas.
- Un agente de IA de pago que use skills (Claude Code, Codex). Las skills son archivos `SKILL.md` con instrucciones: https://code.claude.com/docs/en/skills
- Node.js y ffmpeg. Blender es opcional (solo si quieres planos 3D).
- Para el movimiento yo usé **Remotion** (https://www.remotion.dev/docs). Tiene su propia licencia: revisa si tu uso comercial requiere una (https://www.remotion.dev/license).
- Tiempo: en mi caso, una ronda de corrección tomó unas 2 h 40 min con render en CPU. Empieza con un reel corto.

## Paso 1. Elige bien el reel

Mi regla: al menos **35 guardados por cada mil vistas** y **55 % o más de saltos**. Mucho guardado y mucha gente que se va quiere decir que el contenido sirve, pero la edición no retiene. El PARED original tenía 41,3 por mil y 62,4 %: cumplía las dos.

Si tu reel no tiene guardados, el problema probablemente no es la edición.

## Paso 2. Congela lo que no se toca

Copia a una carpeta nueva y márcalos como solo lectura:

- el guion y el texto de la publicación;
- el audio de la voz (el mismo archivo: no grabes ni generes una voz nueva);
- el llamado a la acción y la palabra clave;
- la duración (± 1 s).

Trabaja siempre sobre una copia. Nunca edites el reel ya publicado.

## Paso 3. Escribe el brief (plantilla)

Un agente no adivina lo que quieres. Copia esto, llénalo y pégaselo:

```text
BRIEF — [NOMBRE-DEL-REEL]-v2
Qué: remake de la edición de [ruta del reel original]. Formato [9:16, 1080x1920, 30 fps].

Igual que el original (no tocar):
- Guion: [ruta]. Voz: [ruta del audio]. Llamado a la acción: [texto]. Duración: [x s ± 1 s].

Estilo:
- [paleta: p. ej. negro con un color de marca]. [2-3 técnicas: gancho en 3D, animaciones a pantalla completa, captions palabra por palabra].
- Referencia de nivel: [ruta de un reel tuyo que ya aprobaste].

Reglas:
- Solo se muestran cifras que se dicen en la voz. Cualquier otro número queda prohibido.
- Solo capturas reales que yo te dé. No inventes interfaces, textos ni logos.
- Antes de renderizar: storyboard toma por toma. Después: UN cuadro de prueba de cada técnica nueva.

Restricciones:
- No publiques nada, no gastes dinero, no toques el reel original. Trabaja en [carpeta nueva].

Entrega: el video final, el storyboard, las fuentes editables y un informe de los controles.
```

## Paso 4. Storyboard, cuadro de prueba y una skill mínima

1. Pídele un storyboard con una fila por toma: la frase que se dice, qué se ve, el texto en pantalla y el sonido.
2. Antes del render completo, pídele **un cuadro de prueba de cada técnica nueva**. En Remotion, un solo cuadro se saca así (cambia `MiReel` por el id de tu composición):

```bash
npx remotion still src/index.ts MiReel out/prueba.png --frame=120
```

3. Crea una skill con tus reglas, para que cada corrección quede guardada y no la repitas. En tu proyecto: `.claude/skills/reglas-de-edicion/SKILL.md`

```markdown
---
name: reglas-de-edicion
description: Reglas que debe cumplir cualquier reel que edites para mí.
---
- El título del gancho está en pantalla desde el cuadro 0.
- Cada cifra en pantalla es una cifra que se dice en la voz en ese momento.
- El texto rojo nunca va encima de elementos rojos.
- Una figura 3D ocupa bastante más del 15 % del alto del cuadro.
- Dos escenas oscuras seguidas no cuentan como un corte: alterna el fondo.
- No uses logos ni interfaces que no estén en las capturas que te di.
```

4. Cada vez que el resultado no te guste, di qué falla y pídele que **agregue la regla** a la skill.

Render completo (cuando el cuadro de prueba esté aprobado):

```bash
npx remotion render src/index.ts MiReel out/mi_reel.mp4
```

## Paso 5. Lista de control antes de publicar

- [ ] El audio es el mismo archivo y la duración es la del original (± 1 s).
- [ ] Cada número en pantalla se dice en la voz. Ninguno inventado.
- [ ] El título está en pantalla desde el cuadro 0 y se entiende sin sonido.
- [ ] Hay cortes: mi mínimo es un corte duro cada ~2,4 s (0,42 por segundo).
- [ ] Sin cuadros repetidos o saltados ni saltos bruscos (míralo cuadro a cuadro en 3 puntos del video).
- [ ] Captions fuera de la boca, de los logos y del contenido de la escena.
- [ ] Volumen cerca de −14 LUFS. Para medirlo:

```bash
ffmpeg -i mi_reel.mp4 -af ebur128=peak=true -f null -
```

- [ ] Mira el video final completo, con sonido, antes de publicar.

## Paso 6. Publica y mide con el mismo reel

- Publica la nueva edición como un video nuevo. No re-subas el original donde ya está.
- Compara **a la misma edad**: 24 horas con 24 horas, 7 días con 7 días.
- Anota, para los dos: vistas, alcance, guardados por 1.000 vistas, saltos, tiempo medio de visualización, compartidos y comentarios.
- Si solo cambian las vistas y no los guardados por mil, es lo mismo que me pasó: la edición cambió el alcance y la retención, no la utilidad.
- Repite con otros reels antes de concluir nada. Uno solo no prueba nada.

## Qué no hace la versión gratis

Esta guía te da el método, el brief, una skill de arranque y la lista de control. **No trae** mis skills ni mis plantillas ya armadas, ni edita el reel por ti.

- Si quieres el material empaquetado (skills, recursos y plantillas para que una agencia edite mejor): hay una carpeta de pago de **USD 27**, un solo pago. Pagas por PayPal o Binance y la recibes por WhatsApp: https://contenido-en-sistema.pages.dev/
- Es un recurso para agencias y equipos de edición; no prometemos vistas ni ventas.
- Si prefieres que lo hagamos por ti, eso es otro servicio: agenda abajo tu reel de regalo.

## Límites

- Es un solo reel y una sola medición: no es una prueba controlada.
- Necesitas un agente de IA de pago; el costo de tu plan va aparte.
- Remotion, Blender y ffmpeg tienen cada uno su propia licencia: revísalas antes de usarlas en trabajo comercial.
- El 3D en Blender puede tardar horas de render en una computadora sin GPU.
- No copies material de otras personas (clips, música, interfaces): usa solo lo tuyo o lo que tengas licencia para usar.
- Los comandos son de la documentación de cada herramienta; revisa la versión actual antes de usarlos.

## Relacionado

- `EDITAR`: el Herk Edit Kit, otra ruta para que un agente edite tus videos y guarde tus notas en skills.
- `EDIT`: un primer corte de un video hablado con ffmpeg y faster-whisper.

Si quieres aprender a hacer reels con IA paso a paso, la comunidad «Contenido en Sistema» en Skool es gratis: https://www.skool.com/primer-empleado-ia-6500

---
Palabra clave: **CARPETA** · Brian Anderson

Agenda tu reel de regalo (15 min): https://calendly.com/brian-agentlead/done-with-you

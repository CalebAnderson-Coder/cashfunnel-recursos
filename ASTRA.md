# ASTRA — GPT-6.3 Astra vs Fable 5.2 vs Opus 5.5: cuál usar en tu negocio

Recurso del video de YouTube sobre GPT-6.3 Astra — Brian Anderson / CashFunnel, diciembre de 2026.

En el video viste las 5 cosas que tienes que saber de **GPT-6.3 Astra**, el modelo nuevo de OpenAI (lanzado el 11 de diciembre de 2026). Aquí tienes lo práctico: cuándo usar Astra y cuándo quedarte con Claude (Fable 5.2 u Opus 5.5), cómo activarlo, qué cuesta, los prompts para las 3 pruebas de hoy y las fuentes.

Todos los datos salen de las páginas oficiales de OpenAI y Anthropic y de las pruebas que publicó Every (enlaces al final), consultadas el 12-dic-2026. Si algo cambia, mandan las páginas oficiales.

## El veredicto en 30 segundos

- **Astra:** escribe claro y directo, programa muy bien y es barato **por tarea**. Y es el único de los tres que **ve y escucha** audio y video directamente.
- **Su punto débil:** el diseño le sale genérico, el modo persistente necesita supervisión y en presentaciones queda por debajo de Opus 5.5.
- **Fable 5.2:** el que dejas trabajando solo en tareas largas y difíciles.
- **Opus 5.5:** el modelo de todo el día para programar y trabajo de oficina, a la mitad del precio por token de Astra o Fable.

## Cuándo usar cuál

| Si necesitas... | Usa | Por qué |
|---|---|---|
| Analizar llamadas, reels, demos o audio | **Astra** | Procesa el sonido y el video directamente. Fable y Opus reciben texto e imágenes, no audio ni video (según sus fichas oficiales). |
| Correos de venta, respuestas a clientes, guiones cortos | **Astra** | Prosa limpia, habla de «tú» y «yo», sin palabras rebuscadas (Every). |
| Editar o limpiar un texto que ya tienes | **Astra** | Every lo usa como «segundo par de ojos» cuando otros modelos no lo dejaron fino. |
| Textos largos, con contexto, que piensen contigo | **Claude** | Astra es tan concisa que a veces se queda corta (Every). |
| Arreglar código, automatizaciones, landing pages funcionales | **Astra** | Mejor en la prueba de código de Every y el más barato por tarea en Terminal-Bench 4.1 (OpenAI). |
| Una web o una marca que se vea distinta | **Claude** o Astra muy guiada | Every vio landing pages con la misma estructura y pósters siempre en rojo, blanco y negro. |
| Presentaciones para clientes | **Opus 5.5** | En la prueba de Every, la de Astra «no es tan buena»: no hace grande lo importante y el texto pierde sentido sin contexto. |
| Tareas largas que dejas corriendo solas | **Fable 5.2** | Anthropic lo hace para sesiones de agente de horas, investigación profunda y entregar documentos terminados. Every lo deja trabajando de noche. |
| Mundos 3D y animación | Prueba **Astra** y revisa | Every dice que en modelado 3D y animación es el mejor, pero que por defecto «pinta» imágenes sobre objetos simples y se ve más detallado de lo que es. |

## Los números que sí tienen fuente

**Código** (Terminal-Bench 4.1, programación con agentes, tabla de OpenAI):

| Modelo | Resultado | Costo por tarea |
|---|---|---|
| GPT-6.3 Astra | 67,3 % | 4,40 USD |
| Claude Opus 5.5 | 65,8 % | 14,30 USD |
| Claude Fable 5.2 | 65,8 % | 49,98 USD |
| Gemini 4 Neon | 61,2 % | 5,82 USD |

Son cifras que publica OpenAI, no una prueba independiente.

**Prueba de Every** (arreglar desde cero un código roto, razonamiento extra alto): GPT-6.2 sacó **72 %**, GPT-6.3 **90 %** y Fable 5.2 **83 %**.

**Webs:** en 855 pedidos de páginas web, los revisores prefirieron las de la 6.3 sobre las de la 6.2 en casi 4 de cada 5 comparaciones (OpenAI).

**Ojo con la velocidad:** en otra prueba de Every, Astra abrió **26 pull requests en unos 20 minutos** y 21 se podían integrar, pero abrió tareas que no estaban listas. Quedó cerca del fondo en calidad. Rápido, sí. Cuidadoso, no.

## Lo que cuesta

**En ChatGPT:** está en Plus, Pro, Business, Edu y Enterprise. En Plus, Pro y Business tienes **3 veces más uso** que con la 6.2, sin pagar más (OpenAI).

**En la API** (precio por millón de tokens, fichas oficiales):

| Modelo | Entrada | Salida |
|---|---|---|
| GPT-6.3 Astra (`gpt-6.3-astra`) | 8 USD | 40 USD |
| Claude Fable 5.2 (`claude-fable-5-2`) | 8 USD | 40 USD |
| Claude Opus 5.5 (`claude-opus-5-5`) | 4 USD | 20 USD |

- La entrada en caché de Astra cuesta 0,40 USD por millón.
- Por token, Astra cuesta **el doble que Opus**. Pero según OpenAI sale más barato **por tarea completa** en varias pruebas, y un ingeniero de Datadog dice que usa casi la mitad de los tokens que modelos comparables.
- **Conclusión práctica:** no compares precio por token. Corre tu tarea real en los dos y mira cuánto te costó terminarla.

## Cómo activarlo

- **ChatGPT (app de escritorio):** elige **GPT-6.3 Astra** debajo de la caja de mensaje. Si ves el control de potencia, abre **Avanzado**.
- **Codex:** el selector de modelo de la app, o `/model` en la CLI.
- **API:** modelo `gpt-6.3-astra` en la Responses API.
- **Audio y video:** arrastra la grabación al chat y pregúntale. Así de simple.

## Modo persistente: úsalo con correa

Le das una meta y trabaja solo durante horas: prueba, se equivoca y corrige sin esperar otro prompt.

- **En Codex:** elige GPT-6.3 Astra en la app de escritorio de ChatGPT y toca el botón **∞** junto al control de razonamiento.
- **En la API:** está en beta y le da hasta **24 horas** por pedido.
- **Consume muchos más tokens.** OpenAI lo dice en su propia guía.

Lo que nadie te cuenta: en la prueba de código de Every, **con el modo persistente le fue peor**. Se pasó de tiempo, construyó de más y complicó la solución. A Every le funcionó mejor cuando le decían exactamente qué mejorar.

Regla: **meta medible + límite de tiempo + tú revisas el resultado.** Nada de «mejóralo todo» y nunca suelto 24 horas en el sistema de un cliente.

## La prueba de hoy (3 prompts para copiar)

Son las 3 pruebas del video. Si no te ahorran tiempo, no te cambies. Si te lo ahorran, ya sabes dónde poner la plata.

**1. Una llamada de venta** (grabada con permiso del cliente). Súbela a ChatGPT con Astra:

```text
Escucha esta llamada de venta completa. Dame una tabla con marca de tiempo de:
1) cada vez que el vendedor interrumpe al cliente,
2) cada silencio de más de 3 segundos,
3) cada cambio de tono del cliente (interés, duda, molestia).
Después dime en qué minuto se enfrió la venta y qué debió decir el vendedor en ese momento.
```

**2. Tu último video o demo.** Súbelo y pega:

```text
Mira y escucha este video completo. Dime en qué segundos lo que se dice NO coincide con lo que se ve en pantalla.
Para cada caso: segundo exacto, qué se dice, qué se ve y cómo lo arreglarías.
Al final, dime en qué segundo se pierde la atención y por qué.
```

**3. Si programas: modo persistente con meta y límite** (Codex, botón ∞):

```text
Meta: que todos los tests de /tests pasen sin cambiar el comportamiento de la API pública.
Límite: 2 horas. No agregues dependencias nuevas ni toques archivos fuera de /src.
Antes de cada cambio grande, escribe en PROGRESO.md qué vas a probar y por qué.
Si en 30 minutos no avanzas, para y explícame dónde estás trabado.
```

## Ideas de negocio con «ve y escucha»

Ejemplos que da OpenAI, aplicados a tu negocio:

- **Llamadas de venta y soporte:** encontrar cuándo un agente (humano o de voz) interrumpe al cliente o dónde se cae la venta.
- **Control de calidad de contenido:** revisar que la narración de una demo coincida con cada paso, sin ver cada video a mano.
- **Agentes de voz:** el CTO de LiveKit dice que casi todas las evaluaciones todavía se basan en la transcripción y se pierden las interrupciones, los silencios largos y el tono equivocado. Astra lo evalúa desde el audio.
- **Música y audio:** en Every, Kieran Classen usó Astra para crear una herramienta que convierte un riff de piano en una orquestación completa, capa por capa.

## Prompt para que la web no salga genérica

Si vas a usar Astra para diseño, empújalo. Ejemplo:

```text
Diseña la landing de [negocio] para [cliente ideal].
Prohibido: hero centrado con titular + botón, tres tarjetas de beneficios, degradados morados, paleta rojo/blanco/negro.
Estilo de referencia: [describe 2 marcas o pega 2 capturas].
Dame 3 direcciones visuales distintas (tipografía, color, estructura) antes de escribir código, y espera a que yo elija una.
```

## Lo que este video no prueba

- Las cifras de Terminal-Bench y de costo por tarea las publica OpenAI. Las pruebas de Every son de su equipo, con acceso anticipado y tokens gratis de los laboratorios (ellos mismos lo aclaran).
- Brian no tuvo acceso anticipado. Prueba con tus propias tareas antes de cambiar de herramienta.

Guía educativa de Brian Anderson. No es un producto oficial de OpenAI, Anthropic ni Every, ni está afiliada a ellos.

## Fuentes

- Anuncio oficial de OpenAI, «Introducing GPT-6.3 Astra»: https://openai.com/index/introducing-gpt-6-3-astra/
- Novedades de ChatGPT (cómo activarlo, modo persistente): https://learn.chatgpt.com/docs/whats-new/gpt-63-astra
- Guía de persistent reasoning (API): https://developers.openai.com/api/docs/guides/persistent-reasoning
- Precios de la API de OpenAI: https://developers.openai.com/api/docs/pricing
- Ficha de Claude Fable 5.2: https://platform.claude.com/docs/en/models/fable-5-2/overview
- Ficha de Claude Opus 5.5: https://platform.claude.com/docs/en/models/opus-5-5/overview
- Every, «Vibe Check: GPT-6.3 Astra Is Good. That’s Still Not Enough.» (artículo): https://every.to/vibe-check/gpt-6-3
- Every, video del vibe check: https://www.youtube.com/watch?v=mwM_jdO-3jc

---
Palabra clave: **ASTRA** · Brian Anderson

¿Quieres que mis agentes de IA trabajen para **tu** negocio? Escríbeme por DM **@briananderson.ai**.

Agenda tu reel de regalo (15 min): https://calendly.com/brian-agentlead/done-with-you

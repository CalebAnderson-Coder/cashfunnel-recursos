# NANO — 5 prompts para probar Nano Banana 3 (lo nuevo de Google para editar imágenes)
Verificado el 8-dic-2026 en los anuncios oficiales de Google. Nano Banana 3 es el nuevo modelo de imágenes de Google: entiende cada parte de una imagen y te deja editar una pieza sin rehacer todo lo demás.

## Dónde probarlo
- **Google Flow** (web y móvil, donde Flow esté disponible): el Editor de imágenes y las herramientas nuevas son solo web; las funciones más avanzadas son para suscriptores de Google AI Pro y Ultra.
- **API** (Gemini for business): modelo `gemini-nano-banana-3`. Tiene costo por uso; revisa los precios oficiales antes.
- **Integraciones**: Google dice que se está activando en Adobe, Figma Weave, Comfy y Unreal Engine. La disponibilidad cambia según el país y el producto.

## Lo nuevo, en simple
- **Capas**: separa una imagen plana en capas (fondo, objetos, texto) y rellena lo que estaba oculto detrás de cada pieza.
- **Edición precisa**: mueves un objeto y la luz se ajusta; cambias un color con su código hex; cambias la fuente o el titular sin romper el diseño.
- **SVG por capas** (en la API): un archivo con capas de imagen y texto vivo que puedes reescribir sin volver a llamar al modelo.
- **Fondos transparentes** y personajes consistentes de una imagen a otra.
- **Resolución**: genera en 1K y 2K de forma nativa y puede escalar a 4K u 8K (el 8K es escalado, no generación nativa).

## Los 5 prompts (cópialos y cambia lo que está entre corchetes)
1. **Separar en capas**
   > Separa esta imagen en capas: fondo, [producto] y texto. Rellena lo que queda oculto detrás de cada pieza.
2. **Mover un objeto sin rehacer la foto**
   > Mueve [la lámpara] al lado [izquierdo] de la mesa. Mantén todo lo demás igual y ajusta la luz y la sombra a la nueva posición.
3. **Cambiar un color exacto**
   > Cambia el color de [la lata] a #C8102E. No toques el fondo, la luz ni el texto.
4. **Editar el texto sin romper el diseño**
   > Cambia el titular «[texto actual]» por «[texto nuevo]», en la fuente [nombre de la fuente]. Mantén el tamaño, la posición y el resto del diseño.
5. **Logo o pieza lista para usar**
   > Crea [mi logo / un sticker de mi marca] sobre fondo transparente. (En la API, pide la salida en SVG para tener capas y texto editable.)

Consejo: haz los cambios de a uno («ahora cambia solo…»). Así la imagen se mantiene consistente entre pasos.

## Qué no hace
No es gratis en todos lados: Flow avanzado pide plan Pro/Ultra y la API cobra por uso. Algunas funciones (como el SVG por capas) varían según el producto. Todas las imágenes llevan marca de agua invisible SynthID y credenciales C2PA.

## Fuentes
Consultadas el 8-dic-2026, America/Caracas:
- https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/
- https://cloud.google.com/blog/products/ai-machine-learning/announcing-nano-banana-3
- https://cloud.google.com/blog/topics/developers-practitioners/devs-guide-to-nano-banana-3
- https://blog.google/innovation-and-ai/models-and-research/google-labs/google-flow-nano-banana-3/

Guía educativa de Brian Anderson. No es un producto de Google, ni una promesa de resultados.

---
Palabra clave: **NANO** · Brian Anderson

Agenda tu reel de regalo (15 min): https://calendly.com/brian-agentlead/done-with-you

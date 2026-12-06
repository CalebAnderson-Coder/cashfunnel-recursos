# HUELLA: borra tu huella digital gratis con tu agente de IA

*Remove Your Data* es un proyecto gratuito y de código abierto (licencia Apache-2.0) creado por Nick Newsom: [github.com/k7cfo/remove-your-data](https://github.com/k7cfo/remove-your-data). Le pegas el link a tu agente (Claude Code, Codex, Cursor o ChatGPT) y te guía para pedir que te borren de las páginas que venden datos personales (sitios de «búsqueda de personas» y data brokers). Según su README, puedes incluir hasta 12 familiares o amigos sin costo.

## Cómo empezar

Pega este link en tu agente y dile: «Quiero borrar mis datos de las páginas de búsqueda de personas».

```text
https://github.com/k7cfo/remove-your-data
```

## Qué hace (según el repositorio oficial)

1. Te hace una pregunta a la vez para saber a quién buscar.
2. Busca en qué páginas apareces y llena los formularios de baja con los datos mínimos que ya muestra cada página.
3. Si aplica a tu país, redacta solicitudes legales y lleva el plazo de cada empresa: California DROP, paquetes de leyes de 20 estados de EE. UU., GDPR (UE y Reino Unido), PIPEDA (Canadá) y APPs (Australia).
4. Cuando hace falta un clic tuyo (captcha, verificación de identidad o un correo de confirmación), te explica paso a paso.
5. Revisa después si de verdad te borraron y vigila si vuelven a publicarte.

Guarda tus datos en tu propia computadora (una base SQLite local), no en un servidor del proyecto.

## Prompt para tu agente

```text
Quiero borrar mis datos personales de las páginas que venden datos (sitios de búsqueda de personas).
Usa este proyecto: https://github.com/k7cfo/remove-your-data
1. Lee el README y dime qué vas a hacer y qué datos míos necesitas, antes de empezar.
2. Hazme las preguntas que necesites para saber a quién buscar. Guarda mis datos solo en mi computadora.
3. Busca en qué páginas aparezco y muéstrame la lista antes de enviar nada.
4. Llena los formularios de baja y, si aplica a mi país, redacta las solicitudes legales. Pídeme confirmación antes de enviar cada una.
5. Anota el plazo de cada empresa y recuérdame cuándo revisar.
6. Cuando venza el plazo, revisa si me borraron; si no, prepara la queja para que yo la revise.
```

## Límites

- Úsalo solo con tus datos o los de familiares que te den permiso.
- No es asesoría legal: revisa tú cada solicitud antes de enviarla.
- La mayoría de estas páginas y leyes son de EE. UU., Europa, Reino Unido, Canadá y Australia; en otros países el alcance puede ser menor.
- Borrarte no es instantáneo: cada empresa tiene su plazo y algunas vuelven a publicar los datos, así que conviene repetir la revisión.
- El uso de tu agente o modelo puede tener costos propios. Esta guía aún no se ha probado de punta a punta en Windows y macOS.

Agenda tu reel de regalo (15 min): https://calendly.com/brian-agentlead/done-with-you

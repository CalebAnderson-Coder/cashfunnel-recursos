# NAVEGADOR: Agent Browser para tu agente

Agent Browser es una herramienta gratuita y de código abierto de [Vercel Labs](https://github.com/vercel-labs/agent-browser) que permite a un agente controlar un navegador. Puede leer los elementos interactivos de una página y actuar usando sus referencias.

## Instalación

Necesitas Node.js y npm. El repositorio oficial identifica el paquete como `agent-browser` e indica estos dos pasos:

```bash
npm install -g agent-browser
agent-browser install
```

El segundo comando descarga Chrome for Testing. Consulta las [instrucciones oficiales](https://github.com/vercel-labs/agent-browser#install) para alternativas y requisitos actualizados. Pide a tu agente que te explique cada paso antes de instalar.

## Cómo funciona

El agente abre una página y obtiene una lista de elementos con referencias como `@e1`; luego puede interactuar con ellos. Si la página cambia, debe obtener una nueva lista. Un clic puede fallar si el elemento está oculto, deshabilitado o tapado. Puede operar en segundo plano; también dispone de opciones para observar la sesión y conectarse a un navegador existente.

## Prompt para tu agente

```text
Quiero usar Agent Browser de Vercel Labs para una tarea de navegador.
1. Revisa el repositorio oficial y dime los requisitos y los comandos adecuados para mi sistema. No instales nada sin mi OK.
2. Explícame las opciones disponibles para observar la sesión y ayúdame a configurarlas si lo autorizo.
3. Antes de usar cualquiera de mis sesiones o cuentas, pídeme permiso para cada una.
4. Ayúdame con esta tarea: [describe aquí la tarea].
5. Si un botón está tapado o no encuentras un campo, detente y avísame; no adivines.
6. No envíes formularios, compres ni publiques sin mi confirmación.
```

## Límites

El agente puede equivocarse; revisa sus acciones y confirma cualquier envío, compra o publicación. El uso de tu agente o modelo puede tener costos propios. La instalación, observación y una tarea completa aún no se han probado de punta a punta en Windows y macOS para esta guía.

Agenda tu reel de regalo (15 min): https://calendly.com/brian-agentlead/done-with-you

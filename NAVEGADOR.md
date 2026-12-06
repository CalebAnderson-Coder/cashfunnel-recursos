# NAVEGADOR: Agent Browser para tu agente

Agent Browser es una herramienta gratuita y de c?digo abierto de [Vercel Labs](https://github.com/vercel-labs/agent-browser) que permite a un agente controlar un navegador. Puede leer los elementos interactivos de una p?gina y actuar usando sus referencias.

## Instalaci?n

Necesitas Node.js y npm. El repositorio oficial identifica el paquete como `agent-browser` e indica estos dos pasos:

```bash
npm install -g agent-browser
agent-browser install
```

El segundo comando descarga Chrome for Testing. Consulta las [instrucciones oficiales](https://github.com/vercel-labs/agent-browser#install) para alternativas y requisitos actualizados. Pide a tu agente que te explique cada paso antes de instalar.

## C?mo funciona

El agente abre una p?gina y obtiene una lista de elementos con referencias como `@e1`; luego puede interactuar con ellos. Si la p?gina cambia, debe obtener una nueva lista. Un clic puede fallar si el elemento est? oculto, deshabilitado o tapado. Puede operar en segundo plano; tambi?n dispone de opciones para observar la sesi?n y conectarse a un navegador existente.

## Prompt para tu agente

```text
Quiero usar Agent Browser de Vercel Labs para una tarea de navegador.
1. Revisa el repositorio oficial y dime los requisitos y los comandos adecuados para mi sistema. No instales nada sin mi OK.
2. Expl?came las opciones disponibles para observar la sesi?n y ay?dame a configurarlas si lo autorizo.
3. Antes de usar cualquiera de mis sesiones o cuentas, p?deme permiso para cada una.
4. Ay?dame con esta tarea: [describe aqu? la tarea].
5. Si un bot?n est? tapado o no encuentras un campo, detente y av?same; no adivines.
6. No env?es formularios, compres ni publiques sin mi confirmaci?n.
```

## L?mites

El agente puede equivocarse; revisa sus acciones y confirma cualquier env?o, compra o publicaci?n. El uso de tu agente o modelo puede tener costos propios. La instalaci?n, observaci?n y una tarea completa a?n no se han probado de punta a punta en Windows y macOS para esta gu?a.

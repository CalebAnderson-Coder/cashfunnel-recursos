# SISTEMA: tres pasos para montar tu panel de trabajo con Claude Code (con los comandos)

Recurso del video «Tres pasos con Claude Code». Brian Anderson / CashFunnel, diciembre de 2026.

Esta guía sigue los tres pasos del video: **el mapa** (Graphify), **el plan** (PAUL) y **ponerlo en línea** (GitHub + un servicio como Railway + tu dominio). Al final tienes la lista de qué mirar antes de vender lo que construyas.

Los comandos son los que publican los propios proyectos en su documentación oficial (enlaces al final). Revisa siempre la versión actual del README antes de instalar.

## Paso 1. El mapa: Graphify

Graphify es gratis. Lo ejecutas sobre la carpeta de tu proyecto y genera un mapa de tus archivos y cómo se relacionan: un grafo que puedes abrir en el navegador (`graph.html`), los datos del grafo (`graph.json`) y un informe. Ese mapa puede ayudar a Claude a ubicarse en tu proyecto antes de tocar nada.

Ojo: Graphify trabaja sobre la carpeta o el contenido que tú eliges. No convierte «todo lo que tienes en Claude» en un mapa, y no es un plugin de Obsidian (Obsidian es opcional).

**Requisitos:** Python 3.11.5 a 3.14 y `uv` (o `pipx`).

**Instalación (en la terminal).** El paquete se llama `graphifyy`, con doble y:

```text
uv tool install graphifyy
graphify install
```

**Uso (dentro de Claude Code, abierto en la carpeta de tu proyecto):**

```text
/graphify .
```

## Paso 2. El plan: PAUL

PAUL (Plan-Apply-Unify Loop) es un framework gratuito para Claude Code, de Chris Kahler. Le cuentas la idea, y te ayuda a dividirla en fases, con un plan para cada una. Claude construye una fase a la vez, y tú revisas y apruebas antes de pasar a la siguiente.

**Instalación (en la terminal).** Te pregunta si lo quieres para todos tus proyectos o solo para este:

```text
npx paul-framework
```

También puedes elegirlo directamente:

```text
npx paul-framework --global
npx paul-framework --local
```

**El ciclo (dentro de Claude Code):**

```text
/paul:init     → le cuentas la idea (recoge los requisitos del proyecto)
/paul:plan     → plan de la fase actual (lo revisas antes de aprobar)
/paul:apply    → Claude ejecuta el plan aprobado
/paul:unify    → cierra el ciclo de la fase
```

PAUL guarda todo en una carpeta `.paul/` dentro de tu proyecto: `PROJECT.md`, `ROADMAP.md`, `STATE.md` y la carpeta `phases/` con el plan de cada fase.

## Paso 3. Ponerlo en línea

Puedes usar tu panel en tu computadora, sin publicar nada.

Si quieres tenerlo en internet, y **si tu app es compatible** (no todas lo son: depende de cómo está hecha, si tiene servidor, base de datos, inicio de sesión, etc.):

1. Sube tu proyecto a un repositorio de **GitHub**.
2. Despliégalo en un servicio como **Railway** conectando ese repositorio (sigue la guía oficial de Railway para tu tipo de app).
3. Configura **tu propio dominio** en el servicio.

**Costos (publicados el 30-nov-2026):**

- **Railway Hobby:** desde USD 5/mes, con USD 5 de uso incluido; lo que pase de eso se cobra aparte. Admite dominios propios.
- **Vercel** es otra opción: el plan Hobby es gratis solo para uso personal **no comercial**; para algo que vas a vender, el plan Pro cuesta USD 20/mes.
- **El dominio** (registro y renovación) puede costar aparte.

El costo final depende de cuánto uses y de los servicios extra que agregues.

## ¿Y venderlo con tu marca? Qué mirar, punto por punto

Podrías, después de revisar esto:

- [ ] **Licencias de las herramientas.** PAUL es MIT. Graphify (versión actual) es Apache 2.0 y conserva partes anteriores bajo MIT. Ambas permiten uso comercial, pero si distribuyes copias o derivados tienes que conservar los avisos y licencias; Apache además pide respetar el archivo NOTICE y declarar los cambios cuando corresponda.
- [ ] **Términos de los servicios.** Revisa los términos de tu hosting (Railway, Vercel…) y de tu dominio. Ejemplo: Vercel Hobby no permite uso comercial.
- [ ] **Obsidian, si lo usas.** Es gratis para uso personal y comercial, pero eso no te da permiso para redistribuir Obsidian como propio: lee su acuerdo (obsidian.md/terms).
- [ ] **Todo lo que incluya tu app.** Dependencias, código de terceros, datos, imágenes, fuentes y marcas: cada uno tiene su licencia o sus condiciones.

Usar estas herramientas para construir tu app no garantiza por sí solo que puedas venderla sin problemas: depende de lo que incluya. Si tienes dudas, consulta a un especialista.

## Fuentes (consultadas el 30-nov-2026)

- Graphify (README, instalación y licencias): https://github.com/Graphify-Labs/graphify
- PAUL (README y licencia MIT): https://github.com/ChristopherKahler/paul
- Railway, precios: https://railway.com/pricing · facturación: https://docs.railway.com/pricing/understanding-your-bill
- Vercel, precios: https://vercel.com/pricing · plan Hobby: https://vercel.com/docs/plans/hobby
- Obsidian, precios: https://obsidian.md/pricing · acuerdo: https://obsidian.md/terms

Comentaste **SISTEMA** y por eso te llegó esta guía. Si te sirve, cuéntame qué vas a construir primero.

Agenda tu reel de regalo (15 min): https://calendly.com/brian-agentlead/done-with-you

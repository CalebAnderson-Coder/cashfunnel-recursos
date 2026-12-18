# Guía TRADUCTOR

## Habla con la IA como un experto, sin serlo

Le pides a la IA la web de tu negocio y te sale **bonita, pero no vende**. Casi nunca es culpa de la IA: le hablas sin las palabras técnicas. Esta guía te enseña a usar dos skills gratuitas que traducen tu pedido a esas palabras, **sin cambiarte la idea**.

---

## 1. Qué son reframe y sharpen

Las dos son **skills** de **pstack**, un paquete de skills publicado en GitHub:
https://github.com/cursor/plugins/tree/main/pstack

- **reframe** te enseña las palabras de experto para lo que quieres construir, toma prestadas palabras de campos vecinos que ya resolvieron el mismo problema y **reescribe tu descripción** con esas palabras.
- **sharpen** hace tu tarea **más profunda, no más grande**, y después reescribe tu pedido para pedir exactamente eso.

Son gratis: pstack se publica con licencia MIT («free of charge»). Las skills funcionan en Claude Code y en Cursor.

> **Ojo con el nombre en Claude Code:** Claude Code añade delante el nombre del plugin. El comando real es `/pstack:reframe` y `/pstack:sharpen`, no `/reframe`.

---

## 2. Cómo instalarlas en Claude Code

Escribe esto dentro de Claude Code, un comando cada vez:

```
/plugin marketplace add cursor/plugins
```

```
/plugin install pstack@cursor-plugins
```

Después abre una sesión nueva y comprueba que aparecen escribiendo `/` y buscando `pstack`.

Para usarla, escribe el comando y, en la misma línea, tu pedido tal cual:

```
/pstack:reframe hazme una página web bonita y que la gente me escriba
```

```
/pstack:sharpen [tu pedido]
```

**Actualizaciones.** Claude Code deja apagada la actualización automática de los marketplaces de terceros. Para actualizar a mano:

```
claude plugin update pstack@cursor-plugins
```

(Fuente de los pasos: el README oficial de pstack, sección «install», revisado el 15-dic-2026.)

---

## 3. Antes y después: un pedido real

### Antes: el pedido vago

```
hazme una página web bonita y que la gente me escriba
```

Le pasamos ese pedido a reframe tal cual:

```
/pstack:reframe hazme una página web bonita y que la gente me escriba
```

### Lo que hizo reframe

Primero separó los problemas que esa frase podía querer decir:

- **Que te contacten clientes posibles**: *lead generation* (captación de contactos).
- Que la gente escriba en público: comentarios, libro de visitas, comunidad.
- Conversar en tiempo real: *live chat* o *click-to-chat*.

Eligió el primero y explicó por qué. Luego te enseñó los términos que más cambian lo que se construye, entre ellos:

| Término | Qué significa, en simple |
|---|---|
| Landing page | Una página con un solo objetivo y sin menú que distraiga. |
| Conversión | La acción que cuenta como éxito, por ejemplo enviar el formulario. |
| CTA (llamada a la acción) | El botón o la frase que pide al visitante hacer algo concreto, como «Escríbeme». |
| Propuesta de valor | Una frase que dice qué gana el cliente si te escribe. |
| Above the fold | Lo que se ve en pantalla antes de hacer scroll. |
| Prueba social | Reseñas, logos o cifras de otros clientes que dan confianza. |
| Click-to-chat | Un enlace que abre WhatsApp con tu chat. |

Y te avisó de lo que no mencionaste: a quién le hablas, adónde llegan los mensajes y qué tan rápido respondes.

### Después: tu pedido, reescrito con palabras de experto

Esta es la reescritura real que devolvió reframe:

> Quiero una **landing page** *mobile-first* de una sola página, sin menú, cuyo único **evento de conversión** sea que el visitante me envíe un mensaje. Arriba del todo (**above the fold**): un titular con mi **propuesta de valor** para [público concreto] y un **CTA** único ("Escríbeme"). Debajo: 3 reseñas como **prueba social** y un formulario de **3 campos** (nombre, email o teléfono, mensaje) con etiquetas visibles, **honeypot** antiespam, casilla de consentimiento RGPD y confirmación al enviar. El formulario envía a un **form backend** (Formspree o Netlify Forms) que me reenvía cada mensaje por email. Además, un botón flotante de **click-to-chat** a WhatsApp. Estilo visual: [2–3 adjetivos y una web de referencia].

La idea es la misma: una web bonita donde la gente te escriba. Lo que cambia es que ahora la IA sabe **para qué** es la web y **qué piezas** necesita para conseguirlo.

**Importante:** reframe dejó dos huecos entre corchetes, «[público concreto]» y «[2–3 adjetivos y una web de referencia]». Rellénalos tú antes de mandar el pedido, o la IA se inventará el negocio.

---

## 4. Tres pedidos listos para copiar

Cambia lo que está entre corchetes por lo tuyo y pégalo en Claude Code.

**1. Que te pidan presupuesto o cita (servicios)**

```
/pstack:reframe quiero una web para mi [tipo de negocio] en [ciudad] que consiga que la gente me pida presupuesto por WhatsApp
```

**2. Que te compren o reserven (tienda, restaurante, citas)**

```
/pstack:reframe necesito una página para vender [producto o servicio] y que los clientes reserven o paguen desde el móvil
```

**3. Cuando ya tienes un pedido y quieres que vaya más a fondo**

```
/pstack:sharpen mejorar la página de [tu negocio] para que más visitantes me escriban
```

---

## 5. Cómo usarlo en 4 pasos

1. Escribe tu pedido como te salga, aunque sea vago.
2. Pásalo por `/pstack:reframe` (o por `/pstack:sharpen` si quieres más profundidad).
3. Lee los términos y rellena los huecos entre corchetes con tu negocio y tu público.
4. Copia el pedido reescrito y pídele a la IA que lo construya.

**Deja de hablarle a la IA como si adivinara.**

---

*briananderson.ai*

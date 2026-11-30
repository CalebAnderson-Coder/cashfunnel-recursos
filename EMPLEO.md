# EMPLEO: AIHawk, el bot que busca ofertas con tu CV y postula por ti (con avisos)

Pediste la palabra EMPLEO. Aquí va la guía.

AIHawk es un programa gratis y de código abierto. Lee tu CV, busca ofertas que encajan contigo y, cuando tú lo apruebas, llena el formulario de cada empresa y envía la postulación.

Repo oficial: https://github.com/feder-cr/Jobs_Applier_AI_Agent

Antes se llamaba Jobs_Applier_AI_Agent_AIHawk; el enlace viejo redirige al nuevo. Licencia MIT. Al 30 de noviembre de 2026 tiene más de 32 mil estrellas en GitHub y su último cambio es del 24 de noviembre.

## Antes de empezar: seis avisos

- **No promete trabajo.** Postular más no garantiza entrevistas ni empleo. Una postulación mala, enviada rápido, sigue siendo mala.
- **Algunos portales pueden bloquearte.** Postular en automático puede chocar con las reglas de algunos portales y llevar a que bloqueen la cuenta. El propio proyecto avisa que «algunos sitios no lo permiten». Revisa las reglas del sitio antes de soltarlo.
- **Envía en tu nombre lo que tú no leíste.** Su archivo de seguridad lo dice claro: si tu CV no responde una pregunta, el modelo pone «ver CV adjunto», elige la opción más parecida o un número plausible, y marca las casillas obligatorias, incluida la de permiso para trabajar. Tú respondes por todo eso.
- **Nadie vigila al modelo en el navegador.** El proyecto admite que podría enviar un formulario antes de tiempo o a medio llenar.
- **Tu CV sale de tu computadora.** Va a OrcaRouter, el servicio de IA que usa AIHawk, y a sus proveedores. Además, AIHawk manda datos de uso anónimos a sus creadores (versión, sistema, país, conteos) y eso no se puede apagar. Según su código, no manda tu nombre, tu correo ni tu CV.
- **Puede crear cuentas y leer tu correo.** En sitios como Workday crea una cuenta con tu email y una contraseña que genera él. Para leer los códigos de verificación te pide conectar tu Gmail u Outlook.

## Qué hace, en cinco pasos

1. **Lee tu CV.** Lo convierte en una búsqueda: los cargos, las habilidades y los lugares que encajan contigo.
2. **Busca ofertas.** Revisa ofertas de los últimos 30 días en 37 fuentes públicas. La búsqueda corre en tu computadora. Por defecto mira 15 días; puedes subirlo hasta 30.
3. **Les pone nota.** Cada oferta recibe una nota del 1 al 5 según qué tanto se parece a tu perfil. La nota no reemplaza leer cada oferta.
4. **Tú apruebas.** Marcas las ofertas que quieres y dices que sí una vez.
5. **Postula.** Firefox abre el formulario de la empresa, lo llena, adjunta tu CV, lo envía y guarda una captura de cada postulación.

Dónde postula: en los formularios de las empresas (Greenhouse, Lever, Ashby, Workday y otros). Su base de datos descarta las ofertas con enlace de LinkedIn. Si encuentra un captcha difícil, se detiene y te lo deja a ti.

## Cuánto cuesta

- **El programa:** gratis.
- **La IA:** se paga aparte, en OrcaRouter. El README sugiere cargar unos 5 USD de crédito. Cada postulación cuesta unos centavos; el proyecto midió entre 0,4 y 3,3 centavos por formulario, y entre 3 y 27 minutos.
- **El plan gratis de OrcaRouter no alcanza.** Lo dice el propio programa cuando se queda sin cupo.

## Instalación paso a paso

**Qué necesitas:** una computadora con Windows o Linux con escritorio, y una clave de OrcaRouter. En Mac busca y pone nota, pero todavía no envía: su navegador no tiene versión para Mac.

1. Crea tu cuenta en orcarouter.ai, carga crédito y copia tu clave.
2. Abre una terminal.
   - Windows, en PowerShell:
     ```powershell
     irm https://raw.githubusercontent.com/feder-cr/Jobs_Applier_AI_Agent/main/run.ps1 | iex
     ```
   - Linux o Mac:
     ```bash
     curl -LsSf https://raw.githubusercontent.com/feder-cr/Jobs_Applier_AI_Agent/main/run.sh | sh
     ```
   Ese comando baja y ejecuta un script. Si quieres, ábrelo primero en el navegador y léelo.
3. La primera vez baja unos 250 MB y tarda uno o dos minutos. Después baja las ofertas, y en la primera postulación, el navegador. Deja un par de GB libres.
4. Pega tu clave cuando te la pida. El programa revisa que tenga crédito.

## Cómo configurar tu CV

1. Arrastra tu CV a la ventana o escribe dónde está. Acepta PDF, .docx o texto. Un PDF escaneado no sirve: tiene que tener texto.
2. AIHawk arma la búsqueda con lo que lee. Si quieres otra búsqueda, carga otro CV.
3. Pulsa `e` para ver tus ajustes. Ahí está «Your answers»: email, teléfono, ciudad, enlaces y lo que agregues. Esas respuestas van a los formularios. Revísalas una por una.
4. En los ajustes también puedes poner qué buscas con tus palabras, palabras a excluir, países y ciudades.
5. Todo queda en la carpeta `~/.aihawk` de tu computadora.

Un CV claro y sin tablas raras ayuda. Mientras más responda tu CV, menos tiene que adivinar el modelo.

## Cómo usarlo sin quemar tu cuenta

- **Primero, una prueba que no envía nada.** Arranca AIHawk con la variable `AIHAWK_DRY_RUN` puesta (en PowerShell, `$env:AIHAWK_DRY_RUN=1` antes del comando de instalación; en Linux, `export AIHAWK_DRY_RUN=1`). Llena el formulario, se detiene antes de enviar y guarda una captura. Mira esa captura antes de hacerlo en serio.
- **Pocas por día.** Elige 3 a 5 ofertas que de verdad te interesen. No apruebes 50 de golpe.
- **Lee cada oferta antes de aprobarla.** La nota del 1 al 5 es una ayuda, no una decisión.
- **Revisa tus respuestas.** Que el salario, la fecha de inicio y el permiso de trabajo digan la verdad. Si el modelo tiene que inventarlas, mejor llena ese formulario tú.
- **Mira lo que envió.** Cada postulación queda en `applied.csv` con su captura. Pulsa `s` en una postulación para ver el detalle y lo que costó.
- **Usa un correo aparte si te preocupa.** Le das acceso a leer códigos de tu buzón.

## Si no quieres instalar nada

No encontramos una versión sin código de AIHawk. La alternativa manual funciona: crea alertas de empleo en los portales que ya usas y postula a mano a las 3 a 5 mejores del día, con el CV ajustado a cada una.

## Enlaces

- Repo oficial: https://github.com/feder-cr/Jobs_Applier_AI_Agent
- Sitios donde funciona y dónde se traba: https://github.com/feder-cr/Jobs_Applier_AI_Agent/blob/main/docs/sites.md
- Configuración: https://github.com/feder-cr/Jobs_Applier_AI_Agent/blob/main/docs/configuration.md
- Riesgos que admite el proyecto: https://github.com/feder-cr/Jobs_Applier_AI_Agent/blob/main/SECURITY.md

---

Guía de Brian Anderson / CashFunnel, noviembre de 2026. Resumen propio en español; los datos, comandos y enlaces salen del repositorio oficial al 30 de noviembre de 2026. Este material no es de los autores originales ni está patrocinado por ellos.

## Siguiente paso: la comunidad gratis

Si quieres seguir aprendiendo a usar la IA paso a paso, únete gratis a «Contenido en Sistema» en Skool: https://www.skool.com/primer-empleado-ia-6500

Pide entrar y Brian aprueba cada solicitud a mano.

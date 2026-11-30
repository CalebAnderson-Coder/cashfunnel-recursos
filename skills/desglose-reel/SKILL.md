---
name: desglose-reel
description: "Desarma un reel o short (link de Instagram, TikTok o YouTube, o un archivo de video) y entrega dos archivos: DESGLOSE.md (tabla toma por toma con tiempos, cortes medidos, texto en pantalla, subtítulos, animaciones, hook de los primeros 3 segundos, el segundo exacto del llamado a la acción y cómo funciona la palabra clave) y PLANTILLA_GUION.md (la misma estructura con huecos para llenarla con tus propias palabras). Úsala cuando alguien diga: desarma este reel, por qué funcionó este video, saca la estructura de este reel, hazme una plantilla a partir de este video. No edita, no renderiza, no pone voz y no publica."
---

# Desglose de reel

Recibes UN video (link o archivo). Lo miras como lo haría un editor, cuadro por cuadro, y dejas dos archivos:

1. `DESGLOSE.md`: qué pasa en cada toma y por qué funciona.
2. `PLANTILLA_GUION.md`: la misma estructura vacía, para que la persona la llene con SU tema y SUS palabras.

**Con quién hablas:** casi siempre un creador o dueño de negocio, no un programador. Frases cortas, sin jerga. Di en una línea qué estás haciendo ("Midiendo los cortes ahora"), hazlo y muestra el resultado. No expliques comandos salvo que pregunten.

## Reglas (no negociables)

- **Se copia la estructura, no el contenido.** Nunca copies ni traduzcas frases del video en la plantilla. La plantilla lleva solo el rol de cada toma y huecos entre corchetes.
- **El video original es solo para estudiar.** Guárdalo en la carpeta de trabajo, no lo subas a ningún repositorio ni lo publiques, y al terminar ofrece borrarlo.
- **Sin cuentas.** No inicies sesión en ninguna red, no sigas, no des like, no comentes. Si un link no se deja bajar sin iniciar sesión, pide el archivo (Paso 1).
- **Mide, no adivines.** Cada tiempo del desglose sale de un corte medido o de un cuadro que viste. Si no puedes verlo o medirlo (por ejemplo, el sonido real), escribe "no verificado".
- **Cifras de terceros** (vistas, comentarios, seguidores) no van en la plantilla. En el desglose solo si las tienes a la vista, con fecha.

## Paso 0 · ¿La computadora está lista?

```bash
ffmpeg -version
ffprobe -version
```

- Si falta ffmpeg, dilo en una línea ("necesito una herramienta gratis de video, la instalo contigo en 5 minutos") y ayuda a instalarla según su sistema (Mac: `brew install ffmpeg`; Windows: `winget install ffmpeg`; Linux: el gestor de paquetes). Pregunta antes de instalar.
- Opcionales: `yt-dlp` (solo para links) y `faster-whisper` o `whisper` de Python (transcripción). Si no están, sigue sin ellos: usa los subtítulos que ves en pantalla y marca la voz como "no transcrita".

Crea la carpeta de trabajo (una por reel), por ejemplo `desglose/<nombre-corto>/`, y trabaja dentro de ella.

## Paso 1 · Traer el video

- **Link:** `yt-dlp --write-info-json --merge-output-format mp4 -o "video.%(ext)s" "<link>"`. Funciona con links públicos de Instagram, TikTok y YouTube (incluidos Shorts). Si el audio y el video bajan por separado, deja que yt-dlp los junte. El archivo `video.info.json` trae la descripción (caption) del post: léela, ahí suele estar la palabra clave.
- **Si falla** (la red pide iniciar sesión, devuelve un error vacío o bloquea): no uses cookies ni cuentas. Dile a la persona: "Esta red no me deja bajarlo sin iniciar sesión. Guarda el video en tu computadora y arrástralo aquí." Sigue con el archivo.
- **Archivo:** cópialo a la carpeta de trabajo como `video.mp4`.
- Anota de dónde salió (link o archivo) en la primera línea del desglose.

## Paso 2 · Medir

```bash
ffprobe -v error -show_entries format=duration:stream=codec_type,width,height,r_frame_rate -of compact video.mp4
ffmpeg -hide_banner -i video.mp4 -vf "select='gt(scene,0.25)',showinfo" -f null - 2>&1 | grep -o "pts_time:[0-9.]*" | cut -d: -f2 > cortes.txt
ffmpeg -hide_banner -i video.mp4 -af ebur128 -f null - 2>&1 | grep -A1 "Integrated"
```

- `cortes.txt` tiene el segundo de cada corte detectado. Detecciones separadas por menos de 0,25 s cuentan como UNA transición (agrúpalas y di cuántos grupos quedan y cuántos por minuto).
- Si el video no trae audio, la última orden no imprime nada: anótalo.
- Para agrupar y contar:

```bash
python3 - <<'PY'
t=[float(x) for x in open('cortes.txt').read().split()]
g=[]
for x in t:
    g[-1].append(x) if g and x-g[-1][-1]<0.25 else g.append([x])
print(len(t),'detecciones,',len(g),'grupos:',[round(a[0],2) for a in g])
PY
```

- Si `grep` no existe (Windows sin Git Bash), haz el mismo filtrado con Python o PowerShell.

## Paso 3 · Mirar cuadro por cuadro

Genera tres tipos de hojas de contacto con el tiempo impreso en cada cuadro y MÍRALAS (abre cada imagen). Si `drawtext` falla por falta de fuente, agrega `fontfile=<ruta a cualquier .ttf>` dentro de `drawtext`.

```bash
mkdir -p hojas
# A. Todo el video, 1 cuadro por segundo (hojas de 40)
ffmpeg -v error -i video.mp4 -vf "fps=1,scale=216:-2,drawtext=text='%{pts\:hms}':x=4:y=4:fontsize=18:fontcolor=yellow:box=1:boxcolor=black" hojas/s%03d.jpg
ffmpeg -v error -framerate 1 -i hojas/s%03d.jpg -vf "tile=10x4" -q:v 4 hojas/A_%02d.jpg
# B. Gancho: primeros 3,5 s a 4 cuadros por segundo
ffmpeg -v error -t 3.5 -i video.mp4 -vf "fps=4,scale=270:-2,drawtext=text='%{pts\:hms}':x=4:y=4:fontsize=20:fontcolor=yellow:box=1:boxcolor=black,tile=7x2" -frames:v 1 -q:v 4 hojas/B_gancho.jpg
# C. Cierre: últimos 10 s a 2 cuadros por segundo (cambia -ss por duración-10)
ffmpeg -v error -ss <duracion-10> -i video.mp4 -vf "fps=2,scale=200:-2,drawtext=text='%{pts\:hms}':x=4:y=4:fontsize=16:fontcolor=yellow:box=1:boxcolor=black,tile=10x2" -frames:v 1 -q:v 4 hojas/C_cierre.jpg
```

Las hojas A son las únicas que usan archivos sueltos `s001.jpg…`: bórralos al terminar (`rm hojas/s0*.jpg`); dejan solo las hojas con tiempos.
Si una zona tiene movimiento rápido (una transición, un texto que se arma), saca una hoja extra de ESA zona a 6 cuadros por segundo para ver cómo entra y sale.

Mientras miras, apunta por cada toma: qué layout tiene (persona abajo y tarjeta arriba, pantalla completa, solo persona…), qué texto aparece y cómo (palabra por palabra, mayúsculas, color resaltado), qué animación entra o sale, y qué transición hay con la toma siguiente.

## Paso 4 · Voz y subtítulos

```bash
ffmpeg -v error -y -i video.mp4 -ac 1 -ar 16000 audio.wav
```

- Si tienes whisper: transcribe `audio.wav`. Con música fuerte de fondo la transcripción puede perder frases o inventar tiempos al final: compárala con los subtítulos que ves en las hojas y corrige con ellos. Marca el texto reconstruido como "reconstruido, ±0,5 s".
- Si no tienes whisper: escribe la voz a partir de los subtítulos de las hojas y di que no pudiste transcribir el audio.
- No pegues la transcripción completa en la plantilla. Va en el desglose, como apoyo.

## Paso 5 · Escribir `DESGLOSE.md`

Secciones, en este orden:

1. **Ficha:** origen (link o archivo), duración, formato (ancho x alto, cuadros por segundo), volumen medido o "sin audio", fecha del análisis.
2. **Gancho (0–3 s):** qué se ve en el cuadro 0, si hay título arriba, qué se mueve en el primer segundo, qué promete la voz. Una frase sobre por qué retiene.
3. **Tabla toma por toma:** una fila por toma, sin dejar huecos de tiempo entre filas.

   | # | Inicio–fin (s) | Layout | Qué se ve | Texto / subtítulo | Animación o transición | Sonido |
   |---|---|---|---|---|---|---|

   Cada corte de `cortes.txt` (ya agrupado) tiene que ser el límite de una fila. Si una fila se extiende más de 6 s sin corte, di qué cambia dentro de ella.
4. **Ritmo:** cortes agrupados, cortes por minuto, toma más larga, cuántos "looks" distintos alternan y cada cuánto.
5. **Texto y subtítulos:** cómo se muestran (una palabra a la vez, frases, mayúsculas, color), dónde se colocan y qué se resalta.
6. **Sonido:** música (sí/no, volumen medido), efectos que ves o intuyes (clics, whoosh) marcados como "no verificado" si no los oíste.
7. **Llamado a la acción:** segundo exacto en que la voz lo pide, segundo en que aparece en pantalla, cuántas veces se pide en el video y qué palabra clave usa.
8. **Mecánica del recurso gratis** (solo si el video lo ofrece): palabra que hay que comentar, dónde se pide (voz, pantalla, descripción), y qué se entrega según lo que puedas ver sin dar tus datos. Si para obtenerlo piden correo o un mensaje privado, NO lo hagas: escribe "no verificado: pide datos".
9. **Qué copiar y qué no:** la estructura sí; frases, imágenes, marcas, voz, música y personas del original, no.

## Paso 6 · Escribir `PLANTILLA_GUION.md`

Una fila por toma, con el mismo orden y la misma duración aproximada, pero SIN texto del original:

| # | Tiempo | Rol de la toma | Lo que dices | Lo que se ve | Texto en pantalla |
|---|---|---|---|---|---|
| 1 | 0,0–3,5 | Gancho: promesa concreta + prueba visual | [una frase: qué hace tu cosa y por qué importa] | [tu demo ya moviéndose] | [título de 2 líneas] |

- Los roles se nombran por su función (gancho, prueba, demostración, giro, límite honesto, llamado a la acción), nunca con las palabras del original.
- Los huecos van entre corchetes y dicen QUÉ poner, no un ejemplo copiado.
- Termina con tres líneas para llenar: tu palabra clave, qué entrega, y qué NO entrega.
- Si la suma de tiempos supera lo que la persona quiere publicar, dile qué tomas se pueden comprimir primero (las que repiten la misma idea).

## Paso 7 · Revisión antes de entregar

Marca cada punto; si uno falla, corrígelo antes de decir que terminaste:

- [ ] Cada fila de la tabla tiene tiempos medidos o vistos; no hay huecos ni solapes.
- [ ] Cada corte agrupado de `cortes.txt` es el borde de una fila.
- [ ] El segundo del llamado a la acción sale de un cuadro o de la transcripción, no de una estimación.
- [ ] Lo no verificado (sonido, efectos, voz sin transcribir) está marcado.
- [ ] La plantilla no contiene ni una frase del original.
- [ ] No hay claves, rutas personales ni datos privados en ningún archivo.

Entrega a la persona: los dos archivos, la ruta de la carpeta, un resumen de 5 líneas (qué hace bien el reel y qué puede copiar) y esta frase:

> Esto es el desarmado completo de UN reel. Hacer tu video (editarlo, ponerle voz, revisarlo y publicarlo cada semana) es otra parte, que no hace esta skill.

Pregunta si quiere borrar `video.mp4` y las hojas.

## Qué NO hace esta skill

No edita tu video, no renderiza, no genera voz ni avatar, no publica y no revisa tu video terminado. Tampoco analiza más de un video por corrida.

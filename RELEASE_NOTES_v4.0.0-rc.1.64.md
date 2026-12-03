# OSC Payment Academy v4.0.0-rc.1.64 — Videos narrados de Fundamentos

Sobre rc.1.63. Sin migración nueva (usa la tabla `user_video_views` de rc.1.61).

## Qué ve el alumno
- **En cada lección con video** (por ahora 1.1 y 1.2), debajo de Reproducir / Paso a paso: botón **«🎬 Ver la lección en video»** con miniatura y duración. Pausa la escena y abre el video.
- **En el encabezado del módulo**: botón **«🎬 Videos de Fundamentos»** con la cantidad (2). Abre la lista con el reproductor a la izquierda y las lecciones a la derecha; al terminar una, sigue la próxima.
- **Mirar el video al 90 % marca la lección como vista** (◐ en la Ciudad de Pagos), igual que terminar la escena. La autoevaluación se sigue haciendo en la lección.

## Videos
| Id | Lección | Duración | Peso |
|---|---|---|---|
| `fundamentos-1-1` | 1.1 · Los actores de un pago con tarjeta | 3:22 | 10,5 MB |
| `fundamentos-1-2` | 1.2 · Modelo de 3 partes vs 4 partes | 3:21 | 10,3 MB |

- 1920×1080, H.264 30 fps, AAC 128 kbps, con `faststart`. Narración en español neutro (voz sintética), subtítulos ya incluidos en la imagen (por eso `subtitulos: null`).
- Imagen generada con el mismo motor de escenas del módulo (`js/fundamentos/engine.js` y `lecciones.js`): portada, pasos con fichas de actores, Decisiones para Tecnología y cierre con la autoevaluación y «Velo en la plataforma».

## Acceso y uso de licencias
- Mismo esquema de rc.1.61: `/media/videos/*` solo con sesión, con soporte de Range.
- Cada reproducción registra «Video: Fundamentos · 1.x …» en Uso de licencias.
- El botón aparece dentro de `fundamentos.html`, que ya exige el módulo `fundamentos`.

## Cambios técnicos
- `js/osc-videos.js`: grupo `fundamentos` y campo nuevo **`leccion`** (id de la lección). Al llegar al 90 % se emite el evento `osc-video-watched` en `window`.
- `js/fundamentos/app.js`: `videoOf(id)` busca el video de la lección en el catálogo; botón en el panel; escucha `osc-video-watched` y guarda «vista».
- `fundamentos.html`: carga `osc-videos.js` y el lugar de la lista (`<span data-osc-videos="fundamentos">`).
- `src/index.js`: 2 ids nuevos en `VIDEO_IDS`.
- La lista de videos ya no antepone «1.», «2.» cuando el video tiene `leccion` (el número de lección ya está en el título).
- Versión del script `osc-videos.js` actualizada en `index.html` y `pos.html`.

## Sumar el video de otra lección
1. Copiar `fundamentos-X-Y.mp4` y `fundamentos-X-Y-poster.jpg` a `public/media/videos/`.
2. Agregar la entrada en `OSC_VIDEOS` (`grupo: "fundamentos"`, `leccion: "X.Y"`).
3. Agregar el id en `VIDEO_IDS` de `src/index.js`.

## Archivos
Nuevos: public/media/videos/fundamentos-1-1.mp4, fundamentos-1-1-poster.jpg, fundamentos-1-2.mp4, fundamentos-1-2-poster.jpg, RELEASE_NOTES_v4.0.0-rc.1.64.md, INSTRUCCIONES_INSTALACION_v4.0.0_RC1.64.txt.
Modificados: public/js/osc-videos.js, public/js/fundamentos/app.js, public/fundamentos.html, public/index.html, public/pos.html, src/index.js, README.md, package.json.

## Probado (servidor local con API simulada, Chrome)
- Lección 1.1 y 1.2: aparece el botón con miniatura; 1.3 no lo muestra.
- El botón pausa la escena y abre la lista en el video correcto; se registra el evento `play`.
- El evento de 90 % guarda la lección como vista una sola vez.
- Encabezado: «🎬 Videos de Fundamentos 2». Sin errores de JavaScript.
- No probado acá: Range/206 y el 401 sin sesión (dependen del Worker; no cambiaron desde rc.1.61).

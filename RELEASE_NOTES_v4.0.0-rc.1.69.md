# OSC Payment Academy v4.0.0-rc.1.69 — Videos sin trabas y revisión de los 34 videos de Fundamentos

Sobre rc.1.68. Sin migración. **Reemplaza a la primera entrega de rc.1.69, que no se instaló: esta la incluye completa.**
Origen: un alumno veía la lección 1.1 a los saltos. Spec: SPEC_VIDEOS_STREAMING_v1. Revisión: REVISION_VIDEOS_FUNDAMENTOS_v1.

## 1. Videos sin trabas (servidor y reproductor)
**Causa:** los videos estaban bien (de 6 a 12,5 MB, de 370 a 640 kbps, con `faststart`, los 39 revisados). El problema era el Worker: ante cada pedido con `Range`, cargaba el `.mp4` **entero en memoria** (`arrayBuffer()`) antes de mandar el primer byte, y además usaba `no-store`.

**Worker (`src/index.js`, ruta `/media/videos/`)**
- Responde **en flujo**: recorta el tramo pedido mientras lee, sin cargar el archivo en memoria. El primer byte sale de inmediato y varios alumnos a la vez no compiten por memoria.
- El tamaño de cada video se mide una sola vez por versión del archivo (ETag) y se recuerda en memoria y en la caché de Cloudflare, porque los assets no lo informan. No hay tabla para mantener.
- Si los assets ya responden 206 por su cuenta, se usa esa respuesta.
- **Preparado para R2 (fase 2):** con el binding `VIDEOS`, si el video está en el bucket se sirve desde R2. Si no está, se sirve desde assets, así que la migración puede ser gradual.
- `Cache-Control: private, max-age=86400`: el navegador guarda lo ya visto. Sin sesión, sigue dando 401.

**Reproductor (`public/js/osc-videos.js`)**
- Aviso **«Cargando…»** cuando el video espera datos.
- Modal ajustado al ancho de la pantalla.
- Las URL de los dos videos reemplazados llevan `?v=rc169`, para que ningún navegador use una copia vieja. **Regla para el futuro:** al reemplazar un video con el mismo nombre, cambiar ese `?v=`.

**Configuración (`wrangler.jsonc`):** línea de R2 agregada **comentada**. Se activa en la fase 2.

## 2. Revisión de los 34 videos (audiencia: personal funcional)
Revisado en los 34: audio (volumen, picos, silencios), ritmo (velocidad de habla y pausas), contenido narrado (texto de los subtítulos frente a la escena) y orden de los pasos frente a la escena.

**Corregidos en esta entrega (sin voz nueva, misma narración):**
| Video | Problema | Corrección |
|---|---|---|
| 1.7 · Flujo end-to-end | El paso 12 («En cada tramo puede haber excepciones…») aparecía **después** de «Decisiones para Tecnología», con un fundido que superponía las dos pantallas | Se reordenaron los tramos de imagen y audio: paso 11 → paso 12 → Decisiones → cierre. Duración 2:39 → 2:40 |
| 4.3 · Disputas y contracargos | La **imagen estaba corrida respecto del audio**: durante ~64 s se veían las Decisiones mientras la voz leía el resumen (paso 12), y cada tarjeta aparecía ~15 s antes de que la voz la leyera | Se reordenó solo la imagen. El audio original queda intacto y ahora cada tarjeta aparece cuando la voz la lee. Duración igual (3:20) |

**Sin problemas:**
- **Audio:** volumen parejo en los 34 (−16 LUFS ±0,4), sin saturación (pico −1,2 dBFS) y misma voz y formato.
- **Ritmo:** de 13 a 15 caracteres por segundo, pausa regular de 1,3 s entre pasos y de 5 a 7,5 s de lectura en las tablas resumen (intencional).
- **Contenido:** sin errores conceptuales. Las erratas que aparecían en el texto extraído eran lecturas erróneas del OCR, no errores en pantalla.
- **Coherencia con la escena:** los 34 recorren todos los pasos de su escena. La narración del video amplía levemente el texto de la escena, sin contradecirlo.

**Pendiente (requiere la voz original o una transcripción, no disponible en esta sesión):**
1. **En los 34 videos, el paso 1 se narra sin subtítulo** (la barra aparece vacía unos 7–12 s). Lo hablado no coincide palabra por palabra con el texto de la escena, así que no se puede completar sin riesgo de que el subtítulo diga otra cosa que la voz.
2. **Audiencia:** el guion está escrito para Subgerencia de Tecnología (técnico-gerencial). Para personal funcional hay pasos con mucha sigla (MTI, bitmap, DE 22/37/38, ARQC/ARPC, ECI/CAVV, DUKPT, ISO 9564), y el bloque «Decisiones para Tecnología» está pensado para quien diseña sistemas. Adaptarlo requiere regrabar la narración.

## Archivos
Modificados: public/media/videos/fundamentos-1-7.mp4, public/media/videos/fundamentos-4-3.mp4, src/index.js, public/js/osc-videos.js, wrangler.jsonc, public/fundamentos.html, public/index.html, public/pos.html (versión del script), README.md, package.json.
Nuevos: RELEASE_NOTES_v4.0.0-rc.1.69.md, INSTRUCCIONES_INSTALACION_v4.0.0_RC1.69.txt.

## Probado
- **Worker (Wrangler local, Chrome real):**
  - Sin sesión: 401.
  - Range desde el inicio, a mitad del archivo, el final y fuera del archivo: 206 o 416 con `Content-Range` correcto y bytes idénticos al archivo. También con `?v=rc169`.
  - Primer byte en 0,003 s, contra 0,07–0,09 s del código anterior.
  - 5 espectadores a la vez: todos con 206 y primer byte en menos de 0,07 s.
  - Modo R2: OK.
  - «Cargando…» aparece y desaparece cuando corresponde. Modal completo en 1366×768.
  - `wrangler deploy --dry-run` OK, con y sin R2.
- **Videos corregidos:**
  - Orden de pasos verificado cuadro a cuadro y uniones con fundidos limpios.
  - Sin cortes de voz: todas las uniones caen en silencio.
  - En la 4.3, la aparición de cada tarjeta de Decisiones coincide con la pausa de la voz.
  - 1920×1080, H.264, 30 fps, con `faststart`, mismos ajustes de codificación que el original.

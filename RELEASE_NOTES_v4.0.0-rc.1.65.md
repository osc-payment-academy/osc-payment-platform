# OSC Payment Academy v4.0.0-rc.1.65 — Bloque 1 de Fundamentos en video

Sobre rc.1.64. Sin migración. Solo se suman videos al catálogo (mismo funcionamiento de rc.1.64).

## Videos nuevos
| Id | Lección | Duración | Peso |
|---|---|---|---|
| `fundamentos-1-3` | 1.3 · Ciclo de vida: autorización, compensación y liquidación | 2:52 | 8,7 MB |
| `fundamentos-1-4` | 1.4 · Cómo funcionan las redes Visa y Mastercard | 2:59 | 8,4 MB |
| `fundamentos-1-5` | 1.5 · Tipos de transacción: presente y no presente | 2:45 | 7,8 MB |
| `fundamentos-1-6` | 1.6 · Ecosistema ampliado: PSP, gateways, PayFacs, wallets, fintechs y switches | 2:56 | 9,3 MB |
| `fundamentos-1-7` | 1.7 · Flujo end-to-end: de la captura a la liquidación | 2:39 | 8,7 MB |

- Con 1.1 y 1.2 (rc.1.64), el **Bloque 1 queda completo: 7 videos, unos 21 minutos**.
- Mismo formato: 1920×1080, H.264, voz Claude (MX), subtítulos en la imagen, portada, pasos con fichas, Decisiones para Tecnología y cierre con autoevaluación y «Velo en la plataforma».
- Novedad en imagen: el **reloj de días** (1.3 y 1.7) y las tablas comparativas (1.3, 1.4, 1.6) aparecen igual que en la escena.

## Qué ve el alumno
- Botón «🎬 Ver la lección en video» en las lecciones 1.1 a 1.7.
- «🎬 Videos de Fundamentos 7» en el encabezado: lista en orden de lección.
- Mirar un video al 90 % marca la lección como vista (igual que en rc.1.64).

## Archivos
Nuevos: public/media/videos/fundamentos-1-3 … 1-7 (.mp4 y -poster.jpg), RELEASE_NOTES_v4.0.0-rc.1.65.md, INSTRUCCIONES_INSTALACION_v4.0.0_RC1.65.txt.
Modificados: public/js/osc-videos.js (5 entradas), src/index.js (5 ids en VIDEO_IDS), public/index.html, public/pos.html, public/fundamentos.html (versión del script), README.md, package.json.

## Probado (servidor local con API simulada, Chrome)
- Encabezado «Videos de Fundamentos 7»; lista en orden 1.1 → 1.7 con duración.
- Botón presente en 1.3, 1.5 y 1.7 con su duración; ausente en 4.1.
- Los 7 ids del catálogo existen en VIDEO_IDS. Sin errores de JavaScript.

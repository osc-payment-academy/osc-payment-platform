# OSC Payment Academy v4.0.0-rc.1.68 — Bloque 4 de Fundamentos en video

Sobre rc.1.67. Sin migración. Solo se suman videos al catálogo.

**Con esta versión el módulo queda completo en video: 34 lecciones, 34 videos narrados (unas 1 h 30 min en total).**

## Videos nuevos (10)
| Id | Lección | Duración | Peso |
|---|---|---|---|
| `fundamentos-4-1` | 4.1 · PCI DSS y cifrado de extremo a extremo | 2:42 | 7,4 MB |
| `fundamentos-4-2` | 4.2 · EMV (chip y PIN) y 3-D Secure 2 | 2:38 | 7,9 MB |
| `fundamentos-4-3` | 4.3 · Disputas y contracargos | 3:20 | 10,0 MB |
| `fundamentos-4-4` | 4.4 · Tasas e intercambio | 2:28 | 6,8 MB |
| `fundamentos-4-5` | 4.5 · HSM y administración de llaves criptográficas | 2:19 | 6,1 MB |
| `fundamentos-4-6` | 4.6 · PCI PIN Security y protección de información sensible | 2:08 | 6,0 MB |
| `fundamentos-4-7` | 4.7 · Principales tipologías de fraude | 2:24 | 7,3 MB |
| `fundamentos-4-8` | 4.8 · Interpretación de mensajes ISO 8583 y troubleshooting | 3:09 | 8,9 MB |
| `fundamentos-4-9` | 4.9 · Compensación y liquidación desde la tecnología | 2:19 | 6,4 MB |
| `fundamentos-4-10` | 4.10 · Certificaciones y homologaciones | 2:28 | 7,6 MB |

- Mismo formato y voz (Claude MX) que los Bloques 1 a 3. Las escenas del Bloque 4 no cambian (son las de rc.1.63).
- La 4.3 cierra con cuatro Decisiones para Tecnología (como su escena).
- «🎬 Videos de Fundamentos» pasa a 34.

## Archivos
Nuevos: public/media/videos/fundamentos-4-1 … 4-10 (.mp4 y -poster.jpg), RELEASE_NOTES_v4.0.0-rc.1.68.md, INSTRUCCIONES_INSTALACION_v4.0.0_RC1.68.txt.
Modificados: public/js/osc-videos.js (10 entradas), src/index.js (10 ids en VIDEO_IDS), public/fundamentos.html, public/index.html, public/pos.html (versión del script), README.md, package.json.

## Probado (servidor local con API simulada, Chrome)
- «Videos de Fundamentos 34»; botón de video en 4.1 a 4.10 con su duración.
- Los 34 ids del catálogo existen en VIDEO_IDS. Duración de cada video verificada contra su guion (ninguno cortado). Sin errores de JavaScript.

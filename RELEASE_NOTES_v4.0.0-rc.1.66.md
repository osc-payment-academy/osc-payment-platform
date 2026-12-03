# OSC Payment Academy v4.0.0-rc.1.66 — Bloque 2 de Fundamentos: escenas y videos

Sobre rc.1.65. Sin migración. Guion de las escenas: `claude/GUION_ESCENAS_FUNDAMENTOS_BLOQUE2_v1.md`.

## Escenas nuevas: Bloque 2 · Arquitectura del Emisor
Las 8 lecciones del Bloque 2 dejan de estar «En preparación». Cada una tiene escena animada, fichas, Decisiones para Tecnología, autoevaluación de 3 preguntas y «Velo en la plataforma».

| Lección | Qué muestra | Velo en la plataforma |
|---|---|---|
| 2.1 Procesamiento emisor: saldos, límites y reglas | Recorrido de la solicitud por el autorizador: seguridad (HSM), estado, fondos, límites, riesgo; códigos de respuesta | Switch Emisor · Banco simulado |
| 2.2 Arquitectura de mensajería (ISO 8583) | MTI, pares solicitud/respuesta, bitmap, 0800, TCP, switch de traducción, versiones | Constructor · Parser · Parser Guiado |
| 2.3 Tokenización y billeteras digitales | Alta del token, compra con token, cambio por el número real, suspensión | Wallet / Tokenización |
| 2.4 Motores de riesgo y prevención | Reglas, velocidad, score, alerta al cliente, fraude confirmado | Monitoreo en Vivo · Análisis Diario |
| 2.5 Ciclo de vida de una tarjeta | Solicitud, alta, personalización, activación, eventos, renovación, cancelación | Banco simulado · Solicitudes |
| 2.6 Arquitectura funcional del core de tarjetas | Parámetros, tarjetas, cuentas, autorizador, HSM y motor, batch, APIs de canales | Switch Emisor |
| 2.7 Procesamiento batch vs tiempo real | Mensaje en línea frente a archivo con horario de corte, ventana nocturna, conciliación | Switch del Adquirente · Compensación Visa |
| 2.8 Modelos de integración | Mensajería ISO 8583, APIs, archivos (SFTP) y eventos | Constructor · Compensación Visa |

- El contador sigue siendo «x de 34». Quedan «En preparación» las 9 lecciones del Bloque 3.
- Solo la administración ve las notas «verificar» (2.1: códigos de respuesta por marca · 2.3: nombres VTS/MDES).

## Videos nuevos (8)
| Id | Lección | Duración | Peso |
|---|---|---|---|
| `fundamentos-2-1` | 2.1 · Procesamiento emisor: saldos, límites y reglas | 2:42 | 8,5 MB |
| `fundamentos-2-2` | 2.2 · Arquitectura de mensajería (ISO 8583) | 2:46 | 8,9 MB |
| `fundamentos-2-3` | 2.3 · Tokenización y billeteras digitales | 2:25 | 7,4 MB |
| `fundamentos-2-4` | 2.4 · Motores de riesgo y prevención | 2:28 | 7,1 MB |
| `fundamentos-2-5` | 2.5 · Ciclo de vida de una tarjeta | 2:46 | 7,8 MB |
| `fundamentos-2-6` | 2.6 · Arquitectura funcional del core de tarjetas | 2:42 | 8,2 MB |
| `fundamentos-2-7` | 2.7 · Procesamiento batch vs tiempo real | 2:17 | 7,0 MB |
| `fundamentos-2-8` | 2.8 · Modelos de integración: APIs, mensajería y archivos | 2:35 | 8,0 MB |

«🎬 Videos de Fundamentos» pasa a 15 (Bloques 1 y 2). Mismo formato y voz que rc.1.64/65.

## Cambios técnicos
- `js/fundamentos/engine.js`: 8 actores nuevos para el lado emisor: `autorizador`, `tarjetas` (Gestión de tarjetas), `cuentas` (Cuentas y saldos), `parametros` (Parámetros y productos), `batch` (Procesos batch), `api` (API del banco), `tsp` (Proveedor de tokens), `fabrica` (Fábrica de tarjetas).
- `js/fundamentos/lecciones.js`: lecciones 2.1 a 2.8. Campo nuevo opcional por lección **`pos: { actor: [x, z] }`**: reubica actores solo en esa lección, para que no se superpongan (lo usan 2.1, 2.4 y 2.6).
- `js/fundamentos/app.js`: aplica `pos` al preparar la escena; versión de los imports actualizada (rc1.66) para que los navegadores no usen la copia vieja.
- `js/osc-videos.js` (8 entradas) y `src/index.js` (8 ids en `VIDEO_IDS`).

## Archivos
Nuevos: public/media/videos/fundamentos-2-1 … 2-8 (.mp4 y -poster.jpg), RELEASE_NOTES_v4.0.0-rc.1.66.md, INSTRUCCIONES_INSTALACION_v4.0.0_RC1.66.txt.
Modificados: public/js/fundamentos/engine.js, lecciones.js, app.js, public/js/osc-videos.js, public/fundamentos.html, public/index.html, public/pos.html, src/index.js, README.md, package.json.

## Probado (servidor local con API simulada, Chrome)
- Validación automática del contenido: actores, rutas, etiquetas, fichas y respuestas existen y están visibles en su paso; sin actores superpuestos en el Bloque 2.
- Las 8 lecciones se recorren paso por paso sin errores de JavaScript; tablas y fichas se ven bien.
- Ciudad: Bloque 2 habilitado (8 lecciones), quedan 9 en preparación (Bloque 3).
- «Videos de Fundamentos 15»; botón de video en 2.1 a 2.8 con su duración.

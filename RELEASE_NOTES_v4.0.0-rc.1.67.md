# OSC Payment Academy v4.0.0-rc.1.67 — Bloque 3 de Fundamentos: escenas y videos

Sobre rc.1.66. Sin migración. Guion de las escenas: `claude/GUION_ESCENAS_FUNDAMENTOS_BLOQUE3_v1.md`.

**Con esta versión el módulo queda completo: 34 lecciones con escena, 31 con video narrado** (Bloques 1, 2 y 3; el Bloque 4 tiene escenas pero todavía no videos).

## Escenas nuevas: Bloque 3 · Arquitectura del Adquirente
| Lección | Qué muestra | Velo en la plataforma |
|---|---|---|
| 3.1 Onboarding de comercios | Solicitud, KYC, riesgo, MCC, contrato, alta técnica (DE 42 / DE 41), monitoreo | POS Virtual |
| 3.2 Terminales y canales: POS, mPOS, NFC | POS, mPOS, SoftPOS, contactless, límite sin PIN, llaves, TMS | POS Virtual |
| 3.3 Enrutamiento y smart routing | BIN, red por marca, red doméstica, smart routing, redundancia, reintentos | Switch del Adquirente |
| 3.4 Procesamiento por API y recurrentes | Campos alojados, token del gateway, 3-D Secure, CIT/MIT, actualización de credenciales | E-Commerce / 3DS |
| 3.5 PayFac y PSPs | Comercio maestro, submercados, liquidación en cascada, riesgo, PSP | E-Commerce / 3DS |
| 3.6 Nacional e internacional | Red doméstica vs marca, monedas, conversión dinámica, tarifas, liquidación | ATM Virtual (LINK) · POS Virtual |
| 3.7 Pagos QR y wallets | QR estático y dinámico, por tarjetas o por transferencia, billetera NFC | POS Virtual (QR) · Wallet |
| 3.8 Marketplaces y split payments | Un pago, varios vendedores, split, retención, licencias | E-Commerce / 3DS |
| 3.9 Arquitectura omnicanal | Silos vs plataforma única, mismo token, reporte y liquidación únicos | POS · E-Commerce · Wallet |

- La Ciudad ya no muestra lecciones «En preparación».
- Notas «verificar» (solo administración): 3.1 listas y umbrales de las marcas · 3.2 límite sin PIN en Ecuador · 3.5 registro de PayFac · 3.7 esquemas QR y pagos inmediatos en Ecuador · 3.8 custodia de fondos de terceros en Ecuador.

## Videos nuevos (9)
| Id | Lección | Duración | Peso |
|---|---|---|---|
| `fundamentos-3-1` | 3.1 · Onboarding de comercios | 2:44 | 7,5 MB |
| `fundamentos-3-2` | 3.2 · Terminales y canales: POS, mPOS, NFC | 2:40 | 7,6 MB |
| `fundamentos-3-3` | 3.3 · Enrutamiento de transacciones y smart routing | 2:34 | 8,0 MB |
| `fundamentos-3-4` | 3.4 · Procesamiento por API (e-commerce) y recurrentes | 2:31 | 7,9 MB |
| `fundamentos-3-5` | 3.5 · Payment Facilitators (PayFac) y PSPs | 2:18 | 7,0 MB |
| `fundamentos-3-6` | 3.6 · Procesamiento nacional e internacional | 2:21 | 7,1 MB |
| `fundamentos-3-7` | 3.7 · Pagos QR y wallets digitales | 2:09 | 6,4 MB |
| `fundamentos-3-8` | 3.8 · Marketplaces y split payments | 2:11 | 6,6 MB |
| `fundamentos-3-9` | 3.9 · Arquitectura omnicanal de aceptación | 2:15 | 6,8 MB |

«🎬 Videos de Fundamentos» pasa a 24.

## Cambios técnicos
- `js/fundamentos/engine.js`: 12 actores nuevos del lado adquirente: `afiliacion`, `tms`, `mpos`, `softpos`, `router`, `dc2`, `vault_pg`, `submerc`, `emisor_ext`, `transfer`, `marketplace`, `omni`.
- `js/fundamentos/lecciones.js`: lecciones 3.1 a 3.9 (usan `pos` por lección en 3.5, 3.8 y 3.9).
- `js/fundamentos/app.js`: versión de los imports (rc1.67).
- `js/osc-videos.js` (9 entradas) y `src/index.js` (9 ids en `VIDEO_IDS`).

## Archivos
Nuevos: public/media/videos/fundamentos-3-1 … 3-9 (.mp4 y -poster.jpg), RELEASE_NOTES_v4.0.0-rc.1.67.md, INSTRUCCIONES_INSTALACION_v4.0.0_RC1.67.txt.
Modificados: public/js/fundamentos/engine.js, lecciones.js, app.js, public/js/osc-videos.js, public/fundamentos.html, public/index.html, public/pos.html, src/index.js, README.md, package.json.

## Probado (servidor local con API simulada, Chrome)
- Validación automática: actores, rutas, etiquetas, fichas y respuestas correctas; sin actores superpuestos en los Bloques 2 y 3.
- Las 9 lecciones se recorren paso por paso sin errores; 0 lecciones en preparación.
- «Videos de Fundamentos 24»; botón de video en 3.1 a 3.9 con su duración.

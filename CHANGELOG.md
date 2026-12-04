# Changelog

Formato [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/) ·
Versionado [SemVer](https://semver.org/lang/es/).

## [0.7.0] — 2026-12-04

Aportes de @vbastianpc (mysoftchile/ruraldte-engine).

### Añadido
- Export independiente `./sii-reclamo`: cinco métodos SOAP con destinos cert/prod,
  transporte inyectable, timeout y cancelación propios, sin reintentos de escritura.
- Export optativo `./intercambio-extendido`: parser sin pérdida numérica,
  recepción de múltiples envíos y campos adicionales, sin sustituir `./intercambio`.
  Las restricciones del XSD revisado para tipo 43 pertenecen exclusivamente a este
  módulo; no se retira su serialización del módulo histórico ni su emisión DTE.
- Export `./sii-rcv`: `exportRcvCsv` descarga el CSV del Registro de Compras y
  Ventas (resumen o detalle) con clave o certificado, en una sesión propia que se
  cierra al terminar. Solo producción. Detalle en `engine/RCV.md`.
- `getLegacyDteStatus` en `./sii-legacy`: consulta el estado de un documento por
  folio (SOAP QueryEstDte) y conserva el código individual del SII.
- Boletas: indicador neto 2 para 39, indicador de detalle 1/2 excluyente con
  `exento`, comuna del receptor, monto no facturable y total del período.
- Monto explícito de detalle sin perder precio/cantidad ni su precisión; rama
  heredada compatible. No calcula impuestos ni concilia totales.
- Pruebas offline de compatibilidad y conformidad XSD, con verificación
  independiente de todas las firmas, y pruebas sintéticas de firma/TED y
  EnvioBOLETA contra el XSD oficial. Copias oficiales del contrato SII incluidas
  en el paquete con su procedencia.

### Corregido
- El firmador compartido selecciona el SignedInfo recién insertado cuando hay
  firmas interiores. Corrige firmas exteriores de SetRecibos/AEC; no cambia
  validaciones, tipos ni defaults de los builders originales.
- Ruta XSD de la prueba AEC convertida con `fileURLToPath` para Windows.

Sin habilitar indicador 6 ni descuentos de línea.

## [0.6.2] — 2026-10-10

### Agregado
- **`sendEnvio` devuelve `retryAfterS`** — los segundos que el SII pide esperar antes de
  consultar ese envío, leídos de la cabecera `X-Retry-After` de su respuesta (`null` si
  no la manda). Crece con el sobre: en certificación, el 9-oct-2026, fueron 5 con dos y
  tres boletas y 120 con 61. Sirve para no esperar un plazo fijo: el texto del SII pide
  10 minutos, y en la práctica el veredicto estaba antes de los 20 segundos.
- **`parseRetryAfter`** — lee esa cabecera como segundos enteros. Lo que no es un número
  de hasta seis dígitos (una fecha HTTP, un texto, un negativo) vuelve `null`.

## [0.6.1] — 2026-10-09

Lo que contestó el SII de verdad. El 9-oct-2026 se mandaron tres sobres de boletas al
ambiente de certificación y las respuestas quedaron de fixture en `sii-status.test.ts`:
la consulta de un envío (con el `trackid` como texto y `detalle` en `null`) y los cuatro
códigos de la consulta de una boleta (`DOK`, `DNK`, `FAU`, `FNA`). En un sobre de 61
boletas con 60 aceptadas, el SII listó en el detalle solo la rechazada: lo que prueba
a las aceptadas es la estadística por tipo.

### Corregido
- **`parseEnvioBoletaStatus`** — la consulta de un envío trae el `trackid` como TEXTO
  (`"trackid":"32670078"`; al subir el sobre viene como número) y `error[].detalle` en
  `null`. El lector los daba por "tipo inesperado" y no los recuperaba. Ahora los
  conserva como vienen, sin convertir: `trackid` es `number | string` y `detalle` es
  `string | null`. Un `trackid` que no sea un entero ni un texto de solo dígitos sigue
  siendo una observación.
- **`getBoletaStatus`** — el comentario decía que `rut_receptor`, `dv_receptor`,
  `monto` y `fechaEmision` son opcionales. El SII los exige: sin ellos contesta HTTP
  200 con el texto `falta rut_receptor`.
- **`sii-folios`** — cada paso contra el portal de folios sale con plazo: 30 segundos
  las lecturas y 120 los pasos que otorgan folios (`plazoDelPaso`). Antes una conexión
  que el portal dejaba abierta colgaba a quien pedía folios. Y una respuesta vacía o
  con error en la primera página de la consulta ya no se lee como "tipo habilitado,
  sin timbrajes": la consulta falla.

## [0.6.0] — 2026-10-09

### Añadido
- **`rsa-firma`** — la firma RSA-SHA1 de cada DTE y de cada sobre sale por la
  implementación nativa del runtime (`node:crypto`) en vez de la de node-forge, que es
  JavaScript puro. La firma
  es la misma, byte a byte (PKCS#1 v1.5 es determinista); lo que cambia es el costo.
  Medido con una clave de 2048 bits: 19,6 ms de CPU por firma en forge contra 1,7 ms en
  la nativa. Firmar una boleta baja de unos 23 ms de CPU a unos 5, y un sobre de 50
  boletas, de 1,1 segundos a menos de 0,3.

  No se confía en que sean iguales: la primera firma con cada clave se calcula de las
  dos maneras y se comparan. Si no coinciden, o el runtime no trae RSA-SHA1, firma
  forge de ahí en adelante y `estadoFirmaNativa()` dice por qué. `buildSignedBoletaDte`,
  `buildSignedFacturaDte`, `buildEnvioBoleta` y `buildEnvioDte` no cambian de firma ni
  de salida. Emitir una factura (el DTE y su sobre) baja de 53 a 18 ms de CPU.

  Importa si firmas por lotes: el SII admite hasta 500 boletas por envío y recomienda
  50, y con la firma en JavaScript un sobre de ese tamaño no cabía en el tope de CPU de
  una función serverless.
- **`texto-sii`** — lo que viene del SII se decodifica por bytes (UTF-8 estricto y, si
  no lo es, ISO-8859-1), no con `Response.text()`. El portal de folios contesta en
  ISO-8859-1 y con `text()` las tildes y la Ñ llegaban como U+FFFD.

- **Descuentos y recargos globales en boletas** (`descuentosGlobales` en
  `buildBoletaDocumento` y `buildSignedBoletaDte`): hasta 20 líneas `<DscRcgGlobal>`,
  en porcentaje o en pesos, con su indicador de exención. Es opcional; sin el campo el
  documento sale igual que antes. Los totales los sigue pasando quien llama, ya
  ajustados. Aporte de [@vbastianpc](https://github.com/vbastianpc).
- **`parseBoletaStatus` y `parseEnvioBoletaStatus`** (`sii-status`, también desde
  `sii-client`): leen las respuestas de estado de una boleta y de un envío sin lanzar
  por cambios en el cuerpo del SII. Recuperan lo que reconocen sin convertir tipos,
  conservan el cuerpo original y dicen qué faltó o vino distinto. No infieren
  aceptación. `getEnvioStatus` y `getBoletaStatus` pueden devolver además el
  `Content-Type`. Aporte de [@vbastianpc](https://github.com/vbastianpc).
- **`engine/sii-openapi/openapi.yaml`** — la definición OpenAPI del canal de boletas
  del SII (versión 1.0.5), como referencia, y `scripts/fetch-sii-openapi.sh` para
  bajarla de nuevo. Es del SII y no está cubierta por la licencia de este repositorio:
  ver `NOTICE`. Aporte de [@vbastianpc](https://github.com/vbastianpc).

### Corregido
- **`getBoletaStatus`** — el comentario decía que la fecha de emisión va como
  AAAA-MM-DD. El openapi del SII pide DD-MM-YYYY.
- **`sii-folios`** — la sesión con el portal de folios decodifica con `texto-sii`: el
  CAF y las páginas conservan la Ñ y las tildes. Cuando el SII niega el timbraje ("NO
  SE AUTORIZA TIMBRAJE…"), el motivo se cita desde esa frase (`motivoSiiNoAutoriza`):
  antes se cortaba en el encabezado genérico, justo antes de la razón. Y la solicitud
  de folios se lee del formulario que trae el campo buscado, no del primero de la página.

## [0.5.0] — 2026-09-20

### Quitado
- **`provider/`** — la fachada `DteProvider` (emit/poll/getXml/getPdf/healthcheck) deja
  de publicarse. No era una biblioteca genérica: es la capa que usa el emisor que
  mantiene este motor, con un contrato moldeado por sus necesidades —identificador de
  emisor propio, contenido extra de la muestra impresa, un canal aparte para la factura
  de compra— y un ruteo que lee su base de datos. Publicada al lado del motor se leía
  como "la forma oficial de usar esto", y no lo era. El motor, que es lo que el SII hace
  igual para todos, no cambió ni una línea.

  **Migración**: el README muestra el camino directo, que es el que la fachada hacía por
  dentro — `buildSignedFacturaDte` → `buildEnvioDte` → `getLegacyToken` + `legacyUpload`,
  y `getLegacyEnvioStatus` para el estado. Para boleta (39/41), `buildSignedBoletaDte` →
  `buildEnvioBoleta` → `authenticate` + `sendEnvio`. Si tenías tu propia fachada sobre
  `provider/`, apúntala a esas funciones: no hay lógica que reponer, solo el orden.

## [0.4.2] — 2026-09-09

### Añadido
- **`docs/COMO_CONTROLA_EL_SII.md`** — la respuesta a la primera pregunta sensata que
  aparece cuando alguien ve un motor DTE abierto: si cualquiera puede usar cualquier
  software, dónde quedan los controles. Las cuatro puertas del protocolo (certificado,
  titular habilitado, RUT autorizado y cuota de folios), cada una con la referencia al
  código donde se puede verificar. La escribió un lector preguntándola en público.

## [0.4.1] — 2026-09-08

### Corregido
- **Una afirmación falsa en el README.** Decía que el motor está "certificado y
  autorizado por el SII". No es así, y contradecía la propia documentación del
  repo: el SII autoriza al **contribuyente**, no al software, y dejó de certificar
  programas hace años. Reescrito con lo que sí es verificable —que con este motor un
  contribuyente real recorrió el proceso completo para los 12 tipos— y de paso
  explicando el régimen, que es lo que necesita saber quien quiera emitir con él.

## [0.4.0] — 2026-09-08

Primera publicación como código abierto. El motor existía desde junio de 2026 y
lleva meses emitiendo en producción; lo nuevo es la licencia, no el código.

### Qué trae
- **Los 12 tipos del catálogo SII**: boleta 39/41, factura 33/34, factura de compra
  46, notas 56/61, guía 52, exportación 110/111/112 y liquidación-factura 43. Con
  este motor un contribuyente real recorrió el proceso de certificación del SII
  para todos ellos — el SII autoriza al contribuyente, no al software.
- Los **tres libros** (ventas, compras, guías), **cesión electrónica** (AEC/RPETC
  para factoring), **intercambio** con los acuses de la Ley 19.983, consulta del
  padrón de contribuyentes y solicitud de folios.
- **Representación gráfica** en PDF con timbre PDF417 en byte mode.
- Licencia **Apache 2.0** con concesión expresa de patentes, `NOTICE` con la
  procedencia de los esquemas XSD del SII —que no están cubiertos por esta
  licencia— y `TRADEMARKS.md`: la licencia cubre el código, no la marca.
- **Todos los símbolos exportados documentados** (297 de 297), así que la
  referencia que genera JSR explica cada uno en vez de mostrar firmas peladas.
- CI pública: type-check y los **290 tests** (162 motor · 43 provider · 85 PDF),
  todos offline.

### Lo que este motor no hace, a propósito
No persiste nada, no asigna folios de forma atómica, no custodia certificados y
no es multi-tenant. Las credenciales viajan por request. Eso lo hace auditable y
testeable sin infraestructura, y deja esas decisiones donde corresponde: en quien
lo opera.

---
title: "Codigos de barras y Digimarc"
aliases:
  - Barcode
  - Digimarc Barcode
  - Digital Watermarking
  - GS1 Barcode
  - Watermark Encoding
tags:
  - barcode
  - digimarc
  - RFID
date: 2026-06-08
---

# Codigos de barras y Digimarc

> [!warning] Uso responsable
> Esta nota documenta investigación defensiva sobre tecnologías de identificación automática (códigos de barras, marca de agua digital Digimarc, GS1) y su modelo de amenaza. El material es para análisis de formato, interoperabilidad e investigación propia. No debe usarse para falsificar etiquetas de producto, precios ni credenciales de terceros. Las pruebas deben realizarse solo con material propio, laboratorio o autorización explícita.

---

## Tabla de Contenidos

1. [[#Digimarc Barcode - Conceptos Fundamentales]]
2. [[#Encoders y Modos de Codificacion]]
3. [[#Testing de Lectura - Escenarios y Resultados]]
4. [[#Formatos de Codigo de Barras]]
5. [[#GS1 y Codificacion QR]]
6. [[#Watermarking Digital - Teoria]]
7. [[#Scanners y Hardware Utilizado]]
8. [[#Recursos y Referencias]]
9. [[#Troubleshooting]]

---

## Digimarc Barcode - Conceptos Fundamentales

> [!info] Que es Digimarc Barcode?
> Digimarc Barcode es una tecnologia de **marca de agua digital** (digital watermark) integrada en imagenes impresas que permite la lectura automatica por scanners compatibles sin necesidad de un codigo de barras visible tradicional. El patron se incrusta en la propia imagen del envase.

### Capacidades de Digimarc

Segun lo recopilado, Digimarc Barcode soporta:

| Tipo de Payload | Descripcion |
|---|---|
| **Recycling type** | Identifica el tipo de material para clasificacion en centros de reciclaje |
| **Print IDs** | Identificadores unicos de impresion |
| **Audio IDs** | Identificadores de audio (marcas de agua en audio) |
| **Secure Watermark ID** | Payloads de marca de agua segura |
| **Price** | Precio del producto |
| **Weight** | Peso del producto |
| **Count** | Cantidad |
| **Sell-by date** | Fecha de caducidad |
| **Variable measurement** | Medicion variable |

> [!tip] Uso en Reciclaje
> Digimarc Barcode permite especificar el **tipo de reciclaje** directamente en el envase, facilitando la clasificacion automatizada en centros de reciclaje.

### Digimarc en IDs y PIV

Se observo que Digimarc se propuso tambien para **identificacion personal (PIV)**:

- **Presentacion de Digimarc ID**: [NIST Card Conference - Durst/Digimarc (PDF)](https://csrc.nist.rip/card-technology/presentations/security-privacy/Durst-Digimarc-NIST-cardconf.pdf)
- **Propuesta para PIV**: [FIPS 201 Public Comments - Digimarc (PDF)](https://csrc.nist.gov/csrc/media/projects/piv/documents/fips201-public-comments/digimarc.pdf)

> [!warning] No confundir con RFID
> Digimarc Barcode es una marca de agua **optica/visual**, no es RFID ni NFC. Se lee con scanners de imagen (camara o laser). Relacion con [[RFID]]: ambos son tecnologias de identificacion automatica, pero usan principios fisicos distintos.

---

## Encoders y Modos de Codificacion


> [!info] Encoder Personalizado
> Se trata de un encoder **edge-aware, detail and contrast-preserving** de investigacion personal para Digimarc Barcode, desarrollado inicialmente en **Python** con planes de portar a **Rust** para el producto final.

### Modos de Encoding

#### 1. Trace Encoder

| Parametro | Valor de ejemplo | Descripcion |
|---|---|---|
| `contrast` | 0.25, 0.35, 0.55, 0.65 | Nivel de contraste aplicado |
| `budget` | 0112, 0123, 0220, 0350 | Presupuesto de modificacion de pixeles |

Imagenes generadas (ejemplos de pruebas de contraste, parametros en el nombre):
- trace, contrast 0.25, budget 0112
- trace, contrast 0.35, budget 0123
- very-low contrast 0.55, budget 0220
- low contrast 0.65, budget 0350

> [!todo] Imagenes pendientes
> Imagenes de pruebas de contraste para el Trace Encoder (adjuntos privados de comunidad — sustituir por material propio o autorizado).

#### 2. Perceptual Encoder

| Parametro | Valores | Descripcion |
|---|---|---|
| `strength` | s01, s02, s04, s06, s08, s12, s16 | Nivel de fuerza de la marca de agua |
| Variante | `perceptual`, `adaptive-perceptual` | Modo de codificacion perceptual |

**Niveles probados**:
- `perceptual` s01, s02, s04, s06, s08, s12, s16
- `adaptive-perceptual` s01, s02, s04, s06, s08, s12, s16
- `adaptive-perceptual-chroma` s2, s4, s6, s8

#### 3. Efficient Encoder

| Parametro | Valores | Descripcion |
|---|---|---|
| `strength` | s02, s03, s04, s06, s08, s12, s16 | Nivel de fuerza |
| Variante | `efficient`, `efficient-chroma` | Modo eficiente |

**Imagenes generadas** (pruebas cromaticas del modo efficient-chroma, niveles de fuerza s02-s08):
- efficient-chroma s02
- efficient-chroma s03
- efficient-chroma s04
- efficient-chroma s06
- efficient-chroma s08

> [!todo] Imagenes pendientes
> Imagenes de pruebas cromaticas del Efficient Encoder (adjuntos privados de comunidad — sustituir por material propio o autorizado).

#### 4. Aggromalk

| Variante     | Resultado      | Notas                |
| ------------ | -------------- | -------------------- |
| `malk-color` | **No lee**     | No funcional         |
| `aggromalk`  | **OK**         | Funcional en lectura |

### Resumen Comparativo de Encoders

| Encoder | Visibilidad a ojo | Lectura en pantalla | Lectura impreso | Notas |
|---|---|---|---|---|
| **Trace (contrast 0.25)** | Baja | re-encode de plataforma lo destruye | No probado directamente | El mas sutil |
| **Trace (contrast 0.35)** | Baja | Inconsistente, solo en puntos especificos | Funciona bien en B&W | Mejor en coordenadas especificas |
| **Trace (contrast 0.55/0.65)** | Baja-Media | B&W funciona bien | Funciona bien | Buen balance |
| **Perceptual** | Variable | No lee en pantalla (TC26) | Inicia lectura en s08 (zonas blancas) | Mejor rendimiento desde s12 |
| **Adaptive Perceptual** | Variable | No lee en pantalla (TC26) | Similar a perceptual | s12+ para tapas |
| **Efficient** | Baja (s06+), Media (s16) | s16 lee con esfuerzo | Inicia en s06 (zonas blancas) | Mejor rendimiento general; s12 inconsistente, s16Anywhere |
| **Aggromalk** | Alto | No reportado | Funcional | "Cranked-to-11" |

> [!tip] Flujo de Desarrollo
> En comunidad se ha documentado el uso de **Python** para prototipado rapido con asistencia de IA, con planes de portar el encoder final a **Rust** para rendimiento en produccion.

---

## Testing de Lectura - Escenarios y Resultados

### Metodologia de Testing

En un caso practico se realizaron tests exhaustivos con el **Zebra TC26** en multiples configuraciones:

| Variable | Configuracion |
|---|---|
| **Dispositivo** | Zebra TC26 |
| **Modo laser** | 1D (B&W puro, sensor monocromatico) |
| **Modo camara** | 2D (color) |
| **Floodlight** | ON / OFF |
| **Screen Display** | ON (hace parpadear luces para captura anti-reflejo) |
| **Picklist mode** | OFF para testsDigimarc (para evitar que lea cualquier barcode visible) |
| **Effort level** | 2 |
| **Superficies** | Pantalla (MacBook Pro, Dell), Impreso (laser printer) |
| **Distancias** | 4-12 pulgadas tipicas |

### Resultados Detallados por Superficie

#### Lectura desde Pantalla (Screen)

> [!warning] Lectura desde pantalla es extremadamente dificil
> La mayoria de las codificaciones **no son legibles desde pantalla** con el Zebra TC26. Se sospecha interferencia de moire y problemas de calibracion de color del monitor.

| Encoder / Strength | Pantalla (TC26) | Pantalla (DS82) | Notas |
|---|---|---|---|
| Trace 0.25 | No | No probado | re-encode de plataforma destruye el patron |
| Trace 0.35 | No consistente | Scans bien | DS82 desde ~12 pulgadas |
| Efficient s16 | Si, con esfuerzo | Scans bien | Visible a ojo, "se ve terrible" |
| Perceptual s01 | App Digimarc si (MacBook) | No probado | Solo la app oficial, no el scanner |
| B&W estandar (GS1 samples) | Si (8-12") | No probado | Los barcodes B&W tradicionales grandes si leen |
| Color (todas) | No | No probado | Ningun encoder de color funciona en pantalla con TC26 |
| Efficient s03 | Primero que funciona (moderado) | No probado | Requiere buen rendimiento |
| Efficient s08 | Buen rendimiento general | No probado | Apuntando a cualquier zona con reticle |

**Problemas identificados en pantalla**:
- El sensor de imagen del TC26 es **puro B&W** en modo laser
- Posible **interferencia de moire** entre patron Digimarc y pixeles de pantalla
- **Calibracion de color** del monitor afecta (monitores matte, no particularmente brillantes)
- **Floodlight** causa reflejos que empeoran lectura de pantalla
- Sin floodlight pero con iluminacion pasable (4000K, CRI alto): solo E12 y E16 funcionan

#### Lectura desde Impresion (Print)

| Encoder / Strength | Impreso (TC26) | Notas |
|---|---|---|
| Efficient s06+ | Si (zonas blancas) | Solo en secciones blancas del carton |
| Perceptual s08+ | Si (zonas blancas, sin tapa) | Solo secciones blancas, excluyendo tapa |
| Adaptive Perceptual s08+ | Si (zonas blancas, sin tapa) | Similar a perceptual |
| Perceptual/Adaptive s12 | Si (incluye tapa) | Inconsistente en tapa |
| Efficient s12 | Inconsistente | En cualquier zona |
| Efficient s16 | Si, anywhere | Mejor resultado general |
| Trace 0.35 | Si (coordenada especifica) | Funciona mejor en un punto muy especifico del impreso |
| Trace 0.55 / 0.65 | Si, bastante bien | Buen rendimiento en impresion B&W |
| "Last two pages" | Si, anywhere | Las paginas finales con encoding mas fuerte |

> [!tip] Zonas Blancas vs Color
> Los scannersDigimarc leen significativamente mejor en **zonas blancas** del envase. Las secciones con color o la tapa requieren niveles de fuerza mas altos (s12+).

#### Lectura en Modo Camara 2D (Color)

| Encoder | Strength | Resultado |
|---|---|---|
| Efficient | s12 | Si |
| Perceptual | s16 | Si |
| Adaptive | s16 | Si |

> [!info] Modo camara vs laser
> En modo camara 2D (color), se obtienen lecturas en E12, P16 y A16. El principal problema es el **enfoque de la camara**. Resultados limitados a zonas blancas. En imagenes B&W, se obtienen lecturas en contrast 0.35 en basicamente cualquier zona oscura.

### Hallazgos Especificos

- **Distancia optima de escaneo**: 4-10 pulgadas para impresion laser; ~7 pulgadas para pantalla
- **Posicion del scanner**: Mejor rendimiento en esquina inferior derecha vs inferior izquierda (en pantalla)
- **Floodlight**: Necesario para impresion en condiciones de baja luz; empeora lectura de pantalla
- **Sin floodlight con iluminacion 4000K**: Solo E12 y E16 escanean
- **El reticle** es solo el "area objetivo" pero el scanner puede leer fuera de el
- **Picklist mode** causa falsas lecturas si hay barcodes tradicionales visibles; desactivar para testsDigimarc puros

---

## Formatos de Codigo de Barras

### Code 128

Se elaboro una explicacion detallada de **Code 128**:

| Code Set | Rango | Caracteres | Uso |
|---|---|---|---|
| **128A** | ASCII 00-95 | 0-9, A-Z, codigos de control, FNC 1-4 | Control industrial |
| **128B** | ASCII 32-127 | 0-9, A-Z, a-z, especiales, FNC 1-4 | Texto general |
| **128C** | 00-99 | Dos digitos por punto de codigo, FNC1 | Numerico eficiente |

> [!info] Como funciona Code 128
> A pesar de su nombre, Code 128 no tiene 128 simbolos distintos. Cambia entre los tres code sets (A, B, C) usando puntos de codigo reservados:
> - Code 98 y 99 en A y B para cambiar
> - Code 100 en A y C para cambiar
> - Code 101 en B y C para cambiar
> El code set inicial se selecciona con el simbolo de inicio apropiado. El encoder **cambia de modo en medio** de la secuencia si es necesario para eficiencia.

### Otros Formatos Mencionados

| Formato              | Descripcion                                    | Contexto                                  |
| -------------------- | ---------------------------------------------- | ----------------------------------------- |
| **GS1-128**          | Code 128 con identificadores de aplicacion GS1 | Encontrado "in the wild"                  |
| **GS1 DataMatrix**   | Data Matrix con datos GS1                      | Ejemplo fotografiado                      |
| **Databar Expanded** | Formato GS1 para datos extendidos              | Ejemplo de Digimarc para receipt printers |
| **UPC-A**            | Codigo de barras universal estandar            | Ejemplo de Digimarc para receipt printers |
| **QR Code (GS1)**    | QR con datos GS1 codificados                   | Transicion de Tesco en UK                 |

### Codigos de Barras en IDs (AAMVA)

En comunidad se ha tratado el tema de los codigos de barras en documentos de identidad (IDs).

> [!info] Estandar AAMVA para IDs
> Para IDs en Estados Unidos, la referencia es el **AAMVA DL/ID Card Design Standard (2020)**: [https://www.aamva.org/assets/best-practices,-guides,-standards,-manuals,-whitepapers/aamva-dl-id-card-design-standard-(2020)](https://www.aamva.org/assets/best-practices,-guides,-standards,-manuals,-whitepapers/aamva-dl-id-card-design-standard-(2020))
> El **Annex D** es la seccion relevante para la codificacion de datos en el codigo de barras de la licencia de conducir.

---

## GS1 y Codificacion QR

### La Transicion a QR Codes

> [!info] Tesco - Primer supermercado UK con QR en toda una linea
> [Tesco becomes the first UK supermarket to transition an entire product range to QR codes powered by GS1](https://www.gs1uk.org/insights/news/Tesco-becomes-the-first-UK-supermarket-to-transition-an-entire-product-range-to-QR-codes-powered-by-GS1)
> Basicamente codifica el **UPC, fecha de caducidad y lote** en una URL que apunta al sitio web del minorista.

### Generacion de Codigos GS1 en QR

En comunidad se han mostrado ejemplos de como codificar GTIN (UPC) en QR:

- **Solo GTIN**: Se puede codificar el GTIN directamente en un QR
- **GTIN + campos adicionales**: Se pueden incluir multiples campos GS1

**Herramientas**:
- **Generador GS1 2D**: [https://gs1.github.io/2d-barcode-generator/](https://gs1.github.io/2d-barcode-generator/)
- **Demo movil**: [https://dalgiardino.com/mobile_demo/index.html](https://dalgiardino.com/mobile_demo/index.html)

### Detalles Tecnicos de QR

| Aspecto | Detalle |
|---|---|
| **Maximo GS1** | 48 caracteres |
| **Casi alcanzado** | Cuando manufacturer incluye serial number AI largo |
| **Multiples modos** | QR soporta multiples modos de codificacion en secuencia |
| **Optimizacion** | Cambiar entre modos (numeric, alphanumeric, byte) para eficiencia |

**Recurso para entender QR**: [QR Codes for humans](https://qr.blinry.org/) - buen walkthrough visual

> [!tip] Multiples modos de encoding en QR
> En comunidad se ha observado que el walkthrough de QR no cubre todos los modos de encoding (algunos tienen diferente numero de bits de longitud) y que no es obvio que se pueden tener **multiples codificaciones una tras otra**. Esto es util si codificas texto que tiene segmentos largos de numeros: puede ser mas eficiente usar multiples bloques que usar byte encoding solo para un caracter especial.

### Mandato USA para GS1

En comunidad se ha mencionado que hay **mandatos de EE.UU.** que requeriran a muchos fabricantes incluir:
- **GTIN**
- **Pack date** (fecha de empaquetado)
- **Lot #** (numero de lote)
- **Serial number** (numero de serie, via AI code)

---

## Watermarking Digital - Teoria

### Conceptos Fundamentales

Se elaboro una explicacion teorica detallada sobre **watermarking digital**:

> [!info] Imagenes como Espacio Multidimensional
> Es posible pensar en imagenes como **puntos en un espacio multidimensional**, donde un nivel "aceptable" de cambios forma una **esfera** (las diferencias no son perceptibles). La region de deteccion es generalmente un **umbral** donde cualquier cosa suficientemente fuerte es valida. Que el detector tenga fuerza ultra mega maxima **no dana nada**.
> La region aceptable termina siendo conceptualmente la interseccion de una esfera con un lado de un plano, y todo lo que esta mas alla.

### Transformaciones y Modelado Perceptual

1. **Promediado**: Promediar valores sobre toda la imagen para suavizar la distribucion
2. **Transformada de Fourier**: Multiplicar por un **modelo perceptual** donde:
   - Cosas mas visibles se ponderan **menos** (peso bajo)
   - Cosas menos visibles se ponderan **mas** (peso alto)
3. El watermarking se realiza en este espacio transformado y se combina con la imagen original

### Ruido Pseudorandom y Correlacion

> [!info] Tecnica de Ruido Pseudorandom
> Se usa **ruido pseudorandom** para hacer las marcas dificiles de ver pero permitir **correlacion** sobre toda la imagen. Si sumas o restas un tono a un pixel basado en un patron aleatorio, al recrear ese patron y alinearlo, terminas sumando donde debe sumar y restando donde debe restar.
> **Ejemplo**: Patron `[+, -, +, -, +]` aplicado a `[10, 10, 10, 10, 10]` produce `[11, 9, 11, 9, 11]`. Al recrear el patron y deslizarlo sobre la imagen fuente, obtienes +5 tonos de correlacion, o un promedio de **+1** cuando estan alineados.
> Si alimentas la **imagen original** (sin marca), las correlaciones se cancelan y el promedio es **0** (o **-1** si la fase esta invertida).

### Comparacion Local de Pixeles

Tambien es posible usar la tecnica de **"es este pixel mas brillante o igual o mas oscuro que sus vecinos"**. Esto produce un puntaje `+` o `-` utilizable para correlacion, haciendo que los tonos exactos **no importen realmente**.

### Recurso de Fourier Visual

- **Fourier Explorer**: [https://ejectamenta.com/imaging-experiments/fourifier/](https://ejectamenta.com/imaging-experiments/fourier/)
- *"everything is secretly fourier"*

---

## Scanners y Hardware Utilizado

### Dispositivos de Testing

| Dispositivo                        | Tipo                 | Modo                               | Notas                                     |
| ---------------------------------- | -------------------- | ---------------------------------- | ----------------------------------------- |
| **Zebra TC26**                     | Scanner movil / PDA  | Laser 1D (B&W) + Camara 2D (Color) | Dispositivo principal de testing          |
| **Zebra DS82**                     | Scanner presentacion | No especificado                    | Scans fine desde ~12 pulgadas             |
| **Zebra (modelo no especificado)** | Scanner              | No especificado                    | compro un par para testing                |
| **App Digimarc**                   | App movil            | Camara de smartphone               | Lee perceptual s01 desde pantalla MacBook |

### Detalles del Zebra TC26

| Caracteristica | Detalle |
|---|---|
| **Sensor 1D** | Imagen pura B&W (monocromatico) |
| **Sensor 2D** | Camara a color |
| **Floodlight** | Si, con opcion de parpadeo (screen display mode) |
| **Picklist mode** | Disponible (desactivar para testsDigimarc) |
| **Screen Display setting** | Hace parpadear floodlight y todas las luces para captura anti-reflejo |
| **Effort level** | Configurable (nivel 2 usado) |
| **Zoom** | Disponible pero no funciono bien para Digimarc |

### Scanners en Checkstands

> [!info] Iluminacion en puntos de venta
> Las estaciones de checkstand tradicionales iluminan principalmente con **luz roja**, lo cual causaria problemas similares a los encontrados en testing. Se esta viendo una transicion hacia scanners de **camara pura con luz blanca**.

---

## Recursos y Referencias

### Documentos Tecnicos

| Recurso | URL | Tipo |
|---|---|---|
| **RF_DIGIMARC.pdf** | Adjunto privado de comunidad — sustituir por material propio o autorizado | PDF tecnico sobre Digimarc |
| **Digimarc ID Presentation (NIST)** | [PDF](https://csrc.nist.rip/card-technology/presentations/security-privacy/Durst-Digimarc-NIST-cardconf.pdf) | Presentacion NIST |
| **Digimarc PIV Proposal** | [PDF](https://csrc.nist.gov/csrc/media/projects/piv/documents/fips201-public-comments/digimarc.pdf) | Comentarios FIPS 201 |
| **AAMVA DL/ID Standard 2020** | [AAMVA](https://www.aamva.org/assets/best-practices,-guides,-standards,-manuals,-whitepapers/aamva-dl-id-card-design-standard-(2020)) | Estandar IDs USA |
| **Digital Watermarking and Steganography (Libro)** | [ScienceDirect](https://www.sciencedirect.com/book/monograph/9780123725851/digital-watermarking-and-steganography) | Libro de referencia sobre watermarking |
| **Digital Watermarking and Steganography (PDF)** | [softouch.on.ca](https://www.softouch.on.ca/kb/data/Digital%20Watermarking%20and%20Steganography%202E.pdf) | PDF del libro de Cox et al. |

### Herramientas

| Herramienta | URL | Uso |
|---|---|---|
| **GS1 2D Barcode Generator** | [gs1.github.io](https://gs1.github.io/2d-barcode-generator/) | Generar codigos GS1 en QR/DataMatrix |
| **QR Codes for Humans** | [qr.blinry.org](https://qr.blinry.org/) | Tutorial visual de codigos QR |
| **Fourier Explorer** | [ejectamenta.com](https://ejectamenta.com/imaging-experiments/fourier/)) | Visualizacion de transformada de Fourier |
| **Digimarc Mobile Demo** | [dalgiardino.com](https://dalgiardino.com/mobile_demo/index.html) | Demo de lectura Digimarc en movil |

### Videos

| Recurso | URL |
|---|---|
| **Explicacion Digimarc** | [YouTube](https://www.youtube.com/watch?v=ehoXNvjB7zE) |

### Noticia Destacada

- **Tesco UK**: Primer supermercado en UK en transicionar toda una linea de productos a QR codes GS1 - [GS1 UK News](https://www.gs1uk.org/insights/news/Tesco-becomes-the-first-UK-supermarket-to-transition-an-entire-product-range-to-QR-codes-powered-by-GS1)

---

## Troubleshooting

### Problemas y Soluciones

| #   | Problema                                                | Solucion                                                                                                                                                                                       |
| --- | ------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | **re-encode de plataforma destruye el patron Digimarc** | Usar archivos **.zip** en vez de PNG directo . La plataforma convierte los negros a gris y re-comprime las imagenes.                                                                           |
| 2   | **Encoder de color no lee desde pantalla**              | Ningun encoder de color funciona bien en pantalla con el TC26. El sensor monocromatico y la interferencia de moire lo impiden. Usar B&W para tests de pantalla.                                |
| 3   | **Scan inconsistente en pantalla**                      | Activar **Screen Display** en el scanner (hace parpadear luces para captura anti-reflejo). Probar tambien sin floodlight.                                                                      |
| 4   | **Floodlight empeora lectura de pantalla**              | **Desactivar floodlight** para lectura desde pantalla. El floodlight causa reflejos que destruyen la lectura del patron. Solo E12/E16 funcionan sin floodlight pero con iluminacion ambiental. |
| 5   | **Encoder "malk color" no lee**                         | Usar **aggromalk** en vez de malk color. El malk color estandar no es detectado por el TC26.                                                                                                   |
| 6   | **Solo lee en zonas blancas**                           | Este es comportamiento esperado. Los scanners Digimarc funcionan mucho mejor en zonas blancas del envase. Aumentar la fuerza del encoder (s12+) para zonas de color.                           |
| 7   | **Mejor lectura en punto especifico del impreso**       | Posible problema de calidad de la impresion laser. Las impresoras laser tienen artefactos que pueden afectar la distribucion del patron en ciertas coordenadas.                                |
| 8   | **Picklist mode causa lecturas falsas**                 | **Desactivar picklist mode** para tests de Digimarc puro. El modo picklist lee cualquier barcode visible (GS1-128, UPC, etc.) y puede confundir los resultados.                                |
| 9   | **Falta de rendimiento en s02-s08**                     | Subir a **s12 o s16** para lectura confiable. Los niveles bajos solo funcionan en condiciones ideales (zonas blancas, buena iluminacion, impresion de alta calidad).                           |
| 10  | **Encoder lento en Python**                             | Portar a **Rust** para produccion. Python es aceptable para prototipado y experimentacion con IA, pero el encoder de produccion necesita mejor rendimiento.                                    |
| 11  | **Zoom no funciona para mejorar lectura**               | El zoom del scanner no ayuda con Digimarc. Ajustar **distancia** (4-12 pulgadas) y **angulo** en su lugar.                                                                                     |
| 12  | **Nada escanea en PDF desde pantalla**                  | Los PDFs de Digimarc muestra no escanean desde pantalla con el TC26. Problema de resolucion / anti-aliasing del visor de PDF. Imprimir para testing.                                           |

### Guia Rapida de Configuracion del Scanner

> [!tip] Configuracion recomendada para testing Digimarc
> 1. **Desactivar** Picklist mode
> 2. **Activar** Screen Display mode (si se lee desde pantalla)
> 3. **Floodlight**: ON para impresion, OFF para pantalla
> 4. **Effort level**: 2 (o el maximo disponible)
> 5. **Distancia**: 4-12 pulgadas
> 6. **Modo**: Probar tanto 1D (laser/B&W) como 2D (camara/color)
> 7. **Apuntar** a zonas blancas del envase para mejores resultados

---

## Apuntes Adicionales

### Sobre Compresion y Eficiencia

En comunidad se ha senalado la similitud entre la optimizacion de bandwidth en la web antigua y la eficiencia en codigos de barras:

> [!note] Observacion de comunidad
> En la epoca en que el ancho de banda era muy limitado, mantener todo ligero era una prioridad real de desarrollo. Una reflexion recurrente es cuanto de ese "arte" de la optimizacion se ha perdido al dejar de importar tanto, con descargas de juegos que hoy alcanzan decenas de GB.

Tambien se ha observado que los codigos de barras son lo suficientemente antiguos como para que no se quisiera realizar compresion complicada y costosa, por ser demasiado exigente para los microcontroladores de la epoca ("taxing on the old microcontrollers").

### Crosslinks

- [[RFID]] - Tecnologias de identificacion por radiofrecuencia
- [[Proxmark3]] - Herramienta principal para investigacion RFID/NFC
- [[NFC]] - Near Field Communication
- [[Watermarking Digital]] - Marcas de agua digitales
- [[GS1]] - Estandares globales de identificacion
- [[Code 128]] - Formato de codigo de barras
- [[QR Codes]] - Codigos de respuesta rapida
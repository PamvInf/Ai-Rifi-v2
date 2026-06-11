---
title: "DRM en consumibles RFID"
aliases:
  - DRM RFID
  - RFID DRM Xiaomi Dymo Bambu
  - DRM Proxmark3
  - DRM NFC Reverse Engineering
tags:
  - DRM
  - RFID
  - Xiaomi
  - Dymo
  - Bambu
  - Proxmark3
  - NFC
  - NTAG213
  - MifareClassic
  - ISO15693
  - ReverseEngineering
date: 2026-06-08
---

# DRM en consumibles RFID

> [!warning] Uso responsable
> Esta nota documenta investigación defensiva sobre sistemas RFID/NFC, stored value, DRM y modelos de amenaza. No debe usarse para manipular saldos, evadir pagos, clonar credenciales de terceros ni obtener beneficio económico. Las pruebas deben realizarse solo con material propio, laboratorio o autorización explícita.

Esta nota analiza, desde la perspectiva del **derecho a reparar** y del modelo de amenaza, cómo distintos consumibles (etiquetas, tóner, filtros, bobinas) usan RFID para vincular el consumible al dispositivo. El interés es entender la **debilidad de stored value client-side** y la **interoperabilidad** del consumible propio, no evadir la compra legítima de fungibles de terceros.

- Password documentado por defecto de los tags de la familia analizada: `12345678`

> [!info] Interoperabilidad: firmware modificado
> El proyecto **NiimBlue** ofrece firmware modificado que permite usar etiquetas genéricas en hardware propio. El contador de la etiqueta reside client-side, por lo que el dispositivo confía en un valor que la propia etiqueta declara: es una **debilidad de diseño de stored value client-side**, no una credencial validada en servidor.

---

## 10. Brady Labels - Etiquetas con ISO 15693

### 10.1 Tag

- **Texas Instrument Tag-it HF-I Plus** (ISO 15693)
- UID ejemplo: `<UID_EJEMPLO>`

### 10.2 Estructura de Datos Decodificada

| Bloque | Contenido | Interpretacion |
|--------|-----------|----------------|
| 2 | `05 1A 07` | Modelo de etiqueta: **5-423** (THT-5-423) |
| 3 | `<SERIAL_REDACTADO>` | Numero de serie del consumible (formato `Yxxxxxxx`) |

Los datos de recuento de etiquetas se almacenan en bloques especificos que cambian tras imprimir.

> [!info] Requiere tags magic ISO 15693
> Para clonacion completa se necesitan **tags magic ISO 15693** (UID modificable). Disponibles en Lab401 y AliExpress (buscar "icode sli slix compatible uid modifiable").

---

## 11. Xerox C60 - Toner con Chips ISO 14443B

### 11.1 Arquitectura del Sistema

- Protocolo: **ISO 14443B** (14B)
- Dos tipos de chips: version "padded" (con pads de test) y version "blob" (solo antena)
- El chip de seguridad esta bajo un blob de epoxi
- Existen variantes **Sold** vs **Metered** (diferentes patrones en dumps)
- Chips **WC4110 Type**: 5 o 7 pads

### 11.2 Lectura con Proxmark3

```
hf xerox info
```

> [!warning] Compatibilidad de chips
> No todos los chips de toner Xerox responden al comando `hf xerox info`. Los chips con blob negro (sin pads) frecuentemente no son detectados. Los chips mas nuevos (version metered) responden mejor.

### 11.3 Analisis de Firmware

- Firmware disponible en formato **PJL** ( Printer Job Language )
- Herramientas utilizadas: **binwalk**, **Ghidra**, **ImHex**
- Arquitectura del procesador: **PowerPC big endian** / **ARM** (multiple hits en binwalk -A)
- El firmware contiene Java, ZLIB comprimido, y scripts JavaScript
- Libreria Bouncy Castle Crypto detectada

| Herramienta | Uso |
|-------------|-----|
| `binwalk -Me` | Extraccion recursiva de firmware |
| `binwalk -A` | Deteccion de arquitectura |
| `binwalk -Y` | Deteccion de opcode ARM Thumb |
| Ghidra | Analisis de funciones y strings |
| ImHex | Analisis de entropia y hex |
| Radare2 | Analisis de firmware alternativo |

### 11.4 Estructura de Datos del Chip de Toner

Datos que cambian entre chip nuevo y chip "corrupto" (cero por ciento):
- Bloques `52-57`, `62-67`, `70-72`
- El patron `DB 3A DB 3A` indica toner **Metered**
- El toner **Sold** no tiene ese patron

### 11.5 Comando de Escritura Descubierto (2026)

```
ISO14443B_XEROX_WRITE_BLK = 0x31  // Write 4 bytes to block (main write)
```

Bloques afectados en la traza de escritura: 29, 30, 31, 33, 38, 40, 42, 43, 44, 45, 46, 47, 254, 255

> [!warning] Datos encriptados
> Algunos datos (ej: `0000FFFF`) necesitan estar **encriptados** antes de escribirse de vuelta. No todos los datos son texto plano.

### 11.6 Lectura via I2C (Chips con pads)

Para chips con pads de test (version con SOP8/TSSOP8):

- Identificar pads: VCC, GND, SDA, SCL
- Usar **resistencias pull-up de 4.7K - 10K** entre VCC-SDA y VCC-SCL
- Deteccion con Arduino/Raspberry Pi: `i2cdetect -y 1`
- Chip ST encontrado: **ST24C08WP** (EEPROM I2C de 8Kbit)

> [!info] Implicacion: stored value en EEPROM accesible (derecho a reparar)
> La EEPROM ST24C08WP es accesible vía clip SOP8 + programador EZP para lectura/análisis. Que el estado del consumible resida en una EEPROM legible y reescribible del propio cartucho evidencia una **debilidad de stored value client-side**: el dispositivo confía en un dato local en lugar de validarlo de forma robusta. Implicación defensiva: el binding consumible-dispositivo no debería descansar en un contador client-side trivialmente legible.

### 11.7 Analisis de contador client-side y remap

- Bloques cuyo valor codifica el contador de uso (cambian entre estado nuevo y agotado): **16, 62-67, 70-72**
- Se requieren dumps before/after para caracterizar qué campos representan el contador (análisis de formato)
- El remap entre modelos (C60 vs C70) causa error IOT mismatch — el binding está atado al modelo
- Proyecto de catálogo en desarrollo: `hf-xerox-library.py` + `xerox_data.json`

> [!warning] Riesgo de contador client-side
> Que el nivel de tóner resida en bloques reescribibles del chip del cartucho (en lugar de validarse server-side) es la debilidad central: el dispositivo confía en un valor declarado por el consumible. Documentado aquí como modelo de amenaza e implicación defensiva, no como receta para reutilizar consumibles de terceros.

---

## 12. Mitte Home - Filtros de Agua Propietarios con NTAG213

### 12.1 Descripcion

- Dispositivo **Mitte Home**: purificador de agua con filtros propietarios
- La empresa **quebro**, haciendo los dispositivos inutiles
- Tags: **NTAG213** con password
- Contador de botellas en paginas 28-29
- Paginas 0-16 lockeadas, paginas 17+ escribibles

### 12.2 Estado

- Se pueden leer dumps con Flipper Zero (tras unlock con password)
- **Flipper Zero NO puede escribir** en tags NTAG con password
- Se necesita un **Proxmark3** para escribir datos
- Proyecto en GitHub: https://github.com/Krangh1337/Mitte-Home/

---

## 13. Otros Dispositivos con DRM RFID

### 13.1 Roland Impresora Wide-Format - Bolsas de Tinta

- Tags NTAG en bolsas de tinta de impresoras Roland wide-format
- Se puede determinar si una bolsa esta usada o expirada leyendo el tag

> [!todo] Adjunto pendiente
> Existe un dump de ejemplo del tag de tinta Roland (`Roland_TR2_Ink_Tag.txt`) compartido originalmente como adjunto privado. Sustituir por una fuente publica o por el dump propio.

### 13.2 OCE Arizona - Tags de Tinta

- Tags de tinta para impresoras OCE Arizona, sin mucha informacion publica

### 13.3 Fuji/Xerox

- Soporte para tags RFID Fuji/Xerox anadido al repositorio de Proxmark3

### 13.4 XYZ Impresoras 3D

- Generador online de claves: https://nfckey.xyz/
- Soportado en `hf mfu pwdgen` de Proxmark3

### 13.5 SUPVAN Labeler

- Etiquetadora con DRM en NTAG (investigacion en curso, pendiente de validar)

### 13.6 Calentador de Incienso (Healthcare Device)

- Dispositivo que usa **MIFARE Classic 1K** para contar usos (contador client-side en la propia tarjeta del consumible)
- El campo "uso restante" reside en texto claro en la tarjeta -> **debilidad de stored value client-side**
- Metodologia de análisis de formato (sobre material propio): rellenar datos conocidos -> comparar dumps para determinar qué bytes representan el contador -> caracterizar el campo
- Implicación defensiva: el contador debería validarse server-side, no confiarse a un valor declarado por el consumible

### 13.7 Copykey HUID/QL88

- Chips clon MFC con KDF propietario
- QL88: UID siempre termina en `0x61`, patron `x0 xx 3x 61`
- HUID: patron diferente
- Ambos tienen **PRNG duro**
- Patrones de autenticacion:
  - QL88: `A0 B0 B0 A0 A0 B0 B0 A0 A1 B1 B1 A1 A1 B1 B1 A1 A1`
  - HUID: `A0 B0 B0 A0 A0 B0 B0 A0 A1 B1 B1 A1 A1 B1 B1 A1 A1 B1 A1 A1 B1 A1 A0`

### 13.8 Sparkular - Tarjetas de Efectos Especiales

- Tarjetas MIFARE Classic que almacenan client-side un temporizador de uso para máquinas de efectos especiales de conciertos
- El tiempo restante reside en la tarjeta -> **debilidad de stored value client-side** (mismo patrón que otros consumibles)
- Aparentemente vulnerables a ataque **SEN** (Static Encrypted Nonce), lo que facilita la recuperación de claves con herramientas estándar

### 13.9 Samsung / GE Frigorifico (2025)

- Frigorificos con filtros de agua DRM - posiblemente CryptoRF
- Videos: https://www.youtube.com/watch?v=9kPgZW8n2UE y https://www.youtube.com/watch?v=4iCTU0zPyEQ

---

## 14. Comandos Proxmark3 de Referencia

### 14.1 Comandos Generales

| Comando | Parametro(s) | Descripcion |
|---------|-------------|-------------|
| `hf 14a info` | - | Informacion del tag ISO 14443A |
| `hf 14a sniff` | `-rc` | Sniff comunicacion 14A (con raw crypto) |
| `hf 14a snoop` | - | Snoop (alternativa antigua) |
| `hf mf sniff` | - | Sniff especifico para MIFARE Classic |
| `hf mf autopwn` | - | Ataque automatico a MFC |
| `trace list` | `-t mf`, `-t 14a`, `-k file.dic` | Listar trazas con filtro |
| `hf tune` | - | Calibrar antena |
| `data load` | `-f dump.bin` | Cargar archivo de datos |
| `data save` | `-f output.bin` | Guardar datos |

### 14.2 Comandos NTAG / MIFARE Ultralight

| Comando | Parametro(s) | Descripcion |
|---------|-------------|-------------|
| `hf mfu info` | - | Informacion del tag NTAG/MFU |
| `hf mfu dump` | `-k <pwd>` | Dump completo (con password opcional) |
| `hf mfu restore` | `-f dump.bin` | Restaurar dump a tag |
| `hf mfu eload` | `-f dump.bin` | Cargar dump en memoria de simulacion |
| `hf mfu sim` | `-t 7`, `-t 2` | Simular tag (t7=NTAG, t2=Ultralight) |
| `hf mfu pwdgen` | `-h` | Generadores de password (incluye XYZ, etc.) |
| `hf mfu wipe` | - | Limpiar tag |

> [!tip] Simulacion NTAG216
> Proxmark3 no soporta directamente la emulacion de NTAG216. Para NTAG215 (amiibo) si funciona. Adaptar la simulacion requiere conocimientos de programacion del firmware. Si el lector no usa la memoria completa del NTAG216, los cambios necesarios son menores.

### 14.3 Comandos MIFARE Classic

| Comando | Parametro(s) | Descripcion |
|---------|-------------|-------------|
| `hf mf fchk` | `-k keys.dic` | Check rapido de claves |
| `hf mf dump` | `-k keys.bin` | Dump completo de MFC |
| `hf mf restore` | `-f dump.bin` | Restaurar dump MFC |
| `script run fm11rf08s_recovery` | `-y` | Recuperar claves de FM11RF08S (Fudan) |
| `mf_nonce_brute` | `<nonce>` | Brute force de nonce para MFC |

### 14.4 Comandos ISO 15693

| Comando | Parametro(s) | Descripcion |
|---------|-------------|-------------|
| `hf 15 info` | `-u <UID>`, `-*` | Informacion de tag ISO 15693 |
| `hf 15 dump` | `--ns` (no save) | Dump de memoria ISO 15693 |
| `hf 15 restore` | `-f dump.bin` | Restaurar dump ( puede causar segfault ) |
| `hf 15 wipe` | - | Limpiar tag ISO 15693 |

### 14.5 Comandos Xerox

| Comando | Parametro(s) | Descripcion |
|---------|-------------|-------------|
| `hf xerox info` | - | Informacion de chip de toner Xerox |

---

## 15. Troubleshooting

### 15.1 Problemas Generales de Proxmark3

| Problema | Solucion |
|----------|----------|
| **PM3 Easy con antena defectuosa** | Resultados de sniffing son garbage. Verificar con `hf tune` y `lf tune`. Considerar reemplazo del HW. |
| **Sniffing solo captura datos del tag, no del lector** | Usar `hf 14a sniff -rc` para sniffing MFC. Asegurar posicion correcta de la antena. Intentar colocar PM3 entre lector y tag. |
| **Emulacion no funciona en PM3 Easy 512K** | Memoria limitada puede no soportar todos los modos. Probar standalone sniffing mode. Si el equipo vino en caja abierta, podria estar defectuoso. |
| **Claves MFC no se recuperan** | Para chips Fudan FM11RF08S, usar `script run fm11rf08s_recovery -y`. Para otros, usar `hf mf fchk` con diccionario. |
| **`trace list` no muestra datos** | Usar filtro correcto: `trace list -t mf` para MFC, `trace list -t 14a` para 14A. Sin filtro puede no decodificar correctamente. |

### 15.2 Problemas de Antena y Sniffing

| Problema | Solucion |
|----------|----------|
| **No hay espacio para colocar PM3 entre lector y tag** | Considerar antena extensora con cable ribbon. O usar antenas expuestas (coils) de AliExpress. Forzar sensor de cierre de tapa. |
| **Sniffing devuelve 0 bytes** | Mal posicionamiento de la antena. Probar distancias diferentes. Colocar un tag real entre el lector y el PM3 como intermediario. |
| **PM3 no detecta tag pequeno** | Probar mas distancia ( counterintuitivo ). Antenas pequenas necesitan ajuste de distancia al campo. |
| **Seal de antena en impresoras** | Extraer el chip NFC del cartucho y pegarlo directamente al lector interno. Usar sensores de tapa anulados para simular cierre. |

### 15.3 Problemas Especificos de Tags

| Problema | Solucion |
|----------|----------|
| **Bloques lockeados no se pueden escribir** | Usar **magic tags** (UID modificable) para clonacion completa. Los bloques OTP no se pueden revertir en tags normales. |
| **Flipper Zero no puede escribir NTAG con password** | Flipper NO soporta escritura en tags NTAG protegidos con password. Usar Proxmark3 en su lugar. |
| **Clon falla al cambiar UID** | Necesitas un **magic tag** (Gen2/Gen4). Los tags normales tienen UID de solo lectura. Para NTAG213: buscar "UID changeable NTAG213". |
| **`hf 15 restore` causa segfault** | Bug conocido en algunos builds. Intentar escritura manual bloque por bloque con `hf 15 write`. |
| **`hf 15 wipe` falla con "command not supported"** | Tag con bloques lockeados. Solo se pueden wipear bloques desbloqueados. |
| **Chip de toner no responde a Proxmark** | Verificar tipo de chip (14B vs 13A). Probar `hf search` en modo auto. Chips con blob negro pueden tener protocolo diferente. |
| **Clon de tag funciona pero impresora da error de datos** | La impresora puede verificar correlacion UID/datos en bloques lockeados. Necesitas magic tag con UID coincidente, o descifrar el algoritmo de vinculacion UID. |
| **Impresora ignora tag reescrito** | La impresora puede cachear internamente los datos del tag. Probar en otra impresora para forzar re-lectura. |

### 15.4 Problemas de I2C / Hardware

| Problema | Solucion |
|----------|----------|
| **I2C no detecta chip** | Agregar resistencias pull-up de **4.7K - 10K** entre VCC-SDA y VCC-SCL. Verificar que las resistencias estan en paralelo con VCC, NO en serie. |
| **Resistencias pull-up en serie (incorrecto)** | Las pull-ups deben conectar VCC a SDA y VCC a SCL (paralelo al bus). No en la linea de datos. |
| **No se sabe que pad es VCC/GND/SDA/SCL** | Usar multimetro para identificar continuidad. Reversar el circuito PCB (2 capas). El pad con marcador "+" suele ser VCC. |
| **Chip atascado en socket** | Usar clip SOP8/TSSOP8 para lectura in-circuit. No forzar extraccion si es el unico ejemplar. |
| **Logica invertida en analizador logico** | Verificar que GND esta conectado correctamente. Sin GND como referencia, las senales se leen invertidas. |

---

## 16. Recursos y Enlaces

### 16.1 Repositorios GitHub

| Proyecto | URL | Descripcion |
|----------|-----|-------------|
| Xiaomi Modchip | https://github.com/Flamingo-tech/Xiaomi_air_purifier_modchip | Modchip hardware/software |
| Xiaomi RE | https://github.com/Flamingo-tech/xiaomi-air-purifier-reverse-engineering | Datos de filtros |
| free-dmo | https://github.com/free-dmo | DRM Dymo bypass |
| Bambu RFID Guide | https://github.com/Bambu-Research-Group/RFID-Tag-Guide | Documentacion RFID Bambu |
| OpenSpool | https://github.com/spuder/OpenSpool | Estandar abierto RFID filamento |
| X1Plus | https://github.com/X1Plus/X1Plus | Firmware modificado Bambu X1 |
| Mitte Home | https://github.com/Krangh1337/Mitte-Home/ | Analisis Mitte Home |
| HydraNFC | https://github.com/hydrabus/hydrafw/wiki/HydraFW-HydraNFC-v1-guide | Sniffer NFC alternativo |

### 16.2 Herramientas de Analisis

| Herramienta | Uso |
|-------------|-----|
| **binwalk** | Analisis y extraccion de firmware |
| **Ghidra** | Ingenieria inversa de firmware |
| **ImHex** | Editor hex con analisis de entropia |
| **Radare2** | Analisis de firmware alternativo |
| **CyberChef** | Operaciones con datos (inflate ZLIB, etc.) |
| **PulseView** | Analisis de logica (analizador logico) |
| **Logic2** (Saleae) | Software alternativo para analizadores logicos |

### 16.3 Hardware Recomendado

| Dispositivo | Uso | Precio aprox. |
|-------------|-----|----------------|
| **Proxmark3 RDV4** (con bateria + BT) | Herramienta principal | ~$100-150 USD |
| **Proxmark3 Easy** | Version economica (512K limitado) | ~$40 USD |
| **Chameleon Tiny** | Clonacion rapida (limitado) | Variable |
| **Flipper Zero** | Lectura basica (no escritura NTAG con pwd) | ~$169 USD |
| **HydraNFC/HydraBus** | Sniffing en tiempo real | ~$60-80 USD |
| **Analizador logico** (clon Saleae) | Depuracion via pads | ~$10-20 USD |
| **Arduino/RPi** | Lectura I2C de chips con pads | ~$5-35 USD |
| **EZP Programmer** | Programacion de EEPROM via clip | ~$15-30 USD |
| **Clip SOP8/TSSOP8** | Lectura in-circuit de chips | ~$2-5 USD |

### 16.4 Tags Magic Recomendados

| Tipo | Donde conseguir |
|------|-----------------|
| **Magic NTAG** (UID modificable) | AliExpress, Lab401 |
| **Gen4 Ultimate Magic Card** | Lab401, AliExpress |
| **ISO 15693 Magic** (ICODE SLI/SLIX compatible) | https://lab401.com/products/icode-sli-slix-compatible-uid-modifiable |
| **CUID** (MFC Gen2) | AliExpress |
| **QL88/HUID** | AliExpress (buscar "sak88-ic", "cpuk-x") |

### 16.5 Videos Relevantes

| Titulo | URL |
|--------|-----|
| Bambu RFID dump | https://www.youtube.com/watch?v=ah7dm-dtQ5w |
| EEVblog - Dymo 550 DRM | https://www.youtube.com/watch?v=hwggIw2HQuQ |
| Sonicare reverse engineering | https://youtu.be/EPytrn8i8sc |
| Makita batteries protocol | https://www.youtube.com/watch?v=T68isEgWwvk |
| Bambu overview | https://www.youtube.com/watch?v=j-nWRzUW-fQ |
| Samsung/GE fridge DRM 1 | https://www.youtube.com/watch?v=9kPgZW8n2UE |
| Samsung/GE fridge DRM 2 | https://www.youtube.com/watch?v=4iCTU0zPyEQ |
| Long range NFC antenna mod | https://www.youtube.com/watch?v=_D2GUi7FV5M |

### 16.6 Foros y Comunidades

| Recurso | URL |
|---------|-----|
| Proxmark3 Forum (hilo Xiaomi/GE) | http://www.proxmark.org/forum/viewtopic.php?id=7806 |
| EEVblog (Dymo 550 DRM) | https://www.eevblog.com/forum/reviews/dymo-550-thermal-printer-drm-hacking/ |
| Foro Proxmark3 (general) | https://www.proxmark.org/forum/ |
| Xerox Toner Patent | https://patents.google.com/patent/US8532506B2/en |
| Xerox Supplies Authentication | https://www.xerox.com/en-us/printer-supplies/toner-cartridge-authentication |

---

> [!info] Notas finales
> - La investigacion de DRM RFID es un esfuerzo comunitario continuo
> - Muchos sistemas usan KDF basados en UID: si puedes sniffear el password para un UID, puedes revertir el algoritmo
> - Los chips Fudan (FM11RF08S) usados en Bambu son vulnerables al ataque de clave estatica
> - El patron one-bit (simular UIDs con un solo bit cambiado) es la tecnica estandar para revertir KDFs
> - Siempre verificar si la impresora/lector cachea datos internamente antes de asumir que el tag fue rechazado
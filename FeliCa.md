---
title: FeliCa - Sony NFC Technology
aliases:
 - Felica
 - FeliCa Standard
 - FeliCa Lite
 - FeliCa Lite-S
 - NFC-F
 - JIS X 6319-4
 - ISO 18092 NFC-F
tags:
 - FeliCa
 - Sony
 - HF
 - NFC
 - Proxmark3
date: 2026-06-08
---

# FeliCa - Sony NFC Technology

> [!warning] Uso responsable
> Esta nota documenta investigación de seguridad, análisis técnico y modelos de amenaza sobre sistemas RFID/NFC de pago y transporte. Úsala solo en laboratorio, hardware propio o entornos con autorización explícita. No debe usarse para manipular saldos, evadir pagos, clonar credenciales de terceros ni obtener beneficio económico, ni sobre sistemas ajenos, activos o en producción.

- Requiere bearer token (no público)
- Basado en nfcpy, compatible con lectores como Sony RC-S380, ACS1552U, PN532

### 6.4 Articulo de Disclosure

```
https://blog.nyaa.ws/2026/02/regarding-the-disclosure-of-a-felica-vulnerability/
```

### 6.5 PoC Notable

- PoC con balance de tarjeta establecido al maximo valor `uint16_t`
- El standard de "railroad cybernetics" especifica el tipo AMOUNT como `uint16_t`

---

## 7. Investigacion publica sobre brute force DES en FeliCa

Se ha divulgado publicamente investigacion sobre vulnerabilidades criptograficas en FeliCa (material original ya retirado de internet). Esta seccion documenta por que el uso de DES en FeliCa antiguo es una debilidad: el cifrado DES de 56 bits es vulnerable a fuerza bruta con hardware moderno (GPUs), y la ausencia de proteccion anti-replay en ciertos despliegues permite reutilizar transacciones capturadas. Se describe el alcance del PoC publicado, no un procedimiento para reproducirlo.

> [!warning] Uso responsable
> Analisis de seguridad. Solo sobre hardware/credenciales propios o con autorizacion (pentest); sobre sistemas ajenos es ilegal. No reproducir el replay/PoC de saldo contra maquinas expendedoras u otros sistemas de terceros.

### 7.1 Investigacion original

- Demostracion de ataques MITM en tarjetas FeliCa (~2022)
- **Replay attack** en una maquina expendedora (vending machine)
- **Brute force de claves DES** usando GPUs
- La tarjeta tenia IDt (Issue Type?) con valores en cero, facilitando un known-plaintext attack

**Estado:** documentado publicamente; observado experimentalmente segun la divulgacion original.

### 7.2 Divulgacion posterior

- La vulnerabilidad antigua corresponde a un replay attack contra una maquina expendedora.
- Posteriormente se reporto publicamente el hallazgo de una vulnerabilidad nueva en FeliCa (disclosure en blog publico, 2026; ver enlace en la seccion 6.4).

---

## 8. Amusement IC Cards (AIC)

### 8.1 Descripcion

Las AIC son tarjetas FeliCa Lite-S (RC-S966, IC `F1`) usadas en arcades japoneses.

| Fabricante | Sistema | DFC conocido |
|---|---|---|
| Bandai Namco | Banapassport | - |
| Konami | Aime / e-amusement | - |
| Sega | - | - |
| Taito | NESiCA | `0079` (NESiCA) |

### 8.2 Analisis del formato de escritura de AIC

El interes de seguridad aqui es el **formato de provisioning** y por que algunos esquemas AIC son debiles: Konami/Sega registran tarjetas FeliCa vacias basandose unicamente en el Card ID (sin verificar contenido cifrado), lo que ilustra una validacion debil del lado del lector. El comando `wrbl` se muestra a efectos de analisis del formato de bloque, no como receta de clonacion.

> [!warning] Uso responsable
> Analisis de seguridad. Solo sobre hardware/credenciales propios o con autorizacion (pentest); sobre sistemas ajenos es ilegal.

**Comando de escritura (analisis de formato):**

```
hf felica reader # obtener IDM
hf felica wrbl --sn 01 --scl 0900 --bn 01 --ble 8000 -d <16_bytes_data>
```

> [!info] Detalles AIC
> - Konami/Sega registran tarjetas FeliCa vacias basandose solo en el Card ID
> - Taito y Bandai Namco requieren datos en el bloque 00 (S_PAD0)
> - El bloque 00 contiene datos de identificacion AIC cifrados
> - Es necesario cifrar los datos con el algoritmo conocido antes de escribir
> - Tambien establecer DFC (Data Format Code), almacenado en bloque `0x0082`

### 8.3 DFC de AICs

```
NESiCA block 82: ID Block, IDd: 0x012e4cd69a8f7184 DFC: 0x0079
```

### 8.4 e-amusement y HCE-F

- e-amusement acepta HCE-F (Host Card Emulation - FeliCa) incluso sin leer S_PAD0
- AIME verifica el System Code contra tipos conocidos (Lite-S, Suica, Osaifu Keitai), rechazando HCE-F

---

## 9. Japan Transit IC Cards (CJRC)

### 9.1 Welcome Suica

- Tarjeta temporal para turistas (28 dias de validez)
- Contiene 3 System Codes: CJRC (`0003`), custom (`86A7`), Common Area (`FE00`)
- IC Type: `31`, ROM: `02` (segunda generacion)
- Estructuralmente diferente de Suica normal

### 9.2 Suica Gen1 (2004, RC-S830)

- IC code `00`, ROM `02`
- Tiene un servicio RW `0900` en el Root Area (inusual, no presente en Gen2+)
- Lectura en offset 0 da error de bloque

### 9.3 CJRC Tap Status

El servicio `0x108f` (Service #66) "CJRC ticket gate history":

| Byte | Estado |
|---|---|
| `A0` | Tapped in |
| `C0` | Tapped in (commuter pass) |
| `20` | Tapped out |
| `40` | Tapped out (commuter pass) |
| `00` | Record cleared / nunca usado |

### 9.4 Tarjetas Regionales y Suica 2-in-1

- Las "Suica+" cobranded son funcionalmente identicas a Suica normal
- No utilizan features SD2 a pesar de lo que dice Wikipedia
- La unica diferencia es un par de servicios adicionales con formato identico entre variantes
- Codigo de precio: CIP prefix en uno de los servicios correlaciona con subtipo

### 9.5 Suica+ IC Codes por Emisor (datos documentados en comunidad)

| Tarjeta | IC Code | Chip |
|---|---|---|
| AOPASS | `0631` | RC-S114 |
| Hayakaken Ginko (Yellow) | `0531` | RC-S114 |
| Kitaca | - | RC-S114 |
| manaca ustar | - | RC-S114 |
| Nimoca | - | RC-S114 |
| PASMO | - | RC-S114 |
| Sugoca | - | RC-S114 |
| Suica Gen5 / Welcome | `0631` | RC-S114 |

---

## 10. Octopus Card (Hong Kong)

### 10.1 Generaciones de Octopus

| IC | ROM | Tipo | Notas |
|---|---|---|---|
| `00` | `01` | SEAC (pre-FeliCa) | Gen1, no detectable por NFC en telefono |
| `01` | `01` | RC-S915 | Pre-2017, vulnerable a CVE |
| `20` | `01` | RC-S962 | Octopus + SZ Tong, Octopus + Lingnan |
| `24` | `02` | WatchData | Lingnan T-Union, SZ Tong T-Union, Turista Child. No AES. No SearchServiceCode. |
| `32` | `03` | - | Turista Adulto |
| `38` | `02` | - | Diseno negro "nuevo" |
| `3B` | `04` | Dual NFC-A/NFC-F | Octopus + T-Union en un solo chip. Exchange rate feature. |
| `16` | `01` | Apple Wallet | - |

### 10.2 Octopus + T-Union (IC `3B`)

- **Dual interface**: NFC-A + NFC-F en un solo chip
- El applet NFC-A puede retirar CNY equivalente en HKD
- El balance se almacena en el applet FeliCa
- Ambas interfaces interactuan entre si

### 10.3 Transacciones Octopus

**Primera lectura (obtener serial):**
```
REQUEST_SERVICE -> AUTH_DES_1 -> AUTH_DES_2 -> READ
```

**Segunda lectura (pago):**
```
REQUEST_SERVICE -> AUTH_DES_1 -> AUTH_DES_2 -> READ -> WRITE
```

**Nodos usados en autenticacion:**

| Nodo | Descripcion |
|---|---|
| `FFFF` | System Node |
| `0000` | Root Area |
| `0008` | Serial Area |
| `0810` | Random Service |
| `1001` | Purse Service |
| `0802` | Random Service |
| `0803` | Random Service |
| `0C04` | Cyclic Service |
| `0809` | Random Service |

### 10.4 Octopus API Client (Java)

- Cliente Java modificado de la applet oficial de Octopus
- Usa `javax.smartcardio` para enviar APDUs raw
- System code `8008` enviado en comando POLLING para activar express mode en iPhone
- Comando de polling: `0xFF 0x00 0x00 0x00 0x09 0xD4 0x4A 0x01 0x01 0x00 0x80 0x08 0x00 0x01`
- Compatible con lectores ACR122 basados en PN532
- Funciona en Linux con pcscd
- AID del applet Octopus SIM: `A0 00 00 05 50 00 01 01`

### 10.5 DLL de POS Octopus

Encontrada en VirusTotal con exports relevantes:
- `_ActionCheck`, `_ActionUpdate`, `_AddValue`, `_Deduct`, `_Poll`, `_PollEx`
- `_PollandDeduct`, `_ReadLoyal`, `_WriteLoyal`, `_PIN`, `_EncodeKMBPassAndDeduct`
- KMB = operador de autobuses

### 10.6 SEAC (Sony Encryption Algorithm C)

- Pre-release de FeliCa
- Cryptografia propietaria diferente
- System Code `0101`
- Octopus Gen1 usa SEAC
- No detectable por lectores NFC estandar (requiere polling directo con System Code)
- No responde a wildcard polling `FFFF`

---

## 11. FeliCa Pocket, Free Area y PIN

### 11.1 FeliCa Pocket

Sistema en Common Area (`FE00`) que permitia a terceros leer/escribir datos:
- Funcionaba en dispositivos mobiles 2004-2010
- Operaciones autorizadas por PIN del usuario
- Estructura: Pocket Capabilities (`4B39`), Pocket Directory (`8B39`), Pocket Data (`C939`)

### 11.2 Free Area / Open Area (System `80CD`)

- Similar a FeliCa Pocket pero sin necesidad de licencia
- Formato en "slots" con 3 servicios: CPID, PIN protection, issuer data
- Requerido confirmacion con PIN por el usuario

### 11.3 FeliCa PIN

- Referencias a PIN encontradas en Osaifu-Keitai para tarjetas **iD** (credito)
- Servicios relevantes: `E840`, `6841`, `2A41`, `AA41`
- Flujo: la app lee el servicio para verificar si PIN esta habilitado, luego escribe datos PIN al servicio. Si hay error de escritura, PIN incorrecto.
- iD y QuicPay usan verificacion online para transacciones de alto valor, no PIN offline

### 11.4 DFC (Data Format Code)

- Almacenado en la segunda mitad del bloque `0x0082`
- Escrito por Sony en el momento de emision
- No modificable despues

| DFC | Producto |
|---|---|
| `0000` | Default (HK MTR, Dhaka MRT, Jakarta KMT, HCMC Metro) |
| `0077` | EneKey |
| `0079` | NESiCA (Taito) |

---

## 12. Mobile FeliCa y Osaifu-Keitai

### 12.1 Generalidades

- **Osaifu-Keitai**: implementacion de Mobile FeliCa en telefonos japoneses
- Disponible en todos los Pixel phones (applet FeliCa pre-cargado)
- Bloqueado por check de modelo japones en NFC stack (removible con root)
- Una vez activado, funciona incluso despues de re-lock del bootloader
- Android 15 permite habilitar/deshabilitar modos NFC especificos en listen mode

### 12.2 Versiones Mobile FeliCa

| Version | Dispositivo | Encryption ID | Notas |
|---|---|---|---|
| V4.0 | Apple Wallet | DES56 | Menos comandos soportados |
| V4.1 | Osaifu-Keitai (Android) | DES112 | Mas comandos que Apple |
| - | Pixel | - | Applet no borrado al unlock bootloader |

### 12.3 DOCOPY Machine

Dispositivo en tiendas Docomo que puede:
- Provisionar Osaifu-Keitai en un dispositivo
- Nuke datos de Osaifu-Keitai (para reventa)
- Migrar datos entre dispositivos
- Evacuar datos a USB/CD para restauracion posterior

> [!info] Posible bypass de region
> La maquina DOCOPY comunica via RF directamente con el Secure Element, sin pasar por el OS. Podria activar FeliCa en Pixels no-japoneses si el applet esta presente.

### 12.4 Credit Cards en Mobile FeliCa

- Apple Wallet: instancia separada del applet por tarjeta
- Osaifu-Keitai (Android): todas las tarjetas en la misma area, diferenciadas por servicio
- iD usa servicio "general" que almacena indice del servicio activo
- Solo `SLOT_1` y `SLOT_2` hardcoded, pero posible mas slots

### 12.5 Pixel 11 (leak 2026)

- Filtraciones confirman que modelos ROW (Rest of World) tendran FeliCa oficialmente
- Basado en model numbers encontrados en Android 17 PixelNfc

---

## 13. Protocolo FeliCa - Comandos Avanzados

### 13.1 Comandos de Autenticacion

| Comando | Version | Notas |
|---|---|---|
| `AUTH_DES_1` | V1 | Requiere al menos 1 Area + 1 Service como campos separados |
| `AUTH_DES_2` | V1 | Completa autenticacion DES |
| `AUTH_AES_1` | V2 | Permite cualquier nodo (area o servicio) |
| `RequestServiceV2` | - | Retorna EncryptionIdentifier |

> [!info] EncryptionIdentifier
> Valores retornados por RequestServiceV2:
> - DES56: dispositivos Apple Wallet
> - DES112: Osaifu-Keitai V4.1
> - `41`/`43`: AES+DES cards
> - `4F`: AES-only cards

### 13.2 Comandos de 2 Bytes (Wired/Mobile)

Codigos de 2 bytes observados en comunicaciones wired (mobile FeliCa interna):

| Codigo | Funcion |
|---|---|
| `C817` | Posible "reset" |
| `C811` | Alternativa wired de AUTHENTICATE |
| `C819` | Operacion cifrada (posible READ) |
| `C812` | Operacion cifrada (posible WRITE) |
| `C200` | ENCAPSULATION_COMMAND_CAPDU_DATA |
| `C201` | ENCAPSULATION_COMMAND_CAPDU_DATA_CHAINED |
| `C210` | ENCAPSULATION_COMMAND_RW_ACK |
| `C220` | ENCAPSULATION_COMMAND_NACK |
| `A8` | Suspender/reanudar comunicacion FeliCa (via ISO7816) |

### 13.3 Comandos de Emision (Issuance)

Variantes AES codificadas como `(DES variant) - 0x30`:

| DES | AES | Funcion |
|---|---|---|
| `0x82` | `0x52` | REGISTER_AREA |
| `0x84` | `0x54` | REGISTER_SERVICE |
| `0x8E` | `0x5E` | COMMIT_REGISTRATION |

### 13.4 Comandos Nuevos (Manual v2.31, Jun 2026)

| Comando | Descripcion |
|---|---|
| Delete Key | Eliminar clave |
| Disable Issuance | Deshabilitar emision |
| Set Diversification Code | Establecer codigo de diversificacion |
| Request Product Information | Nombre oficial de "Request Platform Information" |

### 13.5 Comandos Especiales

- **ECHO**: Comando de 2 bytes (prefijo `F000`), soportado por FeliCa Lite (72 bytes max) y Mobile (252 bytes max)
- **Get Secure Element Info** / **Get Hardware Information** / **Get Platform Information**: Retorna version OS FeliCa, fechas, batch info. No soportado por Lite/Lite-S. SD2 contiene componente aleatorio (posible originality check)
- **Diagnose**: Retorna ceros, significado incierto

### 13.6 MAC Mode (SD2)

Usado en KAI Kommuter (Jakarta):
- `Internal Authentication and Read` + `External Authenticate and Write`
- Reduce comandos de 4 (auth1, auth2, read, write) a 2
- Aumenta velocidad de transaccion

### 13.7 Status1 Format

- Tarjetas fisicas: Status1 usa **bit-mask** de 8 bits para indicar bloque problematico
- Dispositivos mobiles: Status1 usa **indice**
- No hay forma oficial de detectar cual formato usa (excepto IC code)
- Workaround: solicitud de lectura con bloque 127/255 en posicion 3; indice devuelve `0x03`, bit-mask devuelve `0x04`

---

## 14. FeliCa Tool (Android App)

### 14.1 Descripcion

App Android de kormax para analisis avanzado de tarjetas FeliCa.

- **Repositorio**: https://github.com/kormax/felica-tool
- **Requiere**: Android 12+
- **Lenguaje**: Kotlin (parcialmente generado con AI)
- Detecta servicios, bloques, tipos de tarjeta automaticamente
- Exporta resultados en JSON y communication trace
- Tiene "privacy mode" (mascara datos identificables)
- Base de datos de nodos: `nodes.json` (declarativa, actualizable sin recompilar)

### 14.2 Versiones

| Version | Cambios |
|---|---|
| `0.18.0` | Scanning basico |
| `0.19.0` | Mejoras de deteccion |
| `0.20.0` | Icono propio, deteccion QuicPay (ANA, Speedpass), LuLuCa, probing de nodos auth |

### 14.3 Deteccion de Servicios

- Compara arbol de nodos contra base de datos JSON
- Matching por REGEX en datos de bloque (incluyendo DFC de FeliCa Lite)
- Deteccion block-data-based para diferenciacion de sub-tipos
- Servicios reconocidos en FeliCa Lite: Aime, Konami, Bandai, Enekey

---

## 15. Lectores Sony RC-Serie

### 15.1 Modelos

| Modelo | Tipo | Interno | Notas |
|---|---|---|---|
| **RC-S310** | Lector | Sony custom silicon | Antena sobre foam. Frame format similar a TAMA (PN5XX). |
| **RC-S320** | Lector | Sony custom silicon | Similar al 310. |
| **RC-S330** | Lector | Basado en NXP | Protocolo casi identico a PN series, sin "extended" frame. Marcado como Sony externamente. |
| **RC-S380** | Lector (personal) | - | EOL. Soportado por nfcpy. USB mini-B. Problemas comunes de soldadura USB. |
| **RC-S300** | Lector (personal, actual) | - | Micro-USB. Sin tornillos (clips plasticos). Mejor calidad de fabricacion. Soportado por pcscd en Linux. |
| **RC-S300/S1** | Lector (business) | - | Version comercial del S300. Confirmado funcionando con pcscd. |
| **RC-390** | Lector Bluetooth | - | Diseno peculiar con Bluetooth |
| **RC-660** | Lector | - | Modelo mas grande |

### 15.2 Evolucion del Protocolo

- RC-S310/320 usaban silicon custom Sony con formato de frame similar al TAMA de NXP
- RC-S330+ usa protocolo NXP PN-series (posible licencia o inspiracion cruzada)
- RC-S300 simplifica todo: sin tornillos, clips plasticos, diseno unificado

---

## 16. nfcpy y FeliCa Libraries

### 16.1 nfcpy

- Libreria Python para NFC
- Soporta FeliCa via lectores Sony RC-S380, ACS1552U, PN532
- **NO funciona con PCSC** (usa CCID/libusb directamente)
- En Windows requiere Zadig para driver USB generico
- En macOS compite con el daemon PCSC del sistema

> [!tip] Lectores compatibles con nfcpy
> Lista completa: https://nfcpy.readthedocs.io/en/latest/overview.html

### 16.2 FeliCaLibrary (Sony)

- DLL de Sony: `C:\Program Files\Common Files\Sony Shared\FeliCaLibrary`
- `felica.dll` util para debugging
- Firmware de lectores Sony completamente cifrado (incluyendo PaSoRi)
- Binarios disponibles en: https://www.felicatech.org/mobile/usage_agree_rw_serial.html

### 16.3 Proyectos Relevantes

| Proyecto | URL | Descripcion |
|---|---|---|
| nfcpy PR #258 | https://github.com/nfcpy/nfcpy/pull/258 | Comandos FeliCa adicionales por soltia48 |
| felica-dumper | https://github.com/soltia48/felica-dumper | Dump de tarjetas FeliCa |
| suica-viewer | https://github.com/soltia48/suica-viewer | Visualizador Suica con servidor de claves |
| felica-tool | https://github.com/kormax/felica-tool | App Android de analisis |
| unlock-felica-pixel | https://github.com/jjyao88/unlock-felica-pixel | Desbloqueo FeliCa en Pixels no-JP |
| MetroDroid | - | App Android, parsing de estaciones CJRC |
| Metroflip | - | App Flipper Zero para transporte |

---

## 17. Crosslinks y Recursos Externos

### 17.1 Documentacion Oficial Sony

| Recurso | URL |
|---|---|
| FeliCa Lite-S Manual | https://www.sony.net/Products/felica/business/tech-support/data/fls_usmnl_1.4e.pdf |
| FeliCa Lite-S Station Manual | https://www.sony.net/Products/felica/business/tech-support/data/fls_stmnl_1.2e.pdf |
| FeliCa Card User Manual v2.31 (JP) | (adjunto privado — sustituir por fuente publica o material propio) |
| FeliCa Technology Code Descriptions | https://www.sony.co.jp/en/Products/felica/business/tech-support/data/M619_FeliCaTechnologyCodeDescriptions_1.6e.pdf |
| Sony FeliCa Vulnerability Advisory | https://www.sony.co.jp/Products/felica/business/information/2025001.html |
| FeliCa Export Control List | (adjunto privado — sustituir por fuente publica o material propio) |

### 17.2 Recursos de la Comunidad

| Recurso                                  | URL                                                                                                          |
| ---------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| IC Chips Card Database                   | https://nullablevoidptr.github.io/nfcf-info/IC-chips/card/                                                   |
| Octopus en Japan IC Cards                | https://aruarian.dance/blog/japan-ic-cards/                                                                  |
| Security Analysis Octopus (PDF)          | (adjunto privado — sustituir por fuente publica o material propio)                                                           |
| FeliCa Wired Traces (kormax)             | (adjunto privado — sustituir por fuente publica o material propio)                                                           |
| Traces de investigacion DES FeliCa       | (adjunto privado — sustituir por fuente publica o material propio)                                                           |
| FeliCa Product Export Control List (PDF) | (adjunto privado — sustituir por fuente publica o material propio)                                                           |
| Smart Card News June 1995 (SEAC)         | (adjunto privado — sustituir por fuente publica o material propio)                                                           |
| JP IC Card Research Paper                | https://www.jstage.jst.go.jp/article/ieiej/31/6/31_408/_pdf/-char/ja                                         |
| FeliCa Vulnerability Disclosure (blog)   | https://blog.nyaa.ws/2026/02/regarding-the-disclosure-of-a-felica-vulnerability/             |
| Octopus DLL Analysis                     | https://www.virustotal.com/gui/file/bbac893f477c9a60bd31c679d3c7e9ce9e7433e64d2d8228930ef940ab7e3c4b/details |
| Octopus GitHub                           | https://github.com/caiguanhao/octopus/                                                                       |
| KAI Kommuter FeliCa Case Study           | https://www.sony.co.jp/en/Products/felica/casestudy/article/kci.html                                         |

### 17.3 Crosslinks Internos

- [[Proxmark3]] - Herramienta principal
- [[MIFARE]] - Alternativa western a FeliCa
- [[NFC-F]] - Protocolo NFC Tipo F
- [[HF RFID]] - Frecuencia 13.56 MHz
- [[Japan Transit IC Cards]]
- [[Amusement IC Cards]]
- [[Octopus Card]]
- [[SEAC - Sony Encryption Algorithm C]]

---

## 18. Troubleshooting

### 18.1 Tabla de Problemas y Soluciones

| Problema | Solucion |
|---|---|
| **FeliCa commands fail on PM3 (all responses zeroed)** | Bug en bigbuf commit que rompio comandos 14b/desfire/felica. Revertir el cambio. En versiones recientes: fix de doble CRC/longitud aplicado. |
| **`hf search` no detecta tarjeta FeliCa** | `hf felica search` usa wildcard polling `FFFF`. Tarjetas SEAC y EZ-Link Gen1 no responden a wildcard. Usar polling manual con System Code especifico. |
| **Bad response cmd 0x00 @ 0x0000** | `FELICA_APPEND_CRC` o `FELICA_RAW` response buffer siempre `0x00`. `FELICA_CONNECT` funciona (por eso `reader` e `info` funcionan). Problema de FPGA/RF en PM3. |
| **FeliCa Lite-S no escribe bloque 00** | Usar servicio `0x0009` (read/write) con comando `wrbl`. Asegurar formato correcto del parametro `--scl` y `--ble`. |
| **Tarjetas Octopus IC 24/38/3B no leidas por Pixel 7 Pro** | Pixel 7 Pro tiene antena over-tuned. Combinado con tarjetas FeliCa chinas/hk over-tuned, supera umbral de comunicacion estable. Pixel 7 funciona OK. |
| **NXP TagInfo no muestra info FeliCa completa** | TagInfo presenta datos en LSB (little endian). Manufacturer, IC y System Codes pueden estar invertidos respecto a documentacion Sony (MSB/big endian). TagInfo mezcla endianness entre tabs. |
| **nfcpy no detecta lector en Windows** | nfcpy no usa PCSC, requiere driver USB generico via Zadig. Para ACR122, reemplazar driver PCSC con libusb. |
| **nfcpy error "libusb-1.0.so not found"** | En Linux, instalar `libusb-dev`. En Windows, usar Zadig para instalar driver WinUSB/libusb. |
| **Welcome Suica no detectada por PM3** | Soporte FeliCa en PM3 no es robusto a nivel RF/FPGA. Moviles y "smart devices" no funcionan. Tarjetas pasivas funcionan parcialmente. |
| **Suica viewer "non-FeliCa tag" error** | El servidor requiere Bearer Token. Solo soporta CJRC. El servidor puede estar caido. |
| **RC-SA00 blank cards: keys unknown** | Tarjetas en blanco pueden tener claves de transporte pre-cargadas (key version `FF07` indica claves presentes). Vendedor afirma "factory unlocked, no keys needed". Claves pueden ser randomizadas por tarjeta. |
| **FeliCa Standard pre-2017: vulnerable** | No hay fix de firmware. Sony recomienda migrar a tarjetas post-2017 o procesar transacciones online. |
| **Tag was lost en FeliCa Tool** | Comandos no soportados por la tarjeta causan timeout. La app continua con otros comandos. Normal. |
| **FeliCa Tool no reinicia scan** | Bug conocido. Workaround: cerrar y reabrir la app. Pendiente fix con boton reset/reader session explicito. |
| **Pages read 0/0 en FeliCa** | Posiblemente tarjeta con formato no estandar o SEAC. Verificar con NXP TagInfo o FeliCa Tool. |

### 18.2 Lectores Recomendados para FeliCa

| Lector | Compatibilidad | Notas |
|---|---|---|
| Sony RC-S380 | nfcpy | EOL pero ampliamente disponible de segunda mano |
| Sony RC-S300 | pcscd, nfcpy | Modelo actual, calidad superior |
| Sony RC-S300/S1 | pcscd | Version business, misma funcionalidad |
| ACR122U (PN532) | nfcpy, pcscd | Requiere driver generico para nfcpy. Clones pueden tener chips con markings borrados. |
| Proxmark3 RDV4 | PM3 client | Sniffing funciona muy bien. Lectura/escritura problematica por RF/FPGA. |

---

> [!warning] Nota sobre legalidad
> La investigacion de seguridad en FeliCa ha resultado en presion legal contra investigadores. Sony ha utilizado acuerdos de confidencialidad y presion institucional para limitar la divulgacion publica de vulnerabilidades. Una estrategia documentada para evitar el silenciamiento ha sido el disclosure coordinado con medios de comunicacion. **Lección aprendida:** quien investigue FeliCa debe considerar las implicaciones legales y planificar una divulgación responsable y, si procede, coordinada.
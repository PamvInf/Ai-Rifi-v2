---
title: "Cerraduras de hotel RFID"
aliases:
 - Hotel Access Control RFID
 - Hotel Keycard Research
 - Saflok Hotel Cards
 - VingCard Hotel Systems
 - SALTO Hotel Cards
 - Unsaflok Hotel research
tags:
 - hotels
 - RFID
 - access-control
 - keycard
 - saflok
 - vingcard
 - salto
 - mifare
 - ultralight-c
 - proxmark3
date: 2026-06-08
---

# Cerraduras de hotel RFID

> [!warning] Uso responsable
> Esta nota documenta investigación de seguridad, análisis técnico y modelos de amenaza sobre sistemas RFID/NFC/PACS. Úsala solo en laboratorio, hardware propio o entornos con autorización explícita. No debe aplicarse sobre sistemas ajenos, activos o en producción.

---

## Tabla de Contenidos

- [[#1. Sistema Saflok (Dorma Kaba)]]
- [[#2. Unsaflok - Vulnerabilidad Critica]]
- [[#3. HH6 Handheld Programmer]]
- [[#4. Sistema VingCard (Assa Abloy)]]
- [[#5. Sistema SALTO]]
- [[#6. Onity]]
- [[#7. MIWA Locks]]
- [[#8. Neflock]]
- [[#9. SmartAir (TESA / NSP Global / Eversafelock)]]
- [[#10. Kaba Evolo (DesFire)]]
- [[#11. Lineas de Crucero (Royal Caribbean / Celebrity)]]
- [[#12. Disney Hotels / MagicBands]]
- [[#13. Comandos Proxmark3 para Hotel Cards]]
- [[#14. Troubleshooting]]
- [[#15. Consideraciones Legales y Responsible Disclosure]]
- [[#16. Politica sobre compartir llaves (key sharing)]]
- [[#17. Referencias y Talks]]

---

## 1. Sistema Saflok (Dorma Kaba)

### 1.1 Visión General

Saflok es un sistema de control de acceso hotelero fabricado por Dorma Kaba (ahora parte de Assa Abloy). Es uno de los sistemas mas desplegados en hoteles a nivel mundial. Existen multiples variantes de tarjeta:

- **MIFARE Classic 1K** (version original, vulnerable a ataques de clave)
- **MIFARE Classic 4K**
- **Ultralight C** (upgrade post-Unsaflok, aun vulnerable)
- **Saflok MT/Quantum** y **Saffire LX-M/LX-D** son modelos de cerraduras

> [!info] Identificacion rapida
> - Sector 0 bloques 1-2 contienen los datos cifrados (basicAccess)
> - Sector 4 bloque 16+ contiene variable keys (codigos de puerta adicionales)
> - Solo los bloques 1-2 de sector 0 estan cifrados; el resto es texto plano
> - El numero de habitacion NO se almacena directamente; se usa un Lock ID interno correlacionado en el software de la comunidad

### 1.2 Estructura de Datos Saflok (BasicAccess)

Los campos decodificados del payload cifrado de 17 bytes:

| Campo | Descripcion |
|-------|-------------|
| Card Level | Nivel de tarjeta (0=Guest, 5=Contractor, 8=Housekeeping, 12=Emergency, etc.) |
| Card Type | Subtipo de tarjeta |
| Card ID | Identificador de la tarjeta |
| Opening Key | Clave de apertura |
| Lock ID | ID interno de la cerradura (correlacionado con habitacion en el servidor) |
| Pass Number | Numero de pase (0 para la mayoria de tarjetas) |
| Sequence and Combination | Secuencia y combinacion (12 bits, 4096 combinaciones) |
| Deadbolt Override | Override del cerrojo de privacidad |
| Restricted Days | Dias restringidos |
| Card Creation Date | Fecha de creacion de la tarjeta |
| Expire Date | Fecha de expiracion |
| Property ID | ID de la propiedad (hotel) |
| Checksum | Verificacion de integridad (1 byte) |

> [!warning] Card Level y Card Type
> En discusiones de comunidad se ha observado que el layout de datos difiere en mas de cuatro de los dieciseis tipos de tarjeta. No todos los tipos comparten el mismo layout de datos. Los parsers asumen que el layout es igual para los 16 tipos, pero esto es solo una hipotesis.
> **Estado:** hipotesis tecnica / pendiente de validar.

### 1.3 Comandos Saflok en Proxmark3

El modulo `hf saflok` fue mergeado al \x00FW\x00 el **2025-08-28**.

| Comando | Descripcion |
|---------|-------------|
| `hf saflok read` | Lee y decodifica una tarjeta Saflok del campo |
| `hf saflok decode -d <HEX>` | Decodifica datos cifrados de 17 bytes (17 hex pairs + "52") |
| `hf saflok modify` | Modifica campos especificos de datos cifrados |
| `hf saflok encode` | Codifica todos los campos para generar datos cifrados nuevos |
| `hf saflok provision` | Escribe datos Saflok en una tarjeta |

#### Tabla de Parametros

| Comando | Parametro | Descripcion |
|---------|-----------|-------------|
| `hf saflok decode` | `-d <HEX>` | Datos cifrados de 17 bytes (34 hex chars + "52") |
| `hf saflok modify` | `--level <N>` | Card Level (0-15) |
| `hf saflok modify` | `--type <N>` | Card Type |
| `hf saflok modify` | `--expire <YYYY-MM-DDTHH:mm>` | Fecha de expiracion (formato ISO con T) |
| `hf saflok modify` | `--created <YYYY-MM-DDTHH:mm>` | Fecha de creacion (formato ISO con T) |
| `hf saflok modify` | `-d <HEX>` | Datos cifrados de entrada (ENCRIPTADOS, no desencriptados) |
| `hf saflok encode` | `--level`, `--type`, `--id`, `--open`, `--lock_id` | Todos los campos de la tarjeta |
| `hf saflok encode` | `--pass_num`, `--seq_combo`, `--deadbolt`, `--days` | Campos adicionales |
| `hf saflok encode` | `--expire`, `--created`, `--prop_id` | Fechas y propiedad |

> [!warning] Formato de fecha en modify/encode
> El formato correcto es `YYYY-MM-DDTHH:mm` (con la T mayuscula como separador). Ejemplo: `--expire 2030-12-31T23:59`. Si se omite la T (ej: `2030-12-3123:59`), las fechas NO se modificaran y el comando no producira error.

### 1.4 Variable Keys (Codigos de Puerta)

- Las variable keys almacenan cerraduras adicionales autorizadas en la tarjeta
- Se almacenan en **Sector 4, Bloque 16** en adelante
- Cada codigo de puerta ocupa **6 bytes**
- El numero de habitacion NO esta almacenado en la tarjeta; solo un Lock ID interno
- Ejemplo (estructura sintetica): `<DUMP_SINTETICO>` = 6 bytes que codifican un Lock ID; la correlacion con un numero de habitacion concreto existe solo en el servidor del hotel
- Existe un contador/indicador de sector maximo en Sector 0, Bloque 2, byte 6

> [!info] Estructura de Lock IDs (housekeeping / contratista / grupos)
> Descripcion de la estructura de datos observada, no una guia para replicar master keys:
> - Las tarjetas de housekeeping presentan Lock ID `0001`
> - Las tarjetas de contratista presentan Lock ID `0003`
> - Los Lock IDs bajos (< 10) corresponden a grupos de control de acceso
> - Las cerraduras de areas comunes (common area) usan pass numbers o solo verifican Property ID y fecha
>
> Implicacion defensiva: que un puñado de Lock IDs bajos mapeen a grupos de alto privilegio muestra que la separacion de privilegios depende de un espacio de identificadores pequeño y predecible; mitigacion es no derivar seguridad de estos valores y exigir autenticacion fuerte por credencial.

### 1.5 Saflok en Ultralight C

Saflok tambien opera sobre tarjetas **MIFARE Ultralight C**:

- **Paginas 34-38**: Datos basicAccess (igual que MFC bloques 1-2)
- **Pagina 39**: Byte `0x01` (funcion desconocida, no afecta funcionalidad del lock)
- Clave 3DES para ULC: derivada por KDF (la KDF no es publica)
- Clave conocida publicamente para Saflok ULC: `8052C60ECECCFC72444636426282202A` (procedencia publica: divulgada en DEFCON 33 / presente en diccionarios publicos)

> [!info] Identificacion de Saflok ULC
> Si un dump ULC muestra paginas 0-33 llenas de `0x00` excepto UID/lock/OTP, y paginas 34+ tienen datos, es probablemente Saflok.

### 1.6 Logs en Tarjetas Saflok MFC

- **Sector 0, Bloque 5**: Log header
- Los logs se escriben en la tarjeta tras cada uso
- Los logs pueden interferir con el funcionamiento de tarjetas clonadas/emuladas
- El emulador del Flipper Zero (Saflip) no genera logs, lo que puede hacer que las tarjetas emuladas funcionen mejor

### 1.7 Sequence and Combination

- Campo de 12 bits (4096 combinaciones posibles)
- Cuando se pierde una tarjeta y se emite una nueva, la secuencia se incrementa
- La cerradura actualiza internamente su numero de secuencia y solo acepta secuencias mayores
- Las tarjetas de nivel Emergency no requieren validar secuencia/combinacion
- El espacio de secuencia es de solo 12 bits (4096 combinaciones), un rango reducido. Implicacion defensiva: un espacio tan pequeño no aporta seguridad criptografica frente a un atacante con acceso; la robustez debe venir de autenticacion fuerte, no del tamaño de este campo

> [!warning] Resequencing
> Resequencear una cerradura cambia su secuencia interna. Si se resequencea a un valor desconocido, las tarjetas de emergencia del hotel podrian dejar de funcionar, lo cual es peligroso en situaciones de emergencia.

### 1.8 Patch Status

- El parche Unsaflok se implemento en sistemas "Enhanced Security"
- Sistemas con "Standard Security" siguen vulnerables
- Muchos hoteles NO han actualizado (verificados hasta 2025-2026)
- Algunos hoteles cambiaron de MFC a ULC pero sin Enhanced Security (aun vulnerables)
- El sistema Atlas (predecesor de Saflok) tiene "Security by obscurity" - menos documentacion, software raro

### 1.9 Datos Adicionales del Parser Saflok

- El parser tiene un bug conocido: el campo de hora/minuto en la fecha de expiracion se interpreta como offset desde 00:00, no como offset desde la hora de creacion
- El campo MSB del byte 8 de basicAccess (Deadbolt Override) y el campo Restricted Days completo almacenan el "Revision value" para claves tipo Display/Status
- El campo byte 9 (Expiry Date year+month) almacena el "Compatibility value" para claves tipo Display/Status

---

## 2. Unsaflok - Vulnerabilidad Critica

### 2.1 Defcon 32 y 33

- **DEFCON 32**: Presentacion original de Unsaflok por Ian, Lennert, y equipo
- **DEFCON 33**: Presentacion adicional sobre Saflok ULC por reliquaryknight, Down200, y equipo
 - Slides: https://shell.lug.mtu.edu/~noah/share/saflok.pdf
 - Video: https://www.youtube.com/watch?v=ZODLZuy6H4U

### 2.2 Modelo de Amenaza de Unsaflok (Alto Nivel)

> [!warning] Uso responsable
> Análisis de seguridad. Úsalo solo sobre hardware/credenciales propios o con autorización (pentest). Aplicarlo sobre sistemas ajenos es ilegal.

El interes defensivo de Unsaflok esta en *por que* el sistema es debil, no en como reproducir un acceso. A alto nivel, la vulnerabilidad se apoya en que la cerradura confia en credenciales de nivel Emergency vinculadas a un identificador de propiedad (Property ID) y en que el campo de secuencia/combinacion puede manipularse sin un secreto adicional fuerte. Como la cerradura valida esencialmente el Property ID y la jerarquia de nivel de tarjeta, una credencial de alto privilegio derivada de esos datos es aceptada sin un factor criptografico robusto que la ate al emisor legitimo.

Implicacion defensiva: la debilidad existe porque el lector solo valida el Property ID y el nivel/secuencia, sin un mecanismo de autenticacion mutua fuerte ni firma verificable del emisor. Mitigaciones: migrar a los sistemas "Enhanced Security" (ver §2.3), rotar/diversificar claves por instalacion, y tratar el Property ID como un dato sensible y no como un secreto de seguridad. No se documenta aqui la secuencia operativa de explotacion.

> [!danger] Informacion etica
> Los comandos exactos y detalles tecnicos specifics NO se comparten publicamente porque muchos hoteles siguen sin parchear. Los detalles tecnicos se pueden derivar de las dos charlas de DEFCON y el codigo fuente publicado.

### 2.3 Sistema Enhanced Security

- En sistemas con Enhanced Security, el ataque Unsaflok NO funciona
- El HH6 en modo NFC no funciona en sistemas Enhanced Security
- Verificar si un sistema usa Enhanced o Standard Security es clave

---

## 3. HH6 Handheld Programmer

### 3.1 Descripcion

El **HH6** es el programador portatil de Saflok (Handheld Programmer). Se usa para:

- Programar cerraduras con datos de la comunidad
- Interrogar cerraduras para obtener informacion
- Cargar property IDs y configuraciones

### 3.2 Versiones del HH6

| Version | Interfaz | Firmware |
|---------|----------|----------|
| HH6 "-007" | Serial (DB9) | v1.52 |
| HH6 "-009" | NFC | v2.39 |

### 3.3 Pinout del Cable DB9 a Mini-USB

Mapeo determinado en comunidad:

```
DB9 Pin -> Mini-USB
-----------------
Pin 2 -> ID
Pin 3 -> VBUS
Pin 7 -> GND
Pin 8 -> D+
Pin 9 -> D-
```

> [!warning] Este pinout no ha sido verificado con un cable DIY. Usar con precaucion.

### 3.4 Vector Teorico via HH6 NFC

> [!warning] Uso responsable
> Análisis de seguridad. Úsalo solo sobre hardware/credenciales propios o con autorización (pentest). Aplicarlo sobre sistemas ajenos es ilegal.

- El interfaz NFC del HH6 puede exponer el Property ID, que de por si no deberia tratarse como secreto de seguridad
- Vector teorico ya descrito en charlas de DEFCON: si el Property ID se obtiene por este canal, se reduce la informacion que un atacante necesitaria recopilar, lo que evidencia que la seguridad del sistema no debe descansar en el secreto del Property ID
- Se ha mencionado en comunidad la posibilidad de un "instakill" con Flipper Zero como demostracion peligrosa; jamas se publico
- Implicacion defensiva: existe ademas un potencial canal serial via el puerto miniUSB del lock; ambos refuerzan que el modelo de amenaza incluye acceso fisico/local al hardware del programador y de la cerradura

### 3.5 Reset del HH6

- No existe factory reset como tal
- Si la bateria esta muerta, el HH6 pierde su configuracion
- Al conectar a Sys6k/Ambiance, se sobreescribe toda la configuracion
- Credenciales de Sys6k/Ambiance se usan para acceder al HH6

> [!tip] Compra de HH6
> Se pueden encontrar en eBay por unos pocos cientos de dolares. Verificar que sea el modelo correcto para las cerraduras que se tienen (System 6000 vs Ambiance).

---

## 4. Sistema VingCard (Assa Abloy)

### 4.1 Vision General

VingCard es un sistema de Assa Abloy (ahora propietario tambien de Saflok, SALTO parcialmente, NSP Global, etc.). Existen multiples generaciones:

| Generacion | Software | Tipo de Tarjeta |
|------------|----------|----------------|
| Vision (antigua) | Vision | MFC 1K |
| Visionline pre-1.31 | Visionline | MFC 1K / UL EV1 |
| Visionline 1.31+ | Visionline | UL EV1 / UL AES |
| Moderno | Timelox integration | UL AES / DESFire |

### 4.2 Estructura MIFARE Classic (VingCard)

**MAD (MIFARE Application Directory):**

| Sector | AID | Descripcion |
|--------|-----|-------------|
| 01 | 7006 (Vingcard a.s.) | Datos principales de acceso |
| 02 | 7005 (ENKOA) | Energy Saving / elevator control |
| 03-05 | 7007 continuation | Datos VingCard adicionales |
| 06 | 0000 (free) | Libre |
| 16 | MAD v2 | Directorio v2 |
| 17-38 | 7009 (Timelox AB) | Timelox (sistema moderno) |

**Claves:**

- Sector 1 Key A/B: KDF-diversificada por UID (reversible con suficientes muestras y spreadsheet)
- Sector 6 Key B: Mas dificil, usa KDF diferente
- Sector 5 puede contener ASCII con numero de habitacion y/o fecha de checkout en texto plano (para elevadores)
- Sector 6 contiene datos Timelox (para apertura de puerta)

### 4.3 KDF VingCard

- Las claves de sector 1 (Key A y Key B) se pueden derivar del UID
- El OTP en UL es los primeros 8 bytes de la KDF de MFC
- PWD/PACK en UL EV1/AES usa AES (diferente algoritmo que MFC keys)
- La KDF no es publica pero ha sido reverse-engineada por multiples investigadores

> [!info] Verificacion de KDF MFC
> En la comunidad se ha reportado haber deducido el algoritmo de VingCard MFC KeyA/B y del OTP de MFU, quedando pendiente el PWD/PACK. Se ofrecio validacion de las claves MFC sector 1 y del OTP.
> **Estado:** observado en comunidad; PWD/PACK aun sin resolver.

### 4.4 VingCard UL-AES

- Usa autenticacion AES con CMAC
- Respuestas del tag incluyen MAC (16 bytes data + 2 bytes CRC)
- El reader hace double-read de los mismos bloques
- Reader nonce es aleatorio (no predecible)
- No se puede hacer relay attack util porque CMAC verifica integridad
- AUTH0 puede estar configurado para proteger desde pagina baja

> [!warning] AUTH limit en VingCard UL-AES
> Se ha advertido en comunidad que, presuntamente, VingCard UL-AES tiene un limite de intentos de autenticacion, de modo que se puede bloquear la tarjeta. Intentar brute-force de la clave AES puede brickar la tarjeta.
> **Estado:** hipotesis / advertencia de comunidad.

### 4.5 VingCard Encoder y Software

- **AppCard.exe**: Gestiona la codificacion y cifrado de tarjetas (segun manual de Visionline)
- **Visionline**: Software principal (pre-1.31 es offline, 1.31+ requiere conexion)
- **Vision**: Version anterior, completamente offline
- **Lock Service 3G**: Software para programar readers
- Se puede usar un encoder VingCard con un **Omnikey** reader
- Lock Service 3G (software propietario de Assa Abloy; no se enlaza descarga no oficial)
- Visionline se distribuia en CD a vendors; disponible en VirusTotal por hash

> [!tip] Demo hotel VingCard
> En la comunidad se ha montado un demo hotel completo con encoder + readers por ~$260 (eBay). Se puede iniciar sesion con `sym`/`sym` en la base de datos demo.

### 4.6 Formatos de Datos VingCard

Segun lo observado en comunidad, se han encontrado 2 o 3 codificaciones de datos distintas en VingCard. Los sistemas modernos se han movido por completo a Timelox para ofrecer la experiencia de mobile key.

- El formato de datos ha cambiado multiples veces
- La codificacion puede involucrar un installation code por hotel
- Sector 5 a veces contiene ASCII para elevadores
- Sector 6 (Timelox) es el que abre puertas en instalaciones modernas
- Datos en sector 6 estan cifrados/ofuscados

### 4.7 Clone de VingCard

- Se necesita MFC magic tag con UID changeable para clonar
- Se recuperan las claves KDF-diversificadas con PM3 (nested attack)
- Se clona todo el dump al magic tag
- No se conocen parsers publicos para modificar datos de VingCard

---

## 5. Sistema SALTO

### 5.1 Identificacion

- Tarjetas **Ultralight C** con OTP `53 4C 54 4F` ("SLTO" en ASCII)
- Lock bytes: `0F 00` (paginas 0-3 bloqueadas)
- Fingerprint del PM3: "SALTO Systems card"

### 5.2 Clave 3DES

- La clave 3DES esta diversificada por UID via KDF
- La KDF NO es publica (no se ha divulgado)
- En la comunidad existe capacidad de derivar claves a partir del UID
- El proceso se mantuvo de forma privada hasta que cambiaron las normas de divulgacion de la comunidad
- El key generation no esta basado en AES

> [!info] SALTO KDF Status
> La KDF de SALTO fue investigada pero no se ha integrado en el PM3. Existe un parser privado en la comunidad pero no es publico. El software de SALTO se vende con trial, pero el system code es necesario.

### 5.3 Datos en la Tarjeta

- Los datos del sistema SALTO estan en las paginas protegidas por autenticacion
- El formato interno no es publico
- Dumps son utiles para investigacion

### 5.4 SALTO vs Saflok

> [!warning] Confusion comun
> SALTO y Saflok son sistemas **completamente diferentes**:
> - **Saflok** = Dorma Kaba, tiene parser en PM3 (`hf saflok`), usa MFC o ULC
> - **SALTO** = SALTO Systems, NO tiene parser publico en PM3, usa ULC con OTP "SLTO"

---

## 6. Onity

### 6.1 Vision General

- Sistema de control de acceso hotelero
- Onity Serene (modelo) usa Ultralight C
- La clave UL-C es KDF-derived (no clave default)
- No hay clave default conocida para la mayoria de instalaciones

### 6.2 Onity en MFC

- Las tarjetas Onity MFC NO tienen MAD
- Solo tienen datos en sector 1
- Identificable por el key pattern (e.g., `FFF011223358` / `D7AC2ED69595`) — Procedencia: patron de identificacion documentado en investigacion publica; no es secreto privado de una instalacion.
- La clave Key A de sector 1 NO parece ser KDF-derived (parece estatica)

### 6.3 Onity UL-C

- Usa site keys (claves por sitio/propiedad)
- No se ha publicado KDF

---

## 7. MIWA Locks

### 7.1 Vision General

- Marca japonesa de cerraduras hoteleras
- Modelo: **MIWA AL5H**
- Usa claves estaticas conocidas: `MWALVH` (Key A) y `MHALVH` (Key B) - las "comfort inn keys". Procedencia: claves estaticas publicas documentadas en investigacion/tooling publico; no son secreto privado de una instalacion.

### 7.2 Estructura MFC

| Sector | Contenido |
|--------|-----------|
| Sector 1 | Datos de acceso (protegido por claves MIWA) |
| Sector 3 | Identificador ASCII (numero o ceros) |
| Sectores 4-5 | Datos identicos entre propiedades (posible clave global de cifrado) |
| Resto | Ceros (hex 00 o ASCII 0) |

### 7.3 MFP EV2

- Algunas propiedades usan **MIFARE Plus EV2 SL3** (no se ha podido dumpar)
- El software de MIWA funciona con un ACR122U regular
- Video del software: https://www.youtube.com/watch?v=HJBi9Sm8oZk
- Manual: https://www.miwalock.com/wp-content/uploads/2018/05/08-Card_Issuing_sys.pdf
- Programacion via infrarrojos

---

## 8. Neflock

### 8.1 Vision General

- Fabricante turco de cerraduras hoteleras: https://neflock.com/
- Modelo de cerradura: **RF8010**
- Usa MIFARE Classic
- Existen dumps de muestra de una instalacion hotelera (de ejemplo) para investigacion
- No hay parser conocido

---

## 9. SmartAir (TESA / NSP Global / Eversafelock)

### 9.1 Vision General

- Sistema de control de acceso (apartamentos y hoteles)
- NSP Global / UK Housing - adquirido por Assa Abloy (abril 2026)
- Rebrand como **Eversafelock**: https://www.eversafelock.com/
- Charla DEFCON: "Digital Skeleton Keys - We've got a bone to pick with offline Access Control Systems" (Micsen)

### 9.2 Estructura de Datos

Campos almacenados en la tarjeta:

| Campo | Descripcion |
|-------|-------------|
| Installation ID | Facility code / site ID (obfuscado o no) |
| PIN Code | Codigo PIN (y si esta habilitado) |
| Door ID | ID de la puerta |
| Card Creation Date | Fecha de creacion |
| Valid From | Inicio de validez (null = forever) |
| Valid To / Expiry | Fin de validez (null = forever) |
| Update-on-Card block | Ubicacion del bloque UOC |
| Config bits | Incluye flag de si los campos estan diversificados |
| User ID | Correlacion secuencial con apartamentos |

### 9.3 Obfuscacion del Installation ID

- Byte 0 = `0x98` indica que el facility code esta "cifrado" (obfuscado)
- Se puede desactivar cambiando `0x98` a `0x18` y usando el ID sin ofuscar
- El mecanismo de ofuscacion resulto ser un **Galois LFSR** (descubierto con ChatGPT en modo agent)
- La ofuscacion es XOR + rotacion del site ID
- Ejemplo con Site ID `AAAAAAAA`: UID determina el cipher output

### 9.4 Fechas en SmartAir

Codigo de decodificacion de fechas (JavaScript):

```javascript
// Year: bits 0-6 (offset from 2000)
let Year = 2000 + bitArrayToUint8(bitArrayCut(dateBitArray, 0, 6));
// Month: bits 7-10
let Month = bitArrayToUint8(bitArrayCut(dateBitArray, 7, 10));
// Day: bits 11-15
let Day = bitArrayToUint8(bitArrayCut(dateBitArray, 11, 15));
// Hours: bits 16-20
let Hours = bitArrayToUint8(bitArrayCut(dateBitArray, 16, 20));
// Minutes: bits 21-23 (*10 para modo no extendido)
let Minutes = bitArrayToUint8(bitArrayCut(dateBitArray, 21, 23)) * 10;
```

### 9.5 Funcionalidades Especiales

- **Lockout cards**: Al presentarse al reader, bloquean todas las credenciales creadas antes de X fecha
- **Encoding time**: Usado como "freshness check" - el reader compara contra la ultima lockout card
- **Null valid from/to**: Significa "forever" (sin limite)
- Se crackeo el programming tool, permitiendo crear plataforma de gestion propia

### 9.6 Repositorio Publico

- https://github.com/micsen/smartair - Coleccion de informacion sobre SmartAir

### 9.7 NSP Global (caso de instalacion)

- Instalacion hotelera (de ejemplo, datos sinteticos) usando NSP Global (familia de lockset SMF)
- MFC 1K con Key A de sector 0: `A0A1A2A3A4A5` (clave default publica conocida)
  - Procedencia: clave publica/default documentada en tooling/investigacion publica; no es secreto privado de una instalacion.
- Numero de habitacion en texto plano en bloques 1-2 (el valor concreto se omite; <PROPERTY_ID_REDACTADO>)
- Check-in/out en BCD: estructura `AA MM DD HH mm` (ejemplo sintetico `<DUMP_SINTETICO>`; el timestamp concreto de la tarjeta real se omite)
- Checksum: XOR LRC de todos los bytes de bloques 1 y 2
- 4 bytes desconocidos entre fecha y checksum (posible contador de tarjetas emitidas)
- Primer byte de bloque 1: posible sub-indice de habitacion o contador

---

## 10. Kaba Evolo (DesFire)

### 10.1 Vision General

- Sistema moderno de Dorma Kaba usando **DESFire EV2/EV3**
- Usa AES para autenticacion
- AIDs identificados en comunidad:

| AID | Nombre | Descripcion |
|-----|--------|-------------|
| `F52100` | Access | Acceso principal (room) |
| `F52130` | Common | Areas comunes |
| `F52140` | Biometric | Biometria |
| `F52160` | MasterA | Master tipo A |
| `F52161` | MasterB | Master tipo B |
| `F52162` | DealerCode | Codigo de distribuidor |
| `F52163` | Upgrade | Actualizacion |
| `F52164` | MasterC | Master tipo C |
| `F52165` | MasterTPrimary | Master T primario |
| `F52166` | MasterTSecundary | Master T secundario |

### 10.2 Estructura de la Tarjeta

- **App F52100**: 3 archivos
 - File 1: Cyclic record (posible access log)
 - File 2: Standard file, 192 bytes (no legible sin claves)
 - File 3: Backup data, 32 bytes (todo 0x00)
- **App F52130**: 1 archivo, 48 bytes, todo 0x00 (legible sin claves)

### 10.3 PR para PM3

- strudel envio PR #3082 para agregar AIDs de Kaba Evolo al archivo `aid_desfire.json`
- El AID `F52100` tambien es usado por Lucid Motors (car access), posiblemente subcontractado a Kaba

---

## 11. Lineas de Crucero (Royal Caribbean / Celebrity)

### 11.1 Sistema Utilizado

- Todas las lineas de RC (Royal Caribbean, Celebrity, NCL) usan **Ultralight C**
- Usan la clave default: `BREAKMEIFYOUCAN!` (en hex: `425245414B4D454946594F5543414E21`)
- Las tarjetas son **counterfeit UL-C** (ULCG), por lo que la clave 3DES es recuperable inmediatamente
- Los readers son VingCard (pero NO es sistema VingCard - usa ULC con default key)

> [!warning] Doble vulnerabilidad
> Ademas se usan tarjetas UL-C counterfeit (ULCG), de modo que aunque se rotara la clave sin cambiar la tecnologia, la clave 3DES seguiria siendo recuperable de inmediato. Clave default + tarjetas counterfeit = recuperacion trivial de clave.

### 11.2 Clone de Tarjetas de Crucero

> [!warning] Uso responsable
> Análisis de seguridad. Úsalo solo sobre hardware/credenciales propios o con autorización (pentest). Aplicarlo sobre sistemas ajenos es ilegal.

- El contenido se puede emular con Chameleon Ultra o copiar a un magic ULC fob
- En algunos casos el contenido cabe en un magic NTAG213 fob aunque no se replique el OTP
- Implicacion defensiva: como el sistema usa una clave 3DES default sobre tags counterfeit (ULCG), el contenido de la credencial es trivialmente recuperable y reproducible en otro soporte; la debilidad no es el soporte de copia sino la ausencia de una clave diversificada por instalacion. Mitigacion: rotar a claves diversificadas y a una tecnologia con autenticacion fuerte
- Thread de referencia: https://forum.dangerousthings.com/t/clone-a-cruise-card/23648/3

---

## 12. Disney Hotels / MagicBands

### 12.1 Sistemas

- Disney World (Orlando): Usa **DESFire** (MagicBands)
- Anteriormente usaban UL-C; ahora upgraded a DESFire
- Lock sets: Assa Abloy (instalados en cabins de Fort Wilderness)
- Software de programacion: Lock Service 3G
- Hoteles internacionales de Disney usan un AID comun: `9000F7` (F70090 big-endian)
- Este AID no esta en `aid_desfire.json` y es compartido con MagicBands
- Dato aportado en comunidad

---

## 13. Comandos Proxmark3 para Hotel Cards

### 13.1 Comandos Generales

| Comando | Descripcion |
|---------|-------------|
| `hf search` | Busqueda automatica de tags HF |
| `hf 14a info` | Informacion ISO14443-A del tag |
| `hf mf info` | Informacion detallada de MIFARE Classic |
| `hf mf mad` | Decodificar MIFARE Application Directory |
| `hf mf autopwn` | Ataque automatico a MFC (recuperar claves) |
| `hf mfu info` | Informacion de MIFARE Ultralight |
| `hf mfu dump` | Dump completo de MIFARE Ultralight |
| `hf mfu dump -k <KEY>` | Dump con clave 3DES especifica |
| `hf mfu cauth --key <KEY>` | Autenticacion 3DES en Ultralight C |
| `hf 14a sniff` | Capturar comunicacion tag/reader |
| `hf mfu list` | Listar actividad sniffed UL |
| `hf mf list` | Listar actividad sniffed MFC |
| `hf sniff` | Sniff generico HF |
| `hf 14b sniff` | Sniff ISO14443-B |
| `hf 15 sniff` | Sniff ISO15693 |
| `lf search` | Busqueda automatica LF |
| `lf sniff` | Sniff LF |

### 13.2 Identificacion del Sistema

Flujo recomendado para identificar el sistema hotelero:

```
1. hf 14a info -> Identificar tipo de tarjeta
2. hf mf info -> Detalle MFC (PRNG, fingerprint, keys)
3. hf mf mad -> Ver MAD para identificar vendor
4. hf mfu info -> Detalle UL (fingerprint, OTP, lock bytes)
5. hf saflok read -> Intentar parser Saflok
6. hf mfu cauth --key <KEY> -> Autenticar ULC con clave conocida
7. hf mfu dump -k <KEY> -> Dump completo post-auth
```

### 13.3 Comandos para Saflok

> [!warning] Uso responsable
> Análisis de seguridad. Úsalo solo sobre hardware/credenciales propios o con autorización (pentest). Aplicarlo sobre sistemas ajenos es ilegal. Esta seccion conserva unicamente comandos de lectura/analisis; se omiten deliberadamente los ejemplos operativos de `encode`/`modify` que generarian credenciales de alto privilegio (p.ej. nivel Emergency) con valores concretos.

```
# Decodificar datos cifrados (analisis)
hf saflok decode -d E7C0175693692D095CBD770F5F0F7F5852

# Leer tarjeta del campo (analisis)
hf saflok read
```

Los subcomandos `hf saflok modify`, `hf saflok encode` y `hf saflok provision` existen en el firmware (ver §1.3) y sirven para provisionar/personalizar tarjetas propias; no se incluyen aqui ejemplos con parametros que produzcan credenciales funcionales con valores reales.

### 13.4 Comandos para ULC Auth

```
# Autenticar con clave especifica
hf mfu cauth --key 8052C60ECECCFC72444636426282202A

# Dump con clave
hf mfu dump -k 8052C60ECECCFC72444636426282202A

# Set password (UMC/Gen4)
hf mfu setpwd --key <KEY>
```

### 13.5 Sniffing Tag/Reader

```
# Sniff comunicacion (poner PM3 entre tarjeta y reader)
hf 14a sniff

# Listar datos capturados
hf mfu list

# Para MFC
hf mf list
```

---

## 14. Troubleshooting

### 14.1 Tabla de Problemas y Soluciones

| Problema | Solucion |
|----------|----------|
| `hf saflok modify` no cambia las fechas | Usar formato ISO con T: `--expire 2030-12-31T23:59` (no `2030-12-3123:59`) |
| `hf saflok modify` corrompe todos los datos | Usar datos **ENCRIPTADOS** como entrada, no desencriptados. El help text tenia un error (corregido por PR) |
| `hf saflok encode` genera fechas 1980-00-00 | Bug conocido: el campo de fechas no se maneja correctamente. Workaround: usar `hf saflok modify` sobre los datos encodeados, o especificar todos los campos correctamente |
| Tarjeta UMC no hace auth correctamente | UMC (UMC Gen4) no implementa AUTH command correctamente para ULC. `hf mfu setpwd` escribe la clave pero AUTH no funciona |
| Tarjeta UMC no se detecta (`Card doesn't support standard iso14443-3`) | Usar `hf 14a config` para ajustar deteccion. Forzar anticollision. Puede estar en mal estado tras escritura fallida |
| Card clonada no funciona tras primer uso | Los logs escritos en la tarjeta pueden interferir. Usar emulacion (no genera logs) o limpiar sector de logs |
| Best Western card no detectable por HF ni LF | Posible LF con configuracion custom. Intentar `lf search` con diferentes demod commands. Algunas tarjetas pueden requerir que el reader inicie la comunicacion |
| `hf mf mad` da "Auth error" / "card doesn't have MAD" | La tarjeta no tiene MAD en claves default. Intentar recuperar claves primero con `hf mf autopwn` o verificar si es un sistema sin MAD (ej: Onity) |
| Dump de ULC muestra todo 0x00 excepto UID | La tarjeta requiere autenticacion. Intentar `hf mfu dump -k <KEY>` con la clave apropiada |
| PM3 no detecta tarjeta hotelera | Probar distancia entre tarjeta y antena. Usar linterna para verificar si tiene chip RFID. Algunas aun usan magstripe |
| Trace no muestra UID del tag | En sniffing, el tag responde al reader. Verificar que el PM3 esta capturando ambos lados de la comunicacion |
| `hf saflok read` muestra fechas incorrectas | Bug en el parser: la hora/minuto de expiracion es offset desde 00:00, no desde creation time |
| Card no funciona en Saflok SR reader | Los readers SR pueden usar un mecanismo de validacion diferente al KDF estandar |

### 14.2 Errores Comunes con hf saflok modify

El problema reportado es de formato de entrada, no una receta de credencial: `hf saflok modify` espera la cadena de datos **ENCRIPTADOS** como entrada para `-d`. Si por error se le pasa el resultado de `hf saflok decr` (datos desencriptados), el comando corrompe los campos (Property ID, Lock ID, etc.) en lugar de modificar solo el campo solicitado. Se omiten aqui valores de nivel/payload concretos; el punto a recordar es unicamente la naturaleza del input.

> [!tip] El help text tenia un error
> El help de `hf saflok modify` decia que esperaba datos "unencrypted" pero el codigo esperaba datos "encrypted". Esto fue corregido por un PR de reliquaryknight.

---

## 15. Consideraciones Legales y Responsible Disclosure

### 15.1 Situacion Legal

> [!danger] Advertencia Legal
> - Assa Abloy es una empresa **muy litigiosa**
> - Reverse engineering de criptografia puede tener restricciones legales
> - La redistribucion de software propietario (incluso hashes a VirusTotal) puede ser problematica
> - Aunque algo no sea ilegal, el fabricante puede tener muchos mas recursos para abogados que un investigador independiente
> - El propio proceso legal puede usarse como castigo ("the process is the punishment")

### 15.2 Responsible Disclosure

- **Private Disclosure**: Solo el fabricante recibe los detalles
- **Responsible Disclosure**: Fabricante recibe primero, luego publicacion tras tiempo
- **Full Disclosure**: Publicacion inmediata

La comunidad opta por responsible disclosure en la mayoria de casos:

- Unsaflok fue divulgado responsablemente a Dorma Kaba
- La KDF de SALTO se mantiene privada
- La KDF de VingCard MFC se mantiene privada
- Las nuevas investigaciones sobre ULC estan en proceso de publicacion academica (ePrint)

### 15.3 Casos Conocidos

- **Micsen**: Tuvo problemas legales con HID (compañia padre). Ver charla: https://youtu.be/G2EE_yA7OyI
- **Unsaflok**: Divulgado responsablemente; parcheado parcialmente
- **VingCard 2018**: Vulnerabilidades divulgadas responsablemente; exploit nunca publicado

---

## 16. Politica sobre compartir llaves (key sharing)

### 16.1 Guia de la comunidad

Reglas transitorias planteadas en comunidad mientras se revisan las reglas formales:

1. **Si podria ser ilegal, no se comparte**
2. El servidor es para **aprender** sobre RFID, no para clonar
3. Investigacion con otros = compartir en **privado**
4. Debilidades descubiertas = contactar al vendor primero
5. No publicar master keys de sistemas hoteleros (pone en riesgo a personas)
6. Considerar que leyes varian por pais
7. Si ya contacto al vendor y tuvo tiempo razonable, puede publicar un paper

### 16.2 Impacto en la Comunidad

- Tras el cambio de normas de divulgacion, en la comunidad se dejo de compartir publicamente claves SALTO derivadas
- Las claves existentes en el diccionario de PM3 (`mfulc_default_keys.dic`) permanecen
- Se espera publicacion academica de las investigaciones de ULC

---

## 17. Referencias y Talks

### 17.1 Charlas y Presentaciones

| Titulo | Evento | Link |
|--------|--------|------|
| Unsaflok (Original) | DEFCON 32 | Slides en https://noahholland.dev/saflok |
| Unsaflok ULC (Saflok Upgrade) | DEFCON 33 | https://www.youtube.com/watch?v=ZODLZuy6H4U |
| Slides DEFCON 33 | - | https://shell.lug.mtu.edu/~noah/share/saflok.pdf |
| Digital Skeleton Keys | DEFCON | https://youtu.be/G2EE_yA7OyI (Micsen) |
| Paper BREAKME | ePrint | https://github.com/zc-public/breakme-resources/blob/main/paper/deliverables/20260120_eprint_rev1.pdf |
| SmartAir repo | - | https://github.com/micsen/smartair |
| F-Secure VingCard talk | - | Publicamente disponible |
| Jean's blog posts (VingCard) | Blog | Referencia historica sobre VingCard MFC |

### 17.2 Recursos Externos

| Recurso | URL |
|---------|-----|
| SALTO software (trial) | Salto website (venta) |
| Lock Service 3G | software propietario de Assa Abloy; no se enlaza descarga no oficial |
| Assa Abloy access portal | https://access.assaabloy.com/ |
| MIWA card issuing manual | https://www.miwalock.com/wp-content/uploads/2018/05/08-Card_Issuing_sys.pdf |
| MIWA software video | https://www.youtube.com/watch?v=HJBi9Sm8oZk |
| Neflock website | https://neflock.com/ |
| Eversafelock website | https://www.eversafelock.com/ |
| Dormakaba security portal | https://www.dormakabagroup.com/en/security |
| DangerouseThings cruise clone thread | https://forum.dangerousthings.com/t/clone-a-cruise-card/23648/3 |
| \x00PM3IC\x00 repo | https://github.com/RfidResearchGroup/proxmark3 |
| UL-C default keys dictionary | https://github.com/RfidResearchGroup/proxmark3/blob/master/client/dictionaries/mfulc_default_keys.dic |

### 17.3 Claves Conocidas Publicas

| Sistema | Tipo | Clave |
|---------|------|-------|
| Saflok ULC | 3DES | `8052C60ECECCFC72444636426282202A` |
| Royal Caribbean / Celebrity / NCL | 3DES (default) | `425245414B4D454946594F5543414E21` ("BREAKMEIFYOUCAN!") |
| MIWA AL5H MFC | Key A | `MWALVH` (hex: `4D57414C5648`) |
| MIWA AL5H MFC | Key B | `MHALVH` (hex: `4D48414C5648`) |
| VingCard UL-AES (static, in dictionary) | AES | `921AAC1654B8D83A669A9012AE7C1222` |

> [!info] Procedencia de las claves de la tabla
> Todas las claves de esta tabla son claves publicas/default documentadas en tooling/investigacion publica (diccionarios de Proxmark3, charlas DEFCON, papers); no son secretos privados de ninguna instalacion concreta.

> [!warning] Las claves SALTO, VingCard KDF-diversificadas, y Onity site keys NO son publicas.
> En la comunidad existe capacidad de derivarlas para fines de investigacion.

---

## Crosslinks

- [[MIFARE Classic]]
- [[MIFARE Ultralight]]
- [[Saflok]]
- [[VingCard]]
- [[SALTO Systems]]
- [[Proxmark3 Comandos]]
- [[RFID Access Control]]
- [[Unsaflok]]
- [[SmartAir]]
- [[Responsible Disclosure RFID]]
- [[Magic Tags]]
- [[Ultralight C Auth]]
- [[KDF - Key Derivation Functions]]
- [[DESFire]]
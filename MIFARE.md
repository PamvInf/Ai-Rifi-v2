---
title: MIFARE
aliases:
 - MIFARE Classic
 - MIFARE Plus
 - MIFARE Ultralight
 - MIFARE Classic EV1
 - MF Classic
 - MF Plus
 - MF Ultralight
 - MFC
 - MFP
 - MFU
tags:
 - MIFARE
 - Classic
 - NXP
 - HF
 - Proxmark3
 - RFID
date: 2026-06-08
---

# MIFARE

> [!warning] Uso responsable
> Esta nota documenta investigación de seguridad, análisis técnico y modelos de amenaza sobre sistemas RFID/NFC/PACS. Úsala solo en laboratorio, hardware propio o entornos con autorización explícita. No debe aplicarse sobre sistemas ajenos, activos o en producción.

---

## Tabla de Contenidos

- [[#1. Analisis de clonabilidad y Tags Magicos]]
- [[#2. MIFARE Ultralight C (MFUC)]]
- [[#3. MIFARE Ultralight EV1 y Hoteles]]
- [[#4. Ataques a Claves - Nested, SEN, Hardnested]]
- [[#5. MIFARE Plus (MFP) - Profundidad Tecnica]]
 - [[#5.1 Introduccion y Niveles de Seguridad (SL0-SL3)]]
 - [[#5.2 Proceso de Provisionamiento y Transicion de SL]]
 - [[#5.3 Bloques de Configuracion B000 y B003]]
 - [[#5.4 Comando 7A - Sector Switch]]
 - [[#5.5 Comando 44h - SetConfigSL1]]
 - [[#5.6 Comando 76h - AuthNonFirst]]
 - [[#5.7 Comando AA03 - Commit Perso Directo a SL3]]
 - [[#5.8 SL2 - Security Level 2]]
 - [[#5.9 Volcado Rapido en SL3]]
 - [[#5.10 ACLs en SL3]]
 - [[#5.11 Estado Actual del Soporte MFP en PM3]]
- [[#6. HID SIO sobre MIFARE Classic]]
- [[#7. Sistema MTA/OMNY - Transporte Publico NY]]
- [[#8. Iron Logic - Analisis de KDF]]
- [[#9. Analisis de clonabilidad en Sistemas con Contadores/Rolling Codes]]
- [[#10. MIFARE Plus X 4K SL3 - Tarjeta de Autobus (Rapid Penang)]]
- [[#11. Sniffing + Inyeccion en Ultralight C]]
- [[#12. Troubleshooting]]
- [[#13. Tabla de Comandos Proxmark3]]
- [[#14. Referencias y Recursos]]

---

## 1. Analisis de clonabilidad y Tags Magicos

> [!info] Tipos de tags magicos mencionados
> - **Gen 1a** - Comando WUPC1 (0x40), acceso directo a todos los bloques
> - **Gen 2 / CUID** - Comando 0x20 para escritura de bloque 0, detectable por algunos lectores
> - **FUID** - Write Once, UID escribible una sola vez
> - **USCUID** - Permite clonar firma de originalidad (signature), se vende como "GDM" o "GDM IC"
> - **UMC** - Permite clonar firma, mas caro que USCUID
> - **HUID** - Gen2 con ACL de proteccion en sector 0 (copykey las configura)

### Identificacion de tipo de tag magico con PM3

```
hf mf info
```

La seccion "Magic Tag Information" mostrara el tipo:
- `Gen 1a`
- `Gen 2 / CUID`
- `Write Once / FUID`

### Verificacion de USCUID

Si al ejecutar `hf mf info` en un FUID se muestra informacion de USCUID, el tag podria ser un USCUID disfrazado.

> [!tip] Consejos de clonacion
> - Si el lector envia `0x40`, NO usar Gen1a
> - Si envia `0x20`, bloquear ese comando en USCUID
> - Para clonacion indetectable, un USCUID con lock-out es suficiente
> - Si el lector verifica la firma (signature), se necesita USCUID o UMC

### Comandos de clonacion

| Comando | Parametro | Descripcion |
|---------|-----------|-------------|
| `hf mf cload` | `-f <archivo>` | Cargar dump completo en tag Gen1 |
| `hf mf restore` | `-f <archivo> -k <keyfile.bin>` | Restaurar dump en tag Gen2 |
| `hf mf csetuid` | `<UID>` | Cambiar UID en tag Gen1 |
| `hf mf wrb` | (varios) | Escribir bloque en tag Gen2 |
| `hf mf csetblk` | `--blk 0 -d <datos>` | Escribir bloque 0 con comando magico Gen1 |
| `hf mf cwipe` | (sin parametros) | Limpiar toda la memoria de tag Gen1a a estado limpio |

### Proceso de clonacion paso a paso (Gen1a)

```
hf mf dump
hf mf cload -f dump_file.bin
```

### Proceso de clonacion (Gen2/CUID)

```
hf mf dump
hf mf restore -f dump_file.bin -k keys.bin
```

> [!warning] Si solo se necesita transferir datos SIN cambiar UID
> Para Gen1: usar `hf mf cload` y luego `hf mf csetuid` para restaurar UID original.
> Para Gen2: usar `hf mf wrb` para escribir bloques individuales sin tocar bloque 0.

### Formato del BCC (Block Check Character)

El byte BCC en bloque 0 es el XOR de los 4 bytes del UID.

```
analyse lrc -d 04725A3A
```

Resultado: BCC = 0x16

Formato completo de bloque 0: `<UID 4 bytes><BCC 1 byte><SAK><ATQA byte1><ATQA byte2><padding>`

Ejemplo: `04725A3A 16 08 04 00 6263646566676869`

---

## 2. MIFARE Ultralight C (MFUC)

> [!info] Caracteristicas del MFUC
> - Usa **2TDEA (2-key Triple DES)** de 112 bits, no es configurable
> - **Un solo key** por tag
> - RNG considerado seguro (a diferencia de MFC)
> - **NO tiene PWD-AUTH** (eso es Ultralight EV1)
> - Protocolo de autenticacion 3DES propio (comandos 1A/AF)

### Identificacion

```
hf mfu info
```

### Sniffing de comunicacion

```
hf 14a sniff
```

Luego analizar el trace:

```
hf mfu list -1
```

### Extraccion de clave

> [!warning] Limitaciones
> - El trafico MFUC esta **encriptado** - no se pueden obtener claves directamente del sniff
> - Se puede sniffar la comunicacion pero las claves NO estan en texto plano como en Ultralight EV1
> - Los datos de aplicacion (ej. datos del hotel) SI estan en texto plano durante la comunicacion

### Herramienta de verificacion

Referencia: [https://breakmeifyoucan.com/](https://breakmeifyoucan.com/)

Paper: [https://eprint.iacr.org/2024/1275.pdf](https://eprint.iacr.org/2024/1275.pdf)

Este paper describe multiples ataques contra Ultralight C:
- Verificacion de si el sistema usa KDF
- Metodos de evaluacion de seguridad

### Flujo de autenticacion MFUC

```
Tag -> Rdr: AUTH-1 (cmd 1A 00)
Tag -> Rdr: RndA (encriptado) [cmd AF]
Rdr -> Tag: RndB + RndA shifted [cmd AF]
Tag -> Rdr: RndB' (verificacion)
```

---

## 3. MIFARE Ultralight EV1 y Hoteles

### Sistema VingCard Signature (Assa Abloy)

> [!warning] Uso responsable
> Análisis de seguridad. Úsalo solo sobre hardware/credenciales propios o con autorización (pentest). Aplicarlo sobre sistemas ajenos es ilegal.

Observado en diversas instalaciones hoteleras (varias marcas) que despliegan VingCard Signature.

- Usa **Ultralight EV1** (no Ultralight C)
- Soporta llave en el telefono via app del operador
- Password en formato `1B PP PP PP PP` (4 bytes)

### Por que el password de UL EV1 es una debilidad

El esquema de PWD-AUTH de Ultralight EV1 transmite el comando de password (`1B PP PP PP PP`) por el aire sin cifrar. Como tecnica generica de analisis de seguridad sobre hardware propio, una captura pasiva de la comunicacion (`hf 14a sniff`) entre un tag y un lector deja el password en texto plano dentro del trace:

```
hf 14a sniff
```

```
trace list -t 14a
```

En el trace, el frame `1B PP PP PP PP` contiene el password en los 4 bytes posteriores a `1B`.

Implicacion defensiva: la debilidad existe porque UL EV1 valida con un password estatico de 32 bits enviado en claro, sin autenticacion mutua ni cifrado de sesion. Cualquiera con proximidad puede observarlo. Mitigacion: usar Ultralight AES / DESFire con autenticacion criptografica mutua, no derivar seguridad del secreto del PWD. Esto NO es una receta para abrir una puerta ajena, sino la razon por la que el factor de seguridad de UL EV1 es insuficiente.

### Dump completo de la tarjeta (sobre tag propio, una vez conocido el PWD)

```
hf mfu dump -k PPPPPPPP -f dump
```

### Ejemplo de dump de hotel Saflok

```
hf saflok decode -d <DUMP>
```

Salida decodificada (valores de instalacion ofuscados):
- Card Level: 0 (Guest Key)
- Opening Key: 2
- Lock ID: XXX
- Sequence and Combination: XXX
- Card Creation Date: 2026-05-23 12:05
- Expire Date: 2026-05-26 00:05
- Property ID: XXX

### Recursos compartidos

- Existen colecciones de muestras EV1 MF0UL11 para investigacion de formato
- Repositorios colectivos como proxdump.com agregan dumps de muestra

> [!warning] Que compartir y que no
> Comparte unicamente datos sinteticos o dumps de muestras/hardware propios. **Nunca** publiques credenciales activas (passwords, claves o dumps de tarjetas en uso por terceros): hacerlo expone instalaciones reales y puede ser ilegal. Antes de contribuir, generaliza los identificadores y elimina cualquier secreto funcional.

---

## 4. Ataques a Claves - Nested, SEN, Hardnested

### Tipos de ataques

| Ataque | Requisito | Descripcion |
|--------|-----------|-------------|
| Darkside | Solo tarjeta, PRNG debil | Necesita NACK del tag |
| Nested (Mfkey32) | Tarjeta + Lector | Captura intercambio de autenticacion |
| Nested Card-Only | Solo tarjeta | Necesita PRNG debil + known key |
| SEN (Static Encrypted Nonce) | Solo tarjeta | Nonce estatico encriptado |
| Hardnested | Solo tarjeta | PRNG duro, requiere mas datos |
| Mfkey64 | Tarjeta + Lector | Captura completa del intercambio |

### Ataque SEN (Static Encrypted Nonce)

> [!info] Flujo del ataque SEN
> 1. Se asume acceso solo a la tarjeta
> 2. Se obtiene la primera clave via Mfkey32 o claves backdoor
> 3. El nonce encriptado es estatico - solo se tiene `{nT}` y plaintext inmutable
> 4. Espacio de información muy reducido comparado con nested normal

Referencia paper doegox para reduccion de candidates: [https://eprint.iacr.org/2024/1275.pdf](https://eprint.iacr.org/2024/1275.pdf)

### Optimizacion de ataques

En un caso practico se reporto una reduccion de 30 minutos a ~10 minutos para ataques card-only con:
1. Probar las 3 claves backdoor primero
2. Luego proceder con el ataque normal
3. Static encrypted backdoor nested

### Claves backdoor FM11RF08S

Para tarjetas Fudan FM11RF08S:

```
script run fm11rf08s_recovery.py
```

> [!warning] Si el script no funciona
> 1. Reiniciar el PC
> 2. Ejecutar `hf mf info` (sanity check)
> 3. Ejecutar `script run fm11rf08s_recovery.py`

### Verificacion de PRNG

```
hf mf info
```

En la seccion "PRNG Information":
- `weak` = PRNG debil, vulnerable a darkside/nested
- `Static nonce... yes` = Nonce estatico
- `hard` = PRNG fuerte, requiere hardnested

### Comando `hf mf autopwn`

```
hf mf autopwn --1k -f mfc_default_keys.dic
```

> [!warning] Limitacion con KDF
> Si el sector usa KDF para derivar claves, `autopwn` con diccionario no funcionara. Se necesita sniffing o el algoritmo KDF.

### Datos del intercambio nested

Durante un ataque nested, los datos recopilados son:

```
uid | block_nr | key_A/B | nt1 | nt2 | ks1 | ks2
```


---

## 5. MIFARE Plus (MFP) - Profundidad Tecnica


### 5.1 Introduccion y Niveles de Seguridad (SL0-SL3)

| Nivel | Descripcion | Comandos | Crypto |
|-------|-------------|----------|--------|
| **SL0** | Fabrica, personalizable | WritePerso (A8) | AES-128 (solo provisionamiento) |
| **SL1** | Compatible con MFC | Crypto1 + AES limitado | Crypto1 + AES |
| **SL2** | Hibrdo (AES auth + Crypto1 data) | RATS + AES + Crypto1 | Ambos (poco documentado) |
| **SL3** | Full AES-128 | AES completo | AES-128 con encrypted exchange |

### Variantes de chips MFP

| Chip | Memoria | EAL | Notas |
|------|---------|-----|-------|
| **MFP SE** | 1K | Ninguno | El mas comun, solo key 9003 funcional en SL1 |
| **MFP S** | 2K/4K | Si | Identico al SE pero con EAL |
| **MFP EV2** | 2K | Si | Soporta commit perso directo a SL3 via AA03 |
| **MFP X** | 4K | Si | Soporta todos los niveles |
| **MFP+X** | Variable | Si | Mencionado en infopapers de NXP |

### Identificacion

```
hf mfp info
```

Ejemplo de salida MFP EV2 2K:

```
UID: 04 87 39 DA 6D 1E 90
Batch number: 21 10 76 30 30
Production date: week 33 / 2024

Hardware Information:
 Vendor Id: NXP Semiconductors Germany
 Type: 0x02 ( Plus )
 Subtype: 0x01
 Version: 22.0 ( Plus EV2 )
 Storage size: 0x16 ( 2048 bytes )
 Protocol: 0x04 ( ISO 14443-3 MIFARE, 14443-4 )
```

### 5.2 Proceso de Provisionamiento y Transicion de SL

#### SL0 -> SL1

1. Escribir claves necesarias:
 - Key 9000 (Card Master Key)
 - Key 9001
 - Key 9003 (SL3 Switch Key)

```
hf mfp chkey --ki 9000 -k <AES_key_16bytes>
hf mfp chkey --ki 9001 -k <AES_key_16bytes>
hf mfp chkey --ki 9003 -k <AES_key_16bytes>
```

2. Commit personalization:

```
hf mfp commit
```

Esto envia `02AA` para evolucionar a SL1.

#### SL1 -> SL3

En SL1, autenticar contra key 9003:

```
hf mfp auth4 --ki 9003 -k <AES_key_16bytes>
```

Si la autenticacion tiene exito, el chip transiciona a SL3 automaticamente.

> [!warning] En MFP SE
> En MFP SE, **solo key 9003 funciona en SL1**. Las keys 9000, 9001, 9004 NO son accesibles en SL1. Solo se puede escribir key 9004 durante el provisionamiento (SL0).

#### SL0 -> SL3 directo (EV2 only)

Para chips EV2, existe un camino directo:

```
Comando: AA 03
```

Esto se ha verificado experimentalmente via Taplinx SDK. Solo disponible en la interfaz EV2 del SDK.

> [!warning] NO funciona en MFP SE o EV0
> El comando AA03 es especifico de EV2. En chips SE, escribir a key 9003 y luego intentar commit resulta en comportamiento impredecible.

#### Key 9002 y SL2

> [!danger] SL2 abandonado por NXP
> - Key 9002 no es escribible en chips MFP SE recientes (semana 36/2024)
> - SL2 fue removido de EV2
> - No esta presente en Taplinx SDK
> - NXP aparentemente elimino SL2 de los dies

### 5.3 Bloques de Configuracion B000 y B003

> [!warning] PROBLEMA ABIERTO - Sin documentacion publica
> Los bloques de configuracion B000-B003 estan bajo NDA de NXP. No existe documentacion publica sobre su layout exacto.

#### Bloque B000 - Configuracion General

Ejemplo conocido del paper JMY600:
```
000f ffff ffff ffff ffff ffff ffff ffff
```

Ejemplo del foro NXP (usuario de Taiwan):
```
000f 0000 aa00 0000 0000 0000 0000 0000
```

**Byte 0**: Maximo de comandos sin MAC (`0F` = 15)
**Byte 4**: Relacionado con habilitar sector SL3 switch (`AA` segun foro NXP)

Se ha confirmado experimentalmente que el **byte 4 esta directamente relacionado con sector SL upgrades**.

#### Bloque B003 - Configuracion de Antena (Random ID, Proximity Check)

> [!danger] ESCRIBIR EN B003 DESTRUYE LA INTERFAZ CONTACTLESS
> Cualquier escritura en B003 en chips MFP ha resultado en la destruccion permanente de la interfaz contactless. La interfaz contact (smartcard) sigue funcionando.

Mapa de bits usable/encontrado (via binary search en smartcard MFP EV2):

```
Mascara de bits validos: 3f000000ff01030000ffff007f000000
```

Mapa detallado:
```
xxyyyyyy XX XX ?? yyyyyyyy xxxxxxxy xxxxxxyy ?? ?? yyyyyyyy yyyyyyyy XX xyyyyyyy XX XX XX
```

- `x` = bit no usable
- `y` = bit usable
- `X` = semibyte no usable
- `?` = incierto (error 0D vs 0F)

**Codigos de error del chip**:
- `90` = Escritura exitosa
- `0F` = General IC failure (no explicable)
- `0D` = Posiblemente relacionado con proximity check sin key configurada
- `0B` = Command not available

#### Esfuerzos para encontrar Random ID

En pruebas de comunidad se probaron las 4 combinaciones de los primeros 2 bits del byte 0 en B003:
```
00, 01, 10, 11
```
Todas destruyeron el chip (interfaz contactless).

Tambien se probo con JCOP config check en smartcard EV2: el bit de random UID en JCOP config (10A5) no cambio con ninguna combinacion.

> [!tip] Posible inspiracion de DESFire Light
> Una hipotesis tecnica planteada es que DESFire Light tiene un byte de configuracion con:
> - Bits 0-1: RFU
> - Bit 2: Random UID
> - Bit 3: Proximity Check
> Si MFP usa un formato similar, `02` en byte 0 habilitaria Random UID. Pero escribir `02` en B003 destruye el tag.

### 5.4 Comando 7A - Sector Switch

> [!warning] NO FUNCIONAL ACTUALMENTE
> El comando 7A para upgrade individual de sectores a SL3 no funciona. Se cree que esta controlado por B000 byte 5/16.

Formato esperado:
```
7A <5 bytes de datos>
```

- Error `0C` = Longitud incorrecta
- Error `06` = Sin permisos
- Nunca se obtuvo `90` (exito)

Taplinx SDK muestra:
```
void sectorSwitchToSL3(
 IKeyData sectorSwitchKey, // ki 9006
 int keyBBlockNumber, // ej. key 3F = 63 = 31B
 IKeyData blockKeyB // key B del sector
)
```

Flujo inferido: `RATS -> Auth Key B -> AuthUpgrade 9006`

### 5.5 Comando 44h - SetConfigSL1

Descubierto via decompilacion de Taplinx:
- `4400` = Habilitar Virtual Card (ISO 14443-4)
- `4401` = Deshabilitar Virtual Card

Se debe autenticar con key 0A primero, luego enviar el comando.

### 5.6 Comando 76h - AuthNonFirst

Formato: `76[KI reversed]`

Permite autenticacion subsequente sin re-hacer el handshake completo.

Se ha implementado experimentalmente con exito la autenticacion 76h con calculo de IVs correcto:
- IV para lectura: `0000-00[TI]`
- IV para escritura: `[TI]0000---00`

> [!warning] Limite
> 76h solo acepta sector keys, no keys de configuracion.

### 5.7 Comando AA03 - Commit Perso Directo a SL3

Verificado en MFP EV2:

```
AA 03
```

Esto permite ir directamente de SL0 a SL3 sin pasar por SL1. Solo funciona en chips EV2.

### 5.8 SL2 - Security Level 2

> [!warning] SL2 es practicamente inutilizable y abandonado

Comportamiento observado:
1. El chip rechaza comandos Crypto1 (6000) sin RATS - NACK 04
2. Despues de RATS, se puede hacer AES auth
3. Pero NO se pueden usar comandos MFC despues del AES auth
4. No hay forma clara de leer/escribir memoria

Hipotesis: AES handshake genera claves Crypto1 que se usan para los sectores, pero no esta claro si es un keystream predeterminado o se necesita auth Crypto1 real.

### 5.9 Volcado Rapido en SL3

Se ha implementado experimentalmente un dumper optimizado para MFP en SL3.

**Tiempos de volcado**:

| Chip | Tiempo | Notas |
|------|--------|-------|
| MFP SE 1K | ~3 segundos | Todas las claves iguales |
| MFP EV2 2K | ~6 segundos | Con claves diferentes por sector |
| MFP 4K | ~12 segundos | Aproximado |

**Optimizaciones implementadas**:
- Sin reinicio de tag entre sectores
- Sin reinicio de crypto entre operaciones
- Multi-sector auth: si sectores comparten claves, no se re-autentica
- Eliminacion de reads con MAC cuando es posible

**Optimizacion de velocidad**:
- Sin encrypted exchange: ~9k + 24k unidades de tiempo
- Con encrypted exchange: ~16k (verify+MAC) + 33.4k (transmision) unidades
- Mejora: **1.6x** en velocidad total, **2.4x** en verificacion

> [!info] Multi-sector auth
> "Multi-sector auth" en MFP significa que si sectores comparten la misma clave AES, una re-autenticacion no es necesaria. Sin embargo, al cambiar a una nueva clave, la sesion anterior se pierde.

### 5.10 ACLs en SL3

En SL3, los sector trailers tienen **5 bytes de ACL** en vez de los 4 bytes de MFC.

**Byte 5 (byte 0 del trailer)** = Byte de flujo encriptado (encrypted flow byte)

La tarjeta establece automaticamente todos a `0F` al upgrade a SL3, que significa acceso encrypted o plaintext.

Comando para decodificar ACL:

```
hf mfp acl -d 0fff0780
```

> [!warning] ACLs invalidas
> - Si se corrompe el ACL de un sector, el sector se vuelve ilegible e escribible permanentemente
> - La autenticacion sigue funcionando pero toda lectura/escritura falla
> - Esto tambien aplica a MFC EV1 - corromper ACL del sector antes de la firma produce el mismo efecto

Reglas:
- Un semibyte como sea necesario, el otro invertido (como MFC)
- En sectores de 4 bloques: 1 bit = 1 bloque
- En sectores de 16 bloques: 1 bit = 4 bloques
- Si se flipa un bit, el bloque pasa a encrypted-only

### 5.11 Estado Actual del Soporte MFP en PM3

**Funcional**:
- AES-128 Auth (70h/73h)
- Auth 76h (non-first)
- Full personalizacion en SL0
- SL transitioning (SL0->SL1, SL1->SL3)
- Encrypted read/write en SL3
- Commit Perso a SL3 (EV2 via AA03)
- Dump rapido en SL3
- ECC signature verification
- ACL decode

**No funcional / Desconocido**:
- Random ID (necesita layout de B003)
- Comando 7A (sector SL switch - controlado por B000)
- Per-sector SL3 enabling (mismo)
- Per-sector SL1SL3Mix (mismo)
- SL2 completo
- Comando 44h en SL1 (SetConfig)
- Proximity check (F2h no funcional, F0h toma 0 bytes)
- Transaction MACs
- Transaction Timers
- Virtual Cards
- Bloques B000/B003 sin documentar

**Commits clave**:
- Crypto completo: [commit a523c1e](https://github.com/RfidResearchGroup/proxmark3/commit/a523c1e062d4319394a3da898859d508ce3ee060)
- Keyspace addressing: [commit 0462375](https://github.com/RfidResearchGroup/proxmark3/commit/046237500be4a9a685b15bd01ccdce3d63e2bd4b)

**Claves por defecto MFP SE descubiertas**:

| Sector | Key A | Key B |
|--------|-------|-------|
| S16-S31 | `4823741386AB` | `326587C3D17F` |

Estas claves son consistentes entre tarjetas MFP SE y los sectores son "visibles" pero no legibles (auth funciona pero reads fallan).

> [!info] Procedencia
> Claves default consistentes entre tarjetas MFP SE descubiertas en research público (no son secreto privado de una instalación concreta; son un comportamiento de fábrica del chip documentado por la comunidad).

**Paper ANs solicitados**:
- AN576212
- AN12784

> [!tip] Taplinx SDK como fuente
> Se ha documentado en comunidad que el Taplinx SDK de NXP es una mina de oro para:
> - Comandos y formatos de configuracion
> - Flujos de autenticacion
> - Funcionalidades no documentadas publicamente
> Se necesita cuenta NXP Developer Center. Licencia online que verifica con servidor de NXP antes de ejecutar codigo.
> Documentacion: https://docs.nxp.com/bundle/UG10046/page/topics/api_description.html

---

## 6. HID SIO sobre MIFARE Classic

### Contexto del caso

Caso practico reportado en comunidad: sistema HID usando MIFARE Classic 1K con datos SIO (Secure Identity Object) encriptados. Lectores configurados con **elite key** por un integrador anterior.

### Limitaciones

> [!warning] Elite Key = Vendor Lock-in
> - Las claves SIO estan diversificadas por tarjeta
> - Se necesita el Elite Key para codificar nuevas tarjetas
> - HID no ofrece un metodo para resetear lectores con Elite Key ajeno
> - El integrador original es el unico que puede proporcionar nuevas credenciales

### Opciones

| Opcion | Viabilidad | Descripcion |
|--------|-----------|-------------|
| CP1000 + Elite Key | Si se obtiene | Programador de tarjetas HID |
| HID Asure ID + key files | Si HID los proporciona | Software de codificacion |
| Solicitar nuevo ICE | Posible | Request nuevo ICE key de HID, reemplazar en lectores |
| Downgrade attack | Arriesgado | Lectores tienen tipos legacy habilitados |

> [!info] ICE (Integrated Circuit Encoder)
> HID puede proporcionar un nuevo ICE key a la organizacion. Con este se pueden reemplazar las claves en los lectores y usar un CP1000 para crear nuevas credenciales.

### MFC SE con ICE posterior

Se observo que las claves ICE1803 para Mifare SE son demasiado largas, al igual que con iCLASS, lo que sugiere como hipotesis que los ICEs mas recientes podrian diversificar claves para Mifare SE usando la SE KDF.

---

## 7. Sistema MTA/OMNY - Transporte Publico NY

### Tipos de tarjetas

| Tipo | Chip | Uso |
|------|------|-----|
| OMNY Card (plastico) | DESFire EV2 + EMV (dual mode) | Pago general |
| White tickets (desechables) | Ultralight C (MFUC) | Transfer/pago en efectivo |
| Student passes | Ultralight C | Estudiantes |
| Employee passes | DESFire | Empleados |

### Seguridad OMNY

- Tickets desechables usan MFUC con 2TDEA
- Key lock bits configurados
- Claves probablemente diversificadas via KDF
- Lectores OMNY (Cubic) usan NXP SAMAV2 para operaciones UC/DESFIRE
- Fare almacenado en la tarjeta (herencia MetroCard)

### MetroCard (sistema anterior)

> [!info] Debilidades conocidas de MetroCard
> - Banda magnetica, datos en texto plano little-endian
> - Fare almacenado en la tarjeta
> - Servidores centrales solo para backend storage cada X swipes
> - Se podia romper el sistema configurando un serial NULL
> - Campos para tipo de tarjeta: normal, student, reduced fare, employee, police, fire
> - Turnstiles corrian OS/2 Warp
> - Vending machines corrian Windows 2000

---

## 8. Iron Logic - Analisis de KDF

### Contexto

En un caso practico se analizo el formato de salida de un lector Iron Logic, buscando el algoritmo que convierte UID de 4 bytes en output de 6 bytes.

### Datos de ejemplo

```
UID -> Output
861B4D00 -> B417223D26F0
861B4D01 -> B417223D3962
871B4DB0 -> DCB3CE7FA756
871B4DB1 -> DCB3CE7F4F17
...
871B4DFF -> DCB3CE7FCB2F
```

### Patron observado

Para `871B4Dxx`: los primeros 4 bytes del output (`DCB3CE7F`) permanecen constantes, solo cambian los ultimos 2 bytes.

### Metodologia de analisis recomendada

1. **Recopilar UIDs con bits individuales seteados**: `00000000, 00000001, 00000002, 00000004, ..., 80000000`
2. **Probar combinaciones de bits**: `00000003, 00000005, etc.`
3. **Verificar si los patrones cambian significativamente**
4. **Si no cambian**: se ha encontrado la KDF

> [!tip] Recomendacion
> Con suficientes muestras se puede deducir el comportamiento completo. La KDF de Iron Logic no es criptografica, por lo que es recuperable con suficientes pares UID->output.

---

## 9. Analisis de clonabilidad en Sistemas con Contadores/Rolling Codes

### Sistemas conocidos con counters

| Sistema | Region | Tipo |
|---------|--------|------|
| Mifare-Marshal | Rusia | Counter sincronizado |
| Eltis EMF | Rusia | Counter sincronizado |
| Sistemas chinos | China | Rolling codes |
| Sistema ICT | Francia | Counter sync |

### Comportamiento

- Reader mantiene contador sincronizado con la tarjeta
- Si el contador no coincide, el reader desactiva la tarjeta
- Un clon funcionaria **una sola vez** y luego desactivaria tanto el clon como el original

### GDM Tags y Shadow Mode

Tags GDM (China, 3+ anos) supuestamente funcionan en sistemas con rolling codes:

> [!warning] Mecanismo incierto
> Hipotesis mas aceptada: el reader lee el counter de la tarjeta y lo usa como valor actual sin verificar que fue incrementado. Si esto es cierto:
> 1. GDM en "shadow mode" no incrementa el counter
> 2. El reader lee el counter original
> 3. Lo usa como nuevo valor de referencia
> 4. El clon funciona indefinidamente

Como hipotesis, podria funcionar solo con tarjetas nuevas, preservando un flag de "new card enrollment".

---

## 10. MIFARE Plus X 4K SL3 - Tarjeta de Autobus (Rapid Penang)

### Especificaciones

```
Chip: NXP MIFARE Plus X (MF1PLUS80)
Memory: 4KB, 256 blocks across 40 sectors
UID: 7 bytes (<UID_EJEMPLO>)
SAK: 0x20
ATQA: 0x0042
ATS: 0C 75 77 80 02 C1 05 2F 2F 01 BC D6
Security Level: SL3 (AES-128, full ISO 14443-4)
Protocol: ISO 14443-4 Type A
PRNG: None - no Crypto-1
```

### Resultados de intentos de ataque

| Metodo | Resultado |
|--------|-----------|
| Default keys (FFFFFFFFFFFF, etc.) | Auth error |
| Darkside | No Crypto-1 PRNG presente |
| Nested/Hardnested | No aplica (SL3) |
| `hf mfp chk -s 0 -e 39` | Pendiente de probar |

> [!info] Conclusiones
> El sistema esta correctamente asegurado con AES-128 (un sistema inseguro habria sido mas decepcionante desde el punto de vista de robustez). Se necesitaria sniffing del lector para obtener datos.

---

## 11. Sniffing + Inyeccion en Ultralight C

### Concepto planteado en comunidad

Una hipotesis tecnica planteada: despues de sniffar la autenticacion 3DES exitosa entre lector y tarjeta, el PM3 podria inyectar comandos READBLOCK adicionales aprovechando que la tarjeta ya confia en el lector.

```
PM3 |30 29 C1 14| -> READBLOCK(44) (comando inyectado por PM3)
Tag |datos... -> Respuesta de la tarjeta
PM3 |30 2A 5A 26| -> READBLOCK(45)
Tag |datos...
```

### Resultado

- Blocks 44-46 respondieron con datos (pages de configuracion)
- Block 47 respondio con `00(4)` - NACK, indicando que esta **read protected**
- Los blocks 44-47 son las paginas de key del Ultralight C

> [!warning] Limitacion confirmada
> Las paginas de key estan protegidas contra lectura. Incluso despues de pasar la autenticacion 3DES, no se pueden leer las claves. El PM3 en `hf mfu dump` muestra las claves porque ya las conoce de la autenticacion, no porque las lea de la tarjeta.

---

## 12. Troubleshooting

### Problema: Tag Gen1a brickeado despues de escribir UID de 7 bytes en tag de 4 bytes

| Sintoma | Causa | Solucion |
|---------|-------|----------|
| `wupC1 error` al intentar comandos magicos | Block 0 corrupto con datos de 7 bytes | Verificar tipo real del tag |
| `BCC0 incorrect` en `hf mf info` | BCC no coincide con UID | `hf 14a config --bcc ignore` |
| `hf mf cwipe` no funciona | Tag puede no ser Gen1a real | Verificar con tag conocido |
| `hf search` no encuentra tag | Interfaz dañada | `hf 14a config --rats skip --cl2 skip --atqa fix` |

**Proceso de recuperacion**:

1. Configurar PM3 para ignorar BCC:
```
hf 14a config --bcc ignore
```

2. Intentar wipe magico:
```
hf mf cwipe
```

3. Si cwipe falla, escribir bloque 0 manualmente:
```
hf mf csetblk --blk 0 -d <UID_4bytes><BCC>0804000000000000000000
```

4. Restaurar configuracion estandar:
```
hf 14a config --std
```

> [!warning] AI para RFID
> Leccion aprendida en comunidad: los modelos de IA generalista rinden mal en este dominio. Al ser un tema de nicho, tienden a alucinar gran parte de las respuestas si no se conoce ya la solucion correcta para contrastar.

### Problema: CUID no detectado por lector despues de clonar

| Sintoma | Causa | Solucion |
|---------|-------|----------|
| Lector detecta original pero no el clon | Timing diferente entre tag original y clon | Sniffear comunicacion con PM3 |
| Lector rechaza tag | Deteccion de CUID vs original | Probar USCUID en vez de CUID |
| Clon funciona solo una vez | Sistema con counter sincronizado | Ver seccion de rolling codes |

### Problema: `wrong key file size` en `hf mf wipe`

| Error | Causa | Solucion |
|-------|-------|----------|
| `got 5313, expecting 60, 216, 192, or 480` | Formato de archivo incorrecto | `hf mf` es solo para MIFARE Classic, no DESFire |
| `got 1024` | Tamano incorrecto | Para DESFire usar `hf mfdes` |

### Problema: MFP EV2 aparece como "counterfeit" en TagInfo

| Causa | Nota |
|-------|------|
| Key de originalidad diferente | MFP en smartcard usa key distinta |
| No es un problema real | Funcionalidad no afectada |

### Problema: `hf mf sen` funciona pero restore en CUID no funciona

| Sintoma | Causa | Solucion |
|---------|-------|----------|
| Dump correcto pero clon no funciona | Tag original tiene LF + HF | Verificar si el tag tiene componente LF (EM410x) |
| Reader no detecta clon | Falta componente LF | Clonar tambien LF: `lf em 410x clone --id <10_digit_id>` |

### Problema: FM11RF08S con sector KDF no atacable

| Sintoma | Causa | Solucion |
|---------|-------|----------|
| `hf mf autopwn` no encuentra keys | Sector usa KDF | Reiniciar PC, `hf mf info`, `script run fm11rf08s_recovery.py` |

---

## 13. Tabla de Comandos Proxmark3

### Comandos MIFARE Classic

| Comando | Parametros | Descripcion |
|---------|-----------|-------------|
| `hf mf info` | | Informacion completa del tag MFC |
| `hf mf dump` | `[-f archivo]` | Volcar todos los sectores |
| `hf mf wipe` | `-k <keyfile>` | Limpiar tarjeta con claves proporcionadas |
| `hf mf autopwn` | `--1k -f <diccionario>` | Ataque automatico completo |
| `hf mf sen` | | Ataque Static Encrypted Nonce |
| `hf mf wrbl` | `-b --blk <n> -k <key> -d <data>` | Escribir bloque |
| `hf mf rdbl` | `-b --blk <n> -k <key>` | Leer bloque |
| `hf mf chk` | `-s <start> -e <end>` | Check de claves por sector |
| `hf mf cload` | `-f <archivo>` | Cargar dump en Gen1 |
| `hf mf csetblk` | `--blk <n> -d <data>` | Escribir bloque con comando magico Gen1 |
| `hf mf csetuid` | `<UID>` | Cambiar UID en Gen1 |
| `hf mf cwipe` | | Limpiar tag Gen1a completamente |
| `hf mf restore` | `-f <archivo> -k <keyfile>` | Restaurar dump en Gen2 |
| `hf mf list` | `-r` | Listar trace con respuestas raw |

### Comandos MIFARE Plus

| Comando | Parametros | Descripcion |
|---------|-----------|-------------|
| `hf mfp info` | | Informacion del tag MFP |
| `hf mfp auth4` | `--ki <key_id> -k <AES_key>` | Autenticacion AES-128 |
| `hf mfp chkey` | `--ki <key_id> -k <AES_key>` | Cambiar clave AES |
| `hf mfp commit` | | Commit personalization (SL0->SL1) |
| `hf mfp dump` | | Volcar tag MFP en SL3 |
| `hf mfp rdbl` | `-p --nmr --blk <n>` | Leer bloque encrypted/plain |
| `hf mfp rdsc` | | Leer sector completo |
| `hf mfp acl` | `-d <hex_acl>` | Decodificar ACL de SL3 |
| `hf mfp chk` | `-s <start> -e <end>` | Check de claves AES por sector |

### Comandos MIFARE Ultralight

| Comando | Parametros | Descripcion |
|---------|-----------|-------------|
| `hf mfu info` | | Informacion del tag MFU |
| `hf mfu dump` | `-k <key> -f <archivo>` | Volcar tag MFU |
| `hf mfu cauth` | `--key <3DES_key>` | Autenticacion MFU C |
| `hf mfu list` | `-1` | Listar trace MFU |

### Comandos Genericos HF

| Comando | Parametros | Descripcion |
|---------|-----------|-------------|
| `hf 14a sniff` | | Capturar comunicacion RF |
| `hf 14a reader` | | Leer informacion basica del tag |
| `hf 14a config` | `--bcc ignore` / `--rats skip --cl2 skip --atqa fix` / `--std` | Configurar comportamiento 14a |
| `hf search` | | Buscar tags automaticamente |
| `trace list` | `-t 14a` | Listar trace capturado |
| `hf saflok decode` | `-d <hex_data>` | Decodificar datos Saflok |

### Comandos LF

| Comando | Parametros | Descripcion |
|---------|-----------|-------------|
| `lf search` | | Buscar tags LF |
| `lf em 410x clone` | `--id <10_digit_id>` | Clonar EM410x a T5577 |

### Scripts

| Script | Descripcion |
|--------|-------------|
| `script run fm11rf08s_recovery.py` | Recuperar claves de Fudan FM11RF08S |
| `analyse lrc` | Calcular checksum LRC/XOR |

### Herramientas externas mencionadas

| Herramienta | Uso |
|-------------|-----|
| NFC TagInfo (NXP) | Identificacion y verificacion de firma |
| MCT (Android) | MIFARE Classic Tool para Android |
| Taplinx SDK | SDK NXP para desarrollo con MIFARE |
| proxdump.com | Repositorio colectivo de dumps |

---

## 14. Referencias y Recursos

### Papers y Documentacion

| Recurso                                    | URL / Referencia                                                                                                                                                           |
| ------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Paper doegox (nested/reduccion candidates) | [https://eprint.iacr.org/2024/1275.pdf](https://eprint.iacr.org/2024/1275.pdf)                                                                                             |
| Break Me If You Can (MFUC attacks)         | [https://breakmeifyoucan.com/](https://breakmeifyoucan.com/)                                                                                                               |
| NXP AN10833 (Tag Identification)           | Application Note de NXP (documento PDF)                                                                                                                                     |
| NXP UG10046 (Taplinx API)                  | [https://docs.nxp.com/bundle/UG10046/page/topics/api_description.html](https://docs.nxp.com/bundle/UG10046/page/topics/api_description.html)                               |
| NXP MFP+X Infopapers                       | Infopapers de NXP (referenciados en comunidad)                                                                                                                            |
| Magic Cards Notes                          | [https://github.com/RfidResearchGroup/proxmark3/blob/master/doc/magic_cards_notes.md](https://github.com/RfidResearchGroup/proxmark3/blob/master/doc/magic_cards_notes.md) |

### Commits PM3 Clave

| Commit | Descripcion |
|--------|-------------|
| [a523c1e](https://github.com/RfidResearchGroup/proxmark3/commit/a523c1e062d4319394a3da898859d508ce3ee060) | Crypto completo MFP: encrypted read/write, IVs, addressing |
| [0462375](https://github.com/RfidResearchGroup/proxmark3/commit/046237500be4a9a685b15bd01ccdce3d63e2bd4b) | Keyspace addressing para MFP |

### Crosslinks

- [[DESFire]] - MIFARE DESFire (EV1/EV2/EV3)
- [[MIFARE]] - Familia completa MIFARE
- [[iCLASS]] - HID iCLASS y SIO
- [[Hitag family]] - Familia Hitag
- [[Control de acceso fisico (PACS)]] - Control de acceso fisico
- [[ISO 14443A]] - Estándar ISO 14443 Tipo A
- [[ISO 14443B]] - Estándar ISO 14443 Tipo B
- [[ISO 15693]] - Estándar ISO 15693
- [[T55xx - T5577]] - Tags T55xx/T5577
- [[Tags LF de 125 kHz]] - Tags LF 125 kHz
- [[82xx family]] - Familia 82xx
- [[EM4170]] - EM4170
- [[EM4305 - EM4469]] - EM4305/EM4469
- [[ePassport]] - Pasaportes electronicos
- [[FeliCa]] - Sony FeliCa
- [[LEGIC Prime]] - LEGIC Prime
- [[LEGIC Advant]] - LEGIC Advant
- [[SEOS]] - HID SEOS
- [[CryptoRF]] - CryptoRF
- [[CIPURSE]] - CIPURSE
- [[RFID UHF]] - RFID UHF
- [[Banda magnetica (magstripe)]] - Banda magnetica (MetroCard, etc.)
- [[Modding de hardware]] - Modificaciones hardware
- [[Codigos de barras y Digimarc]] - Codigos de barras
- [[Depotting y teardown de hardware]] - Teardown de hardware
- [[DRM en consumibles RFID]] - DRM en productos RFID
- [[ISO 7816 - Smartcards]] - Smartcards ISO 7816
- [[Tags FDX-B de 134 kHz]] - Tags de animales
- [[Tags en frecuencias poco comunes]] - Tags en frecuencias inusuales
- [[Control de acceso en ascensores]] - PACS en ascensores

---
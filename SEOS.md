---
title: "HID SEOS"
aliases:
 - SEOS
 - Seos
 - HID SEOS
 - iClass SEOS
 - SEOS Protocol
tags:
 - SEOS
 - HID
 - HF
 - access-control
 - Proxmark3
 - Flipper-Zero
 - iClass
 - SIO
 - zero-key
 - credential-research
date: 2026-06-08
---

# HID SEOS - Referencia Completa

> [!warning] Uso responsable
> Esta nota documenta investigación de seguridad, análisis técnico y modelos de amenaza sobre sistemas RFID/NFC/PACS. Úsala solo en laboratorio, hardware propio o entornos con autorización explícita. No debe aplicarse sobre sistemas ajenos, activos o en producción.

---

## Tabla de Contenidos

- [[#1. Arquitectura y Conceptos Fundamentales de SEOS]]
- [[#2. Tipos de Credenciales SEOS]]
- [[#3. Estructura de Claves (Keysets)]]
- [[#4. OID y Diversificadores]]
- [[#5. Comandos Proxmark3 para SEOS]]
- [[#6. Zero Key SEOS]]
- [[#7. Subspace Relay]]
- [[#8. SEOS Compatible - Flipper Zero App (bettse)]]
- [[#9. Bleeding Edge Bugs y Fixes en Proxmark3]]
- [[#10. Escritura y Encoding de SEOS]]
- [[#11. Ataques de Relay]]
- [[#12. Seguridad y Estado de las Claves]]
- [[#13. Lectores HID y Configuracion]]
- [[#14. Formatos Fisicos SEOS]]
- [[#15. SAM Cards y CP1000]]
- [[#16. Troubleshooting]]
- [[#17. Recursos Externos y Charlas]]
- [[#18. Glosario]]

---

## 1. Arquitectura y Conceptos Fundamentales de SEOS

> [!info] Que es SEOS
> HID SEOS es un protocolo de credenciales de acceso multi-aplicacion sobre tecnologia RFID HF (13.56 MHz). Funciona sobre multiples portadores: Mifare Classic, iCLASS, iCLASS SE, DESFire, y nativo SEOS. Utiliza AES-128 o 2K3DES con CMAC para criptografia.

SEOS es una plataforma multi-aplicacion. Cada credencial puede contener multiples **ADF** (Application Data Files) y un **GDF** (Global Data File).

### Componentes del protocolo

| Componente | Descripcion |
|---|---|
| **GDF** (Global Data File) | Archivo global de administracion del tarjeta. Contiene metadata, ACLs globales, y administracion de aplicaciones. Requiere claves de nivel integrador/admin. |
| **ADF** (Application Data File) | Aplicacion individual en la tarjeta (ej: PACS - Physical Access Control). Cada ADF tiene sus propias claves y diversificador. |
| **SIO** (Secure Identity Object) | Objeto de identidad seguro. Blob ASN.1 firmado que contiene los datos PACS. Similar a un certificado X.509 pero con claves simetricas. |
| **Diversificador** | Valor unico por tarjeta/ADF usado para derivar claves diversificadas desde la clave maestra via KDF. |
| **Privacy Key** | Par de claves (ENC + MAC) usadas para cifrar el diversificador durante la seleccion del ADF. Protege la privacidad del tarjeta. |
| **Auth Key** | Clave usada para autenticacion mutua (challenge-response). Diversificada por tarjeta. |
| **KDF** | Key Derivation Function basada en NIST SP 800-108 usando AES+CMAC. Genera claves diversificadas desde la maestra. |

### Flujo de comunicacion SEOS

1. **Select AID** - Seleccion del applet SEOS (`A0000004400001010001`)
2. **Select ADF** - Seleccion del ADF especifico con OID
3. **Get Challenge (GA1)** - El tarjeta retorna RND.ICC + criptograma cifrado con Privacy Key
4. **General Authenticate 2 (GA2)** - Autenticacion mutua con Auth Key
5. **Get Data** - Lectura de datos (SIO/PACS) del ADF
6. **Put Data** - Escritura de datos en el ADF

### Criptografia

- **Algoritmos de cifrado**: AES-128 CBC (silicio nuevo) o 2K3DES CBC (silicio antiguo)
- **Algoritmos de MAC**: SHA-256 (AES) o SHA-1 (3DES)
- **KDF**: NIST SP 800-108 usando AES+CMAC
- **AES ha demostrado ser robusto** con el tiempo (a diferencia de los RNG debiles de iCLASS legacy)

> [!tip] Diseno de seguridad
> En analisis de comunidad se describe el SIO como equivalente a un certificado X.509 adaptado para usar claves simetricas y un SAM que las haga cumplir, en lugar de claves publicas. Si se entiende como se crean los certificados digitales (la idea de normalizar estructuras y firmar sobre ellas), el diseno resulta evidente y esta muy bien planteado.

### Estructura ASN.1 en SEOS

Los datos SEOS usan codificacion TLV (Tag-Length-Value) siguiendo ASN.1:

| Tag | Significado |
|---|---|
| `CD 02` | Respuesta cifrada al Select (CD02) |
| `85` | Criptograma cifrado |
| `8E` | MAC |
| `06` | OID |
| `CF` | Diversificador |
| `FF 00` | Objeto de datos PACS |
| `FF 41` | Objeto de datos alternativo |
| `FF 70`-`FF 7F` | Claves dentro del ADF |
| `FF 30`-`FF 7F` | Rango reservado para objetos internos |

### Restricciones de diseno

SEOS fue disenado para funcionar sobre tecnologia existente (Mifare Classic, iCLASS) con restricciones de espacio severas. Como efecto secundario, es aproximadamente tan rapido como se puede lograr sobre esas tecnologias manteniendo seguridad AES-128.

---

## 2. Tipos de Credenciales SEOS

### Silicio antiguo vs nuevo

| Tipo | Cifrado | MAC | Diversificador | Notas |
|---|---|---|---|---|
| **Silicio antiguo** | 2K3DES CBC | SHA-1 | 8 bytes | Primer ano de SEOS, restricciones de exportacion AES de EE.UU. |
| **Silicio nuevo** | AES-128 CBC | SHA-256 | 7 bytes (tipicamente) | Estándar actual. Todos los lectores modernos soportan ambos. |

> [!warning] Compatibilidad con lectores
> Morpho tuvo una serie de firmware antiguo construido alrededor del SAM antiguo que solo soportaba el silicio antiguo. Si encuentras un lector Morpho, puede fallar con credenciales AES. Como leccion practica de campo, conviene llevar siempre tarjetas de silicio antiguo en engagements.

### ER vs Non-ER (Encoder Ready)

| Tipo | Descripcion |
|---|---|
| **ER (Encoder Ready)** | Sin ADF PACS preexistente. Permite cambiar claves GDF. Tiene firma DRM que dice "ya pague $2, no cobren creditos". Asure ID recomienda cambiar las claves GDF. |
| **Non-ER (Retail)** | Ya tiene ADF PACS pre-codificado de fabrica. El codificador tiene claves para re-codificar (cuesta un credito) pero no puede eliminar el ADF standard. Si codificas elite sobre standard, obtienes ambos payloads. |
| **SEOS Essential** | Single application. El CP1000 no tiene claves admin, asi que no puedes agregar elite + standard key. |
| **Third Party** | Faltan el marcador DRM. Cuestan $1-2 cada una. A veces importan. |

### Multi-tenant (caso de uso ER)

> [!info] Caso de uso multi-tenant
> Se necesita ER para el escenario "multi-tenant special": standard key en la entrada principal del edificio/complejo (siempre es standard key), y luego elite en la propiedad/unidad del inquilino.

---

## 3. Estructura de Claves (Keysets)

### Roles de claves en PACS ADF

| Key ID | Proposito | Notas |
|---|---|---|
| **0** | Privacy Key (ENC + MAC) | Protege el diversificador. Hardcoded a 0x00 en implementacion Proxmark3. |
| **1** | Auth Key - Read | Usado para leer datos PACS. |
| **2** | Auth Key - Write | Usado para escribir datos PACS. |
| **3** | Auth Key - Admin | Usado para administrar el ADF. |

### Roles de claves en GDF

| Key ID | Proposito | Notas |
|---|---|---|
| **0** | Privacy (HID roles) | Clave de privacidad para roles HID, no integradores. |
| **6** | Privacy (default PM3) | Hardcoded en `hf seos gdf` como `referenceDataQualifier`. |
| **8** | Privacy - Integrator 0 | Privacy key para integrador 0. |
| **9** | Auth - Integrator 0 | Clave de autenticacion para integrador 0. |
| **1, 2, 3** | Read, Write, Admin | Roles estandar. |

> [!warning] Numeracion flexible
> La numeracion de claves es **teoricamente arbitraria**. Key 0 para privacy y 1/2/3 para read/write/admin es **convencion**, no algo intrinseco al protocolo SEOS. Asure ID a veces lo hace de forma completamente diferente.

### Keyset estandar HID PACS

```
[SEOS KEYSET
 ADF='[2B0601040181E438010102011801010202]'
 PRIVACY_ENC='[2B0601040181E4380101020118010102020101]'
 PRIVACY_MAC='[2B0601040181E4380101020118010102020102]'
 READ='[2B0601040181E43801010201180101020203]'
 WRITE=''
 KEY_ID='0102'
 OBJECT_TAG='FF00'
]
```

### ACLs en Zero Key Cards (documentado en comunidad)

```go
GetDataAccessList: seos.AccessList{
 PACS: []seos.KeyID{seos.PACSKeySetRead, seos.PACSKeySetWrite, seos.PACSKeySetAdmin},
 Metadata: []seos.KeyID{seos.PACSKeySetRead, seos.PACSKeySetWrite, seos.PACSKeySetAdmin},
 GetDataAccessList: []seos.KeyID{seos.PACSKeySetAdmin},
 PutDataAccessList: []seos.KeyID{seos.PACSKeySetAdmin},
},
PutDataAccessList: seos.AccessList{
 PACS: []seos.KeyID{seos.PACSKeySetWrite, seos.PACSKeySetAdmin},
 Metadata: []seos.KeyID{seos.PACSKeySetWrite, seos.PACSKeySetAdmin},
 GetDataAccessList: []seos.KeyID{seos.PACSKeySetAdmin},
 PutDataAccessList: []seos.KeyID{seos.PACSKeySetAdmin},
 KeySet0: []seos.KeyID{seos.PACSKeySetAdmin},
 KeySet1: []seos.KeyID{seos.PACSKeySetRead, seos.PACSKeySetWrite, seos.PACSKeySetAdmin},
 KeySet2: []seos.KeyID{seos.PACSKeySetWrite, seos.PACSKeySetAdmin},
 KeySet3: []seos.KeyID{seos.PACSKeySetAdmin},
},
```

### Modelo de seguridad de claves

- Las **claves en la tarjeta son diversificadas**: incluso si se extrajeran, no sirven para atacar otras tarjetas.
- **AES+CMAC** en la KDF compensa fallos conocidos o desconocidos en algoritmos subyacentes.
- **No hay flaws tipo iCLASS legacy**: el RNG VB6 que afecto iCLASS no aplica a SEOS.
- **Extraccion de claves elite**: requeriria acceso fisico a CP1000 o config cards con elite keys, mas evasion de controles internos de HID.

> [!tip] Privacy y Auth son independientes
> Las claves de privacy y de auth son completamente independientes, y que numero de clave se usa para que es pura convencion, no algo intrinseco al protocolo SEOS. El HID PACS ADF usa key0 para privacy y key1/2/3 para read/write/admin respectivamente, pero nada impide tener, por ejemplo, key1 como privacy y key0 como auth key.

---

## 4. OID y Diversificadores

### OID (Object Identifier)

El OID identifica cada ADF unicamente. En SEOS se usa codificacion DER ASN.1.

| OID | Descripcion |
|---|---|
| `2B0601040181E438010102011801010202` | Standard HID PACS ADF OID (17 bytes) |
| `030107090000000000` | Zero Key ADF OID estandarizado (9 bytes) |

### OID Zero Key estandarizado

Convencion adoptada en comunidad: `030107090000000000`

- Prefijo de custom key root + 5x bytes `00`
- Usar el **mismo OID** para la clave zero y el ADF OID
- 5x bytes (no 4x) porque claves GDF custom en Asure ID requieren minimo 9 bytes
- Funciona en todas partes

> [!info] Convencion de interoperabilidad
> Para trabajar con SEOS zero keyed se recomienda usar el OID `030107090000000000` tanto para el ADF como para el OID de la clave. Parte de la comunidad se esta estandarizando en ese OID para facilitar la interoperabilidad.

### Diversificadores

- Tipicamente **7 bytes** en tarjetas SEOS modernas
- **8 bytes** en silicio antiguo (3DES) y credenciales iCLASS SE
- **Puede variar por ADF** en la misma tarjeta
- CP1000 crea diversificadores aleatorios para cada nuevo ADF
- HID usa los mismos diversificadores cuando crea multiples ADFs de fabrica

> [!warning] Privacy Feature
> SEOS tiene una caracteristica de privacidad (patente "privacy-preserving tag"): si solicitas un ADF que no existe, retorna claves fabricadas. Si no conoces las claves o el ADF no existe, el comportamiento es indistinguible.

---

## 5. Comandos Proxmark3 para SEOS

### Comandos principales

| Comando | Descripcion |
|---|---|
| `hf seos adf` | Selecciona un ADF y lee sus datos. |
| `hf seos adf --help` | Muestra ayuda con OID estandar y opciones. |
| `hf seos adf -o <OID>` | Selecciona ADF con OID especifico. |
| `hf seos pacs` | Obtiene el ADF PACS y el objeto PACS en un solo comando (acceso directo). |
| `hf seos pacs -o <OID>` | Idem con OID especifico. |
| `hf seos gdf` | Lee el Global Data File (requiere claves GDF). |
| `hf seos managekeys` | Gestiona claves SEOS (cargar, almacenar). |
| `hf seos managekeys --pki <N> --slot <S> --privenc <KEY> --privmac <KEY>` | Carga privacy keyset. |
| `hf seos managekeys --aki <N> --slot <S> --key <KEY>` | Carga auth keyset. |
| `hf seos managekeys --help` | Ayuda de gestion de claves. |
| `trace extract` | Extrae trace del buffer. |
| `hf 14a list` | Lista con decodificacion de actividad 14a. |

### Parametros detallados de `hf seos adf`

| Parametro | Descripcion |
|---|---|
| `-o <OID>` | OID del ADF en hex (ej: `030107090000000000`) |
| `--pki <N>` | Privacy Key Index a usar |
| `--aki <N>` | Auth Key Index a usar |
| `--privacy-key <ID>` | Keyslot de privacy (por defecto 0) |
| `--auth-key <ID>` | Keyslot de autenticacion (0, 1, 2, 3, 8, 9...) |

### Ejemplo: Leer Zero Key SEOS

```
[usb] pm3 --> hf seos adf -o 030107090000000000
[=] --- Select ADF ---------------------------
[+] Selected ADF..................... 030107090000000000
[=] --- Get Challenge ---------------------------
[+] RND.ICC.......................... 73A423086988E3E0
[=] --- Raw ADF Information ---------------------------
[+] algoIdCipher (Encryption)........ 9 (AES-128_CBC_MODE)
[+] algoIdHash (MAC)................. 7 (SHA-256)
[+] CRYPTOGRAM Encrypted Data........ B86DB22590C72654...
[=] --- Get Data ---------------------------
[+] Response Code.................... 9000
[+] Output........................... 3048...
[=] --- Key Data ---------------------------
[+] SIO.............................. 3048...
[+] SIO Size......................... 56
[+] Diversifier...................... 3D502E3398DA20
```

### Ejemplo: Leer Zero Key con keys.txt (version legacy)

```
[usb] pm3 --> hf seos adf
[=] --- Select ADF ---------------------------
[+] Selected ADF..................... 2B0601040181E438010102011801010202
[=] --- Get Challenge ---------------------------
[+] RND.ICC.......................... 0D0D0D0D0D0D0D0D
[=] --- Raw ADF Information ---------------------------
[+] algoIdCipher (Encryption)........ 2 (2K3DES_CBC_MODE)
[+] algoIdHash (MAC)................. 6 (SHA-1)
[+] CRYPTOGRAM Encrypted Data........ 0000000031EB20D2...
[=] --- Get Data ---------------------------
[+] Response Code.................... 9000
[+] Output........................... 3034810601899D00...
[=] --- Key Data ---------------------------
[+] SIO.............................. 3034810601899D008C71A5020500...
[+] SIO Size......................... 56
[+] Diversifier...................... 3D502E3398DA20
```

### Formato keys.txt (Seos Compatible / Proxmark3)

**Version 1 (sin cifrar):**
```
Filetype: Seos keys
Version: 1
SEOS_ADF_OID_LEN: 17
SEOS_ADF_OID: 2B 06 01 04 01 81 E4 38 01 01 02 01 18 01 01 02 02
SEOS_ADF1_PRIV_ENC: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
SEOS_ADF1_PRIV_MAC: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
SEOS_ADF1_READ: 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
```

**Version 2 (cifrado por dispositivo):**
```
Filetype: Seos keys
Version: 2
SEOS_ADF_OID_LEN: 9
SEOS_ADF_OID: 00 00 00 00 00 00 00 00 00
SEOS_ADF1_PRIV_ENC: D7 FE B7 E4 F5 F3 1A 3A BE 7F 20 32 F2 72 51 A0
SEOS_ADF1_PRIV_MAC: 1B E9 E5 C5 C5 89 A8 D9 ED 58 AF B5 BB 1A 06 BA
SEOS_ADF1_READ: 63 3F 7F F4 8F B2 33 A9 92 84 2E C8 E6 9B 1B B1
```

> [!warning] Version 2 keys.txt
> La version 2 cifra las claves con encriptacion especifica del dispositivo para proteger contra extraccion de SD card. No afecta el ADF OID.

### Descripcion de respuesta CD02

```
cd [02] 0206 <- CD02 response, algoritmos: 02=2K3DES, 06=SHA-1
85 [38] <56 bytes> <- Criptograma cifrado (Privacy ENC key)
8e [08] <8 bytes> <- MAC (Privacy MAC key)
```

### Descifrado manual con CyberChef

Para descifrar el criptograma de un CD02 (3DES, zero key):
- **Algoritmo**: Triple DES Decrypt
- **Key**: `000000000000000000000000000000000000000000000000` (24 bytes zero)
- **IV**: Primeros 8 bytes del criptograma (ej: `0000000031eb20d2`)
- **Mode**: CBC/NoPadding

Ejemplo CyberChef :
```
https://gchq.github.io/CyberChef/#recipe=Triple_DES_Decrypt(...)
```

Resultado descifrado:
```
06 11 2b0601040181e438010102011801010202 <- OID del ADF
cf 08 8e8baa18feff12e0 <- Diversificador (8 bytes)
00000000000000000000000000000000000000 <- Padding
```

---

## 6. Zero Key SEOS

### Concepto

Credenciales SEOS con todas las claves configuradas a `00...00`. Permiten investigacion y aprendizaje del protocolo sin necesidad de SAM o claves propietarias.

### Tipos de Zero Key

| Tipo | Descripcion | Notas |
|---|---|---|
| **Zero Key ADF** | ADF con todas las claves a zero. Auth keys son diversificadas con master key zero. | El mas comun para investigacion. |
| **Zero Key GDF** | GDF con claves integrador/admin a zero. | Creado con Asure ID custom keyset. |
| **ICE1803 Research** | ADF con claves de investigacion ICE1803. | Para probar con keysets elite "reales". |

### Zero Key de research

- En la comunidad se han distribuido tarjetas SEOS zero key físicas para investigación
- Usan el ADF OID estandar de SEOS con zero keys
- Funcionan tanto en Flipper Zero (SEOS Compatible app) como en Proxmark3

### Zero Key (Subspace Relay)

- OID: `030107090000000000`
- Privacy Key ID: **0** (zero)
- Auth Key IDs: **1, 2, 3** (read, write, admin) - diversificados con master zero
- Las auth keys son diversificadas usando el diversificador del ADF
- NO modifica claves GDF ni otros ADFs existentes

### Distribucion de credenciales research

En la comunidad se han distribuido credenciales zero key para investigacion con:
- Zero key PACS ADF y zero key ADF independiente
- Todas las claves GDF excepto admin son zero
- Todas las claves ADF excepto standard PACS read son zero
- Credenciales SEOS Bamboo con ICE1803 research keys

> [!info] SEOS Bamboo
> Tarjetas SEOS en formato "bamboo" (sostenible), distribuidas con claves de investigacion. Presentan variacion natural en su apariencia (acabado tipo madera).

---

## 7. Subspace Relay

### Descripcion

Herramienta para crear ADFs zero key y ICE1803 en tarjetas SEOS via relay MQTT. Incluye app Android y herramienta PCSC.

### Componentes

| Componente | Descripcion                                                                                              |
| ----------------------------- | -------------------------------------------------------------------------------------------------------- |
| **Subspace Relay Mobile** | App Android en Google Play Store. Escanea QR code para configurar.                                       |
| **subspace-relay-pcsc** | Herramienta PC/SC para crear ADFs desde PC.                                                              |
| **SubspaceRelay-VPCD-bridge** | Bridge  para conectar Subspace Relay a vpcd, permite gestionar JavaCards remotamente con GlobalPlatform. |

### Configuracion de la comunidad

```
Server: wss://<BROKER_MQTT>   # broker MQTT del proyecto Subspace Relay (backend de terceros omitido)
```

### Discovery Public Keys

> [!info] Procedencia
> Procedencia: clave pública/default documentada en investigación/tooling público; no es secreto privado de una instalación. Son discovery keys públicas del proyecto de research zero-key/ICE1803, no claves elite reales de un cliente.

```
Zero Key: 663FEE4894DABC6CF3B23F302FB5DB4A45EC562A563C0059816D38C5C0297B3E
ICE1803: 4715E75F2FAD8C37D2FCE47FC08C2D2E88396BCF57D899107641EE114F68885E
```

### Ejemplo de uso (PCSC)

```bash
./subspace-relay-pcsc --broker-url=wss://<BROKER_MQTT> --discovery.secure=<discover pubkey here>
```

### Funcionamiento

1. Escanea QR code o copia public key
2. Se conecta al servidor MQTT (`wss://<BROKER_MQTT>`, backend de terceros omitido)
3. Crea un nuevo ADF en la tarjeta con las claves seleccionadas
4. Si el ADF ya existe, lo elimina y recrea (nuevo diversificador y datos PACS)
5. ADFs existentes y claves GDF permanecen intactos

### ICE1803

- Keyset de investigacion usado para probar con keysets elite reales
- Disponible como opcion en Subspace Relay con discovery key dedicada
- Nuevos SAMs para Flipper Meister y SAMadams vienen con alternate keyset (zero keyed, ICE1803)

`

### VPCD Bridge 

```bash
# Repositorio
https://github.com/GuruSteve/SubspaceRelay-VPCD-bridge
```

Permite conectar Subspace Relay a virtual smart card daemon para gestion remota de JavaCards.

---

## 8. SEOS Compatible - Flipper Zero App (bettse)

### Descripcion

App de bettse para Flipper Zero que permite emular credenciales SEOS (NFC y BLE). Disponible en GitHub y en el catalogo oficial de Momentum.

### Repositorio

```
https://github.com/bettse/seos_compatible
```

### Funcionalidades

| Funcion | Descripcion |
|---|---|
| **NFC Emulate** | Emula credencial SEOS via NFC. Funciona con lectores standard keyed. |
| **BLE Emulate Peripheral** | Emula credencial SEOS via BLE. Solo funciona con ciertas configuraciones de lector BLE. |
| **BLE Emulate (Main Menu)** | Crea un lector falso en la app Mobile Access. |
| **Migrate Keys** | Convierte keys.txt de version 1 a version 2 (cifrado por dispositivo). |

### Probar SEOS Compatible con Proxmark3

1. Crear `keys.txt` con zero keys y OID estandar
2. Cargar credencial en Flipper Zero
3. Iniciar emulacion NFC en FZ
4. Ejecutar `hf seos adf` en Proxmark3
5. Ajustar distancia entre FZ y PM3 (no demasiado cerca)

### Bugs encontrados y fixes (documentado en comunidad)

Tres bugs criticos fueron identificados y corregidos en SEOS Compatible:

**Bug 1 - EOM flag invertido (3 ubicaciones):**
```c
// ANTES (roto)
if((flags & BLE_FLAG_EOM) == BLE_FLAG_EOM) return;
// DESPUES (corregido)
if((flags & BLE_FLAG_EOM) != BLE_FLAG_EOM) return;
```
- Archivos: `seos_characteristic.c:356`, `seos_native_peripheral.c:206`, `seos_native_peripheral.c:334`
- Sintoma: Descartaba mensajes completos y procesaba incompletos. Nada pasaba del primer APDU.

**Bug 2 - Missing 0x90 0x00 despues de Select ADF:**
```c
view_dispatcher_send_custom_event(seos->view_dispatcher, SeosCustomEventADFMatched);
bit_buffer_append_bytes(response, (uint8_t*)success, sizeof(success)); // linea agregada
```
- Archivo: `seos_native_peripheral.c ~L231`
- Sintoma: Reader hacia loop infinito (Select AID -> Select ADF -> repeat).

**Bug 3 - Off-by-one en SIO wrap padding:**
```c
// ANTES
uint8_t block_count = (message_len + block_size - 1) / block_size;
// DESPUES
uint8_t block_count = (message_len + block_size) / block_size;
```
- Archivo: `secure_messaging.c:278`
- Sintoma: La division estandar con ceiling no reservaba slot para el terminador de padding ISO 7816 0x80 cuando `message_len` era multiplo de `block_size`. El pad byte se escribia fuera de la region cifrada.

> [!info] Sobre contribuciones con IA
> En la comunidad se ha expresado que el uso de IA para generar codigo se considera aceptable siempre que quien lo envia lo trate como propio: que lo entienda, pueda discutirlo si hace falta y lo haya validado. Quien construye algo con IA debe probarlo y asegurarse de que funciona correctamente.

### Emulacion directa vs credencial guardada

Se reporto que leer una zero key card y emularla directamente no funciona, pero guardarla primero y luego emular el archivo si funciona. Posiblemente un bug en la emulacion directa.

---

## 9. Bleeding Edge Bugs y Fixes en Proxmark3

### Bug 1 - OID hardcodeado en seos_mutual_auth

- **Archivo**: `client/src/cmdhfseos.c#L768`
- **Problema**: `seos_mutual_auth` hardcodea el OID, haciendo que el parametro `-o <OID>` no funcione.
- **Fix**: PR #3020 de NVX: https://github.com/RfidResearchGroup/proxmark3/pull/3020
- **Sintoma**: `hf seos adf -o 030107090000000000` falla con MAC verification error.

### Bug 2 - Diversificador de tamaño fijo (7 bytes hardcoded)

- **Archivo**: `client/src/cmdhfseos.c#L1055` y
- **Problema**: Usa `sizeof(diversifier)` en vez de tamaño dinamico. Diversificador hardcoded a 7 bytes.
- **Sintoma**: Credenciales con diversificador de 8 bytes (iCLASS SE, silicio antiguo) fallan en MAC verification.
- **Fix**: Incluido en PR #3020 de NVX.

### Bug 3 - Parseo TLV buscando 0x8E (Aaronjamt)

- **Problema**: El codigo buscaba el byte `0x8E` (tag de MAC) en la respuesta sin parsear correctamente la estructura TLV. Si `0x8E` aparecia en datos de otro tag, fallaba.
- **Sintoma**: Resultados aleatorios al leer la misma tarjeta repetidamente. A veces funcionaba, a veces no.
- **Fix**: Aaronjamt - PR #3024: Buscar tag + length, y skipear `length` bytes si no es el tag buscado. Tambien verificar contra `response_length` para evitar buffer overrun.
- **PR**: https://github.com/RfidResearchGroup/proxmark3/pull/3024

### Bug 4 - Raw Response 0x85 0x60 no reconocido (Aaronjamt)

- **Problema**: El codigo solo verificaba `0x85 0x40` o `0x99` pero respuestas con `0x85 0x60` eran ignoradas.
- **Sintoma**: Comando llega a `--- Get Data ---` pero no produce salida adicional.

### Bug 5 - Buffer overflow en parseo de respuesta (Aaronjamt)

- **Problema**: Buffer overflow al parsear respuestas SEOS.
- **Fix**: PR #3024 (mismo PR que Bug 3).

### Bug 6 - Padding extra en CMAC (Aaronjamt)

- **Problema**: El mensaje para calcular CMAC tenia 2 bytes extra `0x00` de padding.
- **Sintoma**: MAC verification fallaba al leer tarjeta zero-keyed GDF.
- **Contexto**: Verificado manualmente contra sniff de CP1000 escribiendo.

### Bug 7 - hf seos gdf usa privacy keyslot incorrecto

- **Archivo**: `client/src/cmdhfseos.c#L1179`
- **Problema**: `referenceDataQualifier` hardcoded a `0x06` (privacy key 6). Solo el keyslot 8 (privacy integrator 0) tiene claves zero en tarjetas configuradas con Asure ID.
- **Fix**: Cambiar `referenceDataQualifier` de `0x06` a `0x08`.

### Bug 8 - Auth antes de verificar ATS MAC

- **Problema**: Proxmark3 envia authenticate antes de verificar que privacy keys y ADF coinciden.
- **Sintoma**: Dispara el counter de delay de auth en la tarjeta.

### PRs de Mistial Dev y kormax

- Mistial Dev PR #3160: Fix de edge cases en SEOS - https://github.com/RfidResearchGroup/proxmark3/pull/3160
- kormax PR #3159: Otro PR SEOS simultaneo - https://github.com/RfidResearchGroup/proxmark3/pull/3159
- Mistial Dev rebased su PR sobre el de kormax.

---

## 10. Escritura y Encoding de SEOS

### Estado del soporte

En discusiones técnicas de comunidad se propuso y comenzó a implementar soporte de escritura SEOS en Proxmark3, y se confirmó que la contribución sería bienvenida en el proyecto.

### Comando de escritura propuesto

```bash
hf seos write --pki 0 --aki 2 -d <data>
```

### Datos PACS y tag FF00

- Los datos PACS se almacenan en el **tag FF00** (hardcoded inicialmente)
- El tag **FF41** causa error `6988 - Incorrect secure messaging (SM) data object` al escribir

### Bug de longitud ASN.1 en escritura (lolbird)

- **Problema**: `uint8_t asn1_tag_cryptograph[2] = {0x85, ARRAYLEN(padded_encrypted_Command)};` no maneja correctamente longitudes >= 128 bytes.
- **Fix**: `uint8_t asn1_tag_cryptograph[3] = {0x85, 0x81, ARRAYLEN(padded_encrypted_Command)};`
- Segun ASN.1, longitudes sobre 127 bytes necesitan codificacion multi-byte (ej: `85 8180 <128 bytes>` en vez de `85 80 <128 bytes>`)

### Claves en la tarjeta

- Las claves se almacenan en tags **FF70-FF73**
- Estan **wrapped** (cifradas) en la tarjeta - nunca se pueden leer en plaintext
- Se pueden escribir con un write normal, pero hay un formato especifico (enc key, mac key, flags de tipo)
- El formato NO esta documentado publicamente
- Se puede reverse-engineer desde un codificador

### Escritura via Asure ID

- Asure ID puede escribir credenciales SEOS usando un CP1000
- Permite custom keying completo
- Crea diversificadores aleatorios para cada nuevo ADF (diferente a HID que usa los mismos)
- No puede eliminar ADF PACS standard (sobre-escribe)

### Encoding con CP1000

- Usa creditos de encoding (excepto ER cards que tienen firma DRM)
- Third party credits cuestan $1-2
- Codifica usando ISE (Integrated System Encoder) con las claves del cliente

---

## 11. Ataques de Relay

### SEOS es vulnerable a relay attacks

SEOS no tiene ninguna proteccion contra relay attacks a nivel de protocolo. El relay se hace a nivel de APDU, no a nivel NFC.

### Referencias de relay attacks

| Fuente | Tipo | URL |
|---|---|---|
| **- Black Hat Asia 2025** | Presentacion SEOS | https://youtu.be/EvbNQnZlPJg |
| **DEF CON 31 - Loudmouth Security** | NFC Relay a larga distancia | https://media.defcon.org/DEF%20CON%2031/DEF%20CON%2031%20presentations/Trevor%20Stevado%20Sam%20Haskins%20-%20Unlocking%20Doors%20from%20Half%20a%20Continent%20Away.pdf |
| **Cardhopper** | Herramienta de relay | https://gitlab.com/loudmouth-security/public-tools/cardhopper |
| **Video demo relay** | 31 min en | https://www.youtube.com/watch?v=psit0UBhV28 |

### Detalles tecnicos del relay

- **Transporte**: Cualquier transporte funciona (MQTT, TCP, etc.)
- **Nivel**: APDU (no NFC raw)
- **WTX timeout**: Relativamente corto vs ATS time
- **Proximity check**: Solo DESFire EV2/EV3 tiene built-in; SEOS no tiene nada similar
- En la comunidad se uso MQTT para relay antes de que se publicaran las charlas


---

## 12. Seguridad y Estado de las Claves

### No hay leaks de claves SEOS

> [!info] Estado actual (hasta mayo 2026)
> **0 leaks de claves SEOS** son conocidos. A diferencia de iCLASS legacy, no hay debilidades en el RNG ni en la KDF que permitan calcular claves maestras.

### Comparacion con iCLASS

| Aspecto | iCLASS Legacy | SEOS |
|---|---|---|
| **KDF** | Debil (VB6 RNG) | NIST SP 800-108 AES+CMAC |
| **Claves standard** | Filtradas (iCopyX, etc.) | No filtradas |
| **Claves elite** | Filtradas (loclass reverse) | No filtradas |
| **Extraccion desde tarjeta** | Posible (ataques fisicos) | Claves diversificadas, inutiles para otras tarjetas |
| **Reversibilidad** | Diversified -> Master factible | Imposible con AES+CMAC |

### Quien tiene las claves

- **HID**: Tiene todas las claves maestras
- **Integradores con CP1000**: Tienen las claves de sus clientes
- **Investigadores**: Algunos han replicado los ataques de las charlas y tienen standard keys, pero eligen no filtrarlas
- **Elite keys**: Requeriria acceso a config cards o CP1000 con elite keys + evasion de controles internos de HID

### Ataques al CP1000

- La charla de DEF CON 32 (Babak, Nick, Aaron) confirmo que un ataque al CP1000 puede recuperar la HID admin config key
- Esto esta alineado con los PSAs de HID: proteger codificadores y config cards

### Recomendaciones de seguridad

1. **Usar Elite keys** - Standard key es vulnerable a cloning
2. **Proteger codificadores** - CP1000 y config cards deben estar seguros
3. **Cambiar claves GDF en ER cards** - Asure ID lo recomienda
4. **Actualizaciones de firmware** - HID ha emitido actualizaciones para issues conocidos

---

## 13. Lectores HID y Configuracion

### Modelos de lectores mencionados

| Lector | Notas |
|---|---|
| **MOBd RevE** | Reader family especifica. |
| **ICEd Signo** | Signo con claves ICE. |
| **MOBd Signo** | Signo con claves MOB. |
| **SIGNO 40** | Soporta BLE. Yellow blink = Bluetooth detectado. |
| **Morpho** | Tuvo firmware antiguo que solo soportaba silicio antiguo (3DES). Usa SAMs en slave mode. |
| **OpenPath** | Viene con 5 prox cards en la caja. Dificil encontrar puertos SWD/UART. |

### Config cards (deprecated)

- **Deprecated** en lectores RevE
- **Desactivadas por defecto** cuando usas Reader Manager con un lector RevE
- **Nunca existieron en Signo**
- La HID admin key se transfiere al config card applet desde el CP1000 SAM durante personalizacion

### Reader Manager

- Alternativa moderna a config cards
- Opcion preferida para configuracion de lectores
- No funciona sobre OSDP

### OSDP DTK

- **OSDP Developer Tool Kit** de HID
- Distribuido bajo NDA
- Tiene GUI para configurar lectores sobre OSDP
- Puede hacer casi todo con OEM admin key
- Mas informacion: http://www.osdp-connect.com/uploads/2/0/1/6/20161347/man_osdp-dtk_160615.pdf

### Configuracion SNMPv3 sobre OSDP

- En un caso practico se intento enviar SNMPv3 sobre OSDP
- Reader Manager no es opcion para este caso
- Linq solo funciona para Signo
- OSDP DTK es la herramienta recomendada

### Mobile Access / BLE

- Los lectores HID soportan credenciales mobile via BLE
- "MOB'd" = lector configurado con Mobile Access (claves mobile)
- Lectores standard keyed responden a BLE Emulate, mobile configured no
- Enhanced Tap debe estar habilitado para BLE
- Zwipe Access: tarjeta SEOS con lector de huellas integrado

### Signo RS485

- El puerto detras de los terminal pins en SIGNO es raw serial (RS485)
- Se puede usar con USB-RS485 converter
- En un caso practico se utilizo USB-RS485 y RS485-to-serial para acceder al puerto

---

## 14. Formatos Fisicos SEOS

| Formato | Descripcion | SKU | Notas                                                                                                          |
|---|---|---|---|
| **Tarjeta PVC estandar** | Formato tarjeta CR80 | Varias | Estándar                                                                                                       |
| **Key Fob** | Llavero pequeno | Varias |                                                                                                                |
| **Paper Card** | Tarjeta de papel con recubrimiento PLA | 5706PGGAN | Por la naturaleza del papel, la tarjeta no incluye garantia. HID las reparte en ferias y eventos.             |
| **Bamboo** | Tarjeta de bamboo sostenible | - | Distribuidas con research keys. Variacion natural en apariencia.                                               |
| **eUnit** | Factor forma ultra-delgado (~0.5mm) | - | Para embeber en controles de garage, llaveros de coche. Fragiles si no estan bien fijos. Google: "seos eUnit". |
| **Sticker** | Sticker SEOS | - | Predecesor de eUnit para embeber                                                                               |
| **Zwipe Access** | Tarjeta con lector de huellas integrado | - | Empresa entro en administracion. Cuadrado negro = sensor biometrico.                                           |

### Seos eUnit

- Factor forma ultra-delgado
- Caso de uso (mmm): embeber en control remoto de garage como backup si la bateria muere
- Anteriormente se usaban stickers iCLASS gutteados para este proposito
- Potencial para integrar en llavero de vehiculo o photo keyring

### Paper Card

- PLT-07834 April 2025
- Ordenable (teoricamente)
- HID las reparte en ferias y eventos
- Recubrimiento: "bio-based PLA coating"
- Guia de orden: https://www.anixter.com/content/dam/Suppliers/HID%20Global/HID-Seos-Paper-Card-How-to-Order-Guide-English.pdf
- Datasheet: https://www.anixter.com/content/dam/Suppliers/HID%20Global/pacs-seos-paper-card-ds-en.pdf

### SEOS FIDO Enabled

HID anuncio credenciales SEOS con FIDO integrado: https://www.hidglobal.com/products/seos-fido-enabled

### Swissbit iShield Key 2

Swissbit agrego token HID Seos a su portafolio iShield Key 2: https://www.businesswire.com/news/home/20251211190015/en/Swissbit-Adds-HID-Seos-Token-to-Its-iShield-Key-2-Portfolio

---

## 15. SAM Cards y CP1000

### SAM (Secure Access Module)

- Componente criptografico que protege claves y ejecuta operaciones SEOS
- Necesario para interactuar con credenciales SEOS standard/elite keyed
- Disponible como chips sueltos o en formato tarjeta

### Donde conseguir SAMs

- **HID** vende SAMs a fabricantes de lectores legítimos: https://www.hidglobal.com/products/secure-element
- **eBay**: Disponible ocasionalmente (ej: https://ebay.us/m/oYGeck)

> [!warning] SAMs para RDV4
> Los SAMs estilo tarjeta no son la solucion preferida para RDV4 pero pueden funcionar con modificaciones. En la comunidad se ha confirmado el uso de SAMs estilo chip-on-top con RDV4.

### CP1000

- Codificador HID para credenciales SEOS
- Contiene la **HID Admin Key** para variantes RevE
- Permite crear, codificar y personalizar credenciales
- Usa creditos de encoding (excepto ER cards)
- El config card applet esta en una DLL de Asure ID (sin simbolos de debug)
- CP1000 manual disponible online con informacion util

### HID OMNIKEY Embedded Modules

- Modulos embedded para lectores OEM
- https://www.hidglobal.com/product-mix/omnikey-embedded-modules
- HID ya no vende readers para uso con PACS (segun fuentes externas)

---

## 16. Troubleshooting

### Tabla de Problemas y Soluciones

| #   | Problema                                                                       | Solucion                                                                                                                                           |
| --- | ------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | **MAC Verification Failed** al leer zero key SEOS con `hf seos adf -o <OID>`   | Bug: OID hardcodeado en `seos_mutual_auth`. Fix en PR #3020. Actualizar firmware Proxmark3.                                                       |
| 2   | **"RandomICC does not match decrypted RandomICC"** / "Likely wrong Key or IV"  | Mismo bug que #1. El OID pasado como parametro era ignorado.                                                                                       |
| 3   | **MAC Verification Failed** con credencial que tiene diversificador de 8 bytes | Bug: diversificador hardcoded a 7 bytes. Fix en PR #3020.                                                                                          |
| 4   | **Resultados aleatorios** al leer la misma tarjeta repetidamente               | Bug: parseo TLV busca byte 0x8E sin parseo TLV correcto. Si 0x8E aparece en datos de otro tag, falla. Fix PR #3024 (Aaronjamt).                    |
| 5   | **Comando llega a "Get Data" pero no muestra output**                          | Bug: solo verificaba tags 0x85 0x40 o 0x99, ignorando 0x85 0x60. Parseo TLV incompleto.                                                            |
| 6   | **Crash (buffer overflow)** en parseo de respuestas SEOS                       | Bug: buffer overflow. Fix en PR #3024.                                                                                                             |
| 7   | **`hf seos gdf` falla con MAC Verification** en tarjeta zero-keyed GDF         | Privacy keyslot incorrecto (hardcoded a 0x06). Cambiar `referenceDataQualifier` a 0x08 (integrator 0 privacy key).                                 |
| 8   | **"No card in field"** con Flipper Zero emulando SEOS                          | Ajustar distancia/orientacion entre FZ y PM3. No demasiado cerca ni lejos. Reiniciar emulacion cada intento.                                       |
| 9   | **Flipper muestra "ADF Matched" pero no progresa**                             | Reiniciar emulacion (back + restart). Probar credencial diferente. Verificar que keys.txt tenga OID y claves correctas.                            |
| 10  | **Flipper no detectado por PM3** (seos compatible)                             | Usar firmware **OFICIAL** del Flipper (no custom como Momentum). El custom firmware causa problemas.                                               |
| 11  | **BLE Emulate Peripheral** no funciona con lector SIGNO 40                     | Actualizar firmware del FZ a la ultima version dev. Bug EOM flag invertido en seos_compatible (fix aplicado).                                      |
| 12  | **Reader hace loop** Select AID -> Select ADF -> repeat                        | Missing `0x90 0x00` despues de Select ADF en native peripheral path. Fix: agregar success bytes.                                                   |
| 13  | **Error 6988 al escribir tag FF41**                                            | Bug de longitud ASN.1: longitudes >= 128 bytes necesitan codificacion multi-byte (`85 81 XX` en vez de `85 XX`).                                   |
| 14  | **"Likely wrong Priv Mac Key"** en lectura PM3                                 | No se tienen las claves criptograficas. Cargarlas primero con `hf seos managekeys`.                                                                |
| 15  | **Auth falla con zero key SEOS** (auth-key 0)                                  | Privacy key es key ID 0, pero auth keys son IDs 1, 2, 3. Usar `--auth-key 1` (o 2, 3 segun permisos).                                              |
| 16  | **Tarjeta real SEOS se vuelve lenta**                                          | Fallas de auth incrementan un delay counter en la tarjeta. No forzar multiples intentos fallidos con tarjetas reales.                              |
| 17  | **`hf seos adf` falla pero CyberChef descifra correctamente**                  | Bug en parseo TLV del Proxmark3 (ver problemas #4, #5). Verificar que se este en la ultima version del firmware.                                   |
| 18  | **Emulacion directa de zero key card no funciona** (sin guardar primero)       | Posible bug en SEOS Compatible: emular directamente despues de leer vs emular archivo guardado. Guardar credencial primero y emular desde archivo. |
| 19  | **Flipper devuelve `00fe51`** al emular SEOS                                   | Probablemente CRC alrededor de un payload vacio. Verificar credencial, keys.txt y version de firmware.                                             |
| 20  | **Subspace Relay Android no escanea barcode**                                  | Actualizar Android (Android 15 resolvio el problema). El app no registraba el URI handler en versiones anteriores.                                 |
| 21  | **SEOS contact-only Crescendo no funciona con relay**                          | Claves PACS ADF se configuran como contactless-only por defecto al crear el ADF.                                                                   |

### Antena y Distancia

> [!tip] Distancia PM3 <-> FZ
> Conviene ajustar la distancia entre Proxmark3 y Flipper: incluso con una tarjeta real, no interesa tenerla demasiado pegada al Proxmark. Probar en pequenos incrementos hasta encontrar la distancia optima. Reiniciar emulacion cada intento.

### Lectura manual paso a paso (3DES Zero Key)

1. Ejecutar `hf seos adf` y capturar la respuesta CD02
2. Extraer el criptograma (tag 85) y MAC (tag 8E)
3. Descifrar con CyberChef: 3DES CBC, key all-zeros, IV = primeros 8 bytes del criptograma
4. Verificar que el RND.ICC del descifrado coincide con el de Get Challenge
5. Si coincide, el diversificador es correcto y se puede proceder

---

## 17. Recursos Externos y Charlas

### Presentaciones clave

| Titulo | Autores | Evento | URL |
|---|---|---|---|
| **Dismantling the SEOS Protocol** | Presentadores anonimos | Black Hat Asia 2025 | https://i.blackhat.com/Asia-25/Asia-25--dismantling-the-seos-protocol.pdf |
| **SEOS Protocol Deep Dive** (video) | Presentadores anonimos | Black Hat Asia 2025 | https://youtu.be/mnhGx1i6x08 |
| **Unlocking Doors from Half a Continent Away** | Trevor Stevado, Sam Haskins | DEF CON 31 | https://media.defcon.org/DEF%20CON%2031/... |
| **CON 32 - High Intensity Deconstruction** | Javadi, Levy, Draffen | DEF CON 32 | - |
| **CrikeyCon CTF setup** | NVX | CrikeyCon | https://youtu.be/EvbNQnZlPJg |

### Documentacion y herramientas

| Recurso | URL |
|---|---|
| **Seos Compatible (FZ app)** | https://github.com/bettse/seos_compatible |
| **Subspace Relay Mobile** | https://play.google.com/store/apps/details?id=io.nv.subspacerelay.mobile |
| **SubspaceRelay-VPCD-bridge** | https://github.com/GuruSteve/SubspaceRelay-VPCD-bridge |
| **Cardhopper (relay tool)** | https://gitlab.com/loudmouth-security/public-tools/cardhopper |
| **SEOS Whitepaper** | https://www.emacs.es/downloads/WP/20140723_iCLASS_Seos_Card_Whitepaper_EXTERNAL_v1.0.pdf |
| **HID Certifications** | https://www.hidglobal.com/certifications |
| **HID Secure Element** | https://www.hidglobal.com/products/secure-element |
| **HID OMNIKEY Embedded** | https://www.hidglobal.com/product-mix/omnikey-embedded-modules |
| **HID SEOS FIDO** | https://www.hidglobal.com/products/seos-fido-enabled |
| **OSDP DTK Manual** | http://www.osdp-connect.com/uploads/2/0/1/6/20161347/man_osdp-dtk_160615.pdf |
| **SEOS Paper Card datasheet** | https://www.anixter.com/content/dam/Suppliers/HID%20Global/pacs-seos-paper-card-ds-en.pdf |
| **SEOS Paper Card order guide** | https://www.anixter.com/content/dam/Suppliers/HID%20Global/HID-Seos-Paper-Card-How-to-Order-Guide-English.pdf |
| **Carbine retrofit** | https://new.daveweb.com.au/daveweb/#screen/dw/product/family/967/branch/462/ |

### 

### Videos adicionales

| Titulo | URL |
|---|---|
| Video de referencia | https://youtube.com/watch?v=g2JzMfz1dhQ |
| Mistial Dev share | https://www.youtube.com/watch?v=A9cQeZbOb2A |

---

## 18. Glosario

| Termino | Definicion |
|---|---|
| **ADF** | Application Data File. Aplicacion individual en tarjeta SEOS (ej: PACS). |
| **ADP** | Marcado interno en tarjetas SEOS. Sin significado relevante para el protocolo. |
| **ATS** | Answer to Select. Respuesta cifrada del tarjeta al seleccionar ADF. |
| **BLE** | Bluetooth Low Energy. Usado para credenciales mobile en lectores HID. |
| **CMAC** | Cipher-based Message Authentication Code. Usado en KDF SEOS. |
| **CP1000** | Codificador HID para credenciales SEOS. |
| **CSN** | Card Serial Number. Identificador unico de tarjeta. |
| **DRM** | Digital Rights Management. Firma en ER cards que indica encoding prepagado. |
| **EOM** | End of Message. Flag en comunicacion BLE SEOS. |
| **ER** | Encoder Ready. Tarjetas SEOS sin ADF preexistente, listas para custom encoding. |
| **GDF** | Global Data File. Archivo de administracion global de la tarjeta. |
| **ICE** | iCLASS Elite. Sistema de claves elite para lectores HID. |
| **ISE** | Integrated System Encoder. Codificador con claves de cliente. |
| **KDF** | Key Derivation Function. Genera claves diversificadas desde maestra. |
| **MOB** | Mobile Online Bureau. Configuracion mobile de lectores HID. |
| **MQTT** | Message Queuing Telemetry Transport. Protocolo usado en relay attacks y Subspace Relay. |
| **NIST SP 800-108** | Estándar para KDF usando modos de cifrado (AES+CMAC). |
| **OID** | Object Identifier. Identificador unico de cada ADF en SEOS. |
| **PACS** | Physical Access Control System. Datos de control de acceso fisico. |
| **SAM** | Secure Access Module. Modulo criptografico para proteger claves. |
| **SIO** | Secure Identity Object. Blob ASN.1 firmado con datos PACS. |
| **SNMPv3** | Protocolo de gestion de red usado en configuracion de lectores. |
| **SO** | Security Object. Cada SO tiene su propio OID bajo el root. |
| **TLV** | Tag-Length-Value. Formato de codificacion ASN.1 usado en SEOS. |
| **WTX** | Waiting Time Extension. Mecanismo ISO para extender tiempo de respuesta. |
| **Zero Key** | Credencial SEOS con todas las claves configuradas a `00...00`. |

---

## Temas Relacionados (Crosslinks)

- [[Proxmark3]] - Herramienta principal de investigacion RFID
- [[iCLASS]] - Tecnologia predecesora, claves legacy filtradas
- [[iCLASS SE]] - Generacion intermedia, usa SIOs
- [[Mifare Classic]] - Uno de los portadores posibles para SEOS
- [[DESFire]] - Alternativa competitiva a SEOS
- [[SIO]] - Secure Identity Object, componente clave de SEOS
- [[Wiegand]] - Protocolo de output de lectores
- [[OSDP]] - Open Supervised Device Protocol para configuracion de lectores
- [[NFC]] - Near Field Communication, tecnologia base
- [[HID Global]] - Fabricante de SEOS
- [[Flipper Zero]] - Dispositivo con app SEOS Compatible
- [[Zero Key Research]] - Metodologia de investigacion con claves zero
- [[ASN.1]] - Notacion de estructura de datos usada en SEOS
- [[AES-128]] - Algoritmo de cifrado principal en SEOS moderno
- [[Relay Attacks]] - Ataques de retransmision aplicables a SEOS

---

> [!warning] Nota legal y etica
> Toda la informacion en este documento tiene como proposito la educacion e investigacion en seguridad. No se incluyen claves criptograficas propietarias. Los investigadores eligieron responsablemente no filtrar claves para proteger a los usuarios finales.
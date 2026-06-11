---
title: MIFARE DESFire - Guia Completo Proxmark3
aliases:
 - DESFire
 - MIFARE DESFire EV1
 - MIFARE DESFire EV2
 - MIFARE DESFire EV3
 - MIFARE DESFire EV3C
 - MFDES
 - DESFire Light
 - DESFire D40
 - MIFARE 2GO
tags:
 - DESFire
 - NXP
 - HF
 - Proxmark3
 - PACS
 - Transit
 - Gallagher
 - HID
date: 2026-06-08
---

# MIFARE DESFire - Guia Completo Proxmark3

---

## Tabla de Contenidos

- [[#1. Visión General de DESFire]]
- [[#2. Generaciones de DESFire]]
- [[#3. Comandos Proxmark3 para DESFire]]
- [[#4. Estructura de AIDs (Application IDs)]]
- [[#5. Endianness de AIDs]]
- [[#6. Key Types y Criptografía]]
- [[#7. Key Diversification - Gallagher]]
- [[#8. HID DESFire EV3 y PACS]]
- [[#9. MIFARE 2GO y Google Wallet]]
- [[#10. DESFire Magic Cards]]
- [[#11. DESFire EV3C (MFC Mapping)]]
- [[#12. DESFire Light]]
- [[#13. NDEF sobre DESFire]]
- [[#14. Proximity Check Anti-Relay]]
- [[#15. DESFire en JavaCard (JCOP)]]
- [[#16. Delegated Application Management]]
- [[#17. Sistemas de Transporte Público]]
- [[#18. Troubleshooting]]
- [[#19. Bug Critico - Struct Zero-Initialization]]
- [[#20. Datos Técnicos de Referencia]]
- [[#21. Recursos y Documentación]]

---

## 1. Visión General de DESFire

MIFARE DESFire es una familia de tarjetas inteligentes contactless de alta frecuencia (13.56 MHz, ISO 14443) fabricadas por NXP Semiconductors. Diseñadas para aplicaciones que requieren alta seguridad: transporte público, control de acceso físico (PACS), pago, etc.

> [!info] Nombre DESFire
> Los comandos nativos de DESFire usan codificación estilo "leet speak". Por ejemplo, `0x5A` = Select Application (ZA), `0x6A` = Authenticate, etc.

> [!warning] Seguridad
> DESFire EV1 y superiores NO han sido crackeados. No existe ataque conocido contra la autenticación simétrica. Las claves son necesarias para leer/escribir datos. Sin claves, solo se puede obtener UID y estructura básica.

### Diferencias clave vs otras familias MIFARE

| Característica | MIFARE Classic | MIFARE DESFire |
|---|---|---|
| Seguridad | CRYPTO1 (roto) | 3DES / AES (no roto) |
| Estructura | Sectores/bloques fijos | Aplicaciones y archivos flexibles |
| Key recovery | Posible (mfoc/mfuk) | No posible sin claves conocidas |
| UID-only clone | Posible | Depende del sistema (a menudo insuficiente) |
| Mutua autenticación | No | Si (mutual authentication) |

> [!tip] Consejo de comunidad
> NFC no es una tecnologia homogenea: existen muchos tipos distintos, de forma analoga a como bajo "automoviles" caben vehiculos muy diferentes. Saber manejar uno no implica dominar otro. MIFARE Classic y DESFire son tecnologias muy diferentes entre si, pese a compartir marca.

---

## 2. Generaciones de DESFire

### D40 (Original DESFire)

- Solo 2K y 4K
- Solo DES y 2TDEA (2-key Triple DES)
- No soporta 3K3DES ni AES
- File IDs: `0x00` a `0x0F` (16 archivos max)
- Protocolo: ISO 14443-2, 14443-3

> [!info] Datasheet D40 (historico)
> El datasheet original se encuentra como `M075031_desfire.pdf`. NXP no lo distribuye publicamente pero circula en la comunidad.

### DESFire EV1

- 256B, 2K, 4K, 8K
- DES, 2TDEA, 3K3DES, AES-128
- File IDs: `0x00` a `0x1F` (32 archivos max)
- Protocolo: ISO 14443-2, 14443-3, 14443-4
- Protecciones side-channel mejoradas vs D40

> [!warning] EV1 256B existe
> NXP fabricaba DESFire EV1 de 256 bytes. Se han encontrado en:
> - ORD Ventra (Chicago transit)
> - PDX Hop Fastpass (Portland transit)
> Memoria real disponible: 512 bytes (a pesar del nombre "256B")

Output de `hf mfdes info` para EV1 256B:

```
[=] --- Hardware Information ---
[=] Vendor Id: NXP Semiconductors Germany
[=] Type: 0x01 ( DESFire )
[=] Subtype: 0x01
[=] Version: 1.0 ( DESFire EV1 )
[=] Storage size: 0x10 ( 256 bytes )
[=] Protocol: 0x05 ( ISO 14443-2, 14443-3 )

[=] --- Free memory ---
[+] Available free memory on card... 512 bytes
```

### DESFire EV2

- AES-128 obligatorio para features EV2
- Proximity Check contra relay attacks
- Secure messaging EV2
- Transaction MAC files
- Virtual Card Selection
- Delegated Application Management
- Extended access rights

### DESFire EV3

- EAL6 certification
- Originality Check (ECC-based, reemplaza AES-based)
- Proximity Check mejorado
- Transaction Timer (anti-MitM delay)
- LRP (Lightweight Randomized Protocol) support
- AES-128 + features EV2
- Storage size real: 4K = 5120 bytes, 8K = 8192 bytes

```
[=] --- Card capabilities ---
[=] 3.0 - DESFire Ev3, Originality check, proximity check, badass EAL6 ?
```

### DESFire EV3C

- EV3 + MIFARE Classic mapping
- Permite crear mapeos entre memoria MFC y archivos DESFire
- Comando `CreateMFCMapping` (`0xCF`)
- Requiere licencia firmada con clave PICC key `0x32`
- Disponible en tarjetas JCOP 4.5
- SKU: `MF3D83C0DA8`

### DESFire Light

- Version reducida de DESFire
- Menos memoria y funcionalidades
- Especulado que usa wafers que no pasaron QC para full DESFire
- Found in: CBR MyWay+ (Canberra transit)

### DESFire Duox

- Nueva generacion con criptografía asimétrica (ECC)
- Soporte para Internal Authenticate (firmar challenges)
- VDE EV Charging commands
- AES128 como PICC Master Key por defecto (no 2TDEA)
- No soporta D40/EV1 auth
- Sin Virtual Card Selection
- Sin MIFARE Classic mapping
- Ver [[Duox]] para mas detalles

---

## 3. Comandos Proxmark3 para DESFire

### Comandos Principales

| Comando | Descripción |
|---|---|
| `hf mfdes info` | Información completa de la tarjeta (version, keys, capabilities) |
| `hf mfdes lsapp --no-auth` | Lista aplicaciones sin autenticación |
| `hf mfdes lsfiles --aid <AID>` | Lista archivos de una aplicación |
| `hf mfdes lsfiles --aid <AID> --no-auth` | Lista archivos sin auth (si está permitido) |
| `hf mfdes selectapp --aid <AID>` | Selecciona una aplicación |
| `hf mfdes freemem --no-auth` | Memoria libre disponible |
| `hf mfdes formatpicc` | Formatea la tarjeta (requiere CMK) |
| `hf mfdes mad` | MIFARE Application Directory |

### Comandos de Autenticación y Claves

| Comando | Parámetro | Descripción |
|---|---|---|
| `hf mfdes chk` | `-f <diccionario>` | Check keys desde diccionario |
| `hf mfdes chk` | `--aid <AID>` | Check keys para una aplicación específica |
| `hf mfdes chk` | `-k <clave_hex>` | Check una clave AES específica |
| `hf mfdes chk` | `-v` | Verbose output |
| `hf mfdes bruteaid` | `--start <AID>` | Brute-force de AIDs |

> [!warning] Diccionarios DESFire
> Los diccionarios están en `client/dictionaries/mfdes_default_keys.dic`. Contienen ~58 keys DES, ~51 AES, ~4 3K3DES. Si las claves de tu tarjeta no están en el diccionario, NO se podrán encontrar por brute-force.

### Comandos de Gestión de Aplicaciones

| Comando | Parámetro | Descripción |
|---|---|---|
| `hf mfdes createapp` | `--aid <AID>` | Crea una aplicación |
| `hf mfdes deleteapp` | `--aid <AID>` | Elimina una aplicación |
| `hf mfdes createfile` | `--aid <AID> --fid <FID>` | Crea un archivo estándar |
| `hf mfdes createfile` | `--backup` | Crea un archivo backup |
| `hf mfdes createvaluefile` | `--aid <AID> --fid <FID>` | Crea un archivo de valor |
| `hf mfdes deletefile` | `--aid <AID> --fid <FID>` | Elimina un archivo |
| `hf mfdes chfileset` | Cambia settings de archivo |

### Comandos de Lectura/Escritura

| Comando | Parámetro | Descripción |
|---|---|---|
| `hf mfdes readfile` | `--aid <AID> --fid <FID>` | Lee un archivo |
| `hf mfdes writefile` | `--aid <AID> --fid <FID>` | Escribe un archivo |
| `hf mfdes value` | `--cmode mac --op credit` | Operación de crédito en value file |

### Comandos de Claves

| Comando | Parámetro | Descripción |
|---|---|---|
| `hf mfdes changekey` | Cambia una clave | |
| `hf mfdes changekeyev2` | Cambia clave con protocolo EV2 | |
| `hf mfdes getkeysettings` | Obtiene configuración de claves | |
| `hf mfdes getkeyversion` | Obtiene version de clave | |

### Comandos de Trace/Sniff

| Comando | Parámetro | Descripción |
|---|---|---|
| `hf 14a list` | Lista actividad ISO 14443A | |
| `trace list -1 -t 14a/des` | Decodifica trace con DESFire decoding | |
| `hf 14a apdu` | Envía APDU raw | |
| `hf 14a raw` | Envía comando raw | |

### Comandos Gallagher

| Comando | Parámetro | Descripción |
|---|---|---|
| `hf gallagher clone` | `--rc <n> --fc <n> --cn <n>` | Clona credencial Gallagher |
| | `--sitekey <hex>` | Site key |
| | `-k <key> -t aes` | Clave y tipo |

### Alias cortos

`hf mfdes` = `hf mfd` (ambos son válidos)

```
hf mfd info
hf mfd lsapp --no-auth
hf mfd lsfiles --aid <AID>
```

---

## 4. Estructura de AIDs (Application IDs)

### Conceptos

- Cada DESFire contiene un PICC (tarjeta) con múltiples **Applications** identificadas por un **AID** de 3 bytes
- Cada Application contiene **Files** identificados por un **File ID** (`0x00` a `0x1F`)
- El AID `0x000000` es el nivel PICC (card master)

### AID Database en Proxmark3

El archivo `aid_desfire.json` en `client/resources/` contiene un mapeo de AIDs conocidos a vendors/sistemas.

AIDs notables:

| AID (MSB) | Sistema | Vendor |
|---|---|---|
| `2F81F4` | Gallagher (ACS) | Gallagher |
| `2081F4` | Gallagher (directory) | Gallagher |
| `F213F0` / `F013F2` | ORCA (Seattle transit) | INIT |
| `F21381` | Ventra (Chicago transit) | Cubic |
| `F210E0` | Hop Fastpass (Portland transit) | HOP |
| `F484E3` | HID SIO DESFire EV3 | HID |
| `F484E4` | HID DESFire EV3 Factory | HID |
| `D9494F` | HID EV1 ER marker | HID |
| `030201` | NDEF | NXP |
| `78E127` | Disney MagicBand | Disney |
| `44434C` | Disney MagicBand (unknown) | Disney |
| `F70090` | Disney Hotel | Disney |
| `FCD384` | UniFi Access | Ubiquiti |
| `436341` | UniFi Access (ACC, post-enrollment) | Ubiquiti |
| `704976` | UniFi Access (VID) | Ubiquiti |
| `6F7064` | OpenPath/Avigilon Alta PACS | Avigilon |
| `6F706C` | OpenPath/Avigilon Alta PACS | Avigilon |
| `4F49D9` | HID legacy GenuineHID DRM | HID |
| `D184F4` | HID DESFire EV3 encoding | HID |
| `F402D0` | Plzenska karta (Czech transit) | -- |
| `F9AE22` | HSL (Finnish travel card) | -- |

### Brute-force de AIDs

```bash
hf mfdes bruteaid --start 436341
```

> [!tip] Probar ambos endian
> Algunos AIDs pueden estar en endian inverso. Probar ambos:
> ```bash
> hf mfdes bruteaid --start 436341
> hf mfdes bruteaid --start 143C43
> ```

### MFC MAD Mapping

Los AIDs DESFire se mapean a MIFARE Classic MAD AIDs según AN10787:

- ORCA `F213F0` -> MAD `213F` -> "multi-modal transit"
- Ventra `F21381` -> MAD `2138` -> "Bus and rail fare collection (Ventra) [Cubic]"
- Hop Fastpass `F210E0` -> MAD `210E` -> "Integrated multi-modal transport ticketing"

---

## 5. Endianness de AIDs

> [!warning] Confusion comun
> La endianness de los AIDs DESFire es un tema de confusion frecuente. El protocolo nativo DESFire usa **LSB first** (little endian), pero Proxmark3 los muestra en **MSB** (big endian).

### Regla

- En el bus (wire/trace): **LSB first** (little endian)
- En `aid_desfire.json`: **MSB** (big endian)
- NXP TagInfo mezcla ambos: tab "IC Info" = correcto (LE), tab "Full Scan" = incorrecto (BE en algunos casos)

### Ejemplo real (Gallagher)

```
Trace: F4 81 2F (LSB first en el bus)
LE interpretado: 0x2F81F4
PM3 muestra: 2F81F4
TagInfo IC Info: 2F81F4 (correcto)
TagInfo Full Scan: 2081F4 (endian incorrecto en este caso)
```

> [!tip] Verificacion
> Proxmark3 maneja la endianness correctamente. Cuando veas un AID en TagInfo, verifica si la pantalla coincide con lo que PM3 muestra. En la comunidad se acostumbra a probar ambas endianness, ya que los datos reportados desde NXP TagInfo han dado resultados mixtos.

---

## 6. Key Types y Criptografía

### Tipos de Clave

| Tipo | Tamaño | Notas |
|---|---|---|
| DES (1TDEA) | 8 bytes | En DESFire, siempre se empaqueta como 2TDEA con ambas mitades iguales |
| 2TDEA | 16 bytes | Key default de fabrica (all zeros) |
| 3K3DES (3TDEA) | 24 bytes | No soportado en D40 original |
| AES-128 | 16 bytes | Disponible desde EV1 |
| AES-256 | 32 bytes | Solo Duox (keyType 0b11) |

### Clave por defecto de fabrica

```
Clave PICC Master (key 0): 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
Tipo por defecto: 2TDEA
Version: 0
```

> [!info] Default Application Key
> Cuando se crea una nueva aplicación, su AMK (Application Master Key) por defecto es all-zeros. Sin embargo, el PICC puede configurar un "default new application key" diferente. Gallagher por ejemplo lo cambia.

### Single DES vs 2TDEA

DESFire no tiene un tipo de clave "DES" como tal. Tiene 2TDEA y 3K3DES. Cuando ambas mitades de una clave 2TDEA son iguales, opera como single DES:

```
ENC(k1) -> DEC(k2) -> ENC(k1) colapsa a solo ENC(k) si k1 == k2
```

> [!warning] Key Version como leakage
> En DES, el LSB de cada byte se usa como parity. DESFire usa esos bits como key version. Si el creador de la clave dejo los parity bits, la version de la clave puede filtrar informacion sobre la clave misma. **Estado:** observado en comunidad.

### Session Key con Single DES

Si la clave 2TDEA tiene ambas mitades iguales (single DES mode), la session key tambien se genera como single DES. **Estado:** observado en comunidad.

---

## 7. Key Diversification - Gallagher

### Proceso

Gallagher diversifica las claves DESFire usando NXP AN-10922 desde los MIFARE Site Keys.

Documentación: https://github.com/megabug/gallagher-research/blob/master/formats/card-specific/mifare-desfire.md

Proxmark3 tiene implementación del KDF:

```bash
hf gallagher clone --rc 1 --fc 777 --cn 77777 --il 1 --sitekey 3112B738D8862CCD34302EB299AAB456 -k 11223344556677889900112233445522 -t aes
```

> [!info] Procedencia de la sitekey
> `3112B738D8862CCD34302EB299AAB456` es la **sitekey de demo** del repositorio público de research [megabug/gallagher-research](https://github.com/megabug/gallagher-research). Los valores FC 777 / CN 77777 / `-k 1122...` son de ejemplo. No es la site/master key real de ninguna instalación; es material público de investigación, no un secreto de cliente.

> [!warning] FormatPICC no resetea application keys
> `formatpicc` no resetea la "default new application key". Si la tarjeta viene de un sistema que cambio el default app key (como Gallagher), el clone fallara porque la app se crea con la clave default y luego no puede autenticar. Solucion: usar una tarjeta virgen o escribir sobre archivo existente.

### Solución para tarjetas Gallagher ya formateadas

En lugar de `formatpicc` + `gallagher clone`, escribir directamente sobre el archivo existente en AID `2081F4`:

```bash
hf mfdes writefile --aid 2081f4 --fid 0 --data <nuevos_datos>
```

---

## 8. HID DESFire EV3 y PACS

### Perfiles de codificación HID

HID tiene dos perfiles para DESFire:

1. **Compatibility Profile** (EV1-style):
 - 3DES keys
 - UID fijo requerido
 - Sin proximity check
 - Legacy AIDs

2. **High Security Profile** (EV3):
 - AES keys
 - Encrypted file comms
 - Proximity check activo
 - Random UID soportado
 - Nuevo AID `F484E3`

### HID Signo Readers

- Realizan proximity check con tarjetas EV3 en modo high security
- Si el firmware es suficientemente reciente, soporta EV3
- EV1 encoding en Signo: NO hace proximity check
- Downgrade attack posible si EV1 no esta deshabilitado en el reader

### AIDs HID DESFire

| AID | Nombre | Notas |
|---|---|---|
| `F484E3` | SIO DESFire EV3 - "Field Encoder" | Realmente factory encoded |
| `F484E4` | SIO DESFire EV3 - "HID Factory" | GenuineHID para EV3 |
| `D9494F` | HID EV1 ER (Encoder Ready) | DRM marker |

> [!warning] AIDs mal etiquetados
> En la comunidad se ha observado que `F484E3` esta etiquetado como "Field Encoder" pero aparece en tarjetas factory-encoded. `D9494F` tambien esta mal etiquetado como "field encoder" cuando es el EV1 ER marker AID. **Estado:** observado en comunidad.

### HID SIO y Clonación

Los SIO packets de HID:
- Se transmiten en claro DESPUÉS de la autenticación
- Los datos criticos están encriptados con una clave que solo conoce el SAM del reader
- El SIO esta cryptographicamente ligado al UID
- Incluso con las claves de la tarjeta, necesitas UID changeable card
- Necesitas desencriptar y re-encriptar el SIO para el nuevo UID
- No existen magic DESFire cards funcionales completas hoy

---

## 9. MIFARE 2GO y Google Wallet

### Funcionamiento (analisis de comunidad)

MIFARE 2GO es la solución de NXP para DESFire virtual en Google Wallet:

- Datos y claves se almacenan localmente en el dispositivo
- Claves se importan al KeyStore mas fuerte disponible (TEE/StrongBox)
- Claves están diversificadas y rotadas periodicamente
- El KDF input esta relacionado con el FCI template, conectado al file `0x1F`
- El "Mifare Applet Bundle" es un JSON almacenado en base de datos `gms.pay`, tabla `closedloopbundles`
- Entradas encriptadas por claves GMS, solo desencriptadas para emulacion

### Estructura del Bundle

```json
// CARD->APP->FILE hierarchy
// Files reference keys by keystore "aliases"
{
 "piccUid": "<UID_EJEMPLO>",
 // ... apps and files
}
```

### Sistemas que usan MIFARE 2GO en Google Wallet

- Myki (Australia) -- algunas claves pueden ser estáticas
- SmartTrip (Washington DC)
- Clipper (San Francisco)
- ORCA (Seattle)
- Presto (Canada)

> [!info] File ID 0x1F como diversifier
> El file `0x1F` tiene un proposito especial: retorna el FCI template cuando se selecciona app por DF Name. En Google Wallet, Myki y otros lo usan como diversificador. Este archivo no cuenta hacia el limite de memoria. **Estado:** observado en comunidad.

---

## 10. DESFire Magic Cards

### Estado actual

> [!warning] NO existe una magic DESFire card completa
> Las "DESFire magic cards" disponibles solo emulan el UID y ATS. NO emulan el command set DESFire. Son esencialmente UMC (Ultimate Magic Card) configurados para responder como DESFire durante anticollision.

### Producto conocido

- KSEC/OnlySec DESFire emulator: https://labs.ksec.co.uk/product/mifare-desfire-compatible-uid-modifiable-emulator-card/
- Lab401 DESFire magic card: https://shop.mtoolstec.com/product/4-7-byte-uid-changeable-desfire-magic-card
- AliExpress (~58 EUR): DESFire con UID, SAK, ATQA, ATS changeable

### Detección

```bash
# La magic card NO responde a comandos DESFire
hf mfdes info # FALLA
hf 14a info # Funciona, muestra UID/ATQA/SAK/ATS
```

> [!tip] Distancia con DESFire
> En la comunidad se ha observado que a veces conviene dejar algo de distancia con las tarjetas DESFire. Colocar la tarjeta DEBAJO del PM3 Easy puede funcionar mejor que encima. **Estado:** observado en comunidad.

### Comandos UMC (posible)

La card de AliExpress parece usar el command set UMC:

```
cf00000000cd00... # Set UID (con password default)
```

---

## 11. DESFire EV3C (MFC Mapping)

### Descripcion

DESFire EV3C es una variante de EV3 que incluye soporte para MIFARE Classic mapping. Permite mapear bloques MFC a archivos DESFire.

### Datasheet

- NXP part: `MF3D83C0DA8`
- Product brief: `https://www.plasticard.de/wp-content/uploads/2021/12/EN-MIFARE-DESFire-EV3-C.pdf`

### Disponibilidad

Disponible en JCOP 4.5 cards:

- Alibaba: `https://www.alibaba.com/product-detail/Wholesale-New-Product-J3R452-Dual-Interface_1600434887394.html`
- Precio: ~10 EUR/card (sample), ~3 EUR en bulk
- Viene con DESFire EV3C applet pre-instalado

### Comandos EV3C nuevos

| Comando | Código | Descripción |
|---|---|---|
| CreateMFCMapping | `0xCF` | Crea mapeo entre bloques MFC y archivos DESFire |
| RestoreTransfer | | Restaura operación Transfer (MFC `0xB0`) |
| RestrictMFCUpdate | | Restringe actualización MFC |

### Licencias

El MFC mapping requiere una licencia:
- Firmada con clave MAC usando PICC key `0x32`
- Define qué bloques y permisos se pueden mapear
- Generada por el propietario de los datos MFC

### Cambios necesarios en Proxmark3 (propuesta de comunidad)

- `createapp`: enable MFC mapping
- `createfile`: enable MFC mapping en file options
- `setconfig`: EV3C-specific option para 4 byte UID
- `auth`: `--force` argument para auth con key `0x32` (permanently disable MFC)
- Nuevos comandos: `createmfcmapping`, `restoretransfer`, `restrictmfcupdate`

---

## 12. DESFire Light

- Versión reducida de DESFire
- Estructura inusual: puede tener archivos directamente sin aplicaciones
- Encontrada en BursaKart (Turquía transit)
- Mencionada en Common Criteria docs como "Pegasus DESFire Light"

> [!info] Especulación
> Se ha planteado como hipotesis que DESFire Light podria fabricarse a partir de wafers que no superaron el control de calidad para DESFire completo, de forma analoga a como las GPUs de gama alta defectuosas se rebajan a gama media con algunos nucleos deshabilitados. **Estado:** hipótesis técnica / pendiente de validar.

---

## 13. NDEF sobre DESFire

### Formato NDEF en DESFire EV1+

El proceso para crear un contenedor NDEF en DESFire:

1. Create Application con AID aleatorio, key settings restrictivos, ISO DF Name `D2760000850101`
2. Create Capability Container file (ID `0x01`, ISO file ID `0xE103`)
3. Create NDEF file (ID `0x02` o superior)

### Comando Create Application extendido

```
90CA00000EE69771092210E1D276000085010100
```

- AID: `E69771` (LSB first)
- Key settings: prohibit create/list sin AMK
- Numero de keys: `0x22` (2 keys + bit `0x20` indica ISO identifiers)
- ISO File ID: `E110`
- ISO DF Name: `D2760000850101`

### Comando Create CC File

```
90CD0000090103E100EEEE0F000000
```

- File ID: `0x01`
- ISO File ID: `0xE103`
- Length: `0x0F`
- Comms: `0x00`
- Access rights: `0xEEEE`

### Script Python

En la comunidad se publicó un script para crear NDEF en DESFire EV1: `desfire-ev1-create-ndef-minimal.py`

> [!warning] Memoria no recuperable
> Crear una aplicacion NDEF en una tarjeta de transito puede consumir memoria que NO se recupera al eliminar la aplicación (excepto con FormatPICC). EV1 especialmente no libera memoria al borrar apps.

---

## 14. Proximity Check Anti-Relay

### DESFire EV2+ feature

Proximity Check mide el round-trip time de forma criptográficamente protegida para detectar relay attacks.

### Patente referenciada

US Patent: https://patentimages.storage.googleapis.com/be/05/3c/48469bb9688c51/US10044512.pdf

### Implementación en HID

- HID Signo readers realizan proximity check con tarjetas DESFire EV3 encoded en high security mode
- Similar a MIFARE Plus proximity check
- Proxmark3 tiene un Lua script para MFP proximity check que podria adaptarse

### Proximity Check en EV3

El proximity check se envía SIN status byte en native mode (único comando con esta particularidad).

> [!info] Relay attack teórico
> En discusiones de comunidad se ha descrito el proposito del transaction timer de EV3: mitigar ataques en los que un atacante Man-in-the-Middle (MitM) retrasaria la ejecucion del comando CommitTransaction. Para ello, MIFARE DESFire EV3 incorpora una funcion de transaction timer. El escenario de riesgo planteado es que un atacante mantenga la tarjeta alimentada mientras es controlada por un agente remoto en transporte público. **Estado:** observado en comunidad / hipótesis de ataque.

---

## 15. DESFire en JavaCard (JCOP)

### JCOP con DESFire

Las tarjetas JCOP de NXP pueden venir con applets DESFire pre-instalados:

| JCOP | DESFire | Source |
|---|---|---|
| JCOP 4 (J3R200) | DESFire EV2 | Feitian (Alibaba) |
| JCOP 4 (J3R180, J3R150 EMV) | MIFARE Plus | PiSwords (AliExpress) |
| JCOP 4.5 (J3R452) | DESFire EV3C | mwicard (Alibaba) |

### DESFire sobre interfaz de contacto

En un caso práctico se logró comunicar con el applet DESFire a través de la interfaz de contacto usando `com.nxp.id.jcopx.memory.MemoryAccessX` para transferir datos.

- DESFire AID en JavaCard: `D276000085304A434F900101`
- Requiere interfaz contactless normalmente, pero se puede bypassear
- El applet intercepta SELECT por AID (no permitido en applets normales)
- Solo 1 logical channel disponible cuando DESFire esta instalado
- Bugs en applets NXP: crear segunda copia del applet rompe el primero

### Limitaciones para emular DESFire en JavaCard

1. No se pueden recibir comandos native (solo APDU)
2. Minimo 2 bytes de respuesta (DESFire native envía 1 byte status)
3. No se pueden registrar AIDs dinámicamente desde un applet
4. SELECT por DF es manejado por el card manager, no por el applet

### APDU Response Codes

DESFire usa status codes en el rango `90xx` (application-specific):

- Referencia: https://www.eftlab.com/knowledge-base/complete-list-of-apdu-responses
- ISO wrapping: primer byte `0x91`, segundo byte = status real

---

## 16. Delegated Application Management (DAM)

### Información conocida (observado en comunidad)

- Disponible en EV2+ (y Light)
- No se puede usar hasta que las DAM-related keys se cambien
- Requiere `changekeyev2` para configurar
- Debe estar autenticado con PICC master key
- AN12696 tiene algo de información con SAM

### Rolling Keysets

El bit de rolling keysets en key settings (ks3) hace que la tarjeta espere 4 bytes adicionales después de los key settings. Proposito exacto desconocido.

---

## 17. Sistemas de Transporte Público

### Tarjetas documentadas

| Sistema | Tarjeta | Tipo | AID(s) | Notas |
|---|---|---|---|---|
| Seattle ORCA | Next-gen | DESFire EV3 | `F213F0` | MIFARE 2GO en Google Wallet |
| Chicago Ventra | ORD Ventra | DESFire EV1 256B | `F21381` | DF Name: OttApplication |
| Portland Hop | PDX Hop Fastpass | DESFire EV1 256B | `F210E0` | AES keys |
| Atlanta MARTA | Breeze Card | DESFire | `000001` | AID simple |
| Prague Litačka | Plzenska karta | DESFire | `F402D0` | |
| Helsinki HSL | HSL card | DESFire | `F9AE22` | |
| Melbourne Myki | Myki | DESFire | `F210F0` | MIFARE 2GO |
| BKK Bangkok | Rabbit | DESFire | Varios | Comparte AIDs con BEM |
| Macau | mCard | DESFire? | -- | Sin confirmar |
| Disney World | MagicBand+ | DESFire | `030201`, `78E127`, `F70090`, `44434C` | Múltiples AIDs |

> [!info] Serial number bug
> En la comunidad se ha comentado un caso curioso: un investigador que hizo ingenieria inversa de la tarjeta ORCA original hace tiempo observo que la implementacion de NXP arrastra el mismo bug de parsing del numero de serie de tarjeta que el presente en su propio codigo inicial. **Estado:** anécdota de comunidad / pendiente de validar.

---

## 18. Troubleshooting

### Problemas y Soluciones

| Problema                                                         | Solución                                                                                                                 |
| ---------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| `UART:: write time-out` al ejecutar comandos DESFire             | Cambiar cable USB (el que viene con PM3 es malo)                                                                         |
| `Desfire anticollision fail`                                     | Cable USB deficiente causa voltage drop / brownout                                                                       |
| `Select or authentication AID 000000 failed. Result [202]`       | Necesita distancia entre tarjeta y antena DESFire                                                                        |
| `hf mfdes chk` no encuentra keys del diccionario                 | Las claves probablemente no están en el diccionario. DESFire no es vulnerable a key recovery                             |
| `Can't get list of applications on tag`                          | Clave PICC cambiada, no se puede enumerar apps sin autenticación                                                         |
| `hf mfd deletefile` envía "nonsense" / `df name selection` error | Bug: struct `DesfireContext_t` no inicializada a zero. Ver [[#19. Bug Critico - Struct Zero-Initialization]]             |
| `hf mfd lsf` muestra basura después de funcionar                 | Mismo bug de zero-initialization                                                                                         |
| `hf mfdes value --cmode mac` falla con "length error"            | Upper bound del value file era 0. Establecer un upper bound real resuelve el problema                                    |
| `Desfire CreateFile command error. Result: -20` con FID alto     | FID maximo es `0x1F` (31). FID `0x1F` tiene uso especial (FCI template)                                                  |
| Crear archivo backup falla                                       | Verificar FID < 0x1F, verificar permisos y que la aplicación existe                                                      |
| Error `9D` al crear aplicación                                   | Permiso denegado -- probablemente no hay espacio EEPROM suficiente                                                       |
| Memoria no se libera al borrar apps                              | Normal en DESFire (excepto EV3 con delegated app management). Solo `formatpicc` libera toda la memoria                   |
| `formatpicc` falla                                               | Requiere autenticación con CMK (Card Master Key, key 0 en AID 000000)                                                    |
| Tarjeta DESFire magic no detectada por `hf mfdes info`           | La magic card solo emula UID/ATS, no el command set DESFire. Usar `hf 14a info`                                          |
| NXP TagInfo muestra espacio disponible > tamaño total            | TagInfo muestra tamaño nominal, no real. EV3 4K real = 5120 bytes                                                        |
| `strndup` compilation error en MinGW                             | Reemplazar `strndup` por `str_ndup` en el source                                                                         |
| Card no lee en PM3/Flipper/Chameleon pero sí en reader real      | Posible problema de antena/distancia. También podría necesitar un "wake up" del reader real primero                      |
| `hf mfdes chk` con diccionario no encuentra key conocida         | Bug: cuando se especifica `-f dict`, el comando falla antes de probar. Usar `-k <key_hex>` para especificar directamente |
| DESFire keys reportadas como "2TDEA" en vez de "DES"             | Correcto: DESFire no tiene tipo "DES". 2TDEA con ambas mitades iguales = single DES funcionalmente                       |

---

## 19. Bug Critico - Struct Zero-Initialization

### Problema

En la comunidad se reportó que comandos como `hf mfd deletefile` y `hf mfd lsf` enviaban datos incorrectos, incluyendo intentos de "DF name selection" cuando no se había especificado un DF name.

### Causa raíz

```c
// INCORRECTO:
DesfireContext_t dctx;

// CORRECTO:
DesfireContext_t dctx = {0};
```

Los structs en C no se inicializan automáticamente a zero. El campo de longitud del DF name tenia basura (`0xFF`), causando que el código intentara seleccionar por DF name.

### Fix

Reemplazar todas las ocurrencias de `DesfireContext_t dctx;` con `DesfireContext_t dctx = {0};` en `cmdhfmfdes.c`.

Branch con fix: https://github.com/kormax/proxmark3/tree/mfdes-add-zero-initializer-for-ctx

### Lección

> [!warning] C Initialization
> Como recuerda la discusión técnica, la especificación de C permite explícitamente que los valores queden sin inicializar. Incluso en C23, una declaración sin inicializador (`DesfireContext_t dctx;`) NO garantiza valores zero. La lección práctica es seguir siempre el patrón de inicializar a cero las estructuras de forma explícita.

---

## 20. Datos Técnicos de Referencia

### Storage Sizes reales

| Modelo | Nominal | Real (free memory) |
|---|---|---|
| DESFire EV1 256B | 256 bytes | 512 bytes |
| DESFire EV1 2K | 2048 bytes | -- |
| DESFire EV1 4K | 4096 bytes | -- |
| DESFire EV1 8K | 8192 bytes | -- |
| DESFire EV3 4K | 4096 bytes | 5120 bytes |
| DESFire EV3 8K | 8192 bytes | ~8192 bytes |

### File IDs

| Rango | Notas |
|---|---|
| `0x00` a `0x1E` | Disponibles para uso |
| `0x1F` | Reservado: FCI template (retornado al seleccionar por DF Name) |

### PICC Level Key Settings (flags)

```
[1...] CMK Configuration changeable : YES/NO
[.1..] CMK required for create/delete : YES/NO
[..1.] CMK required for AID list : YES/NO
[...1] CMK is changeable : YES/NO
```

### Random UID

| Byte UID[0] | Significado |
|---|---|
| `0x08` | ISO-compliant random ID |
| `0x80` | Legacy random ID (compatible con DESFire EV1) |

> [!warning] Random UID es permanente
> Una vez habilitado Random UID, NO se puede deshabilitar. El bit es "1b = Enable, 0b = No change" (no "disable").

### Max keys por aplicación

- Determinado al crear la aplicación
- Key indices son consecutivos (0, 1, 2, ...), no se pueden tener gaps
- PICC keys son un caso especial
- Delegated Application Management puede tener casos especiales

---

## 21. Recursos y Documentación

### Datasheets y Docs

| Documento | URL / Notas |
|---|---|
| DESFire D40 (original) | `M075031_desfire.pdf` (circula en la comunidad) |
| DESFire EV1 | https://www.nxp.com/docs/en/data-sheet/MF3ICDX21_41_81_SDS.pdf |
| DESFire EV2 | NXP website (bajo NDA los completos) |
| DESFire EV3 SDS | https://www.nxp.com/docs/en/data-sheet/MF3D_H_X3_SDS.pdf |
| DESFire EV3C product brief | https://www.plasticard.de/wp-content/uploads/2021/12/EN-MIFARE-DESFire-EV3-C.pdf |
| DESFire EV3C part | https://www.nxp.com/part/MF3D83C0DA8 |
| Duox SDS | https://www.nxp.com/docs/en/data-sheet/MF3E(H)x3_SDS.pdf |
| AN10787 (MAD AID mapping) | NXP Application Note |
| AN10922 (Key diversification) | NXP Application Note |
| AN12196 (Rolling keysets, Random ID) | NXP Application Note |
| AN12696 (DAM with SAM) | NXP Application Note |
| AN12752 (DESFire features overview) | NXP Application Note -- recomendada en la comunidad como referencia de cabecera |
| AN12753 | NXP Application Note |
| AN14223 (VDE EV Charging) | https://www.nxp.com/docs/en/application-note/AN14223.pdf |
| Proxmark3 DESFire doc | https://github.com/RfidResearchGroup/proxmark3/blob/master/doc/desfire.md |
| DESFire protocol RE | https://codeberg.org/RevK/DESFireAES/src/branch/master/DESFire.pdf |
| Gallagher research | https://github.com/megabug/gallagher-research/blob/master/formats/card-specific/mifare-desfire.md |
| EV3 Auth reversal paper | https://www.isecure-journal.com/article_175420_98d430a2797b10ac1ca6dbe3341ef662.pdf |
| HID DESFire EV3 datasheet | https://www.hidglobal.com/sites/default/files/documentlibrary/pacs-mifare-desfire-ev3-card-ds-en_0.pdf |
| Disney payment system | https://gbppr.net/2600/disney/payment-system-user-manual.pdf |
| Proximity check patent | https://patentimages.storage.googleapis.com/be/05/3c/48469bb9688c51/US10044512.pdf |
| APDU response codes | https://www.eftlab.com/knowledge-base/complete-list-of-apdu-responses |

### Proxmark3 Resources

| Recurso | Ubicación |
|---|---|
| AID database | `client/resources/aid_desfire.json` |
| Key dictionaries | `client/dictionaries/mfdes_default_keys.dic` |
| DESFire commands source | `client/src/cmdhfmfdes.c` |
| Protocol definitions | `common_arm/protocols.h` |
| "Unofficial DESFire Bible" | Agregado al repo (julio 2025) |

### Herramientas para DESFire

| Herramienta | Plataforma | Notas |
|---|---|---|
| Proxmark3 | HW | Herramienta principal |
| NFC TagInfo by NXP | Android/iOS | Identifica AIDs, muestra estructura |
| MetroDroid | Android | Parsea tarjetas de transporte |
| Metroflip | Flipper Zero | App de transporte para F0 |
| NFC TagWriter | Android | Puede formatear NDEF en DESFire |
| TapLinx SDK | Android/Desktop | SDK oficial NXP (requiere licencia/online) |
| Desfsh | Desktop | Interacción básica con DESFire (limitado) |
| Chameleon Ultra | HW | NO soporta emulación DESFire |
| Flipper Zero | HW | Limitado para DESFire |

### Books/Blogs

- RevK (Adrian Kennard) DESFire blog: https://www.revk.uk/search?q=desfire
- Proxmark3 wiki: https://pm3.dev/

---

## Crosslinks

- [[MIFARE]] -- Familia MIFARE general
- [[Duox]] -- MIFARE Duox (sucesor asimétrico)
- [[Control de acceso fisico (PACS)]] -- Control de acceso físico
- [[iCLASS]] -- HID iCLASS/SEOS (alternativa PACS)
- [[NFC General]] -- NFC general
- [[ISO 7816 - Smartcards]] -- Smartcards y JavaCard
- [[Ultralight NTAG]] -- NTAG424 y relacionados

---
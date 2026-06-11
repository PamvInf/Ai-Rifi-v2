---
title: Fudan - FM11RF08 / FM1208 / FM1280
aliases:
 - FM11RF08
 - FM11RF08S
 - FM11RF005M
 - FM11RF005SH
 - FM11RF005U
 - FM1208
 - FM1208-09
 - FM1208-10
 - FM1216-137
 - FM1280-194
 - Fudan Micro
 - Shanghai Fudan Microelectronics
 - Fudan MFC
 - Fudan NFC
tags:
 - Fudan
 - FM11RF08
 - HF
 - MIFARE-compatible
 - Proxmark3
date: 2026-06-08
---

# Fudan Microelectronics - FM11RFxx / FM12xx Family

> [!warning] Uso responsable
> Esta nota documenta investigación de seguridad, análisis técnico y modelos de amenaza sobre sistemas RFID/NFC/PACS. Úsala solo en laboratorio, hardware propio o entornos con autorización explícita. No debe aplicarse sobre sistemas ajenos, activos o en producción.

---

## Tabla de Contenidos

- [[#1. Visión General de la Familia Fudan]]
- [[#2. Modelos y Variantes]]
- [[#3. Comandos Proxmark3 para Fudan]]
- [[#4. Backdoor Key (Clave trasera)]]
- [[#5. FM11RF08S - Static Encrypted Nonces]]
- [[#6. FM11RF005M / FM11RF005SH - Chips de 512 bit]]
- [[#7. FM1208 / FM1216-137 - CPU Cards (Dual Interface)]]
- [[#8. FM1280-194 - Clones DESFire EV1]]
- [[#9. Fudan en Sistemas Reales]]
- [[#10. Scripts Python del Proxmark3]]
- [[#11. Clonación y Magic Tags]]
- [[#12. Algoritmo Shanghai y SM1]]
- [[#13. Fudan Ultralight]]
- [[#14. Troubleshooting]]
- [[#15. Referencias y Recursos]]

---

## 1. Visión General de la Familia Fudan

Fudan Microelectronics (Shanghai Fudan Microelectronics Group) produce una amplia gama de chips RFID/NFC compatibles con MIFARE Classic y otros estándares ISO 14443A. Estos chips son ampliamente usados en Asia para sistemas de transporte público, control de acceso (PACS), tarjetas de hotel, máquinas arcade, y etiquetas de filamento 3D (BambuLab).

> [!info] Filosofía
> "First we identify, then we hack" -- La identificación correcta del chip es el primer paso critico antes de intentar cualquier ataque.

Los chips Fudan se pueden dividir en dos categorias principales:

1. **Compatibles MIFARE Classic** (FM11RF08, FM11RF08S, FM11RF005M): Responden a comandos MFC estándar, pero tienen diferencias internas.
2. **CPU / Dual Interface** (FM1208, FM1216-137, FM1280): Incluyen un coprocesador CPU (compatible 8051) junto con la parte MFC.

> [!warning] Identificación incorrecta
> Muchos chips Fudan son detectados como "MIFARE Classic 1K" genericos por herramientas como Flipper Zero. Siempre usar `hf mf info` y verificar el fingerprint para identificar correctamente el chip.

**Crosslinks**: [[MIFARE]] | [[ISO 14443A]] | [[Control de acceso fisico (PACS)]] | [[DRM en consumibles RFID]]

---

## 2. Modelos y Variantes

### 2.1 Tabla de Modelos

| Modelo | Memoria | SAK | ATQA | Crypto | PRNG | Backdoor | Notas |
|---|---|---|---|---|---|---|---|
| FM11RF08 | 1K (16 sectores x 4 bloques) | 08 | 00 04 | Crypto-1 | Weak | Si (`A31667A8CEC1`) | MFC 1K compatible estandar |
| FM11RF08S | 1K + 2 sectores extra | 08 | 00 04 | Crypto-1 + Static Nonces | Static Enc | Si | S = Static encrypted nonces |
| FM11RF08S-7B | 1K | 08 | 00 04 | Crypto-1 + Static Nonces | Static Enc | Si | Variante vendida como magic |
| FM11RF005M | 512 bit (0.5K, bloques de 4 bytes) | 08 | 00 05 | Crypto-1 | - | - | Mini, 4-byte block responses |
| FM11RF005SH | 512 bit | 53 | - | Shanghai Algorithm | - | - | Algoritmo Shanghai, restringido |
| FM11RF005U | 512 bit | - | - | - | - | - | Dificil de obtener |
| FM1208-09 | CPU (sin MFC) | 20 | 00 08 | - | - | No | Sin modo MIFARE Classic |
| FM1208-10 | CPU + MFC 1K | 28 | 00 04 | Crypto-1 | Weak | Si (`A31667A8CEC1`) | Dual interface |
| FM1216-137 | CPU + MFC 1K (16K EEPROM) | 28 | 00 04 | SM1 (National Secret) | Weak | Si (`A31667A8CEC1`) | CPU con algoritmo nacional |
| FM1280-194 | DESFire EV1 4K clone | - | - | - | - | - | Vendido como DESFire EV1 |
| FM1280-198 | DESFire EV1 8K clone | - | - | - | - | - | Presunto clone 8K |

### 2.2 Block 0 Signatures

Los chips Fudan tienen patrones identificables en el Block 0:

**FM1208-10 / FM1216-137** (SAK 28, backdoor `A31667A8CEC1`):
```
Block 0: [UID 4 bytes] [XX] 28 04 00 90 53 B7 0C 00 00 00 00
```
El sufijo `9053B70C00000000` despues del ATQA es un patron consistente en los modelos FM1208-10 y FM1216-137.

**FM11RF08** (SAK 08, backdoor `A31667A8CEC1`):
```
Block 0: [UID 4 bytes] [BCC] 08 04 00 [03 BB 48 1D] [3C E4 37 1D]
```

> [!tip] Detección por doegox
> La deteccion del FM1216-137 se basa en: `backdoor=k08` + `SAK=28` + `block0[5:] = 2804009053B70C00000000`. Implementado en el fingerprint de Proxmark3.

### 2.3 Sectores Extra del FM11RF08S

El FM11RF08S tiene 17 sectores en vez de los 16 estandar de MFC 1K. Los dos sectores adicionales estan en los indices 32 y 33.

> [!info] Sectores extra
> Estos sectores extra solo son verificados por la APK oficial de Fudan. La mayoria de lectores los ignoran. Un dump completo tiene 1152 bytes (17 sectores x 4 bloques x 16 bytes) en vez de los 1024 bytes estandar.

**Crosslinks**: [[MIFARE]] | [[DESFire]] | [[ISO 14443A]]

---

## 3. Comandos Proxmark3 para Fudan

### 3.1 Identificación

| Comando | Parámetro | Descripción |
|---|---|---|
| `hf 14a info` | - | Información ISO 14443-A basica (UID, ATQA, SAK, ATS) |
| `hf search` | - | Busqueda automatica de tags ISO 14443-A |
| `hf mf info` | - | Información detallada MIFARE: fingerprint, backdoor key, PRNG |

> [!tip] Flujo de identificación
> Siempre ejecutar `hf mf info` despues de `hf 14a info`. El primero detecta el fingerprint Fudan, la backdoor key, y el tipo de PRNG.

### 3.2 Lectura con Backdoor

| Comando | Parámetro | Descripción |
|---|---|---|
| `hf mf isen` | `--collect_fm11rf08s -c 4 -k A31667A8CEC1` | Recolectar nonces estaticos encriptados usando backdoor key |
| `hf mf rdsc` | `-k A31667A8CEC1` | Leer sector con backdoor key |
| `hf mf rdbl` | `-k A31667A8CEC1` | Leer bloque individual con backdoor key |

### 3.3 Dump y Recovery

| Comando | Parámetro | Descripción |
|---|---|---|
| `hf mf autopwn` | `-f mfc_default_keys` | Ataque automatico con diccionario de claves por defecto |
| `script run fm11rf08s_recovery` | - | Script Python para recuperar claves via backdoor en FM11RF08S |
| `script run fm11rf08_full` | - | Script Python para dump completo (FM11RF08 y FM11RF08S) |

### 3.4 Fudan Específicos

| Comando | Parámetro | Descripción |
|---|---|---|
| `hf fudan dump` | - | Dump usando el protocolo Fudan propietario |
| `hf fudan view` | - | Visualizar dump Fudan |
| `hf fudan readblk` | - | Lectura de bloque usando comandos Fudan propietarios |

> [!warning] Comandos hf fudan vs hf mf
> Los comandos `hf fudan` son para tarjetas Fudan "no-MIFARE" (los primeros 8 bloques son libremente legibles via 14A, pero tienen 8 bloques extra detras de autenticación propietaria). Para tarjetas Fudan que operan en modo MIFARE Classic (como FM11RF08), usar `hf mf`.

### 3.5 Sniffing

| Comando | Parámetro | Descripción |
|---|---|---|
| `hf 14a sniff` | - | Captura comunicación entre lector y tag |
| `trace load` | `-f [archivo.trace]` | Cargar archivo de traza |
| `trace list` | `-1 -t mf` | Listar traza como transacciones MIFARE |

### 3.6 Clonación y Escritura

| Comando | Parámetro | Descripción |
|---|---|---|
| `hf mf csetuid` | `--uid [UID hex]` | Establecer UID en magic tag Gen1a |
| `hf mf csetblk` | `--blk 0 -d [data hex]` | Escribir bloque 0 en magic tag Gen1a |
| `hf mf cload` | `-f [dump.bin]` | Cargar dump completo en magic tag |
| `hf mf restore` | `-f [dump.bin]` | Restaurar dump en tarjeta (usar en vez de cload para no-magic) |
| `hf mf sen` | - | Static Encrypted Nonces - dump completo con claves |

### 3.7 Lectura Raw (FM11RF005M)

Para chips FM11RF005M que fallan con comandos estandar:

```
hf 14a raw -k -b 7 -d 26 -> 05 00 (Wake up)
hf 14a raw -k -c -d 3000 -> 05 00 02 90 6e 9f (Read Blk 0: Mfg data)
hf 14a raw -k -c -d 3001 -> be f0 97 16 08 34 (Read Blk 1: Real UID)
hf 14a raw -k -c -d 3002 -> 21 00 00 00 e8 c5 (Read Blk 2: Story ID)
```

**Crosslinks**: [[MIFARE]] | [[Proxmark3]] | [[ISO 14443A]]

---

## 4. Backdoor Key (Clave Trasera)

La backdoor key universal de Fudan es:

```
A31667A8CEC1
```

> [!info] Procedencia
> Clave pública/backdoor documentada en investigación y tooling público (análisis del FM11RF08S por doegox, eprint 2024/1275; incluida en los scripts del cliente Proxmark3 `fm11rf08s_recovery.py`). No es un secreto privado de una instalación concreta.

> [!warning] Backdoor Key Universal
> Esta clave funciona en FM11RF08, FM11RF08S, FM1208-10, y FM1216-137. Permite leer todos los sectores sin necesidad de conocer las claves del usuario.

### 4.1 Detección de Backdoor

`hf mf info` detecta automaticamente la backdoor key y la muestra:

```
[+] Backdoor key..... A31667A8CEC1
[+] Block 0.......... AB AE FF 10 EA 28 04 00 90 53 B7 0C 00 00 00 00
```

### 4.2 Uso de la Backdoor para Dump

1. Detectar el chip: `hf mf info`
2. Si muestra "Backdoor key..... A31667A8CEC1", usar el script: `script run fm11rf08s_recovery`
3. O manualmente: leer cada sector con la backdoor key

### 4.3 Generaciones de FM11RF08

Según investigacion de la comunidad china (videos en Bilibili):

| Generación | Block 0 Validado (Fudan site) | PRNG | Backdoor | Ataques posibles |
|---|---|---|---|---|
| Gen 1 | No | - | - | Limitados |
| Gen 2 | No | - | - | Limitados |
| Hardened (011D/021D/031D) | Si | Weak | Si | Nested, backdoor |

> [!info] "Hardened" no es realmente duro
> doegox confirmó que los FM08 011D/021D/031D con block0 validado (lo que la comunidad china llama "hardened") aun tienen PRNG weak, permitiendo ataques nested. No requieren hardnested.

**Crosslinks**: [[MIFARE]] | [[Control de acceso fisico (PACS)]]

---

## 5. FM11RF08S - Static Encrypted Nonces

### 5.1 Descripción

El FM11RF08S es una variante del FM11RF08 que implementa **static encrypted nonces** (nonces encriptados estaticos). Esto previene los ataques tradicionales darkside y nested que funcionan en el FM11RF08 estandar.

### 5.2 Scripts de Recovery

#### fm11rf08s_recovery.py

Script dedicado para recuperar claves del FM11RF08S usando la backdoor key.

```
script run fm11rf08s_recovery
```

#### fm11rf08_full.py

Script unificado que maneja tanto FM11RF08 como FM11RF08S.

```
script run fm11rf08_full
```

> [!warning] Estado incompleto para FM11RF08 (sin S)
> La implementación para FM11RF08 (sin S) en `fm11rf08_full.py` NO esta completa. Hay FIXMEs pendientes en el codigo fuente. Ver: [proxmark3/client/pyscripts/fm11rf08_full.py](https://github.com/RfidResearchGroup/proxmark3/blob/master/client/pyscripts/fm11rf08_full.py)

### 5.3 Procedimiento de Ataque

1. Identificar: `hf mf info` -> verifica "Fudan FM11RF08" o "Fudan FM11RF08S"
2. Si tiene static encrypted nonces, usar: `hf mf sen` (nuevo comando integrado)
3. O usar script: `script run fm11rf08s_recovery`
4. El script usa la backdoor key para obtener nonces y recuperar todas las claves

### 5.4 hf mf sen (Static Encrypted Nonces)

Comando integrado que realiza dump completo con recovery de claves para tarjetas con static encrypted nonces:

```
hf mf sen
```

> [!tip] Experiencia reportada
> En un caso practico se reporto que `hf mf sen` funciono correctamente, dumpeando todo incluyendo las claves.

**Crosslinks**: [[MIFARE]]

---

## 6. FM11RF005M / FM11RF005SH - Chips de 512 bit

### 6.1 FM11RF005M

- Memoria: 512 bit (0.5K)
- Bloques de **4 bytes** (no 16 como MFC estandar)
- Usa comandos MIFARE Classic pero responde con bloques de 4 bytes
- Encontrado en: figuras De Agostini (audio Disney), fichas arcade

> [!warning] Problema de bloques de 4 bytes
> El FM11RF005M responde con **4 bytes + 2 CRC** a un comando Read estandar (0x30). Los emuladores MFC 1K (como Chameleon Ultra) responden con **16 bytes**, causando rechazo inmediato por parte del lector. Actualmente NO hay soporte completo para emular este chip.

### 6.2 Problemas de lectura

Lectura estandar falla con "HF tag uid bcc error" en muchos dispositivos. Solución:

1. Usar comandos raw via CLI
2. Mantener distancia de ~2cm entre el tag y la antena (demasiado cerca causa BCC errors)
3. Usar Proxmark3 (tiene mejor manejo que Chameleon Ultra)

### 6.3 FM11RF005SH

- SAK: 53
- Usa **Algoritmo Shanghai** (no Crypto-1 estandar)
- No soporta/necesita SELECT command
- Protocolo: REQA/REQALL -> CID (tratado como ATQA) -> SELECT (solo importa 93, respuesta = SAK) -> READ pagina 1 para UID
- **Extremadamente restringido**: No se vende a personas privadas, supuestamente parte de un "National Key Plan"

> [!warning] Restricción de venta
> Se ha reportado que el FM11RF005SH no se vende a particulares; solo estaria disponible para agencias estatales. **Estado:** observado en comunidad, pendiente de validar.

### 6.4 Flujo de comunicación FM11RF005SH

Según investigación del foro Proxmark (proxmark.io):

1. Reader envía REQA o REQALL
2. Tag responde con CID (invertido, tratado como ATQA)
3. Reader envía SELECT (93 70, 93 20, o solo 93 -- solo importa el byte 93)
4. Tag responde con SAK (en un caso observado: `0x0A`)
5. Reader lee pagina 1 para obtener UID

**Crosslinks**: [[MIFARE]] | [[ISO 14443A]] | [[Modding de hardware]]

---

## 7. FM1208 / FM1216-137 - CPU Cards (Dual Interface)

### 7.1 Descripción

Los chips FM1208 y FM1216-137 son tarjetas **dual-interface** (contact + contactless) que combinan:

- **Parte MFC 1K**: Compatible con MIFARE Classic 1K (acceso via ISO 14443A)
- **Parte CPU**: Microprocesador compatible con instrucciones 8051, ejecuta COS (Card Operating System)

> [!info] Distribución de memoria FM1216-137
> - 1K para la parte MIFARE Classic
> - 15K para la parte CPU (EEPROM)
> - Total: 16K EEPROM

### 7.2 FM1208-09

El modelo FM1208-09 es especial porque **NO tiene modo MIFARE Classic**:

- SAK: 20
- ATQA: 00 08
- ATS presente: `10 78 80 90 02 20 90 00 00 00 00 00 [UID]`
- Detectado como: MIFARE Plus EV1/S/X en SL3, MIFARE Plus SE 1K, o NTAG 4xx

```
[+] SAK: 20 [1]
[+] Possible types:
[+] MIFARE Plus EV1 2K/4K in SL3
[+] MIFARE Plus S 2K/4K in SL3
[+] MIFARE Plus X 2K/4K in SL3
[+] MIFARE Plus SE 1K
[+] NTAG 4xx
```

### 7.3 FM1208-10 y FM1216-137

Ambos tienen modo dual (MFC + CPU):

```
[+] SAK: 28 [1]
[+] Possible types:
[+] SmartMX with MIFARE Classic 1K
[+] FM1208-10 with MIFARE Classic 1K
```

### 7.4 FM1216-137 - National Secret

El FM1216-137 soporta el algoritmo **SM1** (National Secret / 国家秘密):

- Dual-interface CPU card
- Compatible con instrucciones 8051
- Coprocesador hardware DES
- 16K EEPROM
- Soporta PBOC2.0 (estandar bancario chino)
- Cumple ISO 14443A (contactless) e ISO 7816 (contact)
- SM1 es un algoritmo simétrico **secreto** (implementado solo en hardware, el algoritmo en sí no es público)

> [!warning] Algoritmo SM1
> SM1 (tambien conocido como SCB2) es un algoritmo simetrico cuya implementación es secreta. Solo disponible via hardware con SM1 integrado. Violación del principio de Kerckhoffs: "La seguridad no debe depender del secreto del algoritmo". Según un patent chino, podria estar derivado de Rijndael (AES), pero esta afirmación no está corroborada por otras fuentes.

**Crosslinks**: [[ISO 7816 - Smartcards]] | [[DESFire]] | [[ISO 14443A]]

---

## 8. FM1280-194 - Clones DESFire EV1

### 8.1 Descripción

El FM1280-194 se vende en Taobao como "DESFire EV1 4K" a mitad de precio. Tambien existe el FM1280-198 (presunto 8K).

### 8.2 Estado de Investigación

- TagInfo lo identifica como: **Unknown Manufacturer / Unknown IC**
- NO tiene funcionalidad DESFire real
- Solo permite cambiar el UID
- No tiene la crypto de DESFire
- Solo útil si el lector verifica exclusivamente el UID

> [!warning] No es un DESFire real
> Confirmado por el vendedor: solo el UID puede ser cambiado. No tiene funcionalidad DESFire. Estos clones solo funcionan con lectores que verifican UID sin autenticación crypto.

**Crosslinks**: [[DESFire]] | [[MIFARE]]

---

## 9. Fudan en Sistemas Reales

### 9.1 Máquinas Arcade

| Sistema | Chip | Notas |
|---|---|---|
| Andamiro (WWE Superstar Rumble) | FM11RF08 (variant) | No legible por Flipper Zero |
| Amusement Connect | MFC 1K Fudan-based | Detectado como MFC estandar |
| SpongeBob Pirates (arcade tokens) | FM11RF005U/005SH | Investigación en progreso en comunidad |
| Find a Coin | FM11RF005x | Pesca con coil extension para sniffing |

### 9.2 Hoteles

| Hotel                      | Chip        |
| -------------------------- | ----------- |
| Shangri-La                 | FM11RF08    |
| Pyongyang (hotel)          | FM11RF08    |
| Brisbane apartments/hotels | Fudan MFC   |
| Fairfield by Marriott      | Fudan-based |

### 9.3 Sistemas PACS

| Sistema | Uso | Notas |
|---|---|---|
| Grandes empresas tech chinas | Control de acceso | Solo autenticación por UID |
| Ascensores (Elevator PACS) | Control de acceso | - |

### 9.4 Productos de Consumo

| Producto | Chip | Notas |
|---|---|---|
| BambuLab filament tags | FM11RF08S | Dump exitoso con backdoor |
| De Agostini audio figures | FM11RF005M | Figuras Disney con audio |
| Etiquetas de precio electronicas | Fudan | Cambian color según oferta |

### 9.5 Café / Vending

Lector de café con FM11RF0390 - requiere extensión de coil para sniffing debido a la distancia entre la antena del Proxmark3 y el lector.

**Crosslinks**: [[Control de acceso fisico (PACS)]] | [[DRM en consumibles RFID]] | [[Control de acceso en ascensores]]

---

## 10. Scripts Python del Proxmark3

### 10.1 Tres Scripts y sus Diferencias

| Script | Propósito | Target |
|---|---|---|
| `fm11rf08_full.py` | Dump completo con visualización | FM11RF08 y FM11RF08S |
| `fm11rf08s_recovery.py` | Recovery de claves via backdoor | FM11RF08S (static encrypted nonces) |
| `mf_backdoor_dump.py` | Dump usando backdoor key genérica | Cualquier MFC con backdoor |

### 10.2 fm11rf08_full.py

Ubicación: `client/pyscripts/fm11rf08_full.py`

Funcionalidad:
- Dump completo de FM11RF08 y FM11RF08S
- Visualización formateada de datos de tarjeta
- Usa backdoor key para lectura

> [!warning] Error UnicodeEncodeError en macOS
> En macOS ARM64 (Homebrew), el script puede fallar con:
> ```
> UnicodeEncodeError: 'utf-8' codec can't encode character '\udce8' in position 67: surrogates not allowed
> ```
> Causa probable: manejo de color/emoji en la salida de consola del script. No es un problema de datos de la tarjeta.

### 10.3 fm11rf08s_recovery.py

Ubicación: `client/pyscripts/fm11rf08s_recovery.py`

Incluye backdoor keys para:
- FM11RF08S
- FM11RF08

```
Backdoor keys (lineas 38-41 del script):
- FM11RF08S: A31667A8CEC1
- FM11RF08: (misma key)
```

### 10.4 Error: "substring not found"

```
[usb] pm3 --> script run fm11rf08s_recovery
ValueError: substring not found
```

Causa: El script se rompió en algún momento debido a cambios en el formato de salida de Proxmark3. Fue corregido posteriormente.

**Crosslinks**: [[MIFARE]]

---

## 11. Clonación y Magic Tags

### 11.1 Tipos de Magic Tags para Fudan

| Tipo de Magic Tag | Compatible con Fudan | Notas |
|---|---|---|
| Gen 1a | Parcial | Block 0 write-protected en algunos Fudan |
| Gen 4 | Parcial | Error "Read 1152 bytes, expected 1024" con dumps de 17 sectores |
| CUID | Si (para MFC part) | Usar `hf mf restore` en vez de `cload` |

### 11.2 Procedimiento de Clonación

#### Para FM11RF08 / FM11RF08S:

1. **Dump original**: `hf mf sen` o `script run fm11rf08s_recovery`
2. **Preparar magic tag**: `hf mf csetuid --uid [UID]` (para Gen1a)
3. **Escribir block 0**: `hf mf csetblk --blk 0 -d [data hex]`
4. **Restaurar dump**: `hf mf restore -f [dump.bin]`

> [!warning] cload vs restore
> `cload` es para magic cards. Para tarjetas Fudan no-magic, usar `restore`. (doegox)

#### Para FM11RF08S (17 sectores):

Problema: Un dump de FM11RF08S tiene 1152 bytes (17 sectores). Magic tags Gen4 rechazan con "Read 1152 bytes, expected 1024".

Solución reportada:
- Copiar solo los primeros 15 sectores (1024 bytes) a una magic tag
- Los sectores extra (32 y 33) probablemente no son necesarios para la mayoria de aplicaciones

### 11.3 Problema: Escritura no persistente

Si `hf mf wrbl` o similares reportan "Done" pero la lectura posterior muestra los datos originales sin cambios:

> [!info] Posible causa
> Algunas tarjetas Fudan son de un solo uso (one-time programmable) o estan configuradas para revertir cambios. Se ha reportado este comportamiento en un caso practico: la tarjeta se marca como "usada" tras el primer scan y todas las claves vuelven a `FFFFFFFFFFFF`.

### 11.4 FM11RF08S-7B y cload

El modelo FM11RF08S-7B, vendido como regrabable, puede no aceptar `cload`. En ese caso:

1. Usar `hf mf restore` en vez de `cload`
2. Verificar que la tarjeta realmente soporta reescritura

**Crosslinks**: [[MIFARE]]

---

## 12. Algoritmo Shanghai y SM1

### 12.1 Algoritmo Shanghai

Usado en el FM11RF005SH:
- SAK 53 identifica el uso de Shanghai Algorithm
- No es Crypto-1 estandar
- Los primeros 8 bloques son libremente legibles via 14A
- 8 bloques adicionales requieren autenticación propietaria
- La autenticación usa un handshake completo de 64 bits -- solo se necesita uno para revertir la clave

### 12.2 SM1 (National Secret)

SM1 (tambien conocido como SCB2):
- Algoritmo simetrico secreto
- Solo implementado en hardware
- Longitud de clave: hasta 128 bits
- Rendimiento y seguridad comparable a AES
- Posiblemente derivado de Rijndael/AES (segun un patent chino, pero no corroborado)
- Usado en: tarjeta de identidad nacional china, FM1216-137

### 12.3 Familia SM

| Algoritmo | Tipo | Uso |
|---|---|---|
| SM1 / SCB2 | Simetrico (secreto) | Hardware only, national ID |
| SM2 | Asimetrico (pub/priv) | Similar a ECDSA |
| SM3 | Hash | Similar a SHA-256 |
| SM4 | Bloque simetrico | Similar a AES (reemplazo de SM1) |
| SM7 | ¿Pub/priv? | Referenciado en documentación UHF |
| SM9 | Identity-based crypto | Criptografía basada en identidad |

### 12.4 SM7

Algoritmo mencionado en documentación de lectores UHF. Poca información disponible. Podria ser similar a RSA (asimetrico). Referenciado en: [wiki.satinxenongery.com](https://wiki.satinxenongery.com/s/cc3d2030-881d-4380-8424-ba18e3c0c451)

> [!info] Recurso
> Sitio con implementaciones de algoritmos SM (excepto SM9): https://the-x.cn/

**Crosslinks**: [[RFID UHF]]

---

## 13. Fudan Ultralight

### 13.1 Descripción

Existe una variante Fudan del MIFARE Ultralight:

- UID termina en `0000` (patrón Fudan)
- Tiene password de protección para lectura/escritura
- AUTH byte define la página máxima de acceso libre
- Config bit decide si las páginas son write-protected o RW-protected

### 13.2 Obtención de Password

Si se obtiene un sniff que revela el password:
1. Remover el prefijo `0x`
2. Usar el password para dumpear la tarjeta

```
hf mfu dump -p [password_hex]
```

**Crosslinks**: [[MIFARE]]

---

## 14. Troubleshooting

### 14.1 Tabla de Problemas y Soluciones

| # | Problema | Solución |
|---|---|---|
| 1 | Sniffing devuelve traza vacía (len=0) | La distancia entre las bobinas del Proxmark3 y el lector es probablemente demasiado grande. Usar una extensión de coil (coil extension) para reducir la distancia. |
| 2 | Sniffing captura solo tag->reader, no reader->tag | Los coils no estan bien alineados. Ajustar posición y usar coil extension. Se necesitan mensajes alternantes (reader y tag) para un sniff util. |
| 3 | Traza capturada pero no hay pares nt-nr-ar | Para recuperar claves se necesitan o bien 2 pares nt-nr-ar, o un set nt-nr-ar-at. Mejorar la calidad del sniff. |
| 4 | `fm11rf08s_recovery` falla con "substring not found" | El script fue actualizado para corregir cambios en el formato de salida. Ejecutar `make install` despues de `git pull` -- el script instalado puede estar desactualizado. |
| 5 | `fm11rf08_full.py` falla con UnicodeEncodeError | Problema de codificación en macOS. Relacionado con manejo de color/emoji en el script, no con los datos de la tarjeta. |
| 6 | `hf mf isen --collect_fm11rf08s` da "Auth1 error" en FM11RF08 | El comando `isen` es solo para FM11RF08**S** (static encrypted nonces). Para FM11RF08 sin S, usar `hf mf autopwn -f mfc_default_keys` o la backdoor key directamente. |
| 7 | `cload` falla en FM11RF08S-7B | `cload` es solo para magic cards. En Fudan, usar `hf mf restore`. |
| 8 | Gen4 magic tag rechaza dump de 17 sectores (1152 bytes) | Error "Read 1152 bytes, expected 1024". Copiar solo los primeros 15 sectores (1024 bytes). Los sectores extra (32, 33) no son necesarios para la mayoria de aplicaciones. |
| 9 | Escritura reporta "Done" pero datos no cambian | Tarjeta puede ser de un solo uso o estar configurada para revertir. Verificar si la tarjeta es realmente regrabable. |
| 10 | BCC error al leer FM11RF005M | Mantener ~2cm de distancia entre tag y antena. Demasiado cerca causa errores. Usar comandos raw en vez de lectura estandar. |
| 11 | Chameleon Ultra no puede leer FM11RF005M | El CU tiene limitaciones con este chip. No puede sniffar ni deshabilitar verificación BCC. Usar Proxmark3. |
| 12 | Emulación de FM11RF005M falla en CU | El chip responde con bloques de 4 bytes, pero emuladores MFC responden con 16 bytes. No hay soporte actualmente en CU para esto. |
| 13 | `hf mf autopwn` falla en FM11RF08 con static nonces | Usar `hf mf sen` o `script run fm11rf08s_recovery` en vez de autopwn. |
| 14 | Flipper Zero no puede leer Andamiro Fudan arcade cards | Estos chips usan protocolo propietario. Se necesita Proxmark3 con comandos Fudan especificos. |
| 15 | "Unknown card with backdoor" en `hf mf info` | Chip Fudan no identificado en la version actual. Actualizar firmware Proxmark3 a la ultima version. doegox agrego deteccion para FM1216-137. |
| 16 | `hf fudan dump` no reconoce FM1216-137 | La herramienta Fudan no tiene soporte para todos los modelos. El FM1216-137 puede ser accesible via `hf mf` usando la backdoor key. |
| 17 | Tarjeta se marca como "usada" tras primer scan | Algunas tarjetas Fudan son de un solo uso. Tras el primer uso, todas las claves vuelven a `FFFFFFFFFFFF` y los datos se borran. |
| 18 | Problema: script instalado desactualizado | Despues de `git pull`, ejecutar `make install` para actualizar los scripts Python instalados. El path del script (`/usr/local/bin/...`) apunta a la version instalada, no a la del repo. |

### 14.2 Calidad de Sniffing

> [!tip] Consejos para buen sniffing
> - Esperar mensajes alternantes: reader -> tag, tag -> reader
> - Si solo se ve un lado (tag o reader), el sniff es incompleto y puede tener errores
> - Usar coil extension para mejorar acoplamiento
> - Ajustar la frecuencia de la extension al correcto (13.56 MHz)

### 14.3 Flujo de Recuperación de Claves

Para tarjetas Fudan MFC:

```
1. hf mf info -> Identificar chip y verificar backdoor
2. Si tiene backdoor key:
 a. hf mf sen -> Dump completo con recovery (recomendado)
 b. O: script run fm11rf08s_recovery -> Recovery via script
3. Si no tiene backdoor:
 a. hf mf autopwn -f mfc_default_keys -> Intentar diccionario
 b. hf mf nested -> Ataque nested (si PRNG weak)
 c. hf mf hardnested -> Ataque hardnested (si PRNG hard)
```

**Crosslinks**: [[MIFARE]] | [[Proxmark3]]

---

## 15. Referencias y Recursos

### 15.1 Foro y Documentación

| Recurso | URL | Descripción |
|---|---|---|
| Foro Proxmark (FM11RF005SH) | http://proxmark.nl/forum/viewtopic.php?id=8738 | Discusión original sobre FM11RF005SH y Shanghai Algorithm |
| Foro Proxmark (FM11RF005) | https://www.proxmark.io/www.proxmark.org/forum/viewtopic.php?id=5661 | Protocolo FM11RF005SH: REQA -> CID/ATQA -> SELECT -> SAK -> READ UID |
| Fudan Block0 Validator | http://rfid.fm-uivs.com:19004/m1/ | Valida si un block 0 es genuino Fudan |
| Fudan SM1 Article | https://www.fmsh.com/f4debf45-f44a-a17d-dcad-8e82db4cc6f4/35be52b0-d354-c63f-ba82-abf7621424b7.shtml | Artículo sobre FM11RF005 y National Key Plan |
| Magic Cards Notes | https://github.com/RfidResearchGroup/proxmark3/blob/master/doc/magic_cards_notes.md | Documentación oficial de magic tags |
| fm11rf08_full.py | https://github.com/RfidResearchGroup/proxmark3/blob/master/client/pyscripts/fm11rf08_full.py | Script dump completo |
| fm11rf08s_recovery.py | https://github.com/RfidResearchGroup/proxmark3/blob/master/client/pyscripts/fm11rf08s_recovery.py | Script recovery FM11RF08S |
| SM1 Patent (CN) | https://patentimages.storage.googleapis.com/b0/ba/b2/1bc1117a7f8c57/CN115643019A.pdf | Patent chino sobre SM1 |

### 15.2 Videos

| Recurso | Descripción |
|---|---|
| Bilibili - Fudan backdoor analysis | Video con tabla de ataques posibles por generación de FM11RF08 |
| Bilibili - FM08 Gen1/Gen2 scan | Demostración de escaneo con APK Fudan |

### 15.3 Datasheets y Tiendas

| Recurso | URL | Descripción |
|---|---|---|
| ACOS3 (Synchrotech) | https://www.synchrotech.com/product-sc/smart-card-microprocessor-acos3-series.html | Alternativa CPU card |
| ACOS3 (SmartCardFocus) | https://www.smartcardfocus.com/shop/ilp/id~731/acos3-8-contactless/p/index.shtml | Alternativa CPU card |
| ACOS3 (ACS Store) | https://store.acs.com.hk/products/306/acos3-microprocessor-card-contact/smart-card-category/ | Alternativa CPU card |



**Crosslinks**: [[MIFARE]] | [[DESFire]] | [[iCLASS]] | [[Hitag family]] | [[Control de acceso fisico (PACS)]] | [[ISO 14443A]] | [[ISO 14443B]] | [[ISO 15693]] | [[T55xx - T5577]] | [[Tags LF de 125 kHz]] | [[82xx family]] | [[EM4170]] | [[EM4305 - EM4469]] | [[ePassport]] | [[FeliCa]] | [[LEGIC Prime]] | [[LEGIC Advant]] | [[SEOS]] | [[CryptoRF]] | [[CIPURSE]] | [[RFID UHF]] | [[Banda magnetica (magstripe)]] | [[Modding de hardware]] | [[Codigos de barras y Digimarc]] | [[Depotting y teardown de hardware]] | [[DRM en consumibles RFID]] | [[ISO 7816 - Smartcards]] | [[Tags FDX-B de 134 kHz]] | [[Tags en frecuencias poco comunes]] | [[Control de acceso en ascensores]]
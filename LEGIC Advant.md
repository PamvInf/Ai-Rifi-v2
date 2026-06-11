---
title: "LEGIC Advant"
aliases:
 - "LEGIC Advant"
 - "Legic Advant"
 - "Advant"
 - "LEGIC Advant card"
 - "LEGIC Advant chip"
 - "ATC4096"
 - "CTC4096-MM410"
 - "ATC4096-MP312"
 - "SM4500"
tags:
 - LEGIC
 - advant
 - HF
 - RFID
 - Proxmark3
date: 2026-06-08
---

# LEGIC Advant

> [!warning] Uso responsable
> Esta nota documenta investigación de seguridad, análisis técnico y modelos de amenaza sobre sistemas RFID/NFC/PACS. Úsala solo en laboratorio, hardware propio o entornos con autorización explícita. No debe aplicarse sobre sistemas ajenos, activos o en producción.

- [[#Crosslinks]]

---

## Overview y Contexto General

LEGIC Advant es una familia de chips/cards RFID de alta frecuencia (HF) fabricados por LEGIC (compañia suiza-alemana). A diferencia de [[LEGIC Prime]] (cuyo cifrado fue roto en 26C3), LEGIC Advant representa una generacion mas moderna con multiples variantes que usan diferentes bases tecnologicas.

> [!warning] Poca documentacion publica
> No existe un documento de protocolo LEGIC Advant publicamente disponible. Esto ha dificultado enormemente la implementacion de soporte en herramientas como Proxmark3. La mayoria del conocimiento se ha construido de forma colaborativa y experimental.

**Puntos clave:**

- LEGIC Advant **no es un unico tipo de tarjeta**: existen variantes basadas en [[DESFire]] (EV1/EV2), variantes con ISO 7816-4 nativo, e incluso variantes [[ISO 15693]].
- El chip **ATC4096-MP312** es la variante basada en DESFire EV2.
- El chip **CTC4096-MM410** es el combo card ([[LEGIC Prime]] + LEGIC Advant), disenado como ruta de migracion.
- El chip **SM4500** es una variante sin certificacion CC, potencialmente vulnerable a side-channel attacks.
- LEGIC Advant esta basado en **ISO 7816-4** (APDUs), NO en el protocolo propietario de LEGIC Prime.

> [!tip] Contexto geografico
> Las tarjetas LEGIC Advant son predominantemente usadas en Alemania y Suiza para sistemas de control de acceso (PACS). Son consideradas relativamente raras fuera de esa region.

---

## Variantes de LEGIC Advant

Existen multiples variantes de chips LEGIC Advant, cada una con diferentes caracteristicas:

| Chip | Base Tecnologica | Frecuencia | Notas |
|------|-----------------|------------|-------|
| ATC4096-MP312 | DESFire EV2 | HF (13.56 MHz) | Identificada en la comunidad como la variante DESFire EV2 |
| CTC4096-MM410 | LEGIC Prime + Advant (combo) | HF (13.56 MHz) | Ruta de migracion de Prime a Advant |
| Variante DESFire EV1 4K | DESFire EV1 | HF (13.56 MHz) | Confirmada experimentalmente (muestra fisica reportada) |
| Variante ISO 15693 | ISO 15693 | HF (13.56 MHz) | Documentada en la comunidad |
| Variante JavaCard (SmartMX) | JavaCard con applet LEGIC | HF (13.56 MHz) | Variante con la que se ha trabajado experimentalmente |
| SM4500 | LEGIC OS (encryptado) | HF (13.56 MHz) | Sin certificacion CC, bajo analisis de side-channel |

> [!info] Fuente de informacion sobre variantes
> La pagina oficial de LEGIC lista las variantes: [legic.com/products/smartcards/legic-smartcard-ics](https://www.legic.com/products/smartcards/legic-card-ics)

### Diagrama de Variantes segun LEGIC

Segun la documentacion de variantes de LEGIC revisada en la comunidad, la tabla incluye:

1. Variante con **DESFire + LEGIC Advant** (doble tecnologia en un chip)
2. Variante con **LEGIC Prime + LEGIC Advant** (combo card para migracion)
3. Variante **LEGIC Advant nativo** (solo Advant)

El **CTC4096-MM410** seria el mas comun para empresas que usaban LEGIC Prime y necesitan migrar a algo mas seguro ("not yet broken").

---

## Deteccion e Identificacion con Proxmark3

### Identificacion como DESFire

Cuando se presenta un tag LEGIC Advant basado en DESFire al Proxmark3, el comando `hf mfdes enum` puede fallar inicialmente:

```
[usb] pm3 --> hf mfdes enum
[!!] 🚨 Can't get list of applications on tag
```

> [!warning] Error de enumeracion
> `hf mfdes enum` falla con "Can't get list of applications on tag" en tarjetas LEGIC Advant basadas en DESFire. Esto se debe a que la estructura de aplicaciones puede no seguir el estandar DESFire puro.

### Uso de bruteaid

Para descubrir AIDs (Application IDs) en tags LEGIC Advant donde `hf mfdes enum` falla, se puede usar la herramienta `bruteaid` (fuerza bruta de AIDs):

```
[usb] pm3 --> hf mfdes select -a 000357
[+] Successfully selected aid.
```

> [!tip] bruteaid como alternativa
> Cuando la enumeracion estandar falla, `bruteaid` permite descubrir AIDs ocultos. Una vez encontrado un AID valido (ej: `000357`), se puede seleccionar con `hf mfdes select -a <AID>`. Sin embargo, despues de seleccionar el AID, no hay comandos integrados para listar archivos dentro del AID.

### Consultando informacion del tag

```
[usb] pm3 --> hf mfdes info
```

```
[usb] pm3 --> hf mfdes lsapp --no-auth
[=] It may take up to 15 seconds. Processing...
[!!] Desfire GetAIDList command error. Result: -20
[+] ------------------------------------ PICC level -------------------------------------
[+] # applications....... 0
```

> [!warning] Result: -20 en lsapp
> El error `Result: -20` en `hf mfdes lsapp --no-auth` indica que el tag no permite listar aplicaciones sin autenticacion. Esto es consistente con LEGIC Advant, donde las credenciales estan protegidas.

---

## Comandos Proxmark3 para LEGIC Advant

### Comandos principales

| Comando | Parametro | Descripcion |
|---------|-----------|-------------|
| `hf mfdes enum` | - | Enumera aplicaciones en tag DESFire. Falla en LEGIC Advant por estructura no estandar. |
| `hf mfdes info` | - | Muestra informacion general del tag DESFire/LEGIC Advant. |
| `hf mfdes select` | `-a <AID>` | Selecciona un Application ID especifico. Ejemplo: `hf mfdes select -a 000357`. |
| `hf mfdes lsapp` | `--no-auth` | Lista aplicaciones sin autenticacion. Puede retornar error -20 en LEGIC Advant. |
| `hf 14a sniff` | - | Captura (sniff) comunicacion ISO 14443A entre reader y tag. |
| `hf 14a trace` | - | Analiza traza capturada de comunicacion 14A. |
| `hf legic` | (varios) | Comandos LEGIC generales (mas orientados a [[LEGIC Prime]]). |
| `hf legic crc` | - | Calcula CRC LEGIC (CRC-16 con polinomio roto de LEGIC). |

### Flujo de trabajo recomendado

```
# Paso 1: Identificar el tag
hf search

# Paso 2: Si se detecta como DESFire, intentar enumerar
hf mfdes enum

# Paso 3: Si enum falla, usar bruteaid para encontrar AIDs
# (herramienta externa o script)

# Paso 4: Seleccionar el AID encontrado
hf mfdes select -a <AID_encontrado>

# Paso 5: Analizar estructura interna (experimental)
# No hay comandos integrados actualmente para esto

# Alternativa: Sniffear la comunicacion reader-tag
hf 14a sniff
hf 14a trace
```

> [!info] Limitacion actual de Proxmark3
> Se ha documentado que Proxmark3 no dispone de comandos integrados para listar todos los archivos potenciales dentro de un AID seleccionado. El soporte para LEGIC Advant en Proxmark3 es limitado y se esta desarrollando incrementalmente.

---

## Investigacion sobre LEGIC Advant


---

## Protocolo y Estructura

### Base ISO 7816-4

Se ha documentado que LEGIC Advant parece estar basado en ISO 7816-4, por lo que no tiene nada que ver con el protocolo propietario de LEGIC Prime.

La aproximacion recomendada para investigar Advant es:

1. **Mapear AIDs y archivos** (`mapping aid and files`)
2. **Mapear keys** (`And keys`)
3. **Implementar APDUs** (`And implement apdus`)

> [!tip] Punto de partida para investigacion
> El flujo de trabajo recomendado en la comunidad es empezar por mapear AIDs y archivos, despues las keys, e implementar los APDUs; a partir de ahi se estaria en buena posicion para analizar Advant.

### Comandos no-ISO

Se ha observado que LEGIC usa comandos que **no son ISO estandar** ademas de los comandos ISO 7816-4. Esto complica la ingenieria inversa.

### Diferencia con LEGIC Prime

| Aspecto | [[LEGIC Prime]] | LEGIC Advant |
|---------|----------------|--------------|
| Protocolo base | Propietario LEGIC | ISO 7816-4 (APDUs) |
| Cifrado | Obsoleto (roto en 26C3) | Moderno (no roto publicamente) |
| Comandos | Propietarios | APDUs estandar + comandos custom |
| Soporte Proxmark3 | Extenso | Limitado / en desarrollo |
| CRC | CRC_LEGIC (polinomio roto) | Depende de la variante |

---

## LEGIC Advant basado en DESFire

### Confirmacion

En un caso practico se reporto una LEGIC Advant detectada como **MIFARE DESFire EV1 4K**. Esto genero debate sobre si LEGIC Advant es realmente un "DESFire con estructura especifica" o algo completamente diferente.

### Conclusion

LEGIC Advant **puede ser** basado en DESFire (algunas variantes) pero **no es solo eso**. Existen variantes que NO son DESFire. La confusion viene de que:

1. Algunas variantes (ATC4096-MP312) son genuinamente DESFire EV2
2. Otras variantes usan ISO 7816-4 nativo con estructura propia
3. El Proxmark3 puede detectar incorrectamente una variante nativa como DESFire (false positive)

> [!warning] Posible false positive
> En discusiones de comunidad se cuestiono si la deteccion como DESFire fue un false positive del Proxmark3. La respuesta apunta a que algunas variantes si son DESFire-based y otras pueden ser diferentes, indicando que realmente coexisten ambos casos.

### Caso de comunidad: LEGIC Advant reutilizado como tag DESFire

**Contexto:** En discusiones técnicas de comunidad se observó un intento de reutilizar chips LEGIC Advant (procedentes de un sistema de control de acceso comercial de gama media) como tags DESFire para un nuevo sistema de control de acceso.

**Observaciones:** La tarjeta se comporta como DESFire pero con poco espacio libre disponible. Al verificar con `hf mfdes lsapp --no-auth` se obtiene error -20 (no se pueden listar aplicaciones sin auth).

**Hipotesis:** Los AIDs propios de LEGIC Advant ocupan la mayor parte de la memoria, dejando poco espacio reutilizable.

**Implicaciones practicas:** Las credenciales LEGIC estan protegidas y no son libremente accesibles; conviene verificar el espacio libre antes de intentar reutilizar estos chips.

**Estado:** observado en comunidad / pendiente de validar.

---

## Combo Cards - Prime + Advant

Se ha documentado la existencia de **combo cards** que combinan:

1. **LEGIC Prime + LEGIC Advant** - para migracion desde Prime
2. **DESFire + LEGIC Advant** - para migracion desde DESFire

El chip **CTC4096-MM410** (Prime + Advant) es el mas comun para empresas que necesitan migrar desde el ya-roteado LEGIC Prime a algo mas seguro.

> [!info] Ruta de migracion LEGIC
> Las combo cards existen como estrategia de migracion: el reader puede leer tanto la porcion Prime (para compatibilidad con infraestructura vieja) como la porcion Advant (para la nueva).

Referencia: [LEGIC Smartcard ICs](https://www.legic.com/products/smartcards/legic-smartcard-ics)

---

## LEGIC Cash y CRC

### El problema del CRC en LEGIC Cash

En un caso practico se reporto una tarjeta de tunel de lavado basada en LEGIC, en la que se identificaron:

- **Sector 0**: numero de tarjeta
- **Sector 1**: balance + shadow balance

Al intentar analizar los segmentos LEGIC Cash con el script Lua `hf_legic.lua`, este falla porque los CRCs no coinciden. El script usa CRC-16/CCITT estandar, pero LEGIC usa un CRC diferente.

### Solucion: CRC_LEGIC

La solucion documentada es:

> El CRC usado es **CRC_LEGIC** (definido en `common/crc16.c` del firmware Proxmark3, linea 55). Se usa el MRC repetido para crear un valor de 16 bits como valor de inicializacion. Un modulo Python generico no implementa correctamente el polinomio roto de LEGIC.

```
// CRC_LEGIC - polinomio roto de LEGIC
// Fuente: proxmark3/common/crc16.c
// Usar el MRC repetido como init value de 16 bits
```

> [!tip] CRC_LEGIC
> Para trabajar con segmentos LEGIC Cash (y probablemente otros segmentos LEGIC), usar CRC_LEGIC (no CRC-16/CCITT). La implementacion de referencia esta en el codigo fuente de Proxmark3: `common/crc16.c` linea 55.
> Referencia directa: [crc16.c en GitHub](https://github.com/RfidResearchGroup/proxmark3/blob/master/common/crc16.c#L55)

### Script relevante

```
hf_legic.lua
```

Script Lua de Proxmark3 para analisis de segmentos LEGIC. Falla al identificar segmentos LEGIC Cash cuando el CRC no es CRC-CCITT estandar.

---

## Side Channel Attacks - SM4500

### Caso practico: analisis side-channel del chip SM4500

**Contexto:** Se ha documentado una investigacion en curso que parte de una version **encryptada de LEGIC OS** y revierte el protocolo de actualizacion de firmware para probar si el chip **SM4500** filtra informacion de claves.

**Observaciones:** Los canales laterales evaluados son:

- **Current draw** (consumo de corriente)
- **EM emissions** (emisiones electromagneticas)
- Analisis mediante **TVLA** (Test Vector Leakage Assessment)

Sobre el SM4500:

- El SM4500 **no tiene certificacion CC** (Common Criteria) ni ninguna otra certificacion.
- Se busca obtener el codigo de LEGIC OS para verificar si se cambio algo respecto a MTSC desde la charla de 26C3 sobre LEGIC Prime.

**Hipotesis:** Al carecer de certificacion CC, se asume que el SM4500 es vulnerable a leakage por canales laterales.

**Implicaciones practicas:** Si se confirma el leakage, se podrian extraer claves directamente del silicio. El enfoque correcto para LEGIC Advant sigue siendo mapear AIDs, archivos y keys e implementar APDUs, dado que Advant es fundamentalmente diferente a LEGIC Prime (basado en ISO 7816-4).

**Estado:** hipotesis tecnica / investigacion en curso, pendiente de validar.

> [!warning] Uso responsable
> El analisis de canales laterales descrito es una linea de investigacion sobre silicio propio o muestras adquiridas legitimamente, con fines defensivos (evaluar si un chip sin certificacion CC resiste leakage). No constituye un procedimiento para extraer claves de credenciales ajenas, y aplicarlo a soportes de terceros sin autorizacion es ilegal.

> [!warning] MTSC y LEGIC Prime
> La charla de 26C3 revelo vulnerabilidades en LEGIC Prime relacionadas con MTSC. Queda abierta la duda de si LEGIC cambio algo en Advant respecto a esto, aunque Advant es completamente diferente (basado en ISO 7816-4).

---

## Relay Attacks

### Caso practico: intento de relay sobre LEGIC Advant

**Contexto:** Se ha documentado un intento de relay con LEGIC Advant usando:

- `libnfc nfs-relay-picc` - **falla** tras la deteccion de colision inicial.
- Alternativa: `hf 14a sniff` + `hf 14a trace` en Proxmark3 para capturar comunicacion reader-tag.

**Observaciones:** Un relay ciego (sin modificar datos) deberia funcionar en teoria, pero en la practica existen restricciones de timing que la respuesta no debe exceder, tanto a nivel de protocolo (ISO 14443A) como a nivel de tarjeta (comandos custom LEGIC).

> [!warning] Timing en relay
> Incluso un relay ciego (sin modificar datos) puede fallar por restricciones de timing tanto a nivel de protocolo (ISO 14443A) como a nivel de tarjeta (comandos custom LEGIC).

**Hipotesis / enfoque alternativo:** Se plantea un relay a nivel de bits:

1. Capturar traces con Proxmark3 (`hf 14a sniff`).
2. Disectar comandos para identificar donde LEGIC sale del estandar ISO 14443A.
3. Determinar si se puede hacer relay a nivel de bits (demodulacion -> reencoded).

**Estado:** observado en comunidad / pendiente de validar.

> [!info] Sin documentacion de protocolo
> No se conoce ningun documento publico del protocolo LEGIC Advant, lo cual es problematico: es dificil crear soporte para protocolos desconocidos.

---

## Troubleshooting

| Problema | Solucion |
|----------|----------|
| `hf mfdes enum` retorna "Can't get list of applications on tag" | Usar `bruteaid` para descubrir AIDs por fuerza bruta. Luego seleccionar con `hf mfdes select -a <AID>`. |
| `hf mfdes lsapp --no-auth` retorna error -20 | El tag requiere autenticacion para listar aplicaciones. No se pueden listar AIDs sin autenticacion. |
| `hf_legic.lua` no identifica segmento LEGIC Cash (CRC no coincide) | El CRC usado es CRC_LEGIC (no CRC-CCITT). Usar la implementacion de `common/crc16.c` (linea 55) del Proxmark3. Usar el MRC repetido como init value de 16 bits. |
| `libnfc nfs-relay-picc` falla tras collision detection | El relay a nivel de protocolo falla. Alternativa: capturar traces con `hf 14a sniff` y analizar offline. Considerar restricciones de timing. |
| CRC no encontrado con `reveng` | El CRC de LEGIC usa un polinomio "roto" que `reveng` puede no detectar automaticamente. Usar CRC_LEGIC directamente. |
| Modulo Python no calcula CRC LEGIC correctamente | Cambiar a una libreria que soporte polinomio roto de LEGIC. Usar el MRC repetido como init value de 16 bits. Referencia: `crc16.c` del Proxmark3. |
| No hay comandos integrados para explorar archivos dentro de un AID | Limitacion actual de Proxmark3. Se necesita desarrollo incremental ("poco a poco, paso a paso"). |
| LEGIC Advant detectado como DESFire (posible false positive) | Verificar con `hf mfdes info` y `hf search`. Algunas variantes son genuinamente DESFire-based (ATC4096-MP312 = DESFire EV2), otras no. |
| Tag no permite usar como DESFire para nuevo sistema | Se ha reportado poco espacio libre disponible: los AIDs de LEGIC ocupan la mayor parte de la memoria. Verificar espacio libre antes de migrar. |

---



---

## Crosslinks

Temas relacionados en el vault:

- [[DESFire]] - Base tecnologica de variantes LEGIC Advant (EV1/EV2)
- [[MIFARE]] - Familia MIFARE relacionada
- [[iCLASS]] - Alternativa de PACS de alta frecuencia
- [[Hitag family]] - Familia de chips relacionada
- [[Control de acceso fisico (PACS)]] - Contexto de uso principal (control de acceso)
- [[ISO 14443A]] - Standard de capa fisica para la mayoria de variantes Advant
- [[ISO 14443B]] - Alternativa de capa fisica
- [[ISO 15693]] - Variante LEGIC Advant con este standard (un investigador)
- [[T55xx - T5577]] - Tags LF relacionados
- [[Tags LF de 125 kHz]] - Tags de baja frecuencia
- [[82xx family]] - Familia de chips relacionada
- [[EM4170]] - Chip LF relacionado
- [[EM4305 - EM4469]] - Chips LF relacionados
- [[ePassport]] - Otro uso de ISO 7816-4
- [[FeliCa]] - Otro standard HF
- [[LEGIC Prime]] - Predecesor de Advant, cifrado roto en 26C3, presente en combo cards
- [[SEOS]] - Alternativa de PACS segura
- [[CryptoRF]] - Otro sistema de cifrado RF
- [[CIPURSE]] - Standard de transporte relacionado
- [[RFID UHF]] - Otra banda de frecuencia RFID
- [[Banda magnetica (magstripe)]] - Otra tecnologia de credenciales
- [[Modding de hardware]] - Modificaciones de hardware relevantes para side-channel
- [[Codigos de barras y Digimarc]] - Otra tecnologia de identificacion
- [[Depotting y teardown de hardware]] - Tecnicas de teardown relevantes para analisis de chips LEGIC
- [[DRM en consumibles RFID]] - DRM en RFID
- [[ISO 7816 - Smartcards]] - Base protocolar de LEGIC Advant (APDUs)
- [[Tags FDX-B de 134 kHz]] - Tags de frecuencia no estandar
- [[Tags en frecuencias poco comunes]] - Frecuencias no estandar
- [[Control de acceso en ascensores]] - Uso comun de LEGIC en ascensores

---

> [!note] Enfoque de investigacion
> El consenso de la comunidad es avanzar de forma incremental: poco a poco se llegara a comprender tambien LEGIC Advant.

> [!note] Metodologia recomendada
> El punto de partida es mapear AIDs y archivos, despues las keys, e implementar los APDUs; a partir de ahi se estaria en buena posicion para analizar Advant.
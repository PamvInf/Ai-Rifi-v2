---
title: "LEGIC Prime - \x00PM3IC\x00"
aliases:
 - "Legic Prime"
 - "LEGIC Prime MIM"
 - "Legic Prime RFID"
 - "hf legic"
tags:
 - LEGIC
 - prime
 - HF
 - RFID
 - Proxmark3
date: 2026-06-08
---

# LEGIC Prime - Proxmark3

> [!warning] Uso responsable
> Esta nota documenta investigación de seguridad, análisis técnico y modelos de amenaza sobre sistemas RFID/NFC/PACS. Úsala solo en laboratorio, hardware propio o entornos con autorización explícita. No debe aplicarse sobre sistemas ajenos, activos o en producción.

---

## Tabla de Contenidos

- [[#1. Introduccion a LEGIC Prime]]
- [[#2. Tipos de Tarjetas LEGIC Prime (MIM)]]
- [[#3. Comandos Proxmark3 para LEGIC Prime]]
 - [[#3.1 Lectura e Informacion]]
 - [[#3.2 Dump y Restore]]
 - [[#3.3 Escritura]]
 - [[#3.4 Emulacion]]
 - [[#3.5 Simulacion]]
 - [[#3.6 Calculo de CRC]]
 - [[#3.7 Scripts Lua]]
- [[#4. Estructura de Datos LEGIC Prime]]
 - [[#4.1 System Area (CDF)]]
 - [[#4.2 User Area (ADF)]]
 - [[#4.3 Segmentos]]
 - [[#4.4 Obfuscacion XOR]]
- [[#5. Analisis de clonabilidad de Tarjetas LEGIC Prime]]
 - [[#5.1 Flujo Basico de Clonabilidad]]
 - [[#5.2 Analisis de debilidad sistemas que validan MCC + CRC de grupo]]
 - [[#5.3 Recalculo de CRCs para Clonabilidad]]
 - [[#5.4 CRC de grupo oculto (concepto)]]
- [[#6. LEGIC Cash Segment]]
 - [[#6.1 Estructura del Segmento Cash]]
 - [[#6.2 CRC-16 Legic para Cash]]
- [[#7. Emulacion y Simulacion]]
 - [[#7.1 Simulacion desde Cliente]]
 - [[#7.2 Modo Standalone HF_LEGIC]]
 - [[#7.3 Modo Standalone HF_LEGICSIM]]
- [[#8. Master Tokens (IAM, GAM, SAM)]]
- [[#9. Seguridad y Debilidades de LEGIC Prime]]
- [[#10. LEGIC Prime EOL (End of Life)]]
- [[#11. Hardware y Dispositivos Compatibles]]
 - [[#11.1 Proxmark3]]
 - [[#11.2 Chameleon]]
 - [[#11.3 Flipper Zero]]
 - [[#11.4 Lectores Comerciales]]
- [[#12. Lugares donde Comprar Tarjetas LEGIC Prime]]
- [[#13. Clases de Despliegue Observadas (genericas)]]
- [[#14. Troubleshooting]]
- [[#15. Referencias y Recursos]]


---

## 1. Introduccion a LEGIC Prime

LEGIC Prime es una tecnologia RFID de alta frecuencia (HF) desarrollada por LEGIC Identsystems Ltd (Suiza), posteriormente integrada en DormaKaba. Opera en la banda de 13.56 MHz y se basa en un protocolo propietario derivado de ISO/IEC 15693 (nunca finalizado como sub-estandar).

> [!info] Hecho clave
> LEGIC Prime **no cifra** los datos almacenados, sino que los **ofusca mediante XOR** con un byte derivado del UID (MCC). Esto significa que el dump se puede deobfuscarse facilmente.

LEGIC Prime ha sido declarado **End of Life (EOL) con fecha 31.12.2024** por LEGIC/DormaKaba, aunque sistemas legacy siguen operativos en toda Europa (especialmente Alemania, Suiza, Austria, Luxemburgo).

> [!warning] Advertencia legal
> Este documento es para fines educativos y de auditoria de seguridad autorizada. La clonacion no autorizada de tarjetas de acceso es ilegal en la mayoria de jurisdicciones.

---

## 2. Tipos de Tarjetas LEGIC Prime (MIM)

LEGIC Prime se presenta en tres variantes de tamano de memoria (MIM = Memory Identification Module):

| Tipo | Tamano | Bytes | Uso tipico |
|------|--------|-------|------------|
| **MIM22** | 22 bytes | Minimo | Master tokens privilegiados (GAM, IAM, SAM). Muy raros de encontrar. |
| **MIM256** | 256 bytes | Medio | Tarjetas de acceso, parking, credit tags |
| **MIM1024** | 1024 bytes (1002 utiles) | Maximo | Tarjetas de acceso complejas, multi-segmento, vending |

> [!tip] Identificacion del tipo de tarjeta
> Usa `hf legic info` para ver el tipo de tarjeta. El campo **DCF** (bytes 5-6) indica el tipo de token:
> - `60 EA` = Token tipo IM (normal user card)
> - `FF FF` = Token tipo NM (New Media / blank card)
> - Otros valores pueden indicar master tokens.

---

## 3. Comandos Proxmark3 para LEGIC Prime

### 3.1 Lectura e Informacion

| Comando | Parametro | Descripcion |
|---------|-----------|-------------|
| `hf legic info` | - | Muestra informacion completa de la tarjeta: tipo MIM, UID (MCD+MSN), MCC, DCF, segmentos, CRCs |
| `hf legic rdbl` | `-o <offset>` | Lee un bloque de bytes desde un offset dado |
| `hf legic rdbl` | `-o <offset> -l <len> --iv <iv>` | Lee `<len>` bytes desde offset `<offset>` con valor IV especificado |
| `hf legic reader` | - | Lee la tarjeta y muestra informacion basica |
| `hf search` | - | Detecta automaticamente el tipo de tarjeta (puede mostrar "Valid LEGIC Prime tag found") |

> [!tip] Lectura de raw bytes
> Para leer raw bytes completos y analizar manualmente:
> ```
> hf legic rdbl -o 0 -l 256 --iv 55
> ```
> Esto es util para analizar la estructura de datos cuando `hf legic info` no muestra toda la informacion.

### 3.2 Dump y Restore

| Comando | Parametro | Descripcion |
|---------|-----------|-------------|
| `hf legic dump` | - | Dump completo de la tarjeta. Guarda en formato binario (.bin) y JSON (.json) |
| `hf legic dump` | `-f <filename>` | Dump a archivo con nombre personalizado |
| `hf legic dump` | `--de` | Dump **deobfuscado** (aplica XOR inverso con MCC). Necesario para restore a otra tarjeta |
| `hf legic restore` | `-f <dumpfile.bin>` | Restaura un dump a una tarjeta LEGIC Prime |
| `hf legic restore` | `--ob -f <dumpfile.bin>` | Restaura un dump deobfuscado, re-obfuscando con el MCC de la tarjeta destino |
| `hf legic view` | `-f <dumpfile.bin>` | Visualiza un archivo dump sin necesidad de tener una tarjeta presente |
| `hf legic view` | `-f <dumpfile.bin> --1024` | Visualiza dump de MIM1024 |

> [!warning] Flujo dump/restore para clonacion
> El flujo correcto para copiar datos entre tarjetas con diferente UID es:
> 1. `hf legic dump --de` (dump deobfuscado de tarjeta origen)
> 2. `hf legic restore --ob -f <dumpfile>` (restaura re-obfuscando para tarjeta destino)
> 3. Verificar que el DCF (bytes 6-7) es correcto en la tarjeta destino
> 4. Recalcular CRCs de segmentos para el nuevo UID/MCC

### 3.3 Escritura

| Comando | Parametro | Descripcion |
|---------|-----------|-------------|
| `hf legic wrbl` | `-o <offset> -d <data>` | Escribe datos en un offset especifico de la tarjeta |

> [!warning] Escritura de DCF
> Cambiar el DCF (bytes 5-6) con `hf legic wrbl -o 5 -d 60EA` es **irreversible**. Asegurate de saber lo que haces antes de ejecutarlo.

> [!info] El UID no es escribible
> Los primeros 4 bytes (MCD + MSN0..2) son de solo lectura en tarjetas LEGIC Prime normales. No existen "magic tags" para LEGIC Prime. El byte 4 (MCC) es el CRC del UID y tampoco se puede cambiar.

### 3.4 Emulacion (memoria del emulador)

| Comando | Parametro | Descripcion |
|---------|-----------|-------------|
| `hf legic eload` | `-f <dumpfile.bin>` | Carga un dump en la memoria del emulador del Proxmark3 |
| `hf legic eload` | `-f <dumpfile> -t <type>` | Carga dump especificando tipo: `0`=MIM22, `1`=MIM256, `2`=MIM1024 |
| `hf legic eview` | - | Visualiza el contenido de la memoria del emulador |
| `hf legic eview` | `--1024` | Visualiza memoria emulador para MIM1024 |
| `hf legic einfo` | - | Muestra info de la memoria del emulador (mismo formato que `hf legic info`) |
| `hf legic einfo` | `--1024` | Info del emulador para MIM1024 |

> [!warning] Parametro de tamano requerido
> Los comandos `eview` y `einfo` necesitan el parametro de tamano correcto (`--1024` para MIM1024). Sin el, se asume MIM256 por defecto, causando errores como "Cannot read segment body, because the input buffer is too small".

### 3.5 Simulacion

| Comando | Parametro | Descripcion |
|---------|-----------|-------------|
| `hf legic sim` | - | Simula una tarjeta LEGIC Prime (por defecto MIM256) |
| `hf legic sim` | `--1024` | Simula una tarjeta MIM1024 |
| `hf legic sim` | `-t <type>` | Tipo: `0`=MIM22, `1`=MIM256, `2`=MIM1024 |

**Flujo completo de simulacion** (confirmado experimentalmente en comunidad):

```
hf legic dump -f mydump
hf legic eload -f mydump -t 2
hf legic sim -t 2
```

Donde el tipo es: `0` = MIM22, `1` = MIM256, `2` = MIM1024.

> [!tip] Salir de la simulacion
> Pulsar el boton fisico del Proxmark3 es casi instantaneo para salir de la simulacion. Pulsar `<Enter>` en el cliente puede ser mas lento (mejorado en commits de 2023-07-17 y 2026-05-07).

### 3.6 Calculo de CRC

| Comando | Parametro | Descripcion |
|---------|-----------|-------------|
| `hf legic crc` | `-d <hexdata>` | Calcula el Legic CRC8 sobre los datos hex proporcionados |

**Ejemplo generico de calculo de CRC8 Legic** sobre una cadena de bytes arbitraria:

```
hf legic crc -d <hexdata>
[+] Legic crc8: <byte>
```

El mismo comando sirve para comprobar cualquier CRC8 Legic, incluido el CRC de grupo oculto que anaden algunos integradores. La entrada conceptual de ese CRC de grupo (que campos abarca, sin valores reproducibles) se documenta en §5.4: `MCD + MSN0..2 + WRP + WRC + RD + 00 + Stamp0..n + Payload0..n`.

### 3.7 Scripts Lua

| Script | Descripcion |
|--------|-------------|
| `hf_legic.lua` | Script principal. Maneja segmentos, recalculo de CRCs, Legic Cash, master tokens |
| `hf_legic_clone.lua` | Script dedicado a clonacion. Lee dump de origen, restaura en tarjeta destino recalculando CRCs |

**Ejecucion de scripts**:

```
script run hf_legic.lua
script run hf_legic_clone.lua -i <dumpfile.bin> -w
```

> [!warning] Scripts necesitan actualizaciones
> Los scripts Lua de LEGIC han tenido diversos bugs a lo largo del tiempo:
> - `hf_legic.lua`: Funcion "FixLegicCash" usaba CRC16 CCITT en vez de CRC16 Legic
> - `hf_legic.lua`: Funcion "mt" (make token) daba error "concatenate (nil)" en linea 1305
> - `hf_legic_clone.lua`: Error `bad argument #1 to 'tonumber'` por cambio en interprete Lua
> - `hf_legic_clone.lua`: No escribia sin el parametro `-w`
> Siempre usar la ultima version del firmware y scripts. Los PRs (2026-05-07) mejoraron el clone script.

---

## 4. Estructura de Datos LEGIC Prime

### 4.1 System Area (CDF)

Los primeros bytes de la tarjeta constituyen el **CDF (Card Definition Field)** o System Area:

| Offset | Bytes | Campo | Descripcion |
|--------|-------|-------|-------------|
| 0 | 1 byte | **MCD** | Manufacturer Code (parte 1 del UID) |
| 1-3 | 3 bytes | **MSN0..2** | Manufacturer Serial Number (parte 2 del UID) |
| 4 | 1 byte | **MCC** | Master CRC Code = LegicCRC8(MCD + MSN0..2). No modificable. |
| 5-6 | 2 bytes | **DCF** (low + high) | Data Exchange Format. Indica tipo de token. `60 EA` = IM-S (user card). `FF FF` = NM (blank). |
| 7 | 1 byte | **WRP/WRC/RD/SSC** | Write Protection / Write Read / Read / Security Status Byte |

> [!info] UID completo
> El UID de una tarjeta LEGIC Prime es de 4 bytes: MCD (1 byte) + MSN (3 bytes). El MCC (byte 4) es un CRC8 calculado sobre esos 4 bytes y no es modificable.

### 4.2 User Area (ADF)

A partir del byte 7 comienza el **ADF (Application Definition Field)** o User Area. Puede ser:
- **No segmentada** (unsegmented): Unica area de datos continua
- **Segmentada**: Multiple segmentos con headers independientes

### 4.3 Segmentos

En tarjetas segmentadas, cada segmento tiene un **header de 4 bytes** (raw header):

| Byte del header | Campo | Descripcion |
|-----------------|-------|-------------|
| 0 | Segment length | Longitud del segmento (incluyendo header) |
| 1 | Flags | Bit 2: valid, Bit 0: last segment |
| 2 | WRP/WRC/RD | Write protection / Write read / Read flags |
| 3 | CRC | CRC del segmento |

**CRC de segmento** = `LegicCRC8(MCD + MSN0..2 + raw_header0..3)`

Como el CRC del segmento depende del UID de la tarjeta, un dump restaurado en una tarjeta con diferente UID tendra CRCs de segmento incorrectos.

> [!warning] Segment CRC vs CRC de grupo oculto
> No confundir el **segment CRC** (byte 3 del header de cada segmento) con el **CRC de grupo oculto** (checksum dentro de los datos del segmento que anaden algunos integradores). Ambos son funciones publicas del UID y del contenido.

### 4.4 Obfuscacion XOR

LEGIC Prime no cifra datos, sino que los ofusca con XOR:

- Cada byte de datos se XOR con el valor del **MCC** (byte 4)
- El MCC es `LegicCRC8(MCD + MSN0..2)`, que es fijo por tarjeta
- Para obtener datos legibles: `dato_real = dato_xor ^ MCC`
- El flag `--de` en `hf legic dump` deobfuscado automaticamente
- El flag `--ob` en `hf legic restore` re-obfuscado con el MCC de la tarjeta destino

> [!tip] Verificacion rapida de obfuscacion
> Si ves muchos bytes `0x59` en los datos, es probable que estes viendo datos obfuscados con un MCC de `0x59` (pues `0x59 XOR 0x00 = 0x59` y muchos campos vacios son `0x00`).

---

## 5. Analisis de clonabilidad de Tarjetas LEGIC Prime

### 5.1 Flujo Basico de Clonabilidad

> [!warning] No existen Magic Tags para LEGIC
> A diferencia de MIFARE, no hay tarjetas "magic" LEGIC Prime que permitan escribir el UID. El UID (MCD+MSN) es de fabrica y no se puede modificar. Se necesita:
> - **Emulacion** con Proxmark3 (solucion mas fiable)
> - **Clonacion a tarjeta blank** con recalculo de CRCs (si el sistema no verifica UID)

### 5.2 Analisis de debilidad: sistemas que validan MCC + CRC de grupo

> [!warning] Uso responsable
> Solo sobre credenciales propias o con autorizacion; sobre sistemas ajenos es ilegal.

Esta seccion analiza la debilidad de un sistema LEGIC Prime que valida el **MCC** mas un **CRC de grupo** oculto dentro de los datos del segmento, partiendo de observaciones discutidas en comunidad. Se presenta como analisis del modelo de validacion, **no** como secuencia reproducible de comandos para producir un clon aceptado.

**Naturaleza de la debilidad observada:** En esta clase de sistemas, el lector no se apoya en un secreto criptografico, sino en una combinacion de valores derivados deterministicamente del UID y de la estructura del segmento: la obfuscacion XOR (reversible), el CRC8 de segmento (funcion publica del UID y del header) y un CRC de grupo adicional ubicado dentro del area de datos protegida. Todos estos valores son **calculables** por quien conoce la estructura, lo que significa que el control de acceso no aporta seguridad real frente a un analista con el contenido de una credencial legitima.

**Punto clave del modelo de validacion:** Se observo que el lector aceptaba o rechazaba en funcion del **MCC** (o de un checksum derivado de el). Dado que el MCC es propiedad fija de fabrica de cada tarjeta y no es modificable, la dependencia del lector sobre ese valor actua como unico factor diferenciador efectivo entre soportes; no constituye un mecanismo de autenticacion robusto, sino una comprobacion de integridad que un atacante con acceso al original puede caracterizar por completo.

**Conclusion defensiva:** La existencia simultanea de un CRC de segmento y de un CRC de grupo oculto puede dar una falsa sensacion de robustez. Conceptualmente ambos son funciones publicas y reversibles; su presencia se documenta como hallazgo de analisis (ver §5.4 para el concepto del CRC de grupo), no como receta operativa. Para una postura defensiva, los sistemas que dependen unicamente de estos valores deberian considerarse equivalentes en seguridad a no tener control criptografico alguno.

**Estado:** observado y discutido en comunidad; presentado aqui como analisis de la debilidad.

### 5.3 Recalculo de CRCs para Clonabilidad

Cuando la tarjeta destino tiene un UID diferente, se deben recalcular:

| CRC | Formula | Impacto |
|-----|---------|---------|
| **MCC** (byte 4) | `LegicCRC8(MCD + MSN0..2)` | No modificable - es propiedad de la tarjeta |
| **Segment CRC** (byte 3 del header) | `LegicCRC8(MCD + MSN0..2 + raw_header0..3)` | Se puede recalcular con `hf legic crc` |
| **CRC de grupo oculto** (dentro del segmento) | `LegicCRC8(MCD + MSN0..2 + WRP + WRC + RD + 00 + Stamp0..n + Payload0..n)` | Solo en sistemas que anaden esta capa. Concepto en §5.4 |
| **Cash CRC-16** | `CRC16_Legic(data, MCC)` con poly=0x002d, init=MCC<<8\|MCC | Para segmentos Legic Cash |

> [!tip] Estrategia para clonacion sin mismo MCC
> 1. Hacer dump deobfuscado (`--de`)
> 2. Restaurar en blank con re-obfuscacion (`--ob`)
> 3. Ajustar DCF si es necesario
> 4. Usar `hf_legic.lua` o `hf_legic_clone.lua` para recalcular CRCs de segmentos
> 5. Recalcular manualmente el CRC de grupo oculto si el sistema lo usa
> 6. Verificar dump de la copia contra original

### 5.4 CRC de grupo oculto (concepto)

> [!warning] Uso responsable
> Solo sobre credenciales propias o con autorizacion; sobre sistemas ajenos es ilegal.

Documentado en discusiones tecnicas de comunidad, este es un hallazgo de analisis relevante: **algunos sistemas de control de acceso emplean un byte de checksum oculto dentro del area de datos del segmento** (no en el header), distinto del CRC de segmento estandar. Se ubica tipicamente en el area protegida de escritura asociada a campos como el numero de credencial.

**Concepto del hallazgo:** La existencia de este CRC de grupo demuestra que algunos integradores anadieron una capa de integridad adicional por encima de las definidas por LEGIC Prime, presumiblemente para detectar manipulacion. Sin embargo, conceptualmente sigue siendo un **CRC8 Legic** calculado sobre datos derivados del UID y del contenido del segmento; al ser una funcion publica y reversible, no constituye un secreto ni aporta autenticacion real. Su valor es predecible para cualquiera que conozca la estructura de entrada.

**Entrada conceptual del calculo** (que campos abarca, sin valores reproducibles): el CRC de grupo se calcula sobre la concatenacion de los bytes de UID (MCD + MSN), los flags de proteccion del segmento (WRP/WRC/RD), un byte fijo, y los campos de stamp y payload del area protegida. El resultado es un unico byte CRC8 Legic.

> [!info] Implicacion defensiva
> Que ni el Proxmark3 ni los scripts Lua recalculen automaticamente este checksum no lo convierte en una medida de seguridad: es simplemente integridad, no confidencialidad ni autenticacion. Un sistema que confie en este CRC oculto como barrera de seguridad esta dependiendo de una funcion publica y deberia considerarse igualmente expuesto.

---

## 6. LEGIC Cash Segment

### 6.1 Estructura del Segmento Cash

El segmento LEGIC Cash es un formato estandarizado (posiblemente llamado "Cash Pool" anteriormente) usado por maquinas expendedoras y monederos electronicos:

- Contiene el balance (valor monetario) en la tarjeta
- Tiene 3 CRCs de 16 bits
- Los ultimos 3 registros de actividad se almacenan y el mas antiguo se sobreescribe
- El credit se almacena con un checksum propio

> [!warning] CRC-16 diferente por vendor
> Aunque existe un formato estandar "LEGIC Cash", algunos integradores usan formatos de credit completamente diferentes, con codificacion que no es simple XOR. Se ha reportado en comunidad un caso practico con este comportamiento.

### 6.2 CRC-16 Legic para Cash

El CRC del segmento Cash NO es CRC-16 CCITT (que es lo que el script original calculaba). Es un CRC-16 propio de LEGIC:

**Parametros del CRC-16 LEGIC para Cash**:
- Poly: `0x002D` (segun Compass Security blog)
- Init: `MCC << 8 | MCC` (el byte MCC del UID repetido como palabra de 16 bits)
- RefIn: true
- RefOut: true (originalmente `false` en la implementacion de LEGIC Advant, corregido segun lo documentado en comunidad)
- XorOut: `0x0000`

**Implementacion en C** (referencia):

```c
// CRC-16 LEGIC (para Cash segment)
// poly=0xB400, init=MCC<<8|MCC, refin=true, refout=true, xorout=0x0000
uint16_t crc16_legic(uint8_t const *d, size_t n, uint8_t uidcrc) {
 uint16_t initial = uidcrc << 8 | uidcrc;
 return crc16_fast(d, n, initial, true, true);
}
```

**Desde Lua**:

```lua
local data = '0102030405060708' -- datos hex
local uid = '01020304' -- UID hex (4 bytes)
local crc16 = utils.Crc16Legic(data, uid)
```

> [!info] Referencia Compass Security
> La fuente para el calculo correcto del CRC-16 Legic Cash es:
> https://blog.compass-security.com/2019/10/there-is-such-thing-as-a-free-lunch/

---

## 7. Emulacion y Simulacion

### 7.1 Simulacion desde Cliente

**Flujo completo** (confirmado experimentalmente en comunidad):

```
hf legic dump -f mydump
hf legic eload -f mydump -t 2
hf legic sim -t 2
```

| Parametro `-t` | Tipo |
|-----------------|------|
| `0` | MIM22 |
| `1` | MIM256 |
| `2` | MIM1024 |

> [!tip] Verificacion antes de simular
> Usa `hf legic eview --1024` y `hf legic einfo --1024` para verificar que los datos cargados en el emulador son correctos antes de simular. Compara con `hf legic info` de la tarjeta original.

**Estado de la simulacion** (historico de regresiones de firmware):
- **2020-09**: `hf legic sim` funcionando perfectamente (confirmado en comunidad contra 2 readers)
- **2023-08**: Simulacion rota
- **2023-09-07**: Fix aplicado, simulacion funciona de nuevo
- **2024-03**: Problema con Medium-UID en simulacion (contra reader DormaKaba evolo)
- **2026-05**: Simulacion funciona, pero salir con Enter es lento (mejorado)

### 7.2 Modo Standalone HF_LEGIC

Modo standalone que permite **dump + simulacion inmediata** sin PC:

- Se activa con firmware standalone `HF_LEGIC`
- Lee una tarjeta LEGIC Prime al acercarla
- Inmediatamente empieza a emular esa tarjeta
- LEDs: A+B+C = lectura exitosa, A+D = emulando
- Si el dispositivo tiene flash (RDV4, PM3 X), almacena el dump para recuperarlo despues
- Solo emula la **ultima** tarjeta leida
- **No necesita flash** para funcionar (solo para almacenar dumps)
- Confirmado funcionando en PM3 Easy 256k y RDV4

> [!warning] Uso responsable
> Solo sobre credenciales propias o con autorizacion; sobre sistemas ajenos es ilegal.
>
> Con un RDV4, el modo HF_LEGIC puede actuar como "dispositivo de coleccion" almacenando dumps en flash para extraerlos despues. Este flujo **solo** debe emplearse sobre credenciales propias o sobre las que se cuente con autorizacion explicita del titular (por ejemplo, en una auditoria contratada con consentimiento). Capturar el contenido de tarjetas ajenas sin permiso es ilegal en la mayoria de jurisdicciones.

### 7.3 Modo Standalone HF_LEGICSIM

Modo standalone para **simulacion pre-cargada**:

- **Requiere** dispositivo con flash (RDV4 o PM3 X)
- Se cargan hasta **8 dumps** (originalmente 15) en la flash antes de desconectar del PC
- Archivos: `hf_legicsim_dump_xx.bin` (xx = 01..08)
- Solo soporta **MIM1024** actualmente
- Se cambia de tarjeta emulada pulsando el boton

**Limitaciones**:
- No soporta MIM256 ni MIM22
- Requiere flash SPI en el dispositivo
- No funciona en PM3 Easy basico (sin flash)

---

## 8. Master Tokens (IAM, GAM, SAM)

LEGIC Prime define tipos especiales de tarjetas llamadas **Master Tokens**:

| Token | Descripcion | Tamano tipico |
|-------|-------------|---------------|
| **IAM** (Individual Authorization Master) | Token de autorizacion individual | MIM22 o MIM256 |
| **GAM** (General Authorization Master) | Token de autorizacion general | MIM22 o MIM256 |
| **SAM** (Segment Authorization Master) | Token de autorizacion de segmento | MIM22 o MIM256 |

> [!warning] Uso responsable
> Solo sobre credenciales propias o con autorizacion; sobre sistemas ajenos es ilegal.

**Propiedades**:
- El **stamp length** puede ser 0 (Uber-IAM)
- Las tarjetas IAM/GAM/SAM permiten crear nuevas tarjetas de usuario a traves del software LEGIC

**Limite teorico (hipotesis, no validado):** Se ha planteado en comunidad que, conociendo el **ID de la empresa** (company ID) y el formato correcto, un atacante podria en principio fabricar un master token capaz de emitir credenciales arbitrarias. Esto se documenta como **hipotesis de limite superior del riesgo**, no como procedimiento: no se incluye la estructura byte-a-byte que permitiria construir uno, porque el interes aqui es caracterizar la magnitud de la exposicion, no proporcionar una plantilla operativa.

> [!warning] MIM22
> Los master tokens suelen usar MIM22, tarjetas extremadamente raras. No hay vendors que vendan blanks MIM22 publicamente. La posibilidad de crear IAM/GAM/SAM conociendo el company ID se mantiene como hipotesis tecnica.
> **Estado:** hipotesis tecnica; pendiente de validar.

> [!info] Por que esto importa para la defensa
> El hecho de que el modelo de master tokens dependa, en ultima instancia, de un company ID y de una estructura conocida (no de un secreto criptografico fuerte) es en si mismo el hallazgo relevante: refuerza que LEGIC Prime no ofrece garantias solidas de integridad sobre el ciclo de emision de credenciales. La estructura detallada de los tokens no se reproduce aqui.

---

## 9. Seguridad y Debilidades de LEGIC Prime

Resumen de debilidades de seguridad:

| Debilidad | Descripcion |
|-----------|-------------|
| **Ofuscacion debil** | Los datos solo estan XOR con MCC (CRC8 del UID). No es cifrado real. |
| **Sin autenticacion mutua** | No hay autenticacion mutua entre tarjeta y lector. Un atacante puede impersonar cualquiera de los dos. |
| **Clonacion trivial** | Con un Proxmark3, dump + simulacion funciona en segundos. |
| **Vulnerable a replay** | Las comunicaciones pueden interceptarse y retransmitirse. |
| **CRC predecible** | El algoritmo CRC8 es conocido y reversible. |
| **Sin actualizaciones** | Tecnologia EOL, no recibira parches de seguridad. |

> [!info] Nivel real de seguridad
> Muchos sistemas solo verifican el UID (4 bytes) o incluso solo el MCC. Algunos integradores anaden un CRC de grupo oculto, pero este es calculable si se conoce la estructura. En la practica, LEGIC Prime proporciona **seguridad nula** contra un atacante con un Proxmark3.

---

## 10. LEGIC Prime EOL (End of Life)

- **Anuncio**: LEGIC Prime declarado End of Life con fecha **31 de diciembre de 2024**
- **Fuente**: Redistribuidores alemanes (ej: OBS GmbH) y LinkedIn
- **Estado**: Se ha reportado en comunidad que DormaKaba seguia vendiendo lectores compatibles con LEGIC Prime para cerraduras residenciales en Australia con posterioridad al anuncio EOL
- **Impacto real**: Los sistemas legacy continuaran operativos durante anos. Los readers y sistemas instalados no desapareceran inmediatamente.

> [!info] Implicacion del EOL para la seguridad
> Con el EOL declarado, LEGIC Prime no recibira parches. Las organizaciones que mantienen sistemas legacy deberian planificar una migracion a tecnologias con autenticacion criptografica real, ya que la base instalada permanecera operativa durante anos sin soporte de seguridad.

---

## 11. Hardware y Dispositivos Compatibles

### 11.1 Proxmark3

| Modelo | Soporte LEGIC Prime | Notas                                                         |
| ------------ | ------------------------------------------ | ------------------------------------------------------------- |
| **RDV4** | Completo (dump, restore, sim, standalone) | Mejor opcion. Tiene flash para standalone.                    |
| **PM3 Easy** | Funcional (dump, sim, standalone HF_LEGIC) | Confirmado funcionando (2023-09). Sin flash para HF_LEGICSIM. |
| **PM3 X** | Funcional | Tiene flash SPI.                                              |
| **iCopy-X** | Emulacion NO funciona | Limitacion del firmware del iCopy-X                           |

> [!warning] Antena y posicion
> La antena y posicion de la tarjeta son criticas para LEGIC Prime. Si tienes errores de CRC o lectura parcial, prueba diferentes posiciones y distancias entre la tarjeta y la antena del PM3.

### 11.2 Chameleon

| Dispositivo | Soporte LEGIC Prime |
|-------------|---------------------|
| **Chameleon Mini/Tiny** | Hardware soporta LEGIC en teoria, pero **software no implementado**. Issue abierto: https://github.com/emsec/ChameleonMini/issues/234 |
| **Chameleon Ultra** | **No soportado**. El chip (NXP) solo maneja 14443A. Sin planes para LEGIC. |

### 11.3 Flipper Zero

- No soporta LEGIC Prime nativamente
- Podria implementarse en teoria pero requiere trabajo significativo
- No hay timeline ni planes anunciados

### 11.4 Lectores Comerciales

| Lector | Notas |
|--------|-------|
| Software de gestion del fabricante | Muestra Medium-UID, permite configuracion |
| Lector multitecnologia (Elatec u otros) | Lee UID; con firmware custom puede leer segmentos |
| Lectores de control de acceso de gama media | Algunos validan adicionalmente un CRC de grupo oculto en los datos del segmento |
| Software de gestion hotelera | Plataformas PMS que integran LEGIC |

---

## 12. Lugares donde Comprar Tarjetas LEGIC Prime

| Proveedor | URL / Notas |
|-----------|-------------|
| **zutrittsshop.de** | Reseller aleman (recomendado en comunidad) |
| **Amazon** | Legic 256 cards disponibles (enlace frances Disponible) |
| **AliExpress** | Blank tags disponibles, pero caros (100+ USD para algunos tipos) |
| **Lab401** | No suele tener stock de LEGIC Prime |
| **DormaKaba** | Venta directa para cerraduras residenciales |

> [!info] Tipo de tarjeta necesario
> Para pruebas sobre soportes propios, una tarjeta blank debe ser del mismo tipo MIM (MIM256 o MIM1024) que el original. Usa `hf search` para verificar el tipo. El UID no se puede cambiar en tarjetas normales, lo que limita la utilidad de un blank frente a un sistema que verifica UID.

---

## 13. Clases de Despliegue Observadas (genericas)

> [!warning] Uso responsable
> Esta seccion describe **categorias** de despliegue para entender la superficie tecnologica, no un inventario de blancos. No se incluyen nombres de fabricante, modelos ni ubicaciones concretas. Cualquier evaluacion debe limitarse a sistemas propios o con autorizacion explicita del titular.

A nivel agregado, LEGIC Prime aparece en varias **clases de uso** tipicas. La utilidad de esta vista es entender que estructura de datos suele asociarse a cada clase, no localizar instalaciones especificas:

| Clase de despliegue | Estructura tipica observada |
|---------------------|------------------------------|
| Control de acceso a puertas | MIM1024; algunos integradores anaden un CRC de grupo oculto adicional |
| Maquinas expendedoras / credit | MIM256; en ocasiones con codificaciones de credit no estandar por integrador |
| Vending con monedero | MIM256/MIM1024 con segmento Legic Cash |
| Control de acceso residencial | LEGIC Prime, a veces en combo con Advant |
| Cerraduras hoteleras / spa | Variable, multi-segmento |
| Parking con ticket temporal | MIM256 con timestamp |
| Acceso a instalaciones deportivas | LEGIC Prime |

> [!info] Lectura defensiva
> El patron relevante es que distintas clases reutilizan los mismos mecanismos publicos (XOR-MCC, CRC8/CRC16 Legic) y que ninguna de estas clases aporta autenticacion criptografica real. La conclusion para un defensor es independiente del fabricante: cualquier despliegue basado solo en estos valores debe tratarse como sin control criptografico.

---

## 14. Troubleshooting

### Tabla de Problemas y Soluciones

| #   | Problema                                                                                                      | Solucion                                                                                                                                                                                                            |
| --- | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | `!!! crc mismatch` al leer tarjeta con `hf legic info` o `hf legic dump`                                      | **Posicion de la tarjeta**: probar diferentes distancias y orientaciones entre la antena y la tarjeta. Tambien actualizar a ultimo firmware.                                                                        |
| 2   | `Cannot read segment body, because the input buffer is too small` al usar `hf legic einfo` o `hf legic eview` | **Falta parametro de tamano**: usar `hf legic einfo --1024` y `hf legic eview --1024` para tarjetas MIM1024. El default es MIM256.                                                                                  |
| 3   | Solo se lee el System Area al restaurar, no el User Area                                                      | **DCF incorrecto**: la tarjeta blank tiene `FF FF` como DCF. Cambiar con `hf legic wrbl -o 5 -d 60EA` (irreversible) antes del restore.                                                                             |
| 4   | Clon no funciona en el lector a pesar de datos identicos                                                      | **CRCs sin recalcular**: el segment CRC depende del UID. Si la tarjeta destino tiene diferente UID/MCC, recalcular con `hf legic crc`. Tambien puede haber un **CRC de grupo oculto** en los datos del segmento.          |
| 5   | `hf legic sim` no funciona contra lector                                                                      | **Posible bug de simulacion**: verificar (a) ultima version de firmware, (b) datos en emulador correctos con `eview`, (c) tipo correcto con `--1024`, (d) posicion de antena. Bug conocido entre 2023-08 y 2023-09. |
| 6   | Lua script `hf_legic.lua` error "tempfile" en Windows/MinGW                                                   | **Solucionado**: PR #1134. Usar WSL1 o actualizar scripts.                                                                                                                                                          |
| 7   | `hf_legic.lua` calcula CRC-16 incorrecto para Cash segment                                                    | **CRC-16 CCITT usado en vez de CRC-16 Legic**: fix en `crc16.c`/`crc16.h`, y nueva funcion `utils.Crc16Legic(data, uid)` expuesta al API Lua (2021-10-23).                                                          |
| 8   | `hf_legic_clone.lua` error `bad argument #1 to 'tonumber'`                                                    | **Cambio en interprete Lua**: version actualizada del interprete rompe scripts antiguos. PR  (2026-05-07) corrige esto.                                                                                             |
| 9   | `hf_legic_clone.lua` no escribe en la tarjeta                                                                 | **Falta parametro `-w`**: sin `-w`, el script solo simula la clonacion sin escribir.                                                                                                                                |
| 10  | `hf_legic.lua` error "concatenate (nil)" en make token                                                        | **Bug en linea 1305**: funcion `mt` tiene error de concatenacion con valor nil. No fix publicado.                                                                                                                   |
| 11  | `hf_legic_clone.lua` no encuentra archivos dump                                                               | **Rutas incorrectas**: usar `pref show` para ver rutas por defecto y `set` para cambiarlas al directorio actual.                                                                                                    |
| 12  | `hf search` no detecta tarjeta LEGIC pero `hf legic reader` si                                                | **Posicion/antena**: probe differente orientacion de la tarjeta. Funciona tras ajustar.                                                                                                                             |
| 13  | Simulacion no funciona, lector no reconoce tarjeta                                                            | **Tarjeta multi-tecnologia**: verificar con `hf search` si la tarjeta tambien es ISO 14443-A (ej: DESFire + LEGIC). El lector puede usar la otra tecnologia.                                                        |
| 14  | Error "tag is no table in tagToBytes (nil)" en Lua                                                            | **Bug del script**: el script no puede leer la tarjeta o el dump correctamente. Pendiente de fix.                                                                                                                   |
| 15  | Hexdump en `hf legic info` muestra bytes faltantes en la ultima linea                                         | **Bug en `util.c:print_hex_break()`**: buffer de stack sin inicializar seguido de `strlen()`. Fix (2023-01-26), PR merged.                                                                                          |
| 16  | Lectura parcial de tarjeta MIM1024 (solo primeros 16 bytes)                                                   | **CRC mismatch en lectura**: probe con diferentes longitudes de lectura. `rdbl` con longitud 128 funciona cada 4-5 intentos. Probe diferentes posiciones.                                                           |

### Troubleshooting General

> [!tip] Pasos generales cuando algo no funciona
> 1. **Actualizar firmware y cliente** a la ultima version (`git pull`, recompilar, flashear)
> 2. **Probar posicion de la tarjeta** - diferentes orientaciones y distancias
> 3. **Verificar tipo de tarjeta** - `hf search`, `hf legic info`
> 4. **Verificar antena** - `hw tune` para comprobar estado de antena HF
> 5. **Usar parametros correctos** - `--1024` para MIM1024, `--de` para deobfuscado
> 6. **Verificar datos en emulador** - `hf legic eview --1024` antes de simular
> 7. **Comprobar si es multi-tecnologia** - `hf search` puede mostrar multiples tecnologias

---

## 15. Referencias y Recursos

### Documentos Academicos y Presentaciones

| Recurso | URL / Referencia                                                                        |
|---------|-----------------|
| **Nohl & Plotz - 26C3 (2009)** | https://fahrplan.events.ccc.de/congress/2009/Fahrplan/attachments/1506_legic-slides.pdf |
| **LEGIC Prime Security Analysis** | http://www.proxmark.org/files/Documents/125%20kHz%20-%20Legic/SAR-PR-2011-03_.pdf       |
| **Compass Security Blog - Legic Cash CRC** | https://blog.compass-security.com/2019/10/there-is-such-thing-as-a-free-lunch/          |
| **LEGIC Prime Protocol Visualization** | Incluye avances en PRNG obfuscation (material compartido en comunidad)                               |

### Threads del Foro Proxmark

| Thread | URL |
|--------|-----|
| **Identify data on Legic Prime** | http://proxmark.io/www.proxmark.org/forum/viewtopic.php?id=1640.html |
| **PR fix hf_legic.lua tempfile** (#1134) | https://github.com/RfidResearchGroup/proxmark3/pull/1134 |

### Repositorios y Scripts

| Recurso | URL |
|---------|-----|
| **\x00PM3IC\x00 fork** | https://github.com/RfidResearchGroup/proxmark3 |
| **hf_legic.lua** | `client/luascripts/hf_legic.lua` |
| **hf_legic_clone.lua** | `client/luascripts/hf_legic_clone.lua` |
| **crc16.c (CRC-16 Legic)** | `common/crc16.c` |
| **cmdhflegic.c (comandos legic)** | `client/src/cmdhflegic.c` |
| **legicrfsim.c (simulacion)** | `armsrc/legicrfsim.c` |

### Herramientas Online

| Herramienta | URL |
|-------------|-----|
| **CRC Calculator (configurable)** | http://www.sunshine2k.de/coding/javascript/crc/crc_js.html |

---


---

## Crosslinks

- [[Proxmark3 Comandos HF]] - Referencia general de comandos HF
- [[LEGIC Advant]] - Sucesor de LEGIC Prime, parcialmente compatible
- [[RFID Seguridad]] - Overview de seguridad en tecnologias RFID
- [[CRC Algoritmos]] - Detalles de algoritmos CRC usados en RFID
- [[MIFARE Classic]] - Comparacion con otra tecnologia HF popular
- [[Proxmark3 Standalone Modes]] - Modos standalone disponibles
- [[Emulacion RFID]] - Tecnicas y dispositivos de emulacion

---

> [!note] Leccion aprendida
> Es bien sabido en la practica cuanto tiempo siguen operativos los lectores y sistemas en el mundo real: mucho despues del EOL del fabricante y de que se agoten los stocks de los distribuidores. Los sistemas LEGIC Prime legacy seguiran en servicio durante anos.
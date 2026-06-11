---
title: "82xx Family - Chinese LF RFID Clone Tags"
aliases:
 - 82xx
 - ID8210
 - ID8265
 - ID8268
 - ID8278
 - ID8310
 - ID8678
 - H-125
 - Hitag clones
 - Chinese magic tags LF
tags:
 - 82xx
 - RFID
 - Proxmark3
 - LF
 - Hitag
 - cloning
 - reverse-engineering
date: 2026-06-08
---

# 82xx Family - Chinese LF RFID Clone Tags

> [!warning] Uso responsable
> Esta nota documenta investigación de seguridad, análisis técnico y modelos de amenaza sobre sistemas RFID/NFC/PACS. Úsala solo en laboratorio, hardware propio o entornos con autorización explícita. No debe aplicarse sobre sistemas ajenos, activos o en producción.

Los chips **82xx** son tags LF (125 kHz) fabricados en China, vendidos como reemplazos magicos para T5577. No existe documentacion publica oficial. Toda la informacion ha sido obtenida mediante reverse engineering de cloners comerciales y analisis con logic analyzer.

**Chips conocidos** (lista de wh201906):

- `8210`
- `8211`
- `8265` (aka `H-125`, `ID8210`)
- `8268` (aka `F8268`, `8278`, `8310`, `F8310`)
- `8278`
- `8678` (aka `K8678`, `F8678`)

> [!warning] Nomenclatura confusa
> Muchos chips son renombrados por diferentes vendedores. El `8265` se vende como `H-125` o `ID8210`. El `8268` se vende como `8278`, `8310` o `F8310`. Los precios oscilan entre 1.3 y 1.6 CNY por chip.

---

## Resumen de Chips y Variantes Conocidas

| Chip | Tambien conocido como | Clon de | Default EMID (dec) | Default EMID (hex) | Default Config | Password Default | Autenticacion |
|------|----------------------|---------|-------------------:|--------------------|----------------|------------------|---------------|
| 8210 | H-125, ID8210 | Hitag u (Micro) | 8265 | `00 00 00 20 49` | - | `00000000` o `9AC4999C` | No |
| 8211 | - | Hitag S 2048 | 8211 | `00 00 00 20 13` | `CA 24 00 00` | Sin password | No (plain mode) |
| 8265 | H-125, ID8210 | Hitag u (Micro) | 8265 | `00 00 00 20 49` | `CA 24 00 00` | `00000000` o `9AC4999C` | Opcional |
| 8268 | F8268, 8278 | Hitag S 2048 / Hitag 1 | 8268 | `00 00 00 20 4C` | `DA A4 00 00` | `BBDD3399` (cloner azul) | Si (AUT bit) |
| 8310 | F8310 | Hitag S 2048 | 8268 | `00 00 00 20 4C` | `DA A4 00 00` | - | Si (AUT bit) |
| 8678 | K8678, F8678 | Hitag S 2048 | 8678 | `00 00 00 21 E6` | `CA 24 00 00` | Sin password (plain) | No |

> [!tip] Regla practica
> Solo existen realmente **3 tipos** de chips:
> - **8265** = Hitag u (Micro)
> - **8268/8310** = Hitag S / similar a Hitag 1
> - **8678** = Hitag S 2048
> El resto son variantes o renombrados de estos tres.

---

## Relacion con la Familia Hitag

> [!warning] No son Hitag reales
> Aunque los comandos se parecen mucho a los de NXP Hitag, un lector HiTag oficial **no funciona** con estos chips. Son clones que implementan un subconjunto mixto de comandos de diferentes versiones de Hitag (1, 2, S, u).

**Correspondencias identificadas **

| 82xx | Comportamiento similar a | Diferencias notadas |
|------|-------------------------|---------------------|
| 8265 | HiTag u (Micro) | LSB first en direcciones; config block no sigue datasheet completamente |
| 8268 | HiTag 1 / HiTag S | AC Mode (11000) para obtener UID; CRC sigue patron Hitag 1 pero con XOR diferentes |
| 8678 | HiTag S | Detectado por lector HiTag S en plain mode; EM4100 data en bloques 4 y 5 |

**Observacion de comunidad sobre la similitud:**

En analisis tecnicos de comunidad se ha observado que, tras un examen detallado, el comportamiento es muy cercano al de Hitag pero corresponde a una mezcla de elementos tomados de distintos documentos Hitag. Se ha reportado ademas que un lector HiTag oficial **no funciona** en absoluto con estos chips, mientras que el mismo lector si opera con distintos tipos de tags HiTag genuinos. **Estado:** observado en comunidad.

> [!tip] Referencia de datasheet
> El datasheet de **HiTag u** está disponible como `HiTagu.pdf`.
> Funciones CRC en `armsrc/hitagS.c` (`calc_crc`) son compatibles con los 82xx.

---

## Comandos Proxmark3 para 82xx

### Comando `lf cmdread` - Lectura manual

El comando principal para interactuar manualmente con tags 82xx es `lf cmdread`.

| Parametro | Descripcion |
|-----------|-------------|
| `-d` | Duracion de cada bit en samples (tipico: `48` o `50`) |
| `-z` | Samples a saltar antes de leer (`112` o `116`) |
| `-o` | Offset de samples para la respuesta (`166` o `176`) |
| `-e` | Simbolos extra (timing): `W3000` (wait 3000), `S240` (space), `E336` (end), `B500` (blank) |
| `-c` | Comando en binario con simbolos especiales (`W`, `S`, `E`, `0`, `1`) |
| `-s` | Samples adicionales para capturar respuesta (`1024`, `1500`, `2500`, `2800`) |
| `-k` | Keep field on (mantener campo activo) |
| `--crc-ht` | Activar CRC Hitag |

**Simbolos especiales en `-c`:**

| Simbolo | Funcion |
|---------|---------|
| `W` | Wait - espera un periodo de tiempo |
| `S` | Space - separador con timing |
| `E` | End - marca de fin de seccion |
| `0` | Bit 0 |
| `1` | Bit 1 |

> [!info] `W0S` al inicio
> `W0S` en los comandos significa: Wait, bit 0 (SOF), Space. Es el patron tipico de inicio de comando para 82xx.

### Comando `lf hitag hts read` - Lectura Hitag S

| Parametro | Descripcion |
|-----------|-------------|
| `--8` / `-8` | Usar modo 82xx |
| `--82xx` | Alias para modo 82xx |
| `--count` | Numero de bloques a leer (`0` = solo config) |

### Comando `lf hitag htu read` - Lectura Hitag u (8265)

Lectura nativa para tags 8265 / Hitag u. Implementacion mergeada en marzo 2025.

### Comando `lf hitag hts rdbl` - Lectura de bloque individual

| Parametro | Descripcion |
|-----------|-------------|
| `--82xx` | Modo 82xx |
| `--8` | Alias modo 82xx |
| `-c` | Numero de bloque |
| `-k` | Key/password |

### Comando `lf em 410x clone` / `lf em 41 clone` - Cloneo EM410x a 82xx

| Parametro | Descripcion |
|-----------|-------------|
| `--id` | EM410x ID a clonar (10 hex chars) |
| `--hts` | Escribir en tag Hitag S / 82xx (8268/8310/8678) |
| `--htu` | Escribir en tag Hitag u / 82xx (8265) |

### Comando `lf em 410x read` / `lf em 41 read` - Lectura EM410x

Lee el EM410x ID del tag. Funciona en tags 82xx porque estos emulan EM410x en su modo por defecto.

### Comando `lf em 41 clo` - Cloneo alternativo

Variante corta de `lf em 410x clone`.

### Comando `lf search` - Busqueda automatica

Detecta automaticamente el tipo de tag. Deberia detectar la mayoria de 82xx.

### Comando `lf sniff` / `lf sniff` - Captura de trafico

Captura trafico LF del reader/tag. Util para sniffear passwords de cloners.

### Comando `data plot` - Visualizacion

Muestra el plot de datos capturados para analisis visual.

### Comando `data save` - Guardar trace

```
data save -f <filename>.pm3
```

### Comando `hw dbg` - Debug level

```
hw dbg -4
```

Activa debug extendido para diagnostico de errores en operaciones Hitag S.

### Comando `lf tune` - Sintonizar antena

Util entre comandos para mantener el campo activo.

### Comando `lf conf` / `lf config` - Configuracion LF

| Parametro | Descripcion |
|-----------|-------------|
| `--freq` / `-f` | Frecuencia: `125` (default), `250`, etc. |
| `--divisor` / `-q` | Divisor de frecuencia: `95` (125 kHz), `47` (250 kHz) |

---

## Estructura de Paquetes y Protocolo

### Paquetes del 8268 (tipo Hitag 1 / Hitag S)

**Login/Select:**

```
 Opcode UID/Password CRC
01 001 01000101 00000000 0000000000000000000000000000000000000000 00000000000000000000000000000000 1100111010101110
```

Formato detallado:

```
20 bit command leading pad 0000 <16 bits data> <crc - CRC-8/I-CODE : OutXOR 0x05>
```

**Write Commands:**

```
 Opcode Addr CRC Data CRC
01 001 00001010 00000000 11111111100000000000000000000000 0100111010011010 [EM4100 Data]
01 001 00001010 10000000 11011001000100110001010110010000 0010001011001011 [EM4100 Data]
01 001 00001010 11111111 00000101100000000000000000000000 1110001111010011 [Config]
01 001 00001010 01111110 00011010110001001001100110011100 1111001001011001 [Password]
```

Formato: `40 bit data <32 bits data> <crc - CRC-8/I-CODE : OutXOR 0x27>`

**Mapeo de direcciones (8268):**

| Direccion (bin) | Direccion (dec) | Contenido |
|------------------|-----------------|-----------|
| `00000000` | 0 | EM4100 Data (primera mitad) |
| `10000000` | 1 | EM4100 Data (segunda mitad) |
| `11111111` | Config | Configuracion |
| `01111110` | Password | Password |

> [!warning] Bit erroneo en password addr
> En discusiones de comunidad se ha observado que la direccion del password podria contener un bit erroneo. **Estado:** observado en comunidad / pendiente de validar.

### Paquetes del 8265 (tipo Hitag u / Micro)

**Sin Checksum (CS flag = 0):**

```
01 00001 000101 00000000 - 00000000 00000000 00000000 00000000 - 00000000 00000000 00000000 00000000 - 00000000
01 00000 001010 00000000 - 11111111 10000011 01100000 00000010 <- EM4100 Data
01 00000 001010 10000000 - 01001100 01101100 00100100 11000100 <- EM4100 Data
01 00000 001010 11111111 - 00000101 00000000 00000000 00000000
```

**Con Checksum (CS flag = 1):**

```
SOF Flags CMD LSB
 CS
01 00101 000101 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 00000000 11001110 10101110
01 00100 001010 00000000 11111111 10000000 00000000 00000000 <- EM4100 Data 01001110 10011010
01 00100 001010 10000000 00000000 01100000 00011010 01010010 <- EM4100 Data 00010001 11010111
01 00100 001010 11111111 00000101 00000000 00000000 00000000 <- Config 11011000 10001001
01 00100 001010 01111111 11100010 00010101 10101100 10000100 <- Password
```

**Estructura del comando:**

```
01 [flags 5bit] [CMD 6bit] [addr 8bit] - [data 32bit] - [optional checksum 16bit]
```

- `flags` bit 4 (LSB): CS Flag. `0` = sin checksum, `1` = con checksum
- CMD `000101` = Login
- CMD `001010` = Write block (LSB first: `010100` = `010100` en MSB, pero se envia como `001010`)

> [!tip] LSB First
> Para 8265/Hitag u, **todos** los datos se transmiten LSB primero.
> - READ UID (`000010`) se envia como `010000`
> - WRITE SINGLE BLOCK (`010100`) se envia como `001010`

### Formato de respuesta del tag

**SOF (Start of Frame):** `110` (3 bits)

**Ejemplo de respuesta (config block):**

```
110 0 00000101 10000000 00000000 00000000
SOF ErrFlg Protect? broadcast 2 block?
```

**GET SYSTEM INFORMATION response:**

```
 110 0 11001000 10000000
 0x13 0x01
 SOF ErrFlg MFC? ICR?
```

### CRC

| Chip | CRC usado | Notas |
|------|-----------|-------|
| 8265 (Hitag u) | CRC-16 Hitag | Si los datos son menos de 1 byte, rellenar con ceros a la izquierda |
| 8268/8310 (Hitag S) | CRC-8/I-CODE | OutXOR 0x05 para select, 0x27 para data |
| 8678 (Hitag S) | CRC-8 Hitag S | Usar `calc_crc` de `armsrc/hitagS.c` |

> [!info] CRC opcional
> Para comandos del reader, el CRC es **siempre opcional**. El flag de CRC solo controla si el tag incluye CRC en su respuesta.

---

## Contraseñas Conocidas (Passwords)

### Passwords por tipo de cloner

| Cloner | Password usada | Chip objetivo |
|--------|---------------|---------------|
| FURUi V300CD | `9AC4999C` | 8265 |
| Blue cloner (SK-658, tipo remote) | `9AC4999C` | 8265 |
| Super IC/ID replicator (remote con voz) | `9AC4999C` | 8265 |
| Black USB IDRW-203 | `00000000` | 8265 |
| Blue cloner (nuevo, para 8268) | `BBDD3399` | 8268/8310 |
| Tag nuevo de fabrica (8265) | `00000000` | 8265 |
| iKey H7 | KDF (no password fija) | - |
| CopyKey X5 | Variable | - |

### Passwords probadas que NO funcionaron

Passwords probadas en tags 8265 con password cambiada:
- `84AC15E2` - no funciono
- `1AC4999C` - no funciono
- Otras del datasheet Hitag - no funcionaron

### Metodo de descubrimiento de password

> [!tip] Password `9AC4999C`
> Descubierta analizando manualmente el waveform de `FURUi_V300CD_AAAAAAAAAA_100k.pm3`. En la comunidad se habia observado que la direccion del password podria contener un bit erroneo, lo que explica por que las estimaciones anteriores (como `1AC4999C`) tenian un bit incorrecto.

---

## Ejemplos Practicos de Lectura y Escritura

### Lectura de bloque individual (8265 / Hitag u)

**READ BLOCK 0:**

```
lf cmdread -d 48 -z 112 -o 176 -e W3000 -e S240 -e E336 -c W0S000000100100000000000000000E
```

Respuesta:

```
110 0 11111111 10000000 00000000 00000110
```

**READ BLOCK 1:**

```
lf cmdread -d 48 -z 112 -o 176 -e W3000 -e S240 -e E336 -c W0S000000100101000000000000000E
```

**READ BLOCK 2:**

```
lf cmdread -d 48 -z 112 -o 176 -e W3000 -e S240 -e E336 -c W0S000000100100100000000000000E
```

### Lectura multiple bloques (8265 / Hitag u)

**READ BLOCK 0-1:**

```
lf cmdread -d 48 -z 112 -o 176 -e W3000 -e S240 -e E336 -c W0S000000100100000000010000000E
```

**READ BLOCK 1-2:**

```
lf cmdread -d 48 -z 112 -o 176 -e W3000 -e S240 -e E336 -c W0S000000100101000000010000000E
```

### Lectura con UID (8268 / Hitag S)

**UID REQUEST (AC Mode):**

```
lf cmdread -d 50 -z 116 -o 166 -e W3000 -c W11000
```

**UID REQUEST (Fast Advanced Mode) - para verificar si es Hitag S:**

```
lf cmdread -d 48 -z 112 -o 176 -e W3000 -e S240 -e E336 -s 1500 -c W11010
```

### Lectura con CRC Hitag S (8211)

```
lf cmdread -d 48 -z 112 -o 176 -e W3000 -e S240 -e E336 -s 2300 --crc-ht -c W0000010001000110011010110110111110011
```

Respuesta:

```
 1 11001010 00100100 00000000 00000000
SOF CA 24 00 00
```

### Comando nativo de lectura (post-PR 2505)

```
lf hitag hts read --8
```

```
lf hitag hts rdbl --82xx --count 0
```

### Ejemplo de dump completo (8678 / K8678)

```
[=] --- Tag Information ---------------------------
[=] Memory type...... Hitag S 2048
[=] Authenticaion.... No
[=] TTF coding....... Biphase
[=] TTF data rate.... 4 kBit
[=] TTF mode......... Page 4, Page 5, Page 6, Page 7
[=] Config locked.... No
[=] Key/PWD locked... No

[=] --- Tag Data ----------------------------------
[=] 00 | 95 B4 E4 67 | ...g
[=] 01 | CA 48 00 00 | .H..
[=] 02 | AA AA AA AA | ....
[=] 03 | 55 55 55 55 | UUUU
[=] 04 | 00 3E 90 4D | .>.M
[=] 05 | A5 DE 1F 9F | ....
[=] 06 | 80 40 72 9B | .@r.
[=] 07 | E8 04 02 01 | ....
...
[=] 41 | 00 00 20 00 | .. .
[=] 42 | DB CD E6 CA | ....
[=] 43 | 68 04 39 E0 | h.9.
[=] 44 | 00 00 00 00 | ....
```

> [!info] Page 43 como fingerprint
> La pagina 43 podria usarse como huella digital para identificar 8678 vs Hitag S genuino. Bloques 44+ no son escribibles.

### Escritura manual combinada (8265 / Hitag u)

Comando 2-en-1 (login + write):

```
lf cmdread -d 48 -z 112 -o 176 -e W3000 -e S240 -e E336 -s 1024 -c W0S0000000010110011010110001001001100110011100EW0S000000010101000000011111111000000001111111100000000E
```

Desglose:

1. `W0S0000000010110011010110001001001100110011100` = Login con password `9AC4999C` (sin CRC, todos los tags READY)
2. `EW0S` = Extra symbols para timing entre comandos
3. `000000010101000000011111111000000001111111100000000E` = Write bloque 1, datos `FF00FF00`

> [!warning] Limite de 127 simbolos
> `lf cmdread` no acepta mas de 127 simbolos en un comando. Esto limita la capacidad de incluir UID en comandos combinados.

### Escritura con `lf cmdread` para 8265 (caso de comunidad)

```
lf cmdread -d 48 -z 112 -o 176 -e W3000 -e S240 -e E336 -e ,90000 -s 2800 -c W0S0010100010100000000000000000000000000000000000000000000000010011010110001001001100110011100,0S000000100100000000010000000
```

> [!tip] Retry logic
> Los tags 8265 son "poco atentos" y a veces no responden. Repetir el comando varias veces suele funcionar. El PR acorto el tiempo entre comandos consecutivos de `lf cmdread`, pero aun no es ideal.

---

## Cloneo de EM410x a Tags 82xx

### Metodo nativo (post-PR 2505)

**Para 8268/8310/8678 (Hitag S):**

```
lf em 410x clone --id 1122334455 --hts
```

**Para 8265 (Hitag u):**

```
lf em 410x clone --id AADEADBEEF --htu
```

### Metodo manual con Python (aportado por comunidad)

Funcion para generar comandos `lf cmdread` para escribir un EM410x ID en un 8265:

```python
def write8265(code:int):
 fix=34-len(bin(code & 0xffffffff))
 print("lf cmdread -d 48 -z 112 -o 176 -e W3000 -e S240 -e E336 -s 1024 -c W0S0000000010100000000000000000000000000000000EW0S0000000101000000000", bin(code>>32).replace('0b',''), "E", sep="")
 print("lf cmdread -d 48 -z 112 -o 176 -e W3000 -e S240 -e E336 -s 1024 -c W0S0000000010110011010110001001001100110011100EW0S0000000101000000000", bin(code>>32).replace('0b',''), "E", sep="")
 print("lf cmdread -d 48 -z 112 -o 176 -e W3000 -e S240 -e E336 -s 1024 -c W0S0000000010100000000000000000000000000000000EW0S0000000101010000000", bin(code&0xffffffff).replace('0b','0'*fix), "E", sep="")
 print("lf cmdread -d 48 -z 112 -o 176 -e W3000 -e S240 -e E336 -s 1024 -c W0S0000000010110011010110001001001100110011100EW0S0000000101010000000", bin(code&0xffffffff).replace('0b','0'*fix), "E", sep="")
```

### Metodo alternativo

Procedimiento paso a paso para escribir EM410x en 8265:

1. Ejecutar `lf em 41 clone --id [tag ID]`. Tomar los 8 bytes que empiezan con `FF` y dividirlos en 2 strings de 4 bytes. Convertir cada uno a binario.
2. Tomar el comando largo y reemplazar los ultimos 40 numeros. Escribir `00000000` (8 ceros) y poner los primeros 4 bytes.
3. Mismo procedimiento pero escribir `10000000` y poner los ultimos 4 bytes. Profit.

---

## Identificacion de Tipo de Tag

### Metodo rapido con `lf cmdread` (tecnica de comunidad)

**Para 8265 / Hitag u:**

```
lf cmdread -d 50 -z 116 -o 166 -e W3000 -c W00011
```

Luego ejecutar `data plot`. Si el plot tiene datos al inicio y luego esta plano = es un **8265**.

**Para 8268 / Hitag S:**

```
lf cmdread -d 50 -z 116 -o 166 -e W3000 -c W00110
```

**Para K8678 / Hitag S:**

```
lf cmdread -d 50 -z 116 -o 166 -e W3000 -c W00110
```

> [!tip] Interpretacion del plot
> - Si el plot esta **plano al final** = el tag respondio al comando (tipo correcto)
> - Si el plot esta lleno de datos EM410x = algo esta mal
> - Si el plot esta completamente plano = no grabaste suficientes samples

### Metodo de eliminacion

```
lf cmdread -d 50 -z 116 -o 166 -e W3000 -c W00011 -s 3000
data plot
```

- Si tiene datos al inicio y plano despues = **8265**
- Si no responde, probar `W00110` para **8268/8678**

### Metodo automatico

```
lf search
```

Deberia detectar la mayoria de los tags 82xx correctamente.

### Respuestas tipicas por chip (UID REQUEST)

| Chip | UID REQUEST response | Comando |
|------|---------------------|---------|
| 8211 | `CA 24 00 00` (config plain) | `W00110` |
| 8268/8310 | `DA A4 00 00` (config con auth) | `W00110` |
| 8678 | `CA 24 00 00` (config plain) | `W00110` |
| 8265 | Responde a `W00011` | `W00011` |

---

## Sniffing y Analisis con Logic Analyzer

### Hardware recomendado

- **Logic Analyzer basado en CY7C68013A** (8 canales, menos de 40 CNY en China)
- Clones del Saleae 24MHz (baratos y funcionales)

### Puntos de conexion en el cloner (observado en comunidad)

| Punto | Descripcion |
|-------|-------------|
| `CLK_125KHz` | Pin del MCU que maneja la bobina |
| `TAG_RETURN` | Senal rectificada y amplificada del tag |
| `MOD1` / `MOD2` | Pines del MCU que controlan FETs para caps adicionales en la antena |

### Procedimiento de captura (documentado por comunidad)

1. Conectar logic analyzer al programador
2. Leer el tag
3. Iniciar grabacion en el LA
4. Pulsar boton write/clone
5. Esperar hasta que termine
6. Detener la captura

### Formato de captura

- `.sr` = formato Sigrok/PulseView
- `.pm3` = formato Proxmark3
- `.pvs` = formato PulseView session
- Tasa de captura recomendada: **1 MHz**

### Decodificacion manual

> [!warning] Decodificacion artesanal
> En la comunidad se recomienda recurrir a decodificacion manual con grid y un editor grafico tipo MS Paint cuando `data rawdemod` no funciona correctamente con modulacion PWM. **Estado:** observado en comunidad.
>

### Script de decodificacion Python (aportado por comunidad)

En la comunidad se compartio un script Python `decode.py` para extraer bitstreams de capturas `.sr` (formato Sigrok, que es un zip).

### Analisis del sniff del CopyKey X5

Trafico capturado del CopyKey X5 escribiendo un K8678:

```
Rdr: 11000
UID REQUEST Adv

Tag: AC64
111 10010101111100110001110000101101
 95 F3 1C 2D

Rdr:
00000 1001010111110011000110000001011011010011
select 95 F3 18 16 D3 (crc correcto para 95 F3 18 16)

Rdr:
1000 00000001 10011011
write page 1

Rdr:
11001010 00100100 00000000 00000000 10001010
CA 24 00 00 8A
config for hitag S clone in plain mode?

Rdr:
1000 00000100 11110010
11111111 10000000 00000000 00000000 11000000
write page 4

Rdr:
1000 00000101 11101111
00000000 01010001 11110101 10010110 01110111
write page 5

EMid: 21E6h (8678 in decimal)
```

> [!warning] Bug del CopyKey X5
> El CopyKey envia un UID incorrecto en el SELECT (`95 F3 18 16` en vez de `95 F3 1C 2D`). Aun asi logra escribir porque el tag no valida estrictamente el UID en plain mode.

### Sniffing con Proxmark3

**Configuracion:**
```
lf sniff
```

> [!tip] Limitaciones del sniff
> El sniff LF del Proxmark3 tiene dificultades para capturar correctamente las respuestas del tag debido a la fuerza de modulacion del fob. Para mejores resultados, usar logic analyzer conectado directamente al cloner.

### Datos del FURUi V300CD (sniff)

**Sniff documentado en comunidad:**

Software: `v42D` (2021 July 8th)
EM4100 data: `0000168326`

Muestras saltadas: 100,000

```
# BEGIN
11000
[DOWN ATT]
[HIGH ATT]
0100101000101000000000000000000000000000000000000000000000000000000000000000000000000000000001100111010101110[HIGH ATT]
010010000101000000000111111111000000000000000000000000100111010011010[HIGH ATT]
010010000101010000000110110010001001100010101100100000010001011001011[HIGH ATT]
010010000101011111111000001011000000000000000000000001110001111010011[HIGH ATT]
010010000101001111110000110101100010010011001100111001111001001011001[HIGH ATT]
[DOWN ATT]
# END
```

**Analisis documentado en comunidad:**

```
 Opcode Addr Password Checksum
01 001 01000101 00000000 0000000000000000000000000000000000000000 00000000000000000000000000000000 1100111010101110 [HIGH ATT] Logon

Write Commands
 Opcode Addr Data Checksum
01 001 00001010 00000000 11111111100000000000000000000000 0100111010011010 [HIGH ATT] EM4100 Data
01 001 00001010 10000000 11011001000100110001010110010000 0010001011001011 [HIGH ATT] EM4100 Data
01 001 00001010 11111111 00000101100000000000000000000000 1110001111010011 [HIGH ATT] Config
01 001 00001010 01111110 00011010110001001001100110011100 1111001001011001 [HIGH ATT] Password
```

**Extraccion de datos EM4100:**

```
111111111 0000 0 0000 0 0000 0 0000 0 0001 1 0110 0 1000 1 0011 0 0010 1 0110 0 1000 0

EM4100 ID: 0000168326
0000000000000000000101101000001100100110
```

Confirmado: match con el EM4100 data declarado.

---

## TTF Mode (Transponder Talks First)

> [!info] TTF Mode
> Modo especial del Hitag S donde el transponder envia datos al reader sin necesidad de recibir ningun comando. Se habilita/deshabilita via bits del byte de configuracion CON1.

Segun el datasheet del Hitag S:

> "This special mode of the HITAG S Transponder enables data transmission to a Read/Write Device without sending any command. The TTF Mode can be enabled/disabled and configured by setting the corresponding Bits of the Configuration byte CON 1."

**Comportamiento observado:**

- Los tags 82xx entran en modo TTF despues de un timeout (silencio prolongado del reader)
- El modo TTF puede hacer que un reader rechace el tag si espera un protocolo diferente


**Configuracion TTF observada en 8678:**

```
TTF coding....... Biphase
TTF data rate.... 4 kBit
TTF mode......... Page 4, Page 5, Page 6, Page 7
```

**CON0 RES0 puede habilitar 8 paginas TTF.

---

## Config Page y Modulaciones

### Estructura del config block

**8211 (Hitag S 2048 clone, plain mode):**

```
CA 24 00 00
```

**8268/8310 (Hitag S clone, auth mode):**

```
DA A4 00 00
```

**8678 (Hitag S 2048, plain mode):**

```
CA 48 00 00
```

### Bits de configuracion conocidos

| Bit/Byte | Funcion | Observado |
|-----------|---------|-----------|
| CON0 RES3 | Habilita modo FSK (FSK2, no FSK2a) | Descubierto por douniwan5788 |
| CON0 RES0 | Habilita 8 paginas TTF | Confirmado |
| AUT bit | Habilita autenticacion | 8268/8310 lo tienen en 1 |
| Config locked | Indica si la config esta bloqueada | Variable |

### Modulaciones soportadas

| Modulacion | Soportada por 82xx | Notas |
|------------|-------------------|-------|
| Ask/Manchester | Si | Default |
| Biphase | Si | Observable en config |
| Inverted data | Si | Via config |
| RF/64 | Si | Default para EM410x |
| RF/50 | No | HID lo usa, 82xx no soporta |
| FSK2 | Si (RES3 bit) | Via config, no FSK2a |
| FSK2a | No | HID usa FSK2a, no soportado |

> [!warning] FSK limitado
> Se ha documentado experimentalmente que el bit RES3 habilita FSK, pero es FSK2 (no FSK2a como HID). En un caso practico se intento inyectar un payload Prox con FSK2 y no funciono. Ademas, la tasa de datos sigue siendo RF/64 mientras que HID usa RF/50. **Estado:** observado en comunidad.

### Configuracion del numero de bloques

En un caso practico se logro cambiar entre 2 y 4 bloques de datos via config, pero no se pudo determinar el patron exacto para configurarlo correctamente. **Estado:** observado en comunidad / duda abierta.

---

## Troubleshooting

### Tabla de Problemas y Soluciones

| Problema                                                         | Solucion                                                                                                   |
| ---------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `lf cmdread` no obtiene respuesta del tag                        | Los tags 82xx son "poco atentos". Repetir el comando varias veces                                          |
| Trace se corta a los 230k samples                                | Rate de sampleo LF es 125 kHz. 230k samples = 1.84s. Aumentar samples o usar `lf sniff`                    |
| No se puede determinar tipo de tag                               | Usar `lf cmdread` con comandos de identificacion (`W00011` para 8265, `W00110` para 8268) y verificar plot |
| Password desconocida en 8265                                     | Brute-force con Lua script usando `lf cmdread` en loop                                                     |
| `lf em 410x clone --hts` falla con "Something went wrong"        | Bug en `concatbits` (commit 923e7dce). Usar PR #2663 o downgrade a commit `046488664b`                     |
| `lf hitag hts read` falla con "Read page failed!" en tag 250 kHz | Cambiar frecuencia: `lf conf --freq 250`. El PM3 siempre emite a 125 kHz al escribir.                      |
| Demodulacion inexacta con `data rawdemod`                        | Decodificar manualmente usando `data plot` con grid                                                        |
| Password `1AC4999C` no funciona                                  | La password real es `9AC4999C` (bit addr mal en analisis inicial)                                          |
| Reader rechaza tag 82xx pero acepta T5577                        | Posible deteccion de logon command unico del 82xx vs T55xx                                                 |
| `lf hitag htu list` no funciona                                  | Fix Mergeado tras reporte                                                                                  |
| Cloneo muestra "Something went wrong" pero funciona              | El 8265 falla en pasos intermedios pero eventualmente completa la escritura. Los retries lo solucionan     |
| Bits invertidos al leer multiples bloques                        | Rotacion izquierda de 1 bit por bloque; ultimo bit siempre 1. Posible bug del chip                         |
| Tag 8268 requiere distancia precisa de antena                    | Acoplamiento problematico tipico de Hitag. Probar diferentes distancias                                    |
| `UID Request failed` al escribir                                 | Debug con `hw dbg -4`. Puede ser problema de antena o de version de firmware                               |
| CRC falla en tag 250 kHz                                         | El tag 250 kHz tiene problemas de comunicacion. Usar coil sintonizado a 250 kHz                            |
| `data rawdemod` no maneja PWM                                    | Usar grid y analisis visual manual ("MS Paint")                                                            |

### Debug de errores de escritura

Activar debug extendido:

```
hw dbg -4
```

Ejemplo de salida de debug:

```
[#] RX0 9:80.. err:0 resptime:864 h2:0 h3:0 h4:0 edges:
[#] ab 3f 40 40 3f 40 40 40 40
[#] htS: rxlen...... 9
[#] htS: sizeofrx... 20
[#] htS: response_bit:
[#] 01 00 00 00 00 00 00 00 00
[#] htS: skipping 3 bit SOF
[#] htS: Warning, not all bits of SOF are 1
[!] Something went wrong
```

> [!warning] SOF incompleto
> Si el debug muestra "not all bits of SOF are 1", el tag no esta respondiendo correctamente. Puede ser distancia de antena, interferencia, o firmware incorrecto.

### Downgrade de firmware

Si la version actual tiene bugs, downgradear a un commit conocido funcional:

```bash
git checkout 046488664b4c00320450201267939668b910ec73
make -j
```

(Commit donde Hitag S funcionaba correctamente, septiembre 2024)

---

## Scripts y Herramientas Auxiliares

### Script Lua para brute-force de password

```lua
-- try pass
for _ = 1, #passwords do
 dbg(passwords[_])
 local pcmd =
 'lf cmdread -d 48 -z 112 -o 176 -e W3000 -e S240 -e E336 -s 1024 -c W0S00101' ..
 '000101' ..
 '000000000000000000000000000000000000000000000000' ..
 hexstr2binary(passwords[_])

 -- utils.Sleep(0.1)
 dbg(pcmd)
 core.console(pcmd)
 if core.kbd_enter_pressed() then
 print('aborted by user')
 break
 end
end
```

### Script Python para escritura

```python
def write8265(code:int):
 fix=34-len(bin(code & 0xffffffff))
 print("lf cmdread -d 48 -z 112 -o 176 -e W3000 -e S240 -e E336 -s 1024 -c W0S0000000010100000000000000000000000000000000EW0S0000000101000000000", bin(code>>32).replace('0b',''), "E", sep="")
 print("lf cmdread -d 48 -z 112 -o 176 -e W3000 -e S240 -e E336 -s 1024 -c W0S0000000010110011010110001001001100110011100EW0S0000000101000000000", bin(code>>32).replace('0b',''), "E", sep="")
 print("lf cmdread -d 48 -z 112 -o 176 -e W3000 -e S240 -e E336 -s 1024 -c W0S0000000010100000000000000000000000000000000EW0S0000000101010000000", bin(code&0xffffffff).replace('0b','0'*fix), "E", sep="")
 print("lf cmdread -d 48 -z 112 -o 176 -e W3000 -e S240 -e E336 -s 1024 -c W0S0000000010110011010110001001001100110011100EW0S0000000101010000000", bin(code&0xffffffff).replace('0b','0'*fix), "E", sep="")
```

### Script Python de decodificacion (aportado por comunidad)

Script `decode.py` para extraer bitstreams de capturas `.sr` (Sigrok). Compartido en la comunidad como referencia.

---


---

## Limitaciones Conocidas

### Limitaciones de hardware

- **Sin FSK2a**: Solo FSK2, lo que impede clonacion de HID Prox
- **Sin RF/50**: Solo RF/64, incompatible con HID
- **Acoplamiento problematico en 8268**: Distancia precisa requerida entre tag y antena
- **Coil de 250 kHz**: Tags de 250 kHz requieren coil sintonizado; PM3 emite a 125 kHz al escribir
- **Limite de 127 simbolos** en `lf cmdread`
- **Blocks 44+ no escribibles** en 8678

### Limitaciones de implementacion

- **No hay read opcode conocido** para algunos chips (intencional para evitar deteccion magica)
- **`lf hitag htu list`** tuvo bugs, fixeado
- **Retry logic necesario**: Los tags fallan intermitentemente durante comandos continuos
- **Sniff de respuestas del tag**: El PM3 tiene dificultades para capturar respuestas del tag por la fuerza de modulacion

### Limitaciones de seguridad

- **Password sniffing posible**: Las passwords se transmiten en claro
- **No hay proteccion contra brute-force**: Passwords de 32 bits, pero se puede iterar
- **iKey H7 usa KDF**: Diferente de los clones genericos, mas seguro pero aun Hitag-based

---

## Referencias y PRs

### Pull Requests clave

| PR | Descripcion | Autor |
|----|-------------|-------|
| [#2505](https://github.com/RfidResearchGroup/proxmark3/pull/2505) | Soporte Hitag S / 82xx en \x00PM3IC\x00 | douniwan5788 |
| [#2506](https://github.com/RfidResearchGroup/proxmark3/pull/2506) | Password default `BBDD3399` para 8268 | douniwan5788 |
| [#2663](https://github.com/RfidResearchGroup/proxmark3/pull/2663) | Fix de `concatbits` bug | douniwan5788 |
| Commit `923e7dce` | Commit que introdujo bug en `concatbits` | - |
| Commit `04648866` | Ultimo commit conocido con Hitag S funcional (downgrade) | - |

### Documentacion

| Recurso | URL |
|---------|-----|
| Magic Cards Notes (82xx) | `doc/magic_cards_notes.md` en repo PM3 |
| ID8265 section | [magic_cards_notes.md#id8265](https://github.com/RfidResearchGroup/proxmark3/blob/master/doc/magic_cards_notes.md#id8265) |
| ID-F8268 section | [magic_cards_notes.md#id-f8268](https://github.com/RfidResearchGroup/proxmark3/blob/master/doc/magic_cards_notes.md#id-f8268) |
| HiTag u datasheet | Disponible como `HiTagu.pdf` |
| HiTag S datasheet | Buscar en documentacion NXP |

### Cloners mencionados

| Cloner | Notas |
|--------|-------|
| FURUi V300CD | Cloner blanco. Emite 8265/8268/8278/etc en secuencia |
| Blue cloner SK-658 | Tipo mando a distancia |
| iCopy-X10 (Aikaobei) | Muestra "8268/8278" sin diferenciar |
| CopyKey X5 (Hyctec) | Version con pantalla. Requiere internet para updates |
| CopyKey X100 (Hyctec) | Emite T55xx, EM4x05, 8265, 8268 en una sesion |
| Black USB IDRW-203 | No-HID, usa password `00000000` |
| Super IC/ID replicator | Tipo remote con voz |
| "TV remote" (07CD) | Vende 8211 |

### Crosslinks

- [[Proxmark3]] - Herramienta principal
- [[Hitag]] - Familia de chips NXP similares
- [[EM410x]] - Protocolo emulado por 82xx
- [[T5577]] - Tag LF estandar que los 82xx imitan
- [[LF RFID]] - Tecnologia base
- [[Magic Tags]] - Tags escribibles por bloque
- [[RFID Cloners]] - Dispositivos comerciales
- [[Logic Analyzer]] - Herramienta de analisis

> [!tip] Contribuir
> Si tienes tags 82xx y quieres contribuir:
> 1. Ejecuta `lf search` para identificar tu tag
> 2. Usa los comandos de identificacion para confirmar el tipo
> 3. Reporta resultados, passwords encontradas, y traces a la comunidad
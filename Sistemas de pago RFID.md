---
title: "Sistemas de pago RFID"
aliases:
 - "Payment RFID"
 - "EMV Contactless"
 - "Payment Systems NFC"
 - "Sistemas de Pago RFID"
 - "Vending Machine Cards"
 - "Stored Value Cards RFID"
tags:
 - payment
 - EMV
 - contactless
 - RFID
 - MIFARE-Classic
 - MIFARE-DESFire
 - NTAG
 - Proxmark3
 - value-blocks
 - vending-machines
 - stored-value
 - Nayax
date: 2026-06-08
---

# Sistemas de pago RFID

> [!warning] Uso responsable
> Esta nota documenta investigación defensiva sobre sistemas RFID/NFC, stored value, DRM y modelos de amenaza. No debe usarse para manipular saldos, evadir pagos, clonar credenciales de terceros ni obtener beneficio económico. Las pruebas deben realizarse solo con material propio, laboratorio o autorización explícita.

---

## Tabla de Contenidos

- [[#1. EMV y Contactless Payments]]
- [[#2. Vending Machine Cards - MIFARE Classic]]
- [[#3. Nayax Payment System]]
- [[#4. Stored Value Cards - Análisis de Datos]]
- [[#5. Value Blocks en MIFARE Classic]]
- [[#6. Timestamps en Tarjetas de Pago]]
- [[#7. CafePlusCo / Zouki Payment Cards]]
- [[#8. Liquid Laundromat Cards (NZ)]]
- [[#9. Car Wash Payment Cards]]
- [[#10. Sistemas Específicos por Región]]
- [[#11. Análisis de clonabilidad de Tarjetas de Pago]]
- [[#12. Validación Server-Side y debilidades de stored value client-side]]
- [[#13. Seguridad en Sistemas de Pago NFC]]
- [[#14. Ferramientas y Comandos Proxmark3]]
- [[#15. Troubleshooting]]
- [[#16. Referencias y Recursos]]

---

## 1. EMV y Contactless Payments

> [!info] Contexto
> EMV (Europay, Mastercard, Visa) es el estándar para pagos con chip. La variante contactless (C/CL) permite transacciones por NFC. En discusiones de comunidad se ha señalado que el **downgrade de C/CL a magstripe** es una vía probada para la investigación de estos sistemas.

### Downgrade de Contactless a Magstripe

En discusiones de comunidad se ha documentado que el **downgrade desde C/CL (Contactless) a magstripe** es una técnica testeada. El principio es:

1. Transformar los datos accesibles en la interfaz C/CL
2. Utilizar dichos datos para emular una banda magnética

**Estado:** observado en comunidad.

> [!warning] Aviso Legal
> La investigación de sistemas EMV con fines de clonación o fraude es ilegal. Esta información es exclusivamente para investigación de seguridad y divulgación responsable.

### Simulación de POS (Point of Sale) con Proxmark3

En discusiones de comunidad se ha planteado cómo simular un terminal de punto de venta (POS) con Proxmark3, similar al setup del Payment Village que usa ACR122U.

| Comando/Herramienta | Parámetro | Descripción |
|---|---|---|
| `emv exec` | - | Ejecuta transacciones EMV desde el Proxmark3 |
| ACOS3 | Smart card | Alternativa recomendada para simular sistemas de pago no-EMV |
| MIFARE Classic stored-value | Script propio | Sistema de valor almacenado automatizable sin demasiado trabajo |

**Recomendación documentada en comunidad**: Para pagos que no son específicamente EMV, usar tarjetas **ACOS3** y escribir un script propio. Toda la documentación está disponible públicamente sin NDA.

**Documentación ACOS3**:
- Manual: ACOS3 Reference Manual (descargar desde el sitio oficial de ACS; mirror de tercero omitido)
- SDK: `https://www.acs.com.hk/en/product-lines/10/software-development-kits/`

### Captura de Datos NFC en Terminales de Pago

En discusiones de comunidad se han cuestionado las afirmaciones de Stripe sobre la encriptación NFC:

> [!note] Observación de comunidad
> Stripe afirma que la comunicación NFC de monto y número de tarjeta está encriptada. Sin embargo, capturando un pago rápido en un terminal (no Stripe), se observó **Amount**, **Authorised** y **Track 2 Equivalent Data** en texto claro.
>
> **Estado:** observado en comunidad; captura real sobre un terminal no-Stripe.

> [!tip] Hallazgo Clave
> Los datos NFC en transacciones contactless (Amount, Track 2 Equivalent Data) **no siempre van encriptados** en la comunicación aire-aire, contradiciendo algunas afirmaciones de seguridad de proveedores.

Referencia: `https://stripe.com/resources/more/nfc-security-101-a-guide-for-businesses-using-contactless-payments`

---

## 2. Vending Machine Cards - MIFARE Classic

### Caso práctico: Vending Key Comestero

En un caso práctico se analizó el dump de una llave de vending Comestero (MIFARE Classic 1K).

### Caso práctico: Self-Service Car Wash

En un caso práctico se investigó una tarjeta RFID para un autolavado con MIFARE Classic 1K.

| Aspecto | Detalle |
|---|---|
| Tipo de tarjeta | MIFARE Classic 1K writer copy |
| Herramienta sugerida | MIFARE Classic Tool (Android) + CUID/FUID card |
| Alternativa | Gen2 magic tags con Android |
| Problema encontrado | Sectores 0-1-2 aparecen como "NON existent" |
| Valor almacenado | Posiblemente en Value Blocks en sectores 0-3 |

Una hipótesis técnica planteada es que los **Value Blocks** podrían estar en los Sectores 0-3, ya que todos los sectores aparecían idénticos en la comparación de dumps. **Estado:** hipótesis técnica.

### Caso práctico: Water Vending Machine (Genio)

En un caso práctico se analizó una tarjeta de máquina expendedora de agua con datos en formato Value Block.

**Análisis del Bloque 4**:

```
BLK 4:
0000BF68: credit (big endian BF68 = 49000)
0000BFCC: previous credit
00000064: decrement (64 hex = 100 decimal)
75E5786A: ? (posiblemente ID de la última máquina expendedora usada)
```

**Análisis del Bloque 6 (Value Block estándar)**:

```
BLK 6:
31FFFF7F: value
CE000080: inverse value
31FFFF7F: value (duplicado)
06F906F9: address + inverse address (x2)
```

> [!tip] Identificación de Value Blocks
> El término de búsqueda relevante es **"MIFARE value block"**. El formato estándar de un Value Block es: `value | ~value | value | addr | ~addr | addr | ~addr`. Ver [[#5. Value Blocks en MIFARE Classic]].

**Observación medida**: Tras un uso que retiró 5.5 litros, el valor decrementó de `0x7FFFFF3B` a `0x7FFFFF31` (diferencia de 10). No correspondía a litros, posiblemente un contador de usos máximos. **Estado:** observado experimentalmente; interpretación pendiente de validar.

---

## 3. Nayax Payment System

> [!info] Qué es Nayax
> Nayax es un proveedor de soluciones de pago para máquinas expendedoras no atendidas (car wash, rides para niños, vending). Utiliza lectores circulares amarillos característicos.

### Análisis de la Tarjeta Nayax

| Aspecto | Detalle |
|---|---|
| Tipo de chip | MIFARE Classic 1K Clone |
| Claves | **Todas default** |
| Value Blocks | **Ninguno** |
| Validación | **Server-side** + whitelist por terminal Nayax |
| Marcas en tarjeta | Solo número de tarjeta Nayax, sin otras marcas |

### Comportamiento del Sistema Nayax

- Si la credencial no es reconocida por el lector, retorna: **"Card not on system"**
- Una tarjeta puede funcionar en múltiples sitios si pertenecen al **mismo operador**
- Los números impresos en la tarjeta se ingresan en el **portal web Nayax** para recargar manualmente
- El sistema está **vinculado al backend** — no hay datos significativos en el chip

### Identificación

| Comando | Parámetro | Descripción |
|---|---|---|
| Detección | UID patterns | La identificación es difícil; solo hay bloques `0x00` y claves default |
| Números impresos | - | No tienen referencia en la memoria del chip; son para recarga manual web |

> [!warning] Dificultad de Identificación
> En discusiones de comunidad se ha planteado la necesidad de una forma fiable de identificar las tarjetas Nayax. La conclusión documentada es que, al ser básicamente un MIFARE Classic con bloques vacíos y claves default, la única pista serían patrones de UID. Los números impresos no aparecen en la memoria de la tarjeta.
>
> **Estado:** observado en comunidad; método de identificación pendiente de validar.

---

## 4. Stored Value Cards - Análisis de Datos

### Ring Buffers y Anti-Tearing

En discusiones de comunidad se han documentado los principios de almacenamiento de valor en tarjetas RFID:

> [!info] Conceptos Clave
> - **Ring Buffer / Circular Buffer**: Los datos se rotan entre múltiples bloques para distribuir el desgaste
> - **Anti-tearing**: Duplicación de valores para proteger contra escrituras fallidas
> - **Confusion and Diffusion**: Los cambios menores en entrada producen grandes cambios en salida (posible encriptación AES/3DES)

#### Mecanismo de Increment/Decrement

Ejemplo de implementación simple:

```
- Dos bloques "increment" (cargas)
- Dos bloques "decrement" (gastos)
- Balance = valor más alto de loads - valor más alto de spends
- Si un bloque falla en escritura, el otro sigue siendo válido
```

#### Mecanismo de Odometer

```
- 4-8 bloques siempre incrementando
- El bloque "activo" es el de valor más alto
- El siguiente valor se escribe al siguiente bloque
- Si falla la escritura, se pasa al siguiente
- El valor correcto es siempre el más alto
```

### Caso práctico: Análisis del Sistema Lyn

En un caso práctico se investigó una tarjeta donde el valor NO está almacenado como Value Blocks estándar.

**Observaciones**:

| Estado | Row 6 | Row 8 | Diferencia |
|---|---|---|---|
| Inicializado (100) | Igual a Row 8 | Igual a Row 6 | Idénticos |
| Tras 1 uso (valor 70) | Actualizado | Sin cambio | Solo Row 6 cambió |
| Tras múltiples usos (valor 40) | Actualizado | Actualizado | Ambos cambiaron, iguales entre sí |

**Hipótesis:**

```
Estructura propuesta del bloque:
 - 2 bytes: contador
 - 14 bytes: valor encriptado con AES (bloque AES = 16 bytes = bloque MIFARE)

Mecanismo:
 1. Periódicamente, bloque 6 se copia a bloque 8 (wear leveling)
 2. Si el contador en bloque 8 > contador en bloque 6, usar bloque 8
 3. El contador indica el valor "más actual"
```

> [!tip] Posible Encriptación
> Una hipótesis técnica planteada es que el tamaño de bloque AES (16 bytes) coincide con el tamaño de bloque MIFARE (16 bytes), lo que sería un ajuste perfecto. Alternativamente, podrían ser dos bloques 3DES. Los datos muestran principios de **confusion and diffusion**: cambios menores en el valor producen cambios extensos en los bytes almacenados.
>
> **Estado:** hipótesis técnica; pendiente de validar.

---

## 5. Value Blocks en MIFARE Classic

### Formato Estándar

Referencia: NXP MF1S50YYX V1 Datasheet, sección 8.6.2.1

```
Byte: 0 1 2 3 | 4 5 6 7 | 8 9 10 11 | 12 13 14 15
 [ value ] [ ~value ] [ value ] [ addr ~a a ~a]
```

| Campo | Bytes | Descripción |
|---|---|---|
| Value | 0-3 | Valor almacenado (signed 32-bit) |
| ~Value (inverso) | 4-7 | Complemento bit a bit del valor |
| Value (copia) | 8-11 | Copia del valor |
| Address | 12 | Dirección del value block |
| ~Address | 13 | Complemento de la dirección |
| Address (copia) | 14 | Copia de la dirección |
| ~Address (copia) | 15 | Complemento de la dirección |

### Identificación Visual

> [!tip] MIFARE Classic Tool (MCT)
> En discusiones de comunidad se recomienda **MIFARE Classic Tool (Android)** ya que tiene una interfaz amigable que **resalta en amarillo** los bytes que son parte de un Value Block.

### Value Blocks como Contadores Decrecientes

En el análisis de la tarjeta de lavandería se identificó que los bloques `0x80`, `0x90` y `0xA0` son tres Value Blocks funcionando como **down counter** (contador decreciente). La dirección pasó de `0x0A` a `0x09`, con valor `01F4` (500). **Estado:** observado experimentalmente.

> [!info] Wear Leveling con Value Blocks
> Razón para usar 3 Value Blocks: **wear leveling**. Escribir en 3 bloques diferentes proporciona mayor longevidad a la tarjeta. El bloque activo puede determinarse por `transaction_counter % 3`.

---

## 6. Timestamps en Tarjetas de Pago

### Formato MS-DOS 32-bit 

**Descubrimiento**: Las tarjetas de lavandería italianas usan timestamps en formato **MS-DOS 32-bit**, almacenados en **little-endian**.

#### Estructura del Timestamp

```
Time Word (16 bits, little-endian):
 Bits 15-11: Hour (0-23)
 Bits 10-5: Minute (0-59)
 Bits 4-0: Second/2 (granularidad de 2 segundos)

Date Word (16 bits, little-endian):
 Bits 15-9: Year (offset desde 2000 o 1980 según sistema)
 Bits 8-5: Month (1-12)
 Bits 4-0: Day (1-31)
```

#### Script de Decodificación

```python
import datetime

def decode_custom_ts(b0, b1, b2, b3, base_year=2000):
 time = b0 | (b1 << 8) # little-endian time word
 date = b2 | (b3 << 8) # little-endian date word
 year = base_year + ((date >> 9) & 0x7F)
 month = (date >> 5) & 0x0F
 day = date & 0x1F
 hour = (time >> 11) & 0x1F
 minute= (time >> 5) & 0x3F
 second= (time & 0x1F) * 2 # 2-second granularity
 return datetime.datetime(year, month, day, hour, minute, second)
```

#### Ejemplo de Decodificación

```
Entrada: 4C BE 32 33
Time: 0xBE4C (little-endian) -> Hour: 23, Min: 50, Sec: 24
Date: 0x3332 (little-endian) -> Year: 2025, Month: 9, Day: 18
Resultado: 2025-09-18 23:50:24
```

#### Tabla de Transacciones Decodificadas

| Bytes Raw | Fecha/Hora Decodificada | Counter | CRC |
|---|---|---|---|
| `4C BE 32 33` | 2025-09-18 23:50:24 | `0C` | `A7` |
| `1C BE 32 33` | 2025-09-18 23:48:56 | `0B` | `DC` |
| `E3 9E 48 32` | 2025-02-08 19:55:06 | `0A` | `75` |
| `69 9D 48 32` | 2025-02-08 19:43:18 | `09` | `18` |
| `0D 7E 62 31` | 2024-11-02 15:48:26 | `08` | `B0` |
| `65 6C 23 2B` | 2021-09-03 13:35:10 | `07` | `13` |

### Timestamp en Car Wash Cards

En un caso práctico se documentó la descomposición exacta del formato de timestamp en las tarjetas de car wash:

```
Ejemplo: 47 5F 09 0D
-- endian swap: 0D 09 5F 47
-- bin: 00001101 00001001 01011111 01000111

Bit layout:
00001 10100 01001 01 01111 10100011 1
^^^^^ ^^^^^ ^^^^^ ^^ ^^^^^ ^^^^^^^^ ^
 | | | | | | |
 | | | | | | +-- day: 7
 | | | | | +-------- minute: 40 (no, re-interpretar)
 | | | | +--------------- hora: 9
 | | | +-------------------- tipo operación: 00=emisión, 01=debit, 10=credit
 | | +------------------------ mes: 10
 | +------------------------------ año: 15 -> + 2010 = 2025
 +------------------------------------ siempre 00001
```

| Campo | Bits | Descripción |
|---|---|---|
| Header | 5 bits superiores | Siempre `00001` |
| Year | 7 bits | Offset desde 2010 |
| Month | 4 bits | Mes (1-12) |
| Operation Type | 2 bits | `00` = emisión, `01` = débito, `10` = crédito, `11` = desconocido |
| Hour | 5 bits | Hora del día |
| Minute | 6 bits | Minuto |
| Day | 5 bits | Día del mes |

### Formato Alternativo

En otro análisis se estudiaron los bloques `0x0A0` y `0x0A4` donde los valores se incrementan con el uso de la tarjeta. Se observó que el cambio es mayor en el byte menos significativo y decrece hacia los bytes más significativos, sugiriendo que representan una única cantidad. **Estado:** observado experimentalmente; interpretación pendiente de validar.

Ejemplo de análisis:

```
0x0A4: 32 16 D6 A0 54
0x0A0: 32 16 D7 D1 4E

Observaciones:
- Tratando como un número único, el valor incrementa con el uso
- El cambio es mayor en bytes derechos (LSB)
- Sugiere representación de una cantidad única (posiblemente tiempo)
- Primer byte 0x32 -> 7 bits superiores = 0x19 = 25 (posiblemente año 2025)
```

---

## 7. CafePlusCo / Zouki Payment Cards

> [!warning] Uso responsable
> Análisis de seguridad. Solo sobre hardware/credenciales propios o con autorización; sobre sistemas ajenos es ilegal.

### Investigación Colaborativa

> [!info] Contexto
> En un caso práctico se investigaron las tarjetas de pago de cafetería de Zouki (`zouki.com.au/loyalty-cards/`) encontradas en Australia.

### Hallazgos Técnicos

| Aspecto | Detalle |
|---|---|
| Tipo de chip | MIFARE Classic |
| Claves B | MAD default B key + EV1 keys |
| Clave A | Generada y reutilizada (posiblemente estática entre tarjetas) |
| Sectores con datos | Solo 2 sectores con claves no-default (los únicos con datos reales) |
| Sectores vacíos | Resto completamente vacíos |
| Value Blocks | Por confirmar — potencialmente crítico si existen |

### Proceso de Verificación de Claves Estáticas

**Plan de acción documentado**:

1. Obtener una segunda tarjeta de pago
2. Comparar si la **Key A es idéntica** entre tarjetas
3. Si es estática, agregarla al diccionario `mfc_default_keys.dic`

### Herramientas Recomendadas

| Comando/Herramienta | Parámetro | Descripción |
|---|---|---|
| MIFARE Classic Tool | Android NFC | App de Ikarus para lectura/escritura con interfaz amigable |
| Chameleon | Dictionary mode | Verificar claves contra varias tarjetas propias |
| `mfc_default_keys.dic` | Diccionario PM3 | Archivo de claves default en Proxmark3 |

> [!warning] Hallazgo Crítico de Seguridad
> Se ha observado que las tarjetas de acceso del mismo sistema son DESFire (más seguras) e implementaron seguridad reforzada **después de un incidente de malware**. Sin embargo, el sistema de pagos MIFARE Classic parece haber sido **pasado por alto** o se confía en validación server-side.
>
> **Estado:** observado en comunidad.

### Verificación de Value Blocks

Una duda abierta relevante, desde la óptica del análisis de seguridad, es si los sectores contenían Value Blocks. Si el saldo residiera en Value Blocks client-side sin validación server-side, el valor declarado por la tarjeta no sería de confianza: esto constituye una **debilidad de diseño** (claves estáticas + saldo no validado en servidor) y un riesgo para el operador. El interés aquí es caracterizar esa debilidad, no derivar un procedimiento para alterar el saldo. **Estado:** duda abierta de seguridad; pendiente de validar.

### Resultado Final

Se obtuvo una segunda tarjeta y se confirmó que las **claves de acceso son las mismas** entre ambas tarjetas. Esto confirma que las claves son estáticas y candidatas para el diccionario público. **Estado:** confirmado experimentalmente.

### Proceso de Contribución al Diccionario PM3

Flujo documentado para contribuir:

1. Fork al repositorio Proxmark3 a un nuevo Branch
2. Agregar la clave como un nuevo Commit
3. Crear un Pull Request para mergear de vuelta a Master
4. Archivo destino: `https://github.com/RfidResearchGroup/proxmark3/blob/master/client/dictionaries/mfc_default_keys.dic`

### Análisis del Coffee Price

En un caso práctico se documentó un dump que reflejaba la simplicidad del sistema. El café costó **30 unidades** (Euro Cents = 0.30 EUR).

---

## 8. Liquid Laundromat Cards (NZ)

### Descubrimiento

| Aspecto | Detalle |
|---|---|
| Nombre | "Liquid Card" |
| Ubicación | Liquid Laundromats en Nueva Zelanda |
| Web | `https://liquidlaundromats.com/nz/`, `https://myliquid.co.nz/` |

### Caso práctico: Análisis de Stored Value Laundry Card

En un caso práctico se analizó una tarjeta de lavandería con stored value, enfocándose en el registro de transacciones en bloque `0x60`.

#### Estructura del Registro de Transacción (4 bytes iniciales)

| Bytes | Campo | Formato |
|---|---|---|
| 0-1 | Time | Little-endian, formato MS-DOS time |
| 2-3 | Date | Little-endian, formato MS-DOS date |
| Byte 4-12 | Datos variables | Counter, CRC, etc. |

#### Estructura de Bloques de Valor (0x80, 0x90, 0xA0)

| Bloque | Función |
|---|---|
| `0x80` | Value Block (current value + checksum bytes 5-10) |
| `0x90` | Value Block (previous value + checksum bytes 5-10) |
| `0xA0` | Value Block (wear leveling) |

#### Checksum

Se identificó que el CRC utilizado es el **MIFARE MAD CRC**. **Estado:** observado experimentalmente.

Referencia: `https://www.nxp.com/docs/en/application-note/AN10787.pdf`

> [!tip] MAD CRC
> El checksum en estos sistemas de lavandería usa el mismo algoritmo CRC que el MIFARE Application Directory (MAD). Esto es un indicador de que el sistema fue implementado siguiendo las guías de NXP.

#### Transaction Counter

- Byte 13 (o byte 4 del registro): Contador de transacciones
- Incrementa +1 en cada acción sobre la tarjeta
- Posible fórmula para selection de Value Block: `transaction_counter % 3`

### Caso práctico: Custom RFID Reader

En un caso práctico se modificó un lector RFID **HackerBoxes #0117** para leer y mostrar los datos de la tarjeta de lavandería en un display, creando un lector portátil dedicado.

---

## 9. Car Wash Payment Cards

### Caso práctico: Análisis Completo de tarjeta de car wash

#### Estructura del Sector 1, Bloques 0-2

**Mapping completo de bytes** (documentado en un caso práctico):

| Bytes | Campo | Descripción |
|---|---|---|
| 0-1 | Operation Counter | Contador de operaciones |
| 2-3 | Total Amount Ever Loaded | Monto total histórico cargado en la tarjeta |
| 4 | Caution | Depósito/garantía |
| 5-6 | Current Credit | Saldo actual en centavos (little-endian) |
| 7-10 | Timestamp + Operation Type | Ver formato de timestamp arriba |
| 11-12 | Fidelity Points | Puntos de fidelidad |
| 13-14 | Last Operation Amount | Monto de la última transacción en centavos (little-endian) |
| 15 | Checksum | Verificación de integridad |

#### Formato de Timestamp Detallado

```
47 5F 09 0D (raw bytes)
0D 09 5F 47 (endian swap)

Binary: 00001 1010001 0010 10 10111 11000111
 ^^^^^ ^^^^^^^ ^^^^ ^^ ^^^^^ ^^^^^^^
 fixed year+2010 month type hour minute+day
```

| Campo | Bits | Valores |
|---|---|---|
| Header | 5 bits | Siempre `00001` |
| Año | 7 bits | Offset desde 2010 |
| Mes | 4 bits | 1-12 |
| Tipo operación | 2 bits | `00` = emisión, `01` = débito, `10` = crédito |
| Hora | 5 bits | 0-23 |
| Minuto | 6 bits | 0-59 |
| Día | 5 bits | 1-31 |

> [!tip] Alternancia de Bloques
> La razón por la que la transacción anterior alterna entre Bloques 1 y 2 es un mecanismo de **double buffering**. La transacción actual se escribe en un bloque, y la anterior se mantiene en el otro, rotando para permitir rollback en caso de escritura fallida.

#### Ejemplo de Dump con Múltiples Transacciones

```
** Debit 2.00 on 09.10.25 at 07:40 **
12 00 77 01 00 E2 04 49 9F 07 0D 00 03 C8 00 58
11 00 77 01 00 AA 05 48 5F 50 0B 00 00 64 00 BF
12 00 77 01 00 E2 04 49 9F 07 0D 00 03 C8 00 58

** Credit 1.00 on 08.10.25 at 16:25 **
11 00 77 01 00 AA 05 48 5F 50 0B 00 00 64 00 BF
11 00 77 01 00 AA 05 48 5F 50 0B 00 00 64 00 BF
10 00 6D 01 00 46 05 48 5F EE 0D 00 00 32 00 BE

** Credit 0.50 on 08.10.25 at 14:47 **
10 00 6D 01 00 46 05 48 5F EE 0D 00 00 32 00 BE
0F 00 68 01 00 14 05 48 5F CE 0D 00 00 F4 01 29
10 00 6D 01 00 46 05 48 5F EE 0D 00 00 32 00 BE
```

#### Sector 0 (Inmutable - Posible XOR Key)

```
1D 9A 17 77 E7 08 04 00 62 63 64 65 66 67 68 69
61 03 01 03 00 01 00 00 00 00 00 42 00 B0 04 80
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
```

> [!warning] Checksum Pendiente
> El cálculo del checksum (byte 15) quedó sin documentar, planteado como ejercicio pendiente para el lector.
>
> **Estado:** duda abierta; algoritmo del checksum pendiente de determinar.

---

## 10. Sistemas Específicos por Región

### WAON Card (Japón)

| Aspecto | Detalle |
|---|---|
| Tipo | Felica |
| Uso | Tarjeta prepago stored value en tiendas selectas de Japón |
| Origen | Arcade (edición limitada) |
| Requisito | Pre-registro obligatorio antes de obtenerla |

> [!info] WAON
> Originalmente pensada como tarjeta de transporte público, resultó ser una tarjeta prepago para compras en tiendas asociadas. Usa tecnología **FeliCa** (Sony), no MIFARE.

### Loca Card (Corea)

Se ha anotado como pista de investigación conseguir una **Loca Card** coreana para análisis. **Estado:** pendiente de análisis.

### IHGE / Straubtec / Fuchs Elektronik (Europeo)

En un caso práctico se analizó este sistema:

| Aspecto | Detalle |
|---|---|
| Chip | Hitag (posiblemente) |
| Encriptación | Sí — basada en UID de la tarjeta |
| Clonación | No funciona en tarjeta con UID diferente |
| Época de diseño | ~2010 |
| Seguridad | Relativamente seguro para su edad |

> [!tip] Sistema con Encriptación por UID
> La escritura a una tarjeta con UID diferente falla, indicando que el sistema usa encriptación o scrambling basado en el UID. No se pudo obtener el firmware del lector (demasiado caro), lo que limita el análisis.
>
> **Estado:** observado experimentalmente; mecanismo exacto pendiente de validar.

### Nespresso Boutique Cards (Australia)

| Hallazgo                                                                             |
| ------------------------------------------------------------------------------------ |
| Reporte inicial: Nespresso Australia usa **NTAG213** en lugar de MFU                  |
| Corrección posterior: en realidad es **MIFARE Classic**                              |
| La tarjeta entregada era solo **barcode** — la cafetería no estaba actualizada a tap  |

**Estado:** observado en comunidad; clasificación del chip corregida tras nueva inspección.

### Alipay Tap (China)

Dudas abiertas planteadas en comunidad sobre el funcionamiento de Alipay Tap:
- Cómo funciona el modo tap
- Si el lector es un tag NFC o un reader
- Cómo los dispositivos cliente responden sin configuración previa

**Estado:** dudas abiertas; pendiente de investigar.

---

## 11. Análisis de clonabilidad de Tarjetas de Pago

### Métodos para Android

| Método | Requisito | Notas                                        |
|---|---|---|
| Gen2 Magic Tags | Android + NFC | Funciona con tags gen2                       |
| CUID / FUID cards | Android + MIFARE Classic Tool | Método recomendado                           |
| MIFARE Classic Tool | App de Ikarus (ikarus23) | Interfaz visual con Value Blocks en amarillo |

### Limitaciones de Clonación

> [!warning] Factores que Impiden la Clonación
> 1. **Encriptación por UID**: Sistemas como IHGE/Straubtec derivan claves del UID — una tarjeta con UID diferente no funcionará
> 2. **Validación Server-Side**: Sistemas como Nayax verifican contra servidor
> 3. **Whitelist por Terminal**: Algunos sistemas solo aceptan tarjetas registradas en terminales específicas
> 4. **CRC/Checksum**: Modificar datos sin recalcular el checksum invalida la tarjeta

### Analizando la estructura de Dumps

En un caso práctico se analizó un dump MIFARE Classic 1K para localizar los offsets de wallet y timestamps y caracterizar la estructura de datos. El interés es defensivo: entender qué campos residen client-side y qué tan dependiente es el sistema de la validación server-side.

> [!info] Implicación defensiva
> Que los offsets de wallet, contadores y serial sean localizables y editables client-side evidencia que el saldo no debe residir manipulable en la tarjeta sin validación criptográfica/server-side. En discusiones de comunidad se ha señalado que MIFARE Classic no está pensado para pagos: su uso como stored value sin respaldo en backend es por sí mismo la debilidad. El análisis se redirige hacia el modelo de amenaza del transporte público.

---

## 12. Validación Server-Side y debilidades de stored value client-side

### Clasificación de Sistemas por Nivel de Seguridad

| Nivel | Sistema | Características |
|---|---|---|
| **Bajo** | CafePlusCo/Zouki | MFC, claves estáticas, posibles Value Blocks sin validación server |
| **Bajo** | Car Wash (Italia) | MFC, claves débiles, datos en sector único, checksum pero sin UID binding |
| **Medio** | Nayax | MFC pero server-side + whitelist por terminal |
| **Medio** | Lyn | Datos posiblemente encriptados con AES, ring buffer anti-tearing |
| **Alto** | IHGE/Straubtec | Encriptación basada en UID, scrambling, diseño legacy pero efectivo |
| **Alto** | EMV | Estándar financiero con múltiples capas de seguridad |

### Indicadores de Validación Server-Side

1. **No hay Value Blocks** en la tarjeta (ej: Nayax)
2. **Latencia notable** al usar la tarjeta (comunicación con servidor)
3. **La tarjeta no funciona** en terminales de otros operadores
4. **Mensaje "Card not on system"** al usar en terminal no registrada
5. **Todos los bloques están vacíos** excepto bloque 0 (UID/manufacturer)

> [!info] Riesgo de confiar en validación client-side
> Lección de diseño: cuando el saldo reside en Value Blocks client-side y no hay validación server-side ni binding criptográfico, el valor declarado por la tarjeta no es de confianza. El caso límite —terminales que liquidan ese saldo (p. ej. devolviendo efectivo)— amplifica el riesgo para el operador. La implicación defensiva es que el saldo y su consumo deben validarse y liquidarse contra el backend, no contra lo que afirma la tarjeta. Es la combinación que conviene auditar al evaluar la seguridad de un sistema de stored value.

---

## 13. Seguridad en Sistemas de Pago NFC

### Stripe y la Encriptación NFC

En un caso práctico se realizó una captura real de una transacción NFC de pago y se encontró que:

- **Amount** (monto): en claro
- **Authorised**: en claro
- **Track 2 Equivalent Data**: en claro

Esto contradice las afirmaciones de Stripe sobre la encriptación de la comunicación NFC. Como referencia adicional, el caso de gentilkiwi correspondió a un ataque por CT (Contact) en lugar de CL (Contactless): `https://x.com/gentilkiwi/status/1976029001367146865`

**Estado:** observado experimentalmente.

> [!warning] Realidad de la Seguridad NFC en Pagos
> La comunicación NFC aire-aire en transacciones de pago puede transmitir datos sensibles sin encriptación. La seguridad real depende de las capas superiores del protocolo EMV, no de la protección del canal NFC en sí.

---

## 14. Herramientas y Comandos Proxmark3

### Comandos Relevantes para Payment Cards

| Comando | Parámetro | Descripción |
|---|---|---|
| `hf mf autopwn` | - | Ataque automatizado contra MIFARE Classic |
| `hf mf dump` | - | Dump completo de todas las claves y datos MIFARE Classic |
| `hf mf read` | - | Lectura de bloques específicos |
| `hf mf wrbl` | - | Escritura de bloque individual |
| `emv exec` | - | Ejecución de transacciones EMV |
| `hf search` | - | Búsqueda automática de tipo de tarjeta |
| `hf mf keylist` | - | Gestión de listas de claves |

### Diccionarios de Claves

| Archivo | Ubicación | Descripción |
|---|---|---|
| `mfc_default_keys.dic` | `client/dictionaries/` | Diccionario principal de claves MIFARE Classic |
| MAD B key | Incluido | MAD B key para MIFARE Application Directory |
| EV1 keys | Incluido | Claves EV1 para MIFARE Classic EV1 |

### Flujo de Contribución de Claves al Diccionario

```
1. Fork repo proxmark3
2. Crear nuevo branch
3. Agregar clave al archivo client/dictionaries/mfc_default_keys.dic
4. Commit con descripción de la fuente del sistema
5. Crear Pull Request a master
6. URL: https://github.com/RfidResearchGroup/proxmark3/blob/master/client/dictionaries/mfc_default_keys.dic
```

### Herramientas Externas Recomendadas

| Herramienta | Plataforma | Uso |
|---|---|---|
| MIFARE Classic Tool (MCT) | Android | Lectura/escritura visual con Value Blocks resaltados |
| Chameleon | Hardware | Verificación de claves contra múltiples tarjetas |
| ACOS3 SDK | Multiplataforma | Desarrollo de sistemas de pago simulados |
| HackerBoxes #0117 RFID Reader | Hardware | Lector personalizable para lectura de campo |

---

## 15. Troubleshooting

### Problemas y Soluciones

| Problema                                                         | Solución                                                                                                                                                               |
| ---------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Sectores 0-3 aparecen como "NON existent"**                    | Los Value Blocks pueden estar en estos sectores. Intentar leer con autenticación correcta usando claves MAD/EV1                                                        |
| **No se localizan los Value Blocks de saldo en el dump**         | Verificar en qué sector residen los Value Blocks. Usar MCT para identificar bloques con datos vs bloques vacíos. (Nota: alterar el saldo client-side sin validación server-side es abuso; aquí el objetivo es caracterizar dónde y cómo se almacena el valor)                                              |
| **Todos los sectores parecen idénticos en dump**                 | Comparar bloque por bloque en hex. Los Value Blocks pueden tener formato no estándar. Usar MCT que resalta Value Blocks en amarillo                                    |
| **Clonación falla en tarjeta con UID diferente**                 | El sistema puede usar encriptación basada en UID. Necesita FUID (Fixed UID) card o gen1/gen2 magic tag que permita cambiar bloque 0                                    |
| **"Card not on system" en lector**                               | El sistema usa validación server-side con whitelist. La tarjeta debe estar registrada en ese terminal específico                                                       |
| **No se puede identificar el tipo de tarjeta**                   | Usar `hf search` para detectar automáticamente. Nayax cards son MFC con bloques vacíos y claves default — solo UID patterns pueden identificarlas                      |
| **Timestamp no coincide con hora real**                          | Verificar offset de la máquina (ej: +7 horas). El timestamp registrado es el del lector, no del Proxmark3 ni del momento del dump                                      |
| **No se entiende el formato de datos**                           | Verificar si es Value Block estándar (ver datasheet NXP sección 8.6.2.1). Si no lo es, buscar ring buffers, contadores de desgaste, o datos encriptados con AES/3DES   |
| **Checksum/CRC desconocido**                                     | Probar MIFARE MAD CRC (AN10787). El CRC MAD es común en sistemas que siguen guías NXP                                                                                  |
| **Datos cambian entre bloques sin sentido**                      | Buscar mecanismos de anti-tearing: ring buffers, counters, duplicación de datos. El bloque "activo" suele ser el de counter más alto                                   |
| **Dump diff muestra cambios en bloque que no parece relevante**  | Analizar si es un timestamp, un contador de uso, o un ID de máquina. Los cambios pequeños pueden ser contadores de transacciones                                       |
| **No se puede obtener una segunda tarjeta para comparar claves** | Adquirir o registrar una segunda tarjeta propia por los medios habituales y comparar las claves entre ambas tarjetas propias |

### Procedimiento de Debugging para Nuevos Sistemas de Pago

> [!tip] Pasos Recomendados
> 1. Identificar tipo de chip con `hf search`
> 2. Intentar dump con claves default
> 3. Si fallan claves default, probar diccionario `mfc_default_keys.dic`
> 4. Analizar bloques con datos vs vacíos
> 5. Verificar si hay Value Blocks estándar (MCT muestra en amarillo)
> 6. Si no hay Value Blocks, buscar formatos custom (ring buffers, counters)
> 7. Realizar múltiples dumps en diferentes estados (antes/después de usar)
> 8. Comparar dumps para identificar campos cambiantes
> 9. Probar decodificación de timestamps (MS-DOS format, custom bit fields)
> 10. Verificar CRC con MAD CRC (AN10787)
> 11. Determinar si hay validación server-side (probar en terminal diferente)

---

## 16. Referencias y Recursos

### Datasheets y Application Notes

| Documento | URL/Referencia | Uso |
|---|---|---|
| NXP MF1S50YYX V1 Datasheet | Sección 8.6.2.1 | Formato de Value Blocks |
| NXP AN10787 | `https://www.nxp.com/docs/en/application-note/AN10787.pdf` | MIFARE MAD CRC |
| ACOS3 Reference Manual | Sitio oficial de ACS (mirror de tercero omitido) | Desarrollo de sistemas de pago simulados |
| ACS SDK | `https://www.acs.com.hk/en/product-lines/10/software-development-kits/` | SDK para smart cards |
| MS-DOS 32-bit Time Format | `https://learn.microsoft.com/en-us/cpp/c-runtime-library/32-bit-windows-time-date-formats` | Decodificación de timestamps |
| Wikipedia: Circular Buffer | `https://en.wikipedia.org/wiki/Circular_buffer` | Ring buffers en stored value |
| Wikipedia: Confusion and Diffusion | `https://en.wikipedia.org/wiki/Confusion_and_diffusion` | Principios de encriptación |

### Repositorios y Herramientas

| Recurso | URL |
|---|---|
| \x00PM3IC\x00 Firmware | `https://github.com/RfidResearchGroup/proxmark3` |
| MFC Default Keys Dictionary | `https://github.com/RfidResearchGroup/proxmark3/blob/master/client/dictionaries/mfc_default_keys.dic` |
| Zouki Loyalty Cards | `https://zouki.com.au/loyalty-cards/` |
| Liquid Laundromats NZ | `https://liquidlaundromats.com/nz/` / `https://myliquid.co.nz/` |
| Stripe NFC Security 101 | `https://stripe.com/resources/more/nfc-security-101-a-guide-for-businesses-using-contactless-payments` |

### Crosslinks

- [[MIFARE Classic]] - Tecnología base de la mayoría de sistemas analizados
- [[MIFARE DESFire]] - Usado en tarjetas de acceso del sistema Zouki
- [[NTAG213]] - Usado en Nespresso Australia (inicialmente confundido con MFU)
- [[FeliCa]] - Tecnología de la WAON Card japonesa
- [[Value Blocks MIFARE]] - Formato de almacenamiento de valor
- [[EMV Contactless]] - Estándar de pagos NFC
- [[Proxmark3 Comandos]] - Referencia de comandos
- [[MIFARE Classic Tool]] - App Android para lectura/escritura
- [[Magic Tags]] - Gen1, Gen2, Gen3, CUID, FUID para clonación
- [[Nayax Systems]] - Proveedor de soluciones de pago vending
- [[Stored Value Cards]] - Tarjetas de valor almacenado
- [[Anti-Tearing Mechanisms]] - Protección contra escrituras fallidas
- [[Ring Buffers]] - Buffers circulares para wear leveling
- [[MAD CRC]] - Checksum del MIFARE Application Directory
- [[Timestamps RFID]] - Formatos de fecha/hora en tarjetas RFID
- [[Public Transport Cards]] - relacionado para tarjetas de transporte

---

> [!info] Notas
> Esta nota cubre principalmente sistemas de pago basados en MIFARE Classic con stored value (vending, lavanderías, car wash). Las discusiones se centran en el análisis de datos de dumps, identificación de formatos de Value Blocks, timestamps y checksums. La comunidad enfatiza la investigación ética y la divulgación responsable de vulnerabilidades.

> [!warning] Disclaimer
> Toda la información documentada aquí es para propósitos de investigación de seguridad y educación únicamente. La manipulación de sistemas de pago para obtener beneficio económico es ilegal. Quienes identificaron vulnerabilidades (ej: en el caso Zouki) buscaron canales de divulgación responsable.
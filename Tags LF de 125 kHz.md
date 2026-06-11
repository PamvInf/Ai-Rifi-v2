---
title: "Tags LF de 125 kHz"
aliases:
 - LF RFID
 - 125kHz
 - Low Frequency RFID
 - LF Tags
tags:
 - 125kHz
 - LF
 - RFID
 - Proxmark3
date: 2026-06-08
---

# Tags LF de 125 kHz

> [!warning] Uso responsable
> Esta nota documenta investigación de seguridad, análisis técnico y modelos de amenaza sobre sistemas RFID/NFC/PACS. Úsala solo en laboratorio, hardware propio o entornos con autorización explícita. No debe aplicarse sobre sistemas ajenos, activos o en producción.

---

## Tabla de Contenidos

- [[#1. Tipos de Chips LF y Deteccion]]
- [[#2. Comandos Proxmark3 para LF - Referencia Rapida]]
- [[#3. Clonacion de Tags EM410x]]
- [[#4. Clonacion de Tags HID]]
- [[#5. Tags T55xx - Configuracion y Dump]]
- [[#6. Tags EM4x50 - Password y Lectura]]
- [[#7. Tags Indala]]
- [[#8. Hitag Family (Hitag 1/S, Hitag 2, Hitag Micro)]]
- [[#9. Cotag]]
- [[#10. PCF7931 / PCF7935]]
- [[#11. Deteccion Anti-Clon - Por que es Insuficiente]]
- [[#12. Sniffing LF - Captura y Analisis de Senales]]
- [[#13. Wiegand Encoding]]
- [[#14. Antenas LF - Sintonizacion y Hardware]]
- [[#15. lf config - Configuracion de Muestreo LF]]
- [[#16. Deteccion de Tags Desconocidos]]
- [[#17. Tags Especificos por Aplicacion]]
- [[#18. Troubleshooting - Problemas y Soluciones]]
- [[#19. Configuracion de Bloque 0 T55xx]]
- [[#20. Recomendaciones de Compras y Tags]]
- [[#21. Conceptos Fundamentales LF RFID]]
- [[#22. Herramientas Adicionales y Hardware]]
- [[#23. Diseño de Antenas LF]]
- [[#24. Q Factor y Sintonizacion de Antena]]

---

## 1. Tipos de Chips LF y Deteccion

### 1.1 Chips Comunes en 125 kHz

| Chip | Tipo | Modulacion | Grabable | Notas |
|------|------|-----------|----------|-------|
| EM4100 | Read-only | ASK Manchester | No | Solo broadcastea ID |
| EM4305 | Read-write | ASK Manchester | Si | Version escribible del EM4100 |
| EM4x50 | Read-write | ASK Manchester | Si | Soporta password |
| T5577 | Read-write | Multiple | Si | Configurable, emula muchos formatos |
| T5200 | Read-write | Multiple | Si | Clone T5577, mas barato |
| HID Prox | Read-only | ASK/FSK | No | Formato propietario HID |
| Indala | Read-only | PSK | No | Formato propietario (ahora HID) |
| Hitag 1/S | Read-write | ASK | Si | Familia Hitag |
| Hitag 2 | Read-write | ASK | Si | Criptografia, complejo |
| Hitag Micro (8265) | Read-write | ASK | Si | Detectado como Hitag u |
| PCF7931/35 | Read-write | ASK | Si | NXP, password 56/128 bit |
| Cotag | Read-only | Especial | No | Protocolo propietario, no T5577 |

> [!info] Deteccion con `lf search`
> El comando `lf search` intenta autodetectar el tipo de tag. Sin embargo, los falsos positivos son posibles. Siempre verificar con comandos especificos del chip detectado.

> [!warning] Falsos Positivos
> La salida de `lf search` incluye "Note: False Positives ARE possible". Un tag mal posicionado puede generar detecciones erroneas (ej: detectar como Indala cuando en realidad es PCF7935).

### 1.2 Flujo de Deteccion Recomendado

```
lf search # Deteccion general
lf tune # Verificar que la antena ve el tag (cayo de voltaje)
lf read # Captura raw del signal
data plot # Visualizar la forma de onda
data save -f archivo.pm3 # Guardar traza para analisis
```

> [!tip] Tag desconocido
> Si `lf search` no detecta nada pero `lf tune` muestra variacion de voltaje con el tag presente:
> 1. Ejecutar `lf read`
> 2. Usar `data plot` para visualizar
> 3. Probar `data detectclock` y `data manraw` para intentar decodificar manualmente
> 4. Guardar la traza con `data save -f <nombre>.pm3` y compartirla para analisis

---

## 2. Comandos Proxmark3 para LF - Referencia Rapida

### 2.1 Comandos Generales LF

| Comando | Parametro | Descripcion |
|---------|-----------|-------------|
| `lf search` | - | Busqueda automatica de tags LF conocidos |
| `lf read` | - | Lectura raw de la seal LF |
| `lf tune` | - | Muestra voltaje de la antena LF (verificar acoplamiento) |
| `lf config` | - | Configura parametros de muestreo LF |
| `lf sniff` | - | Captura interaccion tag/reader |
| `lf sim` | - | Simula un tag LF desde buffer |
| `lf cmdread` | - | Envia comandos a tags que los soportan |

### 2.2 Comandos EM410x

| Comando | Parametro | Descripcion |
|---------|-----------|-------------|
| `lf em 410x read` | - | Lee un tag EM410x |
| `lf em 410x clone` | `--id <hex>` | Clona un EM410x ID a T5577/EM4305 |
| `lf em 410x sim` | `--id <hex>` | Simula un tag EM410x |
| `lf em 410x watch` | - | Monitor continuo de tags EM410x |
| `lf em 4x50 info` | - | Informacion detallada del EM4x50 |
| `lf em 4x50 read` | - | Lee bloques de EM4x50 |
| `lf em 4x50 write` | - | Escribe bloques de EM4x50 |
| `lf em 4x50 dump` | - | Dump completo de EM4x50 |

### 2.3 Comandos HID

| Comando | Parametro | Descripcion |
|---------|-----------|-------------|
| `lf hid read` | - | Lee un tag HID Prox |
| `lf hid clone` | `-w <formato> --fc <N> --cn <N>` | Clona con formato, FC y CN |
| `lf hid clone` | `-r <hex>` | Clona con valor raw hexadecimal |
| `lf hid sim` | `-r <hex>` | Simula un tag HID |
| `lf hid reader` | - | Reader continuo HID |
| `lf hid wiegand` | - | Decodifica Wiegand |

> [!info] Formatos HID comunes
> `H10301` (26-bit), `H10302` (37-bit), `H10304` (37-bit), `S12906` (Simplex 36-bit), `C15001` (KeyScan 36-bit), `P10004` (37-bit PCSC)

### 2.4 Comandos T55xx

| Comando | Parametro | Descripcion |
|---------|-----------|-------------|
| `lf t55 detect` | - | Auto-detecta modulacion/config del T55xx |
| `lf t55 dump` | - | Dump completo de memoria T55xx |
| `lf t55 read` | `-b <bloque> --pg1` | Lee un bloque especifico (page 0 o 1) |
| `lf t55 write` | `-b <bloque> -d <hex>` | Escribe un bloque |
| `lf t55 wipe` | - | Restablece el tag a valores de fabrica |
| `lf t55 trace` | - | Lee bloques de trazaabilidad (page 1) |
| `lf t55 config` | `--rate <N>` | Configura modulacion manualmente |
| `lf t55 sniff` | `-1` | Sniff del protocolo T55xx |

### 2.5 Comandos de Datos / Analisis

| Comando | Parametro | Descripcion |
|---------|-----------|-------------|
| `data plot` | - | Visualiza la traza capturada |
| `data save` | `-f <archivo>.pm3` | Guarda la traza a archivo |
| `data detectclock` | - | Detecta clock rate de la seal |
| `data manraw` | - | Decodifica Manchester raw |
| `data modulation` | - | Detecta tipo de modulacion |

### 2.6 Comandos Especificos

| Comando | Descripcion |
|---------|-------------|
| `lf indala reader` | Lee tags Indala |
| `lf indala sim` | Simula tags Indala |
| `lf cotag reader` | `-1`, `-2`, `-3` Lee tags Cotag (distintos modos) |
| `lf hitag hts` | Comandos Hitag S |
| `lf hitag htu` | Comandos Hitag Micro |
| `lf pcf7931 reader` | Lee tags PCF7931/7935 |
| `lf pcf7931 config` | Configura lectura PCF7931 |
| `lf pyramid clone` | `--fc <N> --cn <N>` o `--raw <hex>` | Clona tags Pyramid |
| `lf pyramid reader` | Lee tags Pyramid |

---

## 3. Clonacion de Tags EM410x

### 3.1 Procedimiento Basico

```
# Paso 1: Leer el tag original
lf search
# Confirmar: "EM 410x ID XXXXXXXXXX"

# Paso 2: Clonar a T5577/EM4305
lf em 410x clone --id XXXXXXXXXX

# Paso 3: Verificar
lf search
```

> [!warning] Clon EM410x rechazado por el reader
> Si el clon tiene el mismo ID pero el reader lo rechaza, puede haber proteccion anti-clone. Ver seccion [[#11. Deteccion Anti-Clon - Por que es Insuficiente]].

### 3.2 EM410x - Patrones de Descrambling

La salida de `lf search` para EM410x muestra multiples patrones de descrambling:

```
[+] EM 410x ID 16009D7D98
[+] EM410x ( RF/64 )
[=] -------- Possible de-scramble patterns ---------
[+] Unique TAG ID : 6800B9BE19
[=] HoneyWell IdentKey
[+] DEZ 8 : 10321304
[+] DEZ 10 : 0010321304
[+] DEZ 5.5 : 00157.32152
...
[+] Pattern Paxton : 380746648 [0x16B1BB98]
[+] Pattern ELECTRA : 5632 10321304
```

> [!info] EM410x ID vs Unique TAG ID
> - **EM 410x ID**: El ID real del tag, es lo que se usa para clonar.
> - **Unique TAG ID**: Cada byte con los bits invertidos (reversed bit order). Es solo una representacion diferente del mismo dato.
> - **Patrones (Paxton, Sebury, etc.)**: Diferentes sistemas representan el mismo ID de formas distintas. Proxmark3 solo usa el EM 410x ID internamente. El resto es "cosmetico".
> - Normalmente, el numero impreso en el tag fisico es la version descrambleada.

### 3.3 Caso practico: Pet Mate Tag (EM410x)

**Contexto:** Intento de clonacion de un tag de puerta para gatos Pet Mate, detectado como EM410x. El clon tenia el mismo ID pero la puerta no lo aceptaba.

**Observaciones (diagnostico realizado):**
1. `lf search` del original y del clon: 100% identicos
2. `lf read` + `data save -f original.pm3` / `data save -f clone.pm3`: Tamanos de archivo diferentes
3. `lf t55 detect` en el clon T5577: Config correcta (ASK, RF/64, ST=Yes)
4. Analisis de las trazas: Las senales raw eran identicas

**Hipotesis:** El reader (puerta para gatos) tendria proteccion anti-clone que detecta la diferencia entre un tag EM4100 read-only y un T5577 emulando EM4100.

**Implicaciones practicas:** Probar modificando el Sequence Terminator (ST) en la configuracion del T5577 bloque 0.

**Estado:** observado en comunidad / pendiente de validar.

### 3.4 EM410x - Encriptacion Propietaria

En un caso practico se documento un reader de puerta para mascotas que devuelve una version encriptada de los 5 bytes del tag EM410x:

```
EM410x Reader Hex
450041a7b0 b6 85 ff e1 17 b7
450041a8c4 d2 d2 12 1d a4 c8
450041b0be 92 d5 6f 36 93 af
450041fb93 c2 62 b6 b5 92 e6
```

> [!warning] Algoritmo desconocido
> El reader retorna 6 bytes donde se esperarian 5. El primer byte `04` es un indicador EM410x, pero los 5 bytes restantes no corresponden a ninguna transformacion simple (bit shift, XOR, etc.). Ninguno de los bits del EM410x original se superpone con el resultado encriptado. El algoritmo propietario no ha sido identificado.

---

## 4. Clonacion de Tags HID

### 4.1 Clonacion por Formato Wiegand

```
# Leer el tag original
lf hid read
# Ejemplo: [H10301] HID H10301 26-bit FC: 36 CN: 4100 parity ( ok )

# Clonar con formato, FC y CN
lf hid clone -w H10301 --fc 36 --cn 4100
```

> [!warning] Tag destino debe ser T5577 o EM4305
> No se puede escribir a un tag HID Prox read-only original. Se necesita un tag escribible (T5577/EM4305). Comprar tags "HID prox" genericos no sirve; deben ser especificamente T5577 o EM4305.

### 4.2 Clonacion por Valor Raw

```
# Clonar con raw hex (incluye preamble)
lf hid clone -r 0000000000000036cbb7ec15
```

### 4.3 Formato HID Simplex 36-bit (S12906)

En discusiones de comunidad se observo que los datos publicados online sobre el formato S12906 Simplex 36-bit eran incorrectos. La informacion siguiente fue verificada experimentalmente.

**Filtro para HID Simplex Grinnell 36:**

| Campo | Condicion |
|-------|-----------|
| Bits 2..9 | `0b11011001` = 217 |
| Bit 36 | Debe ser 1 |
| Bit 11 | Even parity sobre bits 2, 4, 5, 7, 8, 12, 13, 15, 16, 18, 19, 21, 22, 24, 25, 27, 28, 30, 31, 33, 34, 36 |
| Bit 1 | Odd parity sobre bits 2, 3, 5, 6, 8, 9, 13, 14, 16, 17, 19, 20, 22, 23, 25, 26, 28, 29, 31, 32, 34, 35 |
| Bit 10 | Even parity sobre bits 3, 4, 6, 7, 9, 12, 14, 15, 17, 18, 20, 21, 23, 24, 26, 27, 29, 30, 32, 33, 35, 36 |

**Card number:** Valor de 24 bits en bits 12..35.

```
# Clonar un tag S12906 verificado
lf hid clone -r 0000000000000036cbb7ec15
```

> [!info] PR #2973
> Se creo el PR #2973 para corregir el formato S12906 en Proxmark3. Mergeado.

### 4.4 Clonacion HID - Verificacion

```
# Despues de clonar, verificar
lf hid reader
```

La salida mostrara todos los formatos que coincidan:

```
[+] [S12906 ] HID Simplex 36-bit FC: 217 CN: 14415370 Issue: 1 parity ( ok )
[+] [S12906b ] HID Simplex Grinnell 36-bit FC: 217 CN: 14415370 parity ( ok )
```

---

## 5. Tags T55xx - Configuracion y Dump

### 5.1 Deteccion y Dump

```
# Detectar configuracion del T55xx
lf t55 detect

# Dump completo de memoria
lf t55 dump

# Leer bloque especifico (Page 1 para trazaabilidad)
lf t55 read -b 1 --pg1
```

**Ejemplo de salida `lf t55 detect`:**

```
[=] Chip type......... T55x7
[=] Modulation........ ASK
[=] Bit rate.......... 5 - RF/64
[=] Inverted.......... No
[=] Offset............ 33
[=] Seq. terminator... Yes
[=] Block0............ 00148040 (auto detect)
[=] Downlink mode..... default/fixed bit length
[=] Password set...... No
```

**Ejemplo de salida `lf t55 dump`:**

```
[+] Page 0
[+] blk | hex data | binary | ascii
[+] ----+----------+----------------------------------+-------
[+] 00 | 00148040 | 00000000000101001000000001000000 | ...@
[+] 01 | FF8D8004 | 11111111100011011000000000000100 | ....
[+] 02 | B6FDCA30 | 10110110111111011100101000110000 | ...0
[+] 03 | 00000000 | 00000000000000000000000000000000 | ....
...bloques 4-7 en ceros...

[+] Page 1
[+] 01 | E0450A34 | 11100000010001010000101000110100 | .E.4
[+] 02 | 574E6CED | 01010111010011100110110011101101 | WNl.
```

> [!info] Page 1 Bloques 1 y 2
> Los bloques 1 y 2 de la Page 1 contienen los datos de trazaabilidad del chip. En un T5577 real, estos estan bloqueados de fabrica y no se pueden sobrescribir. Si se sobreescriben, `lf search` ya no podra identificar el chip como T5577.

### 5.2 Recuperacion de T55xx

```
# Si detect falla, intentar configurar manualmente
lf t55xx config --rate 64

# Escribir block 0 con configuracion conocida para recuperar
lf t55xx write -b 0 -d 000880E8
```

> [!warning] T55xx brickeado
> Si se usa un password en un T55xx que no tiene password configurado, y el password tiene el bit menos significativo activo (lock bit), se escriben datos basura y se bloquea permanentemente. No hay recuperacion posible en ese caso.

### 5.3 T5577 vs T5200

| Aspecto | T5577 (real) | T5200 (clone) |
|---------|-------------|---------------|
| Trazaabilidad Page 1 | Presente y locked | Puede no estar |
| Test Mode Recovery | Disponible | No disponible |
| Precio | ~$1/tag (20 por $20) | Ligeramente mas barato |
| Confiabilidad | Mayor | Menor, puede variar |
| Identificacion | `lf search` identifica como T55xx | Puede detectarse como EM4100 (5200) |

> [!tip] Recomendacion
> Ambos chips pueden ser locked/brickeados. El T5577 real permite recuperacion via Test Mode, el T5200 no. El precio actual de T5577 es suficientemente bajo (~$1/tag) como para no justificar el ahorro con T5200.

---

## 6. Tags EM4x50 - Password y Lectura

### 6.1 Informacion del Tag

```
lf em 4x50 info
```

**Salida tipica:**

```
[=] --- Tag Information ---------------------------
[=] # | word (msb) | word (lsb) | desc
[=] ----+-------------+-------------+--------------------
[=] 32 | BA E4 8C 40 | 02 31 27 5d | serial number ( RO )
[=] 33 | 4C 08 00 20 | 04 00 10 32 | device id ( RO )
[=] ---- Configuration ----
[=] password check..... off
[=] zero values may indicate read protection
```

### 6.2 Password en EM4x50

> [!info] Password check off = sin password
> Si `password check` muestra `off`, el tag no tiene password activa. Solo tiene el password del fabricante (usualmente `00000000`). No es necesario sniffear el reader.

**Si hay password:**
1. Sniffear la comunicacion entre reader y tag para capturar el password
2. Usar el password capturado para leer/escribir

### 6.3 Problemas de Lectura con EM4x50

El EM4x50 es notoriamente dificil de leer con el Proxmark3 Easy debido a la antena LF limitada.

**Solucion: Cambiar la antena LF**

- La antena stock del PM3 Easy genera ~21-22V en `lf tune`, insuficiente para EM4x50
- Se necesita al menos 28V para lectura confiable
- Antena recomendada: CP-491UH (ID142, diametro 14mm, 2mm grosor)
- Disponible en Amazon Francia y otros sitios
- En un caso practico se reporto la instalacion de esta antena con soporte impreso en 3D, logrando deteccion en un solo intento

> [!tip] Posicion del tag
> La posicion del tag sobre la antena es critica para el EM4x50. Incluso con la antena mejorada, se debe encontrar el punto optimo de acoplamiento.

---

## 7. Tags Indala

### 7.1 Lectura

```
lf indala reader
lf search
```

**Ejemplo de deteccion:**

```
[+] Indala (len 77) Raw: 80000000000007fffffffffffe000000000000000000000000000000
[+] Valid Indala ID found!
```

### 7.2 Indala - Descramble Patterns

El reader de Indala muestra "Possible Descramble Patterns" que pueden usarse para determinar el patron de descrambling utilizado por un sistema ACS.

> [!info] Indala y FlexSecur
> Algunos tags Indala usan FlexSecur, un sistema propietario de seguridad. La investigacion sobre su funcionamiento interno es limitada.

### 7.3 Indala - Falsos Positivos

Tags como PCF7935 pueden ser detectados erroneamente como Indala si estan mal posicionados en la antena. Siempre verificar con multiples comandos.

---

## 8. Hitag Family (Hitag 1/S, Hitag 2, Hitag Micro)

### 8.1 Deteccion

```
lf search
# Salida posible:
# [+] Chipset detection: Hitag µ / 8265
# [?] Hint: Try lf hitag htu commands
# o
# [+] Chipset detection: Hitag 1/S / 82xx
# [?] Hint: Try `lf hitag hts` commands
```

### 8.2 Hitag Micro vs T5577

Tags vendidos como T5577 pueden ser en realidad Hitag Micro (8265). La diferencia es importante porque usan comandos diferentes:

| Comando | Descripcion |
|---------|-------------|
| `lf hitag htu` | Comandos para Hitag Micro |
| `lf hitag hts` | Comandos para Hitag 1/S |

### 8.3 Hitag 2

En discusiones de comunidad se ha comentado que Hitag 2 puede resultar inesperadamente complicado durante una sesion de hacking. Es un chip complejo con criptografia.

### 8.4 Hitag 2 como Solucion Anti-Clone

Se logro bypassear proteccion anti-clone usando un tag Hitag 2:
1. Configuro el Hitag 2 para emular EM4100 modificando el config block (block 3)
2. Escribio datos con offset binario (wrapping del patron EM4100) en paginas 4 y 5
3. Configuro el password del reader en el block 1 del Hitag 2
4. El reader acepto el tag

---

## 9. Cotag

### 9.1 Limitaciones

> [!warning] Cotag en Proxmark3
> El soporte para Cotag en Proxmark3 no es optimo. Los comandos `lf cotag reader` con modos `-1`, `-2`, `-3` pueden no funcionar.

### 9.2 Compatibilidad

- **T5577 NO soporta el protocolo Cotag**
- La unica opcion viable es sniffing y replay con un SDR que soporte sub-125kHz
- Flipper Zero tampoco tiene soporte funcional para Cotag

**Comandos disponibles:**

```
lf cotag reader -1
lf cotag reader -2
lf cotag reader -3
```

---

## 10. PCF7931 / PCF7935

### 10.1 Identificacion

Los tags PCF7935 (NXP) se usan en sistemas como Eurokey Comestero. Pueden ser detectados erroneamente como Indala.

```
lf pcf7931 reader
lf pcf7931 config -h
```

### 10.2 Limitaciones del Proxmark3

> [!warning] PM3 no compatible con PCF7935 en modo programacion
> El Proxmark3 carece de los componentes necesarios para cambiar el PCF7935 a modo programacion. Solo puede leer en modo lectura (block 3 visible). Para acceso completo a los 7 bloques, se necesita el password de 56 bits y hardware especializado.

### 10.3 Lectura - Truco de la Cuchara

El "spoon trick" (poner una cuchara metalica grande sobre el tag) funciona para mejorar la lectura del PCF7935:

1. Colocar el tag sobre la antena del PM3
2. Poner una cuchara grande metalica (parte convexa) sobre el tag
3. Ejecutar `lf pcf7931 reader`

> [!tip] Por que funciona la cuchara?
> La cuchara metalica actua como reflector/acoplador, mejorando la resonancia y el acoplamiento entre la antena del PM3 y el tag. Crea mas resonancia en el campo LF.

### 10.4 PCF7935 - Seguridad

| Caracteristica | Valor |
|----------------|-------|
| Password | 56 bits |
| Autenticacion | Challenge/Response |
| Criptografia | No publicamente crackeada (estado: desconocido) |
| Bloques | 7 bloques |
| Modo lectura | Solo bloque 3 visible sin password |

### 10.5 Clonacion PCF7935

Para clonar un PCF7935 se necesita un transponder con "shadow memory". Como referencia tecnica se ha citado el datasheet oficial de NXP del PCF7935 (obtenerlo de la fuente oficial de NXP).

---

## 11. Deteccion Anti-Clon - Por que es Insuficiente

> [!info] Enfoque de esta seccion
> Esta seccion documenta como funcionan los mecanismos anti-clon de algunos readers LF y, sobre todo, **por que ofrecen una proteccion debil**: las mismas propiedades fisicas que usan para distinguir un tag original se pueden reproducir con hardware accesible. Para un diseñador de PACS, la conclusion es que la deteccion de clones basada en timing/power-cycle NO debe ser la unica barrera; un control de acceso robusto requiere autenticacion criptografica (HF DESFire/SEOS, no broadcast de UID LF).

### 11.1 Mecanismo de Anti-Clone para EM4100

Un tipo de reader anti-clone detecta la diferencia entre un tag EM4100 read-only y un T5577 emulando EM4100 mediante el siguiente procedimiento:

1. **Power up** el tag y comienza a leer el ID
2. **Drop power** (corta la alimentacion del campo)
3. **Re-power** (reactiva el campo)
4. **Verifica:** Si el tag recomienza desde el inicio del ID = clon (T5577). Si el tag continua en el medio del ID = real (EM4100 read-only)

**Por que funciona:**
- Un EM4100 real tiene suficiente energia residual para seguir transmitiendo su ID en loop incluso despues de un breve corte de energia
- Un T5577/EM4305 necesita reiniciar su secuencia desde el principio despues de un power cycle

> [!info] White Paper de referencia
> Se ha citado un documento titulado "EM410x RFID Cloned Card Detection System" que describe este mecanismo en detalle. Obtenerlo de su fuente original.

### 11.2 Por que el power-cycle check no es fiable - Offset Binario

El power-cycle check asume que un clon siempre reinicia su secuencia desde el principio del ID. Esa suposicion es falsa: escribiendo los datos del EM4100 en el T5577 con un "offset" arbitrario, el tag arranca su transmision en mitad del ID y el reader ya no puede distinguirlo de un EM4100 original. Esto ilustra por que la heuristica de timing es insuficiente como unica defensa. Ejemplo tecnico:

**Ejemplo con EM4100 ID 1122334455:**

```
# Datos completos EM4100 con parity y header:
# 111111111 0001 1 0001 1 0010 1 0010 1 0011 0 0011 0 0100 1 0100 1 0101 0 0101 0 0000 0

# Hex para Block 1 y Block 2:
Block 1 : FF8C6529
Block 2 : 8C94A940

# Elegir un punto de corte aleatorio y rotar los datos:
# Original: 11111111100011000110 01010010100110001100100101001010100101000000
# Rotado: 01010010100110001100100101001010100101000000 11111111100011000110

# Nuevos bloques:
Block 1 : 5298C94A
Block 2 : 940FF8C6
```

### 11.3 Caso documentado - el anti-clon cae con Hitag 2

Como evidencia de la debilidad descrita en 11.1-11.2, se documento un caso en el que un reader con deteccion anti-clon fue superado en laboratorio:

1. Se escribieron datos EM4100 con offset binario a un **Hitag 2** (no T5577)
2. Se configuro el Hitag 2 para emular EM4100 via config block (block 3)
3. Se escribio el password del reader al block 1 del Hitag 2
4. Se sniffeo el password del reader
5. **Resultado: el reader acepto el tag**

**Estado:** confirmado experimentalmente en el caso reportado.

**Implicacion para defensores:** el reader confiaba unicamente en heuristicas fisicas (power-cycle, password en claro sniffeable). Ambas son reproducibles, por lo que el sistema no aporta seguridad real frente a un atacante con acceso fisico al tag. La mitigacion correcta es migrar a credenciales con autenticacion mutua.

> [!info] Chameleon Ultra como ilustracion adicional
> En discusiones de comunidad se ha observado que emular EM4100 con un Chameleon Ultra (que no reinicia la secuencia tras power cycle) tambien derrota a estos readers, reforzando que el mecanismo no distingue original de emulacion.
> **Estado:** observado en comunidad / pendiente de validar.

### 11.4 Anti-Clone - Lectores Especificos

| Reader | Anti-Clone | Notas |
|--------|-----------|-------|
| Puerta para gatos Pet Mate | Si | Detecta T5577 vs EM4100 real |
| Ascensores (custom) | Si | Sistema restrictivo, power-cycle detection |
| Impro Omega | Posible | EM4100 con header code 30-7, clone no funciona |

### 11.5 Caso practico: Reader que rechaza tags inesperados

**Contexto:** Reader de ascensor que rechaza clones aparentemente correctos.

**Observaciones:**
- Detecta tags como EM410x RF/64
- El clon tiene el ID correcto
- `lf sim` transmite correctamente (Flipper lo lee)
- El reader rechaza tanto el clon como la simulacion
- `lf t55xx detect` falla, solo funciona con `--rate 64` manual
- Todos los bloques leen el mismo valor (comportamiento anomalo)

**Hipotesis:** El tag estaria disenado para parecer EM410x/T55xx pero seria un chip diferente. Segun el administrador del edificio, los tags son "inclonables".

**Estado:** observado en comunidad / sin resolucion.

---

## 12. Sniffing LF - Captura y Analisis de Senales

### 12.1 Conceptos Fundamentales

> [!info] LF Sniffing requiere un reader externo
> Para sniffing LF, el Proxmark3 NO es el reader. Se necesita otro dispositivo que genere el campo para alimentar el tag. El PM3 escucha pasivamente la comunicacion entre el reader y el tag.

**Tipos de tags LF:**
- **Tag talks first:** El tag solo broadcastea su ID al ser alimentado. El reader solo escucha.
- **Reader talks first:** El reader envia comandos al tag (ej: Hitag, EM4x50 con password).

### 12.2 Procedimiento de Sniffing

```
# Paso 1: Verificar que el PM3 puede ver el tag
lf tune

# Paso 2: Configurar el muestreo
lf config
# Ajustar trigger threshold (>30 para evitar falsos triggers)
# Aumentar samples para capturas mas largas

# Paso 3: Iniciar sniff
lf sniff

# Paso 4: Visualizar datos capturados
data plot

# Paso 5: Guardar la traza
data save -f captura.pm3
```

### 12.3 Configuracion Avanzada de Sniffing

```
# Ver config actual
lf config

[#] LF Sampling config
[#] [q] divisor............. 95 ( 125.00 kHz )
[#] [b] bits per sample..... 8
[#] [d] decimation.......... 1
[#] [a] averaging........... no
[#] [t] trigger threshold... 40
[#] [s] samples to skip..... 0

# Sniff extendido (400,000 muestras en vez de 40,000 default)
lf sniff -s 400000
```

> [!tip] Trigger threshold
> Configurar el trigger a un valor >30 para evitar que el ruido inicie la captura prematuramente. Si el trigger es muy alto, se puede perder la senal; si es muy bajo, el ruido genera falsos triggers.

### 12.4 Analisis Post-Sniffing

```
# Guardar traza para analisis offline o compartir
data save -f sniff_capture.pm3

# Detectar clock
data detectclock

# Detectar modulacion
data modulation

# Decodificar Manchester
data manraw
```

### 12.5 Problemas Comunes con Sniffing

| Problema | Causa | Solucion |
|----------|-------|----------|
| Linea plana en plot (-120) | No hay campo LF del reader | Verificar que el reader este activo |
| Solo ruido | Tag no presente o mal posicionado | Reposicionar tag y reader |
| Captura vacia | Senal LF momentanea, perdida antes de capturar | Iniciar sniff antes de la activacion del reader |
| Datos incomprensibles | Modulacion incorrecta para el tipo de tag | Probar diferentes decodificaciones con `data` commands |
| Missing signal | Trigger muy alto | Reducir trigger threshold |
| False triggers | Trigger muy bajo | Aumentar trigger threshold |

> [!warning] Sniffing via Bluetooth
> Para sniffing, se recomienda usar conexion USB (tethered) en vez de Bluetooth por mayor fiabilidad y velocidad de transferencia. El BT no interfiere con la frecuencia LF, pero puede ser menos estable para capturas largas.

### 12.6 Ejemplo: Sniffing T55xx Password

Para capturar el password de un T55xx desde un reader:

1. Colocar el tag T55xx en el reader legitimo
2. Colocar el PM3 cerca para sniff
3. Ejecutar `lf sniff` o `lf t55 sniff`
4. Analizar la traza para extraer el password enviado por el reader

> [!info] Password no siempre se transmite
> En muchos sistemas, el reader solo lee los bloques de datos del T55xx (que se envian sin password). El password solo se necesita para escritura. Si el reader solo lee, el password no se transmite y no se puede capturar via sniff.

### 12.7 Herramientas de Analisis Externo

- **Audacity:** Para alinear y analizar trazas de audio/WAV
- **URH (Universal Radio Hacker):** Para decodificacion de protocolos
- **Logic Analyzer:** Para capturar senales D0/D1 del reader

---

## 13. Wiegand Encoding

### 13.1 Comando Wiegand Encode

```
# Offline - codificar valores Wiegand
wiegand encode -w C1k35s --fc 69 --cn 420
[+] Wiegand: 008A00348
```

### 13.2 Formatos Wiegand Comunes

| Formato | Bits | Campos |
|---------|------|--------|
| H10301 | 26 | FC (8 bit) + CN (16 bit) |
| H10302 | 37 | CN (35 bit huge) |
| H10304 | 37 | FC (16 bit) + CN (16 bit) |
| S12906 | 36 | FC (8 bit) + CN (24 bit) + Issue |
| C1k35s | 35 | FC + CN |

### 13.3 Generar Raw para Clonacion

```
# Metodo 1: Codificar y clonar
wiegand encode -w H10301 --fc 36 --cn 4100
lf hid clone -r <resultado_hex>

# Metodo 2: Directo con formato
lf hid clone -w H10301 --fc 36 --cn 4100
```

---

## 14. Antenas LF - Sintonizacion y Hardware

### 14.1 Voltaje de Antena y Rendimiento

> [!tip] Voltaje minimo de antena
> Para la mayoria de operaciones LF, el voltaje de antena medido con `lf tune` deberia ser >= 20V. Para tags dificiles como EM4x50, se recomienda >= 28V.

| Voltaje (lf tune) | Rendimiento |
|-------------------|-------------|
| < 15V | Deficiente, muchos tags no se leen |
| 20-22V | Aceptable para la mayoria de tags |
| 28-32V | Bueno, funciona con EM4x50 |
| 35V+ | Excelente |

### 14.2 Diferencias entre Dispositivos

Dos Proxmark3 Easy del mismo diseno pueden mostrar voltajes diferentes (ej: 21V vs 32V) debido a tolerancias de componentes electronicos. Esto es normal y no indica un defecto.

### 14.3 Antena Alternativa para PM3 Easy

**Recomendada para EM4x50 y tags dificiles:**

- Modelo: CP-491UH (ID142)
- Especificaciones: Diametro 14mm, 2mm grosor
- Disponible en Amazon Francia
- Se puede montar con soporte impreso en 3D

### 14.4 Cambio de Frecuencia LF

> [!info] El PM3 no puede cambiar la frecuencia LF
> La antena esta sintonizada para 125kHz. No es posible cambiar la frecuencia de operacion por software. Sin embargo, se puede construir una antena personalizada sintonizada a otra frecuencia (ej: 134kHz para tags de mascotas).

**RDV4:** Tiene un switch para alternar entre 125kHz y 134kHz. Este switch cambia un capacitor para ajustar la frecuencia de resonancia del circuito LC.

### 14.5 Resonancia LC

La frecuencia de resonancia se calcula como:

```
f = 1 / (2 * pi * sqrt(L * C))
```

Donde:
- `L` = inductancia de la bobina (ej: 130uH en Chameleon Ultra)
- `C` = capacitancia del capacitor (ej: 12.7nF en Chameleon Ultra)

Para cambiar de 125kHz a 134kHz, se necesita cambiar el capacitor de valor C a `(125/134)^2 * C`.

### 14.6 Tag no Detectado - Frecuencia Diferente

Si un tag LF no se detecta con 125kHz, puede estar sintonizado a otra frecuencia:

- 134kHz (comun en tags de mascotas/pet chips)
- 150kHz (algunos tags especificos)

**Soluciones:**
- Usar una antena sintonizada a la frecuencia del tag
- **Truco de la cuchara:** Colocar una cuchara metalica grande entre el tag y la antena del PM3 mejora el acoplamiento y puede permitir la lectura de tags dificiles

---

## 15. lf config - Configuracion de Muestreo LF

### 15.1 Parametros

```
lf config

[#] LF Sampling config
[#] [q] divisor............. 95 ( 125.00 kHz )
[#] [b] bits per sample..... 8
[#] [d] decimation.......... 1
[#] [a] averaging........... no
[#] [t] trigger threshold... 40
[#] [s] samples to skip..... 0
```

| Parametro | Flag | Descripcion | Valores utiles |
|-----------|------|-------------|----------------|
| divisor | `-q` | Frecuencia (95 = 125kHz) | 95 (125kHz), 88 (134kHz) |
| bits per sample | `-b` | Resolucion por muestra | 8 |
| decimation | `-d` | Submuestreo | 1 |
| averaging | `-a` | Promediado de muestras | no |
| trigger threshold | `-t` | Nivel de disparo | 30-50 |
| samples to skip | `-s` | Muestras a saltar al inicio | 0 |

### 15.2 Ajuste de Frecuencia (divisor)

```
# Cambiar a 134kHz
lf config --divisor 88
```

### 15.3 Sniffing con Config Extendida

```
# Aumentar samples para capturas mas largas
lf sniff -s 400000
```

---

## 16. Deteccion de Tags Desconocidos

### 16.1 Procedimiento de Investigacion

Cuando `lf search` no detecta un tag pero `lf tune` muestra variacion:

```
# 1. Verificar que el tag afecta la antena
lf tune
# Comparar voltaje con y sin tag

# 2. Capturar senal raw
lf read

# 3. Visualizar
data plot

# 4. Guardar para analisis
data save -f desconocido.pm3

# 5. Intentar auto-deteccion de modulacion/clock
data detectclock
data modulation

# 6. Probar decodificacion manual
data manraw

# 7. Probar frecuencia diferente
lf config --divisor 88 # 134kHz
lf read
data plot
```

### 16.2 Truco de la Cuchara

Colocar una cuchara metalica grande sobre el tag mejora la lectura en muchos casos:

1. Tag sobre la antena del PM3
2. Cuchara metalica (cara convexa) sobre el tag
3. Leer/sniff

Funciona porque mejora el acoplamiento magnetico entre la antena y el tag.

### 16.3 Tags con Antena Pequena

Tags con antenas muy pequenas (ej: Paxton Bullet, ProxKey II) son mas dificiles de leer. El truco de la cuchara ayuda, y tambien ajustar la posicion del tag lentamente mientras se ejecutan comandos de lectura.

### 16.4 Analisis con Herramientas Externas

- **Flipper Zero:** Para lectura complementaria
- **Osciloscopio (DSO):** Captura directa de la senal RF
- **Logic Analyzer:** En los pines D0/D1 del reader
- **Audacity:** Analisis de trazas de audio exportadas
- **URH:** Decodificacion de protocolos

---

## 17. Tags Especificos por Aplicacion

### 17.1 SecuraKey

En un caso practico se escanearon 100 tarjetas SecuraKey y se recopilaron en una hoja de calculo para analisis. El checksum de SecuraKey sigue siendo un area de investigacion abierta.

### 17.2 Pet Mate (Puerta para Gatos)

- Tecnologia: EM410x
- Problema: Los clones en T5577 no son aceptados por la puerta
- Posible causa: Anti-clone detection por parte del reader de la puerta
- Solucion: Pendiente, se investigo

### 17.3 Bewator / SiPass (Siemens)

- Tecnologia: Cotag
- Reader: Siemens PR500 Cotag
- Problema: No soportado por PM3, T5577 no compatible con protocolo Cotag
- Unica opcion: SDR para sniffing y replay

### 17.4 Impro Omega

- Tecnologia: UNIQUE 64-bit ASK Manchester (EM410-like)
- Header code: 30-7 (propiedad "Omega")
- Problema: Los clones con el UID correcto no funcionan en los readers
- Posible causa: El reader verifica mas que solo el UID (posible header code propietario)

### 17.5 Elephant Bleu (Lavado de Coches)

- Tecnologia: EM4305
- Tema relacionado: [[EM4305 - EM4469]]
- Problema: Dificil de leer con PM3 Easy, tag puede tener bloque 2 locked
- Solucion: Spoon trick, mejor antena LF

### 17.6 Eurokey Comestero

- Tecnologia: PCF7935 (NXP)
- Problema: Password de 56 bits, modo programacion no accesible desde PM3
- Lectura parcial posible con `lf pcf7931 reader` + spoon trick

### 17.7 Electra Interfon

```
# Leer y guardar traza
lf read
data save -f lf_electra_interfon

# Compartir traza para analisis
```

### 17.8 Paradox

- Tags Paradox son detectados por Proxmark3
- Al restaurar un dump de Paradox a un nuevo tag, los numeros raw pueden diferir
- Se recomienda dump y restore completo

---

## 18. Troubleshooting - Problemas y Soluciones

### 18.1 Tabla General de Troubleshooting

| Problema | Causa | Solucion |
|----------|-------|----------|
| `lf search` no detecta nada | Tag mal posicionado o tipo desconocido | Reposicionar, usar `lf tune` para verificar, probar spoon trick |
| Clon EM410x no aceptado por reader | Anti-clone detection | Ver [[#11. Deteccion Anti-Clon - Por que es Insuficiente]] |
| `lf t55 detect` falla | Modulacion incorrecta o password set | Configurar manualmente con `lf t55xx config --rate 64` |
| EM4x50 no se lee (PM3 Easy) | Antena LF insuficiente (< 28V) | Cambiar antena (CP-491UH) |
| Todos los bloques T55xx leen igual | Password activado o no es T55xx | Verificar password, probar test mode |
| T55xx brickeado despues de usar password | Lock bit activado accidentalmente | No recuperable; usar tag nuevo |
| `lf sniff` captura vacia | No hay reader externo generando campo | Se necesita reader externo para LF sniff |
| `lf search` detecta Indala incorrectamente | Falso positivo por mala posicion | Verificar con comandos especificos |
| Tag no responde pero `lf tune` muestra variacion | Frecuencia diferente o antena pequena | Probar `lf config --divisor 88`, usar spoon trick |
| `lf hid clone` exitoso pero reader rechaza | Tag destino no es T5577/EM4305 | Usar tags T5577 o EM4305 verificos |
| Pyramid clone con FC/CN no escribe | Mapeo FC/CN no completamente documentado | Usar `--raw` con valor hex obtenido por simulacion |
| `lf cotag reader` falla | Soporte Cotag limitado en PM3 | Usar SDR para sniff/replay |
| Señal en plot es solo ruido | Tag puede estar muerto o frecuencia incorrecta | Verificar con otros tags, probar 134kHz |
| Datos PM3 file diferentes entre original y clon | Diferencia de timing/muestreo | Comparar IDs, no archivos raw |
| Reader envia password pero no se puede usar | Password incorrecto o formato diferente | Verificar decodificacion, probar diferentes modulaciones |

### 18.2 Problema: Lectura Intermittente de EM4x50

**Sintoma:** Se necesitan 50-80 intentos de `lf search` para detectar un EM4x50.

**Causa:** Antena LF del PM3 Easy con voltaje insuficiente (21-22V) para EM4x50.

**Solucion que funciono:**
1. Reemplazar la antena LF con modelo CP-491UH
2. Imprimir soporte 3D para posicionar correctamente
3. Resultado: Deteccion en un solo intento

### 18.3 Problema: Tag T55xx No Responde Despues de Escribir

**Sintoma:** Despues de escribir datos, `lf t55 detect` ya no detecta el tag.

**Causas posibles:**
1. Se sobreescribio el block 0 con config incorrecta
2. Se activo el flag de password accidentalmente
3. Se sobreescribieron los bloques de trazaabilidad (Page 1)

**Diagnostico:**

```
# Verificar si el tag todavia transmite algo
lf read
data save -f debug.pm3
data plot

# Si la seal es fuerte pero no se detecta, probablemente password activo
# Si no hay seal, config block corrupto
```

### 18.4 Problema: Dump T55xx Restaura pero Raw Difiere

**Sintoma:** Al restaurar un dump a un nuevo tag, los numeros raw son diferentes.

**Causa:** Los bloques de trazaabilidad (Page 1) son diferentes entre chips. El dump incluye los datos de trazaabilidad del chip original.

**Solucion:** No es un problema funcional. Los datos de usuario (Page 0) son los que importan.

---

## 19. Configuracion de Bloque 0 T55xx

### 19.1 Estructura del Block 0 (Config)

El bloque 0 del T55xx controla la modulacion, clock rate, y otros parametros:

| Bits | Campo | Valores |
|------|-------|---------|
| 0-3 | Modulacion | 0000=direct, 0001=PSK1, 0010=PSK2, 0011=PSK3, 0100=FSK1, 0101=FSK2, 0110=FSK1a, 0111=FSK2a, 1000=Manchester, 1001=Biphase, 1010=Diphase |
| 4-7 | Bit Rate | 0=RF/8, 1=RF/16, 2=RF/32, 3=RF/40, 4=RF/50, 5=RF/64, 6=RF/100, 7=RF/128 |
| 8 | Invertido | 0=No, 1=Si |
| 10 | ST (Sequence Terminator) | 0=No, 1=Si |
| 15 | Password | 0=No, 1=Si |
| 16-20 | Max Block | Numero de bloque maximo a transmitir |
| 21 | Trazaabilidad | |

### 19.2 Valores de Block 0 Comunes

| Hex | Binario | Modulacion | Rate | ST | Uso |
|-----|---------|-----------|------|-----|-----|
| `00148040` | `00000000000101001000000001000000` | ASK/Manchester | RF/64 | Yes | EM4100 emulation |
| `000880E8` | `00000000100010001000000011101000` | FSK2a | RF/50 | No | Pyramid/HID |
| `00107080` | `00000000000100000111000010000000` | FSK2a | RF/50 | No | HID variant |

### 19.3 Escribir Block 0

```
# Escribir configuracion EM4100
lf t55xx write -b 0 -d 00148040

# Escribir configuracion para Pyramid
lf t55xx write -b 0 -d 000880E8
```

> [!warning] Precaucion al escribir Block 0
> Un valor incorrecto en el Block 0 puede hacer que el tag sea ilegible. Siempre documentar el valor original antes de modificar. Escribir un password flag accidentalmente puede brickear el tag.

---

## 20. Recomendaciones de Compras y Tags

### 20.1 Tags T5577

- Disponibles en AliExpress y otros sitios
- Precio: ~$1/tag (20 por ~$20 AUD)
- Se recomienda verificar que sean T5577 reales y no T5200 o EM4100 read-only
- Referencia reportada en comunidad: AliExpress item 1005006170532813 (detectan como T5577, escriben 7 bloques)

### 20.2 Tags EM4305

- Alternativa al T5577 para aplicaciones que no necesitan modulaciones complejas
- se usaron para tear-off attacks

### 20.3 Xhorse VVDI Super Chip (XT27A)

- Transponder "magico" que puede emular multiples tipos incluyendo Hitag2
- Disponible en mk3.com
- Soporte en PM3: No implementado actualmente
- Interes de la comunidad en analizar como se "personalizan" en diferentes modos

### 20.4 Dual-Frequency Tags

- Tags con T5577 (125kHz) + Gen2 Mifare (13.56MHz) disponibles
- Se pueden escribir ambas frecuencias independientemente
- En lectores duales, ambas frecuencias pueden interferir entre si
- Se pueden wipear la parte LF si causa problemas

---

## 21. Conceptos Fundamentales LF RFID

### 21.1 Un Tag en Multiples Sistemas

Un tag puede funcionar en multiples sistemas/lectores si:
- La frecuencia del reader coincide con la del tag
- El reader soporta el formato del tag
- El tag no requiere autenticacion (o ambos sistemas tienen las credenciales)
- El administrador del sistema registro el tag

### 21.2 Tags Dual-Frequency

Algunos tags contienen dos chips independientes:
- Uno para 125kHz (LF)
- Otro para 13.56MHz (HF)

Cada chip opera de forma independiente. Sin embargo, un reader dual-frequency puede leer ambos y generar interferencia.

### 21.3 Tags con Autenticacion vs Sin Autenticacion

| Tipo | Ejemplo | Comportamiento |
|------|---------|---------------|
| Solo ID (broadcast) | EM4100, HID Prox | El tag envia su ID en loop al ser alimentado |
| Con password | EM4x50, T55xx (con pwd) | Se necesita password para leer/escribir datos protegidos |
| Con criptografia | Hitag 2, DESfire | Challenge/response, encriptacion de datos |

### 21.4 Comunicacion LF vs HF

- **LF (125kHz):** La mayoria de tags solo broadcastean su ID. No hay "comandos" como en HF (excepto Hitag family y tags con password).
- **HF (13.56MHz):** Protocolos estructurados (ISO 14443, etc.) con comandos definidos.
- **No existe equivalente a `hf list` para LF general.** Solo Hitag family tiene comandos de comunicacion bidireccional.

---

## 22. Herramientas Adicionales y Hardware

### 22.1 Dispositivos Complementarios

| Herramienta | Uso en LF |
|-------------|-----------|
| Flipper Zero | Lectura basica LF, complemento al PM3 |
| Chameleon Ultra | Emulacion LF, funciona contra anti-clone readers |
| iCopy-XS | Clonador LF portatil |
| iCopykey-X100 | Maquina de clonacion |
| SDR (sub-125kHz) | Sniffing de tags no soportados (Cotag) |
| Osciloscopio | Analisis directo de senales |
| Logic Analyzer | Captura en pines D0/D1 del reader |
| VNA | Medicion de antenas |
| Audacity | Analisis de trazas de audio |
| URH | Decodificacion de protocolos |

### 22.2 Proxmark3 Easy vs RDV4

| Caracteristica | PM3 Easy | PM3 RDV4 |
|---------------|----------|----------|
| Antena LF | Basica (~21V) | Mejorada con Q switch (7/14) |
| Switch 134kHz | No | Si |
| Bluetooth | Opcional | Integrado (para bateria) |
| Flash | Opcional | Integrado |
| Antena LF adicional | No | Disponible (Q=7 mejor para T5577) |

### 22.3 Wireless Charging y Tags

> [!warning] Wireless charging puede freir tags LF
> Si se coloca un tag LF dentro de un case de telefono con carga inalambrica, el campo de carga inalambrica (Qi) puede danar el tag.

---

## 23. Diseño de Antenas LF

### 23.1 Principios de Diseño



1. **Area central libre:** Mantener un area completamente libre en el centro de la bobina para que el flux magnetico se desarrolle correctamente
2. **Inductancia y Capacitancia:** La frecuencia de resonancia esta determinada por L (inductancia de la bobina) y C (capacitor). Se debe hacer match para 125kHz
3. **Q Factor:** Buscar un balance entre Q y L. No queremos Q extremadamente alto
4. **Mas espiras = mas potencia:** Pero se necesita el capacitor correcto para sintonizar
5. **Es mas facil ajustar C que L:** Los capacitores son mas faciles de cambiar que redisenar la bobina

### 23.2 Q Factor

- **Q alto:** Mas potencia en la frecuencia designada, menor ancho de banda. Mas selectivo, pero si el tag esta fuera de frecuencia, no se acoplara bien
- **Q bajo:** Menos potencia en la frecuencia designada, mayor ancho de banda. Menos selectivo, pero mas tolerante a variaciones
- **RDV4 antenna original:** Q fijo de ~14 ( problematico con T5577)
- **RDV4 antenna v2:** Q seleccionable entre 7 y 14 (Q=7 funciona mejor con T5577)

### 23.3 Analisis Espectral

En un caso practico se conecto una bobina de 125kHz a un analizador de espectros para medir la diferencia entre Q=7 y Q=14:

- **Q=14 (amarillo):** 67.02V, senal mas fuerte
- **Q=7 (azul):** 35.19V, senal mas debil pero mas ancha
- La diferencia entre Q=7 y Q=14 fue principalmente en amplitud, no tanto en ancho de banda como se esperaba

### 23.4 Circuito Sniffer LF

Se documento un diseno de circuito sniffer LF hecho durante COVID:

- Bobina de antena de un T5577 clamshell
- Amplificador con transistor de salida (el original no era el ideal, recortaba la senal)
- Rectificador de puente completo
- Capaz de capturar datos entre tag y reader, eliminar la portadora de 125kHz, y amplificar la senal restante
- Diseño experimental, con mucho margen de mejora

### 23.5 Detector de Campo LF

Diseno de detector de campo LF simple:

- Bobina rectangular de 4 capas con area central grande
- LED + capacitor + antena
- Sin diodo Schottky (el LED funciona con AC)
- Objetivo: detectar si un reader usa 125kHz
- Q alto preferido para maxima potencia al LED

---

## 24. Q Factor y Sintonizacion de Antena

### 24.1 Definicion

El Q Factor (Quality Factor) mide la eficiencia de un circuito resonante:

- **Q alto:** Energia concentrada en la frecuencia de resonancia. Mas potencia transferida pero menor tolerancia a desviaciones de frecuencia
- **Q bajo:** Energia distribuida en un rango mas amplio. Menos potencia pero mas tolerancia

### 24.2 Impacto en RFID

- Un Q alto en la antena del reader significa mas alcance y potencia
- Pero si el tag tiene su propia frecuencia ligeramente desplazada, un Q alto en el reader puede impedir el acoplamiento
- Para T5577, Q=7 funciona mejor que Q=14 en la practica
- El balance correcto depende de la aplicacion especifica

### 24.3 Medicion

Se puede medir el Q de una antena con un VNA (Vector Network Analyzer) o analizador de espectros con generador de seguimiento.

### 24.4 H-Probe para VNA

En la comunidad se ha mencionado la disponibilidad de H-Probes para VNA utiles en proyectos de antenas LF.

### 24.5 Calculo de Componentes

Para sintonizar una antena a 125kHz:

```
f = 1 / (2 * pi * sqrt(L * C))

# Despejando C:
C = 1 / (4 * pi^2 * f^2 * L)

# Ejemplo: L = 500uH, f = 125kHz
C = 1 / (4 * pi^2 * (125000)^2 * 500e-6) = ~3.24nF
```

---

## Referencias y Recursos

- [[Proxmark3 comandos HF]] - Comandos para 13.56MHz
- [[T55xx troubleshooting]] - Guia detallada de problemas T55xx
- [[Anti-clone evasion]] - Tecnicas avanzadas de evasion
- [[LF antenna design]] - Diseno de antenas LF
- [HID Card Formats](https://www.everythingid.com.au/hid-card-formats-i-15) - Referencia de formatos HID (parcialmente incorrecta para S12906)
- [Hackaday - Sniffing RFID Readers](https://hackaday.com/2018/11/28/sniffing-rfid-readers-with-a-piece-of-paper/) - Sniffer LF con papel
- PCF7935 Datasheet (NXP) - Datasheet oficial (obtenerlo de la fuente oficial de NXP)
- "EM410x RFID Cloned Card Detection System" - White paper sobre deteccion de clones (obtenerlo de su fuente original)
- [PR #2973 - S12906 Format Fix](https://github.com/RfidResearchGroup/proxmark3/pull/2973) - PR de HenryGab corrigiendo formato Simplex 36-bit

---
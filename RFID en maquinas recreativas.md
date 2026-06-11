---
title: "RFID en maquinas recreativas"
aliases:
 - Arcade RFID
 - Arcade NFC
 - Arcade Tokens
 - Arcade Cards
tags:
 - arcade
 - RFID
 - gaming
 - tokens
 - mifare
 - fudan
 - feliCa
 - iso15693
 - proxmark3
 - flipper-zero
date: 2026-06-08
---

# RFID en maquinas recreativas

> [!warning] Uso responsable
> Esta nota documenta investigación defensiva sobre sistemas RFID/NFC, stored value, DRM y modelos de amenaza. No debe usarse para manipular saldos, evadir pagos, clonar credenciales de terceros ni obtener beneficio económico. Las pruebas deben realizarse solo con material propio, laboratorio o autorización explícita.

---

## Indice / Table of Contents

- [[#1. Sistemas de Pago Arcade - Vision General]]
- [[#2. Amusement Connect]]
- [[#3. Andamiro - Fudan Tokens y Chips de Coleccion]]
- [[#4. InterCard]]
- [[#5. EmbedCard (Playwave)]]
- [[#6. SacoaCard]]
- [[#7. Semnox / Chuck E Cheese]]
- [[#8. Tigapo (Nayax)]]
- [[#9. Bandai Namco Passport (Banapass)]]
- [[#10. Sega Aime y Amusement IC Card]]
- [[#11. Konami e-amusement Pass]]
- [[#12. Taito NESYS / NESiCA]]
- [[#13. Battle Gear 3 4 - Taito Keys]]
- [[#14. Dave and Busters]]
- [[#15. Yume Arcade - FeliCa + MFC Hibrido]]
- [[#16. Infineon my-d move lean en Arcades]]
- [[#17. Analisis de clonabilidad y Magic Tags para Arcade]]
- [[#18. Emulacion - Flipper Zero y Chameleon Ultra]]
- [[#19. Implantes RFID para Arcade]]
- [[#20. Comandos Proxmark3 para Arcade]]
- [[#21. Troubleshooting]]
- [[#22. Responsable Disclosure y Etica]]
- [[#23. Hallazgos Criptograficos y de Seguridad]]
- [[#24. Coleccionismo y Catalogacion (randydex)]]
- [[#25. Referencias y Recursos Externos]]

---

## 1. Sistemas de Pago Arcade - Vision General

> [!info] Dato Clave
> La gran mayoria de arcades modernos usan **sistemas server-side**: la tarjeta/tag solo contiene un identificador (UID o numero de tarjeta), y el saldo/creditos se almacenan en un servidor remoto. Manipular la tarjeta fisicamente NO altera el saldo.

Los principales sistemas de pago arcade identificados son:

| Sistema | Tecnologia | Almacenamiento | Fabricante |
|---------|-----------|----------------|------------|
| InterCard | MFC 1K, MFU, Magstripe | Server-side | InterCard |
| EmbedCard / Playwave | MFU (Infineon SLE 66R01L), MFC, Magstripe | Server-side | Embed |
| SacoaCard | Magstripe, NFC | Server-side | Sacoa |
| Semnox | MFC 1K | Server-side | Semnox |
| Amusement Connect | MFC 1K (Fudan) | Server-side | Amusement Connect |
| Tigapo (Nayax) | NTAG213 | Server-side | Nayax |
| Dave & Busters | MFU EV1, MFU 11, NTAG203, Magstripe | Server-side | Embed (modificado) |
| Bandai Namco Passport | MFC 1K EV1, FeliCa | Server-side | Bandai Namco |
| Sega Aime | MFC 1K, FeliCa Lite S | Server-side | Sega |
| Konami e-amusement | ISO 15693, FeliCa | Server-side | Konami |
| Taito NESiCA | MFU, FeliCa | Server-side | Taito |

> [!warning] Regla General
> En discusiones de comunidad se ha observado que no se ha encontrado ningun arcade basado en NFC que no sea server-side. No se ha documentado ningun arcade que almacene valor en la tarjeta de forma que pueda ser manipulado client-side.
> **Estado:** observado en comunidad.

---

## 2. Amusement Connect

### 2.1 Descripcion General

Amusement Connect es un sistema de pago arcade norteamericano con sede cerca de Detroit. Los readers usan tarjetas **MFC 1K Fudan** que solo almacenan el UID. El numero de tarjeta impreso es una conversion decimal del UID invertido.

> [!tip] Algoritmo de Card Number
> Si el UID es `1A 2B 3C 4D 5E 6F`, el numero impreso se obtiene:
> 1. Invertir los bytes: `6F 5E 4D 3C 2B 1A`
> 2. Convertir a decimal
> 3. Ese es el numero impreso en la tarjeta
> **Cualquier MFC** (incluso con sectores bloqueados) puede ser cargado en un kiosk Amusement Connect porque solo lee el UID.

### 2.2 Detalles Tecnicos de Readers

| Componente | Detalle |
|-----------|---------|
| Readers Gen1-Gen3 | ESP32 + RFID module + LCD en caja 3D impresa |
| Reader Gen4 | Mass-produced con LED rings y pantalla color |
| Conectividad | WiFi |
| Harness | Ticket Mech: 12V, 5V enable, 5V power, GND |
| Coin switch | Normalmente pulled to ground (algunos a 3.3V o 5V) |

> [!warning] Bug Gen3 - Bricking
> Si en boot el voltaje 12V es <10V Y el reader no conecta a WiFi dentro de 30 segundos, el watchdog reinicia durante el desbloqueo del flash chip, briquendose.
> **Solucion Gen3:** Firmware con two-stage bootloader + modo recovery.
> **Solucion Gen4:** Rediseno completo del circuito de potencia.

### 2.3 Integracion en Cabinets

Para integrar readers arcade en cabinets existentes:

1. Usar el **Ticket Mech Harness** (12V power, 5V enable, 5V power, GND)
2. Coin switches normalmente pulled to ground, algunos necesitan pull-up a 3.3V o 5V
3. Conectar cabinet ground al power supply ground
4. Verificar voltaje de coin door lights (5VDC a 24VDC, incluso AC)

### 2.4 Offline Mode Card

Amusement Connect tiene tarjetas de **modo offline** que almacenan valor localmente. Estas son extremadamente raras y no se han analizado en profundidad.

---

## 3. Andamiro - Fudan Tokens y Chips de Coleccion

### 3.1 Sistema de Doble Fase - Tokens

Andamiro usa un sistema de autenticacion de **doble fase** para sus tokens:

1. **Fase RFID**: El mech verifica que el token sea un **clon Fudan Mifare Classic** valido
2. **Fase Optica**: Un **LG-217L3 Photo Sensor** verifica el **color** del token

> [!info] Componentes del Redeem Machine
> - `AKIS0PCB008`: Sensor de color
> - `AKIS0PCB005`: Sensor RFID

### 3.2 Estructura de Datos - Fudan Tokens

**Block 0:**
```
05 00 = Customer ID (CID)
02 90 = Manufacturer ID (MID)
```

**Block 1:**
```
0E CF ED xx = Chip Serial Number (UID)
```
Los ultimos 2 bits de Block 1 parecen estar asociados a companias especificas, pero no se verifica en el kiosk.

### 3.3 Dump de Tokens

```
<DUMP_SINTETICO>
[=] sec | blk | data | ascii
[=] -----+-----+-------------------------------------------------+-----------------
[=] 0 | 0 | <UID_EJEMPLO> 08 04 00 ... | ................
[=] | 1 | 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 | ................
[=] | 2 | 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 | ................
[=] | 3 | FF FF FF FF FF FF FF 07 80 69 FF FF FF FF FF FF | .........i......
```

> [!tip] Hallazgo Clave
> El mech **no verifica UID ni memory blocks**. Solo comprueba que sea un Fudan Mifare Classic Clone valido y, por la fase optica, el color del token. Esta validacion debil (sin binding a UID ni a contenido de memoria) es una debilidad de diseno: la autenticacion descansa en propiedades triviales de replicar en lugar de en una credencial verificada server-side.

### 3.4 Andamiro Collector Cards (Marvel)

Las tarjetas coleccionables de Andamiro (Avengers, WWE, Spongebob, etc.) usan **Fudan** con ATQA/SAK `0005/0A`.

**UID distribution en 304 tarjetas analizadas:**

| Personaje | UID terminado en 12 | 13 | 15 | 16 | 17 |
|-----------|---------------------|-----|-----|-----|-----|
| Thor (36) | 3 | 1 | 2 | 0 | 30 |
| Dr. Strange (36) | 1 | 2 | 4 | 1 | 28 |
| Iron Man (40) | 2 | 2 | 3 | 2 | 32 |
| Captain America (42) | 2 | 0 | 2 | 0 | 38 |
| Hulk (35) | 2 | 2 | 0 | 4 | 27 |
| Hawkeye (39) | 4 | 0 | 2 | 0 | 33 |
| Captain Marvel (37) | 1 | 2 | 1 | 3 | 30 |
| Black Panther (38) | 2 | 0 | 1 | 1 | 35 |

> [!info] Lectura rapida de UIDs
> Para escanear muchas tarjetas rapidamente, usar:
> `hf fudan reader -@`
> y presentar las tarjetas al PM3 una por una. (Tecnica reportada en discusiones de comunidad.)

### 3.5 Cards RFID vs Non-RFID

| Numero atras | Tipo | Notas |
|-------------|------|-------|
| R01-R09 | Fudan RFID | Verificable por NFC |
| 001-009 | Sin RFID | Mas delgadas, susceptibles a danio |

Cartas raras por serie:
- **Avengers**: Thanos (009/R09) es la carta rara
- **WWE**: The Rock (001/R01) es la carta rara; Undertaker (007/R07) es bonus
- **Spongebob**: Gary the Snail (005/R05)

### 3.6 Handshake Fudan - Analisis de Sniffing

En discusiones de comunidad se ha documentado experimentalmente el analisis de los sniff de comunicacion entre reader y chip Fudan:

1. Reader envia `26H` (REQA) -> Chip responde con CID (`05 00`)
2. Secuencia de comandos repetidos con datos cambiantes
3. Posible handshake tipo **triple-pass** similar a Mifare
4. Reader envia `6008` -> Chip responde con 4 bytes (`Rb`)
5. Chip espera `Ra0-Ra7` como respuesta

Comandos raw usados para testing:
```
hf 14a raw -akv -b 7 26
hf 14a raw -ackv 6008
```

> [!warning] Sniffing de Fudan
> `hf 14a sniff -rc` recomendado, pero el coil del mech puede ser demasiado debil para buen sniff. Se obtiene mejor resultado con **raw sniff** entre mech y chip.

---

## 4. InterCard

### 4.1 Descripcion

InterCard es uno de los sistemas arcade mas extendidos globalmente. Usa credenciales con un **site code** de 4 digitos que limita la tarjeta al venue especifico.

### 4.2 Extraccion de Site Code

| Medio | Metodo |
|-------|--------|
| **Magstripe** | Track 2, primeros 4 digitos antes del `=` en modo ISO |
| **MFC** | Primeros 4 bytes de Sector 1 convertidos a ASCII |
| **MFU** | Block 04 |

Formato Track 2:
```
XXXX=YYYYYYYYYYYYYYYY
X = Site Code (4 digitos)
Y = Account Number
```

### 4.3 Detalles del Site Code

- Rango actual: `0001-9999` (todos numericos, no se han observado letras)
- Aproximadamente 8000 sites activos
- Son unicos: presentar una InterCard de otro site genera error "Invalid Site Code"
- Re-uso solo cuando un negocio toma otro y quiere continuidad

> [!info] Downgrade MFU -> MFC
> En discusiones de comunidad se ha documentado que venues con InterCard pueden **downgradear** sus MFUs a MFCs siempre que:
> - Sector 1 contenga: Site Code + Card Number + Checksum
> - UID no es verificado
> - El formato es por tanto compatible entre tarjetas que comparten estructura de Sector 1.
> **Estado:** observado en comunidad.

### 4.4 Datos de Tarjeta

Solo contiene identificacion; **todo es server-side**. El dump muestra:
- Sector 0: UID y manufacturer data
- Sector 1: Site code + card number + checksum
- Resto: datos en blanco

---

## 5. EmbedCard (Playwave)

### 5.1 Descripcion

EmbedCard es otro sistema arcade ampliamente usado. Dave & Busters usa una version modificada. Recientemente introdujeron **Playwave Contactless** en formato wristband.

### 5.2 Formatos

- **Magstripe**: Site code en Track 2 (formato similar a InterCard)
- **MFU**: Infineon SLE 66R01L / my-d move lean
- **MFC**: En algunas implementaciones
- **Wristbands**: Disponibles para uso en eventos (birthday kid en CEC)

### 5.3 Datos Magstripe

```
XXXX YYYYY ZZZZZZZZZZ
X = Global Site Code (4 digitos)
Y = Checksum desconocido (5 digitos)
Z = Card Number impreso (sin CVV)
```

> [!info] Formato del numero impreso
> El numero de tarjeta sigue el formato `XXXX YYYYY ZZZZZZZZZZ` (Global Site Code, checksum y Card Number). El mismo formato aparece reflejado en el magstripe.

### 5.4 Reader recomendado para magstripe

**MSR605X** - recomendado en discusiones de comunidad para leer datos de magstripe arcade.

### 5.5 Dave & Busters - Embed Modificado

D&B usa EmbedCard pero con diferencias:
- CVV de **4 digitos** (no 3 como estandar)
- Magstripe con encoding custom - no consistente con otros Embed
- No aparece site code embebido en el magstripe
- Diferentes tipos de tarjeta segun fecha de emision: MFU EV1, MFU 11, NTAG203
- Tarjetas de staff usan tecnologia diferente (no discutida publicamente)
- Membresia en ciclo de 12 meses; las tarjetas se re-emiten al cambiar de tier

---

## 6. SacoaCard

### 6.1 Descripcion

SacoaCard es un sistema arcade server-side. Usa **barcodes** en las tarjetas con un formato tipo:
```
4200000 + CVV
```
Las tarjetas pueden tener incrementos secuenciales que permiten deducir el patron de numeracion.

### 6.2 API Monitoring

Se creo un **bot personalizado** que monitorea si los card readers estan online (no es API especifica de Sacoa, sino monitoreo general de la comunidad).

---

## 7. Semnox / Chuck E Cheese

### 7.1 Access Keys - Chuck E Cheese

**Guest Card - Sector 1 Key A:**
```
4E4F584D2105 (ASCII: NOXM!)
```

**Dump Sector 1 (Guest):**
```
[=] 1 | 4 | 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 | ................
[=] | 5 | 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 | ................
[=] | 6 | BB 05 00 00 00 00 00 00 00 00 00 00 00 00 00 00 | ................
[=] | 7 | 4E 4F 58 4D 21 05 FF 07 80 69 FF FF FF FF FF FF | NOXM!....i......
```

**Suspected Admin Card - Sector 1 Key A:**
```
4B214D304E4F (ASCII: K!M0NO)
```

> [!info] Origen de las Keys
> - `NOXM!` = parte del nombre "Semnox" invertido/parcial
> - `K!M0NO` = "Kimono" - posiblemente nombre de portal web interno
> - La key de Korea differia en solo un digito hexadecimal, confirmando que es la **key generica Semnox** para todos los venues, no por-location.

### Caso de estudio

```
[+] -----+-----+--------------+---+--------------+----
[+] Sec | Blk | key A |res| key B |res
[+] -----+-----+--------------+---+--------------+----
[+] 000 | 003 | FFFFFFFFFFFF | D | FFFFFFFFFFFF | D
[+] 001 | 007 | 4E4F584D2105 | D | FFFFFFFFFFFF | D
[+] 002 | 011 | FFFFFFFFFFFF | D | FFFFFFFFFFFF | D
[+] -----+-----+--------------+---+--------------+----
```

```
<DUMP_SINTETICO>
[=] -----+-----+-------------------------------------------------+-----------------
[=] sec | blk | data | ascii
[=] -----+-----+-------------------------------------------------+-----------------
[=] 0 | 0 | <UID_EJEMPLO> 08 04 00 ... | ................
[=] | 1 | 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 | ................
[=] | 2 | 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 | ................
[=] | 3 | FF FF FF FF FF FF FF 07 80 69 FF FF FF FF FF FF | .........i......
[=] 1 | 4 | 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 | ................
[=] | 5 | 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 | ................
[=] | 6 | BB 05 00 00 00 00 00 00 00 00 00 00 00 00 00 00 | ................
[=] | 7 | 4E 4F 58 4D 21 05 FF 07 80 69 FF FF FF FF FF FF | NOXM!....i......
```

### 7.3 Testing de Admin Key

- Cambiar las access keys de Guest a Admin **no funciona** en los juegos (rechazada)
- En kiosk de balance, tarda mas en fallar (consulta remota vs cache local)
- La tarjeta con keys alternativas funciona igual que Guest en cuanto a datos

### 7.4 PR al Proxmark3

Las guest access keys fueron PR'd al repositorio de Proxmark3:
- Semnox default MFULC key
- Sample keys derivadas de la key principal
- Commit: `168b9eea7a5b159ef840b779050a238f48b37dc3`

---

## 8. Tigapo (Nayax)

### 8.1 Descripcion

Tigapo por Nayax es un sistema arcade que usa **NTAG213** con password default.

> [!info] Datos Tecnicos
> - Tag: NTAG213
> - Password: Default (sin cambiar)
> - Datos: No cambian credential-side; todo server-side
> - Card Number: 7-byte UID
> - Las NTAG213 de un venue pueden **funcionar en otros venues** Tigapo

### 8.2 Cross-Venue Compatibility

En un caso practico se reporto que una tarjeta Tigapo obtenida en un venue funciono en otro venue diferente. El sistema solo usa el UID como identificador.
**Estado:** observado en comunidad.

---

## 9. Bandai Namco Passport (Banapass)

### 9.1 Descripcion

El Bandai Namco Passport es la tarjeta arcade mas analizada. Usa **MFC 1K EV1** con access keys **no-default pero estaticas** (ya incluidas en el diccionario del PM3).

### 9.2 Access Keys Completas

Todas las keys estan en el diccionario `mfc_default_keys.dic` del Proxmark3:

```
6090D00632F5
019761AA8082
574343467632
A99164400748
62742819AD7C
CC5075E42BA1
B9DF35A0814C
8AF9C718F23D
58CD5C3673CB
FC80E88EB88C
7A3CDAD7C023
30424C029001
024E4E44001F
ECBBFA57C6AD
4757698143BD
1D30972E6485
F8526D1A8D6D
1300EC8C7E80
F80A65A87FFA
DEB06ED4AF8E
4AD96BF28190
000390014D41
0800F9917CB0
730050555253
4146D4A956C4
131157FBB126
E69DD9015A43
337237F254D5
9A8389F32FBF
7B8FB4A7100B
C8382A233993
7B304F2A12A6
FC9418BF788B
```

> [!info] Sector 0 Key B - Dos variantes
> - `019761AA8082` - Usada en Banapassports antiguos (compartida con black Sega Aime MFC)
> - `574343467632` - Usada en Banapassports modernos

### 9.3 Estructura de Datos

**Block 0:** UID + Manufacturer data
**Block 1:** Data (checksum desconocido)
**Block 2:** `000000000000` + Access Code en texto plano
```
00000000000030123456789012345678
```
> En Banapassports antiguos, Block 2 puede ser un Value Block.

### 9.4 Validacion del Reader

El reader Bandai Namco verifica:
1. Sector 0 tiene Blocks 0-2 validos
2. Todas las keys de Banapass estan cargadas correctamente

**Sigue siendo valido cuando:**
- Se cambian las ACL (access conditions)
- Se modifican Blocks 0-2 de Sectors 1-15 (solo verifica que Key A|B esten cargadas)

**Es invalido cuando:**
- Sector 0 no tiene Block 0-2 valido

### 9.5 Analisis de clonabilidad - Randytags

> [!tip] Metodo "Randytag"
> Una "randytag" es un CUID (magic tag) programado con datos de Bandai Namco Passport.
> Proceso:
> 1. Copiar Blocks 0-1 verbatim del original
> 2. Blocks 3-63: escribir con access conditions `08778F`
> 3. Cargar las keys de Banapass en cada sector
> 4. Block 2 puede ser ceros o cualquier dato ASCII
> Funciona en: **Chunithm, maimai DX BUDDiES PLUS, Taiko, Wangan Midnight 6RR, IDAC**
> No funciona (o es lento): Lectura en Sega Aime readers requiere **reposicionar la tarjeta y mantenerla plana**

### 9.6 SAK Swapping

> [!warning] SAK Swapping como senal de deteccion
> Algunos Banapassports tienen `88` en Block 0 donde deberia ser `08`. Esto causa que el SAK anticol cambie a `88`. Desde el lado del operador, esta discrepancia entre el SAK anunciado y el valor esperado es una **senal pasiva de deteccion de clones**: un sistema robusto puede comparar el SAK observado contra el del tipo de tarjeta legitimo para detectar magic tags mal configurados.
> ```
> Legitimo:  <UID_EJEMPLO> 08 0400 ...   (SAK = 08)
> Anomalo:   <UID_EJEMPLO> 88 0400 ...   (SAK = 88, divergente -> posible clon)
> ```

### 9.7 Emulacion

- **Flipper Zero**: Emulacion FeliCa funciona en AIC; iso15693 e-amusement roto desde NFC refactoring
- **Chameleon Ultra**: Emulacion MFC Banapass funciona en Aime readers
- **Flipper Zero MFC**: NO funciona en Aime readers (a fecha de marzo 2026)
- Lectura en Sega readers es **lenta** - requiere paciencia y reposicionamiento

### 9.8 Hardnested Attack

Se obtuvieron todas las keys de un Banapass endurecido en **13 minutos** usando hardnested:

```
[+] -----+-----+--------------+---+--------------+----
[+] Sec | Blk | key A |res| key B |res
[+] -----+-----+--------------+---+--------------+----
[+] 000 | 003 | 6090D00632F5 | 1 | 574343467632 | 1
[+] 001 | 007 | A99164400748 | 1 | 62742819AD7C | 1
[+] 002 | 011 | CC5075E42BA1 | 1 | B9DF35A0814C | 1
[+] 003 | 015 | 8AF9C718F23D | 1 | 58CD5C3673CB | 1
[+] 004 | 019 | FC80E88EB88C | 1 | 7A3CDAD7C023 | 1
[+] 005 | 023 | 30424C029001 | 1 | 024E4E44001F | 1
[+] 006 | 027 | ECBBFA57C6AD | 1 | 4757698143BD | 1
[+] 007 | 031 | 1D30972E6485 | 1 | F8526D1A8D6D | 1
[+] 008 | 035 | 1300EC8C7E80 | 1 | F80A65A87FFA | 1
[+] 009 | 039 | DEB06ED4AF8E | 1 | 4AD96BF28190 | 1
[+] 010 | 043 | 000390014D41 | 1 | 0800F9917CB0 | 1
[+] 011 | 047 | 730050555253 | 1 | 4146D4A956C4 | 1
[+] 012 | 051 | 131157FBB126 | 1 | E69DD9015A43 | 1
[+] 013 | 055 | 337237F254D5 | 1 | 9A8389F32FBF | 1
[+] 014 | 059 | 7B8FB4A7100B | 1 | C8382A233993 | 1
[+] 015 | 063 | 7B304F2A12A6 | 1 | FC9418BF788B | 1
```

### 9.9 Variantes Regionales

| Region | Tipo | Notas                              |
|--------|------|-------|
| Japon | FeliCa (AIC) | Compatible con Konami, Sega, Taito |
| Internacional | MFC 1K | Cards blancas o rojas              |
| Singapur | MFC 1K | Batch code formato `2xxMS1A`       |

Batch code en esquina inferior derecha del reverso: formato `2xxMS1A` (MFC EV1).

---

## 10. Sega Aime y Amusement IC Card

### 10.1 Evolucion de Aime

1. **Legacy Black MFC Aime**: MFC 1K, keys compartidas con Banapass antiguo (`019761AA8082`)
2. **White AIC FeliCa**: FeliCa Lite S, compatible con todos los fabricantes del consorcio
3. **Modern AIC**: Estandar Amusement IC Card

### 10.2 Amusement IC Card Consortium

El consorcio AIC permite que una sola tarjeta funcione en juegos de:
- **Sega** (Aime)
- **Bandai Namco** (Banapass)
- **Konami** (e-amusement)
- **Taito** (NESiCA)

> [!info] Dato
> Fuera de Japon, los Bandai Namco Passports vendidos son MFC 1K, no FeliCa.

### 10.3 Lectura en Aime Readers

En discusiones de comunidad se ha documentado que los Aime readers **pulsan** el campo RF en vez de mantenerlo constante (a diferencia de otros readers). Esto podria explicar problemas de emulacion.
**Estado:** observado en comunidad; hipotesis sobre la causa de los problemas de emulacion pendiente de validar.

### 10.4 Testing de Emulacion en Sega (marzo 2026)

| Dispositivo | MFC Banapass | FeliCa AIC | Notas |
|-------------|-------------|------------|-------|
| Flipper Zero | No funciona | Si funciona | NFC refactoring rompio iso15693 |
| Chameleon Ultra | Si funciona | ? | MFC funciona en Aime readers |
| Randytag (CUID) | Si funciona | N/A | Lectura lenta en Sega |

---

## 11. Konami e-amusement Pass

### 11.1 Variantes

| Variante | Tecnologia | Notas |
|----------|-----------|-------|
| Gray ISO 15693 | ISO 15693 (SLI/SLIX) | Legacy, aun funciona |
| FeliCa AIC | FeliCa | Moderna |

### 11.2 Emulacion

- **Flipper Zero**: Emulacion FeliCa de e-amusement funciona en juegos Konami
- **Flipper Zero**: Emulacion ISO 15693 del gray pass **rota** desde NFC refactoring (>1 year)
- **Konami games**: Permiten emulacion FeliCa AIC pero NO iso15693 e-amusement pass

### 11.3 Datos de Autenticacion

- Verifica UID + posiblemente `W_OK` en la ultima page
- No usa los datos de los sectores para autenticacion
- Los Access Codes impresos en el reverso son verificados server-side

---

## 12. Taito NESYS / NESiCA

### 12.1 Evolucion

| Sistema | Periodo | Tecnologia |
|---------|---------|-----------|
| NESYS (pre-NESiCA) | ~2005-2010 | MFC, game-specific |
| NESiCA Gen 1 | ~2010 | MFU |
| NESiCA Gen 2 (blue) | ~2013 | MFU |
| NESiCA FeliCa (AIC) | Moderna | FeliCa |

> [!info] NESYS = Network Entry System; NESiCA = Network Entry System Intelligent Card

### 12.2 NESiCA MFU - Seguridad

- Keys MFU son **default** (completamente legibles)
- Numero de serial en texto plano en los datos
- **Pero**: el juego verifica que el UID coincida con el serial number
- Si el UID no coincide con el serial -> **rechazado**
- Re-escribir datos a otra tarjeta sin cambiar UID -> **no funciona**
- Se necesita **clonacion 1:1** (UID + OTP + data reflejados)

### 12.3 Serial Numbers NESiCA

- Todos los NESiCA cards contienen `7020 3920` en el serial
- Cards son secuenciales desde fabrica (confirmado con box de 100)

### 12.4 Tekken 6 Player Cards

Los "Player Cards" de Tekken 6 usan las **mismas keys** que el Bandai Namco Passport (precursor tecnologico):
- MFC 1K con keys estaticas
- Datos guardados en la tarjeta (400 saves max)
- 2 copias de save data (recent + previous) contra corrupcion
- Permitia transferir datos de una tarjeta a otra (stacking)
- Ranking internacional via servidor

### 12.5 Super Street Fighter 4 (Taito/NeSYS)

Keys estaticas pero **diferentes** a Tekken 6/Banapass:

```
[+] -----+-----+--------------+---+--------------+----
[+] Sec | Blk | key A |res| key B |res
[+] -----+-----+--------------+---+--------------+----
[+] 000 | 003 | 4B6F74696174 | S | 6F746961744B | N
[+] 001 | 007 | 4176696E7520 | N | 76696E752041 | H
[+] 002 | 011 | 576C61737265 | H | 6C6173726557 | H
[+] 003 | 015 | 416962616320 | H | 696261632041 | H
[+] 004 | 019 | 42622074656E | H | 622074656E42 | H
[+] 005 | 023 | 416174363030 | H | 617436303041 | H
[+] 006 | 027 | 5475206F7469 | H | 75206F746954 | H
[+] 007 | 031 | 41726576696E | H | 726576696E41 | H
[+] 008 | 035 | 4B63206C6173 | H | 63206C61734B | H
[+] 009 | 039 | 41656E696261 | H | 656E69626141 | H
[+] 010 | 043 | 5A3030622074 | H | 30306220745A | H
[+] 011 | 047 | 557469617436 | H | 746961743655 | H
[+] 012 | 051 | 48696E75206F | H | 696E75206F48 | H
[+] 013 | 055 | 496173726576 | H | 617372657649 | H
[+] 014 | 059 | 52626163206C | H | 626163206C52 | H
[+] 015 | 063 | 4F2074656E69 | H | 2074656E694F | H
```

> [!info] Keys ASCII
> Las keys son texto ASCII en hex. Key A del Sector 0: `4B6F74696174` = "Kotiat" (posiblemente katakana romanizado). Las keys Key B son el reverse de Key A.

### 12.6 OTP Algo - NESiCA Blue

> [!warning] Hallazgo Criptografico
> El algoritmo OTP de NESiCA se ha documentado experimentalmente como **lineal**. Una funcion OTP lineal es una debilidad de diseno: la falta de no-linealidad implica que el espacio de credenciales validas es predecible y existe **riesgo de colision/acceso cruzado entre cuentas**, ya que distintas tarjetas pueden derivar a valores relacionados.
> **Estado:** confirmado experimentalmente en comunidad.

En discusiones de comunidad se reporto tambien haber reverseado el algoritmo OTP, aunque no se ha publicado por preocupaciones sobre colisiones de card numbers en servidores privados.

---

## 13. Battle Gear 3/4 - Taito Keys

### 13.1 Descripcion

Battle Gear 3/4 usa llaves fisicas con **RFID I-CODE** embebido en la cabeza de la llave. El reader usa el **Omron V720S** series.

> [!info] Especificaciones
> - BG3: Omron V720S, posiblemente I-CODE Generation 1
> - BG4: Compatible con BG3 reader (lee sector incorrecto pero compatible)
> - UID: 6 o 7 bytes dependiendo de BG3 o BG4
> - Solo usa el UID para autenticacion (todo server-side)

### 13.2 Versiones de Keys

| Version | Descripcion | RFID |
|---------|------------|------|
| BG3 Japon | Caja amarilla | I-CODE Gen 1 (posiblemente) |
| BG4 Japon | Caja roja/negra | I-CODE compatible |
| BG3 English | Edicion limitada | Chip visible en cabeza transparente |
| BG4 Display key | Edicion especial | Chip visible |

### 13.3 Dificultades de Lectura

- PM3 no puede leer las keys que no tienen chip visible (posiblemente I-CODE Gen 1, pre-SLIX)
- `hf tune` muestra voltage drop, confirmando presencia de coil
- Una hipotesis tecnica planteada es que podria estar en **privacy mode** (ISO 15693). **Estado:** hipotesis tecnica pendiente de validar.

### 13.4 KYOU/TAI User Agent

El servidor NESYS de BG3 usa user-agent `BG3KYOUTAI`:
- `KYOUTAI` (筐体) = "gabinete de computadora" / "cabinet"
- `TAI` = Taito
- Servidor custom con HTTP requests invalidos segun RFC

---

## 14. Dave and Busters

### 14.1 Sistema

D&B usa una version **modificada** de EmbedCard:
- Tarjetas: MFU EV1, MFU 11, NTAG203 (varia por fecha de emision)
- Staff cards usan tecnologia diferente
- Magstripe custom (no sigue formato estandar Embed)
- Membresia en ciclo de 12 meses
- App movil con Apple/Google Wallet (e-Powercard)

### 14.2 Variantes de Tarjeta

| Tier | Color | Notas |
|------|-------|-------|
| Player | Estandar | Level basico |
| Icon | Intermedio | Descuentos |
| Legend | Premium | Beneficios maximos |

Las tarjetas se **re-emiten** al cambiar de tier porque es el global card number el que asigna el tipo de membresia.

---

## 15. Yume Arcade - FeliCa + MFC Hibrido

### 15.1 Descripcion

**Yume Arcade** (Toronto, Canada) es el primer caso conocido de arcade que usa **FeliCa** como tarjeta de pago, con la peculiaridad de que la misma tarjeta tambien funciona como **Amusement IC Card**.

### 15.2 Variantes

| Tarjeta | Tecnologia | Datos |
|---------|-----------|-------|
| Negra | FeliCa + Amusement IC | Full functionality |
| Blanca | MFC 1K | Default keys, null data |

> [!info] Sistema Custom
> Los co-fundadores construyeron su POS desde cero usando credenciales compradas a un fabricante desconocido. Probablemente usan solo **UID authentication** para ambas tecnologias.

---

## 16. Infineon my-d move lean en Arcades

### 16.1 Ejemplo - arcade europeo

Dump de tarjeta arcade (venue europeo):

```
[=] --- Tag Information --------------------------
[+] TYPE: INFINEON my-d move lean (SLE 66R01L)
[+] UID: <UID_EJEMPLO>
[+] UID[0]: 05, Infineon Technologies AG Germany
[+] BCC0: F3 ( ok )
[+] BCC1: 0A ( ok )
[+] Internal: 15
[+] Lock: F0 00 - 1111000000000000
[+] OTP: 00 00 00 00
[=] --- Fingerprint
[=] n/a
```

Pages 4-7 bloqueadas con datos, resto vacio. Sin magstripe. Probablemente EmbedCard server-side.

---

## 17. Analisis de clonabilidad y Magic Tags para Arcade

### 17.1 Tipos de Magic Tags

| Tipo | Descripcion | Uso Arcade |
|------|------------|-----------|
| **Gen1a** | Magic classico, full block write | Banapass, CEC |
| **CUID** | UID-changeable, MFC | Banapass (recomendado en discusiones de comunidad) |
| **FUDAN** | Fudan magic | Amusement Connect tokens |
| **ISO 15693 magic** | SLI/SLIX magic | AM.Pass, e-amusement |
| **UMC** | Universal Magic Card | NTAG213 (Tigapo) |
| **FeliCa magic** | No existe comercialmente | No disponible |

### 17.2 Proceso de Analisis de clonabilidad - Bandai Namco Passport

```
# 1. Autopwn para obtener keys y dump
hf mf autopwn --1k -f mfc_default_keys.dic

# 2. Escribir a CUID magic tag
# Usar MIFARE Classic Tool (Android) o PM3:

# 3. Via PM3:
hf mf restore --ka -k <keyfile> -f <dump_file>

# 4. Para magic tags Gen1a:
hf mf cload -f <dump_file>
```

> [!warning] Gen1a vs CUID
> `cload` solo funciona con magic tags Gen1a. Para tags que no son Gen1a, usar `hf mf restore` con los parametros correctos.

### 17.3 Analisis de clonabilidad via MIFARE Classic Tool (MCT)

1. Crear archivo `.keys` con todas las Banapass keys
2. Hacer full read con las keys cargadas
3. Escribir dump a CUID
4. Cambiar ACL a `08778F` si es necesario
5. Habilitar escritura a Sector 0

> [!tip] Archivo de Keys para MCT
> Crear un archivo de texto con todas las keys Banapass (ver seccion 9.2) y cargarlo en MCT antes de hacer el dump.

### 17.4 Restoring Dump Corrupto

Si un dump tiene bloques con error de lectura:

```bash
# Re-autopwn el original y usar el keyfile generado
hf mf autopwn --1k -f mfc_default_keys.dic

# Restore con force si es necesario
hf mf restore --force --ka -k <keyfile> -f <dump_file>
```

### 17.5 Magic Tags y Cross-Platform

- Una magic tag **no puede** contener datos de InterCard y Sacoa simultaneamente (ambos usan Sector 1)
- ISO 15693 magic tags son menos comunes que MFC magic tags
- Los implants usan ISO 15693 magic para AM.Pass y e-amusement

---

## 18. Emulacion - Flipper Zero y Chameleon Ultra

### 18.1 Estado de Emulacion (actualizado a mayo 2026)

| Sistema | Flipper Zero | Chameleon Ultra | Notas |
|---------|-------------|-----------------|-------|
| Banapass MFC | No (Sega) / No testeado (otros) | Si (Sega Aime) | CU funciona, F0 no |
| AIC FeliCa | Si | ? | Funciona en DDR, SDVX, etc. |
| e-amusement ISO 15693 | No (roto) | ? | Funcionaba antes de NFC refactoring |
| e-amusement FeliCa | Si | ? | En juegos Konami |
| NESiCA MFU | Si (UID) | ? | Solo con UID correcto |
| AM.Pass ISO 15693 | Si | ? | Funciona con magic tag |
| Chuck E Cheese MFC | N/A | N/A | Server-side, clone no tiene efecto |

### 18.2 Problemas con Sega Aime Reader

- El reader **pulsa** el campo RF (no constante como otros)
- Lectura con MFC Banapass en Aime reader es lenta (2+ segundos)
- Chameleon Ultra tiene mejor resultado que Flipper Zero para MFC
- Posiblemente el Aime reader verifica algo adicional que F0 no emula correctamente

### 18.3 FeliCa Emulation en Android

En discusiones de comunidad se ha documentado experimentalmente la emulacion de FeliCa Lite S via Android HCEF:
- HCEF restringe el system code que se puede emular
- Con lsposed en dispositivo rooteado, se pueden eliminar restricciones
- Se desarrollo una app de read/write para FeliCa Lite S
**Estado:** documentado experimentalmente en comunidad.

---

## 19. Implantes RFID para Arcade

### 19.1 Caso practico: implante RFID para arcade de ritmo

En discusiones de comunidad se ha documentado experimentalmente un **implante RFID** para usar en juegos arcade de ritmo:

- Tecnologia: ISO 15693 magic tag
- Juegos verificados: DDR (white+gold), SDVX, Drummania, IIDX, DRS, DAR, Chrono Circle
- No funciona: Pump It Up (lectura demasiado debil) - **solucionado con resonant repeater**
- Encapsulacion pendiente

### 19.2 Consideraciones

- Skin impide la senal - testing con bolsa de saline
- Antenna tuning es critico
- Resonant repeater en phone case soluciona readers debiles
- Se recomienda en comunidad apuntar a la perfeccion en el tuning si es posible, no conformarse con "suficiente"

---

## 20. Comandos Proxmark3 para Arcade

### 20.1 Comandos Generales

| Comando | Parametros | Descripcion |
|---------|-----------|-------------|
| `hf 14a info` | | Informacion ISO14443-A de la tarjeta |
| `hf 14a list` | | Lista tags en el campo |
| `hf 14a reader -@` | | Lectura continua de 14a (encontrar posicion optima) |
| `hf 14a sniff -rc` | | Sniff de comunicacion reader-card |
| `hf 14a config` | `--std` / `--atqa force --bcc ignore --cl2 skip --rats skip` | Configurar parametros 14a |
| `hf search` | | Busqueda automatica de tags |
| `hf tune` | | Verificar sintonia de antena y voltage drop |

### 20.2 Comandos Mifare Classic

| Comando | Parametros | Descripcion |
|---------|-----------|-------------|
| `hf mf info` | | Info detallada de MFC (fingerprint, PRNG, magic) |
| `hf mf autopwn` | `--1k -f mfc_default_keys` | Ataque automatico MFC 1K con diccionario |
| `hf mf auto` | `-k <key> -k <key>...` | Auto-attack con keys especificas |
| `hf mf dump` | | Dump completo de la tarjeta |
| `hf mf cload` | `-f <dump_file>` | Cargar dump a Gen1a magic tag |
| `hf mf restore` | `--ka -k <keyfile> -f <dumpfile>` | Restaurar dump a tarjeta |
| `hf mf restore` | `--force` | Forzar restauracion |
| `hf mf nrfill` | | Nested attack |

### 20.3 Comandos Fudan

| Comando | Parametros | Descripcion |
|---------|-----------|-------------|
| `hf fudan dump` | `--ns` | Dump de tarjeta Fudan (sin signature) |
| `hf fudan reader` | `-@` | Lectura continua de tarjetas Fudan |

### 20.4 Comandos MFU / NTAG

| Comando | Parametros | Descripcion |
|---------|-----------|-------------|
| `hf mfu info` | | Info de MFU / NTAG |
| `hf mfu dump` | `--ns` | Dump MFU sin signature |
| `hf mfu in` | | Identificacion MFU |

### 20.5 Comandos ISO 15693

| Comando | Parametros | Descripcion |
|---------|-----------|-------------|
| `hf 15 info` | | Info de tag ISO 15693 |
| `hf 15 dump` | | Dump ISO 15693 |

### 20.6 Comandos FeliCa

| Comando | Parametros | Descripcion |
|---------|-----------|-------------|
| `hf felica dump` | | Dump de tarjeta FeliCa (nuevo PR mergeado) |
| `hf felica sniff` | | Sniff de comunicacion FeliCa |

### 20.7 Comandos Raw

| Comando | Parametros | Descripcion |
|---------|-----------|-------------|
| `hf 14a raw` | `-akv -b 7 26` | Enviar comando raw con bit framing |
| `hf 14a raw` | `-ackv 6008` | Enviar comando raw con CRC |

### 20.8 Scripts

| Script | Descripcion |
|--------|------------|
| `script run fm11rf08s_recovery.py` | Recuperar keys de FM11RF08S (backdoor) |
| `script run fingerprint_mfc.py` | Fingerprinting avanzado de MFC |

---

## 21. Troubleshooting

### 21.1 Tabla de Problemas y Soluciones

| Problema | Contexto | Solucion |
|----------|----------|----------|
| `Error: No response from Proxmark3` | Durante autopwn | Cambiar cable USB; re-descargar ProxSpace |
| `Error: Static encrypted nonce detected. Aborted` | MFC hardened | Sniff communication con reader para obtener keys via auth |
| `No tag detected or other tag communication error` | HF 14a scan | Ajustar distancia/posicion de la tarjeta; verificar firmware |
| Bad sniff con `hf 14a sniff -rc` | Solo ve chip, no reader | Usar raw sniff; mech coil puede ser demasiado debil |
| SAK incorrecto (`88` vs `08`) | Banapass clone | Modificar byte en Block 0 de `88` a `08` |
| Dump Sector 0 vacio en MCT | Banapass read | Cargar todas las keys en archivo .keys separado |
| `can't find hf-mf-<UID>-dump.bin` | hf mf restore | Especificar dump file completo con `-f` y extension |
| Auth error en todos los bloques | hf mf restore | Usar keyfile correcto (no JSON como keyfile); re-autopwn |
| Clone funciona en Banapass scanner pero no en maimai | Sega Aime | Es problema del tipo de magic tag; usar CUID; reposicionar lentamente |
| PM3 no lee tarjeta que si lee el telefono | Problema comun | Cambiar cable USB; usar `hf 14a reader -@` para encontrar posicion |
| `hf mf restore` falla intermitentemente | MFC | Posicion de antena; mover tarjeta mas arriba/lejos |
| Nuked card recuperada | MFC | `hf mf dump` puede recuperar; reemplazar bloques con error |
| Flipper lee pero PM3 no (wristband) | Distancia | Ajustar distancia con `hf tune` (buscar ~13V vs 9V) |
| Firmware mismatch (RDV4 en Easy) | PM3 | Flashear firmware correcto para PM3GENERIC |
| FeliCa sniff no tiene sentido | Datos repetidos | Reader puede usar data rates >106kbps que PM3 no captura |

### 21.2 Notas sobre Cables USB

> [!warning] Cables USB
> El cable incluido con el PM3 Easy es **notoriamente no confiable**. Siempre usar un cable diferente con data lines confiables.
> Usar el puerto **largo** del PM3 (lado corto) para data/USB.

### 21.3 Distancia de Lectura

Algunas tarjetas necesitan **distancia** del PM3 para leer correctamente:

```bash
# Verificar voltage drop para encontrar posicion optima
hf tune

# Lectura continua para encontrar posicion
hf 14a reader -@
```

### 21.4 ProxSpace Corrupto

Si el entorno ProxSpace esta corrupto:
1. Re-descargar ProxSpace completamente
2. Re-flashear firmware
3. Verificar con `hw ver`

---

## 22. Responsable Disclosure y Etica

### Caso practico: driving range con MFC 1K client-side

> [!warning] Uso responsable
> Análisis de seguridad. Solo sobre hardware/credenciales propios o con autorización; sobre sistemas ajenos es ilegal.

**Contexto:** Se documento un driving range cuyo sistema usa MFC 1K con datos en texto plano almacenados en la propia tarjeta (caso atipico de almacenamiento client-side).

**Hallazgo de seguridad (debilidad de diseno):** el sistema confia el saldo a la propia tarjeta sin validacion server-side. Estructura de datos observada (campos ofuscados), a titulo ilustrativo del esquema:

```
Block 4: <card_number>   (Card Number, texto plano)
Block 5: <balance>       (Balance, texto plano)
Block 6: <timestamp>     (Timestamp)
Block 7: <custom_key>    (Custom Key A, ofuscada)
```

**Implicaciones de seguridad:** al residir el balance en la tarjeta y no validarse en servidor, el valor declarado por la tarjeta no es de confianza. Esto constituye una **debilidad de diseno** (saldo client-side sin validacion server-side), a diferencia de los sistemas arcade server-side habituales donde el dato de la tarjeta es irrelevante. No se reproduce la clave concreta ni el offset por tratarse de un caso real con disclosure.

**Proceso de Responsible Disclosure documentado:**
1. Reportado al IT del venue (con preaviso)
2. Venue dio aprobacion para publicar findings (GitHub primero)
3. Cumplido un periodo de disclosure de 90+ dias
4. Whitepaper publicado: ForeFree_Golfing (proyecto de comunidad)

**Estado:** confirmado experimentalmente en comunidad.

### 22.2 Consejos sobre Disclosure Responsable

> [!warning] Consejo Legal
> En discusiones de comunidad se ha advertido sobre la importancia de consultar la legislacion del propio pais antes de divulgar, para evitar acciones legales. El responsible disclosure es un proceso, no una ley: independientemente de la perspectiva de cada persona, no tiene valor legal por si mismo a ojos de la ley.

Pasos recomendados:
1. Verificar leyes locales
2. Buscar VDP/BB de la empresa
3. Si es CVE-worthy, contactar CVE company local
4. Buscar en BB platforms existentes (podria ser duplicado)
5. Enviar link a la empresa **antes** de publicar
6. Pedir comentarios
7. Trabajar **con** la empresa, no contra ella

### 22.3 Etica en Arcades

> [!warning] Precauciones
> - No sniffear dentro de arcades con personal de seguridad presente
> - Algunos arcades (ej. Timezone) **banean** por posesion de Flipper Zero o tarjetas clonadas
> - No sniffear sin permiso en venues con servidores privados
> - Los datos de tarjetas arcade son generalmente inutiles para manipulacion de saldo (server-side)

---

## 23. Hallazgos Criptograficos y de Seguridad

### 23.1 FM11RF08S Backdoor

En discusiones de comunidad se documento experimentalmente una nueva variante del chip **FM11RF08S**:

```
Block 0: <UID_EJEMPLO> 08 0400 ...90
 ^^ = 05 (manufacturer prefix)
 xxxxxxxxxxxx90 = suffix pattern
```

- Variante **0590** (previamente solo se conocian 0390 y 0490)
- Backdoor key: `A396EFA4E24F`
  - **Procedencia:** backdoor key pública documentada en investigación (familia FM11RF08S, paper eprint 2024/1275); no es secreto privado.
- Static encrypted nonce en chip que no deberia soportarlo
- Descubierto en una instalacion de ocio (generalizado)
- Documentado en paper: https://eprint.iacr.org/2024/1275

> [!info] Paper de referencia
> "Don't run your own crypto" - refiriendose a servidores custom como el de Battle Gear 3.

### 23.2 OTP Lineal en NESiCA

El algoritmo OTP de NESiCA es **lineal** (posiblemente un CRC):
- Una OTP lineal carece de no-linealidad criptografica
- Implica riesgo de colision entre cuentas (espacio de credenciales predecible)
- Documentado experimentalmente en discusiones de comunidad
**Estado:** confirmado experimentalmente en comunidad.

### 23.3 SAK Swapping como Magic Detection

La presencia de `88` en Block 0 (SAK) puede servir como metodo pasivo de deteccion de magic tags sin configuracion adicional por parte del sistema.

---

## 24. Coleccionismo y Catalogacion (randydex)

### 24.1 randydex

En la comunidad se mantiene una base de datos llamada **randydex** que cataloga:
- Site codes de InterCard y EmbedCard globalmente
- Tipos de tarjeta por venue
- Access keys estaticas

### 24.2 PRs al Proxmark3

Desde la comunidad se han contribuido multiples keys al diccionario del PM3:
- Semnox guest keys (CEC)
- Semnox MFULC key
- Super Street Fighter 4 NESYS keys
- Tekken 6 Namco keys
- Bandai Namco Passport keys


### 24.4 Viajes de Recoleccion

- un investigador recogio tarjetas en **Japon** (Osaka, Kyoto, Akihabara, Tokyo, Hiroshima)
- Sets completos de Aime, Banapassport, NESiCA, Chrono Circle
- Pokken Tournament Banapassports son los mas caros (variedad de Pokemon)

---

## 25. Referencias y Recursos Externos

### 25.1 URLs Mencionadas

| Recurso | URL |
|---------|-----|
| ForeFree Whitepaper | ForeFree_Golfing (proyecto de comunidad) |
| Proxmark3 Default Keys PR | https://github.com/RfidResearchGroup/proxmark3/commit/168b9eea |
| FM11RF08S Paper | https://eprint.iacr.org/2024/1275 |
| FCC Report Semnox Reader | https://fcc.report/FCC-ID/G7H-SPRFTR001/5047018 |
| Embed Playwave | https://www.embedcard.com/hardware-solutions/playwave |
| Battle Gear Keys (Mokona) | https://mokonaxvi.sakura.ne.jp/xvi/bg/key.htm |
| PM3 ISO15693 UID Change | https://shop.mtoolstec.com/how-to-change-the-uid-of-iso15693-icode-sli-card-with-proxmark3-x.html |
| Yume Arcade | https://yumearcade.ca/ |
| Laserforce Locations | https://laserforcetag.com/locations/ |
| SEGA WCCF Specs | https://device.report/sega/ctf09904 |
| Proxmark3 Forum - Fudan | http://proxmark.nl/forum/viewtopic.php?id=8257 |
| PM3 Getting Started | https://forum.dangerousthings.com/t/getting-started-with-the-proxmark3-easy/9050 |
| Equip - SAK Swapping Gist | https://gist.github.com/equipter/3022aea4e371e585ff6e46de637e7769 |

### 25.2 Crosslinks Internos (Obsidian)

- [[RFID Maestro - Comandos Proxmark3]]
- [[Mifare Classic - Guia Completa]]
- [[FeliCa - Analisis y Emulacion]]
- [[ISO 15693 - SLI SLIX SLIX2]]
- [[Magic Tags - Guia de Tipos y Uso]]
- [[Flipper Zero - Compatibilidad RFID]]
- [[Troubleshooting Proxmark3]]
- [[RFID Security - Papers y Hallazgos]]

### 25.3 Herramientas Recomendadas

| Herramienta | Uso |
|------------|-----|
| Proxmark3 | Lectura, dump, clonacion, sniffing |
| Flipper Zero | Lectura, emulacion NFC/LF |
| Chameleon Ultra | Emulacion MFC avanzada |
| MIFARE Classic Tool (Android) | Dump/Write MFC en campo |
| NFC TagInfo by NXP | Identificacion de chips |
| MSR605X | Lectura/escritura magstripe |


---
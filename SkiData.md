---
title: SkiData
aliases:
 - skidata
 - SkiData RFID
 - SkiData access control
 - EM4233
 - EM4237
 - Ski pass RFID
tags:
 - SkiData
 - ski
 - access-control
 - RFID
date: 2026-06-08
---

# SkiData



---

## Tabla de Contenidos

- [[#Overview y Contexto General]]
- [[#Tecnologias de Tags Utilizadas]]
- [[#Comandos Proxmark3 para SkiData]]
- [[#Investigacion sobre TeamAxess]]
- [[#Ingenieria Inversa del Contenido de Tags]]
- [[#Emulacion y Clonacion]]
- [[#Sniffing de Comunicaciones ISO 15693]]
- [[#Seguridad: EM4233 y EM4237]]
- [[#Datasheet y Documentacion]]
- [[#Hardware y Antenas]]
- [[#Sistemas SkiData en Produccion]]
- [[#Troubleshooting]]
- [[#Recursos Externos y Referencias]]
- [[#Linea de Tiempo de la Investigacion]]

---

## Overview y Contexto General

> [!info] Alcance de esta nota
> Esta nota esta dedicada a la investigacion e ingenieria inversa de las tarjetas RFID utilizadas en los sistemas de control de acceso de SkiData (skidata.com). Incluye sistemas de skipass, parking, control de acceso residencial y otras implementaciones.

SkiData es un sistema de control de acceso que utiliza tags [[ISO 15693]] (tambien conocidos como ISO15, NFC-V, Vicinity). Los tags mas comunes son fabricados por EM Microelectronic-Marin (Suiza) y usan los chips EM4233 y EM4237, aunque tambien se han detectado tags NXP ICODE SLI/SLIX/SLIX2 y Texas Instruments.

> [!warning] Nota legal y etica
> El foco de esta documentacion es la educacion, investigacion y comprension de los sistemas RFID. El uso de esta informacion para cometer fraude o accesos no autorizados **no esta respaldado**. Como principio de uso responsable: "stealing is stealing. End of story."

> [!tip] Consenso general sobre dificultad
> La clonacion y manipulacion de tarjetas SkiData es **extremadamente dificil**. En discusiones de comunidad se ha documentado trabajo de varios anos en equipo sobre este problema, descrito como algo que "no es un proyecto de fin de semana". Los principales obstaculos son:
> - Autenticacion mutua entre tag y reader
> - Criptografia propietaria y no documentada
> - Password protection en bloques de memoria
> - Sincronizacion con servidores backend

---

## Tecnologias de Tags Utilizadas

### Chips EM Microelectronic

| Chip | IC ID | Memoria | Seguridad | Notas |
|------|-------|---------|-----------|-------|
| **EM4233** | 0x09 | 52 bloques x 4 bytes (208 bytes) | Password protection, autenticacion unidireccional | Chip mas comun en tarjetas SkiData |
| **EM4237** | 0x0F | 66 bloques x 4 bytes (264 bytes) | AES-128 (Grain-128a), autenticacion mutua | Version nueva, mas segura |

### Chips NXP ICODE

| Chip | Memoria | Seguridad | Notas |
|------|---------|-----------|-------|
| **ICODE SLI** | 64 bloques x 4 bytes | Password basica | Utilizado en TeamAxess |
| **ICODE SLIX** | 64 bloques x 4 bytes | Password mejorada | Variante mejorada |
| **ICODE SLIX2** | 80 bloques x 4 bytes | Password + features extendidos | Usado en instalaciones recientes |

### Estructura del UID

El UID de los tags SkiData comienza con `E0 16` (manufacturer code EM-Marin/Skidata) o `E0 04` (NXP). El primer bloque (block 0) del dump contiene datos que incluyen parte del UID.

> [!info] Fabricante en el UID
> - `E0 16` = EM-Marin SA (Skidata)
> - `E0 04` = NXP (Philips)
> - El byte del fabricante en el byte 5 del UID indica el fabricante (0x16 = EM Microelectronic)

---

## Comandos Proxmark3 para SkiData

### Identificacion y Lectura

| Comando | Descripcion |
|---------|-------------|
| `hf search` | Busqueda automatica de tags HF, identifica tipo ISO 15693 |
| `hf 15 info` | Muestra informacion detallada del tag ISO 15693 |
| `hf 15 dump` | Vuelca toda la memoria del tag a archivo |
| `hf 15 reader` | Lectura rapida del UID y tipo de tag |
| `hf 15 rdblk` | Lectura de un bloque individual |
| `hf 15 dumpmemory` | Vuelca memoria (comando alternativo) |

### Comandos con Parametros

| Comando | Parametro | Descripcion |
|---------|-----------|-------------|
| `hf 15 dump` | (sin parametros) | Usa modo scan, vuelca toda la memoria detectada |
| `hf 15 info` | `-*` | Modo scan automatico |
| `hf 15 rdblk` | `<block_num>` | Lee bloque especifico por numero |

### Sniffing

| Comando | Parametro | Descripcion |
|---------|-----------|-------------|
| `hf 15 sniff` | (standalone) | Captura comunicacion entre tag y reader ISO 15693 |
| (standalone mode) | `HF_15SNIFF` | Modo standalone para sniffing ISO 15693 2SC |

### Simulacion

| Comando | Parametro | Descripcion |
|---------|-----------|-------------|
| `hf 15 sim` | `<UID>` | Simula un tag con el UID dado (solo UID, no datos) |

### Ejemplo de sesion tipica

```
[usb] pm3 --> hf search
[\] Searching for ISO15693 tag...
[+] UID: E0 16 24 66 0B 93 9F 5D
[+] TYPE: EM-Marin SA (Skidata); EM4233 [IC id = 09] 23,5pF CustomerID-102
[+] Valid ISO 15693 tag found

[usb] pm3 --> hf 15 info
[=] --- Tag Information ---------------------------
[+] UID....... E0 16 24 66 0B 93 9F 5D
[+] TYPE...... EM-Marin SA (Skidata); EM4233 [IC id = 09]
[+] SYSINFO... 00 0F 2A 69 CD 26 66 24 16 E0 02 00 33 03 02
[+] DSFID..... 0x02
[+] AFI....... 0x00
[+] IC ref.... 0x02
[+] Tag memory layout (vendor dependent)
[+] 4 bytes/blocks x 52 blocks

[usb] pm3 --> hf 15 dump
[+] Reading memory from tag UID E0 16 24 66 0B 93 9F 5D
[=] saved to binary file hf-15-E01624660B939F5D-dump.bin
[=] saved to json file hf-15-E01624660B939F5D-dump.json
```

> [!warning] Simulacion limitada
> `hf 15 sim` solo simula el UID, NO los datos del tag. Esto es insuficiente para la mayoria de las aplicaciones SkiData donde el reader verifica bloques de datos.

---

## Investigacion sobre TeamAxess

TeamAxess (teamaxess.com) es un sistema de skipass que utiliza tecnologia similar pero diferente a SkiData. Esta linea de investigacion fue desarrollada de forma sostenida en la comunidad.

### Hallazgos clave

> [!note] Estado
> Observaciones procedentes de discusiones tecnicas de comunidad. Valor como pistas de investigacion; validar con muestras propias, documentacion publica o pruebas reproducibles.

> [!info] TeamAxess no es SkiData
> TeamAxess es una implementacion diferente que utiliza tags [[ISO 15693]] SLI/SLIX pero **no esta relacionada con SkiData** propiamente dicha.

- Los tags TeamAxess son SLI/SLIX (ISO 15693)
- Al comparar dumps de multiples tarjetas con el mismo credito, solo **4 bytes cambiaban** en la misma direccion de memoria
- El cambio de "1 dia de ski restante" a "0 dias" era una operacion **XOR** con la misma clave XOR para todas las tarjetas
- El contenido esta **vinculado al UID** del tag: los bytes son diferentes entre tarjetas pero la estructura es la misma
- El sistema funciona con sincronizacion online/offline:
 - Recargas online se sincronizan con backend
 - Al pasar por el torniquete, se verifica credito en el tag
 - Si no hay credito local, se consulta al servidor
 - Sincronizacion del backend aprox. cada 15 minutos

> [!tip] Metodo de diferenciacion observado en comunidad
> 1. Comprar multiples pases de 1 dia
> 2. Dumpear todas las tarjetas antes de usarlas
> 3. Usar las tarjetas (pasar por el torno)
> 4. Dumpear de nuevo y comparar (diff)
> 5. Solo los bytes relevantes al credito cambian
> 6. La operacion aplicada es un XOR con una clave fija

### Datos encontrados en tarjetas TeamAxess

Se ha planteado que en la data de la tarjeta deberia poder encontrarse:
- ID del resort de ski donde la tarjeta es valida
- Temporada para la cual es valida (ej: invierno 2019-2020)
- Tipo de credito (day pass, season pass, medio dia)
- Cantidad de credito restante

---

## Ingenieria Inversa del Contenido de Tags

### Metodo general

> [!tip] Estrategia de reverse engineering
> Aplicar la linea de pensamiento habitual y hacer diff de tantos dumps como sea posible, reduciendo las posibles variables al minimo. Es necesario formular suposiciones sobre el contenido y tratar de validarlas.

### Metodo sistematico

> [!note] Estado
> Metodo observado en comunidad. Pendiente de validar con muestras propias.

1. Ir a un resort de ski y comprar 2x pases diarios
2. Dumpear todo con Proxmark y comparar similitudes y diferencias
3. Al dia siguiente, comprar otros 2x pases diarios
4. Dumpear de nuevo y comparar contra el dia 1
5. Esto ayuda a acotar: diferencias entre tarjetas y diferencias en fechas
6. Una vez claro, examinar diferencias en tipos de tarjeta (1 dia, 2 dias, etc.)

### Estructura tipica de un dump SkiData (EM4233)

```
Block 00: XX XX XX XX (datos del UID/info)
Block 01: 82 18 00 20 (constante en muchos dumps)
Block 02: 00 38 00 00 (constante)
Block 03: 1C 48 33 00 (variable - posiblemente configuracion)
Block 04: 1B 00 00 00 (variable)
Block 05-27: 00 00 00 00 (bloques vacios - posiblemente protegidos por password)
Block 28: 2A 80 53 42 (*.SB - marcador SkiData?)
Block 29: 1F 90 53 42 (..SB - marcador SkiData?)
Block 30: 33 00 00 00 (variable)
Block 31-51: 00 00 00 00 (mas bloques - posiblemente protegidos)
```

### Estructura tipica de un dump SkiData (EM4237)

```
Block 00: XX XX XX XX
Block 01: 02 1F E0 A0 (constante en EM4237)
Block 02: 00 38 00 00 (constante)
Block 03: 28 48 41 00 (variable)
Block 04: 14 00 4F 43 (variable)
Block 05: 0A 20 53 42 (. SB - marcador)
...
Block 28: 2A 80 53 42 (*.SB)
Block 29: 1F 90 53 42 (..SB)
...
```

### Patron "*.SB" (0x53 0x42)

Los bytes `53 42` ("SB" en ASCII) aparecen en multiples dumps y posiblemente son un marcador o identificador de SkiData. Se observa en bloques 28-29 y en otros offsets.

### Software opos.cash

> [!info] Software publico de SkiData
> En discusiones de comunidad se ha apuntado que, para las tarjetas SkiData propiamente dichas, se puede descargar la utilidad **opos.cash** de SkiData y aplicar ingenieria inversa sobre ese software. Se sostiene como hipotesis que ahi puede encontrarse cada detalle de los datos escritos en el tag.

### Libro Bianco OpenPass (Italia)

Existe un sistema estandarizado de ticketing para estaciones de ski italianas hecho por **ANEF Ski** (buscar "libro bianco openpass"). La documentacion es publica y puede ayudar a identificar estructuras similares en otros sistemas.

---

## Emulacion y Clonacion

### Estado actual: No viable para EM4233/EM4237

> [!warning] Emulacion EM4233 no disponible
> No existe emulacion completa de EM4233/EM4237 en Proxmark3. La implementacion mas avanzada documentada es una contribucion de comunidad para ChameleonMini.

### Opciones de emulacion

| Dispositivo | Soporte ISO 15693 | Soporte EM4233          | Notas |
| ------------------- | ------------------- | ----------------------- | ------------------------------------------------------------ |
| **Proxmark3** | Lectura/Dump/Sniff | No                      | `hf 15 sim` solo simula UID |
| **ChameleonMini** | Parcial (ICODE-SLI) | Implementacion parcial  | Ver repo emsec |
| **Chameleon Ultra** | Parcial | No                      | Reportado con problemas de potencia con readers HID Signo 40 |
| **iCopyX** | Lectura | No                      | No puede clonar EM4233 |

### Implementacion para ChameleonMini

- Repositorio: `https://github.com/emsec/ChameleonMini` (branch ICODE-SLI)
- Tambien disponible como `https://github.com/ceres-c/ChameleonMini/tree/ICODE-SLI`
- Incluye implementacion **EM4233.c** con informacion detallada del tag
- Los cambios se pushean al repo emsec y luego se backportean a RRG
- Fue reportada como rota y no ha tenido tiempo de debuggear

> [!tip] Codigo fuente como documentacion
> El archivo `EM4233.c` en el repo de ChameleonMini es la **unica fuente de informacion detallada** sobre el tag EM4233. No existe datasheet publico. El archivo esta lleno de comentarios y hay que "leer entre lineas".

### Tags magicos (UID changeable)

| Tipo | Bloques | UID Changeable | Notas |
|------|---------|----------------|-------|
| ICODE SLI/SLIX magic | 28 bloques (896 bits) | Si (via Lua script) | Memoria insuficiente para SkiData |
| ICODE SLIX2 magic | 28 bloques | Si | Memoria insuficiente |
| ISO 15693 64 blocks | 64 bloques | Si (via PISWORDS reader) | Podria funcionar para EM4237 (66 bloques) |
| ISO 15693 56 blocks (1830I/1830E/1830TTI) | 56 bloques | Variable | Insuficiente para 66 bloques |

> [!warning] Problema de memoria
> Los tags magicos ISO 15693 disponibles comercialmente tipicamente tienen solo **28 bloques** (896 bits EEPROM). Los tags SkiData EM4233 tienen **52 bloques** y los EM4237 tienen **66 bloques**. Incluso si el UID es changeable, la memoria es insuficiente.
> Source: rfxsecure.com vende ICODE SLI/SLIX UID-custom inlay pero solo con 28 bloques.

### Vendedores de tags magicos

- **RFX Secure** (rfxsecure.com): ICODE SLI/SLIX UID changeable + Lua Script (~20 EUR cada uno)
- **Lab401**: Sugiere iCopyX + tags especificos (costosos)
- **MToolsTec** (shop.mtoolstec.com): UID changeable ISO 15693 magic cards, supuestamente 56 bloques
- **AliExpress**: Varios vendedores con tags 1830I, 1830E, 1830TTI

> [!warning] Cuidado con vendedores
> Advertencia de comunidad: los vendedores tienen incentivo comercial. Lab401 puede sugerir productos que no son adecuados para la aplicacion especifica. Hay que verificar que CADA detalle coincida: comandos soportados, memoria, security features. No sirve "close enough".

---

## Sniffing de Comunicaciones ISO 15693


### Procedimiento de sniffing

> [!tip] Modo standalone HF_15SNIFF
> Se recomienda usar el modo standalone **HF_15SNIFF** para capturar comunicaciones ISO 15693 entre tag y reader.

Para alimentar el Proxmark3 en modo standalone sin PC:
- Se puede usar un banco de baterias USB conectado al puerto micro-USB del PM3 Easy

### Resultados de sniffing

> [!note] Estado
> Caso observado en comunidad. Interpretacion pendiente de validar.

```
Datos del tag mayormente 0xFF
Cuando es algo diferente, no tiene sentido
(estructura incorrecta comparada con datos de otro tag del mismo tipo)
```

> [!warning] Datos de sniffing: interpretacion problematica
> Se obtuvo resultados de sniffing pero los datos no tenian sentido. Posibles causas:
> - El tag pudo haber estado en modo privacy/proteccion
> - La comunicacion puede estar cifrada
> - Error en la captura

### Verificacion de sniffing ISO 15693 2SC

En la comunidad, la confirmacion de sniffing exitoso de ISO 15693 2SC (dual subcarrier) ha sido limitada:
- Se reporto un unico caso de sniff exitoso de ISO 15693 2SC reproducido con el codigo experimental difundido en comunidad

---

## Seguridad: EM4233 y EM4237

### EM4233 - Seguridad

> [!info] EM4233 Security Features
> - **Password protection mode**: El tag envia `0x00` en lugar del contenido real de un bloque a menos que se haya autenticado
> - **Autenticacion unidireccional**: Challenge-response del tag al reader
> - **No hay cifrado de comunicacion** (la comunicacion es en claro)
> - **Privacy mode**: Soporta un modo que oculta datos a menos que el reader haga autenticacion custom no documentada

#### Passwords en EM4233

- No se conocen las passwords utilizadas por SkiData
- Sin la password, los bloques protegidos leen como `0x00`
- Es imposible distinguir si un bloque `0x00` es dato real o password protection
- Solo se puede saber tras autenticarse con el tag (observado en comunidad, pendiente de validar)

### EM4237 - Seguridad (mas avanzada)

> [!warning] EM4237 Security
> - **AES-128** para cifrado de comunicacion (posiblemente Grain-128a)
> - **Autenticacion mutua**: Tanto el tag como el reader se autentican mutuamente
> - **Datasheet detras de NDA**: EM Microelectronic mantiene la documentacion bajo acuerdo de no divulgacion
> - **Nonces de 32 bits**: Si el RNG es bueno, aproximadamente 127 dias antes de rollover
> - Se planteo en comunidad la posibilidad de crear un solver para Grain-128 (consulta al ambito de hashcat)

#### Analisis criptografico

- Grain-128a requiere que una tupla {nonce, key} **nunca se reutilice**, ya que hacerlo filtra informacion del plaintext
- Se ha planteado como duda abierta como se previene esta reutilizacion en los chips
- Referencia: `https://link.springer.com/content/pdf/10.1007/978-3-319-96881-0_5.pdf`

### Comparativa de seguridad

| Feature | EM4233 | EM4237 |
|---------|--------|--------|
| Password protection | Si | Si |
| Cifrado de comunicacion | No | Si (AES/Grain-128a) |
| Autenticacion | Unidireccional | Mutua |
| Datasheet publico | Parcial (EM4233SLIC sin security features) | Bajo NDA |
| Documentacion disponible | Solo factsheet y datasheet relacionado | Ninguna publica |

### Estado de la investigacion de seguridad

> [!info] Resumen del estado de investigacion (observado en comunidad)
> - El tag **no esta documentado** y no se encuentra informacion online aparte de un factsheet y un datasheet para un producto vagamente relacionado (EM4233SLIC, que carece de todas las features de seguridad)
> - El codigo proviene de **busquedas OSINT exhaustivas y esfuerzos de ingenieria inversa personal**
> - Es **imposible fabricar clones EM4233** porque usan criptografia custom y aun no documentada
> - No se puede obtener ningun handshake a menos que se posea un reader con la clave
> - Se pueden obtener tantos nonces como se quiera, pero sin handshake no hay ataque

> [!warning] Sobre la viabilidad de ataques
> Matiz planteado en comunidad: no se afirma que el sistema sea seguro (probablemente no lo es), pero tampoco es un diseno trivialmente debil.

---

## Datasheet y Documentacion

### Datasheet EM4237SLI

- Se ha hecho circular en comunidad un PDF del datasheet: `4237SLI-DS.pdf`
- Link al producto: `https://www.emmicroelectronic.com/product/nfc-high-frequency-ics/em4237`
- Se observa que el datasheet estaba originalmente detras de NDA
- El datasheet difundido parece ser una version filtrada o parcial

### Datasheet EM4233

- No existe datasheet publico completo
- Existe un datasheet para **EM4233SLIC** (producto relacionado pero que **carece** de las features de seguridad)
- La unica documentacion tecnica es el codigo fuente: `EM4233.c` en el repo emsec de ChameleonMini

---

## Hardware y Antenas

### Reparacion de antenas

> [!tip] Antenas de tags HF
> Observacion de comunidad: las antenas de tags no son especialmente criticas, al menos en lo conocido para ISO 14443A (sin experiencia confirmada en ISO 15693). Una via practica es reutilizar la antena de otra tarjeta HF y probar. **Estado:** observado en comunidad, pendiente de validar en 15693.

### Procedimiento de reparacion

1. Pelar la cubierta transparente y exponer la lamina metalica de la antena
2. Soldar una nueva antena a la existente
3. Cortar la parte restante de la antena original
4. Se pueden encontrar antenas de bobina en eBay/AliExpress por pocos centimos

> [!warning] Chip diminuto
> Se advierte en comunidad que el chip en las tarjetas SkiData es **extremadamente pequeno**, lo que dificulta mucho el manejo y la soldadura.

### Fuente barata de antenas HF

Se recomienda cosechar antenas de tags baratos:
- Ejemplo: `https://a.aliexpress.com/_BT1pDO`

### Damage por acetona

> [!note] Estado
> Caso practico observado en comunidad. Recuperacion pendiente de validar.

- Se analizo una tarjeta que habia sido sumergida en acetona con un agujero en la antena
- Una primera valoracion fue que no era recuperable
- Una segunda valoracion planteo que las antenas no son tan criticas y que se podria intentar con una antena externa

---

## Sistemas SkiData en Produccion

### Implementaciones conocidas

| Ubicacion                        | Tipo           | Chip              | Notas                      |
| -------------------------------- | -------------- | ----------------- | -------------------------- |
| Estonia (multiples resorts)      | Skipass        | SLIX2             | Lectores SkiData + Axess   |
| Francia (Ax-les-Thermes)         | Skipass        | ISO 15693         | Dumps compartidos          |
| Italia (Alpes, Trentino)         | Skipass        | EM4233/EM4237     | Sistema multi-region       |
| Italia (Dolomiti)                | Skipass        | EM4233            | snowitexperience.com       |
| Suiza (Swisspass)                | Transporte     | Similar a SkiData | identifico similitud       |
| USA (New Hampshire)              | Skipass        | SLIX2             | Resort pequeno             |
| USA (Colorado - Epic)            | Skipass        | Desconocido       | investigando               |
| Europa - parking aeropuerto taxi | Parking        | EM4233            | Acceso personal aeropuerto |
| Edificios residenciales          | Access control | EM4233            | acceso a apartamentos      |
| Parking aeropuerto (USA)         | Parking        | EM4233            |   $40 reposicion           |

### Sincronizacion backend

> [!info] Arquitectura del sistema
> - Los torniquetes se comunican con un servidor local
> - El servidor local sincroniza con servidores SkiData remotos
> - Sincronizacion periodica (posiblemente cada ~15 minutos)
> - Recargas online se propagan via backend a los torniquetes
> - Si no hay internet, posible override local (mobile data como backup)
> - El sistema permite compra en hotel, online, y en sitio

### Sistema TeamAxess (diferente de SkiData)

- Los resorts escandinavos usan tanto SkiData como TeamAxess en los mismos lectores
- Los vendedores recomiendan tarjetas Axess porque "leen mejor"
- TeamAxess proporciona software para estadisticas de ventas
- Hay posible coleccion nocturna de datos para analytics

---

## Troubleshooting

### Problemas y Soluciones

| Problema                                                                                   | Solucion                                                                                                                          |
| ------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------- |
| `Tag returned Error 15: Unknown error` al leer bloque 33+                                  | Actualizar firmware del Proxmark3 a la ultima version                                                                             |
| `iso15693 card doesn't answer to NXP systeminfo command` en algunos SLIX2                  | Comportamiento variable segun tarjeta; no todos los SLIX2 responden igual                                                         |
| Dump muestra solo 28 bloques en tag magico                                                 | Es el limite del tag magico; se necesitan tags de 4k o 52/66 bloques                                                              |
| Bloques leen como `00 00 00 00` - no se sabe si es dato real o password protection         | No se puede determinar sin autenticarse con el tag                                                                                |
| Sniffing produce datos garbage (0xFF)                                                      | Posible modo privacy/proteccion del tag; datos pueden estar cifrados                                                              |
| `hf 15 sim` simula UID pero no datos                                                       | Limitacion conocida del comando; no hay emulacion completa de datos                                                               |
| Tarjeta con antena danada (acetona, puncture)                                              | Intentar soldar antena nueva; harvestar de tags baratos                                                                           |
| Chameleon Ultra no lee con reader HID Signo 40 en SkiData                                  | Posible problema de potencia del reader (mayor output para lectura a distancia desde auto); clone Chameleon puede ser el problema |
| Lectura de bloque individual funciona pero dump falla                                      | Usar `hf 15 rdblk` para verificar bloques individuales; actualizar firmware                                                       |
| No se encuentran tags magicos con suficiente memoria (52-66 bloques)                       | Limitacion del mercado; buscar tags de 64 bloques UID changeable (PISWORDS)                                                       |
| Lectura de tag con `hf 15 dump` muestra `Tag returned Error 15` despues de ciertos bloques | El tag tiene menos bloques de los que reporta; o password protection impide lectura. Probar `hf 15 rdblk` en bloques especificos  |
| Dump de EM4237 muestra solo datos en primeros bloques                                      | Normal: los datos no protegidos estan en bloques bajos; los bloque vacios pueden estar protegidos por password o AES              |

### Error 15: Unknown error

> [!warning] Error 15 en ISO 15693
> Este error aparece frecuentemente al intentar leer bloques mas alla de los permitidos o en bloques protegidos por password. Soluciones:
> 1. Verificar el numero total de bloques con `hf 15 info` (SYSINFO)
> 2. Probar lectura individual con `hf 15 rdblk <block>`
> 3. Actualizar firmware del PM3
> 4. Aceptar que algunos bloques estan protegidos y no se pueden leer sin autenticacion

---

## Recursos Externos y Referencias

### Repositorios de Codigo

| Recurso                        | URL | Descripcion                                     |
| ------------------------------ | ------------------------------------------------------------------------------------------------- | ----------------------------------------------- |
| ChameleonMini EM4233           | `https://github.com/emsec/ChameleonMini/blob/master/Firmware/Chameleon-Mini/Application/EM4233.c` | Unica documentacion tecnica del EM4233          |
| ChameleonMini ICODE-SLI branch | `https://github.com/ceres-c/ChameleonMini/tree/ICODE-SLI` | Implementacion parcial ICODE SLI para Chameleon |
| Freakcard/brmlab               | `https://brmlab.cz/project/freakcard/start` | Proyecto de clonacion de tarjetas ski           |
| Proxmark Forum (historico)     | `http://www.proxmark.org/forum/viewtopic.php?id=1528&p=4` | Thread historico sobre SkiData                  |

### Datasheets

| Recurso | Notas |
|---------|-------|
| EM4237SLI-DS.pdf | Disponible |
| `https://www.emmicroelectronic.com/product/nfc-high-frequency-ics/em4237` | Pagina oficial del producto |
| EM4233SLIC datasheet | Version sin security features, solo factsheet |

### Papers Academicos

| Recurso | URL | Tema |
|---------|-----|------|
| Grain-128a analysis | `https://link.springer.com/content/pdf/10.1007/978-3-319-96881-0_5.pdf` | Analisis del cipher Grain-128a |

### Software

| Recurso | Descripcion |
|---------|-------------|
| opos.cash (SkiData) | Software publico de SkiData; contiene detalles de estructura de datos en tags |
| ANEF Ski - Libro Bianco OpenPass | Documentacion publica del sistema estandarizado de ticketing italiano |

### Tags Magicos (Comercio)

| Vendedor | URL | Notas |
|----------|-----|-------|
| RFX Secure | `https://www.rfxsecure.com/product/icode-sli-icode-slix-uid-custom-inlay/` | ICODE SLI/SLIX UID changeable, 28 bloques |
| MToolsTec | `https://shop.mtoolstec.com/product/uid-changeable-iso15693-magic-card` | 56 bloques supuestamente, UID changeable |
| AliExpress | Buscar "ISO 15693 UID changeable" | 1830I, 1830E, 1830TTI variants |

### Crosslinks a temas relacionados

- [[DESFire]] - Tags NXP de alta seguridad
- [[MIFARE]] - Familia de tags NXP MIFARE
- [[iCLASS]] - Tags HID de alta frecuencia
- [[Hitag family]] - Tags NXP de baja frecuencia
- [[Control de acceso fisico (PACS)]] - Sistemas de control de acceso fisico
- [[ISO 14443A]] - Standard HF para proximidad
- [[ISO 14443B]] - Variante B del standard 14443
- [[ISO 15693]] - Standard principal de los tags SkiData (Vicinity)
- [[T55xx - T5577]] - Tags LF configurables
- [[Tags LF de 125 kHz]] - Tags de baja frecuencia
- [[82xx family]] - Tags EM Microelectronic de baja frecuencia
- [[EM4170]] - Tag EM Microelectronic
- [[EM4305 - EM4469]] - Tags EM Microelectronic LF
- [[ePassport]] - Pasaportes electronicos
- [[FeliCa]] - Tags Sony
- [[LEGIC Prime]] - Tags LEGIC
- [[LEGIC Advant]] - Tags LEGIC avanzados
- [[SEOS]] - Tags HID SEOS
- [[CryptoRF]] - Tags con criptografia
- [[CIPURSE]] - Standard de transporte publico
- [[RFID UHF]] - Tags UHF
- [[Banda magnetica (magstripe)]] - Tarjetas con banda magnetica
- [[Modding de hardware]] - Modificaciones de hardware
- [[Codigos de barras y Digimarc]] - Codigos de barras avanzados
- [[Depotting y teardown de hardware]] - Desmontaje de hardware
- [[DRM en consumibles RFID]] - DRM en consumibles RFID
- [[ISO 7816 - Smartcards]] - Standard de smartcards
- [[Tags FDX-B de 134 kHz]] - Tags de identificacion animal
- [[Tags en frecuencias poco comunes]] - Tags en frecuencias inusuales
- [[Control de acceso en ascensores]] - Control de acceso en ascensores

---


---



---

> [!note] Reflexion final
> La ingenieria inversa de estos sistemas exige paciencia: conviene estar preparado para el fracaso y para que las recompensas sean escasas, pero resolver uno de los muchos puzzles que plantea suele compensar el tiempo invertido, incluso cuando se ha tomado el camino equivocado.
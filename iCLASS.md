---
title: "HID iCLASS"
aliases:
 - iCLASS
 - HID iClass
 - PicoPass
 - iClass Legacy
 - iClass Elite
tags:
 - iCLASS
 - HID
 - HF
 - access-control
 - Proxmark3
date: 2026-06-08
---

# HID iCLASS

> [!warning] Uso responsable
> Esta nota documenta investigación de seguridad, análisis técnico y modelos de amenaza sobre sistemas RFID/NFC/PACS. Úsala solo en laboratorio, hardware propio o entornos con autorización explícita. No debe aplicarse sobre sistemas ajenos, activos o en producción.

---

## Tabla de Contenidos

- [[#1. Generalidades y Primeros Pasos]]
- [[#2. Tearoff y Personalization Mode]]
- [[#3. Recuperacion de Claves iCLASS Legacy]]
- [[#4. Hashcat Modules para iCLASS (63000 y 64000)]]
- [[#5. Internals del Cifrado iCLASS y hash0]]
- [[#6. Comandos Proxmark3 para iCLASS]]
- [[#7. Clonado y calcnewkey - Recuperacion de errores]]
- [[#8. Mr Key Fob (MKF) - DRM y Wipe]]
- [[#9. HID iCLASS SE Readers - Configuracion y Recuperacion]]
- [[#10. SAM, SNMP, ICE y MOB]]
- [[#11. Configuration Cards - v1 y v2]]
- [[#12. Salto y iCLASS Dual-Use (PAGESEL)]]
- [[#13. Omnikey 5427 y Config Cards]]
- [[#14. CP1000 Encoder y Asure ID]]
- [[#15. Formatos Wiegand y PACS en iCLASS]]
- [[#16. Flipper Zero y PicoPass App]]
- [[#17. Relay Attack contra iCLASS]]
- [[#18. hf iclass liberate - Nuevo comando]]
- [[#19. Troubleshooting]]
- [[#20. Referencias y Recursos]]

---

## 1. Generalidades y Primeros Pasos

> [!info] Enfoque de estas notas
> El objetivo NO es ofrecer un servicio de "help me clone", sino aprender sobre la tecnologia HID iCLASS, entender sus protocolos y compartir investigacion.

Los usuarios nuevos en iCLASS frecuentemente confunden tipos de tarjeta. No existe tal cosa como un "generic fob" - las tarjetas iCLASS son especificas y no son intercambiables con MIFARE u otras tecnologias HF.

> [!tip] Para empezar con iCLASS
> Ejecuta `hf iclass info` en tu Proxmark3 para identificar el tipo de tarjeta. Luego revisa los comandos bajo `hf iclass` para las operaciones disponibles.

**Herramientas recomendadas para analisis de datos hex/binarios:**
- **ImHex** - Editor hex con patrones de usuario definibles y decodificacion visual: https://github.com/WerWolv/ImHex
- **010 Editor** - Editor hex comercial con templates
- **Binary Ninja** - Para analisis mas avanzado

---

## 2. Tearoff y Personalization Mode

### Concepto

El tearoff (o tear-off) es una tecnica fisica que consiste en interrumpir la alimentacion de la tarjeta en un momento preciso durante una operacion de escritura, forzando la tarjeta a entrar en **personalization mode**. Esto permite modificar bytes de configuracion que normalmente estan bloqueados.

> [!warning] Riesgo del tearoff
> Aproximadamente el 90% de las tarjetas quedan permanentemente "corruptas" tras un tearoff. No seran aceptadas por el reader original otra vez. Sin embargo, entran en personalization mode y permite cambiar la configuracion criptografica y extraer los KDivs.

### Resultados del tearoff

Se obtuvieron resultados de tearoff en tarjetas iCLASS **new silicon**:

| Resultado | Descripcion |
|---|---|
| Config bytes alterados | Fuses cambiados a personalization mode |
| Emulacion posible | Una vez en personalization mode, se puede emular la tarjeta |
| Key retrieval | Permite extraer KDivs dependiendo del KDF |

### Fuses y CSN

Se experimento con diferentes combinaciones de fuses `fprod0`, `fprod1`, `fpers0`, `fpers1`:

- Ninguna combinacion de `fprod` hizo el CSN escribible en new silicon
- `fpers1` puede cambiarse de 1 a 0 facilmente
- El CSN no se vuelve escribible incluso con todos los fuses modificados
- En **old silicon**, no se ha logrado hacer tearoff del config block

> [!tip] Key retrieval no destructivo
> Para recuperar claves sin tearoff, existen alternativas menos destructivas como `hf iclass loclass --live` y `hf iclass legrec`.

---

## 3. Recuperacion de Claves iCLASS Legacy

En discusiones de comunidad se han documentado **3 metodos** para recuperar claves iCLASS, ordenados de menor a mayor riesgo:

### Metodo 1: Loclass (Live)

```
hf iclass loclass --live
```

Colocar el Proxmark3 sobre el reader. Esto indica si la clave que el reader usa esta en el diccionario del Proxmark3.

| Comando | Parametro | Descripcion |
|---|---|---|
| `hf iclass loclass` | `--live` | Intercepta comunicacion del reader para buscar clave en diccionario |

### Metodo 2: Legrec

```
hf iclass legrec
```

Recupera 24 bits de la clave mediante analisis de trazas NR-MAC.

| Comando | Parametro | Descripcion |
|---|---|---|
| `hf iclass legrec` | - | Recupera parcialmente la clave diversificada via ataque NR-MAC |

### Metodo 3: Tearoff

Ver seccion anterior. Es el mas destructivo pero puede ser mas rapido.

### Flujo completo de recuperacion

```
1. hf iclass loclass --live (verificar si clave es conocida)
2. hf iclass legrec (recuperar 24 bits de la clave)
3. Tearoff (ultimo recurso, destructivo)
```

---

## 4. Hashcat Modules para iCLASS (63000 y 64000)

> [!info] Breakthrough historico
> Estos modulos representan el **primer ataque completo al espacio de claves DES de iCLASS Legacy**, algo que se habia soñado durante 7 anos: https://hashcat.net/forum/thread-8157.html

### Modulo 63000 - Full 56-bit DES Brute-force

| Atributo | Valor |
|---|---|
| **Modulo** | 63000 |
| **Tipo** | iClass Standard (DES + hash0 + iClass Cipher, dual-MAC) |
| **Espacio de claves** | 56 bits (DES completo) |
| **Inputs** | CSN, e-purse, 2x Nr-MAC pairs |
| **Benchmark** | ~5 dias en cluster 8x RTX 5090 |
| **Naturaleza** | Ataque offline, no necesita acceso a la tarjeta |

**Benchmark de velocidad:**

```
Hash-Mode 63000
Speed.#01: 7648.6 MH/s (94.66ms) @ Accel:84 Loops:1024 Thr:128 Vec:1
```

### Modulo 64000 - Partial-key Finisher (40-bit)

| Atributo | Valor |
|---|---|
| **Modulo** | 64000 |
| **Espacio de claves** | 40 bits (complementa los 24 bits de legrec) |
| **Inputs** | 24-bit partial key, e-purse, 2x Nr-MAC pairs |
| **Benchmark** | < 1 minuto en RTX 5070 Ti |
| **Benchmark CPU** | ~15 min en AMD Ryzen 7 9800X3D |

### Mejoras implementadas

**Optimizaciones de chick3nman:**

1. **Early exit en MAC1 first byte** - Permite saltar 24/128 pasos para la mayoria de candidatos
2. **Bitslicing** - Empaqueta multiples threads en los mismos registros (operaciones de 1 bit/ciclo en registros de 32 bits)
3. **Mejora del ~5% adicional** mediante optimizacion trasladada desde el kernel 64000

**PR de Hashcat:** https://github.com/hashcat/hashcat/pull/4668
**PR de Proxmark3:** https://github.com/RfidResearchGroup/proxmark3/pull/3239

### Comparativa de rendimiento

| Operacion | Antes | Despues | Plataforma |
|---|---|---|---|
| `hf iclass legbrute` (CPU) | 9h 44min | ~15 min | AMD Ryzen 7 9800X3D |
| Module 63000 (GPU) | 5d 17h | 5d 0h | 8x RTX 5090 |
| Module 64000 (GPU) | N/A | < 1 min | RTX 5070 Ti |

### Diferencia Standard vs Elite

| Aspecto | Standard | Elite |
|---|---|---|
| **Flujo** | DES(CSN:KEY) -> hash0 = KDiv | Elite KDF -> DES(CSN:KEY) -> hash0 = KDiv |
| **Vulnerabilidad** | Full DES brute-force viable | Bug en Elite KDF permite recuperar clave facilmente |
| **Seguridad** | Diseñado para ser seguro | Diseñado para ser MAS seguro, pero resulto menos |

---

## 5. Internals del Cifrado iCLASS y hash0

### Arquitectura del cifrado

El cifrado iCLASS es un stream cipher con las siguientes caracteristicas (segun analisis de chick3nman):

| Propiedad | Valor |
|---|---|
| **Tipo** | Stream cipher |
| **Key usage** | Key actua como SBox de 8 elementos |
| **Valores internos** | 16-bit + 8-bit shift register, 2 accumulators |
| **Total steps** | 128 |
| **Steps cipher** | 96 alimentando el cifrado, resto haciendo MAC |

### hash0

- **Reversible** pero genera multiples pre-images (hasta 256 teoricas, maximo ~8 vistas en practica)
- Operacion lossy con modulo que causa la perdida de informacion
- Implementacion de referencia: https://github.com/RfidResearchGroup/proxmark3/blob/b7d41079d2d0704ddd53530bf30e227269c50494/client/src/loclass/ikeys.c#L418

### Ideas exploradas para optimizacion

1. **Skip hash0 approach** - Generar valores de 64 bits que cumplan criterios hash0 directamente (keyspace ~2^62, peor que DES a 2^56)
2. **Meet-in-the-middle** - Abusar del valor de 16 bits para saltar 15 rounds (reversible dado el key)
3. **Reverse approach** - 3 steps early exit en accumulator, o 15 steps early en el valor de 16 bits

> [!info] Limite actual
> El early skip de 24 steps sigue siendo mejor que las alternativas exploradas. Se necesitaria un break algoritmico para mejorarlo significativamente.

### Flujo estandar de generacion de claves

```
Standard: DESenc(CSN, MasterKey) -> hash0 = KDiv -> MACs
Elite: EliteKDF -> DESenc(CSN, MasterKey) -> hash0 = KDiv -> MACs
```

### Paper de referencia

**"Dismantling iClass"** - Flavio D. Garcia et al.
https://flaviodgarcia.com/publications/dismantling.iClass.pdf

---

## 6. Comandos Proxmark3 para iCLASS

### Comandos principales

| Comando | Parametros | Descripcion |
|---|---|---|
| `hf iclass info` | - | Identifica tarjeta iCLASS, muestra CSN, config, e-purse, AIA |
| `hf iclass dump` | `-k <key>`, `--elite`, `--elite2` | Dumpea toda la memoria de la tarjeta |
| `hf iclass decrypt` | - | Desencripta datos del dump usando clave de desencryptacion |
| `hf iclass rdbl` | `--blk <n>`, `-k <key>`, `--raw`, `--elite` | Lee un bloque especifico |
| `hf iclass wrbl` | `--blk <n>`, `-d <data>`, `-k <key>`, `--raw`, `--elite` | Escribe un bloque especifico |
| `hf iclass restore` | `-f <file>`, `--first <n>`, `--last <n>`, `--ki <n>` | Restaura dump a tarjeta desde archivo JSON |
| `hf iclass calcnewkey` | `--old <key>`, `--new <key>`, `--elite`, `--elite2` | Calcula XOR key para cambiar claves |
| `hf iclass loclass` | `--live` | Ataque de diccionario online contra reader |
| `hf iclass legrec` | - | Recupera 24 bits de clave via NR-MAC |
| `hf iclass legbrute` | - | Fuerza bruta de los 40 bits restantes |
| `hf iclass tagsim` | `--fc <n>`, `--cn <n>` | Simula tarjeta iCLASS con FC/CN dados |
| `hf iclass sim` | `-t 3` | Simulacion completa de tarjeta iCLASS |
| `hf iclass esave` | `-h` | Guarda memoria del emulador a archivo |
| `hf iclass configcard` | `--g 27` | Programa tarjeta de configuracion para Omnikey |
| `hf iclass mkf_blank` | - | (MKF) Limpia tarjeta iCLASS para uso con Mr Key Fob |
| `hf iclass liberate` | - | Nuevo comando para liberar tarjetas con DRM (MKF/iCopy-X) |

### Simulacion correcta

Para emular una tarjeta iCLASS ante un reader SE, usar:

```
hf iclass sim -t 3
```

> [!warning] No usar tagsim para SE readers
> `hf iclass tagsim --fc --cn` genera una simulacion simplificada. Para readers SE, usar `hf iclass sim -t 3` que realiza simulacion completa del protocolo.

### Esquema de simulacion con trace

```
1. hf iclass sim -t 3
 (acercar al reader)
2. trace list
 (ver que hizo el reader)
```

Para capturar AIDs que el reader intenta seleccionar:

```
hf secc sim
hf seos list
```

---

## 7. Clonado y calcnewkey - Recuperacion de errores

### Caso practico: calcnewkey con flag incorrecto

**Contexto:** caso reportado en comunidad.
**Problema:** Se uso `--elite` en lugar de `--elite2` al ejecutar `calcnewkey` en una tarjeta elite.

```
hf iclass calcnewkey --old A --new B --elite (INCORRECTO - debio ser --elite2)
[+] Old div key: C
[+] New div key: D
[+] Xor div key: E

hf iclass wrbl --blk 03 -d E -k A --elite
[+] Wrote block 3 / 0x03 (ok)
```

Resultado: La tarjeta ya no acepta autenticacion con la clave B.

### Solucion paso a paso

1. Ejecutar `calcnewkey` con el flag correcto:

```
hf iclass calcnewkey --old A --new B --elite2
[+] Old div key: F
[+] New div key: G
[+] Xor div key: H
```

2. Calcular la clave de recuperacion: `J = E XOR F` (XOR del div key viejo con el XOR key erroneo que se escribio)

3. Leer bloque para verificar:

```
hf iclass rdbl --blk 03 -k J --raw
```

4. Restaurar escribiendo el mismo XOR key otra vez:

```
hf iclass wrbl --blk 03 -d E -k J --raw
```

> [!tip] XOR es su propio inverso
> `(A XOR B) XOR B == A`. Escribir E de nuevo deshace la escritura anterior porque la tarjeta hace XOR internamente.

### Tabla de comandos de recuperacion

| Paso | Comando | Proposito |
|---|---|---|
| 1 | `hf iclass calcnewkey --old A --new B --elite2` | Obtener el div key correcto (F) |
| 2 | `J = E XOR F` | Calcular clave actual de la tarjeta |
| 3 | `hf iclass rdbl --blk 03 -k J --raw` | Verificar que se puede leer |
| 4 | `hf iclass wrbl --blk 03 -d E -k J --raw` | Restaurar estado original |

> [!warning] Block 3 no es buen test de lectura
> Block 3 devuelve FFs tanto si estas autenticado como si no. La lectura realmente esta testeando la autenticacion. El mensaje "read failed" en Proxmark3 es en realidad "auth failed" la mayoria de las veces.

---

## 8. Mr Key Fob (MKF) - DRM y Wipe

### Que es MKF

Mr Key Fob es un sistema comercial que utiliza tarjetas iCLASS con un mecanismo DRM propietario. El software MKF (V0.7) esta basado en el fork de \x00PM3IC\x00 sin cumplir con la licencia GPL (no comparte el codigo fuente).

**Binario identificado como:** `\x00PM3IC\x00/master/v4.9237-932-g6d268766-dirty`

### Block 18 y MKF

MKF utiliza el **block 18** de la tarjeta iCLASS para almacenar un marker encriptado:

| Propiedad | Valor |
|---|---|
| **Block** | 18 (0x12) |
| **Encriptacion** | 3DES usando CSN y clave propia |
| **Clave MKF** | `<KEY_REDACTADA>` (`[redactado: secreto real/no público]` — clave DRM propietaria del producto comercial MKF, no es clave de research público) |
| **Marker** | Verificado por el app MKF y Flipper PicoPass app |

> [!tip] MKF usa clave standard
> MKF mantiene la clave standard a menos que el credential a clonar use elite key.

### Convertir iCLASS normal a MKF

Para convertir una tarjeta iCLASS normal en una MKF:

1. **Escribir block 18** con el marker encriptado
2. **Re-key** a MKF key si el credential es elite

No es necesario wipear otros blocks - el usuario puede hacerlo manualmente con PM3.

```
hf iclass restore -f mrkeyfobiclass.json --first 6 --last 18 --ki 0
```

### Wipe con Flipper

La Flipper PicoPass app tiene funcionalidad "MKF Clean" que verifica el marker en block 18 y lo limpia.

**Logs tipicos de MKF Clean en Flipper:**

```
[D][Picopass] csn 493a3211feff12e0
[D][Picopass] config 12ffffff7f1fff3c
[D][Picopass] epurse feffffffffffffff
[D][Picopass] Try to standard auth with key afa785a7dab33378
[I][Picopass] Found key
# Procedencia: clave pública/default documentada en investigación/tooling público; no es secreto privado de una instalación.
[D][Picopass] MKF block: ffffffffffffffff
[D][Picopass] Decrypted MKF: f2115cc0a0814f21
[W][Picopass] Not a MKF tag (marker mismatch)
```

> [!warning] Limitacion conocida
> El clean via Flipper solo funciona en tarjetas MKF, no en iCLASS normales. Ademas, tarjetas 32K pueden tener problemas - emulando el dump funciona pero la tarjeta fisica puede fallar.

### PR de Picopass para Flipper

https://github.com/bettse/picopass/pull/4

### Nuevo comando: hf iclass liberate

Se ha documentado el comando `hf iclass liberate` para liberar tarjetas con DRM (MKF e iCopy-X). Detecta y remueve proteccion DRM de tarjetas iCLASS.

**iCopy-X fingerprints:**
- iCopy-X iCL: DRM key `<KEY_REDACTADA>` (`[redactado: secreto real/no público]` — clave DRM propietaria del clonador comercial iCopy-X)
- iCopy-X iCS: DRM key `<KEY_REDACTADA>` (`[redactado: secreto real/no público]` — clave DRM propietaria del clonador comercial iCopy-X)

---

## 9. HID iCLASS SE Readers - Configuracion y Recuperacion

### Modelos de Readers SE

| Modelo | Descripcion |
|---|---|
| **RPK40** | multiCLASS SE reader con soporte LF + HF |
| **iClass SE R10/R40** | Reader basico SE |
| **iClass SE Express R10** | "RevF" - CPU Signo con FW RevE |
| **Signo** | Reader con SAM ARM (ST33) |
| **RevE** | Reader con SAM SLE88 |
| **pivCLASS** | MultiCLASS SE con PIV habilitado (marketing name) |

### Backbacks para readers SE

| Tipo | Descripcion |
|---|---|
| RS485 | Solo comunicacion RS485/OSDP |
| RS485 + i2c | Incluye pines laterales para magstripe y LCD |
| BLE | Bluetooth Low Energy para configuracion movil |
| BLE (v2) | Revision actualizada |

> [!info] Interoperabilidad de backpacks
> Los backpacks son intercambiables entre modelos 920 y 921. La diferencia de SKUs es el tamaño de la placa metalica trasera.

### Alimentacion

| Voltaje | Nota |
|---|---|
| 12V 1A | Estandar para instalacion |
| 5V | Para pruebas con Arduino, pero **RPK40 no funciona bien a 5V** |

### Configuracion via Reader Manager

La configuracion de readers SE se realiza via la app **HID Reader Manager** en Android usando NFC, o via **BLE backpack**.

**Flujo:**
1. MOB o ICE el reader para tomar posesion
2. Configurar via RM (data models, LED, buzzer, etc.)
3. Habilitar tecnologias (iCLASS, Seos, MFC, etc.)

> [!warning] Wallet y 14443A no coexisten
> Cuando se hace MOB de un reader, se habilita wallet automaticamente. La opcion de ISO 14443A (UID) no puede coexistir con wallet. RM no lo indica claramente y muestra un error generico de "HID servers".

### CSN-only datamapper

Para obtener Wiegand output predecible de un reader SE con un UID MIFARE:

```
DATAMODEL CARDTYPE='Any' TYPE='CsnOnly_app' LED='Transparent' DELAY='3'
 FLAGS='ReportOnAccepted, PositiveAudioVisualFeedback, NegativeAudioVisualFeedback'
```

Config item: `CSN CONFIG R8DOT3` con valor `020100` para formato 26-bit con FC por defecto.

---

## 10. SAM, SNMP, ICE y MOB

### Arquitectura SAM

| Componente | Funcion |
|---|---|
| **Core** | Procesador principal del reader (LPC1227) |
| **SAM (Artemis)** | Secure Access Module - maneja criptografia |
| **SNMP** | Secure Network Management Protocol (mensajes de configuracion) |

### Tipos de SAM

| Generacion | CPU | Nota |
|---|---|---|
| RevE | SLE88 | Infineon |
| Signo | ARM (ST33) | Arquitectura diferente |
| RevF | ST33 | CPU Signo con FW RevE (iCLASS SE Express) |

### SNMP Loader Mode

El SAM puede entrar en "SNMP loader mode" durante actualizaciones de firmware. En este estado:

1. Solo acepta FW loading hasta recibir un record de FW completo y valido
2. No sale del modo hasta completar la actualizacion
3. Si falla, el reader queda en estado de blinky lights

**Mensajes SNMP son encriptados para el endpoint SAM** usando el ICE# del reader.

### ICE (Integrated Credential Encoder)

| Concepto | Descripcion |
|---|---|
| **ICE** | Elite key binding - reader queda ligado a un keyset especifico |
| **ICE#** | Numero de keyset elite (ej: ICE0661 = keyset #661) |
| **Reversibilidad** | Generalmente irreversible, excepto para RevE con ciertos ICE |
| **Restriccion** | Config messages encriptados con ICE# - usuarios no autorizados no pueden gestionar el reader |

### MOB (Managed Online Binding)

| Concepto | Descripcion |
|---|---|
| **MOB** | Reader queda vinculado a una cuenta RM especifica |
| **Demo MOBs** | Se pueden revertir a demo MOBs con config card |
| **Un-MOB** | No se puede revertir facilmente por canales oficiales |

> [!warning] Config cards legacy en readers SE
> Se ha observado que config cards legacy (PicoPass) pueden funcionar en readers SE (iClass SE) con FW 8.10.2.7. Esto no deberia ser posible pero funciona. Efecto: resetea configuracion pero NO remueve MOB.

### Identidades del SAM

| Identidad | Descripcion |
|---|---|
| **HID Admin** | Acceso completo (usado por config cards v1) |
| **OEM Admin** | Acceso limitado para dealers/OEMs (usado por config cards v2) |

### Recuperacion de readers con SAM bricked

1. **Metodo normal:** Actualizar FW via RM
2. **Metodo SAM lobotomy:** Remover SAM fisicamente, limpiar y resetear, transplantar
3. **Metodo core upgrade:** se ha trabajado en upgrades de core para manejar SAMs en estado erroneo
4. **Metodo USB directo:** Enviar paquetes custom USB (0x5A 0xA5 - "backdoor" documentado en investigacion de comunidad)

---

## 11. Configuration Cards - v1 y v2

### Config Cards v1

| Tipo | Descripcion |
|---|---|
| **Elite Prep** | Prepara reader para elite keys |
| **Reader Data** | Configura data models del reader |
| **iCLASS Legacy** | Config con AA1 mas grande para payloads legacy |
| **CCi-HTOG Reset** | Factory reset (CCTOG) |

**Limitacion:** Las config cards v1 usan **HID Admin keys** (master SNMP admin keys), lo que representa un riesgo de seguridad.

### Config Cards v2

| Tipo | Producto |
|---|---|
| **Config Card** | HU-CP1000DCONFIG |
| **OEM Rotation** | HU-CP1000Doemrotation |

**Mejoras v2:**
- Usan **OEM Admin** en lugar de HID Admin
- OEM Admin es menos privilegiado
- Rolling OEM Admin da posesion del reader
- Disponible via ADI Global: https://www.adiglobaldistribution.us/

> [!info] Por que se discontinuaron las v1
> HID Public Security Advisory (https://www.hidglobal.com/node/1303): Las config cards v1 tenian claves maestras SNMP admin, lo que permitia a quien tuviera las cartas reconfigurar cualquier reader.

### Estructura de config card legacy

Config cards legacy son tarjetas PicoPass/iCLASS con:
- AA1 area mas grande para acomodar configs mas extensas
- Pueden llegar sin personalizar (unpersonalised)
- Formato TLV para la configuracion

**Ejemplo de estructura TLV en block 6:**

```
30 32
 81 [05] 01 8C C2 0E 1A
 A5 [02]
 05 [00]
 A6 [08]
 81 [01] 01
 04 [03] 03 00 08
 A7 [17]
 85 [15] F2 68 97 80 C6 ....
```

### Encoders

| Encoder | Descripcion |
|---|---|
| **CP1000** | Encoder USB de HID para programar config cards y credenciales |
| **CP1000 + ISE** | Requiere archivo ISE para cargar claves (SNMP auth/priv, JCOP) |
| **Credits** | El encoder viene con credits minimos; se cargan via ISE una unica vez |

---

## 12. Salto y iCLASS Dual-Use (PAGESEL)

### Investigacion de xygzy

Investigacion sobre tarjetas **HID + Salto dual-use PicoPass** que usan PAGESEL para multiplexar entre diferentes aplicaciones en la misma tarjeta.

| Propiedad | Valor |
|---|---|
| **HID page** | Page 1 (lectura estandar iCLASS) |
| **Salto page** | Page 16 (configuracion Salto) |
| **Soporte PM3** | No nativo - requiere modificacion del codigo |
| **Encriptacion** | Datos Salto semi-encriptados |

**Documentacion:** https://hackmd.io/@chrysanthemum/S17ZKmOCxg

### Estructura en page 16

| Bloque | Contenido |
|---|---|
| Block 12+ | Datos de autenticacion (encriptados) |
| Block 42+ | Audit trail (entradas vacias = FFFFFFFFFFFFFFFF) |
| Config | Una sola aplicacion que usa todos los bloques disponibles |

> [!warning] Relay contra iCLASS no es practico
> Los requisitos de timing de PicoPass son muy estrictos (Tout < cientos de microsegundos). No existe Frame Waiting Time Integer como en Seos. Un relay/MITM no es viable contra standard iCLASS Legacy.

---

## 13. Omnikey 5427 y Config Cards

### Omnikey 5427 G2 Rev E

| Propiedad | Descripcion |
|---|---|
| **Slots** | Multiples slots para diferentes claves (slot 0x22, etc.) |
| **Custom keys** | Se pueden cargar custom keys |
| **Elite keys** | **NO se pueden cargar elite keys** en slots - no hay forma de marcar un slot para usar Elite KDF |
| **Config cards legacy** | Soporte parcial - afecta core pero posiblemente no SAM |
| **EEM interface** | Interfaz USB para configuracion alternativa |

### Modo CCID

El Omnikey puede atascarse y necesitar ser puesto de vuelta en modo CCID:

```
Config card para "CCID mode"
```

En un caso practico se recupero un Omnikey 5427 enviando un paquete USB custom (0x5A 0xA5), calificado como "casi un backdoor".

### Workbench

La herramienta **Omnikey Workbench** puede usarse para cambiar modos si se puede acceder a la interfaz EEM.

---

## 14. CP1000 Encoder y Asure ID

### Flujo de programacion de config cards

1. Instalar **Asure ID**
2. Cargar archivo **ISE** (Integrated Security Encoder) desde Key Management
3. ISE carga: SNMP auth/priv keys, JCOP master key, credits
4. Credits solo se cargan una vez (verificacion por fecha)

| Concepto | Descripcion |
|---|---|
| **ISE** | Paquete que carga claves al encoder y le dice a Asure ID los nombres |
| **Credits** | Se cargan una vez; si date > old date, credits = old + added |
| **SNMP keys** | Auth y Priv necesarias para config cards |
| **JCOP key** | Necesaria para config cards SE (Java Card) |

### Error tipico

```
Error uploading Config Files/ReaderConfig_Counters.xml
UploadResult=CounterAlreadyUploaded
```

Solucion: Los credits ya fueron cargados previamente. Las keys cargan normalmente; solo los credits fallan si ya fueron usados.

---

## 15. Formatos Wiegand y PACS en iCLASS

### Decodificacion de Block 7

El block 7 de una tarjeta iCLASS contiene los datos PACS (credential) en formato legacy. Proxmark3 intenta decodificar automaticamente:

```
[+] [H10302 ] HID H10302 37-bit huge ID CN: 17317263026 parity ( fail )
[+] [H10304 ] HID H10304 37-bit FC: 33030 CN: 30386 parity ( fail )
[+] [P10004 ] HID P10004 37-bit PCSC FC: 4128 CN: 198507
[+] [MDI37 ] PointGuard MDI 37-bit FC: 0 CN: 137393842 parity ( fail )
```

### iCLASS SR (SIO Ready)

Las tarjetas iCLASS SR contienen tanto datos legacy (block 7) como SIO (blocks 10+):

| Block | Contenido |
|---|---|
| Block 6 | HID CFG |
| Block 7 | Credencial legacy (PACS) |
| Block 8-9 | Datos de credencial extendidos |
| Block 10+ | SIO (Secure Identity Object) / SR data |

**Tanto legacy como SIO deben corresponder al mismo PACS data.**

### Lectura via Omnikey

```
D: TX --> FF 70 07 6B 07 A0 05 A1 03 80 01 04 00
D: RX <-- 03 06 04 81 06 0E D6 40 90 00
D: Pacs data (8): 03 06 04 81 06 0E D6 40
```

### Recurso de formatos

- https://www.everythingid.com.au/hid-card-formats-i-15
- Gist de bettse sobre SR/SIO: https://gist.github.com/bettse/36f25f9a2fcca74d773587cc8e780766#sr-sio-ready

---

## 16. Flipper Zero y PicoPass App

### App PicoPass para Flipper

La app PicoPass de bettse soporta operaciones iCLASS en Flipper Zero:

| Funcion | Estado |
|---|---|
| Lectura iCLASS | Funcional |
| Lectura Seos | Funcional |
| MKF Clean | Funcional (solo tarjetas MKF) |
| Escribir dump | Funcional |

**PR activo:** https://github.com/bettse/picopass/pull/4

### Debug en Flipper

Para obtener logs detallados:

```
1. Conectar Flipper via Chrome a https://lab.flipper.net/
2. Ir a CLI
3. Ejecutar: log debug
4. Realizar operacion
5. Copiar logs
```

### SAMadams para Flipper

SAMadams es un modulo Flipper para leer tarjetas iCLASS SE. Limitaciones:
- **No funciona con tarjetas elite-keyed**
- Para elite: usar ataque NR-MAC

---

## 17. Relay Attack contra iCLASS

### Viabilidad

| Aspecto | Estado |
|---|---|
| **iCLASS Legacy** | **No viable** - timing demasiado estricto (< cientos de us) |
| **Seos** | Posible con abuso de Frame Waiting Time Integer |
| **PicoPass** | Sin FWTI, timing muy restrictivo |

### Por que no funciona en Legacy

- PicoPass no tiene Frame Waiting Time Integer
- Tout values citados en datasheet: menos de cientos de microsegundos
- No hay forma de extender la ventana de respuesta

### Hallazgo de seguridad: validacion deficiente ante dumps emulados

> [!warning] Uso responsable
> Análisis de seguridad. Solo sobre hardware/credenciales propios o con autorización (pentest); sobre sistemas ajenos es ilegal.

Esto **no es una receta de acceso**, sino una **debilidad de validacion** documentada en ciertos lectores. El hallazgo es que algunos readers no validan correctamente la credencial y pueden llegar a **aceptar un dump emulado incluso sin que se posean las claves** (en discusiones de comunidad se ha estimado un orden de magnitud de ~80% de lectores afectados). La conclusion defensiva es que un lector iCLASS que dependa unicamente de comprobar el contenido del dump —sin autenticacion criptografica robusta del lado del lector— queda expuesto a credenciales emuladas; la mitigacion es exigir autenticacion mutua/diversificada y rechazar respuestas que no completen el desafio criptografico.

Los comandos siguientes se conservan a efectos de **caracterizar y reportar** esta debilidad en un pentest autorizado, no para reproducir accesos:

```
hf iclass dump
hf iclass sim -t 3
```

---

## 18. hf iclass liberate - Nuevo comando

Se ha documentado `hf iclass liberate` como comando para detectar y remover DRM de tarjetas iCLASS.

### Tipos detectados

| Tipo | Fingerprint |
|---|---|
| **MKF** | Block 18 con marker encriptado verificado |
| **iCopy-X iCL** | DRM key `<KEY_REDACTADA>` (`[redactado: secreto real/no público]`) |
| **iCopy-X iCS** | DRM key `<KEY_REDACTADA>` (`[redactado: secreto real/no público]`) |

### Error de compilacion (resuelto)

El comando tuvo un error de compilacion por caracteres UTF-8 (em dashes de AI):

```
src/cmdhficlass.c:8085: error: converting to execution character set: Illegal byte sequence
```

**Solucion:** Pull latest - se limpiaron los caracteres problematicos.

---

## 19. Troubleshooting

### Tabla de Problemas y Soluciones

| Problema                                    | Solucion                                                                                                                                                           |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Clave incorrecta despues de calcnewkey      | Usar flag correcto (`--elite2` vs `--elite`). Recuperar con `J = XOR_key_escrito XOR div_key_correcto`, luego `hf iclass wrbl --blk 03 -d XOR_original -k J --raw` |
| Auth failed al escribir block               | Verificar que el flag de diversificacion es correcto (`--elite`, `--elite2`, `--raw`)                                                                              |
| Tarjeta 32K no se lee bien con PM3/Flipper  | Necesita mas distancia fisica entre antena y tarjeta. Old silicon es mas problematico                                                                              |
| Flipper MKF Clean falla en iCLASS normal    | Solo funciona en tarjetas MKF. No es un bug sino limitacion de diseño                                                                                              |
| Tarjeta 32K UHF SR no se limpia con Flipper | Emular el dump funciona; la tarjeta fisica tiene problemas. Probablemente old silicon                                                                              |
| Dump de config card all FFs                 | La tarjeta fue sobreescrita previamente. Se necesita dump original                                                                                                 |
| Old silicon no hace dump                    | Reintentar multiples veces, mover distancia, jugar con posicion                                                                                                    |
| Error compilacion `Illegal byte sequence`   | Pull latest commit - caracteres UTF-8 (em dashes) corregidos                                                                                                       |
| Reader SE blinky red/purple                 | SAM en SNMP loader mode o SAM bricked. Necesita recovery via FW card o SAM lobotomy                                                                                |
| RM error "issues at HID servers"            | Wallet y ISO 14443A no coexisten. MOB habilita wallet automaticamente                                                                                              |
| Omnikey no carga elite keys en slots        | Limitacion del HW/SW. Solo custom keys, no elite KDF                                                                                                               |
| Config card no detectada por CP1000         | Verificar ISE cargado, SNMP/JCOP keys sincronizados, credits disponibles                                                                                           |
| Reader no toma FW update via Android        | Reader puede estar en SNMP loader mode. Intentar via BLE o RS485                                                                                                   |
| `wupC1 error` al escribir magic card        | Usar `hf mf restore` en lugar de `hf mf cload` para Gen2/CUID                                                                                                      |
| Omnikey 5427 atascado fuera de CCID mode    | Enviar paquete USB custom 0x5A 0xA5 o usar Omnikey Workbench via EEM                                                                                               |
| CSN no escribible despues de tearoff        | Combinaciones de fprod no funcionan en new silicon. Puede requerir comando DETECT no documentado                                                                   |
| SAM bricked en reader SE                    | Remover SAM fisicamente (bajo epoxy), resetear con PC reader, transplantar                                                                                         |
| iCLASS SE no lee tarjeta elite con SAMadams | SAMadams no soporta elite. Usar ataque NR-MAC                                                                                                                      |

---

## 20. Referencias y Recursos

### Papers y Talks

| Recurso | URL |
|---|---|
| Dismantling iClass (Garcia et al.) | https://flaviodgarcia.com/publications/dismantling.iClass.pdf |
| DEF CON 32 - Babak talks | https://media.defcon.org/DEF%20CON%2032/DEF%20CON%2032%20presentations/ |
| Relay Attack against HID Seos | Disponibles en presentaciones DEF CON |
| HID Public Security Advisory - Config Cards | https://www.hidglobal.com/node/1303 |

### Proxmark3

| Recurso | URL |
|---|---|
| Repositorio | https://github.com/RfidResearchGroup/proxmark3 |
| PR legbrute improvements | https://github.com/RfidResearchGroup/proxmark3/pull/3239 |
| hash0 implementation (ikeys.c) | https://github.com/RfidResearchGroup/proxmark3/blob/b7d41079d2d0704ddd53530bf30e227269c50494/client/src/loclass/ikeys.c#L418 |

### Hashcat

| Recurso | URL |
|---|---|
| PR Modulo 63000/64000 | https://github.com/hashcat/hashcat/pull/4668 |
| Forum thread original | https://hashcat.net/forum/thread-8157.html |

### Flipper / PicoPass

| Recurso | URL |
|---|---|
| PicoPass App (bettse) | https://github.com/bettse/picopass |
| PR MKF support | https://github.com/bettse/picopass/pull/4 |

### Config Cards y Encoders

| Recurso | URL |
|---|---|
| CP1000 Config Card v2 | https://www.adiglobaldistribution.us/Product/HU-CP1000DCONFIG |
| CP1000 OEM Rotation v2 | https://www.adiglobaldistribution.us/Product/HU-CP1000Doemrotation |
| HID How to Order Guide | https://www.hidglobal.com/documents/readers-and-credentials-how-order-guide |
| HID Elite Program Form | https://www.hidglobal.com/documents/hid-elite-program-request-and-authorization-form |

### Herramientas

| Recurso | URL |
|---|---|
| ImHex (hex editor) | https://github.com/WerWolv/ImHex |
| Omnikey Workbench | HID Global downloads |
| NXP TagInfo | Google Play Store |

### iCLASS SR / SIO

| Recurso | URL |
|---|---|
| bettse SR/SIO gist | https://gist.github.com/bettse/36f25f9a2fcca74d773587cc8e780766 |
| xygzy Salto/iCLASS research | https://hackmd.io/@chrysanthemum/S17ZKmOCxg |

### AID Reference

| AID | Nombre |
|---|---|
| `A0000003820013000101` | ArtemisConfigurationUpdater |
| `A0000003820021000101` | CoreLpc1227Updater |
| `A0000003820014000101` | ArtemisSamUpdater |
| `A0000003820014000201` | FirmwareUpdater_R8Plus |
| `A0000003820026000201` | DotNetAppUpdater |
| `A000000382002E000101` | SmartModuleUpdater |
| `A0000003820027000101` | BtSmartUpdater |
| `A0000003820017000101` | KeyrollerUpdater |

### AID Reference completa

https://www.eftlab.com/knowledge-base/complete-list-of-registered-application-provider-identifiers-rid

---

## Crosslinks

- [[MIFARE]] - Otra tecnologia HF comun
- [[DESFire]] - Tarjetas EV1/EV2/EV3
- [[SEOS]] - Siguiente generacion HID
- [[Hitag family]] - Tags HF de NXP
- [[Control de acceso fisico (PACS)]] - Sistemas de control de acceso fisico
- [[ISO 14443A]] - Estándar base
- [[ISO 14443B]] - Variante B
- [[ISO 15693]] - Estándar vicinity
- [[T55xx - T5577]] - Tags LF emulables
- [[Tags LF de 125 kHz]] - Baja frecuencia
- [[82xx family]] - Familia de tags
- [[EM4170]] - Tags EM
- [[EM4305 - EM4469]] - Tags EM
- [[ePassport]] - Pasaportes electronicos
- [[FeliCa]] - Sony
- [[LEGIC Prime]] - LEGIC
- [[LEGIC Advant]] - LEGIC
- [[CryptoRF]] - Tags criptograficos
- [[CIPURSE]] - Estándar OSPT
- [[RFID UHF]] - Ultra alta frecuencia
- [[Banda magnetica (magstripe)]] - Tecnologias magneticas
- [[Modding de hardware]] - Modificaciones de hardware
- [[Codigos de barras y Digimarc]] - Codigos de barras
- [[Depotting y teardown de hardware]] - Teardowns de hardware
- [[DRM en consumibles RFID]] - DRM en RFID
- [[ISO 7816 - Smartcards]] - Estándar smartcard
- [[Tags FDX-B de 134 kHz]] - Tags de animales
- [[Tags en frecuencias poco comunes]] - Frecuencias inusuales
- [[Control de acceso en ascensores]] - PACS en ascensores
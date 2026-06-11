---
title: CryptoRF - Referencia Completa
aliases:
 - CryptoRF
 - AT88RF04C
 - AT88SC6416CRF
 - AT88SC0808CRF
 - CryptoRF Proxmark3
 - nfc-cryptorf
tags:
 - CryptoRF
 - RFID
 - Proxmark3
date: 2026-06-08
---

# CryptoRF - Referencia Completa

> [!warning] Uso responsable
> Esta nota documenta investigación de seguridad, análisis técnico y modelos de amenaza sobre sistemas RFID/NFC/PACS. Úsala solo en laboratorio, hardware propio o entornos con autorización explícita. No debe aplicarse sobre sistemas ajenos, activos o en producción.

---

## Tabla de Contenidos

- [[#1. Introduccion a CryptoRF]]
- [[#2. Hardware y Chips CryptoRF]]
- [[#3. Lectura con Proxmark3]]
- [[#4. Herramienta nfc-cryptorf]]
- [[#5. Protocolo de Autenticacion CryptoRF]]
- [[#6. Proceso de Lectura y Encriptacion paso a paso]]
- [[#7. Criptoanalisis del Cifrado Atmel]]
- [[#8. CryptoRF en Impresoras Evolis]]
- [[#9. Recuperacion de Claves con CUDA]]
- [[#10. Scripts y Herramientas]]
- [[#11. Troubleshooting]]
- [[#12. Referencias y Documentacion]]
- [[#13. Cronologia de Eventos Clave]]

---

## 1. Introduccion a CryptoRF

CryptoRF es una familia de tags RFID contactless de Atmel (ahora Microchip) basados en el estandar **ISO 14443-B** pero con un protocolo propietario que los hace incompatibles con la mayoria de lectores NFC genericos.

> [!info] Dato clave
> CryptoRF se construye sobre ISO 14443-B, pero un telefono NFC muy probablemente **no pueda comunicarse** con estos tags. No son "NFC" en el sentido convencional del estandar NFC Forum.

**Caracteristicas principales:**
- Comunicacion a 106 kbps sobre ISO 14443-B
- Cifrado simetrico propietario (familia del cifrado Atmel / CryptoMemory)
- Autenticacion mutua con criptogramas (Ci, Gc, Si)
- Zonas de usuario (User Zone) y zona de sistema (System Zone) con acceso controlado
- Diversificacion de claves basada en ID del tag + secret seed

**Modelos documentados :**

| Modelo | Memoria | Notas |
|--------|---------|-------|
| AT88RF04C | 4 Kbit | Tag CryptoRF basico |
| AT88SC0808CRF | 8 Kbit | CryptoRF con mas memoria |
| AT88SC6416CRF | 64 Kbit | CryptoRF de alta capacidad |
| AT88SC018 | - | IC coprocesador criptografico (usado con lector) |
| AT88RF1354 | - | Lector/reader CryptoRF |

> [!warning] Confusion comun
> Las herramientas `nfc-cryptorf` y el codigo en Proxmark3 se basan en parte en el cifrado de **SecureMemory/CryptoMemory**, pero CryptoRF tiene diferencias en el protocolo de transporte (RF vs contacto). No son directamente intercambiables.

---

## 2. Hardware y Chips CryptoRF

### 2.1 Tags CryptoRF

Los tags CryptoRF de la serie AT88xxCRF usan el estandar ISO 14443-B con extensiones propietarias de Atmel:

- **PUPI tipico**: `FF FF FF FF`
- **Application Data**: `FF FF FF 22`
- **Protocol Info**: `00 10 51`
- **Bit Rate**: 106 kbit/s unicamente
- **Max Frame Size**: 24 bytes
- **Frame Wait Time**: ~9.666 ms (FWI=5, 1024 ETUs)

> [!tip] Identificacion rapida
> Si al ejecutar `hf search` ves un tag ISO 14443-B con UID `FF FF FF FF` y ATQB `FF FF FF 22 00 10 51`, es muy probable que sea un tag CryptoRF de Atmel.

### 2.2 Lectores compatibles

| Lector | Chip | Funciona con CryptoRF | Notas |
|--------|------|-----------------------|-------|
| Proxmark3 RDV4 | - | Si | Mejor opcion, buena antena |
| Proxmark3 Easy | - | Parcial | Problemas de senal/antena |
| ACR122U | PN532 v1.4 | Si | Funciona en sweet spots de antena |
| Touchatag | PN532 | Si | Mejor en puntos especificos de la antena |
| SCL3711 | PN533 | No | No detecta tags CryptoRF |
| ASK LoGO | PN533 | No | Soporte ASK LoGO no disponible en libnfc |

> [!warning] Lectores PN533
> Los lectores basados en PN533 (SCL3711, ASK LoGO) **no funcionan** con CryptoRF. Se necesita un lector basado en PN532.

### 2.3 El IC AT88SC018

El AT88SC018 es un **coprocesador criptografico** que se usa en algunos sistemas para generar challenge y valores aleatorios para la autenticacion CryptoRF. Se comunica via TWI (Two-Wire Interface) con el microcontrolador host.

Ejemplo de sistema documentado: Microcontrolador **Coldfire MCF5372LCVM240** que se comunica via TWI con:
- Lector AT88RF1354 (para el tag)
- IC AT88SC018 (para generacion criptografica)

---

## 3. Lectura con Proxmark3

### 3.1 Deteccion del tag

Comandos principales para detectar un tag CryptoRF:

| Comando | Descripcion |
|---------|-------------|
| `hf search` | Escaneo automatico de todos los tags 13.56 MHz |
| `hf 14b info` | Informacion detallada de tag ISO 14443-B |
| `hf 14b raw -cav --data 050000` | Comando raw para solicitar ATQB de CryptoRF |

Ejemplo de salida exitosa de `hf search`:

```
[-] Searching for ISO14443-B tag...
[+] UID : FF FF FF FF
[+] ATQB : FF FF FF 22 00 10 51
[+] CHIPID : 00
[+] App Data: FF FF FF 22
[+] Protocol: 00 10 51
[+] Bit Rate: 106 kbit/s only PICC <-> PCD
[+] Max Frame Size: 24 bytes
[+] Protocol Type: Protocol is not compliant with ISO/IEC 14443-4
[+] Frame Wait Integer: 5 - 1024 ETUs | 9664 us
[+] App Data Code: Application is Proprietary
[+] Frame Options: NAD is not supported
[+] Frame Options: CID is supported
```

### 3.2 Comandos raw ISO 14443-B

| Comando Raw | Bytes | Descripcion |
|-------------|-------|-------------|
| REQB / WUPB | `05 00 00` | Solicitud de ATQB |
| Read System Zone | `16 00 AA LL` | Leer zona de sistema en direccion AA, longitud LL |
| Read User Zone | `12 00 AA LL` | Leer zona de usuario en direccion AA, longitud LL |
| Verify Crypto | `18 00 ...` | Comando de autenticacion criptografica |
| Change User Zone | `11 ZZ` | Cambiar zona de usuario activa (ZZ = numero de zona) |
| Supply Password | `1C 00 PP PP` | Suministrar password de acceso |

### 3.3 Script CryptoRF para Proxmark3

Se compartio un script para encapsular comandos raw de Proxmark3 para interactuar con tags CryptoRF:

```
https://gist.github.com/shuffle2/2e8c8464064045d1beae228e422960bf
```

> [!tip] Uso del script
> Este script envuelve los comandos raw PM3 para facilitar la interaccion con CryptoRF. Funciona con tags AT88RF04C desde PM3 RDV4. Permite leer/escribir zonas de usuario y sistema, asi como realizar autenticacion.

### 3.4 Comandos Proxmark3 especificos CryptoRF

| Comando | Parametros | Descripcion |
|---------|-----------|-------------|
| `hf cryptorf info` | - | Informacion del tag CryptoRF (requiere firmware compilado con soporte) |

> [!warning] Soporte en firmware
> El soporte CryptoRF en Proxmark3 requiere descomentar el codigo de CryptoRF y recompilar/reflashear. En versiones antiguas, `hf cryptorf info` puede no retornar nada incluso con un tag presente. Las versiones mas recientes del \x00FW\x00 tienen mejor soporte 14b que beneficia a CryptoRF.

---

## 4. Herramienta nfc-cryptorf

### 4.1 Descripcion

`nfc-cryptorf` es una herramienta de linea de comandos para interactuar con tags CryptoRF usando lectores NFC basados en libnfc.

- **Repositorio**: https://github.com/nfc-tools/nfc-cryptorf
- **Basado en**: CryptoRF example (c) Radboud University Nijmegen
- **Wiki**: http://nfc-tools.org/index.php?title=Nfc-cryptorf
- **Mantenedor actualizado**: `doegox` (version actualizada a libnfc moderno)

### 4.2 Compilacion y uso

La version original del codigo es compatible con commits de libnfc de 2009 (30/09/2009). La version actualizada por doegox funciona con libnfc moderno.

**Secuencia de uso tipica:**

```
1. Detectar tag ISO 14443-B
2. Enviar password (Supply password for communication)
3. Leer Ci(0) de System Zone (offset = 0x50)
4. Calcular valores de autenticacion con card secret
5. Authenticate usando Gc, Ci y random Q
6. Leer nuevo Ci de System Zone (respuesta del tag)
7. Si autenticacion falla: ERROR: Authentication failed
```

### 4.3 Salida de ejemplo

```
Connected to NFC device: ACR122U102 - PN532 v1.4 (0x07)

The following (NFC) ISO14443-B tag was found:
 ATQB: 50 ff ff ff ff ff ff ff 22 00 10 51
 ID: 01 00 00 00

Changing active userzone
R: 11 02
T: 11 00 00

Suppling password for communication
R: 1c 00 54 6d ae
T: 1c 11 d9

Reading first Ci(0) from the system zone (offset = 0x50)
R: 16 00 50 07
T: 16 00 55 ff ff ff ff ff ff ff 00

* Computing authentication values with card secret

Authenticate using Gc, Ci and random Q
R: 18 00 ef d2 2d ca 79 1a eb 66 0a cb cb b3 0c d4 5d 45
T: 18 11 a9

Reading new Ci value from the system zone (tag-answer)
R: 16 00 50 07
T: 16 00 56 ff ff ff ff ff ff ff 00

ERROR: Authentication failed
```

> [!info] Error de autenticacion esperado
> El error "Authentication failed" es normal cuando se usa una clave incorrecta (wrong key). La herramienta funciona correctamente; solo necesita la clave secreta (Gc) correcta para autenticarse.

---

## 5. Protocolo de Autenticacion CryptoRF

### 5.1 Conceptos fundamentales

| Termino | Descripcion |
|---------|-------------|
| **Gc** (Card Secret) | Clave secreta diversificada almacenada en el tag |
| **Ci** (Cryptogram) | Valor criptografico almacenado, cambia tras cada autenticacion |
| **Q** | Numero aleatorio generado por el host (Qa) |
| **CH** | Challenge generado por el host |
| **Si** (Session Seed) | Semilla de sesion derivada tras autenticacion |
| **Fi** | Secret seed (semilla secreta) |
| **Kid** | Key identifier (constante) |
| **Nc+** | Valor de diversificacion |
| **Gi** | Clave diversificada derivada de Fi, Nc+ y Kid |

### 5.2 Flujo de autenticacion

El proceso de autenticacion CryptoRF sigue estos pasos:

```
1. HOST -> TAG: Enviar (ID, Qa, Ch) via Verify Crypto Command
 - Qa = random generado por host
 - Ch = challenge calculado a partir de la clave diversificada Gi
 - Gi se deriva de: Fi (secret seed) + Nc+ + Kid (constante)

2. TAG verifica: Calcula CH usando su propio G (card secret)
 - CH, CiA, SiA = cryptolib_function(G, Ci, Qa)
 - Si Ch == CH -> Autenticacion exitosa

3. TAG -> HOST: Nuevo Ci (cryptograma actualizado)

4. HOST repite: Lee nuevo cryptograma, calcula nuevo ChE, CiE, SiE
 - Usa nueva semilla de sesion para cifrado

5. HOST y TAG usan SiA para cifrado XOR de datos en comunicacion posterior
```

### 5.3 Detalle del proceso criptografico

> [!info] Flujo detallado (documentado en comunidad)
> El host envia `(ID)QaCh` para el comando Verify Crypto. Esto se deriva de la clave diversificada (Gi) o del valor hash de la semilla secreta Fi, Nc+ y la constante Kid.
> Luego el host usa la clave diversificada, el Criptograma Ci y el Numero aleatorio Qa para autenticarse (envia ID, Qa, Ch).
> El PICC verifica este valor contra su propio calculo usando Qa. Usa la semilla secreta G del tag: `CH, CiA, SiA = cryptolib_function(G, Ci, Qa)`. Si `Ch == CH`, la autenticacion es exitosa.
> El proceso itera: el host lee el nuevo Criptograma, calcula un nuevo ChE, CiE y SiE.

### 5.4 Cifrado de datos

> [!important] SiA como clave de cifrado
> **SiA** (Session Seed de autenticacion) es la semilla secreta usada para ejecutar el cifrado XOR de los datos. Este valor se deriva durante la autenticacion y se usa para cifrar/descifrar las comunicaciones subsiguientes.
> El cifrado usa XOR de forma extensiva pero no exclusiva. La criptografia subyacente se basa en la libreria cryptolib de CryptoMemory/SecureMemory.

**Correccion importante observada en comunidad:**

> [!warning] Correccion sobre SiA
> SiA/Ci_2 es el siguiente Gc para autorizacion de cifrado. Si bien usa XOR de forma extensiva, no es exclusivamente XOR. El componente clave es familiarizarse con los **papers de Garcia** y sus matematicas, o tener un osciloscopio para analisis de consumo en campo (power analysis). **Estado:** observado en comunidad.

### 5.5 Comportamiento del password encriptado

Hallazgo clave:

> [!tip] El tag NO desencripta el password
> Cuando el tag recibe el password encriptado, **no lo desencripta**. En su lugar, encripta su propia copia del password en texto claro y **compara los cifrados**. Esta es una estrategia comun en autenticacion mutua (comparar hashes en vez de desencriptar).

---

## 6. Proceso de Lectura y Encriptacion paso a paso

### 6.1 Trace completo de comunicacion (caso practico)

A continuacion se documenta un caso practico de comunidad para leer datos de un tag AT88RF04C con reader AT88RF1354:

**Paso 1: Leer System Zone (direccion 0x18)**

```
Comando: Read System Zone
Param = 00, ADDR = 18, Len = 07
Respuesta: 000B001600A03A13C055D1303000
Parseado: ACK=00, Data=A03A13C055D13030, Status=00
```

**Paso 2: Leer System Zone (direccion 0x70)**

```
Comando: Read System Zone
Param = 00, ADDR = 70, Len = 07
Respuesta: 000B001600554D96FC0FF0FAC300
Parseado: ACK=00, Data=554D96FC0FF0FAC3, Status=00
```

**Paso 3: Verify Crypto (autenticacion con G2)**

```
Comando: Verify Crypto Command
Key Index = 02 (Secret Seed G2)
Q1-8 = 9DC9623655375560
CH1-8 = E9BC181A1FF01D37
Respuesta: 000300180000
Parseado: Data=180000
```

**Paso 4: Leer System Zone de nuevo (direccion 0x70)**

```
Comando: Read System Zone
Param = 00, ADDR = 70, Len = 07
Respuesta: 000B00160055B159C2A31213A000
Parseado: ACK=00, Data=55B159C2A31213A0, Status=00
```

> [!info] El valor en 0x70 cambia
> Notese que la direccion 0x70 devuelve valores diferentes antes y despues de autenticar (`554D96FC0FF0FAC3` vs `55B159C2A31213A0`). Esto es normal: el criptograma Ci se actualiza tras cada operacion criptografica.

**Paso 5: Verify Crypto (con S2 - Session Encryption Key)**

```
Comando: Verify Crypto Command
Key Index = 12 (Session Encryption Key S2)
Q1-8 = 9C31E4A9352EB6EB
CH1-8 = B492F00A7CEA4C0F
Respuesta: 000300180000
Parseado: Data=180000
```

**Paso 6: Leer System Zone (direccion 0x70, tercera vez)**

```
Comando: Read System Zone
Param = 00, ADDR = 70, Len = 07
Respuesta: 000B001600554640B8118C88C900
Parseado: ACK=00, Data=554640B8118C88C9, Status=00
```

**Paso 7: Leer User Zone**

```
Comando A: Read User Zone, ADDR=18, Len=00
Respuesta: 00040012008A00
Parseado: ACK=00, Data=8A, Status=00

Comando B: Read User Zone, ADDR=08, Len=0F
Respuesta: 001300120058BC6E20EB1A9EE483A9FD008843AB1400
Parseado: ACK=00, Data=58BC6E20EB1A9EE483A9FD008843AB14, Status=00
```

> [!warning] Datos cifrados
> El dato leido de la User Zone (`58BC6E20EB1A9EE483A9FD008843AB14`) esta **cifrado**. Cada vez que se lee, el valor es diferente porque la sesion criptografica genera valores distintos.
> Para descifrarlo se necesita:
> 1. La clave secreta (Gc) del tag
> 2. Los valores de sesion (SiA) derivados de la autenticacion
> 3. El algoritmo de cifrado CryptoRF (basado en cryptolib)

### 6.2 Key Index Values

| Key Index | Nombre | Descripcion |
|-----------|--------|-------------|
| `02` | Secret Seed G2 | Semilla secreta para autenticacion inicial |
| `12` | Session Encryption Key S2 | Clave de cifrado de sesion |

---

## 7. Criptoanalisis del Cifrado Atmel

### 7.1 Papers fundamentales

| Paper | Autores | Contenido |
|-------|---------|-----------|
| **Cryptanalysis of the Atmel Cipher in SecureMemory, CryptoMemory and CryptoRF** | Alex Biryukov, Ilya Kizhvatov, Bin Zhang | Version completa (22 paginas) con pruebas de teoremas |
| **Dismantling SecureMemory, CryptoMemory and CryptoRF** | Garcia et al. | Disponible en ACM Digital Library |
| **eprint.iacr.org/2011/707.pdf** | Biryukov, Kizhvatov, Zhang | Version completa del paper de criptoanalisis |
| Slides (47 paginas) | - | Presentacion complementaria |

> [!tip] Donde encontrar los papers
> - Paper completo (22 paginas): https://eprint.iacr.org/2011/707.pdf
> - ACM Digital Library: buscar "Dismantling SecureMemory, CryptoMemory and CryptoRF"
> - z-library tiene una buena seleccion de papers academicos (puede no tener el principal)
> - Documentacion oficial: http://www.proxmark.org/files/Documents/13.56%20MHz%20-%20CryptoRF/

### 7.2 El cifrado en el codigo de Proxmark3

La implementacion del cifrado CryptoRF esta en el codigo fuente de Proxmark3:

```
common/cryptorf/cryptolib.c
```

Referencia especifica al problema de divergencia de estado del cifrado:
```
https://github.com/RfidResearchGroup/proxmark3/blob/984a92d88da792abf3538d568fe56a65cd73e4c3/common/cryptorf/cryptolib.c#L337
```

> [!info] Estado del cifrado
> El estado del cifrado (cipher state) coincide a traves de las 2 etapas de autenticacion (auth y encryption) y sigue coincidiendo durante `cm_grind_read_system_zone`. Sin embargo, cuando se envia el password encriptado, los estados del cifrado pueden divergir si no se entiende correctamente el protocolo. (Resuelto: el tag encripta su copia y compara, no desencripta).

### 7.3 Ataques potenciales

| Metodo | Viabilidad | Notas |
|--------|------------|-------|
| **Recuperacion de clave con trace autenticado** | Alta | Motor CUDA desarrollado en comunidad para romper la clave dado un trace con autenticacion valida |
| **Analisis de consumo (Power Analysis)** | Media | Requiere osciloscopio especializado |
| **Ataque de luz de alta intensidad** | Teorica | El AT88SC6416CRF tiene sensor de deteccion de luz. Combinacion de masking EEPROM + sensor podria permitir ataque tipo Bunni 2010 / Flylogic |
| **Tearing attack** | Teorica | Mencionado en papers recientes al momento de la discusion (2021) |

### 7.4 Sensor de luz en AT88SC6416CRF

> [!warning] Proteccion contra ataques de luz
> La documentacion del AT88SC6416CRF menciona un sensor para detectar ataques de luz de alta intensidad. Esto sugiere que el chip tiene protecciones contra:
> - Ataques de luz tipo Bunni (2010)
> - Tecnicas de Flylogic Engineering
> - Modificacion de EEPROM mediante masking
> No se ha encontrado documentacion detallada sobre este sensor.

---

## 8. CryptoRF en Impresoras Evolis

### 8.1 Uso en impresoras Evolis Primacy

Los **ribbons (cintas)** de las impresoras Evolis Primacy utilizan tags CryptoRF para:

| Funcion | Descripcion |
|---------|-------------|
| **Anti-pirateria** | Prevenir el uso de ribbons de terceros (anti-counterfeit) |
| **Identificacion** | Identificar el tipo de ribbon |
| **Conteo** | Rastrear uso y cantidad restante del ribbon |
| **Duplex** | Habilitar impresion duplex |

### 8.2 Tags en ribbons Evolis

- Fisicamente se ven como tags CryptoRF estandar
- Responden a `nfc-list` como ISO 14443-B con TagToGo reader
- Con PM3 RDV4: `hf tune` muestra caida de voltaje con el tag en el campo

> [!tip] Blank tags disponibles
> Existen blank tags CryptoRF que usan el **transport password** por defecto. Estos son utiles para testing y desarrollo.

### 8.3 Lectura de zonas en Evolis

En un caso practico se reportaron los siguientes hallazgos al leer tags de ribbon Evolis:

- Se puede leer la identidad del ribbon en las zonas accesibles
- **No se puede leer la User Zone 0** (probablemente protegida/lockeada)
- No se encontro la capacidad del ribbon en ninguna zona
- Se necesita autenticacion para acceder a zonas protegidas

**Estado:** observado en comunidad.

> [!info] Terceros
> Existen ribbons de terceros con el mismo tag clonado. Se desconoce como lograron clonar los tags.

---

## 9. Recuperacion de Claves con CUDA

### 9.1 Herramienta de comunidad (motor CUDA)

En comunidad se desarrollo un **motor CUDA** para recuperar claves CryptoRF a partir de un **trace autenticado** (captura de comunicacion entre reader y tag con una autenticacion valida). **Estado:** observado en comunidad.

| Requisito | Descripcion |
|-----------|-------------|
| Trace autenticado | Captura de comunicacion entre reader y tag durante autenticacion exitosa |
| CUDA | GPU NVIDIA para aceleracion |
| Verify Crypto en trace | El trace debe contener el comando Verify Crypto y la respuesta |

### 9.2 Como obtener un trace autenticado

1. **Sniffear la comunicacion** entre el reader original y el tag
2. Realizar operaciones (ej: trabajos de impresion) mientras se captura el trafico
3. Verificar que el trace contiene `Verify Crypto` con respuesta exitosa
4. Proporcionar el trace a la herramienta CUDA

> [!warning] Trace autenticado necesario
> Sin un trace que contenga una autenticacion valida, no es posible recuperar la clave. El sniffing debe capturar la sesion completa incluyendo los valores Q, CH y las respuestas del tag.

### 9.3 Datos adicionales utiles

- **Transport password**: Los tags nuevos usan un password de transporte por defecto
- **Blank tags**: Tienen el password de transporte y son utiles para testing
- **Script CryptoRF**: Para interactuar con los tags desde PM3

---

## 10. Scripts y Herramientas

### 10.1 Repositorios y herramientas

| Herramienta | URL | Descripcion |
|-------------|-----|-------------|
| nfc-cryptorf | https://github.com/nfc-tools/nfc-cryptorf | Herramienta libnfc para CryptoRF (doegox) |
| Proxmark3 | https://github.com/RfidResearchGroup/proxmark3 | Firmware PM3 con soporte CryptoRF |
| Script CryptoRF | https://gist.github.com/shuffle2/2e8c8464064045d1beae228e422960bf | Wrapper de comandos raw PM3 para CryptoRF |
| Wiki nfc-cryptorf | http://nfc-tools.org/index.php?title=Nfc-cryptorf | Documentacion wiki |
| Documentacion CryptoRF | http://www.proxmark.org/files/Documents/13.56%20MHz%20-%20CryptoRF/ | Documentos oficiales de referencia |

### 10.2 Secure Memory Recovery Tool

La herramienta de **Roel** para recuperacion de SecureMemory:

- Obtuvo soporte **multithreaded**
- Incluye **colores** en la salida para mejor legibilidad

> [!info] Relacion con CryptoRF
> La herramienta de SecureMemory comparte la base criptografica con CryptoRF (mismo cifrado Atmel). Los avances en SecureMemory benefician indirectamente a CryptoRF.

---

## 11. Troubleshooting

### 11.1 Tabla de problemas y soluciones

| Problema                                                          | Solucion                                                                                                          |
| ----------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `hf search` no detecta tag CryptoRF despues de detectarlo una vez | Problema de regresion en soporte 14b. Probar `hf 14b raw -cav --data 050000` directamente                         |
| PM3 Easy no obtiene respuesta de tag CryptoRF                     | El PM3 Easy tiene problemas de antena. Recomendado usar PM3 RDV4                                                  |
| Necesito poner 2 tags para obtener lectura                        | Senal insuficiente. Intentar poner espacio entre tags y antena. Considerar actualizar a RDV4                      |
| `hf cryptorf info` no retorna nada                                | Soporte CryptoRF en firmware puede necesitar ser compilado con CryptoRF habilitado. Tambien verificar soporte 14b |
| `nfc-cryptorf` no detecta tag con SCL3711/ASK LoGO                | Lectores PN533 no funcionan con CryptoRF. Usar lector basado en PN532 (ACR122U, Touchatag)                        |
| Authentication failed con nfc-cryptorf                            | Se necesita la clave secreta (Gc) correcta. Con clave incorrecta, la autenticacion siempre falla                  |
| Solo detecta tag en cierta posicion (sweet spot)                  | Antena de lectores genericos no esta optimizada para CryptoRF. Probar diferentes posiciones y distancias          |
| No se puede leer User Zone 0                                      | Zona probablemente protegida por configuracion de acceso. Necesita autenticacion con clave correcta               |
| Cipher state diverge tras auth encriptada                         | El tag no desencripta el password; encripta su copia y compara. Revisar logica del protocolo                      |
| Datos leidos cambian cada vez                                     | Normal: la sesion criptografica genera valores diferentes. Los datos estan cifrados                               |
| ASK LoGO no soportado por libnfc                                  | Soporte ASK LoGO no disponible en libnfc al momento de las pruebas. Usar otro lector                              |
| Error de compilacion estatica del codigo original                 | Codigo original compatible solo con commits de libnfc de 2009. Usar version actualizada de doegox                 |
| Dos tags causan conflicto al escribir                             | Solo un tag debe estar en el campo del lector. Separar fisicamente los tags                                       |

### 11.2 Consejos de antena y posicionamiento

> [!tip] Posicionamiento del tag
> 1. Dejar espacio entre el tag y la antena del Proxmark3
> 2. No colocar tags directamente sobre la antena
> 3. Probar diferentes posiciones (sweet spots)
> 4. Evitar multiples tags en el campo simultaneamente
> 5. Para PM3 Easy: considerar actualizacion a RDV4 para mejor antena

### 11.3 Firmware y compilacion

> [!warning] Compilar con soporte CryptoRF
> En versiones antiguas del firmware, el codigo CryptoRF estaba comentado y necesitaba ser descomentado para compilar con soporte. Verificar la version actual del \x00FW\x00 para soporte nativo.
> Las mejoras en el soporte 14b del RDV4 (2023) abren la puerta para mejor soporte CryptoRF.

---

## 12. Referencias y Documentacion

### 12.1 Datasheets

| Documento | URL / Referencia |
|-----------|-----------------|
| AT88RF04C Datasheet | Descargar de la fuente oficial Microchip/Atmel (microchip.com) |
| AT88RF1354 (Reader) Datasheet | Descargar de la fuente oficial Microchip/Atmel (microchip.com) |
| AT88SC018 Datasheet | Descargar de la fuente oficial Microchip/Atmel (microchip.com) |
| Documentacion general CryptoRF | http://www.proxmark.org/files/Documents/13.56%20MHz%20-%20CryptoRF/ |

### 12.2 Papers academicos

| Paper | URL |
|-------|-----|
| Cryptanalysis of the Atmel Cipher (22 pag, completo) | https://eprint.iacr.org/2011/707.pdf |
| Dismantling SecureMemory, CryptoMemory and CryptoRF | ACM Digital Library |

### 12.3 Recursos adicionales

| Recurso | URL |
|---------|-----|
| nfc-cryptorf wiki | http://nfc-tools.org/index.php?title=Nfc-cryptorf |
| nfc-cryptorf repo | https://github.com/nfc-tools/nfc-cryptorf |
| \x00PM3IC\x00 repo | https://github.com/RfidResearchGroup/proxmark3 |
| Script CryptoRF PM3 | https://gist.github.com/shuffle2/2e8c8464064045d1beae228e422960bf |
| Video SecureMemory Recovery Tool | https://www.youtube.com/watch?v=92w3HOjJVeE |
| Articulo Bunni (ataque de luz, 2010) | Referencia historica |
| Flylogic Engineering | Tecnicas de analisis de chips |

---


---

## Crosslinks

- [[Proxmark3]] - Notas generales del Proxmark3
- [[ISO 14443-B]] - Protocolo base de CryptoRF
- [[CryptoMemory]] - Familia de cifrado Atmel relacionada
- [[SecureMemory]] - Predecesor criptografico de CryptoRF
- [[NFC Tools]] - Herramientas NFC incluyendo nfc-cryptorf
- [[Evolis Printer]] - Uso de CryptoRF en impresoras Evolis
- [[Atmel Cipher]] - Criptoanalisis del cifrado Atmel
- [[Power Analysis]] - Tecnicas de ataque por consumo
- [[RFID Antenna]] - Consideraciones de antena para lectura

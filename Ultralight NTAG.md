---
title: Ultralight NTAG
aliases:
 - MIFARE Ultralight
 - NTAG213
 - NTAG215
 - NTAG216
 - NTAG21x
 - MFU
 - Ultralight EV1
 - NTAG 424 DNA
 - NTAG 22x DNA
 - Magic NTAG
 - USCUID-UL
tags:
 - Ultralight
 - NTAG
 - NXP
 - NFC
 - Proxmark3
date: 2026-06-08
---

# Ultralight / NTAG

> [!warning] Uso responsable
> Esta nota documenta investigación de seguridad, análisis técnico y modelos de amenaza sobre sistemas RFID/NFC/PACS. Úsala solo en laboratorio, hardware propio o entornos con autorización explícita. No debe aplicarse sobre sistemas ajenos, activos o en producción.

---

## Tabla de Contenidos

- [[#1. Visión General de la Familia]]
- [[#2. Comandos Proxmark3]]
- [[#3. NDEF en Ultralight y NTAG]]
- [[#4. Capability Container (CC)]]
- [[#5. Mirror Function y Contadores]]
- [[#6. Lock Bits y Seguridad]]
- [[#7. Tear-off Attacks]]
- [[#8. Signature Verification y Detección de Clones]]
- [[#9. Tags Mágicos y Cambio de UID]]
- [[#10. Password en NTAG21x]]
- [[#11. Tags en Impresoras 3D (DRM)]]
- [[#12. NTAG 22x DNA y SUN]]
- [[#13. NTAG en Buzones (SingPost)]]
- [[#14. Recursos y Datasheets]]
- [[#15. Troubleshooting]]

---

## 1. Visión General de la Familia

La familia **MIFARE Ultralight** y **NTAG21x** de NXP son tags NFC Type 2 de 13.56 MHz basados en [[ISO 14443A]]. No poseen criptografía asimétrica; su seguridad se basa en password de 4 bytes (PACK de 2 bytes), lock bits de un solo uso, y contadores de lectura.

| Tag | Memoria de usuario | Capability Container | Notas |
|---|---|---|---|
| MIFARE Ultralight | 512 bit (16 pages x 4 bytes) | Requiere escribir CC en page 3 | OTP (One-Time Programmable) |
| MIFARE Ultralight EV1 | 640/1312 bit | Requiere escribir CC en page 3 | Incluye counters y autenticación |
| NTAG213 | 144 bytes (36 pages) | Pre-configurado de fábrica | PWD/PACK, counter, mirror |
| NTAG215 | 504 bytes (135 pages) | `E1103E00` pre-configurado | Usado por amiibo, 3D printers |
| NTAG216 | 888 bytes (231 pages) | Pre-configurado | Más memoria para NDEF |

> [!info] Relación con otras familias
> Ultralight/NTAG son la base de tags Type 2 NFC. Para tags con criptografía real ver [[DESFire]], [[MIFARE]], [[SEOS]]. Para LF ver [[Tags LF de 125 kHz]], [[T55xx - T5577]].

---

## 2. Comandos Proxmark3

### 2.1 Identificación y lectura del tag

| Comando | Parámetro | Descripción |
|---|---|---|
| `hf search` | (ninguno) | Detecta tipo de tag en el campo NFC |
| `hf mfu info` | (ninguno) | Muestra información completa del tag Ultralight/NTAG: tipo, UID, BCC, lock bits, OTP, NDEF, signature, version |
| `hf mfu ndefread` | (ninguno) | Lee el mensaje NDEF almacenado en el tag |
| `hf mfu dump` | (ninguno) | Realiza un dump completo de la memoria del tag |

### 2.2 Escritura de datos

| Comando | Parámetro | Descripción |
|---|---|---|
| `hf mfu wrbl` | `-b <page>` | Especifica el numero de pagina (block) a escribir |
| `hf mfu wrbl` | `-d <hex>` | Datos hex a escribir (exactamente 4 bytes / 8 hex chars por pagina) |
| `hf mfu wrbl` | `-b 03 -d E1101000` | Escribe el Capability Container en Ultralight |
| `hf mfu restore` | (ninguno) | Restaura un dump previamente guardado al tag |

### 2.3 Comandos de NDEF (familia `hf mf` -- solo para MIFARE Classic, NO para NTAG)

| Comando | Nota |
|---|---|
| `hf mf ndefread` | Solo funciona en MIFARE Classic con MAD. **NO usar en NTAG/Ultralight** |
| `hf mf ndefwrite` | Solo MIFARE Classic. Para NTAG/Ultralight, escribir manualmente con `hf mfu wrbl` |

> [!warning] Confusion comun: `hf mf` vs `hf mfu`
> `hf mf` = MIFARE Classic (1K/4K). `hf mfu` = MIFARE Ultralight / NTAG.
> Son familias completamente diferentes. El comando `hf mf ndefread` fallara con "Auth error" en un NTAG porque intenta autenticarse con claves MIFARE Classic.

> [!tip] Sobre `hf mfu ndefwrite`
> **No existe** como comando nativo en Proxmark3. Para escribir NDEF en Ultralight/NTAG hay que:
> 1. Escribir manualmente con `hf mfu wrbl` pagina por pagina (4 bytes a la vez).
> 2. Editar un dump hex manualmente y hacer `hf mfu restore`.
> 3. Usar un script Lua externo.
> 4. Usar una app NFC en el telefono (NFCTools, etc.).

---

## 3. NDEF en Ultralight y NTAG

### 3.1 Estructura de un mensaje NDEF Type 2

Un tag NFC Type 2 almacena NDEF de la siguiente forma:

```
Page 03: Capability Container (CC) - 4 bytes
Page 04: Inicio del mensaje NDEF
 Byte 0: 03 (NDEF message marker)
 Byte 1: xx (longitud del mensaje NDEF, 1 byte si < 255)
 Byte 2..N: yy (payload NDEF)
 Ultimo byte: FE (terminador)
```

> [!info] Formato detallado
> `03 xx [NDEF message] FE`
> - `03` = NDEF Message TLV tag
> - `xx` = longitud en bytes (1 byte si mensaje < 255 bytes, que es obligatorio en Ultralight/NTAG21x)
> - `FE` = Terminator TLV
> --

### 3.2 Procedimiento paso a paso para escribir NDEF en NTAG215

1. Preparar el mensaje NDEF en hexadecimal (usando herramienta externa o manual).
2. Escribir el Capability Container si es necesario (en Ultralight; en NTAG ya viene de fabrica).
3. Dividir el payload hex en bloques de 4 bytes (8 caracteres hex).
4. Escribir cada bloque secuencialmente:

```
hf mfu wrbl -b 04 -d <bytes 1-4>
hf mfu wrbl -b 05 -d <bytes 5-8>
hf mfu wrbl -b 06 -d <bytes 9-12>
...
```

> [!warning] Datos deben ser de 4 bytes exactos
> El comando `hf mfu wrbl` requiere exactamente 4 bytes (8 caracteres hex) por llamada. Si se pasa un bloque mas grande se obtiene: "parameter is too large".
> Solucion: dividir el hex string en chunks de 8 caracteres y escribir pagina por pagina. Alternativamente, editar el dump manualmente y usar `hf mfu restore`.

### 3.3 Script de automatizacion

En discusiones de comunidad se ha documentado el desarrollo de un script para automatizar la copia de registros NDEF a NTAG215. Adaptable a otros chips.

> [!tip] Sobre iOS
> iOS solo soporta URL/URI para lectura NFC en background. Escribir un NDEF URL/URI cubre la mayoria de casos de uso.
> 

### 3.4 Specs NDEF de referencia

| Documento | Descripcion |
|---|---|
| NFCForum-TS-Type-2-Tag_1.1 | Especificacion NFC Forum Type 2 Tag |
| NFCForum-TS-RTD_1.0 | Record Type Definition |
| https://w3c-cg.github.io/web-nfc/#ndef-record-types | NDEF Record Types (W3C) |

---

## 4. Capability Container (CC)

El Capability Container ocupa la **page 3** (direccion `03`) del tag y define como se interpreta la memoria NDEF.

### 4.1 Estructura del CC (4 bytes)

| Byte | Nombre | Descripcion |
|---|---|---|
| `E1` | NDEF Magic Number | Identifica como tag NDEF |
| `10` | Version | Version del mapping (0.1) |
| `3E` / `10` | Tamaño de memoria | Tamaño en bytes de memoria NDEF |
| `00` | Features | Info adicional de capacidades |

### 4.2 CC por modelo de tag

| Tag | Capability Container | Tamaño NDEF |
|---|---|---|
| MIFARE Ultralight | `E1101000` | 16 bytes |
| NTAG213 | `E1101200` | 144 bytes |
| NTAG215 | `E1103E00` | 496 bytes |
| NTAG216 | `E1106D00` | 888 bytes |

> [!warning] CC en Ultralight es OTP (One-Time Programmable)
> En MIFARE Ultralight, el CC se almacena en bloques OTP. Los bits solo se pueden SET (a 1) pero no UNSET (a 0).
> - Si el CC original era `E1103E00` y se escribe `E1101000`, el tamaño efectivo NDEF **disminuye** (se pueden poner bits a 1 en el byte de tamaño, reduciendo el valor).
> - En discusiones de comunidad se ha observado este comportamiento OTP "inverso": el tamaño declarado se puede aumentar pero no reducir.

> [!info] NTAG21x: tamaño de usuario en CC vs memoria real
> El tamaño de memoria de usuario declarado en el CC de NTAG21x es **2 paginas menor** que la memoria real del tag. Con NTAG213 y NTAG215 se puede incrementar al maximo seteando un bit a 1. Con NTAG216 **no** es posible.
> 

> [!tip] CC en NTAG pre-configurado
> Para NTAG21x, el CC ya viene configurado de fabrica. **No es necesario** escribir el CC a menos que se haya corrompido. Si se escribio un CC incorrecto en un Ultralight, puede ser irreversibles por la naturaleza OTP.
> 

### 4.3 Detalle del byte de features (byte 4 del CC)

Ejemplo de `00` desglosado:

```
Bit 7-5: 000 (RFU - Reserved for Future Use)
Bit 4: 0 (No soporta special frame)
Bit 3: 0 (No soporta lock block)
Bit 2-1: 00 (RFU)
Bit 0: 0 (IC no soporta multiple block reads)
```

---

## 5. Mirror Function y Contadores

### 5.1 Mirror Function

NTAG21x soporta **UID mirror** y **counter mirror**, que permiten incluir automaticamente el UID del tag y/o el valor del contador de lectura dentro del mensaje NDEF.

> [!info] Configuracion del mirror
> - Seccion 8.6 y 8.7 del datasheet NTAG213/215/216: https://www.nxp.com/docs/en/data-sheet/NTAG213_215_216.pdf
> - Permite que el tag "refleje" su propio UID y/o contador de lectura en la salida NDEF sin necesidad de re-escribir la memoria.
> - Funciona tanto en NXP genuinos como en clones Fudan/Feiju.


### 5.2 Contador de lectura

NTAG21x tiene un contador de lectura de 3 bytes que se incrementa automaticamente con cada operacion de lectura. Se puede configurar para que se incluya en el mirror.

> [!tip] Uso practico del mirror + counter
> La sustitucion de UID y contador mediante el mirror es una de las funcionalidades mas destacadas del NTAG en discusiones de comunidad.
> En un caso practico se reporto que funciona tambien en clones Feiju NTAG215.
> **Estado:** observado en comunidad.

---

## 6. Lock Bits y Seguridad

### 6.1 Lock bits en NTAG21x

NTAG21x tiene lock bits que, una vez activados, son **irreversibles**:

- **Static Lock bits** (page 2): Bloquean paginas 3-15 de forma permanente.
- **Dynamic Lock bits**: Bloquean paginas adicionales mas alla de la 15.
- **PWD/PACK**: Password de 4 bytes + respuesta de 2 bytes para controlar acceso de lectura/escritura.
- **AUTHLIM**: Limite de intentos de autenticacion fallidos (configurable).

> [!warning] Lock bits son permanentes
> En discusiones de comunidad se ha planteado la duda de si es posible hacer "tear off" de lock bits en NTAG213/215/216 genuinos. No hay forma conocida de revertir lock bits en NTAG NXP genuinos una vez escritos. En clones/magic cards puede ser diferente.
> **Estado:** sin via conocida de reversion; comportamiento en clones pendiente de validar.

---

## 7. Tear-off Attacks

### 7.1 Tear-off en MIFARE Ultralight EV1 counters

Se desarrollo codigo C (`countertear_mfu_ev1.c`) para mejorar el ataque tear-off contra contadores de MIFARE Ultralight EV1, especialmente cuando el byte mas significativo (MSB) es mayor que 0.

> [!info] Que es tear-off?
> Tear-off es una tecnica que consiste en interrumpir (cortar la alimentacion) al tag en un momento preciso durante una operacion de escritura, con el objetivo de dejar el tag en un estado parcial/incompleto. En el contexto de contadores, se busca reducir el valor del contador sin completar la escritura completa.
> Ver tambien: [[MIFARE]]

### 7.2 Tear-off en paginas de configuracion NTAG21x

En discusiones de comunidad se planteo como duda abierta si es viable aplicar tear-off sobre las config pages de NTAG21x. No se ha confirmado si es viable.
**Estado:** duda abierta, pendiente de validar.

---

## 8. Signature Verification y Detección de Clones

### 8.1 Firma ECDSA en NTAG21x

NTAG21x genuinos de NXP incluyen una **firma ECDSA** almacenada de fabrica que permite verificar la autenticidad del chip. Proxmark3 puede leer y verificar esta firma con `hf mfu info`.

### 8.2 Ejemplo: Tag con firma invalida

En un caso practico se reporto un NTAG215 con firma fallida:

```
[=] --- Tag Information --------------------------
[+] TYPE: NTAG 215 504bytes (NT2H1511G0DU)
[+] UID: 04 7A 90 44 9E 61 80
[+] UID[0]: 04, NXP Semiconductors Germany
[+] BCC0: 66 ( ok )
[+] BCC1: 3B ( ok )
[+] Internal: 48 ( default )
[+] Lock: 00 00
[+] OTP: E1 10 3E 00

[=] --- Tag Signature
[=] TAG IC Signature: 5D85A6C066B556F2A02E64F89E2AB168
[=] 7C00611CA6047962D212F3C032BC3A94
[+] Signature verification: failed

[=] --- Tag Version
[=] Raw bytes: 0004040201001103
[=] Vendor ID: 04, NXP Semiconductors Germany
[=] Product type: NTAG
[=] Product subtype: 02, 50pF
[=] Major version: 01
[=] Minor version: 00
[=] Size: 11, (512 - 256 bytes)
[=] Protocol type: 03, ISO14443-3 Compliant
```

> [!warning] Firma fallida = clon
> Una firma ECDSA fallida en un tag que reporta Vendor ID `04` (NXP) indica que **no es un chip NXP genuino**. Es probablemente un clon de Fudan (FM11NT), Feiju, u otro fabricante chino. El UID `[0] = 04` es copiado/clonado, no es indicativo del fabricante real.
> En discusiones de comunidad se ha observado que estos chips no son fabricados por NXP, sino por Fudan o Feiju por ejemplo, pero funcionan igual.

### 8.3 Tag Silicon Information

El campo **Tag Silicon Information** muestra datos del wafer original:

```
Wafer Counter: 17576904 (0x10C33C8)
Wafer Coordinates: x 122, y 144 (0x7A, 0x90)
Test Site: 4
```

Estos datos pueden ayudar a identificar lotes de fabricacion.

---

## 9. Tags Mágicos y Cambio de UID

### 9.1 Magic NTAG

Los **tags magicos** permiten cambiar el UID, algo imposible en tags NTAG21x NXP genuinos.

| Tipo de tag magico | Descripcion |
|---|---|
| **USCUID-UL** | Chip magico compatible con Ultralight/NTAG. Permite UID personalizado |
| **FUID** (Fudan UID) | Tags Fudan con UID re-escribible. Usados para clonar tags NTAG |
| **Magic NTAG gen1/gen2** | Diferentes generaciones de tags magicos con comandos especiales de escritura de UID |

> [!info] Como cambiar el UID
> - Solo es posible con **tags magicos** (USCUID-UL, FUID, etc.).
> - NTAG21x NXP genuinos tienen UID grabado de fabrica y es inmutable.
> - Proxmark3 puede detectar y escribir tags magicos con comandos especificos.
> En discusiones de comunidad se confirma que con un magic NTAG (por ejemplo uno de los chips USCUID-UL) si se puede cambiar el UID.

### 9.2 Compatibilidad de clones

| Caracteristica | NXP genuino | Fudan/Feiju | Comentario                    |
|---|---|---|---|
| Mirror function | Si | Si | Confirmado                    |
| Counter | Si | Si | Funciona en clones            |
| Signature | Valida | Fallida | Metodo principal de deteccion |
| PWD/PACK | Si | Si | Mismo comportamiento          |
| Lock bits | Irreversible | Variable | Depende del clon              |

---

## 10. Password en NTAG21x

### 10.1 Modelo de seguridad

NTAG21x **no tiene criptografia**. Su seguridad se basa en:

- **PWD** (4 bytes): Password para autenticacion.
- **PACK** (2 bytes): Respuesta esperada tras autenticacion exitosa.
- **AUTHLIM**: Numero maximo de intentos de password fallidos (0 = ilimitado).
- **Access conditions**: Configuran que operaciones requieren autenticacion.

### 10.2 Recuperacion de password

> [!tip] Sniffing de password
> NTAG21x no tiene criptografia, la password viaja en claro por el aire. Se puede capturar (sniffear) la comunicacion entre un lector legitimo y el tag para obtener la password.
> En discusiones de comunidad se resume asi: el NTAG21x no tiene crypto, es solo una password, y se puede sniffear.

### 10.3 Lock de configuracion irreversible

> [!warning] Configuracion bloqueable de forma irreversible
> NTAG21x tiene paginas de configuracion que, una vez escritas con ciertos valores, **no pueden revertirse**. Esto incluye la activacion del modo de password. Incluso si se obtiene la password via sniffing, si la configuracion de AUTHLIM esta agotada o los bits de proteccion estan lockeados, puede no ser posible desactivar la password.
> En discusiones de comunidad se advierte que la configuracion se puede bloquear de forma irreversible, por lo que podria no ser posible desactivar la password aunque se conozca.

---

## 11. Tags en Impresoras 3D (DRM)

### 11.1 ELEGOO RFID Filament Tags

En discusiones de comunidad se ha reportado que **ELEGOO** usa tags NTAG213 en sus bobinas de filamento para impresoras 3D, similar al sistema DRM de [[DRM en consumibles RFID]].

| Aspecto | Detalle |
|---|---|
| Fabricante de tags | ELEGOO (usando NTAG213) |
| Tag NFC | NTAG213 |
| Password | Posiblemente si (para proteger contra re-escritura) |
| Proposito | Identificacion automatica de tipo/color de filamento |
| Documentacion | Abierta: https://github.com/ELEGOO-3D/ELEGOO-RFID-Tag-Guide |
| Producto | https://us.elegoo.com/products/pla-filament-1-75mm-colored-1kg |
| Hardware reader | CANVAS filament detector board (ver docs.opencentauri.cc) |

> [!info] Soporte en Proxmark3
> En discusiones de comunidad se menciona que deberia existir un script Lua en Proxmark3 para generar diferentes tipos de filamento, y que hay soporte builtin en el cliente PM3 bajo `hf` para tags de impresoras 3D.
> Ver la nota correspondiente para mas detalles sobre este tema.

### 11.2 Comparativa de DRM en impresoras 3D

| Marca | Tipo de tag | Notas |
|---|---|---|
| Bambu | Fudan MIFARE Classic | NO es NTAG216 como se rumoraba. Repos de dumps: existe repo hermano para coleccionar dumps |
| ELEGOO | NTAG213 | Doc abierta, posiblemente con password |
| Ultimaker | NTAG216 | Segun observaciones de comunidad |
| OpenTag (propuesta) | NTAG216 | Propuesta para estandarizar, por precio |

> [!warning] Desinformacion sobre Bambu
> En Reddit se circularizo que Bambu usa NTAG216, pero en discusiones de comunidad se ha confirmado que usan chips **Fudan MIFARE Classic**. El post de referencia era sobre OpenTag, no sobre los tags reales de Bambu.
> Ver: [[DRM en consumibles RFID]]

---

## 12. NTAG 22x DNA y SUN

### 12.1 NTAG 424 DNA y SUN

El mecanismo **SUN** (Secure Unique Number) es una funcionalidad avanzada de:

- **NTAG 424 DNA** (Tag NFC Type 4)
- **DESFire EV3** (Ver [[DESFire]])

SUN genera un unico criptograma por cada lectura del tag, permitiendo al servidor verificar que la lectura proviene de un tag fisico legitimo (no clonado).

> [!tip] SUN vs Mirror
> En discusiones de comunidad se compara: la funcion mirror es util, pero queda muy por debajo de la funcion **SUN** de DESFire EV3 / NTAG 424 DNA.
> Mirror solo incluye UID/counter. SUN incluye un criptograma verificable criptograficamente.

### 12.2 NTAG 22x DNA

En discusiones de comunidad se menciona que **NTAG 22x DNA** trae SUN en formato Type 2 Tag (equivalente simplificado del NTAG 424 DNA).

| Tag | SUN | Tipo | Disponibilidad |
|---|---|---|---|
| NTAG 424 DNA | Si | Type 4 | Disponible |
| NTAG 22x DNA | Si | Type 2 | Aun poco visto en circulacion |
| DESFire EV3 | Si | Type 4 | Disponible |

Datasheet NTAG 22x DNA: https://www.nxp.com/docs/en/data-sheet/NT2H2331G0.pdf

> [!info] Ventaja de NTAG 22x DNA
> En discusiones de comunidad se ha observado que el NTAG 22x DNA encaja bien para casos de uso que requieren SUN, con menos codigo que implementar frente a una solucion basada en NTAG 424, aunque su disponibilidad amplia podria tardar.

---

## 13. NTAG en Buzones (SingPost)

Encontraron tags NTAG en buzones de correo (posiblemente SingPost):

| Propiedad | Valor |
|---|---|
| UID | `<UID_EJEMPLO>` |
| Tipo | NTAG |
| Password | Posiblemente protegido con password de 4 bytes |
| Proposito | Desconocido; otros buzones no tenian tag |

> [!info] Archivo de scan
> Existe un scan de ejemplo del tag (taginfo, formatos `.txt` y `.xml`) con el UID redactado arriba.
>

---

## 14. Recursos y Datasheets

### 14.1 Datasheets NXP

| Documento | URL |
|---|---|
| NTAG213/215/216 Datasheet | https://www.nxp.com/docs/en/data-sheet/NTAG213_215_216.pdf |
| NTAG 22x DNA Datasheet | https://www.nxp.com/docs/en/data-sheet/NT2H2331G0.pdf |

### 14.2 Especificaciones NFC Forum

| Documento | Descripcion |
|---|---|
| NFCForum-TS-Type-2-Tag_1.1 | Type 2 Tag Operation Specification |
| NFCForum-TS-RTD_1.0 | NFC Record Type Definition (RTD) |
| W3C Web NFC NDEF Record Types | https://w3c-cg.github.io/web-nfc/#ndef-record-types |

### 14.3 Recursos externos

| Recurso | URL |
|---|---|
| ELEGOO RFID Tag Guide | https://github.com/ELEGOO-3D/ELEGOO-RFID-Tag-Guide |
| CANVAS Filament Detector | https://docs.opencentauri.cc/hardware/CC2/CANVAS/ |
| Reddit ELEGOO RFID | https://www.reddit.com/r/elegoo/comments/1ksnwzm/ |

---

## 15. Troubleshooting

### 15.1 Tabla de problemas y soluciones

| #   | Problema                                                                   | Solucion                                                                                                                                                                                                  |
| --- | -------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | `hf mfu wrbl -b 04 -d <hex>` devuelve "parameter is too large"             | Los datos deben ser exactamente **4 bytes (8 hex chars)** por pagina. Dividir el payload en chunks de 4 bytes y escribir pagina por pagina. Alternativa: editar dump manualmente y usar `hf mfu restore`. |
| 2   | `hf mf ndefread` da "Auth error" en tag NTAG                               | `hf mf` es para **MIFARE Classic**, no para NTAG/Ultralight. Usar `hf mfu ndefread` en su lugar.                                                                                                          |
| 3   | `hf mfu info` no funciona en Proxmark3 Easy                                | En discusiones de comunidad se reportaron errores de "tear off / no tear off" al ejecutar `hf mfu info`. Posiblemente relacionado con firmware desactualizado del PM3 Easy. Se recomienda actualizar al \x00FW\x00 mas reciente.           |
| 4   | Signature verification "failed" en tag NTAG215 nuevo                       | El tag no es NXP genuino; es un clon (Fudan/Feiju). Esto es normal en tags baratos. Funcionalmente equivalentes. Verificar con `hf mfu info` en el campo "Tag Version" y "Tag Silicon Information".       |
| 5   | Escribir CC incorrecto en Ultralight reduce capacidad NDEF permanentemente | El CC en Ultralight esta en bloques OTP. Los bits solo pueden cambiar de 0 a 1. Si se escribe un CC con tamaño menor, no se puede revertir al original. Para NTAG215 el CC correcto es `E1103E00`.        |
| 6   | No existe comando `hf mfu ndefwrite`                                       | Escribir NDEF manualmente con `hf mfu wrbl` (4 bytes por pagina), o usar `hf mfu restore` con dump editado, o usar app NFC en telefono. Ver seccion [[#3. NDEF en Ultralight y NTAG]].                    |
| 7   | Confusion entre `hf mf` y `hf mfu`                                         | `hf mf` = MIFARE Classic. `hf mfu` = MIFARE Ultralight / NTAG. Son protocolos completamente diferentes. Ver ayuda de cada comando.                                                                        |
| 8   | No se puede revertir lock bits en NTAG genuino                             | Los lock bits en NTAG NXP genuinos son permanentes. No hay tear-off conocido que funcione para lock bits. Considerar clones/magic cards si se necesita flexibilidad.                                      |
| 9   | Password de NTAG21x perdida/olvidada                                       | Hacer sniff de la comunicacion entre lector legitimo y tag. La password viaja en claro (no hay criptografia). Pero si AUTHLIM esta agotado o config esta lockeada, puede ser irreversible.                |

### 15.2 FAQ Rapida

> [!question] Puedo cambiar el UID de un NTAG?
> Solo con **tags magicos** (USCUID-UL, FUID). Los NTAG21x NXP genuinos tienen UID fijo.

> [!question] Puedo escribir NDEF con Proxmark3?
> Si, pero no con un comando directo `ndefwrite`. Hay que escribir manualmente pagina por pagina con `hf mfu wrbl` o restaurar un dump editado.

> [!question] Como saber si mi NTAG es clon?
> Ejecutar `hf mfu info` y verificar "Signature verification". Si falla, es clon (Fudan, Feiju, etc.). Tambien revisar "Tag Silicon Information" y "Tag Version".

> [!question] Puedo descifrar un Ultralight sin sniffing?
> No hay criptografia que "descifrar"; la seguridad es password en claro o lock bits. En discusiones de comunidad se recomienda repasar como funcionan las tarjetas Ultralight y prestar atencion a que variante concreta se esta analizando, ya que existen varias y algunas son bastante diferentes entre si.

> [!question] Mi Proxmark3 Easy no reconoce comandos `hf mfu`
> Actualizar firmware a la ultima \x00VER\x00. El PM3 Easy puede tener firmware limitado o desactualizado.

---

## Temas Relacionados

- [[DESFire]] - MIFARE DESFire (EV1/EV2/EV3) con criptografia real y SUN
- [[MIFARE]] - MIFARE Classic (1K/4K)
- [[iCLASS]] - HID iCLASS
- [[Hitag family]] - NXP Hitag
- [[Control de acceso fisico (PACS)]] - Sistemas de control de acceso fisico
- [[ISO 14443A]] - Standard base para NTAG/Ultralight
- [[ISO 14443B]] - Variante B del standard
- [[ISO 15693]] - Tags de largo alcance
- [[T55xx - T5577]] - Tags LF escribibles
- [[Tags LF de 125 kHz]] - Tags de baja frecuencia
- [[82xx family]] - Familia 82xx
- [[EM4170]] - EM Microelectronic
- [[EM4305 - EM4469]] - Tags EM LF
- [[ePassport]] - Pasaportes electronicos
- [[FeliCa]] - Sony FeliCa
- [[LEGIC Prime]] - LEGIC Prime
- [[LEGIC Advant]] - LEGIC Advant
- [[SEOS]] - HID SEOS
- [[CryptoRF]] - Atmel CryptoRF
- [[CIPURSE]] - OSPT CIPURSE
- [[RFID UHF]] - Tags UHF
- [[Banda magnetica (magstripe)]] - Tarjetas con banda magnetica
- [[Modding de hardware]] - Modificaciones de hardware
- [[Codigos de barras y Digimarc]] - Codigos de barras Digimarc
- [[Depotting y teardown de hardware]] - Teardown de hardware
- [[DRM en consumibles RFID]] - DRM en impresoras 3D (Bambu, ELEGOO, etc.)
- [[ISO 7816 - Smartcards]] - Smartcards con contacto
- [[Tags FDX-B de 134 kHz]] - Tags de identificacion animal
- [[Tags en frecuencias poco comunes]] - Tags en frecuencias no estandar
- [[Control de acceso en ascensores]] - PACS en ascensores

---


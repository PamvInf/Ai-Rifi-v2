---
title: "PIV - Personal Identity Verification"
aliases:
 - PIV
 - FIPS 201
 - HSPD-12
 - PIV-I
 - CIV
 - Card Identity Verification
 - TWIC
 - CAC
 - Smart Card
tags:
 - PIV
 - smartcard
 - FIPS
 - Proxmark3
 - NFC
 - RFID
 - YubiKey
 - biometrics
 - PKI
 - PACS
date: 2026-06-08
---

# PIV - Personal Identity Verification

> [!warning] Uso responsable
> Esta nota documenta investigación de seguridad, análisis técnico y modelos de amenaza sobre sistemas RFID/NFC/PACS. Úsala solo en laboratorio, hardware propio o entornos con autorización explícita. No debe aplicarse sobre sistemas ajenos, activos o en producción.

El soporte PIV del cliente Proxmark3 fue desarrollado principalmente por un contribuidor de comunidad, con los primeros PRs publicos mergeados a partir de enero de 2023.

---

## 2. Estandares y Documentos de Referencia

| Documento | Descripcion | Enlace |
|-----------|-------------|--------|
| NIST SP 800-73 (Part 1-5) | Interfaces for Personal Identity Verification | [NIST](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-73pt3-5.pdf) |
| NIST SP 800-78-4 | Cryptographic Algorithms and Key Sizes for PIV | Descargar de csrc.nist.gov (fuente oficial NIST) |
| NIST FIPS 140-3 | Security Requirements for Cryptographic Modules | Descargar de csrc.nist.gov (fuente oficial NIST) |
| NIST IR 7676 | PIV Card Application Administration | [NIST](https://csrc.nist.gov/pubs/ir/7676/final) |
| NIST SP 800-85A-4 | PIV Card Application Test Guidelines | Referencia para middleware testable |
| PIV Standards and Supporting Documentation | Portal general NIST | [NIST PIV](https://csrc.nist.gov/projects/piv/piv-standards-and-supporting-documentation) |

> [!warning] SP 800-73-5
> La revision 5 de SP 800-73 fue publicada en diciembre 2024. Incluye actualizaciones para Secure Messaging, VCI, y nuevas capacidades criptograficas.

---

## 3. Arquitectura PIV - Slots de Claves y Objetos

### 3.1 Slots de Claves

| Slot | Nombre | Algoritmos | Uso |
|------|--------|------------|-----|
| `9A` | PIV Authentication Key | RSA 1024, RSA 2048, ECC secp256r1 | Autenticacion del portador |
| `9C` | Digital Signature Key | RSA 1024, RSA 2048, ECC secp256r1 | Firma digital |
| `9D` | Key Management Key | RSA 1024, RSA 2048, ECC secp256r1 | Cifrado/key agreement |
| `9E` | Card Authentication Key | RSA 1024, RSA 2048, ECC secp256r1 | Autenticacion de tarjeta (contactless) |
| `9B` | Management Key | 3DES (alg 03) | Administracion PIV |

> [!info] Management Key en YubiKeys modernas
> YubiKeys con firmware >= 5.4 soportan ademas AES-128 (algoritmo `08`), AES-192 (algoritmo `0A`) y AES-256 (algoritmo `0C`) para la management key.

### 3.2 Codigos de Algoritmo PIV

| Codigo | Algoritmo | Bits |
|--------|-----------|------|
| `03` | Triple-DES | 192 |
| `06` | RSA 1024 | 1024 |
| `07` | RSA 2048 | 2048 |
| `08` | AES-128 | 128 |
| `0A` | AES-192 | 192 |
| `0B` | ECC P256 | 256 |
| `0C` | AES-256 | 256 |
| `11` | ECC secp256r1 | 256 |
| `Pin` | PIN | 64 |

### 3.3 Objetos de Datos PIV

- **CHUID** (Card Holder Unique Identifier): Contiene FASC-N, GUID, fecha de expiracion. Free-read (lectura sin autenticacion).
- **X.509 Certificados**: En slots 9A, 9C, 9D, 9E.
- **Huellas dactilares**: Codificadas en formato ANSI/ISO, protegidas (requieren PIN o contacto).
- **Imagen facial**: JPEG 2000, limitada a ~12KB (PIV) o ~16KB (TWIC).
- **Security Object**: Para validacion de CHUID.
- **Capability Container**: Metadatos de capacidades de la tarjeta.

### 3.4 Tamanos Maximos de Objetos

| Tarjeta | Tamano maximo objeto almacenado |
|---------|--------------------------------|
| YubiKey NEO | 2025 bytes |
| YubiKey 4 & 5 | 3052 bytes |

---

## 4. YubiKey como Plataforma PIV

### 4.1 Credenciales por Defecto

| Elemento | Valor por defecto |
|----------|-------------------|
| PIN | `123456` |
| PUK | `12345678` |
| Management Key (3DES, slot 9B) | `010203040506070801020304050607080102030405060708` |

> [!info] Procedencia
> Estos son los valores **de fábrica documentados públicamente por Yubico** (PIN `123456`, PUK `12345678`, management key 3DES de prueba). No son secretos: son los defaults que cualquier dispositivo trae de fábrica y que deben cambiarse antes de cualquier uso real.

> [!warning] Seguridad
> Cambiar SIEMPRE el PIN por defecto (`123456`) y el PUK antes de usar en produccion.

### 4.2 Implementaciones y Particularidades

- YubiKey tiene algunas desviaciones menores del estandar PIV (algunos bits no siguen exactamente la especificacion).
- YubiKey 4 antiguas tuvieron el bug **ROCA** (Infineon RNG), lo que las hace vulnerables.
- Firmware >= 5.4 soporta AES para management key.
- Yubico esta trabajando en mejoras serias de soporte PIV (referencia: [Yubico KeyHistory](https://docs.yubico.com/yesdk/yubikey-api/Yubico.YubiKey.Piv.Objects.KeyHistory.html)).

### 4.3 YubiKey para GPG y SSH

- Ademas de PIV, YubiKey soporta GPG para claves SSH residentes.
- Existen scripts de automatizacion GPG documentados en comunidad: [gpg-automation](https://github.com/woodenphone/gpg-automation).

---

## 5. Proxmark3 - Comandos PIV

### 5.1 Desarrollo del Modulo PIV en PM3

Los comandos PIV fueron desarrollados e integrados en el cliente Proxmark3 por un contribuidor de comunidad. Los PRs publicos comenzaron a mergearse a comienzos de 2023.

> [!info] Interfaz dual
> Los comandos PIV funcionan tanto por **contactless** (NFC/ISO 14443) como por **contact** (ISO 7816 via modulo smartcard del PM3 RDV4). El codigo es el mismo para ambas interfaces, lo que facilita testing.

### 5.2 Comandos Disponibles

| Comando | Descripcion | Notas |
|---------|-------------|-------|
| `piv select` | Selecciona el applet PIV (AID `A0000003080000100000`) | Primer paso obligatorio |
| `piv getdata` | Lee un objeto de datos PIV especifico | Ej: CHUID, certificados |
| `piv authsign` | Autenticacion por firma de nonce con clave privada del slot dado | Soporta ECC y RSA |
| `piv scan` | Escanea la tarjeta y parsea todos los contenedores PIV disponibles | Comando principal de reconocimiento |
| `piv list` | Lista comandos disponibles | Ayuda general |

### 5.3 Parametros de `piv scan`

| Comando | Parametro | Descripcion |
|---------|-----------|-------------|
| `piv scan` | `-s` | Scan basico |
| `piv scan` | `-t` | Activa parseo TLV (muestra detalles de cada objeto) |
| `piv scan` | `-w` | Usa interfaz smartcard (contacto) en vez de contactless |
| `piv scan` | `-st` | Scan contactless con parseo TLV completo |
| `piv scan` | `-stw` | Scan via contacto con parseo TLV completo |

> [!tip] Uso tipico
> Para un escaneo completo contactless con detalle: `piv scan -st`
> Para contacto via modulo smartcard: `piv scan -stw`

### 5.4 Ejemplo de Uso - Lectura de FASC-N (auditoria defensiva)

El FASC-N esta dentro del CHUID, que es free-read (no requiere PIN). Leerlo es util para **reconocimiento/auditoria defensiva**: inventariar tus propias tarjetas, verificar la conformidad de un despliegue o entender que expone un lector mal configurado.

```
piv scan -st
```

Esto parseara el CHUID y mostrara el FASC-N, GUID, fecha de expiracion y otros campos.

> [!warning] No captures FASC-N de terceros
> El FASC-N identifica de forma unica una credencial. Capturar o registrar el FASC-N de tarjetas de terceros sin autorizacion explicita es abusivo y potencialmente ilegal. Limita estas lecturas a tarjetas propias o a tarjetas de test dentro de un alcance de auditoria autorizado.

### 5.5 Limitaciones Actuales

- **PIN no soportado**: durante el desarrollo no se dispuso de tarjetas con PIN para testear. El codigo de verificacion PIN existe pero no ha sido validado. **Estado:** observado en comunidad / pendiente de validar.
- **Algunos tamanos hardcodeados**: El token usado para desarrollo solo soportaba ECC 256bit, por lo que algunos parametros pueden tener tamanos incorrectos para RSA.
- **TLV parsing contextual**: Los tags TLV dependen del contexto (ej: tag `02` significa "Employee Affiliation" en un contexto PIV, pero algo diferente en otro).

### 5.6 Bug de Firmware - APDUs Encadenados

En el desarrollo del modulo PIV se documento un bug en el manejo de APDUs encadenados en el cliente PM3:

> [!bug] Bug resuelto
> Cuando se envian APDUs, PM3 envia el comando y la tarjeta responde con "more data" (SW `61 XX`). PM3 detecta esto y envia un comando GET RESPONSE para obtener los datos. **Esto funciona si los datos miden <= 255 bytes, pero falla para datos mayores porque no hay un loop** para solicitar datos adicionales.
> **Solucion**: se implemento el loop para solicitar datos encadenados de mas de 255 bytes. Esto fue necesario porque los objetos PIV (certificados, CHUID, etc.) pueden ser significativamente mas grandes.

### 5.7 Parsing sin Le

Se documento que sin el campo Le, la tarjeta debe responder con el tamano del objeto:

```
sin Le -> la tarjeta responde con el tamano del objeto
usar el tamano para recuperar datos
```

---

## 6. Lectores PIV y Configuracion

### 6.1 Lectores HID pivClass

| Modelo | Descripcion |
|--------|-------------|
| RP40-H | Lector pivClass standard |
| RKCL40 | Lector pivClass con sidecar LCD/contacto |
| RPK40 | Con PAM integrado |
| MultiClass SE | Multi-tecnologia (Seos, DESFire, Mifare, iClass, Prox, PIV) |
| Signo | Soporta PIV via OSDP |

> [!info] Conversacion pivClass a RevE
> Es posible convertir lectores pivClass a lectores RevE normales usando config cards y Recovery Mode (RM). Los modelos Prox pueden ser convertidos sin problemas. Los modelos non-prox son mas complicados: Recovery Mode puede bloquearse al intentar comunicarse con hardware prox inexistente.

### 6.2 Config Cards para MultiClass SE

Recomienda como punto de partida la config card **SEC9X-CRD-0-033T**:

```
CFG CARD, SE, STD, CFG PFL, LF STD, HF STD/SIO/SEOS/FIPS/CAK/PKI,
485HDX, LED RED, FLSH GRN, BZR ON, OPT TAMP, OPEN COLL,
FIPS 75-BIT, KPF, BFFRD 1 KEY, NO PAR, 4-BIT MSG, LCD 1 F,
IPM OFF, UART OFF, WIEG ON
```

Esta config habilita: Seos, DESFire, Mifare Plus, Mifare Classic SE, iClass Legacy/SE, Prox, y Contact CHUID.

> [!warning] Seguridad sin PAM
> El lector sin PAM **no realiza validacion**, haciendolo aproximadamente tan seguro como Prox. Solo recomendado para aplicaciones de baja seguridad (parking, mantrap).

### 6.3 Salidas Wiegand Soportadas (sin PAM)

| Formato | Bits |
|---------|------|
| Wiegand standard | 40 bits |
| Wiegand standard | 64 bits |
| GSA FIPS 201 | 75 bits |
| UUID | 128 bits |
| FASC-N completo | 200 bits |

### 6.4 Omnikey para FASC-N

Para extraer FASC-N de forma rapida y facil:

| Modelo | Caracteristicas |
|--------|----------------|
| Omnikey 5427CK Gen 2 | Keyboard wedge integrado, ~$65 en eBay |
| Omnikey 5422 | Modelo anterior, funciones limitadas |

El **5427CK** permite configurar "keyboard wedge" para que al hacer tap de la tarjeta, el lector escriba directamente el FASC-N como si fuera texto del teclado. Hex, BCD, full, partial - configurable via interfaz web.

> [!warning] Solo sobre tarjetas propias o autorizadas
> Este flujo facilita capturar FASC-N en masa. Usalo unicamente para inventario/auditoria de tus propias credenciales o dentro de un alcance autorizado; no captures identificadores de credenciales de terceros.

Referencia: [Omnikey 5x27CK Keyboard Wedge User Guide](https://www.hidglobal.com/sites/default/files/documentlibrary/5127-902-e.5-omnikey-5x27ck-keyboard-wedge-user-guide.pdf)

---

## 7. OSDP y Modo Transparente

### 7.1 OSDP para PIV

OSDP (Open Supervised Device Protocol) es el protocolo de comunicacion con lectores que soporta PIV nativamente. Los lectores Signo a traves de OSDP pueden:

1. Consultar el CHUID (y posiblemente FASC-N)
2. Enviar un challenge al lector via vendor command
3. Recibir la respuesta (firma) de la tarjeta

Referencia Python: [osdp-python](https://github.com/ryanhz/osdp-python/blob/master/osdp/_command.py#L314)

### 7.2 Modo Transparente

El modo transparente OSDP permite enviar APDUs crudos directamente a la tarjeta a traves del lector, convirtiendo al lector en un simple transportador de APDUs.

> [!warning] Modo transparente rompe otros credenciales
> Al activar el modo transparente, el lector deja de procesar otros tipos de credenciales. Es necesario alternar entre modo normal (para detectar tarjetas) y modo transparente (para comunicarse con la tarjeta PIV).

### 7.3 Secuencia de Operacion con Transparent Mode

```
1. Lector en modo normal -> detecta tarjeta en campo
2. Cambiar a modo transparente
3. Enviar APDU: Select PIV Application (AID A0000003080000100000)
4. Enviar APDU: General Authenticate (firma de challenge)
5. Procesar respuesta
6. Volver a modo normal
```

Guia de referencia: [OSDP.Net Transparent Mode Guide](https://github.com/Z-bit-Systems-LLC/OSDP.Net/blob/e65f7948c26f51ef9eaf26d5f45ba6f7f5ca5f0e/docs/transparent-mode-guide.md)

### 7.4 Implementaciones OSDP

En comunidad se mantiene codigo OSDP en multiples lenguajes:
- **.NET** (osdp.net, version antigua con transparent mode)
- **Rust**
- **Raspberry Pi** (C/Python)
- **ESP** (embedded)

### 7.5 OSDP 2.3 y PIV



### 7.6 Gist para Modo Transparente

Se ha documentado un gist publico con codigo funcional para modo transparente:
[Transparent Mode Gist](https://gist.github.com/mistial-dev/e789fd8b4032047d6dc3f7b745d7a4d6)

Referencia de comandos YubiKey PIV: [Yubico PIV Commands](https://docs.yubico.com/yesdk/users-manual/application-piv/commands.html)

### 7.7 Lectores con Sidecar de Contacto

El RKCL40 tiene un sidecar que se conecta al puerto del backpack OSDP:

> [!info] Sidecar LCD/Contacto
> - El sidecar se conecta via I2C al SAM del lector
> - Configurable parcialmente via OSDP y parcialmente via SNMP
> - El firmware CHUID esta presente por defecto en lectores pivClass
> - El LCD se puede voltear fisicamente para tener interfaz de contacto tipo dip en vez de insercion
> - El logo y texto del LCD se configuran via valores de configuracion

---

## 8. CHUID y FASC-N

### 8.1 CHUID (Card Holder Unique Identifier)

El CHUID es el objeto principal de identificacion PIV:

- **Free-read**: Se puede leer sin autenticacion, tanto por contacto como contactless
- Contiene: FASC-N, GUID, fecha de expiracion, signature
- Es el primer objeto que consulta un lector PIV

### 8.2 FASC-N (Federal Agency Smart Credential Number)

El FASC-N es el identificador unico de la credencial, contenido dentro del CHUID.

#### Formato FASC-N de 200 bits

El FASC-N se codifica en BCD de 5 bits con paridad y sentinelas:

| Campo | Descripcion |
|-------|-------------|
| Agency Code | Codigo de agencia |
| System Code | Codigo de sistema |
| Credential Number | Numero de credencial |
| CS | Checksum |
| OI | Organizational Identifier |
| POI | Person Identifier |
| D | ... |

Para no-federales, los primeros digitos del FASC-N se establecen a `9999`, dejando menos digitos disponibles.

> [!tip] OpenPhysical OPID
> El proyecto OpenPhysical define un esquema OPID que usa el prefijo `9999` para emisores no-federales: [OPID Index](https://openphysical.github.io/OpenPhysical/OPID/index.html#999991231234567894)
> Se puede empaquetar un CSN dentro del UUID, haciendo que la tarjeta funcione tanto en modo FASC-N completo como UUID.

### 8.3 Parsing de FASC-N

**Metodos para extraer y parsear FASC-N:**

1. **Proxmark3**: `piv scan -st` (contactless) o `piv scan -stw` (contacto)
2. **Omnikey 5427CK**: Keyboard wedge, el lector escribe el FASC-N directamente como texto
3. **OpenSC**: `piv-tool --serial` o herramientas pkcs15
4. **Parseo manual**: Referencia al formato de 200 bits

> [!warning] Alcance de auditoria
> Estos metodos sirven para reconocimiento/auditoria defensiva sobre tarjetas propias o de test. No registres ni acumules FASC-N de credenciales de terceros sin autorizacion.

Se dispone de documentacion del formato en `PIV-FASC-N-200bit-Format.pdf` (adjunto privado de comunidad — sustituir por material propio o autorizado).

Y de un archivo de configuracion Omnikey para extraer campos, `PIV-extracted.cfg` (adjunto privado de comunidad — sustituir por material propio o autorizado).

### 8.4 Codificacion de Fecha PIV

La codificacion de fecha en PIV es hex-encoded BCD con ASCII:

Ejemplo: `1412071705302c5a` = 2018-07-23 05:48:44 UTC

| Hex | Dec | Char | Campo |
|-----|-----|------|-------|
| `14` | 20 | | YY (siglo) |
| `12` | 18 | | YY (ano) |
| `07` | 07 | | MM |
| `17` | 23 | | DD |
| `05` | 05 | | hh |
| `30` | 48 | | mm |
| `2c` | 44 | | ss |
| `5a` | | "Z" | Indicador UTC |

---

## 9. Firmas Digitales y CMS/PKCS7 en PIV

### 9.1 Estructura de Firma CMS

Las firmas PIV usan PKCS7/CMS (Cryptographic Message Syntax). Se pueden leer con OpenSSL:

```bash
echo "<hex_signature>" | xxd -r -p - | openssl cms -in - -noout -cmsout -print -inform DER
```

### 9.2 Signed Attributes en Firmas de Huellas

Los signed attributes en firmas CMS de huellas dactilares incluyen:

1. **Content type** (`2.16.840.1.101.3.6.2`): Valor concatenado CBEFF_HEADER + STD_BIOMETRIC_RECORD
2. **Entry UUID** (`1.3.6.1.1.16.4`)
3. **Signing time**
4. **FASC-N** (`2.16.840.1.101.3.6.6`)
5. **Digest** (message digest)
6. **Signer** (informacion del firmante)

### 9.3 Firma del CHUID

Para firmar el CHUID se usa `id-PIV-CHUIDSecurityObject`, que firma el contenido concatenado del CHUID excluyendo el campo de firma asimetrica.

El firmante debe tener **id-PIV-content-signing** en su Extended Key Usage, y se incluye el FASC-N como signed attribute.

### 9.4 Problema de Firma EC con Longitud Indeterminada

> [!warning] Firma EC no determinista
> Con firmas EC CMS, la longitud de la firma es no determinista. NIST especifica que la firma va sobre el header que **incluye la longitud de la firma**. Con firmas deterministas funciona, pero si no se conoce la longitud de antemano, es problemático.
> **Solucion propuesta por NIST**: Computacion en dos fases:
> 1. Insertar un valor dummy de longitud SB, computar la firma (y descartarla), escribir la longitud real en el campo SB.
> 2. Recomputar la firma con la longitud correcta.
> Para algunos algoritmos puede ser necesario un procedimiento iterativo.

---

## 10. Biometria en PIV

### 10.1 Huellas Dactilares

Las huellas se almacenan como **templates** comprimidos (no imagenes completas) en formato ANSI/ISO.

#### Formato de Minutiae

Cada minutia se codifica en 6 bytes:

| Bits | Campo |
|------|-------|
| 2 bits | Tipo (00=Either, 01=Ridge ending, 10=Ridge bifurcation) |
| 14 bits | XPOS |
| 2 bits | Vacio |
| 14 bits | YPOS |
| 8 bits | Angulo |
| 8 bits | Calidad |

> [!tip] Seleccion de minutiae
> Se ordenan por calidad (que tan buen indicador son), se seleccionan las ~60 mejores, y se codifican.

### 10.2 Imagenes Faciales

#### Formato de Almacenamiento

- **Formato**: JPEG 2000 (preferido) o JPEG
- **Tamano maximo PIV**: ~12KB (con overhead)
- **Tamano maximo TWIC**: ~16KB (14KB con overhead)
- JPEG 2000 es preferido porque permite codificar diferentes partes de la imagen a diferentes ratios de compresion (Region of Interest - ROI)

#### Especificaciones de Calidad

| Parametro | Valor |
|-----------|-------|
| Resolucion estandar NIST | 500 DPI |
| Profundidad de color | 8-bit, 256 grayscale |
| Formato de salida | JPEG 2000 (.jp2) |

### 10.3 Captura de Huellas con Lumidigm M301

El lector **Lumidigm M301** (adquirido por HID) tiene SDK integrado de INNOVATRICS para generar templates ANSI.

Herramienta de captura automatizada: [pyM301](https://github.com/mistial-dev/pyM301)

#### Header ANSI de Template

```
464d5200 # MAGIC
20323000 # VERSION
0213 # TOTAL BYTES
0035 # VENDOR (INNOVATRICS)
0a01 # SUBFORMAT
0 # SENSOR COMPLIANCE
000 # SENSOR ID
0120 # IMAGE WIDTH (288)
0168 # IMAGE HEIGHT (360)
00c5 # DPI Horizontal (197)
00c5 # DPI Vertical (197)
01 # NUMBER OF FINGERPRINTS
00 # RESERVED
```

### 10.4 Herramientas de Biometria

| Herramienta | Descripcion | Enlace |
|-------------|-------------|--------|
| NFIQ2 | NIST Fingerprint Image Quality | [GitHub](https://github.com/usnistgov/NFIQ2/tree/master) |
| SourceAFIS | Algoritmos de matching con visualizacion | [Web](https://sourceafis.machinezoo.com/transparency/) |
| MachineZoo ANSI 378-2004 | Parser de templates de huellas | [Web](https://templates.machinezoo.com/ansi378-2004) |
| pyM301 | Captura automatizada Lumidigm M301 | [GitHub](https://github.com/mistial-dev/pyM301) |

### 10.5 Evaluacion FAR/FRR

> [!info] Evaluacion de fingerprint matchers
> En discusiones de comunidad se ha observado que la parte mas costosa y dolorosa del desarrollo de un fingerprint matcher es evaluar el FAR (False Accept Rate) y el FRR (False Reject Rate), ya que son las metricas que finalmente importan para certificacion.

En comunidad se ha reportado trabajo en curso para liberar (open-source) un fingerprint matcher orientado a sistemas embebidos. **Estado:** observado en comunidad.

---

## 11. FaceOFFx - Codificacion de Imagenes Faciales

**FaceOFFx** es una herramienta open source (repositorio publico de comunidad) para procesar y codificar imagenes faciales compatibles con PIV/TWIC/ePassports.

**Repositorio**: [FaceOFFx](https://github.com/mistial-dev/faceoffx)

### 11.1 Pipeline de Procesamiento

1. Deteccion facial con modelo AI (68-point structure identification)
2. Rotacion, escalado, y cropping (RSC) para alineacion
3. Analisis de calidad facial (confianza)
4. Codificacion JPEG 2000 con Region of Interest (ROI)
5. Verificacion de conformidad con estandares PIV/TWIC

### 11.2 Resultados de Benchmark

```
Processing Results
+-------------------+--------------+
| Property | Value |
+-------------------+--------------+
| Output Dimensions | 420x560 |
| File Size | 20,665 bytes |
| Face Confidence | 1.00 |
| Processing Time | 1321ms |
| Compression Rate | 0.70 bpp |
+-------------------+--------------+
```

> [!tip] Optimizacion
> Usar ECC en vez de RSA en los certificados libera aproximadamente 1.75 KB de espacio, que puede destinarse a la imagen facial.

### 11.3 Version Futura

- Soporte para fotos de ePassport (export JPEG)
- Primer pais soportado: Canada (50x70mm)
- Capacidad de imprimir en 4x6 con lineas de corte

---

## 12. Secure Messaging y VCI

### 12.1 Que es VCI

**VCI** (Virtual Contact Interface) es un mecanismo que permite realizar operaciones que normalmente requieren contacto fisico (como leer huellas dactilares o verificar PIN) a traves de la interfaz contactless, usando Secure Messaging.

### 12.2 Estado de VCI en Tarjetas Reales

> [!warning] VCI no universalmente habilitado
> Aproximadamente solo el 10% de las tarjetas en produccion tienen VCI en estado usable. Incluso menos personas recuerdan su pairing PIN pre-compartido (que frecuentemente difiere de los otros PINs).

### 12.3 SM/VCI Vectors

Se han compilado los vectores de prueba VCI/SM en un archivo `sm_vci_vectors.zip` (adjunto privado de comunidad — sustituir por material propio o autorizado).

Estos vectores provienen de las tarjetas del NIST Special Database y muestran como hablar PIV con VCI y Secure Messaging por interfaz contactless.

### 12.4 Pairing Code

- El pairing code se puede leer por contacto usando el application/global PIN
- TWIC tiene un pairing code configurado, pero **no tiene VCI habilitado** (posiblemente requiera pago adicional)
- Se puede imprimir el pairing code en la tarjeta
- Es tecnicamente posible hacer VCI sin pairing code, pero es **REALMENTE MALA IDEA**

### 12.5 Objetos Protegidos (no legibles sin VCI)

Ciertos objetos PIV son intencionalmente no legibles contactless sin VCI:
- Huellas dactilares
- Otros datos biometricos sensibles

> [!info] Middleware PIV y SM
> En comunidad existe interes en portar Secure Messaging al cliente Proxmark3. Actualmente hay implementaciones de middleware en .NET que ya lo soportan. **Estado:** observado en comunidad.

### 12.6 SM-AUTH

Para las tarjetas mas nuevas, SM-AUTH (Secure Messaging Authentication) es un camino prometedor que permite autenticacion segura sin contacto.

---

## 13. Rendimiento Criptografico - Benchmarking

### 13.1 Tarjetas TWIC (Nuevo Silicio, Contacto)

#### RSA 2048

| Key | Alg | Chain | Challenge | First Response | Full Response |
|-----|-----|-------|-----------|----------------|---------------|
| PIV Auth | Rsa2048 | OK | OK | 23.61 ms | 294.53 ms |
| Card Auth | Rsa2048 | OK | OK | 31.55 ms | 307.95 ms |

#### ECC P256 (mismo silicio)

| Key | Alg | Chain | Challenge | First Response | Full Response |
|-----|-----|-------|-----------|----------------|---------------|
| PIV Auth | EccP256 | OK | OK | 106.39 ms | 107.27 ms |
| Digital Sig | EccP256 | OK | OK | 70.06 ms | 70.07 ms |
| Key Mgmt | EccP256 | OK | OK | 124.92 ms | 124.96 ms |
| Card Auth | EccP256 | OK | OK | 103.92 ms | 103.96 ms |

> [!tip] ECC vs RSA
> ECC pasa mas tiempo en calculo, menos en transmision. RSA tarda mas en respuesta completa pero menos en primer byte. ECC es mas consistente (first response ≈ full response).

### 13.2 ID-ONE PIV 2.4 (Idemia, RSA)

| Key | Alg | Chain | Challenge | First Response | Full Response |
|-----|-----|-------|-----------|----------------|---------------|
| PIV Auth | Rsa2048 | OK | OK | 21.61 ms | 315.85 ms |
| Digital Sig | Rsa2048 | OK | OK | 22.65 ms | 189.04 ms |
| Key Mgmt | Rsa2048 | OK | OK | 22.60 ms | 317.81 ms |
| Card Auth | Rsa2048 | OK | OK | 20.82 ms | 310.58 ms |

### 13.3 PM3 + SM/VCI (Contactless, RSA)

| Key | Alg | Mode | Chain | Challenge | First Response | Full Response |
|-----|-----|------|-------|-----------|----------------|---------------|
| PIV Auth | Rsa2048 | VCI | OK | OK | 113.25 ms | 486.31 ms |
| Digital Sig | Rsa2048 | VCI | OK | OK | 113.82 ms | 494.05 ms |
| Key Mgmt | Rsa2048 | VCI | OK | OK | 114.22 ms | 486.14 ms |
| Card Auth | Rsa2048 | Direct | OK | OK | 51.13 ms | 376.50 ms |

### 13.4 PM3 + SM/VCI (Contactless, ECC)

| Key | Alg | Mode | Chain | Challenge | First Response | Full Response |
|-----|-----|------|-------|-----------|----------------|---------------|
| PIV Auth | EccP256 | VCI | OK | OK | 142.12 ms | 142.13 ms |
| Digital Sig | EccP256 | VCI | OK | OK | 142.25 ms | 142.26 ms |
| Key Mgmt | EccP256 | VCI | OK | OK | 129.79 ms | 129.82 ms |
| Card Auth | EccP256 | Direct | OK | OK | 122.71 ms | 122.75 ms |

### 13.5 Comparativa de Rendimiento

> [!info] Resumen
> - **P71**: Firma en ~210ms. Demo PKI auth completo en <300ms
> - **Auth via Card Verifiable ECC certificate**: Mas rapido aun (estandar tiene via optimizada)
> - **SM/VCI overhead**: ~60-100ms adicional sobre contacto directo
> - **Contactless**: Generalmente mas lento que contacto

---

## 14. Obtencion de Tarjetas PIV para Testing

### 14.1 Opciones Disponibles

| Opcion | Costo | Requisitos | Dificultad |
|--------|-------|------------|------------|
| YubiKey | ~$40-60 | Ninguno | Baja - configurar en modo PIV |
| JavaCard + PivApplet | ~$5-20 | Ninguno | Media - cargar applet |
| NIST Special Database 33 | ~$800 | Ninguno | Baja - tarjetas pre-programadas |
| TWIC | ~$125 | Ciudadano/LPR/visado valido USA | Media - tramite TSA |
| OpenPhysical card | Variable | Disponibilidad | Variable |
| CAC | N/A | Solo personal militar/DoD | N/A |
| GSA ICAM Test Cards | Variable | Contacto con GSA | Alta |

### 14.2 YubiKey

- La opcion mas accesible globalmente
- Soporta PIV completo
- Algunas desviaciones menores del estandar

### 14.3 JavaCard con PivApplet

En comunidad se ha documentado el siguiente proceso:

```
Step 0: Escribir claves
Step 0.2: Fuse
Step 1: Obtener PivApplet de https://github.com/arekinath/PivApplet y cargarlo
Step 2: Crear certificado (no sera confiado por apps, pero funciona)
Step 3: Cambiar PIN de 123456 a valor seguro
Step 4: Usar con Office para firmar documentos
```

### 14.4 NIST Special Database 33

[NIST SD 33](https://www.nist.gov/srd/nist-special-database-33) - Tarjetas de test PIV completas pero a $800.

### 14.5 TWIC

- Disponible para: Ciudadanos US, LPR, naturalizados, no-inmigrantes, asilados, refugiados en status legal
- Usa silicio Idemia ID-ONE PIV 2.4.2 (Cosmo V8.2)
- Existe TWIC NextGen con mejor rendimiento

### 14.6 GSA ICAM Card Builder

Scripts oficiales para construir tarjetas de test:
[GSA ICAM Card Builder](https://github.com/GSA/gsa-icam-card-builder/tree/master/cards/ICAM_Card_Objects)

---

## 15. Emision de Tarjetas PIV - Golden PIV y OpenFIPS201

### 15.1 Golden PIV (tarjeta de TEST/desarrollo)

La "Golden PIV" es una tarjeta de **TEST/desarrollo** que se estructura sobre JavaCards para estudiar como se organiza y provisiona internamente una credencial PIV. Tiene valor educativo (entender los contenedores, slots y objetos del estandar), pero **no es una credencial federal valida**.

> [!danger] Esto NO es una credencial confiada
> Igual que en 14.3, una tarjeta de este tipo usa **certificados autofirmados**: **no sera confiada por ninguna PACS, app ni sistema de control de acceso real**, porque su cadena no encadena con ninguna CA federal. Solo sirve como banco de pruebas de desarrollo/interoperabilidad. Forjar o suplantar una credencial de identidad federal es un delito serio; el material aqui es exclusivamente para analizar el estandar sobre tarjetas propias.

| Archivo | Descripcion |
|---------|-------------|
| `configure_card.txt` | Script de configuracion de una tarjeta de test (adjunto privado de comunidad — sustituir por material propio o autorizado) |
| `golden_piv_card_setup.txt` | Script GPShell para estructurar una PIV de prueba (adjunto privado de comunidad — sustituir por material propio o autorizado) |

> [!info] Requisitos (entorno de test)
> - JavaCard moderna (ej: J2A040)
> - GPShell para cargar applets
> - Los scripts estructuran objetos de prueba: EC keys de test, fotos y plantillas de huellas (con marca "no se pudieron capturar"). Al ser autofirmados, ningun verificador real los aceptara.

### 15.2 OpenFIPS201

[OpenFIPS201](https://github.com/arekinath/PivApplet) es un applet JavaCard open source que implementa el estandar PIV.

En comunidad se han documentado scripts para cargar las ICAM Test Cards del gobierno en OpenFIPS201.

### 15.3 OpenPhysical

[OpenPhysical](https://openphysical.github.io/OpenPhysical/OPID/index.html) define tarjetas PIV open source y emision out-of-the-box.

> [!warning] Tarjetas OpenPhysical pueden venir sin provisionar
> En un caso practico se reporto una tarjeta OpenPhysical con ATR `3b 85 80 01 80 73 c8 21 10 0e` que estaba **sin programar** (sin applet PIV). Se necesita provisionar antes de usar.

### 15.4 Imagenes de Tarjeta Auto-generadas



- Colores y patrones basados en el OPID (CSN)
- Permite badges de visitante unicos e identificables sin capturar rostros
- Compatible con tarjetas PIV reales compradas en retail

---

## 16. CRL, OCSP y Gestion de Certificados

### 16.1 CRL vs OCSP en PACS

> [!tip] Recomendacion practica
> Para emisores pequenos (~100 tarjetas), CRL es suficiente. Para emisores grandes, OCSP puede ser necesario, pero una CRL en un bucket S3 es una alternativa viable y economica. **Estado:** observado en comunidad.

### 16.2 Regla de las 18 Horas

En caso de fallover de verificacion, las credenciales se rechazan despues de 18 horas sin poder verificar el estado.

### 16.3 Certificados Retirados

PIV tiene un mecanismo para certificados retirados (retired certificates):
- Las claves antiguas de cifrado pueden moverse a slots reservados
- El middleware/OS puede encontrarlas a traves de esos certificados
- Principales uso: descifrar emails antiguos

URL para certificados off-card:

```
http://<DNS name>/<ASCII-HEX encoded SHA-256 hash of OffCardKeyHistoryFile>
```

Ejemplo: `http://smime2.nist.gov/8B0F34EA6AFC8322CE557CCEF49A8327CDAC58D67405CEFDE0A05E01895BFF46`

### 16.4 Mass Revocation Events

| Evento | Enlace |
|--------|--------|
| DigiCert mass revocation | [BleepingComputer](https://www.bleepingcomputer.com/news/security/digicert-mass-revoking-tls-certificates-due-to-domain-validation-bug/) |
| Apple/Google/GoDaddy mass revocation | [SSLStore](https://www.thesslstore.com/blog/mass-revocation-millions-of-certificates-revoked-by-apple-google-godaddy/) |
| GlobalSign mass revocation | [Trustico](https://shop.trustico.ca/blogs/stories/globalsign-mass-https-revocation) |

---

## 17. TWIC NextGen

### 17.1 Especificaciones

- **Silicio**: ID-ONE PIV 2.4.2 (Idemia), posiblemente Cosmo V8.2
- **Especificacion**: [TWIC NextGen Card Spec](https://www.tsa.gov/sites/default/files/twic-nexgen-legacy-part-2-card-specification-v2.pdf)
- Mucho mas rapido que las tarjetas TWIC anteriores
- Construido para soportar activacion PIV-I en el futuro

### 17.2 TWIC y PIV-I

La especificacion TWIC NextGen incluye planes para una quinta parte que permitiria activar credenciales TWIC como PIV-I (PIV Interoperable):

> "This proposed fifth part will be dedicated to a new possibility made available to NEXGEN TWIC cards allowing TWIC credentials to be activated as a Personal Identity Verification Interoperable (PIV-I) compatible card."

### 17.3 Contenido de una Tarjeta TWIC

En comunidad se ha documentado el contenido de una credencial TWIC en el archivo `twic.txt` (adjunto privado de comunidad — sustituir por material propio o autorizado).

### 17.4 VCI en TWIC

> [!warning] TWIC tiene SM Pairing Code pero no VCI
> TWIC NextGen pobla un SM Pairing Code pero no soporta VCI. Se sospecha que habilitar VCI requiere un pago adicional.

---

## 18. PQC y el Futuro de PIV

### 18.1 Problema de Transmision

En discusiones de comunidad se ha planteado el reto de la PQC (Post-Quantum Cryptography) aplicada a PIV:

> [!warning] Dilithium3 y PIV
> Una firma Dilithium3 toma mas de 3KB, mucho mas que ECC o RSA. A velocidades ISO 14443 estandar, esto hace imposible una transaccion completa en menos de ~0.5 segundos solo por la transmision de datos.

### 18.2 Velocidades de Transmision

| Protocolo | Velocidad tipica |
|-----------|-----------------|
| ISO 14443 (estandar) | 106 kbps |
| ISO 14443 (alto) | 424 kbps |
| ISO 14443 (maximo) | 848 kbps |
| ISO 15693 | 26.48 kbps |

> [!info] Nota
> No todos los lectores y tarjetas soportan 848 kbps. Los telefonos si, pero lectores como el ACR1252 solo llegan a 424 kbps. Los modelos ACR mas recientes (2025+) soportan 848 kbps.

### 18.3 Perspectiva

- **Hipotesis tecnica planteada en comunidad**: con una seleccion cuidadosa de cifrado y tamano de clave, deberia ser posible alcanzar transacciones PQC tipo PIV en ~500-700 ms hacia 2026. **Estado:** hipotesis tecnica.
- **Observacion de comunidad**: en el estado actual habria que concatenar firmas ECC (o RSA) y PQC, lo que hace practicamente imposible mantenerse por debajo de 1 segundo para la transaccion completa. **Estado:** observado en comunidad.
- La aceleracion hardware PQC esta en desarrollo por parte de fabricantes de chips.

### 18.4 NIST SP 800-56

NIST esta actualizando los estandares criptograficos SP 800-56: [NIST Update](https://industrialcyber.co/nist/nist-moves-to-update-and-revise-sp-800-56-cryptography-standards-after-public-review/)

---

## 19. Herramientas y Proyectos Open Source

### 19.1 Herramientas de Proxmark3

| Herramienta | Desarrollador | Descripcion |
|-------------|---------------|-------------|
| Comandos PIV PM3 | Contribuidor de comunidad | `piv select`, `piv scan`, `piv getdata`, `piv authsign` |

### 19.2 Herramientas 

| Herramienta | Descripcion | Enlace |
|-------------|-------------|--------|
| CipherNaut | Herramienta PIV para gestion de claves/cifrado | [GitHub](https://github.com/mistial-dev/CipherNaut/) |
| FaceOFFx | Procesamiento y codificacion de imagenes faciales PIV/TWIC/ePassport | [GitHub](https://github.com/mistial-dev/faceoffx) |
| pyM301 | Captura automatizada de huellas Lumidigm M301 | [GitHub](https://github.com/mistial-dev/pyM301) |
| NistPivTestDataSoftware | Generador de datos de test PIV (resucitado de NIST) | [GitHub](https://github.com/OpenPhysical/NistPivTestDataSoftware) |
| PIV Middleware .NET | Middleware PIV implementando SP 800-85A-4 | En desarrollo |
| .NET PIV Card Emulation | Emulacion de tarjeta PIV para Android HCE | En desarrollo |

### 19.3 Herramientas Externas

| Herramienta | Descripcion | Enlace |
|-------------|-------------|--------|
| PivApplet | Applet JavaCard PIV open source | [GitHub](https://github.com/arekinath/PivApplet) |
| OpenSC | Framework de smartcard open source con soporte PIV | [Debian manpages](https://manpages.debian.org/testing/opensc/piv-tool.1.en.html) |
| piv-go | Libreria Go para PIV | [GitHub](https://github.com/go-piv/piv-go) |
| yubico-piv-tool | Herramienta oficial Yubico para PIV | [GitHub](https://github.com/Yubico/yubico-piv-tool/) |
| GSA ICAM Card Builder | Scripts de construccion de tarjetas test | [GitHub](https://github.com/GSA/gsa-icam-card-builder/tree/master/cards/ICAM_Card_Objects) |
| GPG Automation | Scripts de automatizacion GPG | [GitHub](https://github.com/woodenphone/gpg-automation) |
| OSDP.Net | Libreria .NET para OSDP | [GitHub](https://github.com/Z-bit-Systems-LLC/OSDP.Net) |
| osdp-python | Libreria Python para OSDP | [GitHub](https://github.com/ryanhz/osdp-python) |
| OpenPhysical OPID | Especificacion abierta de PIV | [Web](https://openphysical.github.io/OpenPhysical/OPID/index.html) |
| SourceAFIS | Algoritmos fingerprint con visualizacion | [Web](https://sourceafis.machinezoo.com/transparency/) |
| MachineZoo Templates | Parser de templates biometricos | [Web](https://templates.machinezoo.com/) |
| HID Biometric Manager | SDK biometrico de HID | [HID Developer](https://sdk.hidglobal.com/developer-center/hid-biometric-manager-developer-center) |
| NFIQ2 | NIST Fingerprint Image Quality | [GitHub](https://github.com/usnistgov/NFIQ2/tree/master) |

### 19.4 Documentos Compartidos

| Documento | Origen | Enlace |
|-----------|--------|--------|
| PIV Fingerprint Writeup | Documentacion de comunidad | Adjunto privado de comunidad — sustituir por material propio o autorizado |
| Card Inspection PDF | Documentacion de comunidad | Adjunto privado de comunidad — sustituir por material propio o autorizado |
| PIV Standards Quick Reference | Documentacion de comunidad | Adjunto privado de comunidad — sustituir por material propio o autorizado |
| PIV Access Control Ultimate Guide | Documentacion de comunidad | Adjunto privado de comunidad — sustituir por material propio o autorizado |
| FASC-N Format | Documentacion de comunidad | Adjunto privado de comunidad — sustituir por material propio o autorizado |
| Omnikey PIV CFG | Documentacion de comunidad | Adjunto privado de comunidad — sustituir por material propio o autorizado |
| SM/VCI Vectors | Documentacion de comunidad | Adjunto privado de comunidad — sustituir por material propio o autorizado |
| TWIC Card Contents | Documentacion de comunidad | Adjunto privado de comunidad — sustituir por material propio o autorizado |
| TWIC NextGen Spec Part 1 | TSA | [PDF](https://www.tsa.gov/sites/default/files/twic-nexgen-leqgacy-part-1-introduction-v1.pdf) |
| TWIC NextGen Spec Part 2 | TSA | [PDF](https://www.tsa.gov/sites/default/files/twic-nexgen-_-legacy-part-2-card-specification-v5.pdf) |
| PIVClass FIPS 201 Output | HID | [PDF](https://www.hidglobal.com/sites/default/files/documentlibrary/6090-905_f.1_-_pivclass_fips-201_reader_operation_and_output_selections.pdf) |
| ICAO Doc 9303 Part 9 | ICAO | [PDF](https://www.icao.int/sites/default/files/publications/DocSeries/9303_p9_cons_en.pdf) |

---

## 20. Troubleshooting

### 20.1 Problemas y Soluciones

| Problema                                               | Solucion                                                                                                                             |
| ------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------ |
| APDUs encadenados > 255 bytes fallan en PM3            | Se implemento un loop para solicitar datos adicionales cuando la tarjeta responde con `61 XX`                                         |
| Contact interface no funciona correctamente            | Bug en el firmware del modulo smartcard reader (closed-source). Se resolvio parcialmente con fix en el lado cliente PM3              |
| AID select falla con `6a82` (tarjeta OpenPhysical)     | Tarjeta sin provisionar (ATR `3b 85 80 01 80 73 c8 21 10 0e`). Necesita cargar applet PIV primero                                    |
| `piv scan` no parsea FASC-N                            | Asegurar usar `-t` para TLV parsing: `piv scan -st`                                                                                  |
| TLV tag `02` con significado incorrecto                | Los tags TLV son contextuales. Tag `02` en PIV es "Employee Affiliation", pero si el DO es desconocido no sobrescribe el significado |
| Cipher suite `07` (RSA 1024) inesperada                | "Seems like an old card". Codigo PM3 lo soporta pero era inesperado                                                                  |
| String con `\n` cuando Issuer ID es `0x00`             | Bug en parsing de strings en PM3                                                                                                     |
| Tarjeta responde sin "more data" error + 1 byte length | Mas problematico, requiere manejo diferente en codigo                                                                                |
| JPEG 2000 facial image: "other face rejection"         | Necesario agregar rechazo de caras espurias en el pipeline de deteccion                                                              |
| Calidad de huella baja (~50/100) con Lumidigm M301     | Necesario ajuste de AGC (Automatic Gain Control)                                                                                     |
| DPI incorrecto en header ANSI de template (197 vs 500) | Bug del SDK INNOVATRICS en el sensor. Corregido en pyM301 con post-procesamiento                                                     |
| EC CMS signature length non-deterministic              | Usar computacion en dos fases: firma dummy para obtener longitud, luego firma final                                                  |
| OSX filtra comandos USB para ACR1222L                  | Usar libusb directamente para controlar LCD/buzzer/LEDs                                                                              |
| GSA FICAM test cards con quality value de `-2`         | "The actual standard requires 0, PIV requires 0-100, so they chose -2"                                                               |

### 20.2 Errores Comunes al Trabajar con PIV

> [!warning] Errores frecuentes
> **Error**: Asumir que se puede clonar una tarjeta PIV como una tarjeta normal
> **Realidad**: No se pueden clonar. Las claves privadas nunca salen de la tarjeta. Solo se puede leer CHUID y certificados publicos.
> **Error**: Asumir que ESPKey funciona con lectores PIV
> **Realidad**: Solo si el lector esta configurado en Wiegand. La mayoria de implementaciones PIV serias usan OSDP.
> **Error**: Asumir que el lector pivClass sin PAM es seguro
> **Realidad**: Sin PAM, el lector no valida la tarjeta. Es tan seguro como Prox.

### 20.3 CipherNaut - Cifrado con YubiKey

**CipherNaut** ([GitHub](https://github.com/mistial-dev/CipherNaut/)) permite cifrar secretos usando una YubiKey como credencial de acceso.

Flujo con clave ECC en slot Key Management:
1. Se crea una clave efimera
2. Se realiza ECDH (Private A, Public B) = ECDH (Private B, Public A)
3. Se extrae entropia via SHA256 (HMAC/digest)
4. La clave resultante se usa para wrapping de secretos
5. Cualquier app .NET puede almacenar secretos de forma segura

---

## 21. Referencias y Links Recopilados

### 21.1 Estandares y Normativas

- [NIST PIV Standards Portal](https://csrc.nist.gov/projects/piv/piv-standards-and-supporting-documentation)
- [NIST SP 800-73-5](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-73pt3-5.pdf)
- NIST SP 800-78-4 (descargar de csrc.nist.gov)
- NIST FIPS 140-3 (descargar de csrc.nist.gov)
- [NIST IR 7676](https://csrc.nist.gov/pubs/ir/7676/final)
- [FIPS 140-3 Security Policy ID-One PIV](https://csrc.nist.gov/CSRC/media/projects/cryptographic-module-validation-program/documents/security-policies/140sp3863.pdf)
- [ICAO Doc 9303 Part 9](https://www.icao.int/sites/default/files/publications/DocSeries/9303_p9_cons_en.pdf)

### 21.2 Lectores y Hardware

- [Omnikey 5x27CK Keyboard Wedge Guide](https://www.hidglobal.com/sites/default/files/documentlibrary/5127-902-e.5-omnikey-5x27ck-keyboard-wedge-user-guide.pdf)
- [PIVClass FIPS 201 Reader Operation](https://www.hidglobal.com/sites/default/files/documentlibrary/6090-905_f.1_-_pivclass_fips-201_reader_operation_and_output_selections.pdf)
- [Lumidigm Mercury Series](https://files.d-tools.com/Visualizations/Approved/Lumidigm/Documents/Lumidigm_MERCURY%20SERIES%20DESKTOP_Brochure1.pdf)
- [HID Biometric Manager](https://sdk.hidglobal.com/developer-center/hid-biometric-manager-developer-center)

### 21.3 Seguridad y Vulnerabilidades

- [Krebs on Security: Smart ID Card Reader Malware](https://krebsonsecurity.com/2022/05/when-your-smart-id-card-reader-comes-with-malware/)
- [PIVKey Security Model](https://pivkey.zendesk.com/hc/en-us/articles/203862555-Security-Model)
- [DigiCert Mass Revocation](https://www.bleepingcomputer.com/news/security/digicert-mass-revoking-tls-certificates-due-to-domain-validation-bug/)
- [GSA PIV Conformance Issues](https://github.com/GSA/piv-conformance/issues/293)
- [NIST SP 800-56 Update](https://industrialcyber.co/nist/nist-moves-to-update-and-revise-sp-800-56-cryptography-standards-after-public-review/)

### 21.4 Middleware y SDK

- [Yubico PIV Introduction](https://developers.yubico.com/yubico-piv-tool/YubiKey_PIV_introduction.html)
- [Yubico PIV Commands](https://docs.yubico.com/yesdk/users-manual/application-piv/commands.html)
- [Yubico Key History](https://docs.yubico.com/yesdk/yubikey-api/Yubico.YubiKey.Piv.Objects.KeyHistory.html)
- [OpenSC piv-tool manpage](https://manpages.debian.org/testing/opensc/piv-tool.1.en.html)
- [OpenSC pkcs15-tool manpage](https://manpages.debian.org/testing/opensc/pkcs15-tool.1.en.html)

### 21.5 Emision y Testing

- [GSA ICAM Card Builder - Golden PIV](https://github.com/GSA/gsa-icam-card-builder/tree/master/cards/ICAM_Card_Objects/01_Golden_PIV)
- [NIST Special Database 33](https://www.nist.gov/srd/nist-special-database-33)
- [OpenPhysical OPID](https://openphysical.github.io/OpenPhysical/OPID/index.html)
- [IDManagement.gov PIV-I](https://www.idmanagement.gov/university/pivi/)
- [ANSI-NIST Face Comparison](https://www.nist.gov/system/files/documents/2021/02/25/ansi-nist_archived_2007_griffin-face-comp.pdf)

### 21.6 TWIC

- [TSA TWIC](https://www.tsa.gov/twic)
- [TWIC NextGen Part 1](https://www.tsa.gov/sites/default/files/twic-nexgen-leqgacy-part-1-introduction-v1.pdf)
- [TWIC NextGen Part 2](https://www.tsa.gov/sites/default/files/twic-nexgen-_-legacy-part-2-card-specification-v5.pdf)

---

## Crosslinks a Temas Relacionados

- [[Proxmark3]] - Herramienta principal para interactuar con tarjetas PIV
- [[ISO 14443]] - Estandar de comunicacion contactless usado por PIV
- [[ISO 7816]] - Estandar de comunicacion por contacto usado por PIV
- [[OSDP]] - Protocolo de comunicacion con lectores
- [[YubiKey]] - Dispositivo PIV accesible
- [[JavaCard]] - Plataforma para applets PIV
- [[eMRTD]] - Pasaportes electronicos (tecnologia similar)
- [[PKI]] - Infraestructura de claves publicas en PIV
- [[HID iClass]] - Lectores compatibles con PIV
- [[Wiegand]] - Protocolo legacy en lectores PIV
- [[Mifare DESFire]] - Tecnologia de tarjeta compatible con PIV
- [[NFC]] - Comunicacion contactless

---

> [!note] Reflexion de comunidad
> "once you build it, they will come" — una vez construida la herramienta, los casos de uso aparecen.

> [!note] Observacion de comunidad sobre el enfoque del modulo PIV
> Se ha planteado que los comandos basicos solo permiten la interaccion "normal" con la tarjeta; lo realmente interesante desde el punto de vista de investigacion es implementar comandos orientados a **analizar la robustez y verificar la correccion de las implementaciones** (conformidad con el estandar, manejo de errores, calidad de las verificaciones criptograficas) sobre tarjetas propias o de test.


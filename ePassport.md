---
title: ePassport - Electronic Machine Readable Travel Documents (eMRTD)
aliases:
 - ePassport
 - e-Passport
 - Electronic Passport
 - eMRTD
 - Biometric Passport
 - MRZ
 - BAC
 - PACE
 - ICAO 9303
tags:
 - epassport
 - e-passport
 - MRZ
 - ICAO
 - Proxmark3
date: 2026-06-08
---

# ePassport - Electronic Machine Readable Travel Documents (eMRTD)

> [!warning] Uso responsable
> Esta nota documenta investigación de seguridad, análisis técnico y modelos de amenaza sobre sistemas RFID/NFC/PACS. Úsala solo en laboratorio, hardware propio o entornos con autorización explícita. No debe aplicarse sobre sistemas ajenos, activos o en producción.

---

## Tabla de Contenidos

- [[#1. Introduccion y Contexto Historico]]
- [[#2. Estandares y Normativa]]
- [[#3. Estructura de Datos del eMRTD (EF_)]]
- [[#4. Comandos Proxmark3 para eMRTD]]
- [[#5. Protocolo BAC - Basic Access Control]]
- [[#6. Protocolo PACE - Password Authenticated Connection Establishment]]
- [[#7. Autenticacion Pasiva y EF_SOD]]
- [[#8. Formatos de Imagen (JPEG / JPEG2000)]]
- [[#9. Estructura MRZ y Calculo de Check Digits]]
- [[#10. Pasaportes Probados - Compatibilidad por Pais]]
- [[#11. Seguridad del eMRTD]]
- [[#12. Clonacion y Simulacion de eMRTD]]
- [[#13. Certificados y PKI (CSCA, DS, CRL)]]
- [[#14. Protecciones Anti-Bruteforce]]
- [[#15. US Passport Card y WHTI (UHF)]]
- [[#16. Herramientas Externas]]
- [[#17. Proyecto passauf (fork de ave)]]
- [[#18. ePassport y eID en la Union Europea]]
- [[#19. Troubleshooting]]
- [[#20. Quirks y Anomalias Encontradas]]
- [[#21. Timeline de Desarrollo en Proxmark3]]
- [[#22. Referencias y Recursos]]

---

## 1. Introduccion y Contexto Historico

Los ePassports (pasaportes electronicos) son documentos de viaje que incorporan un chip contactless (RFID) que almacena datos biometricos del titular. El estandar es definido por **ICAO Doc 9303** y la implementacion en Proxmark3 fue desarrollada principalmente por **ave** a partir de diciembre de 2020.

El primer repositorio de referencia mencionado fue [NFCPassportReader](https://github.com/AndyQ/NFCPassportReader), y a partir de ahi ave comenzo a implementar el soporte en C dentro del \x00FW\x00.

> [!tip] Progreso rapido
> Entre el primer read exitoso (11 dic 2020) y el primer PR de `hf emrtd dump` pasaron solo 16 dias. En 24 dias desde la primera lectura ya se habia logrado paridad de features completa.

**Hitos clave:**
- **2020-12-06**: ave logra file selection y lectura en C
- **2020-12-11**: External authentication (BAC) funciona (`90 00`)
- **2020-12-12**: Demo en llamada comunitaria - dumps legibles con mrpkey
- **2020-12-13**: Lectura dinamica de file list desde EF_COM
- **2020-12-17**: Primer PR mergeado (`hf emrtd dump`) - PR #1112
- **2020-12-29**: Verificacion de hashes via EF_SOD
- **2021-01-29**: Dump de imagen (foto) funcional
- **2021-02-20**: Inicio del trabajo en PACE
- **2025-02-14**: ave continua el trabajo como proyecto separado: [passauf](https://github.com/aveao/passauf)
- **2025-04-05**: Soporte PCSC anadido a passauf

---

## 2. Estandares y Normativa

| Estandar | Descripcion |
|----------|-------------|
| **ICAO Doc 9303** | Estandar principal para Machine Readable Travel Documents. Define la estructura de datos, protocolos de comunicacion y mecanismos de seguridad. |
| **ICAO 9303 Part 11** | Define el protocolo **PACE** (Password Authenticated Connection Establishment). |
| **ICAO 9303 Part 13** | Documento sobre eVisas (retirado accidentalmente por ICAO, pero disponible como backup). |
| **ISO 9797-1 Algoritmo 3** | Padded DES hashing, usado internamente en BAC. |
| **ISO 14443 A/B** | Estandares de comunicacion contactless usados por los eMRTDs. |
| **BSI TR-03110** | Technical Guideline alemana que define mecanismos de seguridad para eID, incluyendo BAC y PACE. |
| **BSI TR-03110-1** | Mandato de que CAN (Card Access Number) no puede ser bloqueado tras bruteforce. |
| **Regulation (EU) 2019/1157** | Regulacion europea para nuevas tarjetas de identidad con chip biometrico. |
| **CBEFF** | Common Biometric Exchange Formats Framework (ISO 19785). |

> [!info] ICAO PKD
> El **ICAO Public Key Directory** (PKD) provee certificados publicos de los paises participantes: [download.pkd.icao.int](https://download.pkd.icao.int/)
> Lista de participantes: [ICAO PKD Participants](https://www.icao.int/Security/FAL/PKD/Pages/ICAO-PKDParticipants.aspx)

> [!info] Octava edicion ICAO 9303 (2021)
> ICAO publico accidentalmente la Parte 13 (eVisas) y luego la retiro. Ave conservo un backup. Se esperaba una actualizacion en 2021 que podria afectar aspectos RFID.

---

## 3. Estructura de Datos del eMRTD (EF_)

Los datos del eMRTD se organizan en archivos elementales (EF - Elementary Files):

| Archivo EF | Tag | Descripcion | Requiere Auth |
|-----------|-----|-------------|:------------:|
| **EF_COM** | 011E | Tabla de contenidos - lista de EF_DG presentes y version LDS | Si |
| **EF_DG1** | 0101 | Datos MRZ (Machine Readable Zone) grabados en el chip | Si |
| **EF_DG2** | 0102 | Imagen facial codificada (JPEG o JPEG2000) | Si |
| **EF_DG3** | 0103 | Huellas dactilares codificadas (requiere EAC) | Si (EAC) |
| **EF_DG5** | 0105 | Imagen facial adicional (en algunas implementaciones) | Si |
| **EF_DG11** | 010B | Datos adicionales: nombre legal, numero ID, fecha nacimiento, lugar nacimiento, direccion | Si |
| **EF_DG12** | 010C | Datos adicionales del documento (fecha emision, autoridad, etc.) | Si |
| **EF_DG13** | 010D | Datos opcionales del pasaporte | Si |
| **EF_DG14** | 010E | Security Options - EAC Chip Authentication Public Key Info (curvas EC: secp384r1, secp256r1) | Si |
| **EF_DG15** | 010F | Active Authentication Public Key Info | Si |
| **EF_SOD** | 010D | Document Security Object - hashes firmados de los archivos EF_DG | Si |
| **EF_CardAccess** | 011C | Informacion sobre PACE (algoritmos, parametros) | **No** |

> [!warning] Archivos sin autenticacion
> Solo **EF_CardAccess** (y algunos archivos similares) pueden leerse sin autenticacion BAC/PACE. EF_DG1, EF_DG2 y todo dato personal requiere autenticacion exitosa.

### Estructura de EF_DG2 (Foto)

La imagen puede estar en dos formatos:
- **JPEG** (JFIF) - comun en pasaportes antiguos
- **JPEG2000 (JP2)** - comun en pasaportes mas recientes

Para extraer la imagen:

```bash
# Metodo con binwalk (JPEG)
binwalk EF_DG2.BIN
dd if=EF_DG2.BIN skip=82 bs=1 of=photo.jpg

# Metodo con binwalk (JPEG + TIFF)
binwalk EF_DG2.BIN
# Puede encontrar JPEG en offset 84 y TIFF en offset 114
```

> [!tip] Visor JPEG2000
> Windows 10 Photos no soporta JPEG2000 nativamente. Usar **IrfanView** con el plugin `jp2000.dll`, u otros visores especializados.

### Estructura de EF_DG11 (Datos Adicionales)

Ejemplos de datos encontrados en pasaportes reales:
- **ID Turco**: nombre legal localizado, numero ID, fecha nacimiento, lugar nacimiento
- **Pasaporte turco post-NVI**: mismos datos + direccion
- **Pasaporte especial pre-NVI**: datos + telefono (formato US `(123) 456-7890`) + profesion (en turco)

### Estructura de EF_SOD

EF_SOD contiene un certificado PKCS7 y hashes firmados de los archivos EF_DG. El formato es ASN.1 y puede contener codificacion BER con longitud indefinida (tag `0x80`).

Comandos para inspeccionar EF_SOD:

```bash
# Ver certificado
openssl pkcs7 -text -print -in EF_SOD.p7b -inform DER

# Extraer certificados
openssl pkcs7 -print_certs -in EF_SOD.p7b -inform DER
```

---

## 4. Comandos Proxmark3 para eMRTD

### Comando Principal: `hf emrtd info`

Muestra informacion basica del eMRTD, datos MRZ, datos adicionales y verificacion de hashes.

| Comando | Parametro | Descripcion |
|---------|-----------|-------------|
| `hf emrtd info` | `-n <docnum>` | Numero de documento (hasta 9 caracteres) |
| `hf emrtd info` | `-d <yymmdd>` | Fecha de nacimiento en formato YYMMDD |
| `hf emrtd info` | `-e <yymmdd>` | Fecha de expiracion en formato YYMMDD |
| `hf emrtd info` | `-m <mrz>` | MRZ completa (linea completa de la zona legible por maquina) |
| `hf emrtd info` | `-k <key>` | Clave de acceso en hex |
| `hf emrtd info` | `--dump` | Volcar tambien los archivos a binario |

### Comando Principal: `hf emrtd dump`

Realiza el volcado completo del eMRTD, guardando todos los archivos EF_ y la imagen.

| Comando | Parametro | Descripcion |
|---------|-----------|-------------|
| `hf emrtd dump` | `-n <docnum>` | Numero de documento (hasta 9 caracteres) |
| `hf emrtd dump` | `-d <yymmdd>` | Fecha de nacimiento en formato YYMMDD |
| `hf emrtd dump` | `-e <yymmdd>` | Fecha de expiracion en formato YYMMDD |
| `hf emrtd dump` | `-m <mrz>` | MRZ completa |
| `hf emrtd dump` | `-k <key>` | Clave de acceso en hex |
| `hf emrtd dump` | `-o <dir>` | Directorio de salida para los archivos |

### Comandos Auxiliares

| Comando | Descripcion |
|---------|-------------|
| `hf 14a info` / `hf 14b info` | Detectar el tipo de comunicacion (14a o 14b) |
| `hf search` | Busqueda automatica de tags |
| `hf tune` | Medir voltaje de antena para encontrar posicion optima |
| `data setd 1` / `./pm3 --debug 1` | Activar modo debug para ver APDUs |
| `data setdebug -2` | Activar debug detallado en el cliente |
| `trace save -f <nombre>` | Guardar traza de comunicacion |
| `trace list -t 7816` | Listar traza en formato ISO 7816 |
| `pref set hints on` | Activar hints en el cliente |

> [!tip] Hints
> Los hints muestran parametros disponibles para cada comando. Se activan con `pref set hints on`. Deberian estar activados por defecto pero en algunas versiones no lo estaban.

### Ejemplo de Flujo Completo

```
# 1. Verificar comunicacion con el pasaporte
hf tune
hf 14a info # o hf 14b info

# 2. Ver informacion del eMRTD
hf emrtd info -n 123456789 -d 900101 -e 300101

# 3. Volcar todo (incluida la foto)
hf emrtd dump -n 123456789 -d 900101 -e 300101

# 4. Con MRZ completa
hf emrtd dump -m "P<UTOERIKSSON<<MARTHA<<<<<<<<<<<<<<<<<<<<123456789UTO9001010F3001012<<<<<<<<<<<<<<00"
```

### Uso de mrpkey.py (RFIDIOt)

```bash
# Listar interfaces PC/SC disponibles
python ./mrpkey.py -L

# Leer pasaporte (interface 1, formato: docnum+dob+expiry)
python ./mrpkey.py -r 1 "12345678<yymmddy2m2d2"
```

> [!warning] Padding del numero de documento
> Si el numero de documento tiene menos de 9 caracteres, debe rellenarse con `<` al final.
> Ejemplo: `12345678<` (8 chars + padding)
> Versiones recientes del firmware auto-padean, pero versiones antiguas requieren padding manual.

---

## 5. Protocolo BAC - Basic Access Control

**BAC** (Basic Access Control) es el mecanismo de autenticacion de primera generacion para eMRTDs. Deriva la clave de acceso a partir de los datos de la MRZ:

**Datos necesarios:**
1. Numero de documento (hasta 9 caracteres alfanumericos)
2. Fecha de nacimiento (YYMMDD)
3. Fecha de expiracion (YYMMDD)

**Proceso:**
1. Se genera el **KMRZ** (Key from MRZ) concatenando: doc_number + check_digit + DOB + check_digit + expiry + check_digit
2. Se derivan las claves de sesion usando **DES** y **ISO 9797-1 Algorithm 3**
3. Se envia **GET CHALLENGE** al chip
4. Se realiza **EXTERNAL AUTHENTICATE** con las claves derivadas
5. Si la respuesta es `90 00`, la autenticacion es exitosa

**Flujo de APDUs:**

```
SELECT FILE -> 00 A4 02 0C 02 01 1E
 Respuesta: 69 82 (BAC enforced) o 90 00 (no enforced)

GET CHALLENGE -> 00 84 00 00 08
 Respuesta: rnd_ic (8 bytes) + 90 00

EXTERNAL AUTH -> 00 82 00 00 28 [28 bytes de datos]
 Respuesta: 90 00 (exito)
```

> [!info] Deteccion de BAC enforced
> El codigo envia `SELECT FILE` al archivo `011E` (EF_COM). Si la respuesta es `69 82` ("Security status not satisfied"), significa que BAC/PACE esta enforced. Si es `90 00`, no se requiere autenticacion.

> [!warning] Pasaportes post-2018 pueden ser PACE-only
> Los pasaportes emitidos despues de 2018 tienen la opcion de soportar solo PACE, sin BAC. En ese caso, la autenticacion BAC fallara con "Small APDU response" o similar.

### Padding del Numero de Documento

El numero de documento puede tener **hasta 9 caracteres** alfanumericos. Si tiene menos, se rellena con `<`:

```
123456789 -> sin padding necesario
12345678 -> 12345678<
1234567 -> 1234567<<
```

La funcion de padding implementada por ave:

```c
static void emrtd_pad_docnum(char *input) {
 int len = strlen(input);
 for (int i = len; i < 9; i++) {
 input[i] = '<';
 }
 input[9] = '\0';
}
```

### Formatos de Documento (TD1 vs TD3)

| Formato | Tipo | Lineas MRZ | Ejemplo |
|---------|------|:---------:|---------|
| **TD3** | Pasaporte | 2 lineas de 44 chars | `P<UTOERIKSSON<<...` |
| **TD1** | ID Card / Residency Permit | 3 lineas de 30 chars | `I<UTO...` |

---

## 6. Protocolo PACE - Password Authenticated Connection Establishment

**PACE** es el mecanismo de segunda generacion, mas seguro que BAC. Soporta multiples fuentes de password:

| Tipo de Password | Descripcion |
|-----------------|-------------|
| **MRZ** | Derivado de la Machine Readable Zone (como BAC) |
| **CAN** | Card Access Number - tipicamente 6 digitos impresos en el documento |
| **PIN** | Numero de identificacion personal |
| **PUK** | Clave de desbloqueo |

> [!warning] PACE no implementado en Proxmark3
> A fecha de 2026, PACE **no esta implementado** ni en el firmware Proxmark3 ni en passauf. Este es un limitante significativo ya que muchos documentos emitidos despues de 2018 son PACE-only.

**Estructura de EF_CardAccess** (ejemplo real):

```
PACE version: 2
PACE algorithm: ECDH, Generic Mapping, AES-CMAC-256
PACE parameter: BrainpoolP384r1
```

```
PACE version: 2
PACE algorithm: ECDH, Generic Mapping, AES-CMAC-128
PACE parameter: NIST P-384 (secp384r1)
```

```
PACE version: 2
PACE algorithm: ECDH, Generic Mapping, AES-CMAC-256
PACE parameter: NIST P-256 (secp256r1)
```

**CAN (Card Access Number):**
- Tipicamente 6 digitos
- Impreso en el documento (como la MRZ)
- No puede ser bloqueado tras bruteforce (mandato TR-03110-1)
- Espacio de claves reducido: 6 digitos = 10^6 combinaciones posibles

> [!tip] Analisis del espacio de claves del CAN
> El CAN es solo 6 digitos (1 millon de combinaciones) y TR-03110-1 manda que no puede haber lockout. Desde el punto de vista de modelado de amenaza, esto hace que su espacio de claves sea sustancialmente menor que el de la MRZ completa: es una observacion sobre la robustez del diseño, relevante para evaluar la seguridad de un despliegue sobre documentos propios o de test.

**Relacion con otros proyectos:**
- `hf epa preplay` en Proxmark3 estaba disenado para replay PACE APDUs (5 de ellos), lo que sugiere que algo de codigo PACE existe en `armsrc/epa.c`
- El proyecto [jmrtd](https://sourceforge.net/projects/jmrtd/) es una implementacion Java open source de eMRTD incluyendo PACE

---

## 7. Autenticacion Pasiva y EF_SOD

La **Autenticacion Pasiva** (Passive Authentication - PA) verifica la integridad de los datos almacenados en el chip mediante hashes criptograficos firmados.

**Proceso:**
1. Se lee **EF_SOD** que contiene un PKCS7 con certificado DS y hashes firmados
2. Se leen los archivos EF_DG individuales
3. Se comparan los hashes calculados con los hashes firmados en EF_SOD

**Formatos de hash soportados:**
- **SHA-1**
- **SHA-256Ejemplo de salida:**

```
-------------------- EF_SOD --------------------
[+] Hash algorithm: SHA-256
[+] EF_DG1: Valid
[+] EF_DG2: Valid
[+] EF_DG3: File couldn't be read, but is in EF_SOD.
[+] EF_DG14: Valid
[+] EF_DG15: Valid
```

> [!info] Archivos que requieren EAC
> EF_DG3 (huellas dactilares) y otros datos sensibles requieren **Extended Access Control (EAC)**, que necesita un certificado emitido por el pais. El mensaje "File couldn't be read, but is in EF_SOD" indica que el archivo existe pero no se puede leer sin EAC.

**Codificacion BER indefinida:**
EF_SOD puede usar codificacion BER con longitud indefinida (byte `0x80`). Ave implemento un workaround asumiendo que `0x80` significa "el resto del archivo":

```
En BER, es posible codificar donde no se conoce la longitud de antemano.
Se codifica la longitud como un byte con valor 80, y el final se indica con 00 00.
```

---

## 8. Formatos de Imagen (JPEG / JPEG2000)

Los eMRTDs almacenan la imagen facial en **EF_DG2** en uno de dos formatos:

| Formato | Extension | Compatibilidad | Notas |
|---------|-----------|:-------------:|-------|
| **JPEG (JFIF)** | `.jpg` | Universal | Comun en pasaportes antiguos |
| **JPEG2000** | `.jp2` | Limitada | Comun en pasaportes recientes |

**Extraccion manual:**

```bash
# Encontrar offset del JPEG
binwalk EF_DG2.BIN
# DECIMAL HEXADECIMAL DESCRIPTION
# 82 0x52 JPEG image data, JFIF standard 1.01

# Extraer imagen
dd if=EF_DG2.BIN skip=82 bs=1 of=photo.jpg
```

Algunos pasaportes (ej: pasaporte sueco de referencia) contienen tanto JPEG como TIFF:

```
84 0x54 JPEG image data, JFIF standard 1.01
114 0x72 TIFF image data, big-endian, offset 8
```

> [!tip] Sin metadatos EXIF
> Las fotos de pasaporte **no contienen metadatos EXIF** por diseno. Sin embargo, algunos paises (ej: pasaporte sueco) si incluyen algunos datos en EF_DG2 que podrian revelar cuando se tomo la foto.

> [!warning] Formato de imagen en pasaportes eslovenos
> Pasaportes eslovenos mas antiguos usan JPEG, mientras que los mas recientes usan JPEG2000 (JP2). El cambio de formato puede causar confusion al intentar abrir los archivos.

---

## 9. Estructura MRZ y Calculo de Check Digits

La **MRZ** (Machine Readable Zone) es la zona legible por maquina en la pagina de datos del pasaporte. Contiene la informacion necesaria para derivar las claves BAC.

### Formato TD3 (Pasaporte) - 2 lineas de 44 caracteres

```
Linea 1: P<UTOERIKSSON<<MARTHA<<<<<<<<<<<<<<<<<<<<
 | | | |
 | | Nombre completo Relleno
 | Pais emisor (ISO 3166-1)
 Tipo documento (P=Pasaporte)

Linea 2: 123456789UTO9001010F3001012<<<<<<<<<<<<<<00
 | | | | | |
 Doc# Pa DOB |Exp Optional Check
 (9 chars) is YYMMDD S YYMMDD Data digit
 e
 x
```

### Formato TD1 (ID Card) - 3 lineas de 30 caracteres

```
Linea 1: I<UTO12345678912345678<<<<<<<<<<<<<
Linea 2: 9001010F3001012<<<<<<<<<<<<<<<<<00
Linea 3: ERIKSSON<<MARTHA<<<<<<<<<<<<<<<<
```

### Check Digits

Los check digits se calculan sobre grupos especificos de la MRZ usando el algoritmo de weighting `7-3-1`:

| Campo | Posicion | Check digit incluido |
|-------|----------|:-------------------:|
| Document Number | Chars 1-9 | Si (char 10) |
| Date of Birth | YYMMDD | Si |
| Date of Expiry | YYMMDD | Si |
| Optional Data | Variable | Si (puede ser `<` en algunos paises) |
| Composite | Linea 2 completa | Si (ultimos 2 chars) |

**Quirk del check digit**: Algunos paises (ej: Suiza) usan `<` como check digit en el campo "Optional data" en lugar de un numero. Ave documento esto en su lista de quirks.

> [!warning] Error comun
> El parametro `-e` del comando `hf emrtd info` acepta la fecha de **expiracion**, no la fecha de emision. Confundir estos campos causara fallo de autenticacion.

---

## 10. Pasaportes Probados - Compatibilidad por Pais

### Pasaportes Exitosos

| Pais                        | Frecuencia |         Ano Emision          | Notas                                                  |
| --------------------------- | :--------: | :--------------------------: | ------------------------------------------------------ |
| Turquia (Pasaporte)         | 14a / 14b  |            Varios            | Implementacion de referencia de ave                    |
| Turquia (ID)                |    14a     |            Varios            | Formato TD1                                            |
| Suecia                      |    14b     |             2020             | pasaporte de referencia; requiere timeout 14b ajustado |
| Dinamarca                   |    14b     |             2020             | Funciona tras fixes de doegox                          |
| Lituania                    |    14a     |             2012             | Lectura exitosa                                        |
| Estados Unidos              | 14a / 14b  | 2012, 2015, 2017, 2018, 2022 | 14b con random UID. Chip en contraportada trasera.     |
| Reino Unido                 |    14a     |    2006, 2014, 2015, 2017    | El de 2015 requiere apertura del pasaporte             |
| Canada                      |    14a     |       2012, 2015, 2017       | Lectura exitosa                                        |
| Ucrania                     |    14a     |             2018             | Exitoso con padding de doc number                      |
| Serbia                      |    14a     |              -               | Foto JPEG extraida exitosamente                        |
| Alemania (Pasaporte)        |    14a     |          2008, 2015          | Lectura exitosa                                        |
| Eslovenia                   |    14a     |      2014, mas reciente      | 2014 usa JPEG, reciente usa JP2                        |
| Rusia                       |    14a     |             2018             | Dump completo exitoso (incluido JP2)                   |
| Suiza                       |     -      |              -               | Probado                                                |
| Francia                     |    14b     |             2015             | Probado                                                |
| Estonia                     |    14a     |              -               | Lectura exitosa                                        |
| Australia                   |     -      |              -               | Posicion: solapa interior trasera                      |
| Colombia                    |     -      |              -               | Info leida pero foto no extraida                       |
| Alemania (Residency Permit) |    14b     |              -               | TD1, tipo "German Residency Permit" emitido por SWE    |
| Finlandia                   |     -      |              -               | Requiere MRZ completa                                  |

### Pasaportes con Dificultades

| Pais | Problema | Notas |
|------|----------|-------|
| Filipinas (14b) | "Small APDU response", autenticacion falla | Detecta pero no autentica |
| Dinamarca (antiguo, 2012) | No detectado | Diferencia en ATQB |
| Alemania (Personalausweis) | PACE-only (emitido 2019+) | Requiere PACE, no BAC |
| Paises Bajos (eID nuevo) | No funciona con herramientas open source | Solo funciona con apps de telefono |
| Canada (nuevo, 14b) | BAC falla aunque ReadID confirma BAC/EAC/PACE | Posible problema de acoplamiento |

> [!warning] Chip aleman (Personalausweis)
> Los nuevos Personalausweis alemanes (ID cards) son **PACE-only** segun BSI TR-03110. No soportan BAC, por lo que el codigo actual de Proxmark3 no puede leerlos. Tienen CAN impreso en la tarjeta.

---

## 11. Seguridad del eMRTD

### Mecanismos de Proteccion

| Mecanismo | Descripcion | Estado en PM3 |
|-----------|-------------|:------------:|
| **BAC** | Basic Access Control - clave derivada de MRZ | Implementado |
| **PACE** | Password Authenticated Connection Establishment | **No implementado** |
| **PA** (Passive Auth) | Verificacion de firmas digitales en EF_SOD | Implementado |
| **AA** (Active Auth) | Verificacion de que el chip es genuino via challenge-response | Parcial (lectura de DG15) |
| **EAC** (Extended Auth) | Acceso a datos biometricos sensibles (huellas) | **No implementado** |
| **CA** (Chip Auth) | Chip Authentication con criptografia de curva eliptica | **No implementado** |

### Infraestructura PKI

```
CSCA (Country Signing CA)
 |
 +-- DS (Document Signer)
 |
 +-- Firma EF_SOD de cada pasaporte
```

- **CSCA**: Certificado raiz de cada pais. Lista en [rfidiot.org/certificates.html](http://rfidiot.org/certificates.html)
- **DS**: Document Signer, certificado intermedio que firma cada EF_SOD
- **CRL**: Certificate Revocation List. Muchos paises tienen CRLs vacias (ej: Austria), lo que sugiere que la revocacion se hace de forma pasiva (anular fisicamente el pasaporte)

### Revocacion de Pasaportes

> [!warning] Revocacion pasiva
> La "revocacion" de pasaportes se hace tipicamente de forma **fisica**: cortar la antena, perforar el documento, o cortar la esquina. No hay un mecanismo electronico robusto de revocacion en la practica.

Metodos observados de invalidacion fisica:
- **Perforacion con hole punch** (comun)
- **Corte de antena** con cuchilla/tijeras (practica reciente de Turquia)
- **Corte de esquina** (Reino Unido corta las primeras 5 paginas)
- **Perforacion "VOID"** (observado en pasaportes coreanos)
- **Sellado con tinta** (marking de invalidacion)

---

## 12. Clonacion y Simulacion de eMRTD

### Que se puede clonar?

| Datos | Clonable? | Notas |
|-------|:---------:|-------|
| MRZ (DG1) | Si | Datos de texto plano |
| Foto (DG2) | Si | Imagen accesible con PA |
| Datos adicionales (DG11) | Si | Informacion personal |
| Certificado DS (SOD) | Si | Certificado publico |
| Huellas (DG3) | **No** | Requiere EAC con certificado del pais |
| Active Auth (DG15) | **No** | Clave privada no extraible |
| Chip Auth (DG14) | **No** | Requiere clave privada del chip |

> [!info] Clonacion practica
> Todo lo que se puede leer con Passive Authentication (PA) es clonable para lectura con PA. Esto incluye todo excepto huellas dactilares y datos protegidos por Active/Extended Authentication.

### Herramientas de Simulacion

| Proyecto | Descripcion | URL |
|----------|-------------|-----|
| **jmrtd** | Implementacion Java open source de eMRTD (LGPL3) con applet JavaCard | [SourceForge](https://sourceforge.net/projects/jmrtd/) |
| **epassport_emulator** | Emulador de epassport (vanbeek) | [dexlab.nl](http://dexlab.nl/) |
| **eCL0WN** | App Android de analisis eMRTD / downgrade attack (referencia) | - |
| **RFIDIOt** | Herramientas Python incluyendo emrtd mocking | [GitHub](https://github.com/AdamLaurie/RFIDIOt) |
| **JMRTD (E3V3A fork)** | Fork con mejoras | [GitHub](https://github.com/E3V3A/JMRTD) |
| **passauf** | Proyecto separado de ave con soporte PCSC | [GitHub](https://github.com/aveao/passauf) |
| **passy** | Lector eMRTD para Flipper Zero | [GitHub](https://github.com/bettse/passy) |

### Simulacion con JavaCard (test/desarrollo)

El proyecto open source **jmrtd** incluye un applet JavaCard (`passportapplet`) que permite emular un eMRTD en una JavaCard con fines de **test y desarrollo de lectores/verificadores**. La instalacion se hace con herramientas estandar de GlobalPlatform (GPShell); consultar la documentacion del propio proyecto jmrtd para el procedimiento.

> [!warning] Compatibilidad JCOP
> Al instalar jmrtd en NXP JCOP4 P71 puede aparecer el error `0x80206F00`; la compatibilidad varia segun la version de JCOP.

> [!warning] Uso responsable y legalidad
> Emular un eMRTD es util para probar lectores/verificadores propios. Falsificar un documento de viaje o usarlo para suplantar identidad es delito grave. Este material es para investigacion de seguridad y test de verificadores, no para producir documentos fraudulentos.

### Ataque de Downgrade — por que es una debilidad del verificador

Un eMRTD **no puede clonarse de forma completa**: la Passive Authentication (PA) garantiza la integridad de los datos pero no liga el chip a un original; son la **Active Authentication (AA)** y la **Chip Authentication (EAC)** las que detectan un chip copiado. El llamado "downgrade attack" (documentado en herramientas como eCL0WN) no rompe el documento: se limita a copiar los datos PA a otra tarjeta, lo que **solo engaña a verificadores que omiten AA/Chip Authentication**. Es, por tanto, un fallo de implementacion del verificador, no una clonacion real del pasaporte.

> [!warning] Legalidad
> Falsificar un documento de viaje o usarlo para suplantar identidad es delito grave. Lo anterior se documenta como analisis de la robustez de los verificadores.

### Ataque EUCLEAK (2024)

En septiembre de 2024 se publico el ataque **EUCLEAK** ([ninjalab.io](https://ninjalab.io/wp-content/uploads/2024/09/20240903_eucleak.pdf)), un side-channel attack contra la implementacion ECDSA de chips Infineon que potencialmente permite extraer la clave privada de Active Authentication si el pasaporte usa un chip vulnerable.

---

## 13. Certificados y PKI (CSCA, DS, CRL)

### Estructura de Certificados

Los certificados en EF_SOD son **PKCS7 (P7B)** y contienen:

1. Certificado del Document Signer (DS)
2. Firma digital sobre los hashes de los archivos EF_DG
3. Cadena de confianza hasta el CSCA del pais emisor

**Ejemplo de certificado DS observado:**
```
Country: NL
Organization: CSCA NL1705
OU: Ministry of the Interior and Kingdom Relations
O: State of the Netherlands
C: NL
```

### Verificacion de Certificados

```bash
# Inspeccionar certificado del pasaporte
openssl pkcs7 -text -print -in EF_SOD.p7b -inform DER

# Extraer certificados en formato PEM
openssl pkcs7 -print_certs -in EF_SOD.p7b -inform DER
```

### CRLs (Certificate Revocation Lists)

| Pais | Estado de CRL | URL |
|------|:------------:|-----|
| Austria | Vacia | `http://www.bmi.gv.at/csca/crl/CSCAAUSTRIA.crl` |
| Turquia | **404** (URL rota) | CRL URL no funciona |
| Paises Bajos | Disponible | Via PKD |

> [!warning] CRL rota de Turquia
> Ave descubrio que la URL de CRL en los certificados de pasaportes turcos devuelve error 404. Posiblemente migraron a OCSP o simplemente no verifican revocacion.

### PKD (Public Key Directory)

El **ICAO PKD** proporciona certificados publicos de los paises participantes. Para extraer certificados de archivos LDID:

```bash
# Usar extract.py de NFCPassportReader
python extract.py [ldid_file]
```

Repositorio: [AndyQ/NFCPassportReader/scripts/extract.py](https://github.com/AndyQ/NFCPassportReader/blob/master/scripts/extract.py)

### Certificados de pasaportes falsos

Los pasaportes falsos bulgaros (operacion Europol 2021) tenian eMRTD con certificados. La calidad era "muy alta, con la mayoria de las caracteristicas de seguridad perfectamente falsificadas", incluyendo un pasaporte falso de Sylvester Stallone.

---

## 14. Protecciones Anti-Bruteforce

### Mecanismo de Delay Progresivo

Algunos eMRTDs implementan un mecanismo de proteccion contra bruteforce:

```
Intento fallido 1 -> delay minimo
Intento fallido 2 -> delay aumentado
Intento fallido 3 -> delay mayor
...
Intento fallido 13+ -> delay maximo constante (~15 segundos)
```

**Comportamiento detallado** (documentado por doegox):

```
Auth -> Wait time(N previous failures, stored in EEPROM)
 -> Check Auth
 -> Bad? -> increment failures counter (max 13) -> store -> respond bad auth
 -> Good? -> reset failures counter to 0 -> store -> respond OK
```

> [!warning] El delay persiste entre power cycles
> El contador de fallos se almacena en EEPROM, por lo que apagar y encender el chip no reinicia el contador. Incluso cuando se introduce la clave correcta, se debe esperar el delay acumulado por intentos fallidos previos.

**Ejemplo real (pasaportes franceses):** Timeout de hasta 14.5 segundos por intento tras fallos repetidos. Se resetea con una autenticacion BAC exitosa.

### Brute-force de BAC

**Espacio de busqueda:**
- Document number: A-Z + digitos (hasta 9 chars)
- DOB: 6 digitos (generalmente conocido)
- Expiry: 6 digitos

**Optimizacion planteada en discusiones de comunidad:**
- Si el doc number solo tiene digitos, los caracteres desconocidos probablemente sean digitos
- Analizar metadatos (UID, fabricante, 14a/14b) para inferir pais y acotar rangos de fecha

### Brute-force de CAN

El CAN es solo 6 digitos (1 millon de combinaciones) y TR-03110-1 manda que no puede haber lockout. Esto lo hace mas viable que brute-force de BAC completo.

---

## 15. US Passport Card y WHTI (UHF)

### US Passport Card

> [!warning] UHF solamente
> La **US Passport Card** y las tarjetas **WHTI** (Western Hemisphere Travel Initiative) como **NEXUS** y **EDL** (Enhanced Driver's License) usan **UHF (ISO 18000-6C)**, no HF. Son **incompatibles** con Proxmark3.

**Datos tecnicos:**
- Frecuencia: UHF (ISO 18000-6C)
- Contenido: Solo numero de tarjeta (UID/EPC), sin datos personales
- Almacenamiento: Sleeve protector de cobre incluido
- Lectura: Lectores de frontera a 1-2 metros de distancia
- Otros documentos UHF: Canada PR Card, US/CDN EDL, NEXUS

**Fuente oficial:**
> "The Passport Card will contain a radio frequency identification chip (or RFID chip) and integrated contactless circuit (ICC) which, as read by DHS's PASS System, will point to a record stored in secure government databases. No card recipient's personal information is written to the RFID chip itself."
> -- [DOL WA](https://inside.dol.wa.gov/wp-content/uploads/2012/10/passport_card_features1208.pdf)

### Global Entry Card

La tarjeta Global Entry contiene un tag **UHF** en su interior (diseno de antena no tipico, muy pequeno). Viene en un sobre protector de cobre.

---

## 16. Herramientas Externas

### RFIDIOt (mrpkey.py)

Herramienta de Adam Laurie para lectura de pasaportes via PC/SC.

```bash
# Instalacion (no trivial)
# Requiere pyscard y dependencias

# Listar interfaces
python ./mrpkey.py -L

# Leer pasaporte
python ./mrpkey.py -r 1 "12345678<yymmddyymmdd"
```

> [!warning] Instalacion dificil
> La instalacion de rfidiot, pyscard y dependencias en Windows es problematica. se necesito ayuda para lograrlo.

### Regula Document Reader

- App iOS: [Regula Document Reader](https://apps.apple.com/us/app/regula-document-reader/id1001303920)
- Web: [regulaforensics.com](https://regulaforensics.com/)
- Lectura NFC offline de ePassports
- Herramienta de marketing para su API comercial

### ReadID

App movil que lee eMRTDs via NFC. Muestra tipos de autenticacion soportados (BAC, PACE, EAC). Disponible en Android e iOS.

### passport-reader (tananaev)

App Android para lectura de pasaportes:
[GitHub](https://github.com/tananaev/passport-reader/)

### Cardpeek

Herramienta con scripts LUA para consultar diferentes tipos de tarjetas (pasaportes, EMV, etc.). Proyecto antiguo pero funcional.

### passy (Flipper Zero)

Lector eMRTD para Flipper Zero desarrollado por bettse.
[GitHub](https://github.com/bettse/passy)

### EJBCA

En un caso practico se reporto la configuracion de un **EJBCA** capaz de emitir certificados ePassport para entornos de testing.

---

## 17. Proyecto passauf (fork de ave)

En febrero de 2025, ave continuo el trabajo de eMRTD como proyecto separado: **passaufURL:** [github.com/aveao/passauf](https://github.com/aveao/passauf)

**Caracteristicas:**
- Soporte PCSC (anadido abril 2025)
- Interfaz con Proxmark3
- Implementacion en Rust

**Limitacion actual:**
- PACE no implementado aun
- Error de panic en `secure_exchange` durante BAC con algunos pasaportes

### Definiciones ASN.1 para eMRTD

Ejemplo de definicion ASN.1 para DG1 :

```
MRZ ::= VisibleString

DG1 ::= [APPLICATION 1] IMPLICIT SEQUENCE {
 mrz [APPLICATION 31] IMPLICIT MRZ
}
```

---

## 18. ePassport y eID en la Union Europea

### Nuevas Tarjetas de Identidad EU (Regulation 2019/1157)

- Entrada en vigor: Agosto 2021 (aprox.)
- Todas las tarjetas de identidad EU deben tener chip biometrico
- Muchas incluyen certificados para e-signing
- Formato: TD1 (3 lineas MRZ de 30 chars)

**Estado por pais:**
- **Francia**: Nuevos eIDs distribuyendose desde agosto 2021. Tienen CAN impreso y diseno artistico en la superficie de contacto.
- **Belgica**: Nueva eID con eMRTD tipo B. Dificil de detectar con PM3 (posicion de antena muy especifica).
- **Alemania**: Personalausweis es PACE-only (no BAC).
- **Paises Bajos**: eID no funciona con herramientas open source.

### PRADO (Public Register of Travel and Identity Documents)

Base de datos europea de documentos de identidad con imagenes de referencia:
[consilium.europa.eu/prado](https://www.consilium.europa.eu/prado/en/prado-start-page.html)

---

## 19. Troubleshooting

### Tabla de Problemas y Soluciones

| Problema                                               | Solucion                                                                                                               |
| ------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------- |
| **"Small APDU response. Len=0"** durante external auth | Pasaporte puede ser PACE-only (emitido post-2018). Verificar EF_CardAccess.                                            |
| **"APDU: No APDU response"**                           | Problema de acoplamiento/posicion. Mover el pasaporte sobre la antena. Probar con distancia.                           |
| **"Failed to secure select 011E"**                     | Timeout en comunicacion 14b. Aumentar timeout en `cmdhf14b.c` (fix de doegox).                                         |
| **PM3 se cuelga (LED rojo, sin respuesta) tras auth**  | Bug conocido en GH. Power cycle requerido. Relacionado con lectura de EF files en ciertos pasaportes (ej: US, AUS).    |
| **Numero de documento < 9 caracteres**                 | Rellenar con `<` al final: `hf emrtd dump -n 12345678< ...`. Version reciente auto-padea.                              |
| **"Expiry date format is incorrect"**                  | Error en cualquier campo MRZ, no solo fecha de expiracion. Verificar **todos** los campos.                             |
| **Stack overflow / stack smashing**                    | Bug relacionado con compilacion en VM vs WSL1. Probar recompilar en WSL1 o Ubuntu nativo.                              |
| **No detecta pasaporte**                               | Abrir el pasaporte (no leer a traves de las paginas). Probar diferentes posiciones. US: chip en contraportada trasera. |
| **Imagen no se abre**                                  | Formato JPEG2000 (JP2). Usar IrfanView con plugin jp2000.dll.                                                          |
| **"Failed to parse hash list (Unknown algo?)"**        | Algoritmo de hash no soportado en EF_SOD                                                                               |
| **Imagen corrupta al extraer**                         | Re-dumpear el pasaporte. La lectura puede ser inestable.                                                               |
| **Auth funciona pero falla al leer archivos**          | Problema de timing en 14b. Probar con `data setd 1` para debug.                                                        |
| **Hints no visibles**                                  | `pref set hints on` para activarlos.                                                                                   |
| **`hf emrtd dump` no aparece**                         | Ejecutar `make install` o usar `./pm3` local en vez de `./proxmark3` directo.                                          |
| **MRZ correcta pero auth falla**                       | Verificar formato YYMMDD (no YYYYMMDD). Verificar doc number con padding. Probar con mrpkey.py para comparar.          |
| **Paths con trailing `/` o `~/` fallan**               | Usar paths absolutos sin trailing slash.                                                                               |
| **Belgian eID no detectado**                           | Posicion de antena muy especifica. Probar multiples angulos y distancias. Voltaje puede bajar a 23V.                   |
| **Error `0x80206F00` instalando jmrtd**                | Incompatibilidad con la version de JavaCard. Probar JCOP diferente.                                                    |

### Diagnostico Paso a Paso

```
# 1. Verificar conexion del PM3
hw version

# 2. Medir acoplamiento con antena
hf tune
# Buscar drop de voltaje significativo con pasaporte cerca

# 3. Detectar tipo de comunicacion
hf 14a info
hf 14b info

# 4. Intentar lectura basica
hf emrtd info

# 5. Si falla, activar debug
data setd 1
hf emrtd info -n DOCNUM -d YYMMDD -e YYMMDD

# 6. Capturar traza si es necesario
trace save -f hf_emrtd_debug
trace list -t 7816
```

### Posicionamiento del Pasaporte

| Documento | Ubicacion del chip | Notas |
|-----------|-------------------|-------|
| **US Passport** | Contraportada trasera | Abrir pasaporte, colocar PM3 sobre la tapa trasera |
| **Australian Passport (antiguo)** | Mitad del documento | - |
| **Australian Passport (nuevo)** | Primera pagina despues de la tapa | Plastico rigido |
| **Turkish Passport** | Pagina de datos | 14a o 14b dependiendo del ano |
| **UK Passport** | Pagina de datos | El de 2015 requiere apertura por material en tapa |
| **General** | Probar multiples posiciones | A veces distancia de 1-2mm mejora la lectura |

> [!tip] Voltaje de acoplamiento
> Usar `hf tune` para encontrar la posicion optima. Buscar un drop significativo de voltaje. Ejemplo: sin pasaporte 46V, con pasaporte en posicion optima 32-35V. Algunas veces un voltaje mas bajo indica mejor acoplamiento.

---

## 20. Quirks y Anomalias Encontradas

Ave documento una lista de quirks en: `https://wf.lavatech.top/ave-but-random/emrtd-data-quirks`

### Quirks Conocidos

| Quirk | Pais/Documento | Descripcion |
|-------|---------------|-------------|
| **Doc number < 9 chars** | Suecia (8 chars), otros | Requiere padding con `<` |
| **Check digit `<` en optional data** | Suiza | Algunos paises usan `<` como check digit en vez de un numero |
| **PACE-only (sin BAC)** | Alemania (Personalausweis), otros post-2018 | Pasaportes emitidos despues de 2018 pueden ser PACE-only |
| **Timeout progresivo** | Francia, Belgica | Delay creciente tras intentos fallidos de BAC (hasta 14.5s) |
| **BER longitud indefinida** | EE.UU. | EF_SOD usa codificacion BER con byte `0x80` como longitud |
| **Cert dates != passport dates** | Paises Bajos, Turquia | Las fechas del certificado DS no coinciden con las del pasaporte (offset de dias) |
| **CRL URL 404** | Turquia | La URL de CRL en certificados turcos devuelve error 404 |
| **Tipo "German Residency Permit"** | Residencia sueca emitida por SWE | Document type mal etiquetado en codigo (es "Residency Permit" generico) |
| **JP2 vs JPEG** | Eslovenia, otros | Cambio de formato de imagen entre emisiones antiguas y recientes |
| **DG2 con EXIF-like data** | Suecia | EF_DG2 contiene datos adicionales sobre la foto |
| **Telefono en formato US** | Turquia (pasaporte especial) | Numero de telefono en formato `(123) 456-7890` en DG11 |
| **Profesion en turco** | Turquia (pasaporte especial) | Campo de profesion en idioma turco en DG11 |
| **Optional data = national ID number** | Eslovenia, Turquia, NL | El campo "optional elements" contiene el numero de identidad nacional |
| **Composite check digit invalid** | Algunas residencias | El check digit compuesto puede fallar en documentos no estandar |

> [!info] Quirk de fechas holandesas
> En discusiones de comunidad se observo que los certificados en pasaportes holandeses tenian fechas con offset de +3/+6 dias respecto a las fechas del documento. Ave confirmo que las fechas del certificado DS no se usan para determinar la fecha de emision o expiracion del documento.

---

## 
### PRs Principales

| PR | Descripcion |
|----|-------------|
| #1112 | `hf emrtd dump` - dump basico de eMRTD |
| #1115 | Mejoras de info y dump |
| #1149 | Verificacion de hashes EF_SOD |
| #1150 | Preparacion para GUI |
| #1176 | Fix de dump de imagen |

---

## 22. Referencias y Recursos

### Estandares

- [ICAO Doc 9303](https://www.icao.int/publications/pages/publication.aspx?docnum=9303) - Estandar principal eMRTD
- [BSI TR-03110](https://www.bsi.bund.de/EN/Themen/Unternehmen-und-Organisationen/Standards-und-Zertifizierung/Technische-Richtlinien/TR-nach-Thema-sortiert/tr03110/TR-03110_node.html) - Technical Guideline eID
- [Regulation EU 2019/1157](https://eur-lex.europa.eu/eli/reg/2019/1157/oj) - Regulacion EU tarjetas identidad
- [ICAO PKD](https://download.pkd.icao.int/) - Public Key Directory

### Herramientas y Proyectos

- [passauf](https://github.com/aveao/passauf) - Proyecto eMRTD de ave (Rust)
- [passy](https://github.com/bettse/passy) - Lector eMRTD para Flipper Zero
- [jmrtd](https://sourceforge.net/projects/jmrtd/) - Implementacion Java eMRTD
- [NFCPassportReader](https://github.com/AndyQ/NFCPassportReader) - App Android de referencia
- [RFIDIOt](https://github.com/AdamLaurie/RFIDIOt) - Herramientas RFID de Adam Laurie
- [JMRTD (E3V3A)](https://github.com/E3V3A/JMRTD) - Fork con mejoras
- [passport-reader](https://github.com/tananaev/passport-reader/) - App Android

### Investigacion y Articulos

- [Trail of Bits: Cryptography behind electronic passports](https://blog.trailofbits.com/2025/10/31/the-cryptography-behind-electronic-passports/)
- [SPACE ATTACK: Spoofing eIDs PACE](https://ctrlalt.medium.com/space-attack-spoofing-eids-password-authenticated-connection-establishment-11561e5657b1)
- [EUCLEAK: Side-channel attack on Infineon ECDSA](https://ninjalab.io/wp-content/uploads/2024/09/20240903_eucleak.pdf)
- [Reverse engineering France Identite](https://www.reversemode.com/2023/10/reversing-france-identite-new-french.html)
- [BlackHat EU 2010: eMRTD Security](https://media.blackhat.com/bh-eu-10/presentations/Dcosta/BlackHat-EU-2010-Dcosta-eMRTD-slides.pdf)
- [Tesis: Simulacion eMRTD con Proxmark3](https://is.muni.cz/th/tc83s/)
- [Survey of Security and Privacy Issues in ePassport](https://www.researchgate.net/publication/293636551)

### Certificados

- [rfidiot.org/certificates.html](http://rfidiot.org/certificates.html) - Lista de certificados CSCA por pais
- [PRADO](https://www.consilium.europa.eu/prado/en/prado-start-page.html) - Registro publico de documentos EU
- [ICAO PKD Participants](https://www.icao.int/Security/FAL/PKD/Pages/ICAO-PKDParticipants.aspx)

### Informacion por Pais

- [Turkish ID Card Root Cert](http://sbdepo.tckk.gov.tr/) - Certificados raiz turcos
- [BSI Germany eID info](https://www.bsi.bund.de/EN/Topics/ElectrIDDocuments/SecurityMechanisms/securPACE/pace_node.html)
- [US Passport Card Features](https://inside.dol.wa.gov/wp-content/uploads/2012/10/passport_card_features1208.pdf)
- [US Next Generation Passport](https://travel.state.gov/content/travel/en/passports/passport-help/next-generation-passport.html)
- [EU Identity Card Wikipedia](https://en.wikipedia.org/wiki/European_identity_card)
- [Wikipedia: Biometric Passport](https://en.wikipedia.org/wiki/Biometric_passport)
- [Wikipedia: Basic Access Control](https://en.wikipedia.org/wiki/Basic_access_control)
- [Wikipedia: Machine Readable Passport](https://en.wikipedia.org/wiki/Machine-readable_passport)
- [ReadID Blog: Security mechanisms for ePassports](https://readid.com/blog/Privacy-related-security-mechanisms-for-ePassports)

### Comunidad

- **ave's quirks list**: `https://wf.lavatech.top/ave-but-random/emrtd-data-quirks`
- **ave's padding fix commit**: `https://github.com/aveao/proxmark3/commit/0a68bf50f4f9fda708ff2e033168c8fc705d899b`

---

## Crosslinks

Temas relacionados en el vault:

- [[DESFire]]
- [[MIFARE]]
- [[iCLASS]]
- [[Hitag family]]
- [[Control de acceso fisico (PACS)]]
- [[ISO 14443A]]
- [[ISO 14443B]]
- [[ISO 15693]]
- [[T55xx - T5577]]
- [[Tags LF de 125 kHz]]
- [[82xx family]]
- [[EM4170]]
- [[EM4305 - EM4469]]
- [[FeliCa]]
- [[LEGIC Prime]]
- [[LEGIC Advant]]
- [[SEOS]]
- [[CryptoRF]]
- [[CIPURSE]]
- [[RFID UHF]]
- [[Banda magnetica (magstripe)]]
- [[Modding de hardware]]
- [[Codigos de barras y Digimarc]]
- [[Depotting y teardown de hardware]]
- [[DRM en consumibles RFID]]
- [[ISO 7816 - Smartcards]]
- [[Tags FDX-B de 134 kHz]]
- [[Tags en frecuencias poco comunes]]
- [[Control de acceso en ascensores]]
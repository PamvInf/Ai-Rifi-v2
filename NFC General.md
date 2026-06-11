---
title: NFC General
aliases:
 - NFC
 - Near Field Communication
 - "#nfc"
tags:
 - NFC
 - HF
 - NDEF
 - Proxmark3
date: 2026-06-08
---

# NFC General

> [!warning] Uso responsable
> Esta nota documenta investigación de seguridad, análisis técnico y modelos de amenaza sobre sistemas RFID/NFC/PACS. Úsala solo en laboratorio, hardware propio o entornos con autorización explícita. No debe aplicarse sobre sistemas ajenos, activos o en producción.

---

## Indice / Table of Contents

- [[#Conceptos Fundamentales de NFC]]
- [[#NDEF - NFC Data Exchange Format]]
- [[#Tipos de Tags NFC (Type 1 a Type 5)]]
- [[#NTAG21x - Familia NTAG213 215 216]]
- [[#NTAG 424 DNA]]
- [[#MIFARE Classic y NDEF]]
- [[#MIFARE DESFire y NDEF]]
- [[#FeliCa y NDEF (Type 3)]]
- [[#Apple MagSafe NFC - Investigacion y Spoofing]]
- [[#Apple VAS - Value Added Service]]
- [[#Apple ECP - Enhanced Contactless Polling]]
- [[#iOS vs Android - Limitaciones NFC]]
- [[#UID - Unique Identifier]]
- [[#Antenas NFC - Rango Distancia Acoplamiento]]
- [[#NFC sobre Metal - Interferencias y Soluciones]]
- [[#Sniffing y Analisis de Trafico NFC]]
- [[#Magic Tags y Clonacion]]
- [[#Codigos de Barras y NFC - DRM]]
- [[#Xerox Toner Chips - NFC HF]]
- [[#Comandos Proxmark3 para NFC]]
- [[#Herramientas y Software NFC]]
- [[#Seguridad en NFC - Firmas PACK PWD]]
- [[#NFC Forum y Estandares]]
- [[#Proyectos y Casos de Uso Reales]]
- [[#LLCP y SNEP]]
- [[#NFC Tag Types y Common Criteria EAL]]
- [[#Troubleshooting]]

---

## Conceptos Fundamentales de NFC

> [!info] Definicion rapida
> NFC es un conjunto de protocolos que se construyen sobre [[ISO 14443A]] y [[ISO 14443B]]. La mayoria de implementaciones usan 14a.

Estructura jerarquica documentada en discusiones de comunidad:

| Nivel | Concepto | Descripcion |
|-------|----------|-------------|
| Area general | RFID | "Radio Frequency Identification" - area amplia |
| Frecuencia | HF / LF / UHF | HF = 13.56 MHz, LF = 125/134 kHz, UHF = varia por region |
| Estandar comms | ISO 14443A ("14a") | Define comunicacion basica con la tarjeta |
| Protocolos | NFC | Conjunto de protocolos sobre 14a y 14b (mayoritariamente 14a) |

> [!tip] NFC vs Smartcard
> Algunos tags NFC son practicamente un QR code (almacen pasivo), otros son mini-computadoras (JavaCard/SmartCard). El termino "smartcard" se usa para tarjetas que pueden procesar datos (ej: recibir paquete encriptado y devolver texto claro). Ver [[ISO 7816 - Smartcards]].

NFC es un metodo de comunicacion; lo que se hace con los datos en cada extremo depende del sistema.

Las tarjetas de transito suelen tener reconciliacion en backend: aunque se clone la tarjeta, tanto el original como el clon terminan en lista negra.

---

## NDEF - NFC Data Exchange Format

> [!info] Que es NDEF
> NDEF (NFC Data Exchange Format) es el estandar para almacenar datos en tags NFC. Define records con tipo, longitud y payload.

### Estructura de un NDEF Record

```
00 10 D1 01 0C 54 02 65 6E 54 65 73 74 20 31 32
 | | | | ----- --------------------
 | | | | | |
 | | | | | Text: "Test 12"
 | | | | \
 | | | | LANG: "en"
 | | | \
 | | | Payload type "T" (Text)
 | | \
 | | Payload length 12
 | \
 | Type len 1
 |
 FLAGS & TNF
 11010001
 /| | ---.
 / | \ \
 / | \ TNF = 0x01 = well known
MB ME SR
------ --
begin/end well known short record (payload length 1byte)
```

### Compatibilidad iOS vs Android con NDEF

> [!warning] iOS es muy selectivo con NDEF
> Android lee la mayoria de tipos de NDEF sin problemas. iOS solo soporta un subconjunto (principalmente URI/URL). VCards y otros tipos requieren apps de terceros.

Se ha observado que diferentes NDEF records funcionan en Android pero no en iOS. Android admite escribir mas tipos de records en los tags y ofrece mucho mejor soporte. Nativamente, el iPhone solo puede leer records de tipo URL.

Sobre NDEF en iOS:
- Con app: depende de la app
- Sin app: iOS limitado a NDEF con URLs codificadas
- VCARDs: solo soportados nativamente en Android

### Formato NDEF para escribir multiples records (Type 2)

```python
import struct

data = bytearray()
data.append(0x03)
if len(message) < 255:
 data.append(len(message))
else:
 data.append(0xFF)
 data += struct.pack('>H', len(message))
data += message
data.append(0xFE)
```

Donde `message` contiene los records NDEF, el primero con bit MB (Message Begin) activado, el ultimo con bit ME (Message End) activado.

### Comandos NDEF en Proxmark3

| Comando | Descripcion |
|---------|-------------|
| `hf mf ndefformat` | Formatea MIFARE Classic como NDEF |
| `hf mf ndefread` | Lee NDEF de MIFARE Classic |
| `hf mf ndefwrite` | Escribe NDEF en MIFARE Classic |
| `hf mfu ndefread` | Lee NDEF de MFU/NTAG |
| `nfc type4a read` | Lee tag NFC Type 4A (NDEF sobre DESFire) |
| `nfc type2 read` | Lee tag NFC Type 2 |
| `nfc decode` | Decodifica bytes NDEF |
| `hf mf ndefread -f /tmp/foo` | Lee NDEF y guarda en archivo |

### Escribir NDEF via pipeline (libndef + pm3)

```bash
ndef-encode -u "https://example.com" | xxd -ps | sed -En "s/(.*)/hf mf ndefformat; hf mf ndefwrite -p -d \1;hf mf ndefread/p" | ./pm3
```

### Estructura del Capability Container (CC) para Type 4

```
000F10003B00340406E1040EE000FF
```

| Byte | Valor | Significado |
|------|-------|-------------|
| 0x00 | 0x00 | Longitud CC (15 bytes = 0x0F) |
| 0x01 | 0x10 | Version v1.0 |
| 0x02-03 | 0x003B | Max bytes read (59) |
| 0x04-05 | 0x0034 | Max bytes write (52) |

### Terminator NDEF

`case 0xfe` en el parser indica "NDEF Terminator detected" - señal de fin de mensaje NDEF.

### NDEF Magic Number

`E1` en el Capability Container indica "NDEF Magic Number". Version sigue (ej: `10` = v1.0).

### NDEF WiFi Simple Config Record

Tipo MIME: `application/vnd.wfa.wsc`
Contiene credenciales WiFi (SSID, clave, tipo autenticacion, cifrado).

### NDEF en VCARD

El cliente PM3 puede decodificar VCARDs con imagenes. Ejemplo real de tag Type 4 basado en DESFire D40 con contacto completo (nombre, direccion, telefono, email, organizacion).

### Bluetooth Handover NDEF

Datos tipicos: `12 D1 02 04 61 63 01 01 30 00`
Bug reportado: BT MAC address aparece invertido en decoder.

### NDEF Signature

El parser soporta NDEF Signature v1 con RSASSA_PKCS1_v1_5_WITH_SHA_1 (1024).

---

## Tipos de Tags NFC (Type 1 a Type 5)

> [!info] NFC Forum Tag Types
> Los tipos de tag NFC definen como interactuar con NDEF sobre diferentes tecnologias subyacentes.

En discusiones de comunidad se describen los Tag Types como "implementaciones de una interfaz NDEF":

| Tag Type | Protocolo base | Notas |
|----------|---------------|-------|
| Type 1 | Topaz protocol | **OBSOLETO** desde 2023 - puede omitirse en implementaciones conformes |
| Type 2 | Ultralight protocol | Basado en protocolo MFU (NTAG21x, etc.) |
| Type 3 | FeliCa protocol | Ver [[FeliCa]] |
| Type 4 | ISO7816 over ISODEP | Ver [[DESFire]], NTAG424, JavaCards |
| Type 5 | ISO15693 protocol | Ver [[ISO 15693]] |
| "Type MFC" | MIFARE Classic | Propietario de NXP (AN1305). No reconocido por NFC Forum. iPhone y Android lo soportan. |

> [!tip] MIFARE Classic como tag NDEF
> Tanto Pixel como iPhone reconocen tags MIFARE Classic con datos NDEF (URL). NXP lo documenta como "NFC Type Mifare Tag" en AN1305. MIFARE Plus usa retrocompatibilidad MFC.

Se ha reportado una app note de Inside Contactless que usa Picopass como NFC Type 5, pero cuya configuracion emplea 14443b en lugar de 15693. **Estado:** observado en comunidad.

---

## NTAG21x - Familia NTAG213 215 216

### Caracteristicas

| Modelo | Memoria | Paginas |
|--------|---------|---------|
| NTAG210 | 80 bytes | 20 |
| NTAG212 | 128 bytes | 32 |
| NTAG213 | 144 bytes | 45 |
| NTAG215 | 504 bytes | 135 |
| NTAG216 | 888 bytes | 231 |

### PWD y PACK

El par PWD/PACK funciona como proteccion de la tarjeta, pero una vez se captura mediante sniffing la proteccion queda comprometida.

PACK es una forma barata de que el reader pueda autenticar el tag; sin ella se podria falsificar una tarjeta que acepte cualquier PWD. Equivale a una autenticacion mutua barata y de baja seguridad.

### UID Mirroring

Herramienta para automatizar UID/counter mirroring en NDEF en NTAG21x:
- Repo: `https://gitlab.com/bettse/ndef_mirror`
- Permite incluir UID del tag en la URL NDEF de forma unica

### NTAG21x Magic Tags (Gen 1b)

Proxmark3 identifica NTAG215 "Gen 1b" cuando responde a comandos magic. Referencia de codigo: `client/src/cmdhfmfu.c#L1087`.

### Estructura de configuracion (cfg0)

```
cfg0 [131/0x83]: 04 00 00 80
[=] - strong modulation mode disabled
[=] - page 128 and above need authentication
```

Se ha observado que el valor `04` deberia corresponder a strong modulation mode habilitado segun la seccion 8.5.7 (tablas 9 y 11) del datasheet. Los campos MIRROR_CONF y STRG_MOD_EN residen en el byte de configuracion MIRROR. **Estado:** observado en comunidad; discrepancia con el datasheet pendiente de validar.

### Script mfu_magic

```
script run mfu_magic -h
```

Parametros: `-u` (UID), `-t` (tipo a impersonar), `-p` (password), `-a` (pack), `-s` (signature), `-o` (OTP), `-v` (version), `-w` (wipe), `-k` (pwd para wipe), `-c` (leer config).

Tipos disponibles: UL_EV1 48k/128k, NTAG 210/212/213/215/216, NTAG I2C 1K/2K, NTAG I2C 1K/2K PLUS.

### OTP (One Time Programmable)

OTP significa One Time Programmable. Existe trabajo de investigacion que usa tearing para resetear bloques OTP. Ver: SSTIC 2021 - "EEPROM it will all end in tears".

Se ha reportado que no es posible hacer tear-to-reset en el NTAG215: NXP lo aseguro correctamente mediante un OR bit a bit. **Estado:** observado en comunidad.

### Etiquetas NTAG215 falsas/compatibles

En un caso practico, tags NTAG215 comprados online resultaron ser de fabricante no-NXP. Funcionan como NTAG215 pero TagMo falla al escribir Amiibo. **Estado:** observado experimentalmente.

---

## NTAG 424 DNA

> [!info] NTAG 424 DNA - Secure NFC T4T compliant IC
> Tag Type 4 con capacidades criptograficas avanzadas: SUN (Secure Unique Messaging), CMAC, encriptacion. Ver [[DESFire]].

### Personalizacion

- Repo de personalizacion: `https://gitlab.com/bettse/ntag424_personalization`
- Node library para desencriptacion/verificacion CMAC: `https://www.npmjs.com/package/node-sdm`
- Soporte integrado en cliente PM3
- Demo web: `https://my424dna.com/`
- App note clave: `https://www.nxp.com/docs/en/application-note/AN12196.pdf`

### Funcionalidades verificadas

En un caso practico se logro desencriptacion y verificacion funcionando en un servidor web backend, procesando PiccData con UID, read_counter y tag_data. **Estado:** confirmado experimentalmente.

### Reset a factory defaults

En discusiones de comunidad se ha confirmado que es posible resetear el 424 DNA a valores de fabrica. **Estado:** confirmado en comunidad.

### En el mundo real

- **Rolex World Service** usa NTAG 424 DNA como tarjeta de servicio
- **bpost Crypto Stamp** usa NTAG 424 DNA
- Empresas de PACS lo usan para autenticidad de producto

---

## MIFARE Classic y NDEF

Se ha incorporado la posibilidad de formatear NDEF en MIFARE Classic 1K, lo que facilita programar con Android. iOS es mucho mas selectivo.

### Comandos

| Comando | Descripcion |
|---------|-------------|
| `hf mf ndefformat` | Formatea tag MFC como NDEF |
| `hf mf ndefread` | Lee NDEF de MFC |
| `hf mf ndefwrite -p -d <hex>` | Escribe payload NDEF |
| `hf mf ndefread -v` | Lectura detallada con verbose |

### Limitaciones

- iOS no lee info del chip MFC pero SI parsea NDEF records (URLs)
- Android puede leer chip info + NDEF
- `nfc-mfclassic` (libnfc): usuarios reportan problemas de escritura (2021-04-24)

### Contraseñas NDEF en MFC

Se ha observado que la app "NFC Tools", al poner password en un MFC formateado como NDEF, establece las Key B de los sectores NDEF a `{primeros 4 bytes de md5(password)} 42 42`. **Estado:** observado experimentalmente.

---

## MIFARE DESFire y NDEF

Actualmente es sencillo escribir NDEF en DESFire, segun la documentacion de referencia.

### Ejemplo de escritura NDEF en DESFire

```
hf mfdes createapp --aid 000001 --fid E110 --ks1 0F --ks2 01 --dfhex D2760000850101
hf mfdes createfile --aid 000001 --fid 01 --isofid E103 --amode plain --size 00001D --rrights free --wrights free -m plain
hf mfdes write --aid 000001 --fid 01 -d 001D20010000FF0406E104030000000506E105008082830F044C01059B
```

> [!tip] No necesitas DESFire 32K
> El tamano mas pequeno funciona bien para NDEF. Para VCARD con foto, mejor usar link a servidor.

Una practica recomendada en comunidad es usar un enlace a un archivo VCARD alojado en servidor propio (permite calidad de foto ilimitada) y almacenar solo el NDEF URL en un tag muy barato.

---

## FeliCa y NDEF (Type 3)

En un caso practico se documento que los auriculares Sony WH-1000XM4 incluyen un tag FeliCa con mensajes NDEF para Bluetooth pairing. El modelo WH-1000XM5 elimino el NFC.

Comando relevante: `hf felica litedump` (lee datos raw, sin parsing NDEF).

---

## Apple MagSafe NFC - Investigacion y Spoofing

> [!info] Descubrimiento principal
> Los accesorios MagSafe legítimos usan un WUPA custom (0x7A en lugar de 0x52) para anti-colision. Los fake no responden a 0x7A.

### WUPA custom de MagSafe

El iPhone envia comandos 0x7A, 0x7B, 0x7C, 0x7D ademas del WUPA estandar.

Se ha observado que los accesorios MagSafe "fake" no responden al 0x7A; solo lo hacen los legitimos. **Estado:** observado experimentalmente.

### Comandos PM3 para MagSafe

```bash
# Activar polling MagSafe en 14a raw
hf 14a raw --mag -ak -b 7 7a

# Reader con MagSafe
hf 14a reader --mag

# Sniff legítimo
hf 14a raw --mag -sck 0200a4040007d2760000850101

# APDUs para leer CC MagSafe
hf 14a apdu -sk 00a4040007d2760000850101
hf 14a apdu -k 00a4000c02e103
hf 14a apdu -k 00b000000f
hf 14a apdu 00b0000f0e
```

### Capability Container por color de accesorio

Los ultimos 4 bytes del CC (29 bytes) codifican tipo y color:

| Accesorio | CC (hex) |
|-----------|----------|
| Orange Leather Case 12 Pro Max | `001D20010000FF0406E104030000000506E105008082830F044C01059B` |
| Black Leather Case 12 Mini | `001D20010000FF0406E104030000000506E105008082830F044C01019F` |
| White Case | `001D20010000FF0406E104030000000506E105008082830F0453010396` |
| Black Case | `001D20010000FF0406E104030000000506E105008082830F0453010198` |
| Blue Leather Wallet | `001D20010000FF0406E104030000000506E105008082830F0457030390` |
| Black Leather Wallet | `001D20010000FF0406E104030000000506E105008082830F0457030192` |

### Spoofing exitoso en DESFire y NTAG424

En un caso practico se construyo un accesorio MagSafe "fake" con un tag DESFire y funciono perfectamente. Tambien se escribio el CC en un NTAG424 con exito; el placement (posicion fisica) resulta muy critico. **Estado:** confirmado experimentalmente.

> [!warning] Detonacion magnetica
> El NFC trasero del iPhone solo se activa cuando detecta el anillo magnetico MagSafe. Se puede activar con iman neodimio.

### MagSafe con DESFire EV1

Se creo app NDEF con CC MagSafe en DESFire EV1. La animacion aparece al **desconectar** la wallet, no al conectar.

Comandos para crear app NDEF MagSafe en DESFire:
```bash
hf mfdes createapp --aid 000001 --fid E110 --ks1 0F --ks2 01 --dfhex D2760000850101
hf mfdes createfile --aid 000001 --fid 01 --isofid E103 --amode plain --size 00001D --rrights free --wrights free -m plain
hf mfdes write --aid 000001 --fid 01 -d 001D20010000FF0406E104030000000506E105008082830F044C01059B
```

### MagSafe Wallet con FindMy

Se ha observado que la MagSafe Wallet con FindMy randomiza el UID, con transmision bidireccional y datos diferentes cada vez. La parte que dispara la animacion permanece estatica. **Estado:** observado experimentalmente.

### Soporte PM3

Se añadio la opcion de polling MagSafe a `14a raw` y `14a reader`.

---

## Apple VAS - Value Added Service

> [!info] VAS es un protocolo propietario de Apple
> El reader envia WUPA buscando dispositivos. Cuando iPhone se acerca, el reader envia pass type identifiers. Si hay match, el phone muestra el pass. Si usuario confirma, se transmite payload encriptado.

### Comandos para interactuar con VAS

```bash
hf 14a raw -akc 6a 01 00 00 04
emv select -skat 4f53452e5641532e3031
hf 14a apdu -td 80 ca 01 01 36 9f 22 02 01 00 9f 25 20 ...
```

El primer comando es la secuencia ECP (Enhanced Contactless Polling) que provoca que el phone responda incluso bloqueado. El segundo hace WUPA y selecciona la app VAS. El tercero envia el APDU.

> [!warning] Sniffing VAS
> Las trazas capturadas solo mostraban mensajes del reader, no del phone. El posicionamiento del PM3 es critico.

---

## Apple ECP - Enhanced Contactless Polling

Existe una app de kormax que muestra frames en modo observador y permite capturar ECP frames.

Android dispone de `android.nfc.cardemulation.PollingFrame` para interactuar con esto.

---

## iOS vs Android - Limitaciones NFC

| Aspecto | iOS | Android |
|---------|-----|---------|
| Lectura NDEF nativa | Solo URLs | Multiples tipos |
| VCARD nativo | No | Si |
| Lectura MFC chip info | No | Si |
| NDEF en MFC | Parsea URL pero no muestra info | Lee todo |
| Background tag reading | Si (desde iPhone XS) | Si |
| Escritura NDEF | Con apps de terceros | Nativo + apps |
| Emulacion tag | Limitado (Apple Pay, Wallet) | HCE limitado |
| Antena NFC | Esquina superior (pequena) | Mitad trasera (grande) |
| CoreNFC developer access | Limitado | Mas abierto |

Los iPhones leen NFC de forma continua sin app: si un tag NFC contiene una URL, tanto iPhone como Android la leen sin app y abren el website. Ver: `https://developer.apple.com/documentation/corenfc/adding_support_for_background_tag_reading`

iOS puede hacer HCE; por ejemplo, Assa Abloy tiene una app para hoteles que envia la llave al telefono.

Se ha señalado que CoreNFC en iOS es algo limitado y que ni siquiera se ha añadido soporte para el Watch. **Estado:** observado en comunidad.

---

## UID - Unique Identifier

> [!warning] UID no es seguro para control de acceso
> El UID puede ser falsificado facilmente con magic tags. Algunas tarjetas soportan UID random para proteccion de privacidad (pasaportes, tarjetas de transito).

Se ha planteado la idea de usar tarjetas de credito como "llave" para habitaciones de hotel via UID.

Observaciones de comunidad al respecto:
- Las credit cards con NUID (dynamic UID) son problematicas para este uso
- Un UID de 4 bytes puede ser brute-forceado
- El brute force se simplifica reduciendo a 3 bytes si se conoce el issuer
- El UID no debe usarse para control de acceso
- Usar el UID para acceso fisico es comparable a usar un SSN como identificacion

**Transito**: las tarjetas de transito pueden usar random UID.

### UIDs en Samsung Smart Watch

Se ha observado que el Samsung Smart Watch emite un rolling UID. No es un tag real, sino una emulacion de Google Wallet que randomiza los UIDs de las credenciales EMV; se accede via AID, no por UID. **Estado:** observado experimentalmente.

---

## Antenas NFC - Rango Distancia Acoplamiento

> [!info] NFC = "Near" Field Communication
> Distancia tipica: menos de 5 cm para ISO 14443. Wikipedia: "4 cm (1.57 in) or less".

### Factores que afectan el rango

El rango depende del tamano de las bobinas: un keyfob o implant nunca alcanzara 8 cm, mientras que un tag con bobina grande bien sintonizada si puede.

- Tamano de bobina del tag (mayor = mejor)
- Tamano de bobina del reader
- Calidad del tag (NXP genuine > magic tags)
- Form factor (CR80 card > fob > capsule)
- Distancia optima (demasiado cerca puede ser problematico)

### HF Tune para medir acoplamiento

```bash
hf tune
```

Voltaje mas bajo = mejor acoplamiento. Pero demasiado bajo puede indicar sobrecarga.

En un caso practico, un tag NFC-B no fue detectado por el PM3 Easy: `hf tune` mostraba solo 13 V de drop frente a 10-11 V con otros tags. Solucion: mover el tag y probar diferentes posiciones. **Estado:** observado experimentalmente.

> [!tip] "Spoon" trick para PM3 Easy
> Buscar "spoon" para un truco que ayuda al antenna del PM3 Easy a comunicar con tags en formato capsula/carkey.

### Extender rango NFC

Pregunta sobre extender rango del emulador NFC del Flipper:
- Coils externos (patch antenna)
- Bose iClass sticker coils funcionan bien
- Enamelled wire con 5 loops
- Premade NFC tag coils conectadas con cable
- Trial and error - "black magic"

### NFC Forum "Release 15"

El NFC Forum anuncia "Release 15", que supuestamente mejora el rango de 5 mm a 20 mm. Una hipotesis es que se trate de la estandarizacion de features propietarios como DPC gears para readers y LPCD assist para tags. **Estado:** hipotesis tecnica.

- DPC = reader mide caracteristicas del entorno via antenna y cambia entre multiples "engranajes" de TX/RX power segun necesidad.

### Rango maximo teorico

Sobre si se puede extender el rango del Proxmark para ISO 14443: no es facil. Un MFC1K alcanza un maximo de ~4 cm con un PM3 Easy stock.

Referencia de antenna large: `https://electronics.stackexchange.com/questions/154295/nfc-reader-long-range-antenna`

Como caso real de despliegue, Vigik tuvo que instalar en edificios antiguos con la coil detras de marmol. Para cumplir las specs, doblaron la coil en forma de 8: asi la potencia en el centro siempre es 0 y pueden aumentar la potencia manteniendo el cumplimiento.

---

## NFC sobre Metal - Interferencias y Soluciones

> [!warning] Metal y NFC no son compatibles directamente
> El metal interfiere con el campo electromagnetico NFC. Se necesita ferrite o copolimero como aislante.

Conviene elegir un metal que no contenga ferrita/hierro; el aluminio es una buena opcion.

### Soluciones

| Solucion | Efectividad | Notas |
|----------|-------------|-------|
| Ferrite backing | Reduce potencia ~50% | "Anti-metal" tags |
| Copolymer (PVC/PETG/superglue) | Funciona bien | Capa fina entre metal y tag |
| Aluminio en vez de acero | Bueno | No contiene hierro |
| Metal al LADO del chip (no debajo) | Funciona bien | Verificado |
| Sin metal | Optimo | Obvio |

Se puede usar NFC sobre metal con un respaldo de copolimero entre el metal y el tag (ej: una pieza delgada de PVC/PETG/superglue). Mantener el metal al lado, pero no debajo, del chip funciona perfectamente sin necesidad de tags anti-metal.

### Tamano de antena

Como regla general, mas grande es mejor: antenas de 50x80 mm (tamano tarjeta) > 40x40 > 30x30 > 20x20.

---

## Sniffing y Analisis de Trafico NFC

### Comandos de sniffing

| Comando | Descripcion |
|---------|-------------|
| `hf 14a sniff` | Sniff trafico ISO 14443A |
| `hf 14a sniff -c` | Sniff con trigger (no logging hasta primer dato del tag) |
| `hf 14b sniff` | Sniff trafico ISO 14443B |
| `hf 14a list` | Muestra trace capturado |
| `hf 14b list` | Muestra trace 14b capturado |
| `data plot` | Visualiza datos capturados |
| `trace save` | Guarda trace a archivo |

### Tecnicas de sniffing

Para sniffing entre reader y tag: colocar el PM3 contra el reader, iniciar el sniff y luego acercar el telefono.

> [!tip] Sniffing phones
> Los phones son dispositivos multifuncion que constantemente leen tags, responden a readers, etc. El sniffing contra un phone requiere filtrar mucho ruido.

En un caso practico se observo que la LG Washing Machine usa FeliCa; el PM3 reconoce el phone como FeliCa + 14a + 14b.

Una tecnica de campo documentada: situar tarjeta y PM3 juntos, presentarlos al reader y, si el reader tiene un campo fuerte, probar con un trigger mas alto.

### Tearing attack

El tearing seria el equivalente al voltage glitching aplicado a NFC: apagar el campo durante una operacion de escritura.

Referencia: SSTIC 2021 - "EEPROM it will all end in tears"

---

## Magic Tags y Clonacion

### Tipos de magic tags

| Tipo | Descripcion |
|------|-------------|
| Gen1 / Gen1a | Comandos magic de escritura directa |
| Gen2 / CUID | UID changeable, compatible con mas readers |
| GDMIC / USCUID | Mas avanzados, mejores contra deteccion |
| Magic NTAG | NTAG con UID modificable |

### Script mfu_magic para NTAG

```
script run mfu_magic -u 04112233445566 # Set UID
script run mfu_magic -w # Wipe tag
script run mfu_magic -w -k ffffffff # Wipe tag con password
script run mfu_magic -c # Read magic config
script run mfu_magic -t 5 # Impersonar NTAG213
```

### Rings con NFC

Un anillo NTAG216 no puede emular MIFARE Classic; los NTAG no emulan MFC. Solucion: el magic MFC ring de Dangerous Things (Gen2, UID de 4 bytes).

### Phones y emulacion

Los phones generalmente no pueden emular CSNs arbitrarios: el firmware fuerza el bit de random UID a 1. **Estado:** observado en comunidad.

---

## Codigos de Barras y NFC - DRM

En un caso practico se escribio un string de exploit log4shell en un tag NFC. La hipotesis es que readers que procesan texto arbitrario podrian ser vulnerables. **Estado:** hipotesis tecnica; pendiente de validar.

Ver [[DRM en consumibles RFID]] y [[Codigos de barras y Digimarc]].

---

## Xerox Toner Chips - NFC HF

Los chips de toner Xerox usan NFC HF (13.56 MHz). Comandos PM3:

| Comando | Descripcion |
|---------|-------------|
| `hf xerox info` | Lee info del chip Xerox |
| `hf xerox dump` | Dumpea memoria del chip |

Datos encontrados: tipo (drum/toner), color (CMYK), tasa de cobertura, serial number. Los chips compatibles (no-OEM) son mas dificiles de leer.

El sniffing pasivo no altera las comunicaciones: se puede sniffear entre el reader de la impresora y el chip de toner sin afectar la operacion.

Bloques secretos/encriptados: 28-33 y 38-47, con datos de configuracion.

Ver [[DRM en consumibles RFID]].

---

## Comandos Proxmark3 para NFC

### Comandos principales

| Comando | Parametro | Descripcion |
|---------|-----------|-------------|
| `hf search` | | Busca tags HF conocidos |
| `hf 14a info` | | Info detallada de tag 14a |
| `hf 14a reader` | `--mag` | Reader con polling MagSafe |
| `hf 14a raw` | `-ak -b 7 7a` | Raw command con opciones |
| `hf 14a raw` | `--mag -sck` | Raw con MagSafe |
| `hf 14a apdu` | `-sk`, `-k`, `-td` | Enviar APDUs |
| `hf 14a sniff` | `-c` | Sniff con trigger |
| `hf 14a list` | | Ver trace capturado |
| `hf 14b info` | | Info tag 14b |
| `hf 14b list` | | Ver trace 14b |
| `hf tune` | | Medir acoplamiento (voltaje) |
| `hf mfu dump` | | Dumpear MFU/NTAG |
| `hf mfu info` | | Info MFU/NTAG |
| `hf mf autopwn` | | Ataque automatico MFC |
| `hf mf dump` | | Dumper MFC |
| `hf mf ndefformat` | | Formatear MFC como NDEF |
| `hf mf ndefread` | `-v`, `-f <file>` | Leer NDEF de MFC |
| `hf mf ndefwrite` | `-p -d <hex>` | Escribir NDEF en MFC |
| `hf mfdes createapp` | `--aid`, `--fid`, `--ks1`, `--ks2` | Crear app DESFire |
| `hf mfdes createfile` | `--aid`, `--fid`, `--isofid`, `--size` | Crear archivo DESFire |
| `hf mfdes write` | `--aid`, `--fid`, `-d <hex>` | Escribir en DESFire |
| `hf ntag424 info` | | Info NTAG424 |
| `hf xerox info` | | Info chip Xerox |
| `hf xerox dump` | | Dumper chip Xerox |
| `nfc type4a read` | | Leer tag NFC Type 4 |
| `nfc type2 read` | | Leer tag NFC Type 2 |
| `nfc decode` | | Decodificar bytes NDEF |
| `ana chksum` | `-d <hex> -m ff -v` | Analizar checksums |
| `data diff` | | Comparar archivos binarios |
| `script run mfu_magic` | `-h` | Script magic NTAG |

### Comandos de analisis

| Comando | Descripcion |
|---------|-------------|
| `data plot` | Visualizar datos |
| `data modulation` | Detectar modulacion |
| `data rawdemod --fs` | Demodular FSK2 |
| `data load -f <file>` | Cargar archivo |
| `data save -f <file>` | Guardar datos |
| `trace save -f <file>` | Guardar trace |
| `hw tune` | Medir antenas LF/HF |

---

## Herramientas y Software NFC

### Readers

| Herramienta | Tipo | Notas |
|-------------|------|-------|
| Proxmark3 RDV4/Easy | Research | Tool completo |
| ACR122U | General | PCSC, libnfc. Drivers en `ifd-acsccid.bundle` |
| DL533N | General | PCSC |
| Flipper Zero | Consumer | Limitado vs PM3 |
| Chameleon Ultra | Consumer | Bueno para MFC |
| HunterCat NFC | Portable | By Electronic Cats |

### Software

| Software | Plataforma | Uso |
|----------|-----------|-----|
| MCT (Mifare Classic Tool) | Android | Key discovery, dump MFC |
| NXP TagInfo | Android/iOS | Identificar tags |
| NFC Tools (Wakdev) | Android/iOS/Desktop | Leer/escribir NDEF |
| 010 Editor | Desktop | Editor hex con templates MFC |
| HxD | Desktop | Editor hex |
| vbindiff | Desktop | Diff binario |
| WinMerge | Desktop | Diff visual |
| libnfc | Linux | Library para readers |
| nfcpy | Python | Library NFC |
| ndeftool | Python | Generar NDEF |
| metrodroid | Desktop | Decodificar tarjetas transito |
| mfdread | Desktop | Visualizador dumps MFC |
| GlobalPlatform Pro | Desktop | Gestionar JavaCards |
| JCOP Tools | Desktop | Desarrollo JavaCards |

### Firmware PM3

```bash
pm3-flash-all # Flashear todo (puede fallar)
pm3-flash-bootrom && pm3-flash-fullimage # Flashear individualmente
```

Recomendacion practica: flashear individualmente, primero bootrom y despues fullimage.

---

## Seguridad en NFC - Firmas PACK PWD

### Tag Signatures

Si la firma es un UID firmado por NXP, es estatica y puede reproducirse (replay) igual que cualquier otro valor de la tarjeta.

> [!info] EC Signatures en NTAG
> Previene fabricantes chinos de hacer miles con UIDs unicos. No valida si una tarjeta individual es de descendencia legitima.

### Side Channel Attacks

El DESFire original permitia extraer la key mientras se transferia a memoria; esto se corrigio con el EV1.

Referencia: `https://www.iacr.org/archive/ches2011/69170208/69170208.pdf`

Hardware necesario: osciloscopio decente (~$1k USD), ChipWhisperer.

---

## NFC Forum y Estandares

### Documentos NFC Forum

- Digital Protocol Technical Specification 2.3: $600 USD
- Type 4 Tag spec: publico en `https://nfc-forum.org/uploads/specifications/97-NFCForum-TS-T4T-1.2.pdf`
- SNEP spec y LLCP spec: disponibles via libgen/google (busca `filetype:pdf`)

Se ha documentado en comunidad que, ante la falta de acceso a la documentacion NFC, algunos investigadores se unieron al NFC Forum como Associate member, obteniendo asi acceso completo a todos los documentos.

### Tipos NFC y Common Criteria

Una duda abierta planteada es por que no existen tags NFC Type 2 certificados EAL4.

Observaciones de comunidad al respecto:
- Los Type 2 no suelen tener crypto, por lo que tiene sentido que los criterios de seguridad no apliquen a chips sin features de seguridad.
- Los Type 2 son memoria plana optimizada para costo. Los Type 4 pueden tener multiples aplicaciones y files, un command set mas complejo y son compatibles con instrucciones estandar de autenticacion/encriptacion. Excepciones: NTAG223/224 (Type 2 con encriptacion) y ST25TA (Type 4 simple).

---

## Proyectos y Casos de Uso Reales

### Beryl Bike (Manchester, UK)

Bicicletas compartidas con tag NFC en la bici; se activa haciendo tap con el phone.

### Huawei Router con NFC

El router Huawei incorpora un tag Fudan JCOP que emula NDEF Type 4 para WiFi pairing y contiene las credenciales WiFi.

### Sony Headphones WH-1000XM4

Tag FeliCa con NDEF para Bluetooth pairing. El modelo XM5 elimino el NFC.

### Mitte Home (Water filter)

Dispensador de agua con NFC DRM en los cartuchos. La empresa quebro, dejando el dispositivo inutil. Ver [[DRM en consumibles RFID]].

### Bixi Bikes (Montreal)

Llave NFC-B (probablemente CryptoRF) para desbloquear bicicletas. No soportada por PM3.

### ePassport / eID

App AusweisApp2 (open source) para lectura del eID aleman. Ver [[ePassport]].

### Dog Tags (Clever Collar Company)

Tags NFC en collares de perro con URLs unicas. Usan UID mirroring para garantizar unicidad.

### Coffee Stamp (bpost Crypto Stamp)

Stamp con NTAG 424 DNA. `https://www.bpost.be/en/cryptostamp`

### PACS con NFC

Caso reportado de una gran empresa que lanza un sistema PACS con NTAG216 en un colgador de pared que redirige a un website con los residentes del edificio para video acceso.

---

## LLCP y SNEP

Se ha señalado que hay muy poca informacion accesible sobre LLCP y SNEP. nfcpy y el codigo antiguo de AOSP resultan clave como fuentes, ya que los estandares estan tras paywall y no se han vuelto a publicar.

Especificaciones compartidas:
- NFC Forum SNEP Technical Specification 2011
- Logical Link Control Protocol (LLCP) spec

Encontrados en libgen y Google con `filetype:pdf`.

---

## NFC Tag Types y Common Criteria

Ver seccion [[#NFC Forum y Estandares]] arriba.

---

## Troubleshooting

### Tabla de Problemas y Soluciones

| Problema                                           | Solucion                                                                                                                    |
| -------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| `hf sniff` no muestra datos                        | Usar `hf 14a sniff` o `hf 14b sniff` en vez de `hf sniff`                                                                   |
| Tag no detectado por PM3 pero si por Flipper/phone | Mover tag a diferentes posiciones, buscar voltaje mas bajo con `hf tune`. Probar debajo del PM3 (antena HF en PCB inferior) |
| NFC-B tag no leido                                 | Verificar si es CryptoRF (no soportado por PM3)                                                                             |
| Magic MFC dump falla                               | Pull latest firmware - fix en `cmdhfmf.c`                                                                                   |
| `hf mfu magicwrite` falla                          | Password se convierte en "00"                                                                                               |
| NTAG215 Amazon falsos                              | TagMo falla - chips no-NXP                                                                                                  |
| NFC tag no lee en iPhone                           | iOS muy limitado. Usar solo URL NDEF. Tag info con NXP TagInfo                                                              |
| NDEF lee mal en MFC                                | iOS no lee chip info de MFC. Solo parsea NDEF URL                                                                           |
| NTAG215 tag con RC522 da AUTH ERROR                | Verificar password en chip con NXP TagInfo                                                                                  |
| Valor no encontrado en dump MFC                    | Usar 010 Editor con template MFC, comparar dumps before/after. Balance suele ser integer (ej: 157.95 = 15795)               |
| Phone no emula MFC                                 | Android firmware fuerza random UID. Phones no pueden emular MFC. Solucion: magic MFC tag (CUID) pegado al case              |
| NFC sticker en metal no funciona                   | Usar ferrite backing o copolymer. Mantener metal al lado no debajo                                                          |
| NTAG424 `hf ntag424 info` falla                    | Verificar si selecciono app correcta. Formatear como NDEF Type 4 primero                                                    |
| Xerox chip no lee                                  | Buscar posicion con voltaje mas bajo. Compatible chips son mas dificiles                                                    |
| `ndefread` no guarda archivo                       | Usar `-f /ruta/completa` sin extension. Archivos se guardan automaticamente                                                 |
| ACR122U en Linux - "card inserted" sin tarjeta     | Parar pcscd. Configurar `/etc/nfc/libnfc.conf`. Raise log level                                                             |
| `.nfc` a `.bin` para PM3                           | PM3 soporta algunos formatos Flipper. O usar HxD para copiar hex y guardar como binary                                      |
| NDEF format no soportado en iOS                    | Codificar como URL. Usar `ndef_mirror` para incluir UID                                                                     |
| Xerox chip "No known tags found"                   | Mover PM3 alrededor para mejor acoplamiento. Usar `hf tune`                                                                 |
| NTAG215 password protegido - clonar                | Sniff pwd con reader (`hf 14a sniff`), luego escribir en magic tag                                                          |
| Faba tag (storyteller) no reconocido tras clonar   | UID probablemente critico. Chip no es NXP (UID 8B...). Emulacion parcial falla                                              |

### Decodificacion de dumps MFC

Guia practica:
1. Usar MCT para decodificar value blocks
2. Usar 010 Editor con template MFC
3. Comparar dumps binarios con diff
4. Balance casi siempre almacenado como integer (no float)
5. Buscar patrones: directo, BCD, ASCII, mixto

Herramientas: `mfdread` (visualizador), `metrodroid` (transit cards).

Se ha observado que los datos de la tarjeta Troika tienen un offset de byte que complica la busqueda en el editor hex. **Estado:** observado en comunidad.

> [!tip] Recomendacion para reversal
> - Tomar dumps de la MISMA tarjeta antes y despues de transaccion
> - Anotar TODOS los metadatos (balance, fecha, numero de tarjeta)
> - Los datos pueden estar encriptados con UID como clave
> - Usar `ana chksum` en PM3 para analizar checksums

---

## Recursos Externos

- [NXP NTAG213/215/216 Datasheet](https://www.nxp.com/docs/en/data-sheet/NTAG213_215_216.pdf)
- [NTAG 424 DNA AN12196](https://www.nxp.com/docs/en/application-note/AN12196.pdf)
- [NFC Forum Specifications](https://nfc-forum.org/build/specifications)
- [Type 4 Tag Spec (publico)](https://nfc-forum.org/uploads/specifications/97-NFCForum-TS-T4T-1.2.pdf)
- [NXP AN1305 - NFC Type Mifare Tag](https://www.nxp.com/docs/en/application-note/AN1305.pdf)
- [Metrodroid - Transit card decoder](https://github.com/metrodroid/metrodroid)
- [mfdread - Dump visualizer](https://github.com/zhovner/mfdread)
- [ndef_mirror - UID mirroring](https://gitlab.com/bettse/ndef_mirror)
- [ntag424_personalization](https://gitlab.com/bettse/ntag424_personalization)
- [node-sdm - NTAG424 SDM library](https://www.npmjs.com/package/node-sdm)
- [my424dna.com - NTAG424 demo](https://my424dna.com/)
- [Proxmark3 Files/Docs](http://www.proxmark.org/files/Documents/)
- [Flipper Zero RFID Guide](https://docs.flipper.net/rfid)
- [IKARUS - Student card analysis (GPN13)](https://entropia.de/images/6/68/Studentenausweis-analyse-und-hacks.pdf)
- [SSTIC2021 - EEPROM Tearing](http://www.proxmark.org/files/Documents/SSTIC2021-Article-eeprom_it_will_all_end_in_tears-herrmann_teuwen.pdf)
- [DESFire Side Channel Attack (CHES2011)](https://www.iacr.org/archive/ches2011/69170208/69170208.pdf)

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
- [[ePassport]]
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
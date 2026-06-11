---
title: "RFID en transporte publico"
aliases:
 - Public Transport RFID
 - Transit Cards RFID
 - #public-transport
 - Tarjetas de Transporte RFID
tags:
 - transport
 - transit
 - CIPURSE
 - MIFARE
 - Calypso
 - FeliCa
 - EMV
 - DESFire
 - OMNY
 - OV-chipkaart
 - Proxmark3
date: 2026-06-08
---

# RFID en transporte publico

> [!warning] Uso responsable
> Esta nota documenta investigación defensiva sobre sistemas RFID/NFC, stored value, DRM y modelos de amenaza. No debe usarse para manipular saldos, evadir pagos, clonar credenciales de terceros ni obtener beneficio económico. Las pruebas deben realizarse solo con material propio, laboratorio o autorización explícita.

---

## Tabla de Contenidos

- [[#1. Sistemas de Transporte por Tecnologia]]
- [[#2. JavaCard Transit Cards]]
- [[#3. Netherlands - OV-chipkaart y OV-pas]]
- [[#4. Taiwan - iCash, EasyCard, SuperCard]]
- [[#5. CIPURSE - Hola Barcelona]]
- [[#6. MIFARE Ultralight C - UTA FARE-PAY y OMNY Tickets]]
- [[#7. MARTA Breeze (Better Breeze)]]
- [[#8. OMNY - New York MTA]]
- [[#9. Australia - Go Card (SEQ) y Opal (SYD)]]
- [[#10. Japan Rail IC Cards y FeliCa (Octopus)]]
- [[#11. Consorcio de Andalucia (Seville)]]
- [[#12. Montreal STM / OPUS (Calypso)]]
- [[#13. Metrodroid y Metroflip]]
- [[#14. INIT PROXmobil3 (Descommissioned Readers)]]
- [[#15. PTDex y Transit Card Databases]]
- [[#16. Touch n Go (Malaysia)]]
- [[#17. Transit Card Vendors y AIDs]]
- [[#18. Ventra / Chicago (Replay Attacks)]]
- [[#19. Charlie Card / CharlieCard (MBTA Boston)]]
- [[#20. Otros Sistemas Mencionados]]
- [[#21. Comandos Proxmark3 Referenciados]]
- [[#22. Troubleshooting]]

---

## 1. Sistemas de Transporte por Tecnologia

### Resumen de tecnologias identificadas

| Sistema | Ciudad/Pais | Tecnologia | Notas |
|---------|-------------|------------|-------|
| OV-chipkaart / OV-pas | Paises Bajos | EMV (Mastercard, custom AID) / JavaCard (antigua, 14443-3B') | Backend corre consistency checks semanales; flag de baneo en la tarjeta |
| iCash 2.0 | Taiwan | MIFARE DESFire | AID `168711`, solo PICC AID visible sin auth |
| EasyCard / SuperCard | Taiwan | JavaCard | Contactless-only |
| T-Money | Corea del Sur | DESFire / JavaCard (EZL) | EZL menos comun |
| Hola Barcelona | Barcelona, Espana | CIPURSE / ISO14443-4 | Autenticacion mutua con GET CHALLENGE + AUTHENTICATE |
| UTA FARE-PAY | Utah, USA | MIFARE Ultralight C | Default 3DES key, solo verifica UID |
| MARTA Breeze (Better Breeze) | Atlanta, USA | EMV white-label | 14 anos de expiracion, label "MARTA Breeze" |
| MARTA Breeze Ticket | Atlanta, USA | MIFARE Ultralight C (?) | En transicion |
| OMNY Card | New York, USA | DESFire EV2 + EMV white-label | AID `0000F0` en DESFire; EMV para open-loop |
| OMNY Ticket (disposable) | New York, USA | MIFARE Ultralight C | Auth0 Page 14, key no default, lock bits activos |
| Go Card (SEQ) | Brisbane, AUS | MIFARE Classic / EV1 | KDF diversificado, prefix GD/AK/AB indica variante |
| Opal | Sydney, AUS | DESFire | INIT suministrara readers actualizados para account-based ticketing |
| SL Access (Green) | Suecia | JavaCard | Aun en uso; app con QR como alternativa |
| Suica / ICOCA / etc. | Japon | FeliCa | Varias generaciones RC-S962, RC-SA00/1, SD2 |
| Octopus | Hong Kong | FeliCa | Gen 1A (8 digitos), Gen 1B (8(1) digitos), on-loan rainbow |
| OPUS (STM) | Montreal, Canada | Calypso / ISO14443-B | No clonable; Metrodroid puede parsear |
| Consorcio Andalucia | Sevilla, Espana | MIFARE Classic 1K | Value Blocks en Sector 9, MAC/custom checksum |
| Touch n Go (Prism Light) | Malasia | MIFARE Plus (EV2?) | No leible con Proxmark3 |
| Charlie Card / CharlieCard | Boston, USA | MIFARE Classic / Nuevo en beta | Transicion a nueva tarjeta |
| Charlie Ticket (temporal) | Boston, USA | Paper card, tecnologia por confirmar | - |
| Renfe TSC | Cataluna, Espana | CIPURSE | Writeup detallado compartido |
| PRESTO | Toronto, Canada | DESFire | Posible migracion a masabi justride |
| BKK Rabbit | Bangkok, Tailandia | DESFire (EV3?) | Transicion a EMV open-loop |
| Ventra | Chicago, USA | MIFARE Ultralight | Susceptible a replay attacks |
| Metro Q / RideMETRO | Houston, USA | MIFARE Classic -> Nuevo sistema | INIT readers con shell rojo |
| CapMetro | Austin, USA | Por confirmar | - |
| TAP | Los Angeles, USA | DESFire | Ediciones conmemorativas FIFA FWC26 |
| Myki | Melbourne, AUS | MIFARE Classic | Abloy Protec2 CLIQ en readers |

---

## 2. JavaCard Transit Cards

> [!info] JavaCard en transporte publico
> Las JavaCard transit cards son relativamente poco comunes. Se identificaron en Wellington (NZ, WLG), Taipei (TPE), Suecia (SL Access), Corea del Sur (EZL), y Paises Bajos (antigua OV-chipkaart).

- **Corea del Sur**: EZL card es JavaCard (contactless-only), menos comun que T-Money. Disponible en convenience stores con chip sticker cubierto.
- **Taipei**: SuperCard / EasyCard son JavaCard. iCash es DESFire.
- **Suecia**: SL Access green cards aun en uso, aunque app con QR dinamico es preferido por muchos.
- **Paises Bajos**: Nueva OV-pas corre EMV en JavaCard antigua con 3DES secure channel.

> [!tip] Recomendacion
> Para escanear estas tarjetas, usar NFC TagInfo by NXP en Android y/o Proxmark3 / Flipper Zero.

---

## 3. Netherlands - OV-chipkaart y OV-pas

### OV-chipkaart (antigua)

- Tecnologia: ISO14443-3B' (version mas antigua, purple/lavender)
- EMV con custom AID `A0000007800007` (no en registro EMVCo)
- Trans Link Systems B.V. es la unica entidad registrada como EMV transit system
- **Flag de baneo**: La tarjeta tiene un flag que readers oficiales pueden setear. Metrodroid/Metroflip lee este flag.
- **Backend behavior**: El backend actualiza toda su info desde la tarjeta, pero ejecuta consistency checks periodicos (posiblemente semanales) y banea la tarjeta si fallan.

> [!warning] Experimentacion con backend
> En un caso practico se determino que experimentar con el backend de OV-chipkaart resulta en ban de la tarjeta. El backend corre consistency checks regulares. **Estado:** observado en comunidad.

- Metrodroid puede parsear dumps usando script de conversion:
 - Script: `https://github.com/metrodroid/metrodroid/blob/master/extra/mfcdump_convert.py`
 - Conversion a formato `json-keys`
 - Asocia cada key a un sector, keyset asociado a UID
 - Especialmente lento para MFC 4K si no se usa este formato

### OV-pas (nueva, 2026)

- Precio: EUR 6
- Tiene muesca (notch) fisica
- Texto personalizado obligatorio (minimo 1 linea)
- Tecnologia: EMV tipo Mastercard con root certificate desconocido (no los usuales de bancos)
- Corre en JavaCard antigua con 3DES secure channel

> [!todo] Imagen pendiente
> Capturas de NFC TagInfo de la nueva OV-pas mostrando el tipo EMV Mastercard, el root certificate no bancario y el comportamiento del secure channel 3DES. Sustituir por material propio, autorizado o diagrama redibujado antes de publicar.

---

## 4. Taiwan - iCash, EasyCard, SuperCard

### iCash 2.0 (DESFire)

- **Tecnologia**: MIFARE DESFire
- **AID**: `168711` (descubierto via sniffing comunicacion app iCash Pay)
- **Problema**: `hf mfdes lsapp --no-auth` muestra 0 aplicaciones
- **Solucion**: El AID se descubrio sniffando trafico entre la app oficial y la tarjeta para check balance
- **Datos**: Numero de tarjeta en un archivo, balance en otro archivo
- **bruteaid**: Encontraria el AID eventualmente peroBluetooth module se calentaba

### EasyCard / SuperCard (JavaCard)

- JavaCard, contactless-only
- Disponibles en convenience stores

### Monedas NFC (coins)

- Disponibles en maquinas expendedoras con 20 TWD y 40 TWD
- Se reportaron dumps de estas monedas NFC en discusiones de comunidad
- Se estan phased out (julio 2026); aun disponibles en service desks pero no en machines

> [!tip] Sniffing para descubrir AIDs
> Cuando `hf mfdes bruteaid` es muy lento, sniffar la comunicacion entre la app oficial del operador y la tarjeta puede revelar el AID rapidamente. Los AIDs se envian en claro durante la comunicacion.

---

## 5. CIPURSE - Hola Barcelona

### Trace detallado (iCopy XS)

Trace capturado con iCopy XS de tarjeta "Hola Barcelona" mostrando transaccion CIPURSE/ISO14443-4 completa:

#### Step-by-step del protocolo

**1. Wake-up y Anti-collision**

```
Reader: WUPA
Card: ATQA = 44 00
Reader: Anti-collision (93 20, luego 95 20) - dos cascade levels
Card: UID 7-byte revelado
Reader: SELECT UID
Card: SAK = 20
```

**2. Protocol Activation (RATS/PPS)**

```
Reader: RATS
Card: ATS: 10 78 73 60 00 2A 26 80 00 94 80 81 00 75 8A 1F ...
Reader: PPS
```

Sesion cambia de plain 14443-A a ISO14443-4 / T=CL (lo que usa CIPURSE).

**3. Application/File Selection**

```
Reader: 00 A4 00 00 02 00 05
Card: 90 00 (seleccion exitosa de file/application 0005)
```

**4. Get Challenge**

```
Reader: 00 84 00 00 16
Card: [0x16-byte random challenge] + 90 00
```

Inicio del flujo de autenticacion segura.

**5. Mutual Authentication**

```
Reader: 00 82 00 01 26 [payload largo]
Card: [respuesta criptografica] + 90 00
```

Secure messaging CIPURSE autenticado mutuamente.

**6. Read Protected Data**

```
Reader: 00 B0 93 00 02
Reader: 00 B0 94 00 02
Card: [bloques de datos protegidos] + 90 00 (cada uno)
```

> [!info] CIPURSE vs MIFARE
> Este trace demuestra que las nuevas tarjetas "Hola Barcelona" usan CIPURSE con ISO14443-4, NO MIFARE Classic. La autenticacion es mutua y los datos estan protegidos bajo secure messaging.

- **Adjunto del trace**: `14a_15.txt` (adjunto privado — sustituir por fuente publica o material propio)

### Renfe TSC (Cataluna)

- En la comunidad se compartio un writeup detallado: `renfe-tsc-writeup.docx.pdf` (adjunto privado — sustituir por fuente publica o material propio)
- Documentado a partir de colaboracion en discusiones tecnicas de comunidad

---

## 6. MIFARE Ultralight C - UTA FARE-PAY y OMNY Tickets

### UTA FARE-PAY (Utah)

#### Caso practico: dump y analisis de UTA FARE-PAY (UL-C)

**Contexto:** lectura y clonado de una tarjeta UTA FARE-PAY basada en MIFARE Ultralight C, documentado a partir de discusiones tecnicas de comunidad.

**Info de la tarjeta**:

```
TYPE: MIFARE Ultralight C (MF0ULC)
UID: <UID_EJEMPLO>
UID[0]: 04, NXP Semiconductors Germany
BCC0: DD ( ok )
BCC1: 22 ( ok )
Internal: 48 ( default )
Lock: 80 01 - 1000000000000001
OTP: 00 00 00 00

UL-C Configuration:
Total memory: 188 bytes
Available memory: 172 bytes
40/0x28 | 00 00 00 00 - Higher lockbits
41/0x29 | 00 00 00 00 - Counter
42/0x2A | 30 00 00 00 - Auth0 unlocked
43/0x2B | 00 00 00 00 - Auth1 R/W access restricted

Known UL-C 3DES keys:
deskey1 [44/0x2C]: 42 52 45 41 [BREA]
deskey1 [45/0x2D]: 4B 4D 45 49 [KMEI]
deskey2 [46/0x2E]: 46 59 4F 55 [FYOU]
deskey2 [47/0x2F]: 43 41 4E 21 [CAN!]
3des key: 49454D4B41455242214E4143554F5946
```

> [!note] Procedencia de la clave
> Esta clave 3DES (`49454D4B41455242214E4143554F5946`, que deletrea "BREAKMEIFYOUCAN!" al revés) es la **clave default pública** ampliamente documentada para MIFARE Ultralight C; no es una site key secreta del operador. Que el sistema valide únicamente el UID y conserve la clave default es precisamente la debilidad de diseño señalada abajo.

#### Problema: Partial dump

> [!warning] Solucion clave - UL-C dump parcial
> **Problema**: `hf mfu dump` reporta "partial dump" aunque la tarjeta esta completamente unlocked.
> **Causa**: El comando `hf mfu dump` no intenta automaticamente la default key.
> **Solucion**: Suministrar explicitamente la key:

```
hf mfu dump -k 49454D4B41455242214E4143554F5946
```

> En la comunidad se observo que es necesario suministrar la key explicitamente para obtener el dump completo.

#### Escritura a UMC (Ultimate Magic Card)

Procedimiento utilizado:

```bash
# Configurar UMC tipo UL-C
script run hf_mf_ultimatecard.lua -t 11

# Restaurar dump
hf mfu restore -f card_dumps/utacardULC.json -k 49454D4B41455242214E4143554F5946
```

- `hf mfu restore` con `-k` fallo; sin `-k` funciono pero primeros 3 bloques diferentes
- Solucion alternativa: usar `hf mfu wrbl` manualmente como sugieren notas de UMC
- BCC0 y BCC1 no matchean inicialmente (corregido seteando UID correcto en UMC)

#### Resultado

> [!warning] Debilidad de diseño: validación solo por UID
> El análisis de clonabilidad mostró que el reader acepta una tarjeta reescrita en UMC/UG4 porque **solo verifica el UID**, sin ejercitar la autenticación 3DES del UL-C. Esto constituye una debilidad de diseño: usar un chip con cripto (UL-C) y luego confiar únicamente en un identificador no secreto y reescribible anula la protección. La implicación defensiva es que el estado/identidad de la tarjeta no debe validarse solo por UID, sino mediante autenticación criptográfica y/o validación server-side. Prueba realizada solo sobre material propio.

- En la comunidad se reporta que no se ha observado ninguna UMC que maneje correctamente la autenticacion UL-C; en este caso funciona porque la tarjeta esta fully unlocked, probablemente saltandose la auth.
- Datos efectivos solo en bloques 7-8 y 0-2
- **Estado:** confirmado experimentalmente (clone aceptado por el reader).

### OMNY Disposable Ticket (New York MTA)

#### Dump documentado en comunidad

```
TYPE: MIFARE Ultralight C (MF0ULC)
UID: <UID_EJEMPLO>
ATQA: 00 44
SAK: 00 [2]

Lock: F6 3F - 1111011000111111
OTP: 00 01 00 01

UL-C Configuration:
40/0x28 | 11 EE 00 00 - Higher lockbits
41/0x29 | 00 00 00 00 - Counter
42/0x2A | 0E 00 00 00 - Auth0 Page 14/0x0E and above need authentication
43/0x2B | 01 00 00 00 - Auth1 write access restricted

Known UL-C 3DES keys: n/a
```

> [!warning] Seguridad OMNY Ticket
> - Auth0 configurado en Page 14 - paginas 14+ requieren autenticacion
> - Key NO es default (no encontrada en known keys)
> - Lock bytes activos: `F6 3F`
> - OMNY validators **si validan la presencia del key** - sin key valida, no hay acceso (observado en comunidad)
> - Las key pages (44-47) estan read y write locked por los lock bytes

#### Discusion sobre ataque de fuerza bruta

En discusiones de comunidad se comparo el viable de un ataque de fuerza bruta page-by-page del key:

- Una propuesta inicial planteaba brute-force page-by-page del key
- Se corrigio que **no funciona**, porque los lock bytes previenen reducir el keyspace
- Keyspace real: 2^112 en vez de 2^28 - **imposible** en tiempo razonable
- Posible ataque via relay: setear Auth0 a `0x30` via relay para unlock temporal, pero key pages siguen locked
- Referencia: https://breakmeifyoucan.com/
- **Estado:** hipotesis tecnica / pendiente de validar.

> [!important] Lesson learned
> Relay attack en UL-C puede unlock los datos (seteando Auth0 a `0x30`) pero NO permite leer las key pages si los lock bytes estan seteados. El keyspace de 2^112 es computacionalmente inviable.

---

## 7. MARTA Breeze (Better Breeze)

### Transicion del sistema

- Silver Breeze Cards fuera de circulacion (abril 2026)
- Nuevo "Better Breeze" en EMV white-label
- Variantes: con chip y sin chip (dos variantes fisicas)
- FIFA World Cup 2026: edicion especial Better Breeze, solo en persona
- MARTA readers son INIT
- Virtual Breeze disponible en Google Wallet y Samsung Wallet; "Coming soon to iPhone and Apple Watch"
- Deposito minimo: USD 0.05 (reportado en comunidad) o USD 2+1 (segun usuarios, posiblemente variacion por plataforma)
- Cuota de tarjeta: USD 2

### Better Breeze Card - Analisis EMV

Comando empleado para el analisis EMV:

```
emv reader
```

Resultado:

```
Application.......... MARTA Breeze
Label................ MARTA Breeze
Language............. en
Currency Code........ US Dollar ( 840 )
Cardhold Name........ /MARTA Transit Rider
Track 2 equivalent... 2777XXXXXXXX2256D<TRACK2_DISCRECIONAL_REDACTADO>
Effective date....... 2026-01-01
Expiration date...... 2040-12-31
```

> [!info] Expiracion de 14 anos
> La Better Breeze tiene fecha de expiracion de 2040 (14 anos), un record para tarjetas de transporte. Anteriormente las Breeze tenian 2 anos de expiracion. Una hipotesis tecnica planteada es que los certificados pueden actualizarse via terminales. **Estado:** hipotesis tecnica / pendiente de validar.

### PROXmobil3 (INIT) para MARTA

- En un caso practico se modifico la pantalla HOP de un INIT PROXmobil3 para simular la interfaz MARTA
- Readers decommisionados INIT disponibles por USD 25 (incluye dongle, PoE powered)
- ~800 unidades vendidas en subasta publica de lote
- El trabajo de personalizacion implico decompresion/manipulacion de los recursos del HOP screen
- PoE: necesita 24V (no 48V); se reportaron problemas alimentando con 48V
- Back panel con lock: algunos venian con lock, otros sin 

#### LEDs del PROXmobil3 (cVEND)

Comando IPP sobre serial link al cVEND NFC reader:
- Comando `0x20` (setLEDs): byte bitmask donde bits 0-3 controlan 4 LEDs
 - `0x0F` = todos encendidos
 - `0x00` = todos apagados
- Controla LED NFC, LED rojo y verde en esquina superior

> [!tip] cVEND Wiki
> En la comunidad se recomienda el wiki de cVEND para informacion detallada sobre los INIT readers.

---

## 8. OMNY - New York MTA

### OMNY Card (DESFire EV2 + EMV)

- **Tecnologia dual**: DESFire EV2 + EMV white-label
- **AID DESFire**: `0000F0` (ya en `aid_desfire.json`)
- **EMV**: white-label, AID `5B3611-01` (compartido con BMW Digital Key)
- **Memoria**: chip 16K con 15.8K disponible, 1 aplicacion, cantidad desconocida de archivos
- La app DESFire parece vacia o con datos minimos
- OMNY = **O**ne **M**etro **N**ew **Y**ork
- Propiedad de CUBIC
- Validadores asegurados con cerradura Medeco 72s biaxial CAM lock
- Coleccion de fares requiere guardias armados

### Insights sobre credenciales de empleado MTA

Informacion procedente de discusiones de comunidad (atribuida a experiencia interna):

- Pases de empleado antiguos: rojo brillante (hombres), azul (mujeres), visibles a 50m
- Pases actuales: diseño generico, con barcode e info empleado en el reverso
- MetroCard legacy: 3 tracks magneticos
 - Track 1-2: fare info, records
 - Track 3: serial number, ultimo turnstile ID usado
- MetroCard: marcada "DO NOT DUPLICATE"; en un caso practico se documento el formato de una tarjeta **propia** con fines de analisis del formato de pista
- Perdida de pase empleado: USD 50
- **Estado:** observado en comunidad / pendiente de validar.

---

## 9. Australia - Go Card (SEQ) y Opal (SYD)

### Go Card (South-East Queensland)

| Prefix | Ano ejemplo | Tecnologia | Notas |
|--------|-------------|------------|-------|
| AB | 2014 (semana 9) | MIFARE Classic (base) | Amarillea menos que AK |
| AK | 2016 (semana 27) | MIFARE Classic EV1 | Antes se pensaba MFP |
| GD | 2012 (semana X) | MIFARE Classic EV1 | Variante mas comun |

- **Ano de fabricacion**: Impreso en la tarjeta junto al numero, formato `YY-WW` (semana)
 - Ejemplo: `16-33` = semana 33 de 2016
- **Keys**: Diversificadas (KDF), solo utiles para tarjetas especificas
- **Evolucion de diseno**: 3 iconos (old) -> 4 iconos (inclusion light rail)
- Logo de Translink actualizado en versiones recientes
- EV1 facilita recuperacion de keys (signature sectors dan primeras keys via hardnested)
- MFC base (pre-EV1) requiere darkside, mfkey32/64, o sniff - mucho mas lento

#### Recuperacion de keys

```
# Para EV1 (hardnested es rapido)
hf mf hardnested

# Para MFC base (necesita primer key de otra forma)
# Opciones: darkside, sniff reader (mfkey64), emulate (mfkey32)
```

> [!tip] EV1 vs MFC base
> En la comunidad se reporta que las EV1 cards tomaron ~10 minutos para obtener todas las keys con hardnested. MFC base requiere otro enfoque para la primera key, que puede tomar mucho mas tiempo. **Estado:** observado en comunidad.

### Opal (Sydney)

- INIT suministrara readers actualizados
- Actualmente open-loop (contactless bank cards)
- Upgrade para: account-based ticketing, ajuste automatico de fares, digital Opal cards, concession contactless, QR code para eventos, passenger info screens en 5000 buses
- Referencia: https://www.nsw.gov.au/ministerial-releases/ticketing-upgrade-improves-transport
- Myki readers (Melbourne) usan Abloy Protec2 CLIQ y Drumm Geminy

---

## 10. Japan Rail IC Cards y FeliCa

### Japan Rail IC Cards

- En la comunidad se reporto la coleccion de una docena de tarjetas JR; la mayoria Suica-based
- Suica Rinkai Line: mutual use con mismo IC/ROM/files que Suica normal
- Edicion limitada piyorin TOICA documentada en comunidad
- IC Card collecting community activa

### FeliCa / Octopus (Hong Kong) - analisis por kormax

#### Generaciones identificadas

| Tarjeta | ROM | IC | Chip probable | Crypto | Generacion |
|---------|-----|----|----|--------|------------|
| Gen 1A (on-loan rainbow) | 0x01 | 0x20 | RC-S962 | DES only | Legacy |
| Gen 1B (on-loan) | 0x03 | 0x32 | RC-SA00/1 | AES128/DES56 | Moderna |
| Gen actual | 0x04 | 0x3B | SD2 (sin nombre exacto) | AES128/DES56 + MAC, VLPS, extended overlap | Avanzada |

#### RC-SA00/1 (ROM: 0x03, IC: 0x32)

```json
"specification_version": {
 "format_format": "00",
 "basic_version": "5.0.0",
 "des_option_version": "5.0.0"
},
"supported_commands": [
 "polling", "polling_system_code", "polling_communication_performance",
 "request_response", "reset_mode", "request_system_code",
 "request_specification_version", "get_platform_information",
 "get_system_status", "search_service_code", "request_service",
 "request_service_v2", "read_without_encryption",
 "authentication1_des", "authentication1_aes", "echo"
]
```

#### RC-S962 (ROM: 0x01, IC: 0x20) - Legacy

```json
"supported_commands": [
 "polling", "polling_system_code", "polling_communication_performance",
 "request_response", "request_system_code", "search_service_code",
 "request_service", "read_without_encryption",
 "authentication1_des", "echo"
]
```

> [!warning] Solo DES en Gen 1A
> La Gen 1A (RC-S962) solo soporta DES, sin AES. Es una tarjeta legacy.

#### SD2 (ROM: 0x04, IC: 0x3B)

```json
"specification_version": {
 "format_format": "00",
 "basic_version": "5.0.0",
 "des_option_version": "5.0.0",
 "special_option_version": "0.0.0",
 "extended_overlap_option_version": "5.0.0",
 "communication_with_mac_option_version": "5.0.0",
 "value_limited_purse_service_option_version": "5.0.0"
},
"supported_commands": [
 "polling", "polling_communication_performance",
 "request_response", "reset_mode", "request_system_code",
 "request_specification_version", "get_platform_information",
 "get_system_status", "search_service_code", "request_service",
 "request_service_v2", "get_node_property_value_limited_service",
 "get_node_property_mac_communication", "read_without_encryption",
 "authentication1_des", "authentication1_aes", "echo"
]
```

- SD2 no pertenece a generacion SD1 a pesar del IC code cercano a RC-SA08/X (ROM: 03, IC: 3E)
- RC-SA08 es dual-interface, lo que sugiere que tipos de chip se agrupan en ese rango numerico

### Octopus App

- En la comunidad se documento una app Android custom para leer Octopus via API server de Octopus
- On-loan tickets: reader indica "insert ticket" al tap (no funciona contactless)
- FeliCa Tool app recomendada (version 0.22.0 mas reciente al momento)

---

## 11. Consorcio de Andalucia (Seville)

### MIFARE Classic 1K - Analisis de estructura

Analisis de estructura documentado experimentalmente en discusiones de comunidad.

**Hardware**: ACR122U, Linux Mint (mfoc, nfc-mfclassic)

**Estructura identificada**:

| Elemento | Detalle |
|----------|---------|
| Balance | Sector 9, Bloques 1 & 2 (MIFARE Value Blocks, Little Endian) |
| Scaling | 1000 internal units = 5.0 EUR |
| Control Block | Sector 9, Block 0 (mirrored en Sector 8, Block 2) |
| MAC/Signature | Ultimos 4 bytes del Control Block |
| Transaction Counter | Bytes 8-9, decreciente (03 E8 = 1000, 01 F4 = 500) |
| Balance-dependent | Bytes 1-2 mutan con el balance |

**Diff Before/After top-up**:

```
Before: 58 [00 C2] 08 00 00 00 00 [03 E8] CD 1E [6A B0 8A A1]
After: 58 [86 FB] 08 00 00 00 00 [01 F4] D2 16 [BB E6 99 B1]
```

> [!warning] MAC/Signature protege la integridad
> Modificar los Value Blocks sin actualizar el MAC en Block 0 resulta en rechazo por el reader. Los ultimos 4 bytes son un MAC/signature criptografico.

### Herramientas recomendadas para analisis

| Comando/Herramienta | Uso |
|---------------------|-----|
| `reveng` | Analisis de CRC en Proxmark3 |
| CyberChef | Analisis de hashes/MACs comunes |
| Python (custom scripts) | Brute-force de relaciones entre variables |
| Veles | Analisis de patrones |

> [!tip] Recomendacion
> El Proxmark3 incluye el comando `reveng`, util cuando se analiza un CRC. Para hashes o MACs, CyberChef ayuda a probar los algoritmos mas comunes. En la practica raramente es tan simple como un CRC.

### Limitaciones del analisis

- Con algo mas avanzado que simple 1/2 complement sum o CRC, no es posible determinar el tipo de checksum - se vera uniformemente random
- Podria ser simple hash, HMAC, o CMAC - si esta bien implementado, se necesita la key
- Si el checksum es solo sobre tx counter y balance, se podria construir una base de datos de checksums validos, pero una implementacion proper deberia incluir el card ID como input

---

## 12. Montreal STM / OPUS (Calypso)

- **Tecnologia**: ISO 14443-B compatible con Calypso, soporta APDU T=CL (ISO 14443-4), 4K memoria
- **No clonable** (confirmado)
- Metrodroid/Metroflip puede parsear datos
- Cardpeek con ACR122U puede leer contenido (funciona bien con tarjetas Calypso como Navigo en Francia)
- Comandos relevantes: `hf 14b calypso`, `hf 14b mobib`

---

## 13. Metrodroid y Metroflip

### Agregar soporte para nueva tarjeta

Pasos documentados en discusiones de comunidad:
1. Agregar nuevo tipo de tarjeta (si es necesario)
2. Implementar el check method para un nuevo transit type
3. Agregar su factory al registry del tipo de tarjeta
4. Si es un nuevo backing (calypso, emv, mfc, desfire...), hay pasos adicionales

Referencia PR para agregar tarjeta: https://github.com/metrodroid/metrodroid/pull/821/changes

### Conversion de dumps PM3 a Metrodroid

Script: `https://github.com/metrodroid/metrodroid/blob/master/extra/mfcdump_convert.py`

- Convierte dump de PM3 a formato `json-keys`
- Asocia cada key a un sector
- Keyset asociado a un UID
- Para MFC 4K: super lento cargar si no se usa este formato

### Formato de keyfile

- Cargar todas las keyA o todas las keyB en un archivo binario (cada key una detras de otra)
- Versiones nuevas soportan otros formatos
- Problematico que no acepta formato PM3 directamente

---

## 14. INIT PROXmobil3 (Decommissioned Readers)

### Especificaciones

- Precio: USD 25 (incluye dongle)
- Disponibles en subasta pública de lote de readers decomisionados (enlace de revendedor personal omitido)
- PM3 en este contexto = INIT's PROXmobile3 (NO Proxmark3)
- ~800 unidades vendidas en subasta publica de lote
- **NO incluyen SAM SIM**

### Configuracion

- Alimentacion: PoE (24V necesario, 48V puede no funcionar)
- Back panel: puede venir con o sin lock
 - Si tiene lock: usar wrench en la tuerca + palanca para abrir
 - se pudo girar el screw con el dedo mientras hacia jiggle
- PoE dongle incluido (algunos reportes de que no, pero confirmado incluido)
- Fragiles - cuidado con baggage handlers

### Personalizacion

- En un caso practico se modifico el HOP screen para simular MARTA
- LEDs controlados via IPP commands sobre serial link
- cVEND NFC reader controla front-panel LEDs

---

## 15. PTDex y Transit Card Databases

### PTDex

- Base de datos de tarjetas de transporte publico mantenida por la comunidad
- Actualizada con weblinks para informacion de credenciales y compra online
- En la comunidad se reportaron intercambios de MEL mykis

### Google Sheets Transit Card Database

- Objetivo: trackear que tarjetas se pueden obtener por mail en USA
- Contribuciones colaborativas de multiples personas
- No tiene info sobre tecnologia RFID

### transitcards.xyz

- Website: https://transitcards.xyz/tap/
- Lista de ediciones de TAP (Los Angeles)
- Reportada como bastante desactualizada en discusiones de comunidad

### Notas de comunidad sobre la Google Sheets

- **TouchPass** = nombre antiguo de **Umo**; son lo mismo
- Si weblink dice "eFare" -> es producto **Genfare**
- **Sacramento Connect Card** en proceso de phase-out hacia Transit Connect app
- **Denver MyRide** tiene VanillaDirect barcode en el reverso (staple de masabi justride)
- **Umo** usa mismos AIDs estaticos en todas las agencias -> pregunta si es interoperable o geofenced
- **Pittsburgh ReadyFare** = masabi justride -> AID probablemente endian-friendly (`7A007A` o `CC00CC`)

---

## 16. Touch n Go (Malaysia)

### Prism Light Card 

- Edicion coleccionable "Touch n Go x Nekojin Workshop Prism Light Card Series"
- URL: https://shop.touchngo.com.my/touch-n-go-x-nekojin-workshop-prism-light-card-series-seamless-travel.html
- **Problema**: No se puede escanear con Proxmark3 - keys no descubribles
- Si es "Enhanced" -> MIFARE Plus EV2
- NFC TagInfo by NXP puede identificar pero no puede leer realmente
- Solo shipping a Malasia, no internacional
- Pago: solo tarjeta o TNG eWallet (no GrabPay)
- `hf mf chk` con todas las keys no encontro nada

---

## 17. Transit Card Vendors y AIDs

### Vendors identificados

| Vendor | Producto | AID Pattern | Notas |
|--------|----------|-------------|-------|
| INIT | PROXmobil3 / Readers | - | Readers decommisioned disponibles |
| CUBIC | OMNY | `0000F0` (DESFire) | - |
| Masabi | Justride | Dynamic `XX00XX` (endian-friendly) | Elimina LSB/MSB confusion |
| Genfare | eFare | Static | Mismo AID en todas las agencias |
| Umo/TouchPass | - | Static | Mismo AID en todas las agencias |
| BMW | Digital Key | `5B3611-01` | Coincide con OMNY DESFire AID range |

### aid_desfire.json

- Archivo mantenido por la comunidad con AIDs DESFire conocidos
- `hf mfdes bruteaid` es metodo para descubrir nuevos AIDs y contribuir
- OMNY AID `0000F0` ya incluido

---

## 18. Ventra / Chicago (Replay Attacks)

### Tecnologia

- **Ventra 2-Day Passes**: MIFARE Ultralight 11
- Datos en plaintext en dumps

### Caso de estudio

> [!warning] Debilidad de diseno: restore-replay en UL sin estado backend
> Las Ventra 2-Day Passes guardan el estado de uso (incluido el periodo de validez) en la propia tarjeta MIFARE Ultralight, en plaintext y sin un contador monotonico irreversible ni una firma respaldada por el backend.
>
> Los tags Ultralight que carecen de contador monotonico o de validacion server-side son **teoricamente susceptibles a ataques de restore-replay**: si el estado autoritativo reside solo en la tarjeta, este puede revertirse a un estado anterior. Es una debilidad de diseno inherente a almacenar el estado de fare client-side.
>
> Los sistemas robustos lo mitigan manteniendo el estado de la tarjeta (uso, validez, blacklist) en el **backend** y validando server-side, de modo que restaurar la memoria de la tarjeta no altera el estado autoritativo.

---

## 19. Charlie Card / CharlieCard (MBTA Boston)

### Estado actual (2026)

- **Charlie Card (legacy)**: MIFARE Classic, aun en uso
- **CharlieCard (nueva)**: En beta testing
- **Charlie Ticket (temporal)**: Paper card, tecnologia por confirmar
- Ediciones coleccionables para "Special Summer Events" (probablemente FIFA)
- URL: https://www.mbta.com/fares/charlie/the-new-charlie-card
- No envian internacionalmente
- FVMs (Fare Vending Machines) pueden dispensar nuevas tarjetas
- En un caso practico no se pudo conseguir envio internacional (respuesta negativa por carta)

### Prediccion de tecnologia

En discusiones de comunidad se especulo sobre la tecnologia de la nueva CharlieCard:

- Hipotesis: MIFARE Ultralight / NTAG C, o idealmente AES
- Se considera mas probable UL-C que AES
- **Estado:** hipotesis tecnica / pendiente de validar.

---

## 20. Otros Sistemas Mencionados

### Knoxville TN
- Producto masabi justride

### Oyster (London)
- Deposito no reembolsable aumentado a GBP 10.50
- URL: https://visitorshop.tfl.gov.uk/en/london-visitor-oyster-card

### M-Card (UK)
- Ahora blancas
- URL: https://m-card.co.uk/the-cards/travelcash/

### Bangkok
- All-in on EMV open-loop
- URL: https://www.mrta.co.th/en/news-release/33436

### PRESTO (Toronto)
- Posible migracion a masabi justride (reverse engineering de nueva app)
- Edicion especial soccer-themed disponible en TVMs Toronto

### COS Metro Card
- Anadida a PTDex por contribucion de comunidad

### Navigo (Paris)
- Version antigua: ISO 14443-3B', purple
- En la comunidad se reporto no haber encontrado la version antigua en Paris

### CapMetro (Austin)
- Tarjeta mencionada en discusiones de comunidad; tecnologia por confirmar

### Laundrocard (NYC)
- Sistema de lavanderia retrofit con SEN Mifare cards
- Super popular en NYC
- Dump documentado en comunidad (adjunto privado — sustituir por material propio o fuente publica)

### Athens paper tickets
- Programables para NDEF
- Thessaloniki Metro ticket: pagina 3 all zeros, no OTP bits seteados por default
- Podria documentarse en PTDex

---

## 21. Comandos Proxmark3 Referenciados

### Comandos de escaneo y discovery

| Comando | Parametros | Descripcion |
|---------|------------|-------------|
| `hf search` | - | Busqueda automatica de tags ISO14443-A |
| `hf mfu info` | - | Informacion detallada de tag MIFARE Ultralight |
| `hf mfdes lsapp` | `--no-auth` | Lista aplicaciones DESFire sin autenticacion |
| `hf mfdes lsfiles` | `--no-auth` | Lista archivos DESFire sin autenticacion |
| `hf mfdes getaids` | `--no-auth` | Obtiene AIDs DESFire sin autenticacion |
| `hf mfdes bruteaid` | - | Fuerza bruta de AIDs en tarjeta DESFire |

### Comandos de dump y lectura

| Comando | Parametros | Descripcion |
|---------|------------|-------------|
| `hf mfu dump` | `-k <3des_key>` | Dump completo de UL-C; suministrar key explicitamente para evitar partial dumps |
| `hf mfu wrbl` | - | Escribe bloque individual en UL/UL-C |
| `hf mfu restore` | `-f <file> -k <key>` | Restaura dump a tarjeta UL-C |
| `hf mf chk` | - | Verifica keys MIFARE Classic contra diccionario |
| `hf mf bruteforce` | - | Fuerza bruta de keys MIFARE Classic |
| `hf mf hardnested` | - | Ataque hardnested para MIFARE Classic/EV1 |
| `emv reader` | - | Lee aplicacion EMV de tarjeta |

### Comandos de analisis

| Comando | Parametros | Descripcion |
|---------|------------|-------------|
| `reveng` | - | Analisis de CRC reverse engineering |
| `hf 14b calypso` | - | Lectura de tarjetas Calypso (ISO14443-B) |
| `hf 14b mobib` | - | Lectura de tarjetas Mobib |

### Scripts

| Comando | Descripcion |
|---------|-------------|
| `script run hf_mf_ultimatecard.lua -t 11` | Configura Ultimate Magic Card como tipo 11 (UL-C) |

### Key default UL-C

```
3DES Key: 49454D4B41455242214E4143554F5946
ASCII: I E M K A E R B ! N A C U O Y F
 (BREA KMEI FYOU CAN! al reves)
```

---

## 22. Troubleshooting

### Tabla de Problemas y Soluciones

| #   | Problema                                              | Solucion                                                                                                    |
| --- | ----------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| 1   | `hf mfu dump` reporta "partial dump" en UL-C unlocked | Suministrar key explicitamente: `hf mfu dump -k <3des_key>`                                                 |
| 2   | DESFire muestra 0 aplicaciones con `lsapp`            | El listing puede estar bloqueado; sniffar comunicacion app-oficial <-> tarjeta para obtener AID             |
| 3   | `hf mfdes bruteaid` no encuentra AIDs no-default      | Dejarlo correr hasta completar; el AID `168711` estaria en rango pero el proceso es lento                   |
| 4   | `hf mfu restore` falla con `-k`                       | Usar `hf mfu wrbl` manualmente para escribir bloques individuales                                           |
| 5   | BCC0/BCC1 no matchean despues de restore              | Verificar que el UID en la UMC sea correcto; corregir UID antes de escribir                                 |
| 6   | Touch n Go no se puede escanear                       | Si es "Enhanced" -> MFP EV2; NFC TagInfo puede identificar tipo pero no leer datos                          |
| 7   | Keys no encontradas con `hf mf chk` (default dict)    | La tarjeta usa keys no-default o MFP; para MFC EV1 usar hardnested                                          |
| 8   | Metrodroid no acepta formato PM3 keys                 | Convertir con `mfcdump_convert.py` a formato `json-keys`                                                    |
| 9   | Metrodroid super lento cargando MFC 4K keys           | Usar formato `json-keys` que asocia keys a sectores por UID                                                 |
| 10  | OMNY ticket UL-C no se puede clonar completamente     | Key pages (44-47) estan read/write locked por lock bytes; keyspace 2^112 es inviable                        |
| 11  | EMV white-label no reconocido por Flipper             | Flipper solo lee label/app name; usar `emv reader` en PM3 para datos completos                              |
| 12  | Card "banned" despues de experimentacion              | El backend corre consistency checks periodicos; ban se almacena como flag en la tarjeta                     |
| 13  | Pagina web de MARTA geoblocked                        | Usar VPN con salida en USA                                                                                  |
| 14  | PROXmobil3 no enciende LEDs                           | Verificar que cVEND NFC reader esta comunicando; comando IPP `0x20` con bitmask byte                        |
| 15  | PROXmobil3 back panel con lock                        | Usar wrench en la tuerca + palanca; o girar screw con dedo mientras se hace jiggle                          |
| 16  | Consorcio Andalucia rechaza tarjeta modificada        | MAC/signature en Sector 9 Block 0 debe corresponder al balance y counter; analizar con `reveng` y CyberChef |

### Callouts adicionales

> [!info] Acoplamiento (coupling) HF coil
> Si se obtienen errores de lectura inconsistentes, ajustar la posicion de la tarjeta sobre la antena del Proxmark3. En la comunidad se recomiendan posiciones especificas de acoplamiento.

> [!warning] UL-C no se rompe con dump
> No es posible danar una UL-C simplemente volcandola: el dump es read-only por definicion. Solo la escritura puede causar problemas.

> [!tip] Metodo de posicionamiento para acoplamiento
> En la comunidad se reporto una posicion de tarjeta sobre la antena que funciona bien para MIFARE.
>
> [!todo] Imagen pendiente
> Imagen de posicionamiento de la tarjeta sobre la antena del Proxmark3 para acoplamiento HF optimo. Sustituir por material propio, autorizado o diagrama redibujado antes de publicar.

> [!info] Sniffing AIDs en DESFire
> En la comunidad se recomienda, antes de recurrir a `bruteaid`, probar `hf mfdes lsapp --no-auth` y `hf mfdes getaids --no-auth` aunque `info` reporte que no hay aplicaciones.
> Otra sugerencia es realizar un sniff si es posible, ya que los AIDs se transmiten en claro.

> [!warning] OMNY validator seguridad fisica
> Cerradura Medeco 72s biaxial CAM lock. Coleccion de fares con guardias armados. Segun se ha observado en comunidad, no es posible obtener readers reciclados con SAM facilmente pese a lo que cabria esperar.

> [!tip] NFC TagInfo by NXP
> App Android recomendada universalmente para identificacion inicial de tipo de tarjeta. En la comunidad se recomienda con frecuencia como primer paso de analisis.

> [!info] Gentilkiwi y tear-off attacks
> Se ha observado que el Proxmark3 incluye funcionalidad de tear-off para ISO14443B. Ver slides de gentilkiwi sobre emulacion y tear-off. Enlaces en https://breakmeifyoucan.com/

> [!warning] Sobre postear fotos de tarjetas
> En la comunidad se recomienda bloquear el numero de tarjeta al publicar fotos, alterando creativamente los digitos o redactandolos.

### Crosslinks sugeridos

- [[MIFARE Classic]]
- [[MIFARE DESFire]]
- [[MIFARE Ultralight]]
- [[CIPURSE]]
- [[FeliCa]]
- [[Calypso]]
- [[EMV]]
- [[Proxmark3 Commands]]
- [[Metrodroid]]
- [[PTDex]]
- [[Transit Card Security]]
- [[UL-C Security]]
- [[DESFire AIDs]]
- [[Relay Attacks]]
- [[Tear-off Attacks]]
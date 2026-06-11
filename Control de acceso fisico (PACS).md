---
title: "Control de acceso fisico (PACS)"
aliases:
 - PACS
 - Physical Access Control
 - Access Control
 - Control de Acceso Fisico
tags:
 - PACS
 - access-control
 - Proxmark3
 - HID
 - iCLASS
 - SEOS
 - Wiegand
 - OSDP
 - Mifare
 - DESFire
 - RFID
 - NFC
 - LF
 - HF
 - red-team
date: 2026-06-08
---

# Control de acceso fisico (PACS)

> [!warning] Uso responsable
> Esta nota documenta investigación de seguridad, análisis técnico y modelos de amenaza sobre sistemas RFID/NFC/PACS. Úsala solo en laboratorio, hardware propio o entornos con autorización explícita. No debe aplicarse sobre sistemas ajenos, activos o en producción.

- **Distancia**: mayor que Wiegand gracias a RS-485

> [!warning] Cifrado OSDP es OPCIONAL
> El cifrado en OSDP debe habilitarse explicitamente. Asegurarse de configurar el controlador para rechazar lectores que no soporten cifrado. Un lector OSDP sin cifrado es tan vulnerable como Wiegand.

#### Configuracion OSDP en lectores HID

| Parametro | Valor por defecto | Notas |
|---|---|---|
| Baud rate | 9600 (algunos 115200) | Configurable via Reader Manager |
| Reader ID | 0 | Direccion del dispositivo en el bus |
| Secure Channel | Deshabilitado | Habilitar explicitamente |
| Install Mode | On | Permite configuracion inicial |

> [!tip] Secuencia OSDP en ESP32
> En ESP32 con MAX3485, el orden correcto es: **1) configurar pines**, **2) inicializar UART**, **3) setear modo**. Si se hace en otro orden, el transceptor RS-485 no conmuta correctamente entre TX y RX.

#### Comunicacion OSDP - Troubleshooting

```text
Problema: Lector no responde a paquetes OSDP
Solucion: Enviar 0xFF como caracter dummy antes del byte magico
 para habilitar la transmision RS-485 por al menos un ancho de caracter.
```

> [!info] Colores cable RS-485 en FTDI
> Orange = A, Yellow = B. En lectores HID con backpack: red/green para A, tan (marron claro) para B.

### 2.3 Comparativa Wiegand vs OSDP

| Caracteristica | Wiegand | OSDP |
|---|---|---|
| Direccion | Unidireccional | Bidireccional |
| Cifrado | Ninguno | AES-128 (opcional) |
| Topologia | Punto a punto | Multidrop (RS-485) |
| Supervision | No | Si |
| Distancia | ~150m | ~1200m |
| Seguridad | Nula | Moderada-Alta (con SCBK) |
| Costo cableado | 4 hilos + 2 datos | 2 hilos (RS-485) |

---

## 3. Tecnologias de Credenciales

### 3.1 Low Frequency (LF - 125 kHz)

| Tecnologia | Seguridad | Notas |
|---|---|---|
| HID Prox (em4305) | Nula | Solo lee, sin autenticacion |
| T55xx/T5577 | Baja | Escribible, password opcional (rara vez usado) |
| Indala (PSK2) | Baja | LF con modulacion PSK |
| Hitag2 (Tecom) | Media | Password de 4 bytes |
| EM4100 | Nula | ID unico sin proteccion |

> [!warning] HID Prox usa em4305 sin proteccion
> Los chips em4305 podrian usar un password para ocultar datos, pero HID Prox **no lo hace**. Los datos PACS se pueden leer con `lf hid read` y clonar trivialmente con `lf hid clone`.

### 3.2 High Frequency (HF - 13.56 MHz)

| Tecnologia | Seguridad | Notas |
|---|---|---|
| MIFARE Classic (MFC) | Baja | Crypto1 roto, clonable |
| MIFARE Classic SE (SIO) | Media | SIO cifrado sobre MFC |
| MIFARE DESFire EV1 | Media-Alta | 3DES/AES, pero EV1 tiene side-channel |
| MIFARE DESFire EV2/EV3 | Alta | AES-128/256, diversificado |
| iCLASS Legacy | Baja | Claves conocidas, loclass |
| iCLASS SE (con SIO) | Media-Alta | SIO cifrado, diversificado |
| SEOS | Alta | AES, privacy-preserving, diversificado |
| MIFARE Ultralight AES | Alta | Nuevo, sin claves por defecto conocidas |
| LEGIC | Variable | Dependiendo generacion |

### 3.3 Ultra-High Frequency (UHF - 860-960 MHz)

| Tecnologia | Seguridad | Notas |
|---|---|---|
| HID U90 | Alta (con elite) | Lector UHF, SAM inside |
| EPC Gen2 | Baja | Solo UID |

---

## 4. Lectores HID - Ecosistema

### 4.1 Nomenclatura de Lectores

> [!info] Decodificacion de SKUs HID
> - **R** = iCLASS SE Reader
> - **RP** = iCLASS SE Reader with Prox
> - **RPK** = iCLASS SE Reader with Prox and Keypad
> - **Signo** = Nueva generacion de lectores
> - **multiCLASS** = Soporta multiples tecnologias

| Modelo | LF | iCLASS Legacy | iCLASS SE | SEOS | MFC SIO | DESFire SIO | Keypad |
|---|---|---|---|---|---|---|---|
| R10 | No | Si | Si | Si | Si | Si | No |
| R40 | No | Si | Si | Si | Si | Si | No |
| RP40 | Si | Si | Si | Si | Si | Si | No |
| RPK40 | Si | Si | Si | Si | Si | Si | Si |
| multiCLASS SE RP10 | Si | Si | Si | Si | Si | Si | No |
| Signo 20 | Config | Config | Config | Si | Config | Config | No |
| Signo 40 | Config | Config | Config | Si | Config | Config | No |

### 4.2 Lectores Signo - Perfiles

| Perfil | Descripcion | Hardware LF |
|---|---|---|
| 00 (Standard) | Todas las tecnologias habilitadas | Si |
| T0/T1 (Priority/SEOS only) | Solo SEOS | **No** (sin hardware LF) |

> [!warning] Lectores Priority (T0/T1)
> Los lectores Signo "Priority" o "SEOS only" **carecen fisicamente del hardware LF**. No se puede habilitar 125kHz via software en estos modelos. Fueron introducidos durante la escasez de chips de COVID.

### 4.3 Backups / Mochilas (Backpacks)

> [!info] "Backpack" es un termino de la comunidad para el modulo que se conecta al puerto de accesorios de los lectores HID RevE para anadir funcionalidad BLE y/o OSDP.

| Tipo | Funcionalidad | Color/Apariencia |
|---|---|---|
| BLE Backpack | Bluetooth + OSDP | Placa metalica |
| OSDP-only Backpack | Solo OSDP | Plastico marron |

- Ambos tipos de backpack BLE tambien habilitan OSDP
- Se configuran via Reader Manager
- Se conectan al **accessory port** del lector
- Los pines GPIO del terminal block van al accessory port

### 4.4 Reader Manager

> [!tip] Reader Manager es gratuito
> Se puede descargar la app y configurar lectores HID sin coste. Los unicos costos son las credenciales mobile y las claves Elite/custom.

**Limitaciones**:
- Al usar Reader Manager en un lector, **se deshabilitan las config cards** por defecto
- Se pueden re-habilitar via MOB (Mobile Online Binding)
- Version antigua de Android: 1.17.2 puede encontrarse como APK

> [!warning] Firmware 8.10.2.7+
> A partir de la version 8.10.2.7, HID cambio el formato de config cards. Las cards antiguas (P003/P004 de downgrade elite) ya no estan disponibles. Solo hay upgrade a Elite.

### 4.5 Config Cards

| Tipo | Funcion |
|---|---|
| Retail Config Card | Configuracion predefinida, uso ilimitado |
| Custom Config Card | Configuracion personalizada, usa creditos del CP1000 |
| FW Update Card | Actualiza firmware del lector |
| Elite Key Config Card | Cambia claves admin/media a Elite |
| Factory Reset Card | Resetea a valores de fabrica (no cambia claves) |

> [!info] Config cards son JavaCard
> Las config cards SE son tarjetas JavaCard. No se pueden emular con Proxmark3 ni Flipper.

---

## 5. Comandos Proxmark3 para PACS

### 5.1 Deteccion y Lectura de Credenciales

#### Low Frequency (125 kHz)

| Comando | Parametros | Descripcion |
|---|---|---|
| `lf search` | `[-v]` | Busqueda automatica de tecnologia LF |
| `lf hid read` | | Lee credencial HID Prox |
| `lf hid clone` | `-r <rawhex>` | Clona raw hex a tag T55xx |
| `lf hid brute` | `-w H10301 --field cn --fc <FC> -d <delay> -v --up` | Bruteforce de card number con FC fijo |
| `lf hid wiegand` | | Decodifica formato Wiegand |
| `lf em 410x read` | | Lee tag EM4100 |
| `lf em 410x clone` | | Clona EM4100 |
| `lf t55xx read` | | Lee tag T55xx |
| `lf t55xx write` | `-b <block> -d <data>` | Escribe bloque en T55xx |
| `lf t55xx config` | | Configura modulacion T55xx |

> [!tip] Bruteforce LF con FC fijo
> Para mantener FC fijo y solo brute-force el CN:
> `lf hid brute -w H10301 --field cn --fc 42 -d 2000 -v --up`

#### High Frequency (13.56 MHz)

| Comando | Parametros | Descripcion |
|---|---|---|
| `hf search` | | Busqueda automatica de tecnologia HF |
| `hf 14a read` | | Lee UID y datos ISO 14443A |
| `hf mf autopwn` | | Ataque automatico a MIFARE Classic |
| `hf mf sim` | `--1k -u <UID>` | Simula tarjeta MIFARE Classic 1K |
| `hf mf set` | `-b <block> -d <data> -k <key>` | Escribe bloque MFC |
| `hf mf sim --1k -u 05009200` | | Simula UID que codifica FC=146 CN=5 en 32-bit MSB |
| `hf ic info` | | Lee informacion de tarjeta iCLASS |
| `hf iclass loclass` | | Ataque loclass para claves elite |
| `hf ic dump` | | Dump de tarjeta iCLASS |
| `hf mfdes info` | | Lee informacion de tarjeta DESFire |
| `hf 14a simaid` | `-t 3 -x` | Simula y lista AIDs que el lector busca |
| `hf sniff` | | Captura trafico entre lector y tarjeta |

#### Comandos Especificos PACS con SAM

| Comando | Parametros | Descripcion |
|---|---|---|
| `hf iclass sam` | `-v` | Decodifica PACS via SAM (muestra datos Wiegand) |
| `wiegand decode` | `--new <bitstring>` | Decodifica formato bitstring ASN.1 |

### 5.2 Escritura y Clonacion

#### Clonacion HID Prox a T55xx

```text
# Leer credencial original
lf hid read

# Clonar a T55xx (usando raw hex de la lectura)
lf hid clone -r 2006ec0c86
```

#### Clonacion iCLASS Legacy

```text
# Dump de la tarjeta iCLASS
hf ic dump

# Simular tarjeta iCLASS
hf ic sim -e <emulator_file>
```

#### MIFARE Classic - Downgrade UID

```text
# Simular MFC con UID que codifica FC y CN
# FC 146, CN 5 en 32-bit MSB:
hf mf sim --1k -u 05009200

# Con 7-byte UID (ignora ultimos 3 bytes)
hf mf sim --1k -u FFFFFFFF000000
```

#### Escribir credencial HID en MFC

```text
# Script lua para codificar PACS HID en MFC
# Ver: hf_mf_sim_hid.lua en client/luascripts/
```

> [!tip] Script para PACS en MFC
> El script `hf_mf_sim_hid.lua` del repo de Proxmark3 permite codificar datos PACS HID en una tarjeta MIFARE Classic. Ver: [proxmark3/client/luascripts/hf_mf_sim_hid.lua](https://github.com/RfidResearchGroup/proxmark3/blob/master/client/luascripts/hf_mf_sim_hid.lua)

### 5.3 Sniffing y Analisis

```text
# Capturar trafico entre lector y tarjeta
hf sniff

# Analizar formatos Wiegand
wiegand decode --new 06951f9a00

# Decodificar bitstring ASN.1 (formato PACS)
# 03 = Tag BIT STRING, 05 = Length, 06 = unused bits
# Resultado: 26 bits -> 10010101000111111001101000
```

---

## 6. Ataques y Tecnicas Red Team

### 6.1 Ataques de Downgrade

> [!warning] Downgrade Attack
> Cuando un lector soporta tecnologias legacy (iCLASS Legacy, MFC, Prox), se puede crear una credencial downgrade que contenga los datos PACS de la credencial segura pero en formato legacy.

#### Downgrade SEOS -> QR Code (debilidad de diseno)

> [!warning] Uso responsable
> Análisis de seguridad. Solo sobre hardware/credenciales propios o con autorización (pentest); sobre sistemas ajenos es ilegal.

Los lectores multi-modal que aceptan formatos degradados (QR) anulan la seguridad de la credencial SEOS — debilidad de configuracion. Cuando un mismo turnstile admite tanto SEOS/NFC como un formato mucho mas debil (un codigo QR en un badge temporal), el control de acceso queda limitado por el formato menos seguro que el lector siga aceptando, y la robustez criptografica de SEOS deja de aportar garantia real. Es una debilidad de diseno/configuracion del lector, no de la credencial SEOS en si. Mitigacion: no habilitar formatos degradados (QR) en lectores que ya operan SEOS, o segmentarlos en flujos y zonas separados.

#### Downgrade iCLASS SE -> Legacy (modelo de amenaza)

El riesgo de fondo es que los lectores multi-tecnologia siguen aceptando formatos legacy (iCLASS Legacy) ademas del perfil seguro (SE/SEOS). Como los mismos datos PACS (FC + CN) viajan en ambos formatos, un lector que conserve legacy habilitado anula en la practica la mejora criptografica de SEOS: la seguridad del sistema queda limitada por el formato mas debil que el lector siga aceptando. Es una **debilidad de diseno** de la configuracion del lector, no de la credencial SE en si. Mitigacion: deshabilitar explicitamente legacy en lectores que ya operan SE/SEOS.

#### Downgrade MFC UID -> Wiegand

```text
# Simular MFC con UID que contiene datos PACS
# El lector lee el UID como CSN y lo interpreta como Wiegand
hf mf sim --1k -u 05009200
# FC: 146, CN: 5 (si lector configurado 32-bit MSB)
```

> [!info] Limitacion del downgrade MFC UID
> Solo funciona con formatos Wiegand de 32 bits o menos. El lector ignora los ultimos 3 bytes de un UID de 7 bytes, solo usa los primeros 4.

### 6.2 Ataques a Wiegand

#### ESPKey - Sniffing Wiegand

> [!info] ESPKey
> Implante de bus Wiegand documentado publicamente (open source, basado en ESP8266) que demuestra que el enlace Wiegand entre lector y controlador no esta autenticado ni cifrado. Su existencia es el argumento defensivo central a favor de migrar a OSDP con Secure Channel.

- **Repositorio**: Open source, basado en ESP8266
- **Clase de debilidad**: El bus Wiegand es texto claro, unidireccional y sin supervision, por lo que un dispositivo intermedio puede observar y manipular las tramas. Por que es debil: no hay integridad ni autenticacion de extremo a extremo en Wiegand.
- **Limitacion**: Solo Wiegand, no OSDP
- **Mitigacion**: Conduit protegido, supervision de tamper y migracion a OSDP cifrado

#### Wiegand Door Simulator DIY

| Componente | Funcion |
|---|---|
| Lector Wiegand | Lee la tarjeta |
| Display | Muestra datos decodificados |
| MCU (ESP32/Arduino) | Decodifica protocolo Wiegand |
| Fuente 12V | Alimentacion del lector |
| Level shifter (opcional) | Adaptar 5V Wiegand a 3.3V MCU |

> [!tip] ESP32 y Wiegand 5V
> El ESP32 original tolera 5V en los pines IO (confirmado por el CEO de Espressif). Sin embargo, para produccion, usar level shifter o al menos un diodo Schottky con pull-up. **No confiar en esto para los variantes C3/S3.**

### 6.3 Ataques BLE a Lectores HID

> [!warning] Uso responsable
> Analisis de seguridad. Solo sobre hardware/credenciales propios o con autorizacion (pentest). Sobre sistemas ajenos es ilegal.

> [!info] "The PACS-man Comes For Us All" (DEFCON)
> Charla sobre ataques BLE a lectores HID con BLE backpack (tcprst et al.). Herramienta publica de referencia: [HID_BLE](https://github.com/startrk1995/HID_BLE).

#### Por que la superficie BLE es una debilidad

El BLE backpack expone una interfaz de gestion/credencial inalambrica en la que el lector trata al dispositivo movil como una tarjeta (smart card emulation). La debilidad consiste en que esa via de configuracion movil amplia la superficie de ataque mas alla del contacto fisico con la tarjeta: cualquier debilidad en el emparejamiento o en la autenticacion de la sesion BLE se vuelve explotable a distancia. El protocolo impone un timeout agresivo (el lector desconecta si la contraparte no responde a tiempo), detalle relevante para entender la robustez de la sesion, no como receta. Implicacion defensiva: deshabilitar BLE cuando no se use y exigir backpacks con sesion autenticada.

### 6.4 Ataques OSDP

> [!warning] Uso responsable
> Analisis de seguridad. Solo sobre hardware/credenciales propios o con autorizacion (pentest). Sobre sistemas ajenos es ilegal.

- **Confidencialidad**: Si el Secure Channel no esta habilitado, el trafico RS-485 viaja en claro y es observable.
- **Debilidad del bus multi-drop**: OSDP es un bus RS-485 compartido entre varios lectores; comprometer fisicamente el punto menos protegido (un lector no critico) expone el segmento completo, porque la confianza es de bus y no por dispositivo. Por que es debil: la topologia multi-drop concentra el riesgo en el eslabon mas accesible.
- **Disponibilidad**: Un bus compartido y sin canal seguro es sensible a interferencia de trafico, lo que afecta la disponibilidad de los lectores del segmento. Mitigacion: Secure Channel obligatorio (SCBK), segmentacion del bus y proteccion fisica de cada drop.
- **Bishop Fox / Mellon**: Herramientas e investigacion publica sobre seguridad OSDP.

> [!tip] Laboratorio OSDP para CypherCon
> Se recomienda MOB (Mobile Online Binding) para que los asistentes no necesiten resetear el lector al reconfigurarlo.

### 6.5 Fingerprinting de Tecnologia de un Lector

> [!warning] Uso responsable
> Analisis de seguridad. Solo sobre hardware/credenciales propios o con autorizacion (pentest). Sobre sistemas ajenos es ilegal.

La Proxmark3 puede caracterizar que tecnologias soporta un lector sin necesidad de una credencial valida: la herramienta es capaz de responder a los distintos wake-ups (14443A, etc.) presentando parametros de tarjeta (ATQA/SAK/RATS) y observar si el lector inicia una autenticacion, ademas de enumerar los AIDs que el lector busca (`hf 14a simaid -t 3 -x`). La implicacion defensiva es que la mera enumeracion de tecnologias soportadas se puede hacer de forma pasiva; un lector que ofrece multiples tecnologias amplia su superficie de ataque (ver downgrade en 6.1).

---

## 7. Formatos Wiegand

### 7.1 Formatos Comunes

| Formato | Bits | FC bits | CN bits | Paridad | Notas |
|---|---|---|---|---|---|
| H10301 | 26 | 8 (bits 1-8) | 16 (bits 9-24) | 2 (even/odd) | Mas comun |
| H10304 | 37 | 16 | 19 | 2 | HID 37-bit FAC+CN |
| Corporate 1000 (C1k48s) | 48 | 22 | 25 | 1 | Formato propietario HID |
| H10302 | 37 | 9 | 27 | 1 | Corporate 1000 std |
| T10801 | 40 | - | - | 2 | TSSI/Thorn (obsoleto) |
| S90156 | 52 | - | - | - | SIEMENS 52-bit |

> [!tip] Determinar formato desconocido
> 1. Obtener el bitstream completo
> 2. Convertir el numero impreso en la tarjeta a binario
> 3. Buscar donde encaja en el bitstream
> 4. Los bits restantes son paridad, FC y padding
> 5. Longitud del bitstream es un indicador clave

### 7.2 Formato de Definicion de Archivo (CDF/EFI) de HID

> [!info] Estructura CDF/EFI
> - **CDF** = Clear text version (legible)
> - **EFI** = CDF cifrado con 3DES
> - Estructura basada en **ASN.1**
> - Define campos: FC, CN, issue level, paridad, etc.

Ejemplo de formato H10301 en ASN.1:

```text
<File>HID Format Definition File</File>
<EncodedFormat>
0x80,0x17,0x48,0x31,0x30,0x33,0x30,0x31,0x2e,0x43,0x44,0x46,...
</EncodedFormat>
```

**Estructura del bitstring ASN.1**:
- Primer byte: numero de bits a ignorar al final
- Tag A2: campo de datos (FC, CN)
- Tag A3: paridad (ubicacion, even/odd, mascara)

### 7.3 Codificacion de Bitstring

```text
# Ejemplo: 26-bit H10301
# 03 05 06 95 1f 9a 00
# 03 = Tag BIT STRING
# 05 = Length
# 06 = unused bits (6 bits sin usar en ultimo byte)
# 95 1f 9a 00 = datos -> 10010101 00011111 10011010 00000000
# Shift right 6 bits -> 10010101000111111001101000 (26 bits)
```

### 7.4 CSN Output Modes en Lectores HID

| Modo | Valor | Descripcion |
|---|---|---|
| 32-BIT_MSB | 0 | Por defecto |
| 32-BIT_LSB | 1 | |
| 26-BIT_with_FC_1 | 2 | Anade FC y trunca |
| 34-BIT_MSB | 3 | |
| 40-BIT_MSB | 4 | |
| 37-BIT_LSB | 5 | |
| 56-BIT_LSB | 6 | |
| 64-BIT_LSB | 7 | |
| 26-BIT_MSB | 8 | |
| 56-BIT_MSB | 9 | |

> [!warning] 7-byte UID y 32-bit MSB
> Cuando un lector esta configurado en 32-bit MSB y se presenta un UID de 7 bytes, **ignora los ultimos 3 bytes**. Solo usa los primeros 4 bytes.

---

## 8. HID SEOS - Deep Dive

### 8.1 Arquitectura SEOS

> [!info] SEOS es "casi estandares abiertos"
> SEOS esta construido casi en su totalidad sobre estandares abiertos (ISO 7816, AES, etc.), pero la implementacion sigue siendo propietaria.

**Capas de seguridad SEOS**:
1. **Privacy encryption**: Cifra el diversificador (anti-tracking)
2. **Diversificador**: Claves ligadas al diversificador (no al UID)
3. **SIO**: Secure Identity Object con datos PACS cifrados
4. **Anti-timing attack**: Usa clave secundaria para evitar ataques de timing

### 8.2 Flujo de Autenticacion SEOS

```text
1. Reader -> Card: Select ADF (lista de AIDs)
2. Card -> Reader: Respuesta cifrada
3. Reader: Si no puede descifrar la respuesta, aborta
4. Reader -> Card: Autenticacion AES
5. Card -> Reader: SIO descifrado con claves del diversificador
```

> [!tip] Anti-timing attack en SEOS
> Si seleccionas un AID que no existe, el lector usa una **clave interna** para responder con el mismo timing que si existiera. Esto previene que un atacante determine que archivos hay en la tarjeta.

### 8.3 SEOS Mobile - Google Wallet y Apple Wallet

- **Google Wallet**: Soporta emulacion NFC de SEOS (HCE)
- **Apple Wallet**: Via acuerdo especial con Apple (Secure Element)
- **AIDs multiples**: Diferentes marcas usan diferentes AIDs para evitar conflictos
- Reader Manager y Mobile Access pueden conflictar si comparten AID

### 8.4 Seguridad de SEOS

| Aspecto | Nivel de seguridad | Notas |
|---|---|---|
| Claves Standard | Bajo | Todas las claves standard son iguales |
| Claves Elite | Alto | AES-KDF, no recuperable |
| H10301 + Standard | Critico | Cualquiera puede pedir tarjetas con tus FC/CN |
| H10301 + Elite | Alto | Necesitas el ICE# para pedir tarjetas |
| Corporate 1000 + Elite | Muy Alto | Formato restringido + claves dedicadas |

> [!warning] H10301 + Standard keys = Clonable
> Con H10301 (26-bit) y claves standard, **cualquiera puede pedir una caja de tarjetas SEOS con los FC/CN que quiera**. Siempre usar Elite o formato restringido.

---

## 9. iCLASS - Ataques y Clonacion

### 9.1 iCLASS Legacy (Standard Security)

- **Claves conocidas**: Las claves standard de iCLASS son publicas
- **loclass**: Ataque que recupera claves elite (legacy KDF)
- **Proxmark3**: Soporte completo para lectura/dump/simulacion

```text
# Ataque loclass
hf iclass loclass
```

> [!info] Nuevas claves Elite usan AES-KDF
> Las claves elite generadas con el nuevo KDF basado en AES **no son recuperables** via loclass. Solo las antiguas (KDF legacy) son vulnerables.

### 9.2 iCLASS SE

- **SIO habilitado**: Los datos PACS van dentro de un SIO cifrado
- **Diversificado**: Las claves dependen del CSN de la tarjeta
- **NR/MAC replay**: Se puede capturar NR/MAC de un lector legitimo para dump
- **SAM requerido**: Para decodificar el SIO se necesita un HID SAM

### 9.3 Downgrade iCLASS SE -> Legacy (modelo de amenaza)

La debilidad es la misma descrita en 6.1: un lector que mantiene iCLASS Legacy habilitado leera datos PACS en claro (bloque 7, segun la configuracion del bloque 6) aunque la credencial legitima sea SE con SIO cifrado. Es decir, la coexistencia de legacy con SE rebaja la seguridad efectiva al nivel del formato legacy. Implicacion defensiva: deshabilitar legacy en lectores SE/SEOS para que el SIO cifrado sea el unico camino aceptado.

> [!warning] Bloque 6 define el formato
> El formato de datos PACS en bloque 7 depende de lo que especifique el bloque 6. Para SR, hay una "A" al inicio del bloque 6.

### 9.4 Config Cards Legacy vs SE

| Tipo | Funciona en SE | Notas |
|---|---|---|
| Legacy Config Card | No | Solo funciona en lectores legacy |
| SE Config Card (JavaCard) | Si | Requerida para lectores SE/Signo |

---

## 10. DESFire y Sistemas Seguros

### 10.1 DESFire EV1/EV2/EV3

> [!tip] DESFire hecho bien es seguro
> Si DESFire esta implementado correctamente (claves fuertes, diversificacion, AES), **no es vulnerabl**e a nivel de tarjeta. Las vulnerabilidades estan en la implementacion del sistema.

| Version | Cifrado | Notas |
|---|---|---|
| DESFire (OG) | 3DES | Side-channel attack (destructivo) |
| DESFire EV1 | 3DES/AES | Side-channel corregido |
| DESFire EV2 | AES-128 | Seguro |
| DESFire EV3 | AES-128/256 | Secure UID, el mas seguro |

### 10.2 SIFER (Inner Range)

- **AID**: `F47300` (mismo para SIFER-U, SIFER-P y SIFER-C)
- **Archivo libre**: Un byte indica el tipo de tarjeta
- **Clave default**: En el diccionario de Proxmark3
- **Claves custom**: Se recomiendan desde 2019 (Security Health Check)
- **Programacion**: Solo se pueden cambiar FC y CN, no crear tarjetas desde cero

### 10.3 ICT (Integrated Control Technology)

- **Formato LF**: Paradox con datos adicionales en bloques T5577
- **DESFire**: Sistema propio con claves derivadas del UID
- **Protege WX/GX**: Controladores con software integrado

### 10.4 Gallagher

- **Clave default AES**: `3112B738D8862CCD34302EB299AAB456` (ya en PM3 repo). Procedencia: clave publica/default documentada en tooling/investigacion publica; no es secreto privado de una instalacion.
- **Claves custom**: Se generan por defecto en instalaciones nuevas
- **Security Health Check**: Herramienta que audita la configuracion
- **Investigacion**: [github.com/megabug/gallagher-research](https://github.com/megabug/gallagher-research)

---

## 11. SAM Modules

### 11.1 Tipos de SAM

| SAM | Funcion | Disponibilidad |
|---|---|---|
| HID iCLASS SE SAM | Decodifica SIO (SE/SEOS) | Descontinuado, dificil de encontrar |
| NXP MIFARE SAM AV2 | MFC/DESFire generic | Disponible pero no sirve para HID |
| NXP MIFARE SAM AV3 | MFC/DESFire generic | Disponible |

> [!warning] SAM HID descontinuado
> HID retiro los lectores OMNIKEY 5321 CL SAM USB y canales de venta de SAMs. Obtener un SAM HID es cada vez mas dificil y caro ($50+ originalmente, ahora $150+).

### 11.2 Uso con Seader

- **Seader**: Herramienta de [bettse](https://github.com/bettse/seader) para decodificar PACS via SAM
- **NARD**: Non-Assa Research Device - PCB para alojar SAM
- **Seader URL**: [https://seader.ericbetts.dev/](https://seader.ericbetts.dev/)

### 11.3 Comandos PCSC para PACS

```text
# Obtener PACS data via PCSC escape commands
# GetContentElement2 (PACS):
ff70076b07a005be0380010400

# GetContentElement (Wiegand):
ff70076b07a005a10380010400
```

> [!info] Estructura ASN.1
> Los comandos PCSC usan TLV/ASN.1. `a005be0380010400` y `a005a10380010400` son estructuras ASN.1. `ContentElementTag` es `implicitFormatPhysicalAccessBits` en ambos casos.

---

## 12. Labs y Setup de Pruebas

### 12.1 DIY Access Controller - Hamspiced

> [!tip] Proyecto Open Source
> [https://github.com/Hamspiced/HID-Arduino-AccessController](https://github.com/Hamspiced/HID-Arduino-AccessController)

**Caracteristicas**:
- Version Arduino Nano y ESP32
- Web interface para administrar tarjetas
- Integracion con Home Assistant
- Soporta formato Wiegand 26-bit
- STLs para impresion 3D incluidos

### 12.2 The Tick - Door Simulator

- **Autor**: proyecto de comunidad (ver repos enlazados)
- **ESP32-C3** basado
- **Estimulos de prueba**: [github.com/jkramarz/TheTick-test-stimuli](https://github.com/jkramarz/TheTick-test-stimuli)
- **Protocolo Paxton**: [github.com/en4rab/sigrok-paxton-pd](https://github.com/en4rab/sigrok-paxton-pd)

### 12.3 Setup de Lab Recomendado

| Componente | Modelo sugerido | Costo aprox |
|---|---|---|
| Controlador | ICT Protege WX | ~$350 |
| Lector | HID iCLASS SE RP40 (eBay) | ~$35-80 |
| Lector LF budget | UHPPOTE + lector Wiegand | ~$30 |
| Cerradura | Electric strike small | ~$15 |
| Fuente | DIN power supply | ~$20 |
| Accesorio | Level shifter 4ch bidireccional | ~$3 |
| Credenciales | T5577 blanks, MFC magic Gen1a | ~$1-2 c/u |

> [!tip] Power para lectores HID
> Los lectores HID funcionan a 5V-16V. A 5V consumen ~90-110mA. Para lectores con Prox + Keypad, usar 12V (5V causa comportamiento impredecible).

### 12.4 Conexion Flipper Zero como Wiegand Reader

| Flipper GPIO | Lector |
|---|---|
| 5V | VCC (5-16V) |
| A7 | Data 0 (blanco) |
| A4 | Data 1 (verde) |
| GND | GND |
| DRAIN | GND (si fuente externa) |

- **App**: Accessor (incluida en Momentum firmware)
- **App**: Wiegand Reader ([github source](https://github.com/jamisonderek/flipper-zero-tutorials/tree/main/gpio/wiegand))

---

## 13. Software y Herramientas

### 13.1 Software de Control de Acceso

| Software | Tipo | Notas |
|---|---|---|
| Doors.Net (Keri) | Propietario | Licencia gratis para installers |
| CredoID | Propietario | Demo limitada a 2 lectores |
| Protege WX/GX (ICT) | Propietario | Software integrado en controller |
| Lenel S2 OnGuard | Enterprise | Costoso |
| Aporta | Open Source | [github.com/bytedreamer/Aporta](https://github.com/bytedreamer/Aporta) |
| Leosac | Open Source | [github.com/leosac/access-control](https://github.com/leosac/access-control) |
| UHPPOTE | Open Source | Para controladores baratos Ali |

> [!info] Doors.Net licencia gratuita
> Se puede solicitar licencia gratuita en [license.kerisys.com](https://license.kerisys.com/). Oficialmente solo para "qualified security installers and system resellers".

### 13.2 Herramientas de Red Team

| Herramienta | Funcion | URL |
|---|---|---|
| Proxmark3 | Lectura/clonacion/ataques RFID | [github.com/RfidResearchGroup/proxmark3](https://github.com/RfidResearchGroup/proxmark3) |
| Flipper Zero | Lectura/emulacion portable | [flipperzero.one](https://flipperzero.one) |
| Seader | Decodificacion PACS via SAM | [github.com/bettse/seader](https://github.com/bettse/seader) |
| ESPKey | Implant Wiegand | Open source |
| Odo | Clonacion automatizada | [github.com/Red-Team-Alliance/Odo](https://github.com/Red-Team-Alliance/Odo) |
| Desconocido | Alternativa a Odo | - |
| Whistler | Door alarm tool | [github.com/atucom/Whistler](https://github.com/atucom/Whistler) |
| HID_BLE | BLE attack tool | [github.com/startrk1995/HID_BLE](https://github.com/startrk1995/HID_BLE) |
| Gallagher Research | Analisis Gallagher | [github.com/megabug/gallagher-research](https://github.com/megabug/gallagher-research) |

### 13.3 Herramientas de Ingenieria Inversa

| Herramienta | Uso |
|---|---|
| dnSpyEx | Decompilacion .NET |
| DotPeek | Decompilacion .NET (gratuito) |
| de4dot | Deobfuscacion .NET |
| Sigrok | Analisis de protocolos |

### 13.4 Proxmark3 via Termux

> [!tip] Proxmark3 en Android
> Se puede ejecutar el cliente Proxmark3 via Termux en Android. Util para red teaming en campo: en discusiones de comunidad se ha descrito incluso reversear formatos de badge RFID desde el movil sobre la marcha.

---

## 14. Troubleshooting

### 14.1 Problemas Comunes con Soluciones

| Problema | Solucion | Referencia |
|---|---|---|
| Lector elite key no se puede configurar | Firmware corruption via serial para de-elitar | [[#4.4 Reader Manager]] |
| Flipper no emula MFC en lectores Salto | Salto usa calidad de reloj variable; probar angulo de 45 grados | |
| OSDP no responde en ESP32 | Orden correcto: pin config -> UART init -> mode set | [[#2.2 OSDP]] |
| No se encuentran SAMs para comprar | pc-Canada, deploydepot (escaso); RTA los vende con NARD | [[#11.1 Tipos de SAM]] |
| Reader Manager deshabilita config cards | Re-habilitar via MOB o config card | [[#4.5 Config Cards]] |
| Lector brickeado tras FW update | Posiblemente recuperable via serial (observado en comunidad) | |
| BLE backpack fried tras FW update | Verificar pines con microscopio; puede ser module brickeado | |
| Hikvision controller no abre puerta con tarjeta | Verificar DIP switch del lector, wiring del relay, access levels | |
| Salto no lee DESFire pero si fobs | Verificar ribbon cable (kinked ribbon = causa comun en 80+ locks) | |
| `lf hid brute` con FC fijo | Usar `--field cn` en lugar de `--field fc` | [[#5.1 Deteccion y Lectura de Credenciales]] |
| ICT Protege WX no responde emails | Usar link de registro de distribuidor (Inaxsys) | |
| Lector no lee credencial dual LF+HF | El lector prioriza HF antes que LF; usar tag single-tech | |
| Loclass en Flipper no hace nada | iCLASS probablemente deshabilitado en el lector; verificar con reader real | |

### 14.2 De-eliting de Lectores HID

> [!warning] Uso responsable
> Procedimiento de mantenimiento aplicable unicamente a **lectores de tu propiedad** (p. ej. recuperar para laboratorio un lector elite comprado de segunda mano). Manipular lectores ajenos es ilegal.

> [!warning] Proceso riesgoso
> El proceso de de-eliting puede brickear el lector permanentemente. Solo intentarlo si se tiene experiencia.

**Proceso **:

1. Usar firmware especifico via serial (RS-485)
2. **NO** hacer backup/restore del filesystem
3. El firmware detecta filesystem corrupto, lo borra y recrea sin claves
4. Aplicar config cards custom para restaurar funcionalidad basica
5. Aplicar factory reset card y factory key config card

**Riesgos**:
- Si se carga FW con Prox pero no hay chip Prox -> brick
- Si se carga FW equivocado -> brick
- Si el SAM entra en modo update y se reinicia -> dead reader hasta extraer fisicamente el SAM
- Se quemaron ~50 lectores desarrollando este proceso

**Alternativa**: en la comunidad se ha ofrecido intercambiar lectores elite por lectores standard a coste de envio (US/Canada).

### 14.3 Firmware de Lectores Bricked

| Estado del LED | Significado | Recuperable? |
|---|---|---|
| Colores -> Rosa -> Rojo solido | FW corrupto | Posiblemente via serial |
| Parpadeo rapido constante | SAM bricked | Posible via FW card |
| No enciende | Hardware muerto | No |
| Verde solido inesperado | Config anomaly | Si, via config card |

### 14.4 Salto DESFire no Lee

> [!warning] Ribbon cables defectuosos de fabrica
> En un caso documentado, 80 de 339 cerraduras Salto tenian ribbon cables danados de fabrica, causando fallo al leer DESFire (que requiere mas potencia). Los fobs funcionaban porque consumen menos. Solucion: reemplazo de modulo lector.

---

## 15. Recursos y Referencias

### 15.1 Charlas y Presentaciones

| Charla | Evento | Tema | URL |
|---|---|---|---|
| SEOS/DESFire Relay | DEFCON | Relay attacks | [YouTube](https://www.youtube.com/watch?v=rogtZjpyoVQ) |
| Badge of Shame (OSDP) | DEFCON 31 | Vulnerabilidades OSDP | Bishop Fox |
| The PACS-man Comes For Us All | DEFCON | BLE attacks on HID | tcprst et al. |
| Open Sesame (Idemia Sigma) | Recon24 | Idemia Sigma Lite system | |
| Throwing Away the Keys | - | SEOS vulnerabilities | BitFlip / Mistial Dev |
| Custom Antenna for Gallagher | OzSec LockCon / Kawaii Con | Long range antenna | [YouTube](https://youtu.be/brhXqyidiKo?t=2893) |
| Antenna Design | - | Antenna design challenges | charla de comunidad |

### 15.2 Documentacion Oficial HID

| Documento | URL |
|---|---|
| HID Best Practices | [PDF](https://www.hidglobal.com/sites/default/files/documentlibrary/HID-Physical-Access-Control-Best-Practices-Recommendations-PSA-Ready.pdf) |
| OMNIKEY 5022 Developer Guide | [PDF](https://www.hidglobal.com/sites/default/files/documentlibrary/PLT-03092%20A.2%20-%20OMNIKEY%205022%20Software%20Developer%20Guide.pdf) |
| HID OMNIKEY Sample Codes | [GitHub](https://github.com/hidglobal/HID-OMNIKEY-Sample-Codes) |
| OSDP Verified Products | [SIA](https://www.securityindustry.org/industry-standards/open-supervised-device-protocol/sia-osdp-verified/sia-osdp-verified-products/) |
| HID Signo Programming Guide | [PDF](https://www.hidglobal.com/documents/hid-signo-programming-stand-installation-guide) |
| Protege WX Credential Types | [PDF](https://ict.co/media/bnrama01/an-218_configuring_credential_types_in_protege_wx.pdf) |

### 15.3 Compras y Proveedores

| Item | Proveedor | Notas |
|---|---|---|
| SAM HID | Red Team Tools / RTA | ~$150, incluye NARD |
| Lectores HID usados | eBay | Evitar ICE# (elite) |
| Config Cards | HID via distribuidores | Retail = uso ilimitado |
| CP1000 Encoder | HID distribuidores | ~$1,200-$1,500 |
| OSDP DTK | JMAC / Anixter | ~$500-$1,000, bajo NDA |
| T5577 blanks | AliExpress | ~$0.50-1 c/u |
| MFC Magic Gen1a | AliExpress | ~$1-2 c/u |
| FPC Security Controller | FPC Security | Rebranded Chinese, UID only |
| UHPPOTE Controller | AliExpress | Barato, software open source |
| Phoenix Terminal Blocks | Multiple | 3.5mm pitch (no confundir con 3.81mm) |

### 15.4 Herramientas de Desarrollo

| Herramienta | Uso |
|---|---|
| Zephyr OSDP | Libreria OSDP embebida ([GitHub](https://github.com/zephyrproject-rtos/zephyr/blob/main//samples/subsys/mgmt/osdp/)) |
| HID SE OSDP DTK | Development Kit para OSDP con SAM |
| HID Sample Codes | Codigo para hablar con SAMs ([GitHub](https://github.com/hidglobal/HID-OMNIKEY-Sample-Codes)) |
| Paxton Protocol Decoder | [GitHub](https://github.com/en4rab/sigrok-paxton-pd) |
| The Tick Test Stimuli | [GitHub](https://github.com/jkramarz/TheTick-test-stimuli) |

### 15.5 Productos y Noticias Relevantes

| Producto/Evento | Descripcion |
|---|---|
| HID Ink1000 | Impresora de ID (descontinuada rapidamente) |
| HID Linq | Portal centralizado para gestion de lectores |
| HID Prox Premier | Lector nuevo con cuerpo RevE + SEOS + 125kHz |
| HID Signo White | Lectores Signo en color blanco (4 variantes) |
| ASSA Abloy Ransomware | Attack en marzo 2025 |
| HID Mobile Access en Wallet | Soporte Google Wallet y Apple Wallet para SEOS |
| Boscloner v2 | Scam (v1 era legitimo) |
| Yale + MFC Cloning | Yale reconocio que MFC es clonable |

### 15.6 Field Detector

> [!tip] Detector de campo RFID
> [dangerousthings.com/product/rdc/](https://dangerousthings.com/product/rdc/) - Detector de campo que indica visualmente si un lector es LF o HF. Pequeno, cabe en la cartera.

---

## Crosslinks

- [[Proxmark3 - Comandos y Scripts]]
- [[iCLASS - Ataques y Clonacion]]
- [[MIFARE - Clonacion y Seguridad]]
- [[Wiegand - Protocolo y Ataques]]
- [[OSDP - Protocolo y Seguridad]]
- [[SEOS - Seguridad y Ataques]]
- [[DESFire - Implementaciones]]
- [[Red Team - Tecnicas Fisicas]]
- [[RFID - Low Frequency]]
- [[RFID - High Frequency]]
- [[SAM Modules - Uso y Adquisicion]]
- [[Lectores HID - Modelos y Configuracion]]
- [[Troubleshooting - RFID y PACS]]

---
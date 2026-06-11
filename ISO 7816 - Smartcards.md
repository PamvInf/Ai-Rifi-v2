---
title: "ISO 7816 - Smartcards"
aliases:
 - ISO7816
 - Smartcards
 - Smart Card
 - ISO 7816
 - Contact Smart Card
tags:
 - ISO7816
 - smartcard
 - Proxmark3
date: 2026-06-08
---

# ISO 7816 - Smartcards

### Configuracion T=1 via SEC1210

Para configurar T=1 despues del ATR, se envia `CCID_MESSAGE_TYPE_PC_to_RDR_SetParameters` al SEC1210:

```
# Secuencia tipica:
# 1. ATR llega como CCID_MESSAGE_TYPE_RDR_to_PC_DataBlock
# 2. Se envia SetParameters para T=1
# 3. A partir de ahi, todas las comunicaciones usan T=1
```

> [!tip] Referencia CCID
> El estandar CCID (USB Chip/Smart Card Interface Devices) define los comandos:
> https://www.usb.org/sites/default/files/DWG_Smart-Card_CCID_Rev110.pdf
> Pagina 26: `PC_to_RDR_IccPowerOn` (opcode 0x62)

### Codigos CCID UART para SEC1210

```
# Prefijo obligatorio para comandos CCID sobre UART:
03 06 # SYNC + CTRL (definidos en documentacion SEC1211)
# Ejemplo completo:
03 06 62 00 00 00 00 01 01 00 00 00 67
# ^^ = IccPowerOn
```

---

## Estructura de Comandos APDU

### Formato General APDU

| Campo | Tamanho | Descripcion |
|-------|---------|-------------|
| CLA | 1 byte | Clase de instruccion |
| INS | 1 byte | Codigo de instruccion |
| P1 | 1 byte | Parametro 1 |
| P2 | 1 byte | Parametro 2 |
| Lc | 0/1/3 bytes | Longitud de datos de comando |
| Data | variable | Datos del comando |
| Le | 0/1/2/3 bytes | Longitud esperada de respuesta |

### Respuesta APDU

| Campo | Tamanho | Descripcion |
|-------|---------|-------------|
| Data | variable | Datos de respuesta |
| SW1-SW2 | 2 bytes | Status Word (ej: `90 00` = exito) |

### APDUs Comunes

| CLA | INS | Nombre | Descripcion |
|-----|-----|--------|-------------|
| `00` | `A4` | SELECT | Seleccionar aplicacion/archivo por AID |
| `00` | `B0` | READ BINARY | Leer datos binarios |
| `00` | `D6` | UPDATE BINARY | Escribir datos binarios |
| `00` | `A4` (P1=04) | SELECT AID | Seleccionar aplicacion por AID |
| `00` | `A4` (P1=09) | SELECT FILE | Seleccionar archivo |

### Ejemplo: Calypso Card APDUs

```java
// Desde una app Android que lee tarjetas Calypso:
selectApplicationApdu = new Apdu(0x00, 0xA4, 0x04, 0x00, byteArrayFromString, false, null, 96, null);
selectFileApdu = new Apdu(0x00, 0xA4, 0x09, 0x00, new byte[]{0}, false, null, 64, null);
```

Para ejecutar esto en Proxmark3:
```
hf 14a apdu -k -sd 00A40400<LC><AID>
```

---

## Comandos Proxmark3 para Smartcards

### Comandos Principales

| Comando | Parametro | Descripcion |
|---------|-----------|-------------|
| `smart info` | | Obtener informacion de la tarjeta inteligente (ATR, etc.) |
| `smart info` | `-v` | Modo verbose para diagnostico |
| `smart reader` | | Intentar seleccionar y leer la tarjeta |
| `smart reader` | `-v` | Modo verbose |
| `smart setclock` | `--16mhz` | Cambiar velocidad de reloj del SIM module |
| `smart upgrade` | `-f <firmware.bin>` | Actualizar firmware del SIM module |
| `smart raw` | `<APDU hex>` | Enviar APDU crudo a la tarjeta |
| `hf 14a apdu` | `-k -sd <hex>` | Enviar APDU via interfaz 14a (contactless) |
| `hf 14a list` | | Listar trafico 14a sniffed |
| `hf iclass sam` | | Interactuar con SAM iCLASS (PoC, solo Legacy) |
| `hw status` | | Ver estado del hardware (incluye version SIM module) |
| `hw version` | | Ver version de hardware |

### Firmware del SIM Module

| Version | Notas |
|---------|-------|
| v4.42 | Ultima version conocida (2026) |
| sim014.bin | Firmware actual, codigo fuente en https://github.com/gentilkiwi/kproxmark3_sim |

> [!warning] Actualizar SIM Module
> El comando `smart upgrade -f sim014.bin` puede **bricar** el SIM module si se interrumpe. Asegurarse de que la conexion USB sea estable y que nadie desconecte el dispositivo durante el proceso.

### Compilar Proxmark3 desde Fuente (RDV4)

```bash
# Crear Makefile.platform
cat > Makefile.platform <<'EOF'
PLATFORM=PM3RDV4
INSTALLSUDO=sudo
EOF

# Compilar
make clean
make -j$(nproc)
```

---

## Tarjetas de Memoria SLE4442

### Descripcion

La SLE4442 es una tarjeta de **memoria** con autenticacion, **no** una tarjeta inteligente (smartcard). Usa un protocolo diferente al ISO 7816 estandar.

| Caracteristica | Valor |
|----------------|-------|
| Tipo | Tarjeta de memoria con proteccion |
| Protocolo | Serial (similar a UART pero diferente de T=0/T=1) |
| Clock tipico | 50 kHz |
| Almacenamiento | 256 bytes EEPROM |
| Proteccion | 3 bytes PSC (Programmable Security Code) |
| PSC por defecto | `CC 01 XX` (factory: los 3 bytes pueden ser `FF FF FF` o similar) |

> [!info] Diferencia Clave
> Una SLE4442 **no responde al ATR**. Si `smart info` no devuelve nada con una tarjeta de contactos, es probable que sea una tarjeta de memoria como la SLE4442.

### Lectura con ACR40U

El lector **ACS ACR40U** soporta tarjetas de memoria. Seccion 8.2 del manual describe los comandos.

**Pasos para leer:**
1. Instalar driver ACS CCID: https://github.com/acshk/acsccid
2. Conectar con pyscard como protocolo T=1 en modo shared
3. Usar APDUs vendor-specific para cambiar a modo tarjeta de memoria
4. Leer/escribir la memoria de la tarjeta

**Configuracion con pyscard:**
```python
from smartcard.System import readers
from smartcard.scard import SCARD_SHARE_SHARED, SCARD_PROTOCOL_T1

r = readers()[0]
connection = r.createConnection()
connection.connect(mod=SCARD_SHARE_SHARED, protocol=SCARD_PROTOCOL_T1)
```

### Sniffing del PSC

> [!warning] Dificultad del PSC
> El PSC de 3 bytes se envia en claro durante la autenticacion, pero capturarlo con un logic analyzer requiere:
> - Sample rate adecuada (minimo 2x la frecuencia, recomendado 4x+)
> - Sincronizacion correcta con el protocolo serial
> - Decodificacion manual del stream de bits

**Experiencia reportada en comunidad:**
- Intentos con sample rates de 100kHz, 4MHz, 16MHz, 24MHz
- Solo consiguio capturar el primer byte del PSC (`CC 01 74`)
- Los otros dos bytes no aparecen claramente en las capturas
- Posible solucion: usar un lector documentado y enviar comandos de lectura directa al area de PSC una vez autenticado

### SLE4442 en Proxmark3

> [!warning] No Soportado
> El firmware del SIM module del PM3 **no puede** comunicarse con tarjetas de memoria SLE4442. En un caso practico se intento parchear el firmware, pero se desistio por el riesgo de inutilizar el modulo. Se necesita un lector dedicado como el ACR40U.

---

## Investigacion en Tarjetas de Identidad TCKK Turca

### Contexto

Las tarjetas de identidad turcas (TCKK - Turkiye Cumhuriyeti Kimlik Karti) usan un OS de smartcard propio llamado **AKiS** (literalmente "smartcard operating system").

### AIDs (Application Identifiers) de la TCKK

| AID | Applet | Acceso |
|-----|--------|--------|
| AID 1 (Identity Verification) | Verificacion de identidad | Accesible con PIN/CAN |
| AID 2 (e-Imza) | Firma electronica | Requiere PIN2 (desconocido) |
| AID 3 | TCKKEK | Requiere autenticacion de rol con CVC certs + biometria (kiosk) |
| AID 4 | - | Requiere autenticacion de rol online/offline con TPM |

### PIN, CAN y PEN

| Concepto | Descripcion |
|----------|-------------|
| PIN | Codigo de acceso principal |
| CAN (Card Access Number) | Numero de 6 digitos en la tarjeta; requerido tras 2 PINs incorrectos |
| PEN | Numero en el reverso de la tarjeta; equivalente a la CAN alemana |
| PIN2 | Usado para e-Imza; no se encuentra en la documentacion estandar |

> [!tip] Similaridad con Personalausweis Aleman
> Ave y linuxgemini descubrieron que el sistema TCKK es practicamente una copia del Personalausweis aleman. La estructura de PIN/CAN/PEN es identica.

### Estandares TSE Relevantes

| Estandar | Contenido | Paginas |
|----------|-----------|---------|
| TS 13585 (Ek B, B.1.2) | Referencia a PIN2 | - |
| TS 13678 | Verificacion de identidad (jackpot, 218 paginas) | 218 |
| TS 13679 | Verificacion de identidad | - |
| TS 13680 | Verificacion de identidad | - |
| TS 13681 | Verificacion de identidad | - |

### Infraestructura de Certificados

| Recurso | URL |
|---------|-----|
| CVC Public Directory | http://depo.tckk.gov.tr/cyshs/ |
| CRL | http://depo.tckk.gov.tr/kyshs/kyshs.v1.crl |
| OCSP | cisdupkyshsv1.tckk.gov.tr |

### Verificacion de Certificados con OpenSSL

```bash
# Verificar contra CRL (puede fallar si CRL expiro)
openssl verify -crl_check -CAfile ca.pem -CRLfile crl.pem cert.pem

# Ignorar tiempo (si CRL expiro)
openssl verify -no_check_time -crl_check -CAfile ca.pem -CRLfile crl.pem cert.pem
```

> [!info] CRL No Actualizada
> Ave encontro que la CRL de TCKK no se actualizaba a tiempo, causando que la verificacion fallara incluso con certificados validos. Se uso `-no_check_time` como workaround.

### Publicaciones

| Autor | Recurso | URL |
|-------|---------|-----|
| linuxgemini | Blog: Reversing Turkish ID Cards | https://blog.linuxgemini.space/reversing-into-the-depths-of-turkish-id-cards |
| ave | TCKK Verification Post | https://wf.lavatech.top/ave/tckk-verification |
| ave | TCKK Tools (GitLab) | https://gitlab.com/a/tckktools |

---

## SAM - Secure Access Module

### Descripcion

Un SAM es un modulo de seguridad que se usa como tarjeta inteligente para realizar operaciones criptograficas (descifrado de credenciales, autenticacion mutua, etc.).

### SAMs HID y Proxmark3

> [!info] Soporte en PM3
> En la comunidad se implemento un PoC (`hf iclass sam`) que demuestra que se puede usar un **HID SAM** en el SIM module del RDV4 para leer credenciales **iCLASS Legacy**.

| Funcionalidad | Estado |
|---------------|--------|
| iCLASS Legacy PACS | Funcion (PoC implementado) |
| iCLASS SR | No implementado |
| iCLASS SE | No implementado |
| MFC (Mifare Classic) | No implementado |
| DESFire | No implementado |
| SEOS | No implementado |

> [!tip] Referencia para Desarrollo
> - Seader app para Flipper Zero: https://seader.ericbetts.dev/
> - Habilitar debugging en Seader para observar la comunicacion SAM

### Tipos de SAM HID

| Tipo | Formato | Notas |
|------|---------|--------|
| Elatec | Mini-SIM con chip elevado | Chip en el lado de los contactos |
| RFideas | Mini-SIM con chip elevado | Chip en el lado opuesto |
| NARD Board | Formato especifico | Board de desarrollo |
| Plastic HID SAM | Formato ID-000 completo | Similar a una SIM normal |

### NXP SAM Av3

Caracteristicas de depuracion reportadas en comunidad:
- Clock visible a 5 MHz (200 nS)
- Linea DATA necesita resistencia pull-up de 20K a VCC
- La sonda del osciloscopio puede cargar el circuito (solucion: resistencia de 1K en serie con la punta)

> [!tip] Deteccion de SAM en SEC1210/SEC1211
> El SEC1211 maneja la deteccion de tarjeta internamente. Cuando se inserta una tarjeta, envia `50 03` (inserted) y `50 02` (removed) por UART.

---

## Emulacion y Simulacion ISO 7816

### Simulacion de Tag Tipo 4 con APDU State Machine

> [!info] Estado Actual (2022-2025)
> No es posible facilmente mediante Lua scripts en PM3. En la comunidad se desarrollo un standalone mode que lo hace pero sin Lua. Se requiere compilacion y flash del firmware para cada cambio.

**Limitaciones:**
- Los Lua scripts del PM3 no tienen acceso directo a `ExchangeAPDU14a`
- El tiempo de respuesta es critico; tener el codigo cerca del hardware ayuda
- Se puede configurar timeouts largos entrando en modo `14a-4`

**Alternativa con Android:**
- Crear una app Android con Host Card Emulation
- Repositorio base: https://github.com/justinribeiro/android-hostcardemulation-sample

### Simulacion de ntag216 con NDEF

```
# Para simular un ntag216 con NDEF especifico:
# Se necesita conocer el mensaje NDEF exacto que espera el lector
# Sniffea el trafico o decompila la app para determinar el payload
```

> [!tip] WTX (Waiting Time Extension)
> Durante operaciones largas (firma, desbloqueo con PIN), los tags NFC envian WTX (`F2 20 1A 70`) para extender el timeout. Esto es parte de ISO 14443-4 / ISO 7816. El tiempo de espera se negocia en el RATS.

---

## Hardware y Lectores

### Lectores Recomendados

| Lector | Tipo | Notas |
|--------|------|-------|
| Proxmark3 RDV4 | Multi-RF + Contact | Via SIM module |
| ACS ACR40U | USB Contact | Soporta tarjetas de memoria (SLE4442) |
| ACS ACR40T | USB-C Contact | Ultra compacto (tamano de tarjeta) |
| ACS ACR39U | USB Contact | Con tapa; mas espacio para SAMs gruesos |
| ACS ACS38U | USB Contact | Basico |
| SIMtrace2 | Sniffer | https://osmocom.org/projects/simtrace2/wiki |
| HydraBus | Herramienta | Soporte ISO 7816 |
| SEC1210 Mikroe | Modulo | Para desarrollo embebido |
| InfinityUSB | USB | Lector programable con SDK propio |

> [!warning] Compatibilidad Fisica de SAMs
> Los SAMs HID (especialmente Elatec) son mas gruesos que una SIM normal. Lectores tipo slot (ACR40T) pueden no admitirlos. Lectores con tapa (ACR39U) son mas flexibles; puede ser necesario limar algo de plastico.

### Adaptadores y Breakouts

| Producto | Descripcion | URL |
|----------|-------------|-----|
| SIM Extender | Adaptador SIM a protoboard | AliExpress (buscar "simcard extender" o "iso7816 extender") |
| Adaptador SIM-to-ID1 | Ribbon cable para tarjeta completa | AliExpress |
| PCBite | Probadores hands-free para PCB | https://sensepeek.com/pcbite-20 |
| SIM Breakout (AliExpress) | Adaptador simple con header | https://fr.aliexpress.com/item/1005005272744876.html |

### Modificacion del Adaptador PM3 RDV4

En un caso practico se modifico el adaptador que viene con el PM3-RDV4 para agregar conexiones de logic analyzer, usando un adaptador de tarjeta a formato 1FF (tarjeta completa) para insertar en el slot.

### Pines ISO 7816-2

```
 __
 C1 | | C5
 VCC |__| GND
 C2 | | C6
 RST |__| SPU (no estandar)
 C3 | | C7
 CLK |__| I/O
 C4 | | C8
 (AUX1) |__| (AUX2/USB)
```

| Contacto | Nombre | Descripcion |
|----------|--------|-------------|
| C1 | VCC | Alimentacion |
| C2 | RST | Reset |
| C3 | CLK | Clock |
| C4 | AUX1 | Reservado / USB en algunos chips |
| C5 | GND | Tierra |
| C6 | SPU | Programacion / Supplier (no siempre usado) |
| C7 | I/O | Datos (half-duplex) |
| C8 | AUX2 | Reservado / USB en algunos chips |

> [!info] Contactos C4 y C8
> Estos contactos extra (presentes en conectores de 8 pines como el J3R180) estan definidos como AUX1 y AUX2. Usos documentados:
> - USB en algunos HSMs (ej: bitcoin HSM con USB sobre estos pines)
> - Antena en algunas tarjetas duales (contact + contactless)
> - Genericamente definidos como RFU (Reserved for Future Use)
> - Algunos chips Ok3121 los tienen pero no se usan

---

## Herramientas de Software

### Software para Interactuar con Smartcards

| Herramienta | Plataforma | Tipo | URL |
|-------------|------------|------|-----|
| Cardpeek | Win/Mac/Linux | GUI, scripts Lua | https://github.com/L1L1/cardpeek |
| pcsc-tools | Linux | CLI | http://ludovic.rousseau.free.fr/softwares/pcsc-tools/ |
| pyscard | Python | Libreria | pip install pyscard |
| pyapdutool | Python | Herramienta APDU | - |
| pyResMan | Python | Resource manager | - |
| scscripter | Windows | Scripting BASIC-like | - |
| SpringCard Quickstart | Windows | Comercial (gratis) | https://www.springcard.com/en/springcard-quickstart-for-pc-sc |
| NXP TagInfo | Android | App movil | Google Play |
| Wireshark | Multi | Captura USB/CCID | https://www.wireshark.org/ |

### Scripts Utiles

| Script                  | Autor           | Descripcion                                | URL                                                                   |
| ----------------------- | --------------- | ------------------------------------------ | --------------------------------------------------------------------- |
| APDU trace parser       | mrtn            | Convierte trazas PM3 a pcap y extrae APDUs | https://gist.github.com/martinpaljak/1de5959012587626eb96f3a33ad06a50 |
| APDU trace parser (PHP) | Mistial Dev     | Parsea logs de trazas en formato legible   | Compartido en la comunidad                                            |
| Calypso Lua script      | Cardpeek        | Lectura de tarjetas Calypso                | `dot_cardpeek_dir/scripts/calypso.lua`                                |
| T=1 Implementation      | bettse (seader) | Implementacion T=1 para SEC1210 en C       | https://github.com/bettse/seader/blob/main/t_1.c                      |
| CCID Implementation     | bettse (seader) | Logica CCID para SEC1210 en C              | https://github.com/bettse/seader/blob/main/ccid.c                     |

### Codigo de Referencia ANSSI

La agencia francesa de ciberseguridad ANSSI tiene codigo para leer tarjetas en STM32 via USART:
- T=1 completamente implementado
- T=0 no implementado

---

## Sniffing y Logic Analyzer

### Configuracion Tipica para Sniffing

**Hardware necesario:**
- Logic analyzer (cualquiera desde $5 clone Saleae hasta Saleae original)
- Adaptador SIM/smartcard con acceso a los contactos
- Cables finos (recomendado: alambre de 0.1mm con toque de superglue)

**Conexiones minimas:**
```
GND -> GND del logic analyzer
I/O -> Canal 1 del LA
CLK -> Canal 2 del LA (opcional, para sincronizacion)
```

### Sample Rate Recomendada

> [!tip] Nyquist-Shannon
> La sample rate debe ser **mayor a 2x** la frecuencia de la senal. En la practica, se recomienda **3x a 4x** o mas.
> - Senal de 100 kHz -> capturar a minimo 200 kHz, recomendado 400 kHz+
> - Para la mayoria de tarjetas, incluso los LAs mas baratos (24 MHz) son suficientes

| Frecuencia senal | Sample rate minima | Recomendada |
|-------------------|--------------------|----|
| 50 kHz (SLE4442) | >100 kHz | 4 MHz+ |
| 9600 bps (ATR) | >19.2 kHz | 1 MHz+ |
| 3 MHz (TPM) | >6 MHz | 12 MHz+ |

### Decodificacion con PulseView/Saleae

1. Usar el decoder **UART** o **ISO 7816** del software
2. Configurar baud rate y timing manualmente
3. Para Saleae: existe plugin especifico ISO 7816
4. Para PulseView: decoder UART funciona, ajustar parametros

> [!info] Echo Local
> Recordar que ISO 7816 usa half-duplex. Cuando el lector envia datos al I/O pin, la senal va tanto al TX como al RX, produciendo eco local.

### Alternativas a Logic Analyzer

| Metodo | Descripcion |
|--------|-------------|
| SIMtrace/SIMtrace2 | Dispositivo dedicado para sniffing SIM/smartcard |
| Proxy DLL | Hookear las DLLs del lector en Windows para capturar trafico |
| Wireshark USB | Capturar comunicacion USB del lector al PC |
| Seader | Usar Flipper Zero como adaptador SAM con modo passthrough UART |

---

## Troubleshooting

### Problemas Comunes y Soluciones

| Problema | Causa | Solucion |
|----------|-------|----------|
| `smart card timeout` | Tarjeta no responde; posible tarjeta de memoria (SLE4442) o mala conexion | Verificar tipo de tarjeta; probar con SIM real para confirmar que el SIM module funciona |
| `smart card select failed` | Tarjeta no detectada o modulo SIM no funciona | Verificar `hw status` para version del SIM module; actualizar firmware con `smart upgrade` |
| `FAILED` junto a SIM module version | Firmware del SIM module corrupto o incompatible | Actualizar firmware: `smart upgrade -f sim014.bin` |
| `Invalid ATR first byte` | La tarjeta no es ISO 7816 estandar | Puede ser tarjeta de memoria, TPM, o protocolo propietario |
| Tarjeta de 5V en PM3 | PM3 funciona a 3.3V; algunas tarjetas necesitan 5V | Usar lector externo que soporte 5V |
| `timeout while waiting for reply` durante smart upgrade | Comunicacion interrumpida durante flash del SIM module | No desconectar; reintentar con conexion USB estable |
| SAM no detectado | Tipo T incorrecto o ATR no reconocido | Probar T=1; verificar que el lector soporte el tipo de SAM |
| Linea DATA sin senal en osciloscopio | Falta pull-up o sonda carga el circuito | Agregar pull-up de 20K a VCC; agregar resistencia de 1K en serie con la punta |
| WTX loop infinito en APDU | El token es lento para operaciones complejas | Aumentar timeout; el FWT se negocia en RATS |
| CRL expirada en verificacion OpenSSL | CRL no actualizada por el CA | Usar `-no_check_time` como workaround temporal |
| ATR no parseable | Dispositivo usa protocolo propietario sobre pads 7816 | Comparar con trafico real capturado; puede no ser un ATR real |
| SEC1210 no comunica con tarjeta | Baud rate incorrecto o ATR no estandar | Verificar 115200 baud; probar T=0 y T=1; algunos chips rechazan ATRs no estandar |
| Tarjeta no responde en Cardpeek | Protocolo no soportado o tarjeta defectuosa | Probar con otro lector; verificar si es tarjeta de memoria |
| Reader card slot no detecta SAM grueso | SAM tipo Elatec tiene chip elevado | Usar lector con tapa (ACR39U); puede requerir limar plastico |

### Diagnostico Paso a Paso

```
# 1. Verificar hardware
hw version
hw status

# 2. Probar con tarjeta conocida (SIM o tarjeta bancaria)
smart info

# 3. Si no funciona, probar cambio de clock
smart setclock --16mhz

# 4. Si sigue fallando, actualizar SIM module
smart upgrade -f /usr/local/share/proxmark3/firmware/sim014.bin

# 5. Verificar version del cliente PM3
# (compilar desde fuente para la ultima version)
```

> [!warning] Arch Linux y Versiones Antiguas
> Los paquetes de Arch Linux pueden tener versiones antiguas del cliente PM3. Compilar desde fuente para asegurar la ultima version.

---

## Recursos y Documentacion

### Estandares

| Documento | Descripcion |
|-----------|-------------|
| ISO/IEC 7816-3 | Protocolos de transmision y senales electricas |
| ISO/IEC 7816-4 | Comandos APDU y estructura de archivos |
| ISO/IEC 7816-15 | Criptografia |
| CCID Rev 1.10 | USB Chip/Smart Card Interface Devices |
| TS 13585-13681 | Estandares turcos para TCKK |

### Documentos Tecnicos

| Recurso | Descripcion | URL |
|---------|-------------|-----|
| ST AN2609 (DM00053351) | Excelente explicacion ISO 7816 | https://www.st.com/resource/en/application_note/dm00053351.pdf |
| SEC1210 Datasheet | Controlador smartcard UART | https://ww1.microchip.com/downloads/aemDocuments/documents/OTH/ProductDocuments/DataSheets/00001561E.pdf |
| SEC1210 UART Testing | Testing minimal en Windows | https://microchip.my.site.com/s/article/SEC1210-URT--Minimal-UART-Testing-on-Windows |
| CCID Spec | Especificacion USB CCID | https://www.usb.org/sites/default/files/DWG_Smart-Card_CCID_Rev110.pdf |
| ACR40U Manual | Comandos para tarjetas de memoria | https://www.acs.com.hk/download-manual/13360/REF-ACR40U-1.01.pdf |
| SLE-66C321PE | Datasheet Infineon TPM | https://www.digikey.com/htmldatasheets/production/70938/0/0/1/SLE-66C321PE.pdf |
| SIMtrace2 | Sniffer de smartcard | https://osmocom.org/projects/simtrace2/wiki |

### Codigo Fuente y Proyectos

| Proyecto | Descripcion | URL |
|----------|-------------|-----|
| Seader | Lectura SAM via Flipper Zero (SEC1210) | https://github.com/bettse/seader |
| kproxmark3_sim | Firmware SIM module PM3 | https://github.com/gentilkiwi/kproxmark3_sim |
| ACS CCID Driver | Driver open-source para lectores ACS | https://github.com/acshk/acsccid |
| Cardpeek | Explorador grafico de tarjetas | https://github.com/L1L1/cardpeek |
| tckktools | Herramientas para TCKK turca | https://gitlab.com/a/tckktools |
| Android HCE Sample | Ejemplo emulacion tarjeta Android | https://github.com/justinribeiro/android-hostcardemulation-sample |

### Repositorios de Codigo T=1/CCID

```
# Implementacion T=1 en seader (C)
https://github.com/bettse/seader/blob/main/t_1_logic.c
https://github.com/bettse/seader/blob/main/t_1.c

# Logica CCID en seader (C)
https://github.com/bettse/seader/blob/main/ccid_logic.c
https://github.com/bettse/seader/blob/main/ccid.c

# Gists de Mistial Dev (C#)
https://gist.github.com/mistial-dev/3eb3f9a3afb882be7f7fed334f8871c9
https://gist.github.com/mistial-dev/600214fd0e49ea63fe04253d2b94039e

# Referencia CCID serial de LudovicRousseau
https://github.com/LudovicRousseau/CCID/blob/master/src/ccid_serial.c#L44
```

---

## Notas Adicionales

### Duplicadoras de SIM (SIM Doublers)

Existen dispositivos que se insertan debajo de la SIM del telefono para hacer MITM y multiplexar entre dos SIMs. Usan SIM Toolkit Applet (STK) para mostrar un menu de seleccion en el telefono.

> [!warning] Uso de SIM Doublers
> Estos dispositivos MITM el trafico de la SIM original y lo modifican. Se usan para:
> - Bypass de bloqueos de region
> - Uso de otros operadores en telefonos bloqueados
> - Potencialmente para spoofing de ICCID

### Tarjetas con OS Propietario (GreencardCOS)

Algunos vendedores de Alibaba venden tarjetas SIM en blanco con un OS llamado **GreencardCOS 2014** (de Shenzhen Guangrun). El software de escritorio (GRSimWrite) permite programar estas tarjetas.

URL del software: https://smacarte.com/wp/grsimwrite_download/

### NDEF sobre Smartcards

- NDEF y RTD son especificaciones del **NFC Forum**, no de ISO 7816
- ISO 14443 y 7816 pueden ser capas subyacentes
- NDEF en DESFire EV1+ responde a SELECT con AID `D2760000850101`
- No esta claro si funciona por interfaz de contacto

### Tarjetas de Lavanderia (EcoLaundry / SLE4442)

Las tarjetas de lavanderia como EcoLaundry usan SLE4442. Los creditos pueden estar:
- **Lado servidor**: La tarjeta es solo un UID; el balance se gestiona en el servidor
- **Lado tarjeta**: Los datos estan en la EEPROM (necesita PSC para escribir)

> [!info] EcoLaundry Australia
> En la comunidad se reporta que las lavanderias EcoLaundry tienen camaras apuntando a los kioskos de autoservicio. **Estado:** observado en comunidad.

### Lectores Ultra Compactos

El **ACR40T** es el lector mas compacto encontrado (tamano de la tarjeta, USB-C). Bueno para llevar en la cartera junto con la tarjeta.

### Tarjetas Inteligentes y JavaCard

- JavaCard 3.2: Estado desconocido (2025)
- Se pueden crear applets STK en JavaCard regulares
- Se puede interfacer con JavaCard via el slot SIM del telefono usando un adaptador SIM-to-ID1

### Philips In2it

Consola prototype de Philips (1994-1996) que usaba smartcards. Las tarjetas no respondian a lectores PC/SC estandar. Posiblemente usaban protocolo propietario sobre pads 7816.

### Minitel Magis

Terminal francesa con lector de smartcard para telebanking. ATR: `3F 69 00 00 24 AF 01 70 01 05 0E 90 00`. EEPROM dump subido a Archive.org: https://archive.org/details/minitel-magis

---

> [!tip] Crosslinks Relacionados
> - [[Proxmark3 RDV4]]
> - [[ISO 14443]]
> - [[Mifare Classic]]
> - [[iCLASS]]
> - [[NDEF]]
> - [[APDU]]
> - [[ATR]]
> - [[SLE4442]]
> - [[T=0 y T=1 Protocolos]]
> - [[Logic Analyzer]]
> - [[SAM - Secure Access Module]]
> - [[EMV]]
> - [[CCID]]